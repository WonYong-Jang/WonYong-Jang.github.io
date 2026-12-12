---
layout: post
title: "[Spark] 3.4.1 와 3.5.9 버전 업그레이드"
subtitle:
comments: true
categories: Spark
date: 2026-12-05
background: /img/posts/mac.png
---

이번글에서는 기존 Spark 3.4.1 에서 3.5.9 로 업그레이드 하기 전 주요 변경사항들을 자세히 살펴보려고 한다.   
- - - 

## SPARK-42689

`Spark 3.5 부터 Celeborn 같은 원격 셔플 서비스(RSS)는 셔플 데이터가 Executor 노드와 별도로 보관된다는 사실을 Spark에 알릴 수 있다.`     
`덕분에 Executor 노드가 사라져도 셔플 데이터가 남아 있다면, 이미 완료한 태스크를 다시 실행하는 비용을 줄일 수 있다.`    

> 현재 업무에서 Spark on K8s RSS를 Apache Celeborn로 이용하고 있다.   

GROUP BY 작업을 예시로 보자.  

1. Executor A가 데이터를 처리하고, 다음 단계에서 사용할 중간 결과 100MB를 Celeborn에 저장한다. 
2. 다음 단계가 시작되기 전에 Executor A가 있던 노드에 장애가 발생한다. Celeborn은 별도로 운영되므로 저장한 100MB는 그대로 남아 있는다.
3. 기존 Spark는 Executor 노드를 잃으면 그 노드가 만든 셔플 데이터도 잃었다고 판단했다. 그러면 Celeborn에 데이터가 남아 있어도 앞 단계의 태스크를 다시 실행하게 된다.
4. `Spark 3.5 부터 셔플 플러그인은 supportsReliableStorage()로 셔플 데이터가 Executor 노드와 독립적으로 보관된다고 Spark에게 알릴수 있다. 이 경우 다음 단계는 Celeborn에 남은 100MB를 읽어 진행할 수 있다.`



## SPARK-42101

`Spark 3.5 부터 AQE가 캐시를 별도 실행 단계로 다루고, 캐시가 준비된 뒤 얻은 실제 통계를 후속 실행 계획에 반영할 수 있게 한 변경이다.`   
`이 단계의 이름이 TableCacheQueryStage이다.`   

예를 들어 필터링한 사용자 목록에 cache()를 호출한 뒤, 큰 이벤트 테이블과 조인한다고 가정해보자.   
cache()를 호출한 직후에는 아직 캐시가 비어 있을 수 있다.   

`Spark 3.4 에서는 캐시를 처음 읽을 때 그 캐시를 AQE의 독립 단계로 다루지 않았다. 처음 읽는 시점에 캐시의 파티션 배치와 정렬 정보를 활용하기 어려웠고, AQE가 후속 계획을 최적화할 기회도 줄었다.`   

`Spark 3.5에서는 AQE가 실행 계획의 InMemoryTableScan을 TableCacheQueryStage로 감싼다.`   캐시가  비어 있으면 먼저 별도 Spark Job으로 채우고, 이미 채워져 있으면 바로 사용한다. 이후 실제 행 수와 데이터 크기를 바탕으로 조인 계획을 다시 판단할 수 있다.   

가령 사용자 목록을 처음에는 200MB로 추정했는데 캐시를 채워 보니 5MB라면, 브로드캐스트 기준과 조인 조건에 따라 AQE가 Broadcast Join으로 바꿔 큰 이벤트 테이블의 셔플을 피할 수 있다.  
`실제 성능상 이득은 이렇게 캐시에서 얻은 정보로 후속 실행 계획이 더 효율적으로 바뀔 때 생긴다.`


## 외부 조인의 Shuffled Hash Join 개선 

작은 테이블 LEFT JOIN 큰 테이블에서 Shuffled Hash Join이 선택되면, 3.5 부터는 작은 왼쪽 입력으
로 해시 테이블을 만들 수 있다. 
해당 계획이 선택되는 경우 파티션별 해시 테이블의 메모리 부담을 줄일 수 있다.   


## 윈도우 함수의 그룹별 Top N 최적화 

`ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY ts DESC)로 순위를 매긴 뒤 rn <= 3 만 가져오는 쿼리가 대표적인 예시이다.`

Spark 3.5 는 각 입력 파티션에서 먼저 후보를 추린 뒤 셔플할 수 있어, 네트워크로 옮기는 행 수와 후속 정렬 비용이 줄어들 수 있다.   

## 파일 스캔 태스크 수 조정

`Spark 3.5에서 spark.sql.files.maxPartitionNum이 추가되었다.`      
작은 Parquet, ORC, JSOn 파일이 많아 스캔 파티션이 과도하게 만들어지면 Spark가 파티션을 다시 묶어 목표 수에 가깝게 조정할 수 있다.   
파일을 읽는 태스크 수와 스케줄링 부담을 줄이는데 쓰인다.  



## UDF 실행 비용 개선 





- - -

Reference



{% highlight ruby linenos %}
{% endhighlight %}


{%- if site.disqus.shortname -%}
    {%- include disqus.html -%}
{%- endif -%}
