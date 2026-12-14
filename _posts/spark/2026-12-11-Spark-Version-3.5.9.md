---
layout: post
title: "[Spark] 3.4.1 에서 3.5.9로 업그레이드하며 살펴본 주요 변경사항"
subtitle: 셔플, 캐시, 윈도우 함수와 조인 실행 개선 / Iceberg 호환성 확인 및 주요 변경사항 정리(1.3.1 -> 1.10.1)
comments: true
categories: Spark
date: 2026-12-05
background: /img/posts/mac.png
---

이번 글에서는 Spark 3.4.1. 에서 3.5.9로 업그레이드할 때 알아둘 만한 Spark 3.5 계열의 주요 변경사항을 살펴본다.

- - - 

## Spark 3.5와 Iceberg 호환성 

Iceberg는 Spark 마이너 버전별 런타임을 제공하므로, Spark 버전에 맞는 아티팩트를 사용해야 한다.  
`Apache Iceberg의 호환성 표에서 Spark 3.5 지원은 Iceberg 1.4.0 부터 시작하며, 현재 표에 기재된 최신 지원 버전은 1.12.0이다.`   

따라서 Spark 3.5.9로 업그레이드 할 때 Spark 3.5용 런타임을 선택해야 한다.

기존에 iceberg 1.3.1을 사용하고 있었기 때문에 이를 1.10.1 로 업그레이드 할 예정이며 주요 변경사항은 아래와 같다.   

##### 새 테이블의 기본 포맷이 v2로 변경  

`Iceberg 1.4.0 부터 새 테이블을 만들 때 format-version을 지정하지 않으면 기본값이 v2가 적용된다.`   

Iceberg v2는 행 단위 삭제를 지원하며, 삭제된 행 정보를 별도의 delete file에 기록할 수 있다. 이 방식을 사용하면 일부 업데이트, 삭제 작업에서 기존 데이터 파일을 다시 쓰지 않고 변경을 기록할 수 있다. 

`v1 테이블도 DELETE 같은 행 단위 변경을 수행할 수 있지만, copy-on-write 방식에서 변경된 데이터 파일을 다시 써야 한다.`   

> v1 에서는 merge-on-read를 지원하지 않는다.

`v2는 delete file로 삭제 행을 기록하는 방식을 추가해, 지원되는 작업에서 데이터 파일을 다시 쓰지 않는 merge-on-read를 사용할 수 있다.`

##### 새 테이블의 Parquet 기본 압축이 Zstandard로 변경 

`Iceberg 1.4.0 부터 새 테이블은 Parquet 파일을 쓸 때 Gzip에서 zstd 압축을 기본으로 사용하도록 변경되었다.`   
Zstd는 Snappy보다 압축률이 높으면서 압축 해제 속도는 비슷한 수준을 제공해, 저장 공간과 스토리지 I/O를 줄이기 위한 선택이다.   

> 이 설정은 write.parquet.compression-codec 이며, 테이블 포맷 버전과 별개다  

다른 코덱을 사용하려면 테이블 생성 시 압축 코덱을 지정할 수 있다.

##### Spark 3.5 의 MERGE와 읽기, 쓰기 개선

`Iceberg 1.4.0은 Spark 3.5 지원을 추가하면서 MERGE와 읽기, 쓰기 경로도 개선했다.`    
`MERGE에서는 소스에 없는 대상 행을 처리하는 WHEN NOT MATCHED BY SOURCE 절을 사용할 수 있게 되었다.`   

merge-on-read 방식으로 변경 내용을 읽을 때는 필요한 컬럼만 읽는 column pruning과 여러 행을 묶어 읽는 vectorized read를 지원한다. 이는 Spark optimizer의 일반적인 기능이 새로 생겼다는 뜻이 아니라, Iceberg의 merge-on-read 읽기 경로에서도 이 기능들을 사용할 수 있게 된 것이다.   

