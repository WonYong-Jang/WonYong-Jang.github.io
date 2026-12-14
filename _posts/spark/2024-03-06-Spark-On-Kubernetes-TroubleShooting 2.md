---
layout: post
title: "[Spark] On Kubernetes 로 전환 과정에서 TroubleShooting 2"
subtitle: 로그 출력의 차이 / YARN ResourceManager에서 제공하는 사용량 대체하기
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

기존 YARN 환경에서는 Spark 어플리케이션이 종료되면 ResoureManager에서 vcoreSeconds와 memorySeconds를 조회하여 사용량을 확인하는 로직이 존재했다.   
`YARN ResourceManager의 vcoreSeconds와 memorySeconds는 어플리케이션에 속한 각 컨테이너에 CPU와 메모리를 얼마나 오래 할당했는지를 합산한 값이며, 이를 Rest API를 통해 제공해준다.`   

또한 YARN ResourceManager는 같은 Application ID 안의 여러 attempt에 할당된 리소스를 합산한다.   

> 각 컨테이너에 CPU와 메모리가 얼마나 오래 배정됐는지를 나타내며, 이를 이용하여 비용을 계산할 수 있다. 
> 예를 들어 어떤 컨테이너에 4 vcore를 10분 동안 할당했다면, 그 컨테이너는 실제 CPU 사용률과 관계 없이 4 x 600 = 2,400  vcore·s 로 집계된다.     

`반면 Kubernetes의 기본 리소스 지표는 Pod와 컨테이너 단위로 제공된다. Spark 어플리케이션은 Driver Pod와 여러 Executor Pod로 실행되므로, 어플리케이션 전체 사용량을 확인하려면 해당 어플리케이션에 속한 Pod들의 지표를 찾아서 합산해야 한다.`    

`즉, Yarn ResourceManager 에서 제공해주는 것처럼 합산된 값을 제공해주지 않기 때문에 직접 계산해야 한다.`      

### 2-2) Solution   

#### 2-2-1) Prometheus, Grafana로 Kubernetes 리소스 사용량 집계   

`Prometheus에서 각 Pod의 CPU, 메모리 요청량과 노드에 스케줄된 시간을 조회 가능하다.`      
Spark 어플리케이션의 Driver와 Executor Pod를 어플리케이션 ID 등의 라벨로 식별하면, 해당 라벨로 묶어 어플리케이션 단위 사용량을 집계할 수 있다.  
`Pod 별로 요청량 x 스케줄된 시간을 계산해 합산한다.`    

YARN과 마찬가지로 스케줄러가 다루는 리소스 용량과 시간을 사용하므로, 기존 할당량 지표를 대체하기에 가장 가까운 방식이다.   

> kube_pod_status_scheduled_time, kube_pod_completion_time 과 종료 상태를 확인해 시간을 계산한다.

일부 차이가 발생할수 있는 부분은 아래와 같다.   

Grafana/Prometheus에서는 Pod가 노드에 배치된 시각부터 종료 시각까지를 배정 시간으로 계산한다.   
`Driver 종료를 감지한 시각을 기준으로 Prometheus에 질의하는데, Executor의 종료 시각을 확인할 수 없는 케이스가 있을 수 있다.`   

> Executor종료 지표 수집이 늦어진 경우이거나 Executor Pod가 빠르게 삭제되어 Prometheus가 수집 전에 Pod가 사라진 경우 등  

이런 경우는 수집된 상태를 30초 간격으로 확인하여 마지막 종료 전 상태까지 합산하여 집계하도록 했다.   

> 예를 들어 4 코어 Executor가 실제로 70초 동안 배정됐지만 30초 간격으로 확인했을 때 두 지점에만 실행 중으로 보였다면, 배정 시간을 약 60초로 추정해 240 vcore·s 로 집계한다.     
> 실제 종료 시각으로 계산한 값은 280 vcore·s 이므로, 일부 차이가 발생할 수 있다.   

> 또한, 너무 빠르게 잡이 종료되어서 Prometheus가 수집하지 못한 케이스는 30초로 실행시간을 추정하여 계산한다.   

종료 시각이 빠진 Executor에 일괄적으로 Driver의 종료 시각을 적용하면 계산은 간단해지지만, 동적 할당을 사용하기 때문에 조금 더 오차가 발생할 가능성이 있어서 이렇게 진행했다.   

> 특정 Executor는 한참전에 작업이 끝나서 제거되었는데, Prometheus에서 수집이 늦어져서 이를 인지하지 못하고 Driver 종료시간으로 계산하는 경우    

`또한, 재시도한 실행을 합산하는 범위에서 달라질 수 있다.`    

YARN의 application attempt는 한 번 제출한 어플리케이션에서 ApplicationMaster(AM)를 띄운 횟수이다.   

