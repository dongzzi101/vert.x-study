# Vert.x 학습 커리큘럼

> **환경** · Vert.x `5.1.6` / JDK 21 target (설치: Corretto 24) / Maven Wrapper
> **시작일** 2026-08-20 · **방식** 개념 학습 → 직접 구현 → 학습노트 정리 → 블로그 발행

---

## 진행 현황

| Phase | # | 단계 | 핵심 키워드 | 코드 | 노트 | 블로그 |
|:---:|:---:|---|---|:---:|:---:|:---:|
| **기초** | 01 | [이벤트 루프와 Verticle](#01-이벤트-루프와-verticle) | Reactor, VerticleBase, Golden Rule | ⬜ | ⬜ | ⬜ |
| | 02 | [Future / Promise](#02-future--promise) | compose, all, recover, join | ⬜ | ⬜ | ⬜ |
| | 03 | [Vert.x Web](#03-vertx-web) | Router, Handler chain, BodyHandler | ⬜ | ⬜ | ⬜ |
| | 04 | [EventBus](#04-eventbus) | send/publish/request, Codec | ⬜ | ⬜ | ⬜ |
| **중급** | 05 | [설정과 로깅](#05-설정과-로깅) | vertx-config, JsonObject, SLF4J | ⬜ | ⬜ | ⬜ |
| | 06 | [리액티브 SQL](#06-리액티브-sql-클라이언트) | Pool, Prepared query, Tx | ⬜ | ⬜ | ⬜ |
| | 07 | [블로킹 코드 다루기](#07-블로킹-코드-다루기) | executeBlocking, Worker, ThreadingModel | ⬜ | ⬜ | ⬜ |
| | 08 | [테스트](#08-테스트) | vertx-junit5, Checkpoint, WebClient | ⬜ | ⬜ | ⬜ |
| | 09 | [검증과 OpenAPI](#09-검증과-openapi) | Web Validation, OpenAPI Router | ⬜ | ⬜ | ⬜ |
| **고급** | 10 | [스트림과 백프레셔](#10-스트림과-백프레셔) | ReadStream, Pipe, fetch/pause | ⬜ | ⬜ | ⬜ |
| | 11 | [가상 스레드](#11-가상-스레드-verticle) | ThreadingModel.VIRTUAL_THREAD, await | ⬜ | ⬜ | ⬜ |
| | 12 | [클러스터링](#12-클러스터링) | Hazelcast, 분산 EventBus, SharedData | ⬜ | ⬜ | ⬜ |
| | 13 | [복원력](#13-복원력-패턴) | Circuit Breaker, Retry, Fallback | ⬜ | ⬜ | ⬜ |
| | 14 | [관측성](#14-관측성) | Micrometer, Prometheus, Tracing | ⬜ | ⬜ | ⬜ |
| | 15 | [성능 튜닝](#15-성능-튜닝) | Event loop 수, Native transport | ⬜ | ⬜ | ⬜ |
| | 16 | [배포](#16-배포) | Fat jar, VertxApplication, Native image | ⬜ | ⬜ | ⬜ |

⬜ 예정 · 🔶 진행중 · ✅ 완료

---

## 시작하기 전에

Vert.x 5는 4와 **API가 크게 다릅니다**. 검색으로 나오는 국내 자료 대부분이 4.x 기준이라, 아래 두 문서를 먼저 훑어두면 혼란이 줄어듭니다.

- [What's new in Vert.x 5](https://vertx.io/blog/whats-new-in-vert-x-5/) — 변경점 요약
- [Vert.x 4 → 5 마이그레이션 가이드](https://vertx.io/docs/guides/vertx-5-migration-guide/) — 없어진 API 목록

| | Vert.x 4 | Vert.x 5 |
|---|---|---|
| 비동기 모델 | 콜백 + Future 병행 | **Future 전용** (콜백 API 제거) |
| Verticle 기반 클래스 | `AbstractVerticle` | **`VerticleBase`** (권장) |
| 생명주기 시그니처 | `void start(Promise<Void>)` | **`Future<?> start()`** |
| Worker 지정 | `DeploymentOptions#setWorker` | **`setThreadingModel(...)`** |
| 실행 진입점 | `io.vertx.core.Launcher` | **`io.vertx.launcher.application.VertxApplication`** |
| 가상 스레드 | Vert.x Sync | **가상 스레드 Verticle** (JDK 21+) |

**상시 참고 링크**
- [전체 문서 목록](https://vertx.io/docs/) · [Core 매뉴얼](https://vertx.io/docs/vertx-core/java/) · [Javadoc](https://vertx.io/docs/apidocs/)
- [GitHub: eclipse-vertx/vert.x](https://github.com/eclipse-vertx/vert.x) · [예제 모음](https://github.com/vert-x3/vertx-examples)

---

# 기초

## 01. 이벤트 루프와 Verticle

**목표** — Vert.x가 왜 적은 스레드로 많은 요청을 처리하는지 설명할 수 있고, Verticle 하나를 직접 배포할 수 있다.

<details>
<summary>상세 보기</summary>

### 핵심 개념
- **Reactor 패턴** — 요청당 스레드(Spring MVC)가 아니라, 소수의 이벤트 루프가 모든 이벤트를 순회 처리
- **Multi-Reactor** — Vert.x는 이벤트 루프를 CPU 코어 × 2개 운영 (Node.js와의 차이)
- **Golden Rule** — 이벤트 루프를 절대 블로킹하지 않는다. 위반 시 `BlockedThreadChecker` 경고
- **스레드 친화성(thread affinity)** — Verticle 인스턴스는 항상 같은 이벤트 루프에서 실행 → 락 없이 상태 관리 가능
- **Context** — 핸들러 실행 환경. Verticle마다 하나씩 부여
- **생명주기** — `start()` / `stop()`이 `Future<?>` 반환. 비동기 초기화가 끝나야 배포 완료

### 공식 문서
- [Verticles](https://vertx.io/docs/vertx-core/java/#_verticles) · [Writing verticles](https://vertx.io/docs/vertx-core/java/#_writing_verticles)
- [Reactor and Multi-Reactor](https://vertx.io/docs/vertx-core/java/#_reactor_and_multi_reactor) · [The Golden Rule](https://vertx.io/docs/vertx-core/java/#golden_rule)
- [Don't block me](https://vertx.io/docs/vertx-core/java/#_dont_block_me) · [The Context object](https://vertx.io/docs/vertx-core/java/#_the_context_object)
- [Verticle 4 → 5 계약 변화](https://vertx.io/docs/vertx-core/java/#_what_happened_to_vert_x_4_verticle_and_abstractverticle_contracts)
- [인스턴스 수 지정](https://vertx.io/docs/vertx-core/java/#_specifying_number_of_verticle_instances)

### 과제
1. `VerticleBase`로 HTTP 서버 Verticle 작성 — 응답 본문에 `Thread.currentThread().getName()` 출력
2. `setInstances(4)`로 4개 배포 → 요청을 반복해서 보내며 스레드 이름 관찰. 포트 충돌이 나지 않는 이유 설명
3. 핸들러에 `Thread.sleep(10_000)`을 넣고 동시 요청 2개 → 두 번째 응답 시점과 경고 로그 확인
4. `stop()`을 오버라이드해 정리 로직이 실제로 호출되는지 확인

### 완료 조건
- [ ] Spring MVC의 thread-per-request와 이벤트 루프 모델의 차이를 그림으로 설명할 수 있다
- [ ] 이벤트 루프 스레드 수가 왜 코어 수에 비례하는지 안다
- [ ] 블로킹이 왜 "동료 커넥션까지 인질로 잡는지" 재현해봤다

</details>

## 02. Future / Promise

**목표** — 콜백 지옥 없이 비동기 작업을 순서대로 잇고, 병렬로 모으고, 실패를 복구할 수 있다.

<details>
<summary>상세 보기</summary>

### 핵심 개념
- `Promise` = 쓰는 쪽, `Future` = 읽는 쪽 (한 쌍)
- **조합** — `compose`(순차), `map`/`flatMap`(변환), `recover`/`otherwise`(실패 복구), `eventually`(finally)
- **조정** — `Future.all`(모두 성공), `Future.any`(하나만), `Future.join`(모두 완료 대기)
- **CompletionStage 상호운용** — `toCompletionStage()` / `Future.fromCompletionStage()`
- Vert.x 5에서는 콜백 오버로드가 사라져 **모든 비동기 API가 Future 반환**

### 공식 문서
- [Future results](https://vertx.io/docs/vertx-core/java/#_future_results)
- [Future composition](https://vertx.io/docs/vertx-core/java/#_future_composition)
- [Future coordination](https://vertx.io/docs/vertx-core/java/#_future_coordination)
- [CompletionStage interoperability](https://vertx.io/docs/vertx-core/java/#_completionstage_interoperability)

### 과제
1. 파일 읽기 → 파싱 → 저장을 `compose` 체인으로 연결
2. 서로 다른 3개의 비동기 작업을 `Future.all`로 병렬 실행하고 결과를 한 번에 수집
3. 실패하는 Future에 `recover`로 기본값 fallback 적용
4. 콜백 중첩 버전과 `compose` 버전을 나란히 작성해 가독성 비교

### 완료 조건
- [ ] `compose`와 `map`의 차이를 설명할 수 있다
- [ ] `all` / `any` / `join`의 실패 처리 차이를 안다

</details>

## 03. Vert.x Web

**목표** — Router로 REST API를 구성하고, 핸들러 체인과 에러 처리를 이해한다.

<details>
<summary>상세 보기</summary>

### 핵심 개념
- **Router / Route** — 경로·메서드·MIME 타입 기반 매칭, **등록 순서가 곧 우선순위**
- **핸들러 체인** — `next()`로 다음 핸들러 위임 (Servlet Filter와 유사하지만 비동기)
- **BodyHandler** — 요청 본문 수집. 필요한 라우트에만 붙이는 게 원칙
- **Sub Router** — 기능별 라우터 분리 후 마운트
- **실패 처리** — `failureHandler`, `route().last()`, 상태 코드 매핑

### 공식 문서
- [Vert.x Web 매뉴얼](https://vertx.io/docs/vertx-web/java/)
- [핸들러와 next()](https://vertx.io/docs/vertx-web/java/#_handling_requests_and_calling_the_next_handler)
- [라우트 순서](https://vertx.io/docs/vertx-web/java/#_route_order) · [Sub Router](https://vertx.io/docs/vertx-web/java/#_sub_routers)
- [Request body 처리](https://vertx.io/docs/vertx-web/java/#_request_body_handling) · [에러 처리](https://vertx.io/docs/vertx-web/java/#_error_handling)
- [Web Client](https://vertx.io/docs/vertx-web-client/java/) — 테스트/외부 호출용

### 과제
1. 메모리 기반 CRUD API 5종 (`GET /items`, `GET /items/:id`, `POST`, `PUT`, `DELETE`)
2. 요청 로깅 핸들러를 체인 앞단에 추가
3. 존재하지 않는 id에 404, 잘못된 JSON에 400을 반환하는 `failureHandler` 작성
4. `/api/v1`로 Sub Router 분리

### 완료 조건
- [ ] 라우트 등록 순서 때문에 생기는 버그를 재현하고 고쳐봤다
- [ ] `end()`를 두 번 호출하면 왜 예외가 나는지 안다

</details>

## 04. EventBus

**목표** — Verticle 간 결합도를 낮추는 메시징을 이해하고, 요청-응답 패턴을 구현한다.

<details>
<summary>상세 보기</summary>

### 핵심 개념
- **주소(address)** — 단순 문자열. 발신자는 수신자를 모름
- **send** (1:1, 라운드로빈) vs **publish** (1:N 브로드캐스트) vs **request** (응답 기대)
- **MessageCodec** — 기본 지원은 `JsonObject`, `String`, 기본 타입, `Buffer`. POJO는 코덱 등록 필요
- **DeliveryOptions** — 타임아웃, 헤더, 코덱 지정
- 로컬 EventBus는 클러스터링만 켜면 **코드 변경 없이 분산 EventBus**가 됨 → 12단계로 연결

### 공식 문서
- [The Event Bus](https://vertx.io/docs/vertx-core/java/#event_bus) · [이론](https://vertx.io/docs/vertx-core/java/#_the_theory)
- [Event Bus API](https://vertx.io/docs/vertx-core/java/#_the_event_bus_api)
- [Event Bus 설정](https://vertx.io/docs/vertx-core/java/#_configuring_the_event_bus)
- [JsonObject / JsonArray](https://vertx.io/docs/vertx-core/java/#_json)

### 과제
1. HTTP Verticle과 처리 Verticle을 분리하고 `request`로 통신
2. 같은 주소에 컨슈머 3개를 붙여 `send`의 라운드로빈, `publish`의 브로드캐스트 차이 관찰
3. 응답하지 않는 컨슈머에 타임아웃 걸어 실패 처리
4. 커스텀 POJO용 `MessageCodec` 등록

### 완료 조건
- [ ] `send`와 `publish`를 상황에 맞게 고를 수 있다
- [ ] EventBus 통신이 Spring의 DI 호출과 무엇이 다른지 설명할 수 있다

</details>

---

# 중급

## 05. 설정과 로깅

**목표** — 하드코딩된 포트를 걷어내고, 환경별 설정과 로깅 체계를 갖춘다.

<details>
<summary>상세 보기</summary>

### 핵심 개념
- `config()` — Verticle에 주입되는 `JsonObject` (Spring의 `@Value` 격)
- **vertx-config** — file / env / sys props / k8s 등 여러 소스를 우선순위로 병합
- **로깅** — Vert.x는 SLF4J·Log4j2·JUL 위임. `vertx.logger-delegate-factory-class-name`
- 1단계에서 겪은 **포트 하드코딩 문제**를 여기서 해결

### 공식 문서
- [Vert.x Config 매뉴얼](https://vertx.io/docs/vertx-config/java/)
- [Verticle에 설정 전달](https://vertx.io/docs/vertx-core/java/#_passing_configuration_to_a_verticle)
- [환경 변수 접근](https://vertx.io/docs/vertx-core/java/#_accessing_environment_variables_in_a_verticle)
- [랜덤 포트로 listen](https://vertx.io/docs/vertx-core/java/#_listening_on_a_random_port) — 테스트에서 유용

### 과제
1. 포트를 `config().getInteger("port", 8888)`로 외부화
2. `conf.json` + 환경 변수 오버라이드 체인 구성
3. 테스트에서는 포트 `0`(랜덤)으로 띄우고 실제 포트를 조회
4. SLF4J + Logback 연결

### 완료 조건
- [ ] 같은 코드가 설정만 바꿔 다른 포트로 뜬다
- [ ] 1단계의 포트 충돌 테스트 실패가 사라졌다

</details>

## 06. 리액티브 SQL 클라이언트

**목표** — JDBC를 쓰지 않고 논블로킹으로 DB를 다룬다.

<details>
<summary>상세 보기</summary>

### 핵심 개념
- **왜 JDBC를 쓰면 안 되는가** — JDBC API는 근본적으로 블로킹 → 이벤트 루프 위반
- `Pool` — 커넥션 풀. `preparedQuery(...).execute(Tuple.of(...))`
- `RowSet<Row>` 순회, `Tuple` 바인딩 (SQL 인젝션 방지)
- **트랜잭션** — `withTransaction`으로 커밋/롤백 자동화
- **SQL Templates** — 이름 있는 파라미터 + POJO 매핑

### 공식 문서
- [Reactive PostgreSQL Client](https://vertx.io/docs/vertx-pg-client/java/)
- [SQL Client Templates](https://vertx.io/docs/vertx-sql-client-templates/java/)
- [전체 문서 목록](https://vertx.io/docs/) — MySQL, MSSQL, DB2, Oracle 클라이언트도 여기서

### 과제
1. Docker로 PostgreSQL 띄우고 Pool 연결
2. 3단계 CRUD API의 저장소를 메모리 → DB로 교체
3. `withTransaction`으로 두 테이블 동시 갱신, 중간 실패 시 롤백 확인
4. JDBC 버전과 비교해 동시 요청 처리량 측정

### 완료 조건
- [ ] 블로킹 JDBC와 리액티브 클라이언트의 스레드 사용 차이를 측정으로 보였다
- [ ] `Tuple` 바인딩과 문자열 연결의 차이를 안다

</details>

## 07. 블로킹 코드 다루기

**목표** — 어쩔 수 없는 블로킹 코드(레거시 라이브러리, 파일 암호화 등)를 안전하게 격리한다.

<details>
<summary>상세 보기</summary>

### 핵심 개념
- `executeBlocking` — 워커 풀로 위임. `ordered` 플래그의 의미
- **Worker Verticle** — `ThreadingModel.WORKER`. 워커 풀에서 실행되며 여전히 단일 스레드 보장
- **전용 워커 풀** — 특정 작업이 공용 풀을 고갈시키지 않도록 분리
- `BlockedThreadChecker` 튜닝 — `setBlockedThreadCheckInterval`, `setMaxEventLoopExecuteTime`
- 언제 워커를, 언제 가상 스레드를 쓰는가 → 11단계와 비교

### 공식 문서
- [Running blocking code](https://vertx.io/docs/vertx-core/java/#blocking_code)
- [Worker verticles](https://vertx.io/docs/vertx-core/java/#worker_verticles)
- [Verticle worker pool](https://vertx.io/docs/vertx-core/java/#_verticle_worker_pool)
- [Web: blocking handler](https://vertx.io/docs/vertx-web/java/#_using_blocking_handlers)

### 과제
1. 1단계의 `Thread.sleep` 핸들러를 `executeBlocking`으로 감싸 다른 요청이 안 막히는지 확인
2. 같은 작업을 Worker Verticle로 옮겨 구현
3. `ordered=true/false` 차이를 로그 순서로 관찰
4. 전용 워커 풀을 만들어 공용 풀과 격리

### 완료 조건
- [ ] `executeBlocking`과 Worker Verticle의 선택 기준을 말할 수 있다
- [ ] 워커 풀도 고갈될 수 있다는 걸 재현해봤다

</details>

## 08. 테스트

**목표** — 비동기 코드를 신뢰성 있게 테스트한다.

<details>
<summary>상세 보기</summary>

### 핵심 개념
- **왜 비동기 테스트가 어려운가** — 단언 실행 전에 테스트 메서드가 끝나버림
- `VertxTestContext` — `completeNow()`, `failNow()`, `succeeding()`, `failing()`
- `Checkpoint` — 여러 비동기 단계를 모두 통과해야 성공 처리
- `@ExtendWith(VertxExtension.class)`, `@Timeout`
- WebClient로 실제 HTTP 왕복 통합 테스트

### 공식 문서
- [Vert.x JUnit 5 매뉴얼](https://vertx.io/docs/vertx-junit5/java/)
- [Web Client](https://vertx.io/docs/vertx-web-client/java/)

### 과제
1. 기존 `TestMainVerticle`을 랜덤 포트 기반으로 리팩터링
2. CRUD API 전체를 WebClient로 통합 테스트
3. `Checkpoint`로 EventBus 컨슈머 3개 수신을 모두 검증
4. 일부러 실패하는 테스트를 만들어 `failNow` 메시지 확인

### 완료 조건
- [ ] `completeNow()`를 빼먹으면 왜 타임아웃 나는지 안다
- [ ] `./mvnw clean test`가 포트 충돌 없이 항상 통과한다

</details>

## 09. 검증과 OpenAPI

**목표** — 요청을 선언적으로 검증하고, 스펙에서 라우터를 생성한다.

<details>
<summary>상세 보기</summary>

### 핵심 개념
- **Web Validation** — 파라미터/본문 스키마 검증을 핸들러 진입 전에 처리
- **JSON Schema** 기반 제약 조건
- **OpenAPI Router** — `openapi.yaml`에서 라우터 자동 생성 (스펙 우선 개발)
- Spring의 `@Valid` + springdoc과 비교

### 공식 문서
- [Web Validation](https://vertx.io/docs/vertx-web-validation/java/)
- [OpenAPI](https://vertx.io/docs/vertx-openapi/java/) *(Preview)*

### 과제
1. `POST /items`에 필수 필드·타입·길이 검증 추가
2. 검증 실패 시 어떤 필드가 왜 틀렸는지 담은 400 응답 작성
3. `openapi.yaml` 작성 후 라우터 생성 방식으로 전환

### 완료 조건
- [ ] 핸들러에서 수동 null 체크가 사라졌다

</details>

---

# 고급

## 10. 스트림과 백프레셔

**목표** — 대용량 데이터를 메모리 폭발 없이 흘려보낸다.

<details>
<summary>상세 보기</summary>

### 핵심 개념
- `ReadStream` / `WriteStream` 인터페이스
- **백프레셔** — `writeQueueFull()`, `drainHandler()`, `pause()` / `resume()` / `fetch(n)`
- `Pipe` — 백프레셔를 자동 처리하는 연결 (`pipeTo`)
- 파일 → HTTP 응답 스트리밍, 청크 전송 인코딩
- 백프레셔 없이 짜면 왜 OOM이 나는가

### 공식 문서
- [Streams](https://vertx.io/docs/vertx-core/java/#streams)
- [비동기 파일 접근](https://vertx.io/docs/vertx-core/java/#_asynchronous_files)
- [파일 시스템 API](https://vertx.io/docs/vertx-core/java/#_using_the_file_system_with_vert_x)

### 과제
1. 1GB 파일을 통째로 읽어 응답 → 힙 사용량 관찰 (실패 사례 재현)
2. 같은 작업을 `pipeTo`로 전환해 메모리 사용량 비교
3. `pause`/`fetch`로 소비 속도를 수동 제어
4. 느린 클라이언트를 시뮬레이션해 `writeQueueFull` 동작 확인

### 완료 조건
- [ ] 백프레셔 유무에 따른 메모리 그래프 차이를 직접 봤다

</details>

## 11. 가상 스레드 Verticle

**목표** — JDK 21 가상 스레드로 비동기 코드를 동기 코드처럼 쓴다.

<details>
<summary>상세 보기</summary>

### 핵심 개념
- `ThreadingModel.VIRTUAL_THREAD` — Vert.x 5의 정식 기능 (4의 Vert.x Sync 대체)
- `Future.await()` — 콜백/compose 없이 결과를 기다림. **이벤트 루프는 막히지 않음**
- 가상 스레드 안에서 진짜 블로킹(`synchronized`, 네이티브 호출)을 하면 여전히 문제
- 워커 스레드 vs 가상 스레드 선택 기준

### 공식 문서
- [Virtual thread verticles](https://vertx.io/docs/vertx-core/java/#_virtual_thread_verticles)
- [Virtual threads](https://vertx.io/docs/vertx-core/java/#virtual_threads) · [Using virtual threads](https://vertx.io/docs/vertx-core/java/#_using_virtual_threads)
- [가상 스레드에서의 블로킹](https://vertx.io/docs/vertx-core/java/#_blocking_within_a_virtual_thread_verticle)

### 과제
1. 2단계의 `compose` 체인을 `await()` 버전으로 다시 작성해 가독성 비교
2. 6단계 DB 코드를 가상 스레드 Verticle로 전환
3. 가상 스레드 안에서 `Thread.sleep`과 `Future.await`의 차이 측정
4. 세 모델(이벤트 루프 / 워커 / 가상 스레드) 처리량 벤치마크

### 완료 조건
- [ ] `await()`가 이벤트 루프를 막지 않는 이유를 설명할 수 있다

</details>

## 12. 클러스터링

**목표** — 여러 노드로 확장하고 분산 EventBus로 통신한다.

<details>
<summary>상세 보기</summary>

### 핵심 개념
- **Cluster Manager** — Hazelcast(기본) / Infinispan / Ignite / Zookeeper
- 코드 변경 없이 로컬 EventBus가 **노드 간 통신**으로 확장
- `SharedData` — LocalMap, 비동기 분산 Map, 분산 Lock, Counter
- 클러스터 형성 시 네트워크 설정(멀티캐스트, TCP 디스커버리) 함정
- **High Availability** — 노드 장애 시 Verticle 자동 재배포

### 공식 문서
- [Clustered Vert.x 생성](https://vertx.io/docs/vertx-core/java/#_creating_a_clustered_vert_x_object)
- [SharedData API](https://vertx.io/docs/vertx-core/java/#_using_the_shareddata_api)
- [비동기 공유 맵](https://vertx.io/docs/vertx-core/java/#_asynchronous_shared_maps)
- [Hazelcast Cluster Manager](https://vertx.io/docs/vertx-hazelcast/java/)

### 과제
1. 노드 2개를 띄워 클러스터 형성 확인
2. 4단계 EventBus 코드를 그대로 두고 노드 간 메시지 전달 확인
3. 분산 카운터로 노드 간 원자적 증가 구현
4. 한 노드를 죽여 HA 재배포 관찰

### 완료 조건
- [ ] "로컬과 클러스터의 코드가 같다"는 말을 직접 확인했다

</details>

## 13. 복원력 패턴

**목표** — 외부 의존성이 죽어도 서비스 전체가 무너지지 않게 만든다.

<details>
<summary>상세 보기</summary>

### 핵심 개념
- **Circuit Breaker** — closed / open / half-open 상태 전이
- 타임아웃, 재시도 횟수, 리셋 시간 튜닝
- **Fallback** — 회로가 열렸을 때의 대체 응답
- Vert.x의 서킷 브레이커는 이벤트 루프 친화적 (스레드 점유 없음)

### 공식 문서
- [Circuit Breaker](https://vertx.io/docs/vertx-circuit-breaker/java/)
- [Service Resolver](https://vertx.io/docs/vertx-service-resolver/java/)

### 과제
1. 느리게 응답하는 가짜 외부 API 작성
2. 서킷 브레이커를 걸어 상태 전이를 로그로 추적
3. Fallback 응답 구현
4. 회로가 열린 뒤 half-open으로 복구되는 과정 확인

### 완료 조건
- [ ] open/half-open 전이 조건을 설명할 수 있다

</details>

## 14. 관측성

**목표** — 운영 중인 Vert.x 앱의 내부를 들여다본다.

<details>
<summary>상세 보기</summary>

### 핵심 개념
- **Micrometer** 연동 → Prometheus 노출
- 기본 제공 메트릭 — 이벤트 루프 지연, HTTP 요청/응답, 풀 사용률, EventBus 처리량
- **분산 트레이싱** — OpenTelemetry / Zipkin
- 어떤 지표를 봐야 "이벤트 루프가 막혔다"를 알 수 있는가

### 공식 문서
- [Micrometer Metrics](https://vertx.io/docs/vertx-micrometer-metrics/java/)
- [전체 문서 목록](https://vertx.io/docs/) — Tracing 관련 모듈

### 과제
1. Prometheus 엔드포인트 노출
2. Grafana로 이벤트 루프 지연 대시보드 구성
3. 7단계 블로킹 코드를 일부러 실행해 지표 변화 관찰
4. 요청에 트레이싱 적용해 스팬 확인

### 완료 조건
- [ ] 블로킹 발생을 지표만 보고 탐지할 수 있다

</details>

## 15. 성능 튜닝

**목표** — 병목을 찾고 근거 있게 튜닝한다.

<details>
<summary>상세 보기</summary>

### 핵심 개념
- 이벤트 루프 수 / 워커 풀 크기 조정 기준
- **네이티브 트랜스포트** — Linux epoll, macOS kqueue, io_uring
- HTTP 커넥션 풀, keep-alive, HTTP/2 멀티플렉싱
- 부하 테스트 방법론 — 워밍업, 백분위(p99), 처리량 vs 지연
- 섣부른 튜닝보다 **측정 우선**

### 공식 문서
- [VertxOptions 설정](https://vertx.io/docs/vertx-core/java/#_specifying_options_when_creating_a_vertx_object)
- [HTTP1.x 풀링과 keep-alive](https://vertx.io/docs/vertx-core/java/#_http1_x_pooling_and_keep_alive)
- [Multiplexed HTTP](https://vertx.io/docs/vertx-core/java/#_multiplexed_http)
- [네트워크 활동 로깅](https://vertx.io/docs/vertx-core/java/#tcp_logging_network_activity)

### 과제
1. 부하 도구(k6, wrk, hey 중 택1)로 기준선 측정
2. 인스턴스 수를 1→2→4→8로 늘리며 처리량 곡선 기록
3. 네이티브 트랜스포트 활성화 전후 비교
4. p99 지연이 튀는 지점의 원인 규명

### 완료 조건
- [ ] 인스턴스를 무작정 늘려도 처리량이 안 오르는 지점을 찾았다

</details>

## 16. 배포

**목표** — 실행 가능한 산출물로 패키징한다.

<details>
<summary>상세 보기</summary>

### 핵심 개념
- **Fat jar** — maven-shade-plugin. `ServicesResourceTransformer`가 필요한 이유
- **`VertxApplication`** — Vert.x 5의 새 진입점 (`io.vertx.core.Launcher`는 deprecated)
- Docker 이미지 최적화 — 레이어 분리, JVM 플래그
- **GraalVM Native Image** — 기동 시간/메모리 개선과 리플렉션 제약
- 그레이스풀 셧다운

### 공식 문서
- [Vert.x 5 마이그레이션 — Launcher 변경](https://vertx.io/docs/guides/vertx-5-migration-guide/)
- [Vert.x 종료 처리](https://vertx.io/docs/vertx-core/java/#_causing_vert_x_to_exit)
- [Graceful shutdown](https://vertx.io/docs/vertx-core/java/#_connection_shutdown)

### 과제
1. `./mvnw clean package`로 fat jar 생성 후 `java -jar`로 실행
2. Dockerfile 작성 및 컨테이너 실행
3. SIGTERM 수신 시 진행 중 요청을 마치고 종료하도록 구현
4. (도전) GraalVM native image 빌드

### 완료 조건
- [ ] 빌드 산출물 하나로 어디서든 실행된다

</details>

---

## 산출물 규칙

```
study-vertx/
├── CURRICULUM.md                       ← 이 파일 (전체 지도)
├── docs/
│   ├── TEMPLATE.md                     ← 학습노트 양식
│   └── 01-event-loop-verticle.md       ← 단계별 학습노트 = 블로그 초안
└── src/main/java/com/example/study_vertx/
    ├── step01_eventloop/
    ├── step02_future/
    └── ...
```

- **코드** — 단계마다 `stepNN_*` 패키지에 작성
- **학습노트** — `docs/NN-제목.md`. 배운 것 + 삽질 기록 + 공식문서 인용
- **블로그** — 학습노트를 다듬어 발행. 발행 후 위 표에 링크 추가
- **커밋** — 단계 완료 시 `feat(step01): 이벤트 루프와 Verticle` 형식
