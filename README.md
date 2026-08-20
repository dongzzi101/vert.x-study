# study-vertx

Eclipse Vert.x 학습 저장소. 기초부터 고급까지 단계별로 직접 구현하며 정리합니다.

**[📋 전체 커리큘럼 보기 → CURRICULUM.md](./CURRICULUM.md)**

## 환경

| | |
|---|---|
| Vert.x | 5.1.6 |
| Java | 21 (target) |
| 빌드 | Maven Wrapper |
| 테스트 | JUnit 5 + vertx-junit5 |

> Vert.x 5는 4와 API가 크게 다릅니다(콜백 제거, `VerticleBase`, `VertxApplication`).
> 검색으로 나오는 4.x 자료와 헷갈리지 않도록 [마이그레이션 가이드](https://vertx.io/docs/guides/vertx-5-migration-guide/)를 참고하세요.

## 구조

```
├── CURRICULUM.md   전체 학습 로드맵 (16단계)
├── docs/           단계별 학습노트 (= 블로그 초안)
└── src/main/java/com/example/study_vertx/
    └── stepNN_*/   단계별 실습 코드
```

## 실행

```bash
./mvnw clean test                  # 테스트
./mvnw clean compile exec:java     # 실행
./mvnw clean package               # fat jar 생성
java -jar target/study-vertx-1.0.0-SNAPSHOT-fat.jar
```

## 학습 기록

| 단계 | 주제 | 노트 | 블로그 |
|:---:|---|:---:|:---:|
| 01 | 이벤트 루프와 Verticle | - | - |

## 참고

- [Vert.x 공식 문서](https://vertx.io/docs/) · [Core 매뉴얼](https://vertx.io/docs/vertx-core/java/) · [Javadoc](https://vertx.io/docs/apidocs/)
- [vertx-examples](https://github.com/vert-x3/vertx-examples) · [Vert.x Discord](https://discord.gg/6ry7aqPWXy)