> Cluster 모드에서는 Spark Driver가 AM 컨테이너 안에서 실행된다.
> AM 은 YARN이 배정한 컨테이너 안에서 실행되며, ResourceManager에 Executor를 위한 컨테이너를 요청하고, 컨테이너의 할당과 종료 상태를 추적한다.   

첫 AM이 실패하고 YARN에서 재시도 여유가 있으면, ResourceManager가 같은 Application ID를 유지한 채 새 AM 컨테이너를 띄운다. 

> 이때 attempt 번호가 올라간다.   

반면, K8s에서 Driver Pod의 재시작 정책은 restartPolicy: Never 이다. Driver 컨테이너가 실패하면 해당 Pod에서 컨테이너를 다시 시작하지 않는다.   
이 제출 방식에서는 YARN ResourceManager 처럼 같은 Application ID 아래 새 Driver를 띄우는 application attempt가 자동으로 생성되지 않는다.    

`따라서, YARN은 같은 Application ID 안의 attempt 별 배정량을 합산하는 방식으로 제공하기 때문에 일부 차이가 발생할 수 있음을 인지해야 한다.`   

#### 2-2-2) Spark History Server로 Spark 실행 정보 조회   

`Spark History Server의 /allexecutors API 에서 Executor의 코어 수와 등록, 제거 시각을 조회하고, /environment API에서 Spark 메모리 설정을 읽는다.`   
`Executor 별로 (제거 시각 - 등록 시각)을 계산한 뒤 코어 수와 메모리를 곱하는 방식으로 계산해볼 수 있다.`   

> 제거 시각이 빠져 있으면 어플리케이션 종료 시각을 사용한다.   

예를 들어 4 vcore 요청한 Executor Pod가 10:00에 노드에 배치 되었다고 가정해보자.   
이미지 다운로드와 초기화를 마치고 10:01에 Spark Driver에 등록되었으며, 10:10에 Pod 종료와 Executor 제거가 함께 기록 되었다면 계산 결과는 다음과 같다.   

- Prometheus의 `Pod 요청량 기준`: 2,400 vcore·s  (포함시간: 10분)
- SHS 의 `등록 시간 기준`: 2,160 vcore·s  (포함시간: 9분)

`즉, SHS에서 Spark에 등록된 Executor의 실행 구간과 Spark 설정을 기준으로 자원량을 추정하므로, Kubernetes Pod 요청량을 스케줄된 시간으로 누적한 값과 차이가 날 수 있다.`   

> Pod 요청량 기준이 기존 Yarn ResourceManager가 제공하던 방식이며, 비용 산출 방식과 동일하다.   

`또한, 코어수와 Pod 요청량이 다를 수 있다.`          

spark.executor.cores=4 이고, spark.kubernetes.executor.request.cores=2 라면, SHS 계산에는 4 core가, Pod 요청량 계산에는 2 core가 들어간다. 
`즉, SHS 계산은 공통 Spark 설정(/environment)을 사용하므로, 실제 Pod 요청량과 달라질 수 있다.`   

`종료된 Executor의 보존 한도도 합계에 영향을 줄 수 있다.`   
`실제로 테스트 했을 때 해당 케이스에서 가장 많은 차이가 발생했다.`   
spark.ui.retainedDeadExecutors 기본값은 100이다.   
Executor를 20개씩 추가하고 종료하는 일이 10번 반복되면, 동시에 실행된 Executor가 20개여도 종료 이력은 200개가 된다.  
보존 한도를 넘어 정리된 Executor는 /allexecutors에서 빠지므로, API 응답만 합산하면 값이 작아진다.

`위 두 솔루션 모두 기존 YARN ResourceManager 에서 제공하던 방식과 완벽하게 동일하지 않지만, Prometheus/Grafana에서 집계하는 값이 기존에 확인하던 값과 더 유사하여 해당 방식으로 진행하였다.`   

> 또한, Spark 어플리케이션 종료된 후 사용량을 확인하기 위해 SHS를 호출하게 되면 EventLog가 준비가 늦어지는 케이스가 종종 있어서 지속적으로 재처리를 해야 되는 문제도 있었다.   


## 3. 인증(Keytab, 엑세스 토큰) 관리 차이   

### 3-1) Root Cause

`Keytab은 Kerberos 계정의 비밀 키를 담은 파일이다.`   
`Spark 같은 서비스는 이 파일을 사용해 비밀번호를 입력하는 과정 없이 Kerberos에 로그인할 수 있다.`    

> Spark가 Kerberos 인증이 설정된 Hive Metastore와 HDFS 에 각각 연결할때  

principal이 로그인할 계정 이름이라면, keytab은 그 계정임을 증명하는데 쓰인다.   

> kinit -kt 로 로그인하면 Kerberos 서버인 KDC가 티켓을 발급하고, 그 티켓을 사용해 Kerberos로 보호된 서비스에 접근한다.   


### 3-2) Solution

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

