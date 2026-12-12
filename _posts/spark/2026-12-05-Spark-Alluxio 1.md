---
layout: post
title: "[Spark] 배치 처리에서 Alluxio로 중간 데이터 재사용하기"
subtitle: 분산 인메모리 캐시 Alluxio / Spark 캐시와 Alluxio의 차이
comments: true
categories: Spark
date: 2026-12-05
background: /img/posts/mac.png
---

현재 업무에서 다양한 케이스의 Spark Batch Job을 이용하여 데이터를 집계하고 있고, 이 과정에서 발생하는 병목들에 대해서 여러 Cache Solutions 들로 개선이 가능할지 검토해볼 예정이다.   

- - -   
## 1. 배치 처리에서 중간 데이터 재사용이 필요한 이유

- 여러 SQL 단계에서 앞 단계의 중간 결과를 후속 단계가 다시 읽는 경우
- 처리 시간이 긴 배치 작업을 데이터 파티션별로 나누어 분산/병렬 처리를 하는 경우
- 동일한 Source 데이터로 다른 지표들을 집계 데이터를 생성하는 경우

## 2. Spark 작업에서 데이터가 재사용되는 방식

같은 Spark 어플리케이션 안에서 공통 결과를 여러 번 사용할 때는 cache() 또는 persist()를 적용할 수 있다.   
이 방식은 주로 같은 Spark 어플리케이션 안에서의 재사용에 적합하다.   
별도의 Spark 어플리케이션이나 후속 배치 작업에서도 결과를 사용해야 한다면, 중간 결과를 파일로 저장해야 한다.      

이때 HDFS나 [Alluxio](https://www.alluxio.io/) 등을 사용할 수 있다. 

## 3. Alluxio 란? 


![](/img/posts/common/2026-11/Pasted%20image%2020261205171111.png)


`Alluxio는 Spark와 HDFS, S3 같은 영구 저장소 사이에 위치하는 분산 데이터 계층이다.`    

![](/img/posts/common/2026-11/스크린샷%202026-12-05%20오후%204.58.27.png)

Alluxio는 파일의 메타 데이터를 관리하는 master와 데이터 블록을 저장하는 다수의 worker로 구성되며, 이러한 구조는 HDFS와 유사하다.   
`하지만 데이터를 안정적으로 보관하는 용도라기 보다는 캐싱과 다양한 인터페이스를 지원하여 데이터를 빠르고 쉽게 사용하는데 목적이 있다.`      

`Spark의 cache()가 주로 같은 어플리케이션 안에서 계산 결과를 재사용하는 방식이라면, Alluxio는 파일 경로를 통해 별도 Spark 작업에서 결과를 공유하는 것이다.`   

> 단, 중간 결과를 Alluxio에 쓰고 읽도록 경로를 지정해야 하며 Spark의 shuffle 파일이 Alluxio에 저장되는 것은 아니다.   

`데이터를 처음으로 읽는 경우에는 원본 저장소로부터 데이터를 가져오지만 이후에는 로컬 또는 다른 worker에 캐싱된 데이터를 가져오는 것이 기본적인 동작이다.`      

![](/img/posts/common/2026-11/스크린샷%202026-12-05%20오후%205.06.22.png)

- local cache hit: 동일 노드의 worker에 캐싱된 데이터를 읽음(로컬 파일 시스템 속도)
- remote cache hit: 다른 노드의 worker에 캐싱된 데이터를 읽음(private network 속도)
- cache miss: 캐싱되어 있지 않은 경우 원본 저장소에서 데이터를 읽고 캐싱(원본 저장소 속도)



데이터를 쓰는 경우에도 용도에 따라 다양한 방식을 지원한다.   

- MUST_CACHE: 임시 캐싱만 수행하며, 빠르지만 데이터 유실 가능
- CACHE_THROUGH: Alluxio와 원본 저장소에 동기식으로 저장한다. 저장소에 기록될 때까지 기다리므로 영구 저장이 필요한 경우에 적합하다.
- ASYNC_THROUGH:  Alluxio에 먼저 저장하고 작업을 완료 한 뒤, 원본 저장소에는 백그라운드로 저장한다. 원본 저장소 저장이 끝나기 전에 Alluxio 데이터가 모두 유실되면 결과를 잃을 수 있다.   

![](/img/posts/common/2026-11/Pasted%20image%2020261205170917.png)


## 4. China Unicom 사례 

China Unicom은 중국의 통신회사로, 배치 데이터 처리 플랫폼에서 Spark와 Alluxio를 함께 사용했다.  

[사례 글](https://www.alluxio.io/blog/china-unicom-uses-alluxio-and-spark-to-build-new-computing-platform-to-serve-mobile-users) 에 따르면 Oracle, DRDS, HDFS 등에서 가져온 데이터를 Alluxio에 적재하고, Spark가 Alluxio에 저장된 Parquet 파일을 읽어 SQL을 실행했다.   
중간 결과와 최종 결과도 A가 각 클러스터의 경로를 지정해 읽습니다.lluxio에 저장하고, 작업이 끝나면 결과를 Hive에 백업해 후속 시스템으로 전달했다. 

```
Oracle·DRDS, HDFSㄴ 등에서 데이터 추출
              ↓
          Alluxio
              ↓
       Spark SQL 처리
              ↓
중간·최종 결과를 Alluxio에 저장
              ↓
      Hive에 백업·전달
```


사례 글은 1TB 계산 결과를 Hive로 내보내는 데 펴균 30분이 걸렸고, 결과를 Alluxio에 저장하는 데는 평균 4분이 걸렸다고 보고하고 있다.   

## 6. 현재 업무에 적용할 때의 판단 기준 

### 6-1) 데이터 재사용 범위 

- 같은 Spark 어플리케이션 안에서 공통 DataFrame이나 중간 결과를 여러번 사용한다면 cache() 또는 persist()로 충분하다.  
- 별도의 Spark 작업에서도 중간 결과를 공유해야 한다면 파일로 저장해야 한다. 저장소 I/O가 병목이고 데이터 재사용이 확인되면 Alluxio를 검토할 수 있다.   

### 6-2) 병목 위치 

원본 HDFS, S3 읽기가 병목이라면 Alluxio 캐시가 후보가 될 수 있지만, CPU 연산이나 shuffle이 주된 병목이라면 캐시만으로 개선 효과가 작을 수 있다.   


- - -

Reference

<https://www.alluxio.io>
<https://www.alluxio.io/blog/china-unicom-uses-alluxio-and-spark-to-build-new-computing-platform-to-serve-mobile-users>
<https://d2.naver.com/helloworld/3863967>


{% highlight ruby linenos %}
{% endhighlight %}


{%- if site.disqus.shortname -%}
    {%- include disqus.html -%}
{%- endif -%}
