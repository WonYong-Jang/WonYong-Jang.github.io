---
layout: post
title: "[Spark] On Kubernetes 로 전환 과정에서 TroubleShooting 2"
subtitle:
comments: true
categories: Spark
date: 2024-03-06
background: /img/posts/mac.png
---
[이전글](https://wonyong-jang.github.io/spark/2024/03/05/Spark-On-Kubernetes-TroubleShooting.html)에 이어서 spark on YARN 에서 spark on k8s 전환 과정에서의 TroubleShooting을 정리할 예정이다.    

- - - 
## 1. 로그 출력의 차이

### 1-1) Root Cause

기존 YARN 환경에서 Spark 어플리케이션 실패가 발생하면 실패 주요 메시지를 print 하여 airflow logs 에 출력하거나 slack 을 통해 알림을 전달하는데 사용했다.

> airflow를 이용하여 spark를 submit 하는 형태로 주로 사용하고 있기 때문에, airflow logs ui 화면에서 빠르게 실패 메시지를 확인하기 위함이다.   

```
YARN logs -applicationId {spark_application_id} -log_files stdout
```

`어플리케이션 하나에 속한 여러 컨테이너의 로그를 한 응답에 모아 출력하며, LogContents:, End of LogType:stdout 등으로 각 컨테이너별 로그를 구분한다.`      

> Spark Driver 와 Executor 등을 포함하여 로그를 집계한다.   
> Spark Driver 에서 발생한 로그만 주로 사용하기 때문에 Executor 조회는 불필요하지만 과거에 이렇게 사용하고 있었고, Container_id(Spark Driver) 를 지정하여 Driver 로그만 조회하여도 동일하게 LogContents: 등의 구분자가 표기되는 건 동일하다.   

```
Container: container_123 
LogAggregationType: AGGREGATED
LogType:stdout
LogLength:...
LogContents:
pyspark.errors.exceptions.captured.AnalysisException:
[INSERT_COLUMN_ARITY_MISMATCH.TOO_MANY_DATA_COLUMNS] Cannot write to ...
Table columns: `user_id`, `dt`
Data columns: `user_id`, `receiver_id`, `dt`
End of LogType:stdout
```

`반면, K8s의 경우 k8s client(Kubernetes API)를 이용하여 해당 pod의 로그를 조회하며, Driver 컨테이너의 로그 본문을 그대로 바로 반환한다.`   

```
log = k8s_client.read_namespaced_pod_log(
	name=pod_name,
	namespace=self.k8s_namespace,
)
```

아래와 같이 로그 본문이 그대로 반환되고 있었기 때문에 기존에 YARN에서 로그를 받아서 파싱하는 로직과는 다르게 사용해야 함을 확인했다.

```
pyspark.errors.exceptions.captured.AnalysisException:
[INSERT_COLUMN_ARITY_MISMATCH.TOO_MANY_DATA_COLUMNS] Cannot write to ...
Table columns: `user_id`, `dt`
Data columns: `user_id`, `receiver_id`, `dt`
```

또한, YARN과 K8s의 로그 관리 방식이 조금 다르다.
YARN은 각 노드의 NodeManager가 미리 저장해 둔 로그를 읽는 형태이다. Driver와 Executor의 stdout, stderr는 각각 실행된 노드에 파일로 기록된다.    

> 로그 집계가 활성화돼 있으면 각 NodeManager가 자기 노드의 컨테이너 로그를 어플리케이션 ID 별로 묶어 HDFS 같은 공유 저장소에 올린다.

K8s 의 경우 K8s client(Kubernetes API)를 통해 Driver 컨테이너의 로그를 조회한다. Driver Pod가 실행된 노드의 kubelet이 컨테이너 로그 파일을 읽어 반환한다.    

> Pod가 삭제된 뒤에도 로그를 조회하려면 별도의 로그 수집기를 통해 OpenSearch 같은 중앙 저장소에 보관한다.   

### 1-2) Solution   

`YARN과 K8s에서 로그를 관리하는 방식과 출력해서 받아오는 형태가 다르기 때문에, 이에 대해서 명확하게 이해하고 대응하는 로직으로 구현하면 해결된다.`


- - -  

## 2. YARN과 Kubernetes의 Spark 리소스 사용량 조회 차이

### 2-1) Root Cause

기존 YARN 환경에서는 Spark 어플리케이션이 종료되면 ResoureManager에서 vcoreSeconds와 memorySeconds를 조회해 Hive 테이블에 저장하도록 했다.   
`YARN ResourceManager의 vcoreSeconds와 memorySeconds는 어플리케이션에 속한 컨테이너별로 클러스터가 배정한 CPU, 메모리 용량에 배정 시간을 곱해 합산한 값이다.`   

> 각 컨테이너에 CPU와 메모리가 얼마나 오래 배정됐는지를 나타내며, 이를 이용하여 비용을 계산할 수 있다. 

`반면 Kubernetes의 기본 리소스 지표는 Pod와 컨테이너 단위로 제공된다. Spark 어플리케이션은 Driver Pod와 여러 Executor Pod로 실행되므로, 어플리케이션 전체 사용량을 확인하려면 해당 어플리케이션에 속한 Pod들의 지표를 찾아서 합산해야 한다.`    

### 2-2) Solution   

#### 2-2-1) Prometheus로 Kubernetes 리소스 사용량 수집  

Spark 어플리케이션의 Driver와 Executor Pod를 어플리케이션 ID 등의 라벨로 식별하면, 해당 라벨로 묶어 어플리케이션 단위 사용량을 집계할 수 있다.  

#### 2-2-2) Spark History Server로 Spark 실행 정보 조회   

Spark History Server 에서 제공하는 Rest API를 이용하여 계산하는 방법이 있다.   
`Spark History Server로 계산할 때는 Spark에 기록된 코어, 메모리 설정과 Executor 등록, 제거, 시각을 사용한다.`   

예를 들어 4 코어를 요청한 Executor Pod가 노드에 10분간 배치됐고 Spark 


- - - 

**Reference**   

<https://spark.apache.org/docs/latest/running-on-kubernetes.html>  
<https://medium.com/@titieiti.com/airflow-kubernetesexecutor%EC%99%80-kubernetespodoperator-19d470e40a1e>  
<https://github.com/fabric8io/kubernetes-client/blob/v6.4.1/kubernetes-client-api/src/main/java/io/fabric8/kubernetes/client/Config.java>   

{% highlight ruby linenos %}

{% endhighlight %}


{%- if site.disqus.shortname -%}
    {%- include disqus.html -%}
{%- endif -%}

