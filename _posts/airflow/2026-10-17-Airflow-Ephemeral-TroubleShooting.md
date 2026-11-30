---
layout: post
title: "[Airflow] Ephemeral Airflow 환경 구성시 TroubleShooting"
subtitle: Airflow 3.3.1 기준에서 Ephemeral Airflow 환경 구성시 발생한 문제 및 해결방안
comments: true
categories: Airflow
date: 2026-11-27
background: /img/posts/mac.png
---
이번글에서는 [Ephemeral Airflow](https://wonyong-jang.github.io/airflow/2026/10/17/Airflow-Ephemeral-Environment.html) 환경 구성시 확인된 이슈들과 Solution을 자세히 살펴보자   

- - -  
## 1. Airflow 초기화 중 MySQL Migration 지연 
### Symptoms

새 Ephemeral Airflow 환경을 생성할 때 MySQL Migration Job의 실행이 지연되는 현상이 간헐적으로 발생했다.   

Airflow Helm chart 의 Migration Job은 다음 명령으로 메타데이터 DB를 초기화 한다.

```shell
airflow db migrate
```

> migrateDatabaseJob.enable=true이면 해당 Job이 생성된다.

`각 Airflow 컴포넌트에서는 메인 컨테이너보다 먼저 실행되는 wait-for-airflow-migrations init container가 있다.`    

이 컨테이너는 다음 명령으로 마이그레이션 완료를 기다린다.   

```
airflow db check-migrations --migration-wait-timeout=60
```

문제가 발생했을 때 Migrations Job은 계속 Running 상태였으며, API Server, Scheduler, Dag Processor, Worker 등은 초기화를 완료하지 못했다.  

> wait-for-airflow-migrations 의 init container가 Init:Error 또는 Init:CrashLoopBackOff 상태가 됐다.
> 컴포넌트 별 waitForMigrations.enabled=true 일때 Pod에 포함된다.   

여러 번 재시도한 뒤 Pod가 기동 되기도 했지만, 전체 시작 시간이 길어졌다.

`MySQL에서 실행 중인 세션을 확인했을 때, Migration Job이 실행한 CREATE TABLE alembic_version이 Waiting for table metadata lock 상태로 대기하는 것을 확인했다.`   

Alembic 은 SQLAlchemy와 함께 쓰는 데이터베이스 스키마 변경 도구 이며, 마이그레이션 도구이다.   
Airflow가 새 버전에서 필요한 테이블이나 컬럼 변경을 순서대로 적용하고, 어디까지 적용했는지 기록하는데 사용한다.   

각 변경 작업은 revision이라는 식별자로 관리된다. 현재 데이터베이스에 적용된 revision은 보통 alembic_version 테이블에 기록된다.   
`Airflow의 airflow db migrate는 이 기록을 확인해 필요한 변경을 적용하고, airflow db check-migrations는 DB의 revision이 현재 Airflow 코드의 revision과 맞는지 확인한다.`   

> CREATE TABLE alembic_version은 마이그레이션 상태를 기록할 표를 처음 만드는 작업이다.   

### Root Cause

새로운 Airflow 스택을 생성하면 빈 MySQL에 Airflow용 테이블을 만드는 Migration Job이 실행된다.
`각 Airflow 컴포넌트(API Server, Scheduler 등) 에는 메인 컨테이너보다 먼저 실행되는 init container(wait-for-airflow-migrations)가 있다.`      
이 컨테이너는 DB Migration 완료 여부를 반복적으로 확인한다.  

`문제는 init container 조회가 테이블의 잠금을 유지하면서, 정작 테이블을 만드는 작업을 막는 것이다.`   

```
init container(wait-for-airflow-migrations)
-> airflow db check-migrations 실행
-> DB의 migration 상태를 반복 확인
-> 조회 잠금을 유지한 채 Migration 완료를 기다림

Migration Job
-> 같은 테이블 생성 시도
-> init container 연결의 잠금 해제를 기다림
```

##### 1. check_migrations() 의 동작 

`wait-for-airflow-migrations init container가 airflow db check-migrations를 실행하면, 결과적으로 check_migrations() 가 실행된다.`   

check_migrations()는 코드에 포함된 최신 Alembic revision과 DB의 현재 revision을 비교한다.   

> DB의 현재 revision은 alembic_version 테이블에 기록된다.

```
with _configured_alembic_environment() as env:
    context = env.get_context()

    for _ in range(timeout):
        source_heads = set(env.script.get_heads())
        db_heads = set(context.get_current_heads())

        if source_heads == db_heads and external_db_manager.check_migration(...):
            return

        time.sleep(1)

    raise TimeoutError(...)
```

`configured_alembic_environment() 는 DB 연결을 열고, 반복 확인이 끝날 때까지 유지한다.`   
`중요한 점은 반복 조회 사이에 트랜잭션을 종료하는 코드가 없다는 것이다.`

> 마이그레이션이 완료되지 않았다면 commit이나 rollback 없이 1초 후 다시 조회한다.   
##### 2. MySQL 의 격리수준

`Airflow 3.3.1은 MySQL 연결의 격리 수준을 READ COMMITTED로 지정하고 있다.`    
`Airflow 코드 주석은 여러 Scheduler가 같은 트랜잭션에서 오래된 스냅샷을 읽는 문제를 피하기 위한 설정이라고 설명한다.`   

> MySQL InnoDB 의 기본 격리 수준은 REPEATABLE READ이지만, Airflow는 MySQL 연결에 READ COMMITTED를 지정하고 있다.   

REPEATABLE READ 와 READ COMMITTED 차이는 트랜잭션 안에서 같은 데이터를 여러 번 읽을 때 드러난다.

`REPEATABLE READ 는 첫 조회 시점의 스냅샷을 계속 본다. 다른 트랜잭션이 값을 바꾸고 커밋해도 이전 조회 결과가 유지된다.`   

`READ COMMITTED 는 조회할 때마다 새 스냅샷을 본다. 앞선 조회 후 다른 트랜잭션이 커밋한 변경이 다음 조회에 반영될 수 있다.`   

> 예를 들어 첫 조회에서 행이 10개였고 다른 트랜잭션이 행을 하나 추가해 커밋했다면, 같은 트랜잭션의 다음 조회에서 REPEATABLE READ는 여전히 10개를, READ COMMITTED는 11개를 볼 수 있다.   

`이번 문제의 핵심은 격리 수준 자체보다 반복 조회 사이에 트랜잭션이 종료되지 않아 MDL이 유지된 점이다.`   

##### 3. Metadata Lock   

`MySQL은 쿼리가 실행되는 동안 테이블 정의가 바뀌지 않도록 metadata lock(MDL) 을 사용한다.`      
일반 SELECT도 조회 대상의 테이블 정의를 보호하는 잠금을 얻는다.  
이 잠금은 행 데이터를 보호하는 행 잠금과 구별된다.  

`일반 SELECT와 INSERT, UPDATE 같은 데이터 변경은 대체로 함께 진행할 수 있다. 하지만 ALTER TABLE이나 DROP TABLE 처럼 테이블 구조를 변경하는 작업은 기존 MDL과 충돌할 수 있어 잠금이 해제될 때까지 기다린다.`   

Airflow의 check_migrations()는 Alembic 환경에서 DB의 migration revision을 반복해서 확인한다.    
이때 configured_alembic_environment() 가 연 DB 연결은 확인 반복이 끝날 때까지 유지된다.   
따라서 metadata lock을 유지하면서 migration job의 구조 변경을 지연시키고 있음을 확인했다.   

`이 문제가 간헐적으로 발생하는 이유는 DB에 접근하는 순서가 매번 달라지기 때문이다.`   
Migration Job이 필요한 작업을 먼저 완료하면 init container는 완료 상태를 확인하고 종료한다. 반대로 init container가 먼저 테이블 존재 여부를 확인하고 MDL을 유지하면 테이블 생성이 지연될 수 있다.   

확인 프로세스가 타임아웃으로 종료되면 연결과 트랜잭션이 정리되며, 몇 차례 재시도 후 정상 기동된다.   
### Solution

`근본적인 수정 방향은 check_migrations()의 반복 조회에서 트랜잭션이 오래 유지되지 않도록 하는 것이다.`   

또한, 환경 변수 변경이 안되는 이슈를 Airflow 기여하여 직접 반영하는 방안이 있을 것 같고,
check_migrations()이 한 번 확인할 때마다 트랜잭션을 종료하도록 수정하는 방향도 검토하려고 한다. 

> airflow/utils/db.py

이 이슈가 MySQL에서만 발생하는지 커뮤니티에서 동일한 문제로 이슈화 되거나 진행중인 PR이 없는지

- - -
Reference 

<https://github.com/apache/airflow/blob/3.3.1/airflow-core/src/airflow/utils/db.py>
<https://github.com/apache/airflow/blob/3.3.1/airflow-core/src/airflow/settings.py>
<https://dev.mysql.com/doc/refman/8.0/en/metadata-locking.html>
<https://www.postgresql.org/docs/17/explicit-locking.html>


{% highlight ruby linenos %}
{% endhighlight %}


{%- if site.disqus.shortname -%}
    {%- include disqus.html -%}
{%- endif -%}