쓰기 작업에서는 최종 파일 크기를 조정하는 기준을 키워(advisory partition size), 작업 병렬성을 유지하면서 지나치게 작은 파일이 만들어지는 것을 줄일 수 있다.   

##### Java 8 지원 제거 

`Iceberg 1.7.0 부터 Java 8 지원이 제거되었으며, Iceberg 는 Java 11로 빌드 된다.`   


## Reliable shuffle storage

`Spark 3.5 부터 Celeborn 같은 원격 셔플 서비스(RSS)는 셔플 데이터가 Executor 노드와 별도로 보관된다는 사실을 Spark에 알릴 수 있다.`     
`덕분에 Executor 노드가 사라져도 셔플 데이터가 남아 있다면, 이미 완료한 태스크를 다시 실행하는 비용을 줄일 수 있다.` ([SPARK-42689](https://issues.apache.org/jira/browse/SPARK-42689))

> 현재 업무에서 Spark on K8s RSS를 Apache Celeborn로 이용하고 있다.   

GROUP BY 작업을 예시로 보자.  

1. Executor A가 데이터를 처리하고, 다음 단계에서 사용할 중간 결과 100MB를 Celeborn에 저장한다. 
2. 다음 단계가 시작되기 전에 Executor A가 있던 노드에 장애가 발생한다. Celeborn은 별도로 운영되므로 저장한 100MB는 그대로 남아 있는다.
3. 기존 Spark는 Executor 노드를 잃으면 그 노드가 만든 셔플 데이터도 잃었다고 판단했다. 그러면 Celeborn에 데이터가 남아 있어도 앞 단계의 태스크를 다시 실행하게 된다.
4. `Spark 3.5 부터 셔플 플러그인은 supportsReliableStorage()로 셔플 데이터가 Executor 노드와 독립적으로 보관된다고 Spark에게 알릴수 있다. 이 경우 다음 단계는 Celeborn에 남은 100MB를 읽어 진행할 수 있다.`



## 캐시와 AQE

`Spark 3.5 부터 AQE가 캐시를 별도 실행 단계로 다루고, 캐시가 준비된 뒤 얻은 실제 통계를 후속 실행 계획에 반영할 수 있게 한 변경이다.`   
`이 단계의 이름이 TableCacheQueryStage이다.`   ([SPARK-42101](https://issues.apache.org/jira/browse/SPARK-42101))

필터링한 사용자 목록을 큰 이벤트 테이블과 조인한다고 가정하자.  
사용자 목록에 cache()를 호출하면 Spark는 그 결과를 캐시에 저장하도록 표시한다.   
실제 데이터를 읽고 캐시를 채우는 작업은 쿼리가 실행될 때 시작된다.   

쿼리를 계획할 때 Spark가 사용자 목록을 200 MB로 추정했고, 브로드캐스트 기준이 10MB라면, 처음에는 두 입력을 조인 키 기준으로 셔플(sort merge join)하는 계획을 세울 수 있다.   
그런데 필터를 실제로 적용한 결과가 5 MB라면, 브로드캐스트 join 을 사용할 수 있게 된다.   

`Spark 3.4 와 3.5 차이는 이 5 MB라는 정보를 언제 조인 계획에 쓸 수 있느냐 이다.` 

`Spark 3.4에서는 처음 읽는 캐시를 AQE의 독립 단계로 다루지 않았다.`      
`이 예에서 AQE가 셔플 통계를 보고 BroadcastHashJoin으로 전환했다면, 그 통계를 만든 셔플의 쓰기 비용은 이미 발생한 상태다.`         

> Spark 3.4에서 처음부터 BroadcashHashJoin으로 계획했다면 해당 조인을 위한 셔플을 생략할 수 있다. 초기 계획이 SortMergeJoin이고 AQE가 실행 중 BroadcastHashJoin으로 전환하는 경우에는, 셔플 단계에서 수집한 실제 데이터 크기를 바탕으로 전환 여부를 판단한다. 따라서 전환 시점에는 그 통계를 수집하는데 셔플 비용이 발생한다.   

`Spark 3.5에서는 AQE가 캐시 읽기(InMemoryTableScan)를 TableCacheQueryStage로 다룬다.`   
캐시가 아직 완전히 채워지지 않았다면 별도 Spark Job으로 채우고, 이미 채워졌다면 바로 사용한다.   
AQE는 이 단계에서 얻은 실제 행 수와 데이터 크기를 바탕으로 같은 쿼리의 후속 계획을 다시 검토할  수 있다.   

`실제 성능상 이득은 이렇게 캐시에서 얻은 정보로 후속 실행 계획이 더 효율적으로 바뀔 때 생긴다.`


## 윈도우 함수의 그룹별 Top N 최적화 

```sql
WITH ranked AS (
  SELECT
    user_id,
    event_id,
    ts,
    ROW_NUMBER() OVER (
      PARTITION BY user_id
      ORDER BY ts DESC
    ) AS rn
  FROM events
)
SELECT *
FROM ranked
WHERE rn <= 3
```

위 쿼리가 대표적인 예시이다. ([SPARK-37099](https://issues.apache.org/jira/browse/SPARK-37099))     

기존에는 모든 행을 user_id 기준으로 셔플한 뒤, 사용자별로 정렬하고 순위를 계산한 다음 상위 3개를 남겨야 했다.   

```
모든 행 -> user_id 기준 셔플 -> 사용자별 순위 계산 -> 상위 3개 선택 
```

`Spark 3.5에서는 일부 순위 함수와 상위 N개 필터 패턴에 대해, 셔플 전에 각 입력 파티션에서 사용자별 후보를 먼저 줄일 수 있다.`   

사용자 A의 이벤트가 Spark의 입력 파티션 두 곳에 나뉘어 있다고 가정해보자.   

> 숫자는 이벤트 시간이고, 큰 숫자가 더 최근이다.  

```
입력 파티션 1: A의 시간 [10, 8, 6, 4, 2]
입력 파티션 2: A의 시간 [12, 9, 7, 5, 3]
```

최적화 전에는 10개 행을 모두 user_id 별로 모으기 위해 셔플 한 뒤, 전체 순위를 계산한다.   

```
셔플할 행: 10개
전체 순위: 12, 10, 9, 8, 7, 6, 5, 4, 3, 2
결과: 12, 10, 9
```

`Spark 3.5 최적화 후에는 셔플하기 전에 각 입력 파티션에서 사용자 A의 상위 3개만 남긴다.`   

```
입력 파티션 1에서 남김: [10, 8, 6]
입력 파티션 2에서 남김: [12, 9, 7]
```

각 파티션에서 빠진 행은 그 파티션 안에 이미 자신보다 높은 시간이 3개 있으므로, 전체를 합쳐도 상위 3개 안에 들 수 없다. 그래서 후보만 셔플해도 최종 결과를 구할 수 있다. 

```
셔플할 행: 6개
최종 결과: 12, 10, 9
```

`핵심은 원본 행을 덜 읽는게 아니라, 셔플 전에 버릴 수 있는 행을 먼저 걸러 셔플 데이터량을 줄이는 것이다.`   

> 즉, 셔플 단계는 그대로 진행되지만, 그 단계로 보내는 행의 수를 줄인다.   

`따라서, 사용자별 데이터가 많고 가져올 순위 수가 작을수록 효과를 기대할 수 있다.`

> ROW_NUMBER, RANK, DENSE_RANK 모두를 대상으로 하며 순위 결과를 <= N 같은 조건으로 제한해야 효과적이다.   

## 파일 스캔 태스크 수 조정

`Spark 3.5 에서는 파일을 읽을 때 만들어지는 스캔 파티션 수를 조정하는 spark.sql.files.maxPartitionNum 설정이 추가되었다.`   

Parquet, ORC, JSON 처럼 파일 기반 데이터 소스를 읽을 때 사용할 수 있다. ([SPARK-44021](https://issues.apache.org/jira/browse/SPARK-44021))   

초기 스캔 파티션 수가 maxPartitionNum 보다 많으면 Spark가 파티션을 다시 조정해 설정값에 가까운 수로 맞춘다.   

> 설정값은 권장 상한이므로 정확히 그수가 만들어진다고 보장되지 않는다.

이 설정이 왜 추가됐는지 이해하기 위해 기존 spark.sql.files.maxPartitionBytes와 비교해보자.   

maxPartitionBytes는 스캔 파티션 하나에 담을 데이터 크기의 기준이다.`이 값을 크게 하면 파티션 수를 줄일 수 있지만, 원하는 파티션 수를 직접 지정 하지는 못한다.`   

예를 들어 큰 테이블 A에 10GiB, 작은 테이블 B에 1GiB의 데이터가 있다고 하자.   

> 비교를 쉽게 하기 위해 파일 열기 비용이나 최소 파티션 수 같은 다른 요소는 제외한다.   

| 설정                                           | 큰 테이블 A   | 작은 테이블 B |
| -------------------------------------------- | --------- | -------- |
| maxPartitionBytes=128MiB                     | 약 80개     | 약 8개     |
| maxPartitionBytes=1GiB                       | 약 10개     | 약 1개     |
| maxPartitionBytes=128MiB, maxPartitionNum=20 | 약 20개로 조정 | 약 8개 유지  |


`maxPartitionBytes를 128MiB에서 1GiB로 올리면 두 스캔 모두 새로운 크기 기준으로 파티션을 계산한다.`  
`반면 maxPartitionNum=20을 설정하면 기존 크기 기준으로 먼저 파티션을 만든 뒤, 목표 개수를 넘은 스캔만 다시 조정한다.`

`여기서 중요한 차이는, maxPartitionBytes를 높이면 파일 스캔의 파티션 크기 기준이 바뀌어, 작은 입력의 파티션도 합쳐질 수 있다. 반면 maxPartitionNum은 초기 파티션 수가 목표를 넘는 스캔만 재조정하므로, 목표 이하인 작은 스캔의 파티션 구성을 유지하면서 파티션이 지나치게 많은 스캔을 줄일 수 있다.`   

> 초기 파티션 수를 계산할 때는 spark.sql.files.openCostInBytes, spark.sql.files.minPartitionNum, spark.sql.files.maxPartitionBytes가 함께 영향을 준다.

maxPartitionNum을 재조정할 때 Spark는 기존 maxPartitionBytes 기준을 무시하고 목표 파티션 수에 가까워지도록 다시 묶는다. 



## UDF 실행 비용 개선 

`Spark 3.5에서는 SimpleUDF, GenericUDF 같은 Hive UDF가 포함된 쿼리의 처리 방식을 개선했다.`   ([SPARK-42051](https://issues.apache.org/jira/browse/SPARK-42051), [SPARK-42052](https://issues.apache.org/jira/browse/SPARK-42052))
`Spark가 쿼리 실행에 필요한 코드를 만들어 처리(Codegen) 할 수 있어, 쿼리의 부가 처리 비용이 줄어들 수 있다.`   

> Codegen은 Spark SQL에 원래 있던 기능이다. Spark 3.5에서는 기존 Codegen 기능이 Hive SimpleUDF와 GenericUDF를 사용하는 쿼리도 처리할 수 있도록 지원 범위를 넓혔다.

예를 들어 다음과 같은 쿼리가 있다고 해보자.  

```sql
SELECT hive_substr(name, 1, 3)
FROM users
```

각 행에서 Spark는 name을 읽고, Hive 함수에 인자로 전달하고, 함수의 결과를 가져와야 한다.

> 여기서 함수가 실제로 계산하는 일은 달라지지 않는다. 

차이는 Spark 가 그 주변 처리를 하는 방법이다. 

여기서 name이 단순한 컬럼이면 평가할 일은 행에서 컬럼값 읽기 뿐이다. 하지만 Spark는 UDF 표현식의 일반 eval 경로를 거쳐 입력 표현식을 평가하고 Hive 함수에 넘긴다.   
입력이 단순한 컬럼이 아니라 lower(name) 같은 식이면 그 식도 평가해야 한다.  

> eval은 Spark SQL 내부에서 표현식 하나의 값을 계산하는 메서드이다.

```
입력 행
  │
  ▼
Hive UDF 표현식의 eval(row) 호출
  │
  ├── name 표현식의 eval(row) 호출
  ├── 인수들을 Hive 평가기에 전달
  └── Hive 함수 실행
          │
          ▼
        결과 반환
```

Spark 3.5에서는 Hive UDF에 넘길 인수를 계산하는 코드를 미리 생성한다.    
예를 들어 HiveSimpleUDF는 매 행 마다 인수 표현식 목록을 순회해 eval(row)를 호출하고 결과를 모으던 대신, 생성된 코드에서 인수를 계산해 평가기에 바로 전달한다.

> Hive 함수 호출과 타입 변환은 계속 수행하며, 인수를 준비하는데 드는 Spark 쪽 CPU 비용을 줄일 수 있다.   

```
입력 행
  │
  ▼
Spark가 만든 실행 코드
  │
  ├── name 표현식의 값 계산
  ├── 인수들을 Hive 평가기에 전달
  └── Hive 함수 실행
          │
          ▼
        결과 반환
```

`둘다 Hive 함수는 행마다 호출된다. Spark가 Hive 함수의 내부 구현을 다시 쓰거나, 함수 호출을 없애는 변경은 아니다.`   
`줄어들 수 있는 것은 UDF 표현식을 일반 경로로 평가하는데 드는 Spark 쪽 부가 비용을 줄일 수 있다.`   


## 외부 조인의 Shuffled Hash Join 개선 

Shuffled hash Join은 양쪽 데이터를 조인 키 기준으로 셔플한 뒤, 한쪽 데이터를 파티션별 해시 테이블로 만들고 다른 쪽 데이터를 읽으며 일치하는 행을 찾는 조인 방식이다.   

`해시 테이블을 만드는 쪽을 build side라고 한다. 보통 build side가 작을 수록 각 태스크가 만들어야 하는 해시 테이블도 작아져 메모리 부담을 낮출 수 있다.` ([SPARK-36612](https://issues.apache.org/jira/browse/SPARK-36612))   

예를 들어 작은 사용자 테이블을 왼쪽에 두고, 큰 이벤트 테이블을 오른쪽에 두는 LEFT OUTER JOIN을 생각해보자.   

```sql
SELECT *
  FROM users u
  LEFT OUTER JOIN events e
    ON u.user_id = e.user_id
```

LEFT OUTER JOIN은 조인되는 이벤트가 없는 사용자도 결과에 포함해야 한다.   
`Spark 3.4 에서는 Shuffled Hash Join이 왼쪽 입력을 build side로 사용하는 이 조인 형태를 지원하지 않았다.`    

> 기존에는 오른쪽 테이블만 build side로 사용할 수 있었다.   

`Spark 3.5에서는 이 조인도 왼쪽 입력을 build side로 사용할 수 있게 됐다. 두 입력을 여전히 조인 키 기준으로 셔플하지만, 파티션별 해시 테이블은 작은 users 쪽 데이터로 만들 수 있다.`   

`따라서 작은 왼쪽 입력으로 해시 테이블을 만들 수 있는 계획이 선택되면, 큰 오른쪽 입력으로 해시 테이블을 만들 때보다 파티션별 메모리 부담을 줄어들 수 있다.`

Spark 3.5에서는 LEFT OUTER JOIN의 왼쪽 build side 뿐 아니라 RIGHT OUTER JOIN의 오른쪽 build side도 지원한다.   


- - -

Reference



{% highlight ruby linenos %}
{% endhighlight %}


{%- if site.disqus.shortname -%}
    {%- include disqus.html -%}
{%- endif -%}
