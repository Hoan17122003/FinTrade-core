# Technology Radar Và Roadmap 2026 Cho FinTradeCore

> **Snapshot:** 2026-07-12 (Asia/Bangkok). Tài liệu này tách rõ **AS-IS trong repository**, **stable/BOM chính thức tại ngày snapshot** và **TARGET được đề xuất**. Một phiên bản “mới nhất” không tự động trở thành phiên bản nên đưa ngay vào production.

## 1. Kết luận điều hành

FinTradeCore hiện phù hợp nhất với hướng **modular monolith trên Java 21 + Spring MVC + JPA + một relational database**. Repository chưa có bằng chứng về tải, số team hay yêu cầu deploy độc lập đủ mạnh để trả chi phí của microservices, Kafka, reactive end-to-end hoặc multi-database. Việc ưu tiên đúng lúc này là làm chắc financial truth, schema migration, security, test trên database thật, observability và recovery.

Đề xuất ngắn gọn:

1. **Không đổi Java và Spring Boot cùng một lần.** Nâng patch `Spring Boot 4.0.6 → 4.0.7`, tạo baseline xanh, sau đó thử `4.1.0` trong thay đổi riêng. Giữ Java 21 trong hai bước này.
2. **Java 25 là LTS đích để đánh giá**, không phải thay đổi P0. Chỉ chuyển sau khi JDBC driver, APM/agent, image base, CI, build plugin, hiệu năng và quy trình hỗ trợ production được chứng nhận. Java 26 là non-LTS; không dùng làm runtime production mặc định.
3. **Để Spring Boot BOM quản lý dependency.** Không nâng riêng Spring Framework, Security, Data, Hibernate, Kafka client, Micrometer hay OpenTelemetry chỉ vì upstream có bản mới hơn.
4. **Thay `ddl-auto: update` bằng migration được review và `ddl-auto: validate`.** Giữ `open-in-view: false`, vì đây đã là lựa chọn tốt cho API service.
5. **Thay H2-as-proof bằng Testcontainers + đúng MySQL version production** cho integration test quan trọng. H2 vẫn có thể dùng cho test rất hẹp, nhưng không chứng minh SQL, lock, isolation, index hay migration của MySQL.
6. **Thêm Spring Security, Actuator/Micrometer và audit controls trước khi mở API thật.** Với API bearer-token, dùng OAuth 2.0 Resource Server, xác thực cả `iss`, chữ ký, thời hạn và `aud`; không tin `userId` do client gửi thay identity đã xác thực.
7. **Chỉ đưa Kafka khi có nhu cầu async đo được.** Khi đã có database + Kafka, dùng transactional outbox/CDC và idempotent consumer; Kafka EOS không biến một database transaction và một Kafka transaction thành một atomic transaction chung.
8. **Ưu tiên Spring Modulith để kiểm tra boundary trước microservices.** Tách service khi có ownership, scaling, fault isolation và deployment independence thực sự.

```mermaid
flowchart LR
    A[P0: correctness + security<br/>migration, test DB thật] --> B[P1: production foundation<br/>observability, resilience, modulith]
    B --> C[P2: controlled scale<br/>outbox, Kafka nếu có trigger]
    C --> D[P3: selective distribution<br/>tách service theo bằng chứng]
```

## 2. Cách đọc radar

### 2.1 Bốn trạng thái

| Trạng thái | Nghĩa trong tài liệu này |
| --- | --- |
| **Adopt** | Có thể chọn làm mặc định khi capability đó thực sự cần; vẫn phải có test, security review và owner. |
| **Trial** | Chạy thử có scope, số đo, success/failure criteria và đường rollback; chưa nhân rộng. |
| **Assess** | Nghiên cứu/PoC trước; chưa có đủ bằng chứng để đưa vào delivery path. |
| **Hold** | Không đưa mới vào kiến trúc hiện tại. Không nhất thiết công nghệ xấu; cost hoặc fit không đúng bối cảnh. |

`Adopt` trong radar là **khuyến nghị**, không có nghĩa dependency đã tồn tại trong repository. `AS-IS` chỉ được ghi khi quan sát thấy trong code, build hoặc config.

### 2.2 Bốn quy mô tham chiếu

| Mã | Quy mô | Đặc trưng quyết định |
| --- | --- | --- |
| **S0 — học tập/PoC** | 1–3 người, dữ liệu giả, không có tiền thật, ưu tiên vòng phản hồi nhanh. |
| **S1 — modular monolith production** | 1–2 team, một vùng triển khai, tải vừa, một database chính, cần vận hành và audit nghiêm túc. |
| **S2 — regulated multi-team** | Nhiều team/domain, tiền thật, HA/DR, audit/compliance, nhiều integration và tải đã đo được. |
| **S3 — distributed platform** | Nhiều bounded context có ownership độc lập, high throughput, deploy độc lập và platform engineering trưởng thành. |

Quy mô không được suy ra chỉ từ số request. Một hệ thống ít TPS nhưng chuyển tiền thật vẫn cần control ở mức S2; ngược lại, một API đọc nhiều TPS không tự động cần microservices.

## 3. Inventory: repository hiện có và hệ sinh thái stable

### 3.1 Direct dependency và cấu hình AS-IS

| Hạng mục | Repository hiện tại | Bằng chứng | Nhận định |
| --- | --- | --- | --- |
| Java toolchain | **21** | `build.gradle` | LTS, được Spring Boot 4.0/4.1 hỗ trợ; chưa có lý do khẩn cấp phải đổi. |
| Spring Boot plugin | **4.0.6** | `build.gradle` | Một patch sau đó là `4.0.7` đã có trong dòng 4.0; nên patch trước khi đánh giá 4.1. |
| Gradle wrapper | **9.4.1** | `gradle/wrapper/gradle-wrapper.properties` | Nằm trong dải Gradle 9.x mà Boot 4.1 hỗ trợ. |
| Dependency management plugin | **1.1.7** | `build.gradle` | Đang import dependency management từ Boot; không pin các transitive dependency. |
| Web stack | `spring-boot-starter-webmvc` | `build.gradle` | Servlet/Spring MVC phù hợp với JPA/JDBC blocking hiện tại. |
| Persistence | `spring-boot-starter-data-jpa` | `build.gradle` | Local transaction trên một relational database. |
| Validation | `spring-boot-starter-validation` | `build.gradle` | Chỉ bảo vệ shape/boundary; invariant tài chính vẫn thuộc domain/application. |
| OpenAPI | springdoc **3.0.2** | `build.gradle` | Version được khai báo trực tiếp; phải test compatibility khi đổi Boot minor/Jackson. |
| Runtime database driver | MySQL Connector/J, không pin version | `build.gradle` | Boot 4.0.6 đang resolve `9.7.0`. |
| Test database | H2, không pin version | `build.gradle` | Boot 4.0.6 đang resolve `2.4.240`; đang chạy `MODE=MySQL` nhưng không thay thế MySQL thật. |
| Unit/integration framework | `spring-boot-starter-test` | `build.gradle` | Đang resolve JUnit Jupiter `6.0.3`; hiện có `@SpringBootTest`. |
| Schema lifecycle | `ddl-auto: update` | `application.yaml` | **Không phù hợp production**: không có migration history/review/rollback contract. |
| JPA request lifecycle | `open-in-view: false` | `application.yaml` | Giữ nguyên; ép fetch/transaction boundary rõ ràng. |
| Security | Chưa có | build/source scan | Không được mở endpoint production trước khi có authentication/authorization. |
| Observability | Chưa có Actuator/exporter | build/source scan | `micrometer-observation` chỉ là transitive; chưa tạo production telemetry. |
| Event/messaging | Chưa có | build/source scan | Không nên thêm Kafka chỉ để “giống microservice”. |
| Migration tool | Chưa có Flyway/Liquibase | build/source scan | P0 gap. |
| Real-backend test | Chưa có Testcontainers | build/source scan | P0/P1 gap tùy môi trường CI. |

Các version transitive ở trên được xác nhận bằng Gradle `dependencies`/`dependencyInsight` tại snapshot, không được đọc từ assumption.

### 3.2 Một số transitive version đang resolve

| Thành phần | AS-IS resolve bởi Boot 4.0.6 | Ý nghĩa |
| --- | ---: | --- |
| Spring Framework | `7.0.7` | Không khai báo trực tiếp. |
| Spring Data JPA | `4.0.5` | Không khai báo trực tiếp. |
| Hibernate ORM | `7.2.12.Final` | Không khai báo trực tiếp. |
| Micrometer Observation | `1.16.5` | Có trên classpath qua Spring Context, nhưng chưa có metrics/traces pipeline. |
| MySQL Connector/J | `9.7.0` | Do Boot BOM chọn. |
| H2 | `2.4.240` | Chỉ test runtime. |
| JUnit Jupiter | `6.0.3` | Do Boot BOM/JUnit BOM chọn. |

Không copy các số này thành version literal trong `dependencies`. Cách an toàn là nâng Spring Boot patch/minor, đọc release notes rồi để BOM cung cấp một tập đã được kiểm thử cùng nhau.

### 3.3 Snapshot stable chính thức ngày 2026-07-12

| Capability | Stable/BOM chính thức tại snapshot | So với repo | TARGET có điều kiện |
| --- | --- | --- | --- |
| Java | Java **25 LTS**; Java **26** là non-LTS | Repo Java 21 LTS | Giữ 21 trong P0/P1; chứng nhận 25 ở lane riêng. Hold 26 cho production. |
| Spring Boot | **4.1.0** là dòng GA hiện tại; **4.0.7** là patch 4.0 tương ứng | Repo 4.0.6 | `4.0.7` trước, rồi trial `4.1.0`; không đổi Java cùng lúc. |
| Boot runtime matrix | Java 17–26; Spring Framework **7.0.8+**; Gradle 8.14+/9.x | Java 21/Gradle 9.4.1 phù hợp | Không có blocker từ toolchain hiện tại. |
| Spring Framework | Boot 4.1 BOM: **7.0.8** | Repo resolve 7.0.7 | Đi cùng Boot, không pin riêng. |
| Spring Security | **7.1.0** | Chưa dùng | Adopt starter do Boot quản lý. Authorization Server đã nhập vào Security 7. |
| Spring Data JPA | **4.1.0** | Repo 4.0.5 | Đi cùng Boot 4.1, test query/locking/mapping. |
| Hibernate ORM | Boot 4.1 BOM: **7.4.1.Final** | Repo 7.2.12.Final | Không override; regression test SQL, schema, locking và serialization. |
| Spring Cloud | release train **2025.1.2** tương thích Boot 4.0.7 và 4.1.0 | Chưa dùng | Chỉ import `spring-cloud-dependencies` khi thật sự dùng Cloud module. |
| Spring for Apache Kafka | Boot 4.1 BOM: **4.1.0** | Chưa dùng | Chỉ thêm sau ADR async/event. |
| Kafka client | Boot 4.1 BOM: **4.2.1** | Chưa dùng | Bám Boot BOM dù broker mới hơn. |
| Kafka broker | Apache Kafka **4.3.1** là release được support mới nhất | Chưa dùng | Version broker là quyết định platform riêng, phải test matrix client/broker. |
| Micrometer | Boot 4.1 BOM: **1.17.x** | Repo transitive 1.16.5 | Dùng Actuator/Observation; không thêm tag high-cardinality. |
| Micrometer Tracing | Boot 4.1 BOM: **1.7.x** | Chưa dùng | Dùng khi export trace qua OTLP. |
| OpenTelemetry Java | Boot 4.1 BOM: **1.62.x** | Chưa dùng | Con số này là **Boot-managed**, không khẳng định latest upstream. |
| Testcontainers | Boot 4.1 BOM: **2.0.5** | Chưa dùng | Adopt cho MySQL/Kafka integration; lưu ý breaking changes 2.x. |
| JUnit | Boot 4.0/4.1 BOM: **6.0.3** | Repo đã resolve 6.0.3 | Không pin riêng. |
| Spring Modulith | **2.1** | Chưa dùng | Trial/Adopt để verify module boundary trước khi tách service. |

Ba loại “version mới” phải được phân biệt:

- **Upstream latest:** bản mới nhất của chính dự án, ví dụ Kafka broker 4.3.1.
- **Boot-managed:** bản Spring Boot BOM chọn, ví dụ Kafka client 4.2.1 và OpenTelemetry 1.62.x trong Boot 4.1. Đây thường là lựa chọn đúng cho application.
- **Organization-approved:** bản đã qua security, compatibility, performance, DR và support review. Production phải theo lớp này; nó có thể chậm hơn upstream.

## 4. Radar theo quy mô

### 4.1 Runtime, build và application architecture

| Lựa chọn | S0 | S1 | S2 | S3 | Ghi chú quyết định |
| --- | --- | --- | --- | --- | --- |
| Java 21 cho repository hiện tại | **Adopt** | **Adopt** | **Adopt** | **Adopt** | LTS, ổn định; không cần nâng chỉ vì có LTS mới. |
| Java 25 LTS | **Trial** | **Trial** | **Assess** | **Assess** | Greenfield có thể Adopt sau certification; brownfield tách khỏi Boot upgrade. |
| Java 26 non-LTS runtime production | **Trial** chỉ local/CI | **Hold** | **Hold** | **Hold** | Dùng CI compatibility lane nếu muốn phát hiện sớm, không làm prod baseline. |
| Spring Boot 4.0.7/4.1.x supported patch | **Adopt** | **Adopt** | **Adopt** | **Adopt** | Luôn chọn patch đang support; kiểm thử trước rollout. |
| Override riêng Framework/Data/Hibernate | **Hold** | **Hold** | **Hold** | **Hold** | Chỉ exception cho CVE với ADR, matrix test và thời hạn gỡ override. |
| Spring MVC + JPA/JDBC | **Adopt** | **Adopt** | **Adopt** | **Adopt** theo service | Fit với workload blocking và transaction hiện tại. |
| Virtual threads | **Assess** | **Trial** | **Trial** | **Trial** | Đo throughput, pinning, DB pool và downstream limits; không tự giảm latency. |
| WebFlux cho core đang dùng JPA | **Assess** | **Hold** | **Hold** | **Assess** theo service | Blocking JPA trên event loop làm mất lợi ích reactive. |
| Spring Modulith | **Trial** | **Adopt** | **Adopt** | **Adopt** trong từng service/module | Verify cycle, API-only access và allowed dependencies. |
| Microservices ngay cho FinTradeCore | **Hold** | **Hold** | **Assess** | **Adopt** có chọn lọc | Chỉ tách bounded context có owner/SLO/data/deploy độc lập. |
| GraalVM native image cho core ledger/order | **Assess** | **Hold** | **Assess** | **Trial** theo workload | Chỉ khi startup/memory là constraint đo được; test reflection, ORM, agent và recovery. |

### 4.2 Data, event và consistency

| Lựa chọn | S0 | S1 | S2 | S3 | Ghi chú quyết định |
| --- | --- | --- | --- | --- | --- |
| MySQL hiện tại + migration versioned | **Adopt** | **Adopt** | **Adopt** nếu đáp ứng SLO | **Adopt** theo bounded context | Không đổi DB vì xu hướng; benchmark, isolation và operational skill mới quyết định. |
| Flyway hoặc Liquibase | **Trial** | **Adopt** | **Adopt** | **Adopt** | Chọn một; migration forward-compatible với rolling deployment. |
| `ddl-auto: update` production | **Hold** | **Hold** | **Hold** | **Hold** | Thay bằng migration + `validate`. |
| H2 làm bằng chứng tương thích MySQL | **Hold** | **Hold** | **Hold** | **Hold** | Có thể giữ cho unit-like test không phụ thuộc dialect. |
| Testcontainers với đúng DB engine/version | **Trial** | **Adopt** | **Adopt** | **Adopt** | Test migration, SQL, lock, isolation và constraint thật. |
| Kafka cho mọi thay đổi state | **Hold** | **Assess** | **Trial** khi có trigger | **Adopt** theo event contract | Không biến local call thành network hop nếu không có giá trị. |
| Transactional outbox + CDC | **Assess** | **Assess** | **Adopt** khi DB→event critical | **Adopt** khi DB→event critical | Consumer vẫn phải idempotent; event ID và aggregate key bắt buộc. |
| Kafka EOS thay atomicity DB+Kafka | **Hold** | **Hold** | **Hold** | **Hold** | EOS chỉ bao phủ Kafka read-process-write trong transaction Kafka. |
| Distributed XA/2PC giữa services | **Hold** | **Hold** | **Hold** mặc định | **Hold** mặc định | Ưu tiên local transaction, outbox, saga và reconciliation. |
| CQRS/event sourcing toàn hệ thống | **Hold** | **Hold** | **Assess** theo domain | **Trial** theo domain | Ledger append-only không đồng nghĩa mọi aggregate phải event sourced. |

### 4.3 Security, reliability và observability

| Lựa chọn | S0 | S1 | S2 | S3 | Ghi chú quyết định |
| --- | --- | --- | --- | --- | --- |
| Spring Security Resource Server | **Trial** | **Adopt** | **Adopt** | **Adopt** | Validate signature, `iss`, `exp`/`nbf`, `aud`, algorithm và clock skew. |
| Tự xây Authorization Server | **Hold** | **Assess** | **Assess** | **Trial** nếu là platform capability | Managed/enterprise IdP thường giảm key/session/MFA/fraud burden. |
| FAPI 2.0 profile | **Hold** | **Assess** | **Adopt** nếu open-banking/high-risk API | **Adopt** nếu scope yêu cầu | Tuân profile đầy đủ; framework feature không bằng chứng nhận conformance. |
| Method security + policy test | **Assess** | **Adopt** | **Adopt** | **Adopt** | `@EnableMethodSecurity` không tự bật chỉ vì có starter. |
| Actuator + Micrometer | **Trial** | **Adopt** | **Adopt** | **Adopt** | Chỉ expose endpoint cần thiết; management endpoint phải được bảo vệ. |
| OTLP qua OpenTelemetry Collector | **Assess** | **Trial** | **Adopt** | **Adopt** | Collector phụ trách buffer/retry/redaction/routing; TLS và auth bắt buộc. |
| Chồng Micrometer auto-instrumentation và OTel agent trùng scope | **Hold** | **Hold** | **Hold** | **Hold** | Chọn một owner cho mỗi instrumentation để tránh duplicate spans/metrics. |
| Resilience4j/Spring Cloud CircuitBreaker | **Assess** | **Adopt** khi gọi external | **Adopt** | **Adopt** | Deadline trước, bounded retry sau; không retry business rejection. |
| Retry mọi POST tài chính | **Hold** | **Hold** | **Hold** | **Hold** | Chỉ retry operation idempotent hoặc có idempotency key và outcome protocol rõ. |
| High-cardinality business ID làm metric label | **Hold** | **Hold** | **Hold** | **Hold** | Account/order/user ID chỉ phù hợp trace/log đã scrub, không phải metric tag. |

### 4.4 Cloud-native, delivery và testing

| Lựa chọn | S0 | S1 | S2 | S3 | Ghi chú quyết định |
| --- | --- | --- | --- | --- | --- |
| OCI image bằng Buildpacks/layered Dockerfile | **Trial** | **Adopt** | **Adopt** | **Adopt** | Pin builder/base digest theo security policy; tạo SBOM/signature. |
| Kubernetes | **Hold** | **Assess** | **Trial/Adopt** nếu có platform | **Adopt** nếu platform trưởng thành | Không dùng K8s để bù thiếu observability/runbook. |
| Eureka trên Kubernetes theo mặc định | **Hold** | **Hold** | **Hold** | **Assess** | K8s DNS/service discovery thường đủ; chỉ thêm khi có yêu cầu portability cụ thể. |
| Spring Cloud Config trên Kubernetes theo mặc định | **Hold** | **Assess** | **Assess** | **Assess** | ConfigMap/volume + secret manager có thể đủ; quyết định theo governance. |
| Vault/dynamic secrets hoặc managed secret service | **Assess** | **Trial** | **Adopt** | **Adopt** | Ưu tiên workload identity/Kubernetes auth; không nhúng static token. |
| Test pyramid + test slice | **Adopt** | **Adopt** | **Adopt** | **Adopt** | Domain unit → slice → real-backend integration → contract → E2E hẹp. |
| Testcontainers reusable mode trong CI | **Hold** | **Hold** | **Hold** | **Hold** | Reuse vẫn experimental; dễ làm test phụ thuộc state. |
| Spring Cloud Contract/contract test | **Assess** | **Assess** | **Adopt** khi có service/provider boundary | **Adopt** | Không cần contract broker nếu chưa có consumer/provider độc lập. |

## 5. Decision matrix: chọn theo trigger, không theo xu hướng

| Quyết định | Chọn khi | Không chọn khi | Proof trước production |
| --- | --- | --- | --- |
| **Java 21 → 25** | Cần support runway mới, performance/JVM feature có giá trị, toàn bộ toolchain đã certify | Chỉ vì “25 lớn hơn 21”; đang đồng thời nâng Boot/ORM | CI matrix 21/25, unit+integration+load/soak, agent/APM, container, JDBC, GC và rollback image. |
| **Boot 4.0.7 → 4.1.x** | Cần supported current minor/feature/fix, dependency matrix xanh | Chưa xử lý deprecation/regression hoặc không có real-DB test | Release notes, dependency diff/SBOM, API/serialization snapshots, SQL/lock tests, canary. |
| **MVC + platform threads** | Blocking JPA/JDBC, tải vừa, simplicity quan trọng | Thread/connection utilization là bottleneck đã đo | Load profile production-like, pool saturation, timeout budget. |
| **MVC + virtual threads** | Nhiều blocking I/O đồng thời, thread footprint là bottleneck | DB/downstream pool mới là bottleneck; code lạm dụng `ThreadLocal` | JFR, pinning check, concurrency limits, DB pool, p99 và heap. |
| **WebFlux** | Chuỗi I/O end-to-end non-blocking, streaming/backpressure có giá trị | Core vẫn gọi JPA/JDBC/blocking SDK | BlockHound/static review, event-loop saturation, end-to-end benchmark. |
| **Modular monolith** | Invariant còn cần local ACID, team chưa cần deploy độc lập | Một module đã có owner/SLO/scale/deploy hoàn toàn khác và coupling đã được cắt | Modulith verification, package/API rules, module integration tests. |
| **Microservice extraction** | Boundary, data ownership, fault isolation và deploy independence đã chứng minh | Chỉ muốn “scale” chung chung hoặc né refactor module | ADR, service SLO/on-call, contract, outbox/saga, DR, cost và migration/rollback plan. |
| **Synchronous HTTP** | Cần kết quả ngay, latency/error semantics rõ, coupling chấp nhận được | Producer không cần chờ và consumer có thể xử lý async | Deadline, idempotency, circuit breaker, contract test. |
| **Kafka** | Fan-out, buffering, replay, decoupled throughput hoặc integration async là requirement | Chỉ có một consumer và local transaction đơn giản hơn | Event schema/compatibility, partition key, retention, replay/DLT runbook, outbox, consumer dedupe. |
| **MySQL tiếp tục** | Team vận hành tốt, feature/isolation/performance đáp ứng, migration cost không có ROI | Có requirement cụ thể MySQL không đáp ứng đã đo/kiểm chứng | Production-like load, lock/deadlock tests, backup/restore và PITR drill. |
| **Đổi sang PostgreSQL** | Có capability/operational case rõ và migration được tài trợ | Vì “fintech thường dùng PostgreSQL” | Dual-read/reconciliation plan, type/SQL/index migration, rollback, restore/load test. |
| **Managed IdP** | Identity không phải core differentiator; cần MFA/key/session lifecycle chuẩn | Regulatory/data residency/legacy protocol không đáp ứng | Threat model, tenant/key rotation, outage mode, token claims, audit/export, SLA. |
| **Spring Authorization Server** | Tổ chức thực sự sở hữu identity platform và có đội security vận hành | Chỉ cần bảo vệ vài API hoặc thiếu key/MFA/fraud/session expertise | RFC/FAPI profile review, HSM/key rotation, pen test, conformance test, incident runbook. |
| **Micrometer/Boot instrumentation** | Spring-centric app, muốn integration tự nhiên với Actuator/Observation | Agent chuẩn toàn enterprise là bắt buộc và duplication khó kiểm soát | Trace continuity, metric cardinality, overhead/load, PII redaction. |
| **OTel Java agent** | Platform cần zero-code chuẩn hóa nhiều framework/service | Native image hoặc xung đột agent; Boot instrumentation đã đủ | Agent/version/image pin, duplicate detection, startup/CPU/heap and context propagation tests. |

## 6. Versioning và compatibility: các bẫy cần chặn

### 6.1 Spring Boot BOM là compatibility contract

Spring Boot không chỉ là framework runtime; BOM của nó là tập version được chọn để chạy cùng nhau. Quy tắc cho repository:

- Starter/dependency do Boot quản lý **không ghi version**.
- Spring Framework, Spring Security, Spring Data, Hibernate, Jackson, Micrometer, Kafka client, JUnit và Testcontainers không được nâng riêng theo bot một cách mù quáng.
- Một override khẩn cấp vì CVE phải có ADR ngắn: CVE, version override, compatibility test, owner và ngày gỡ override.
- Lưu dependency report/SBOM trước và sau upgrade để review thay đổi transitive, không chỉ nhìn dòng plugin Boot.

Ví dụ **BLUEPRINT sau khi đã hoàn thành gate nâng Boot 4.1**, không phải diff cần áp dụng ngay:

```groovy
plugins {
    id 'java'
    id 'org.springframework.boot' version '4.1.0'
    id 'io.spring.dependency-management' version '1.1.7'
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21) // giữ 21 khi đổi Boot
    }
}

dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-webmvc'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'
    implementation 'org.springframework.boot:spring-boot-starter-validation'

    // Chỉ thêm theo phase/ADR tương ứng; không thêm tất cả cùng lúc.
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
    implementation 'org.springframework.boot:spring-boot-starter-oauth2-resource-server'
    implementation 'org.flywaydb:flyway-core'
    implementation 'org.flywaydb:flyway-mysql'

    runtimeOnly 'com.mysql:mysql-connector-j'

    testImplementation 'org.springframework.boot:spring-boot-starter-test'
    testImplementation 'org.springframework.boot:spring-boot-testcontainers'
    testImplementation 'org.testcontainers:testcontainers-mysql'
}
```

Nếu một ngày cần Spring Cloud, import đúng release-train BOM; không ghi version từng module:

```groovy
ext {
    set('springCloudVersion', '2025.1.2')
}

dependencyManagement {
    imports {
        mavenBom "org.springframework.cloud:spring-cloud-dependencies:${springCloudVersion}"
    }
}
```

`2025.1.2` là snapshot tương thích Boot 4.0.7 và 4.1.0 tại ngày tài liệu. Khi nâng Boot về sau phải tra lại compatibility table, không giữ số này vĩnh viễn.

### 6.2 Spring Boot 4.0 → 4.1

Repository đã ở Boot 4 nên các thay đổi lớn như Spring Framework 7, Jakarta EE 11/Servlet 6.1, modularized starters và Jackson 3 đã phần lớn nằm trong baseline. Tuy vậy, minor upgrade vẫn có thể thay:

- auto-configuration conditions và property metadata;
- Hibernate/SQL generation, fetch, lock và dirty checking;
- JSON serialization/deserialization, đặc biệt custom mapper/module;
- validation/error payload;
- embedded server, graceful shutdown và TLS behavior;
- test infrastructure và mocked application context.

Dependency tree hiện cho thấy Boot dùng Jackson 3 (`tools.jackson.*`) trong khi springdoc/Swagger vẫn kéo một số Jackson 2 (`com.fasterxml.jackson.*`) artifacts. Điều đó chưa tự chứng minh có lỗi, nhưng phải có `dependencyInsight`, OpenAPI startup test và JSON contract regression trước/sau upgrade; không “sửa” bằng cách pin Jackson thủ công.

### 6.3 Java 21 → 25

Java 25 là LTS, còn Boot 4.1 hỗ trợ đến Java 26. “Chạy được” không đồng nghĩa “được production certify”. Checklist tối thiểu:

1. JDK distribution và commercial/support policy được tổ chức chấp thuận.
2. Gradle, annotation processor/Lombok, JDBC driver, bytecode agent, APM/profiler và container base hỗ trợ.
3. Unit, real-DB integration, serialization, reflection/proxy, TLS/crypto, load và soak test xanh.
4. GC/heap/direct memory, startup và p99 được so với Java 21 bằng cùng workload.
5. Image Java 21 vẫn sẵn sàng để rollback; database/event contract không phụ thuộc runtime mới.

Virtual threads là capability độc lập với việc nâng LTS. Bật `spring.threads.virtual.enabled=true` chỉ trong trial có load test. Virtual thread làm tăng khả năng phục vụ blocking I/O đồng thời, không làm database connection pool hay downstream service có thêm capacity; cũng không làm một request riêng lẻ nhanh hơn.

### 6.4 Spring Security/OAuth

Với Boot 4/Security 7:

- OAuth Authorization Server đã được tích hợp vào Spring Security; standalone Spring Authorization Server 1.5 là nhánh cuối. Nếu thực sự xây authorization server, dùng starter Boot/Security 7 được quản lý thay vì ghim standalone artifact cũ.
- Resource Server dùng `issuer-uri` để discovery/JWKS, nhưng production còn phải validate `aud`, chỉ cho phép algorithm tin cậy và định nghĩa clock skew.
- Scope mặc định được map thành authority dạng `SCOPE_*`; authorization nghiệp vụ vẫn cần policy ở service/method, không chỉ URL rule.
- `@EnableMethodSecurity` phải bật có chủ ý và phải test deny-path; starter không tự bật method security.
- Không dùng Resource Owner Password Credentials grant. Public client phải dùng Authorization Code + PKCE; high-risk/open-banking API nên theo đúng FAPI 2.0 profile, PAR và sender-constrained token (mTLS hoặc DPoP) khi scope yêu cầu.
- Không disable CSRF chỉ vì endpoint trả JSON. Quyết định dựa trên cách credential được browser gửi: cookie/session cần CSRF protection; bearer token do client đặt trong `Authorization` có threat model khác.

**BLUEPRINT**, property/claim phải được identity/security owner chốt:

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: ${OIDC_ISSUER_URI}
          audiences: ${OIDC_EXPECTED_AUDIENCE}
```

Không log access/refresh token, authorization code, session cookie, secret, KYC document hoặc đầy đủ account ID. Correlation ID không thay idempotency key và cũng không phải authorization evidence.

### 6.5 JPA/Hibernate và schema

Spring Data khuyến nghị đặt transaction boundary ở service/facade cho một unit of work. `readOnly = true` chỉ là optimization hint; nó không biến query thành security/read-only enforcement. Với FinTradeCore:

- dùng migration versioned; production `ddl-auto: validate`;
- `open-in-view: false` đã đúng, tránh lazy load ngoài transaction;
- dùng DTO/projection/entity graph hoặc fetch plan có chủ ý; không serialize JPA entity trực tiếp;
- optimistic locking (`@Version`) là mặc định hợp lý cho aggregate thông thường; pessimistic lock chỉ cho contention hẹp đã đo;
- unique/check/foreign-key constraint và idempotency-key constraint là lớp bảo vệ cuối, không chỉ Java validation;
- test N+1, SQL count, lock timeout, deadlock retry policy và transaction isolation trên MySQL thật;
- Spring Data auditing hữu ích cho metadata, nhưng không thay thế immutable regulatory audit trail hay double-entry ledger.

Migration phải theo **expand → migrate/backfill → switch → contract**, để version N và N+1 cùng chạy trong rolling deployment. Không drop/rename column mà code cũ còn đọc.

```mermaid
flowchart LR
    E[Expand<br/>add nullable/additive schema] --> M[Migrate<br/>dual read/backfill/reconcile]
    M --> S[Switch<br/>new code is authoritative]
    S --> C[Contract<br/>remove old shape later]
```

### 6.6 Kafka/Spring Kafka

Apache Kafka 4.x là KRaft-only; ZooKeeper đã bị loại bỏ. Broker upgrade phải theo Apache upgrade guide, rolling compatibility và feature finalization rules. Application không cần pin Kafka client bằng broker version: Boot 4.1 quản lý client 4.2.1 trong khi stable broker snapshot là 4.3.1; đây là trạng thái bình thường nếu compatibility matrix và tests xanh.

Khi ADR chấp thuận Kafka:

- producer: giữ idempotence, `acks=all`, cấu hình replication/min-ISR theo durability target;
- partition key: chọn account/order/aggregate ID khi cần ordering theo aggregate; không hứa global ordering;
- event: có `eventId`, schema version, occurred/business time, correlation và causation; không nhét secret/PII không cần thiết;
- database-to-event: transactional outbox + CDC hoặc outbox publisher có crash-window được chứng minh;
- consumer: inbox/dedupe hoặc side effect idempotent; chịu duplicate, replay, out-of-order và poison message;
- DLT: có owner, retention, quyền replay, reconciliation và runbook; DLT không phải nơi “quên” lỗi;
- non-blocking retry topics làm mất ordering gốc, nên chỉ dùng khi trade-off được chấp thuận;
- schema compatibility và consumer contract phải được CI kiểm tra trước khi publish.

Kafka exactly-once semantics bảo vệ Kafka `read → process → write` trong Kafka transaction. Nó không làm write MySQL và publish Kafka atomic. Đây là lý do outbox vẫn cần.

### 6.7 Observability/OpenTelemetry

Spring Boot dùng Micrometer Observation cho metrics/traces. Quy tắc cardinality:

- low-cardinality key như `operation`, `outcome`, `dependency` có thể đi vào metric và trace;
- high-cardinality key như `orderId`, `accountId`, `userId` không được làm metric label; nếu thật sự cần debug thì chỉ đưa vào trace/log đã scrub và có access control.

Boot có OTel support nhưng không tự động export mọi OTel metric/log. OTel trace export của Boot đi qua Micrometer Tracing; với Boot 4.1 có thể dùng starter OpenTelemetry/OTLP. Chọn một mô hình ownership:

| Mô hình | Ưu điểm | Rủi ro/điều kiện |
| --- | --- | --- |
| Boot + Micrometer instrumentation | Tự nhiên với Spring, Actuator và Observation API | Cần hiểu exporter nào thật sự được bật; tránh custom observation trùng auto-instrumentation. |
| OTel Java agent | Zero-code, đồng nhất nhiều framework/service | Phải pin agent, đo overhead, xử lý xung đột agent/duplicate instrumentation; không dùng cho native image. |
| OTel Spring Boot starter | Config qua Boot, phù hợp khi agent không dùng được/native image | Coverage khác agent; vẫn cần kiểm tra overlap với Micrometer. |

Application nên gửi OTLP qua TLS/auth đến OpenTelemetry Collector, rồi Collector buffer/retry/redact/route sang backend. Phân biệt protocol/port: OTLP gRPC thường `4317`, OTLP HTTP/protobuf thường `4318`; không copy endpoint khi chưa xác nhận exporter.

Sampling mặc định không phải business decision. Với financial write path, thiết kế head/tail sampling và audit riêng; trace có thể bị sample, còn regulatory audit/ledger không được phụ thuộc trace.

### 6.8 Resilience

Thứ tự tư duy đúng cho một outbound call:

```text
deadline/timeout → concurrency limit/bulkhead → bounded retry → circuit breaker → fallback hợp lệ
```

Thực tế các decorator/AOP có thứ tự thực thi cụ thể; phải test thay vì giả định annotation nesting. Policy theo operation, không dùng một cấu hình chung cho mọi provider.

- Retry chỉ lỗi transient và chỉ khi operation idempotent/idempotency-keyed.
- Exponential backoff + jitter, retry budget và tổng deadline phải chặn retry storm.
- Không retry validation failure, insufficient funds, risk rejection hoặc phần lớn 4xx.
- Circuit breaker tách theo dependency/operation có failure mode khác nhau.
- Bulkhead/concurrency limit phải nhỏ hơn hoặc tương thích DB/HTTP pool.
- Fallback không được bịa balance, order status hoặc “thành công” khi outcome chưa biết. Trả `PENDING/UNKNOWN`, query-status hoặc reconciliation workflow nếu protocol yêu cầu.

### 6.9 Kubernetes/cloud-native

Spring Boot graceful shutdown đã bật mặc định; đặt `spring.lifecycle.timeout-per-shutdown-phase` dựa trên request/consumer drain thực tế. Health probes:

- liveness chỉ trả lời process có thể tự hồi phục hay cần restart; **không** đưa database/Kafka/downstream vào liveness vì sẽ tạo cascading restart;
- readiness có thể kiểm tra dependency được chọn theo traffic policy;
- cân nhắc expose probe trên main server port, vì management port healthy không chứng minh application connector còn phục vụ được;
- Actuator chỉ expose endpoint cần thiết, health detail mặc định không công khai; management network/auth phải riêng.

Trên Kubernetes, DNS/service, ConfigMap/config tree, mounted secret và managed secret service thường đủ. Không tự động thêm Eureka, Config Server và secret API list permission. Nếu dùng Vault, ưu tiên workload/Kubernetes authentication và dynamic secret; static token trong config chỉ phù hợp quickstart, không phù hợp production.

### 6.10 Testcontainers 2.x

Testcontainers 2 có breaking changes: bỏ JUnit 4 integration, đổi tên module theo dạng `testcontainers-*`, và di chuyển package của container module (ví dụ MySQL). Đừng copy snippet 1.x vào project 2.x.

Với Spring Boot, ưu tiên `@ServiceConnection`. Khi Spring context được cache, container do static JUnit extension quản lý có thể dừng trong khi cached context còn giữ connection details; Boot khuyến nghị quản lý container như bean/imported test configuration cho lifecycle phù hợp. Reusable containers vẫn experimental và không phù hợp CI isolation.

Test plan tối thiểu cho FinTradeCore:

| Lớp test | Backend | Bắt lỗi gì |
| --- | --- | --- |
| Domain unit | Không Spring/DB | Money, state transition, invariant, rounding, time. |
| MVC/JPA slice | Test slice phù hợp | Validation, mapping, query/repository hẹp. |
| MySQL Testcontainers integration | Đúng engine/version | Migration, SQL dialect, unique/FK/check, lock/isolation/deadlock. |
| Contract | MockMvc/REST Docs/Cloud Contract khi có boundary | API compatibility, auth/error schema. |
| Kafka Testcontainers | Chỉ sau khi Kafka được Adopt | Duplicate, replay, key/order, retry/DLT, schema compatibility. |
| End-to-end hẹp | Production-like stack | Critical happy/failure path, không thay mọi lower-level test. |
| Load/soak/chaos | Môi trường riêng | p99, pool saturation, memory leak, partial failure, recovery. |

## 7. Upgrade playbook có thể rollback

Không làm “big bang dependency refresh”. Tách từng biến để biết regression đến từ đâu:

```mermaid
flowchart TD
    B[Baseline hiện tại<br/>Java 21 + Boot 4.0.6] --> P[Patch Boot 4.0.7<br/>giữ Java 21]
    P --> G1{Unit + MySQL integration<br/>contract + load smoke xanh?}
    G1 -- Không --> R1[Rollback patch<br/>phân tích dependency diff]
    G1 -- Có --> M[Trial Boot 4.1.0<br/>giữ Java 21]
    M --> G2{Serialization, SQL, security,<br/>observability, canary xanh?}
    G2 -- Không --> R2[Giữ 4.0.7<br/>mở issue/ADR]
    G2 -- Có --> J[Trial Java 25 riêng]
    J --> G3{Toolchain + load/soak<br/>agents + rollback xanh?}
    G3 -- Không --> K[Giữ Java 21]
    G3 -- Có --> A[Approve Java 25 baseline]
```

### 7.1 Gate trước mỗi upgrade

1. Chụp `./gradlew dependencies`, dependency lock/verification nếu tổ chức dùng, SBOM và container digest.
2. Đọc release notes/migration guide của Boot và từng direct dependency ngoài BOM, đặc biệt springdoc.
3. Có clean build và test baseline lặp lại được; không “nâng để xem test nào hỏng” khi test hiện còn flaky.
4. Chốt schema/event/API backward-compatibility window và rollback behavior.
5. Chạy security scan, license policy và CVE triage; scanner finding phải được xác minh theo reachable path/version.
6. So sánh startup, heap, CPU, connection pool, error rate, p50/p95/p99 trên cùng workload.
7. Deploy canary với health/SLO/alert và automated/manual rollback đã diễn tập.

### 7.2 Các lệnh inventory hữu ích

```powershell
.\gradlew.bat dependencies --configuration runtimeClasspath
.\gradlew.bat dependencyInsight --dependency hibernate-core --configuration runtimeClasspath
.\gradlew.bat dependencyInsight --dependency jackson-databind --configuration runtimeClasspath
.\gradlew.bat test
```

Dependency report là bằng chứng “đang resolve gì”, không phải vulnerability report hay compatibility proof. Kết hợp SBOM, release notes, test và runtime observation.

## 8. Roadmap P0–P3

Mốc thời gian chỉ là planning horizon, không phải cam kết delivery. Không chuyển phase khi exit criteria phase trước chưa đạt.

### P0 — Chặn rủi ro correctness và security (0–4 tuần)

**Mục tiêu:** biến demo có thể chạy thành baseline có thể thay đổi an toàn; chưa mở rộng distributed architecture.

| Workstream | Việc làm | Exit criteria |
| --- | --- | --- |
| Version baseline | Patch Boot 4.0.6 → 4.0.7 riêng; dependency/SBOM diff | Build/test xanh, không pin transitive, rollback commit rõ. |
| Schema | Chọn Flyway hoặc Liquibase; baseline schema; production `ddl-auto: validate` | Fresh database và upgrade database đều chạy migration; không còn `update` trong prod profile. |
| Real DB testing | Testcontainers MySQL cho repository/order/ledger flow | Migration, constraint, duplicate/idempotency, concurrent update và dialect test xanh. |
| Identity/security | Threat model; Resource Server; endpoint/method policy; deny-path tests | API write không nhận identity từ untrusted request field; `iss/aud/exp/nbf/signature` được test. |
| Secret/config | Bỏ credential mặc định khỏi production path; workload secret injection | Không có prod secret trong repo/image/log; rotation runbook tối thiểu. |
| Data correctness | Ghi rõ authoritative ledger/projection, idempotency, reversal và invariant | Spec/ADR được Product/Risk/Engineering duyệt; constraint và test bảo vệ invariant quan trọng. |
| CI safety | Unit + integration, formatting/static analysis, dependency/SBOM artifacts | Merge bị chặn khi critical suite hỏng; test không phụ thuộc state máy dev. |

**Không làm trong P0:** Kafka, Kubernetes migration, microservice extraction, Java 25 rollout, CQRS/event sourcing toàn hệ thống.

### P1 — Production foundation (1–3 tháng)

**Mục tiêu:** quan sát, bảo vệ và vận hành modular monolith với tiền thật/production-like.

| Workstream | Việc làm | Exit criteria |
| --- | --- | --- |
| Boot current minor | Trial và nếu xanh thì nâng 4.1.x, vẫn Java 21 | Serialization/SQL/security/load/canary gates xanh. |
| Module governance | Spring Modulith verification hoặc ArchUnit rules; public module API | Không cycle; cross-module access có rule/test; owner map rõ. |
| Observability | Actuator + Micrometer; structured logs; OTLP/Collector trial; dashboards | SLI latency/error/saturation, trace continuity, PII/cardinality review, alert có runbook. |
| Resilience | Deadline, bounded retry, circuit breaker, bulkhead theo provider | Failure injection chứng minh không retry storm và không bịa financial outcome. |
| Audit/reconciliation | Append-only audit evidence, reversal link, reconciliation jobs/reports | Có thể giải thích và tái dựng một transaction; break có queue/owner/SLA xử lý. |
| Delivery | OCI image, SBOM/signing policy, graceful shutdown, probes, rollback | Deploy/rollback/drain/restore drill đạt RTO/RPO đã chốt. |
| Java 25 | CI compatibility lane và performance PoC | Báo cáo go/no-go; chưa đổi prod nếu vendor/agent/support chưa certify. |

### P2 — Scale có kiểm soát (3–9 tháng)

**Mục tiêu:** chỉ thêm distributed capability khi trigger đã xuất hiện trong số đo hoặc business contract.

| Workstream | Việc làm | Exit criteria |
| --- | --- | --- |
| Async/event ADR | Chọn use case thật: notification, integration, projection, clearing feed… | Có producer/consumer owner, schema, retention, partition/replay policy và SLO. |
| Outbox/inbox | Outbox + CDC/publisher, consumer dedupe, reconciliation | Crash-window/duplicate/replay/poison-message tests xanh; không dual-write mù. |
| Kafka platform | Broker/client compatibility, ACL/TLS, quota, observability, DR | Load/rebalance/failure/restore runbook; DLT có quyền và owner replay. |
| Contract governance | API/event compatibility check và deprecation window | Rolling deploy N/N+1 xanh; consumer contract được CI enforce. |
| Java 25 production | Chỉ sau approval từ P1 PoC | Canary/soak/rollback xanh; Java 21 rollback image còn dùng được. |
| Platform runtime | Kubernetes/managed runtime nếu có ROI rõ | Team có on-call/platform capability; probe, autoscale, disruption và secret policy được test. |

### P3 — Selective distribution và advanced controls (9–18+ tháng)

**Mục tiêu:** tách đúng chỗ, không biến complexity thành mục tiêu.

| Workstream | Trigger bắt buộc | Exit criteria |
| --- | --- | --- |
| Tách microservice | Ownership/deploy/scale/fault boundary rõ; modular boundary đã sạch | Data ownership, saga/outbox, contract, on-call/SLO, migration và rollback hoàn chỉnh. |
| Multi-region/DR nâng cao | RTO/RPO và business continuity yêu cầu | Game day chứng minh failover, data consistency và reconciliation; không chỉ “cluster healthy”. |
| FAPI 2.0/open banking | Product/regulatory scope thật | Conformance/security review, key/HSM/DPoP hoặc mTLS operations, incident/revocation runbook. |
| Native image | Startup/memory/cost bottleneck đã đo | Feature parity, ORM/security/agent compatibility, debug/rollback và load test xanh. |
| Event sourcing/CQRS chọn lọc | Audit/temporal/rebuild requirement vượt mô hình ledger+projection hiện tại | Event evolution, snapshot/rebuild, privacy/retention và operational ownership được chứng minh. |

## 9. ADR backlog đề xuất

Mỗi ADR cần context, decision, alternatives, consequences, evidence, owner và review date. Không dùng ADR để hợp thức hóa quyết định đã triển khai mà chưa phân tích.

| ADR | Quyết định cần chốt | Vì sao cần | Evidence bắt buộc | Ưu tiên |
| --- | --- | --- | --- | --- |
| `ADR-TECH-001` | Runtime baseline: Java 21, Boot patch/minor policy | Tránh nâng ngẫu nhiên và hết support | Support policy, BOM diff, CI/load/canary | P0 |
| `ADR-DATA-001` | Flyway hay Liquibase; migration ownership | `ddl-auto: update` không audit/review được | Fresh/upgrade/rollback-compatible test | P0 |
| `ADR-DATA-002` | MySQL version/SLA, isolation và lock policy | Ledger/order phụ thuộc DB semantics | Deadlock/lock/isolation/load/backup-restore test | P0 |
| `ADR-SEC-001` | IdP và OAuth/OIDC profile | Identity/authorization là blocker production | Threat model, claims, `iss/aud`, key rotation, outage mode | P0 |
| `ADR-SEC-002` | Authorization model/maker-checker | URL role không đủ cho nghiệp vụ tài chính | Policy matrix và deny-path/concurrency tests | P0 |
| `ADR-FIN-001` | Ledger authoritative, projection, reversal/reconcile | Định nghĩa financial truth | Invariant, journal model, rebuild/reconcile drill | P0 |
| `ADR-TEST-001` | Testcontainers MySQL và test taxonomy | H2 không chứng minh production semantics | CI time/flakiness, real SQL/lock/migration coverage | P0 |
| `ADR-ARCH-001` | Modular monolith/module API rules | Ngăn coupling trước khi scale team | Modulith/ArchUnit report, ownership map | P1 |
| `ADR-OBS-001` | Micrometer hay OTel agent ownership | Tránh duplicate telemetry/cardinality leak | Coverage, overhead, PII review, Collector design | P1 |
| `ADR-REL-001` | Timeout/retry/circuit-breaker policy | Retry sai có thể nhân outage/duplicate money operation | Failure injection, retry budget, idempotency | P1 |
| `ADR-RUNTIME-002` | Java 25 go/no-go | LTS mới nhưng cần certification | Toolchain/vendor/agent/load/soak/rollback | P1/P2 |
| `ADR-EVT-001` | Kafka trigger và first use case | Tránh event platform không có consumer value | Throughput/fan-out/replay need, TCO, owner/SLO | P2 |
| `ADR-EVT-002` | Outbox/CDC và schema governance | Chặn DB-Kafka dual-write gap | Crash/replay/duplicate tests, schema compatibility | P2 |
| `ADR-PLAT-001` | Kubernetes/config/secret approach | Tránh trùng capability của platform | Runtime ROI, RBAC, secret rotation, DR/on-call | P2 |
| `ADR-SVC-001` | Tiêu chí extract microservice | Tránh distributed monolith | Coupling metrics, owner, data boundary, migration/rollback | P3 |

### 9.1 Implementation backlog có acceptance criteria

| Ticket gợi ý | Acceptance criteria rút gọn | Phụ thuộc |
| --- | --- | --- |
| `TECH-P0-001 Dependency baseline` | Lưu runtime/test dependency report + SBOM; bot PR không tự merge major/minor | ADR-TECH-001 |
| `TECH-P0-002 Boot patch` | 4.0.7, Java 21; tests và dependency diff review xanh | TECH-P0-001 |
| `DATA-P0-001 Migration baseline` | Schema được version; prod `validate`; clean/upgrade DB tests | ADR-DATA-001 |
| `TEST-P0-001 MySQL Testcontainers` | Không dùng H2 để pass critical persistence flows; CI reproducible | DATA-P0-001 |
| `SEC-P0-001 Resource server` | JWT `iss/aud/time/signature` tests; endpoint/method deny matrix | ADR-SEC-001 |
| `SEC-P0-002 Actor propagation` | Actor lấy từ authenticated principal; audit không tin request `userId` | SEC-P0-001 |
| `OBS-P1-001 Actuator baseline` | Chỉ expose endpoint approved; management auth/network; probes đúng semantics | ADR-OBS-001 |
| `OBS-P1-002 Metrics/traces` | SLI dashboard; no high-cardinality metric; trace redaction/overhead tests | OBS-P1-001 |
| `ARCH-P1-001 Module verification` | Build fail khi cycle/illegal module access | ADR-ARCH-001 |
| `REL-P1-001 Outbound policy` | Mỗi provider có total deadline, retry classification, bulkhead/CB metrics | ADR-REL-001 |
| `RUNTIME-P1-001 Boot 4.1 trial` | Java 21; JSON/SQL/auth/load/canary gates; rollback image | TECH-P0-002, TEST-P0-001 |
| `RUNTIME-P1-002 Java 25 lane` | CI + load/soak report; no production rollout trong ticket này | RUNTIME-P1-001 |
| `EVT-P2-001 Event pilot` | First event có schema/key/retention/owner/replay policy | ADR-EVT-001 |
| `EVT-P2-002 Outbox/inbox` | Kill-process crash window, duplicate, replay và reconciliation tests | EVT-P2-001, ADR-EVT-002 |

## 10. Cơ chế giữ radar không lỗi thời

Snapshot version trong tài liệu sẽ cũ. Quy trình tốt hơn việc liên tục sửa số bằng tay:

1. **Hàng tuần:** dependency/security bot mở PR patch; không auto-merge vào financial write path.
2. **Hàng tháng:** triage Spring security advisories, JDK/DB/Kafka/OS image CVE và support notice; phân biệt reachable/exploitable với scanner noise.
3. **Hàng quý:** cập nhật bảng snapshot, Spring Boot/Spring Cloud compatibility, Java vendor policy và organization-approved matrix.
4. **Mỗi Boot minor:** upgrade rehearsal trên Java hiện tại trước; Java LTS upgrade là lane khác.
5. **Mỗi broker/database major:** staging restore, rolling compatibility, load/rebalance/failover và rollback/downgrade restriction review.
6. **Mỗi ADR:** có review date, trigger để revisit và owner; không ghi “permanent”.

Version catalog nội bộ nên có bốn cột: `in-repo`, `BOM-managed`, `upstream-supported`, `organization-approved`. Dashboard cảnh báo hết support quan trọng hơn việc luôn chạy latest.

## 11. Nguồn primary/official có chú thích

Tất cả link dưới đây là tài liệu dự án/tổ chức phát hành hoặc tiêu chuẩn gốc. Version snapshot phải được kiểm tra lại tại thời điểm triển khai.

### Java, Spring Boot và release/support

- [Oracle Java SE Support Roadmap](https://www.oracle.com/java/technologies/java-se-support-roadmap.html) — phân loại Java 21/25 LTS, Java 26 non-LTS và support timeline; cần đọc cùng policy của JDK vendor thực tế.
- [Spring Boot project](https://spring.io/projects/spring-boot/) — current release line và link reference chính thức.
- [Spring Boot system requirements](https://docs.spring.io/spring-boot/system-requirements.html) — Java, Spring Framework, Gradle/Maven, servlet container và GraalVM compatibility của Boot hiện hành.
- [Spring Boot 4.1 release announcement](https://spring.io/blog/2026/06/10/spring-boot-4/) — điểm mới của 4.1.0 và quan hệ với fixes của 4.0.7.
- [Spring Boot supported versions](https://github.com/spring-projects/spring-boot/wiki/Supported-Versions) — cadence, major/minor support và nguyên tắc phải chạy minor đang support.
- [Spring support policy](https://spring.io/support-policy) — OSS/commercial support policy; Boot minor có tối thiểu 13 tháng OSS theo policy công bố.
- [Spring Boot 4 migration guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide) — Java 17+, Framework 7, Jakarta EE 11, Jackson 3, modular starters và GraalVM 25; hữu ích để hiểu baseline repo dù repo đã ở 4.0.
- [Spring Boot dependency coordinates](https://docs.spring.io/spring-boot/appendix/dependency-versions/coordinates.html) — BOM-managed versions; đây là nguồn để phân biệt Boot-managed với upstream latest.
- [Spring Boot 3.5.16 announcement](https://spring.io/blog/2026/06/25/spring-boot-3-5-16-available-now/) — 3.5.16 là bản OSS cuối của dòng 3.5; không chọn 3.5 mới cho greenfield ở snapshot này.
- [Spring Cloud project and Boot compatibility](https://spring.io/projects/spring-cloud/) — mapping release train với Boot.
- [Spring Cloud 2025.1.2 release](https://spring.io/blog/2026/06/11/spring-cloud-2025-1-2-aka-oakwood-has-been-released) — xác nhận tương thích Boot 4.0.7 và 4.1.0 ở snapshot.
- [Spring Cloud supported versions](https://github.com/spring-cloud/spring-cloud-release/wiki/Supported-Versions) — support matrix từng release train/module.

### Security/OAuth/FAPI

- [Spring Security reference](https://docs.spring.io/spring-security/reference/) — reference chính thức cho authentication, authorization và exploit protection.
- [OAuth 2.0 Resource Server JWT](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html) — discovery/JWKS, claim validation, audience, algorithm và scope mapping.
- [Spring Security Authorization Server](https://docs.spring.io/spring-security/reference/servlet/oauth2/authorization-server/index.html) — grant, client authentication, PKCE, PAR, DPoP, mTLS, OIDC và endpoint support trong Security 7.
- [Authorization Server chuyển vào Spring Security 7](https://spring.io/blog/2025/09/11/spring-authorization-server-moving-to-spring-security-7-0/) — giải thích lifecycle của standalone project.
- [Spring Authorization Server standalone project](https://spring.io/projects/spring-authorization-server/) — 1.5 là generation độc lập cuối; không nhầm với Security 7 integration.
- [Spring Security password storage](https://docs.spring.io/spring-security/reference/features/authentication/password-storage.html) — adaptive one-way functions, work factor và DelegatingPasswordEncoder.
- [Spring method security](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html) — `@EnableMethodSecurity` và method-level policy.
- [Spring Security exploit protection](https://docs.spring.io/spring-security/reference/servlet/exploits/index.html) — CSRF và security headers; dùng để tránh disable protection theo cargo cult.
- [OAuth 2.0 Security Best Current Practice — RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html) — PKCE, redirect URI, bỏ implicit/password grant, sender-constrained/audience-restricted token và client authentication guidance.
- [PKCE — RFC 7636](https://www.rfc-editor.org/rfc/rfc7636.html) — tiêu chuẩn gốc cho proof key.
- [FAPI 2.0 Security Profile Final](https://openid.net/specs/fapi-security-profile-2_0-final.html) — profile high-security cho financial-grade API; phải triển khai như một profile hoàn chỉnh, không chọn rời rạc vài feature.
- [Spring security advisories](https://spring.io/security/) — nguồn theo dõi CVE/advisory chính thức cho ecosystem Spring.

### Data/JPA/Hibernate

- [Spring Data JPA reference](https://docs.spring.io/spring-data/jpa/reference/) — current stable lines và reference tổng thể.
- [Spring Data 2026.0 GA](https://spring.io/blog/2026/06/09/spring-data-2026-0-0-generally-available) — release train chứa Spring Data JPA 4.1 tại snapshot.
- [Spring Data JPA transactions](https://docs.spring.io/spring-data/jpa/reference/jpa/transactions.html) — repository/service transaction boundary và ý nghĩa `readOnly`.
- [Spring Data JPA locking](https://docs.spring.io/spring-data/jpa/reference/jpa/locking.html) — khai báo lock metadata.
- [Spring Data JPA auditing](https://docs.spring.io/spring-data/jpa/reference/auditing.html) — created/modified actor/time metadata; không phải immutable ledger.
- [Spring Data repository projections](https://docs.spring.io/spring-data/jpa/reference/repositories/projections.html) — read model/fetch shape.
- [Spring Data JPA query methods/entity graph](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html) — query, hints và entity graph.
- [Spring Boot SQL/JPA reference](https://docs.spring.io/spring-boot/reference/data/sql.html) — datasource/JPA/schema initialization và Open EntityManager in View behavior.
- [Hibernate ORM stable introduction](https://docs.hibernate.org/stable/orm/introduction/html_single/) — fetch/N+1, batching, transaction và ORM behavior từ dự án Hibernate.

### Kafka/event-driven

- [Apache Kafka downloads](https://kafka.apache.org/community/downloads/) — release được support; nguồn snapshot broker 4.3.1.
- [Kafka 4.3 upgrade guide](https://kafka.apache.org/43/getting-started/upgrade/) — KRaft-only, rolling upgrade, feature finalization và compatibility/downgrade caveat.
- [Kafka compatibility](https://kafka.apache.org/43/getting-started/compatibility/) — broker/client protocol compatibility.
- [Kafka Java version support](https://kafka.apache.org/43/operations/java-version/) — Java 17/21/25 support của Kafka 4.3 và khuyến nghị LTS.
- [Kafka producer configuration](https://kafka.apache.org/43/generated/producer_config.html) — idempotence, `acks`, retries, in-flight và transactional ID.
- [Kafka topic configuration](https://kafka.apache.org/43/configuration/topic-configs/) — replication/min-ISR và durability-related settings.
- [Kafka transaction protocol](https://kafka.apache.org/43/operations/transaction-protocol/) — semantics/protocol của Kafka transaction.
- [Kafka consumer rebalance protocol](https://kafka.apache.org/43/operations/consumer-rebalance-protocol/) — consumer group/rebalance behavior.
- [Spring for Apache Kafka reference](https://docs.spring.io/spring-kafka/reference/) — integration chính thức của Spring.
- [Spring Kafka exactly-once semantics](https://docs.spring.io/spring-kafka/reference/kafka/exactly-once.html) — scope Kafka read/process/write và at-least-once nuance.
- [Spring Kafka retry-topic pattern](https://docs.spring.io/spring-kafka/reference/retrytopic/how-the-pattern-works.html) — cơ chế non-blocking retry và tác động ordering.
- [Debezium Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html) — outbox CDC, event ID và aggregate key từ dự án Debezium.
- [Spring Modulith events](https://docs.spring.io/spring-modulith/reference/events.html) — application events/externalization và giới hạn cần cân nhắc cho critical outbox.

### Observability, resilience và cloud-native

- [Spring Boot observability](https://docs.spring.io/spring-boot/reference/actuator/observability.html) — Observation API, low/high-cardinality key và context propagation.
- [Spring Boot tracing](https://docs.spring.io/spring-boot/reference/actuator/tracing.html) — Micrometer Tracing, OTLP, sampling và HTTP client context propagation.
- [Spring Boot Actuator endpoints](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html) — exposure/security, health details và liveness/readiness guidance.
- [OpenTelemetry Java](https://opentelemetry.io/docs/languages/java/) — signal stability và Java SDK overview.
- [OpenTelemetry Java agent](https://opentelemetry.io/docs/zero-code/java/agent/getting-started/) — zero-code agent setup.
- [OpenTelemetry Spring Boot starter](https://opentelemetry.io/docs/zero-code/java/spring-boot-starter/) — khi chọn starter thay agent, kể cả native-image context.
- [OpenTelemetry Java configuration](https://opentelemetry.io/docs/languages/java/configuration/) — OTLP protocol/endpoint, TLS, resource và cardinality configuration.
- [OpenTelemetry Collector exporters](https://opentelemetry.io/docs/collector/components/exporter/) — Collector pipeline/exporter maturity.
- [Spring Cloud CircuitBreaker](https://docs.spring.io/spring-cloud-circuitbreaker/reference/index.html) — abstraction và implementations.
- [Resilience4j CircuitBreaker configuration](https://docs.spring.io/spring-cloud-circuitbreaker/reference/spring-cloud-circuitbreaker-resilience4j.html) — Spring Cloud integration/configuration.
- [Resilience4j bulkhead support](https://docs.spring.io/spring-cloud-circuitbreaker/reference/spring-cloud-circuitbreaker-resilience4j/bulkhead-pattern-supporting.html) — semaphore/thread-pool bulkhead behavior.
- [Resilience4j Spring Boot guidance](https://resilience4j.readme.io/docs/getting-started-3) — annotation/aspect order và configuration từ dự án Resilience4j.
- [Spring Modulith project](https://spring.io/projects/spring-modulith/) và [module verification](https://docs.spring.io/spring-modulith/reference/verification.html) — module model, cycle/API/dependency checks.
- [Spring Boot container images](https://docs.spring.io/spring-boot/reference/packaging/container-images/index.html) và [efficient images](https://docs.spring.io/spring-boot/reference/packaging/container-images/efficient-images.html) — Buildpacks/Dockerfile và layering.
- [Spring Boot graceful shutdown](https://docs.spring.io/spring-boot/reference/web/graceful-shutdown.html) — shutdown behavior và phase timeout.
- [Spring Boot external configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html) — config precedence và configuration trees.
- [Spring Cloud Kubernetes Config/Secrets](https://docs.spring.io/spring-cloud-kubernetes/reference/property-source-config.html) — mounted/API property sources và RBAC caution.
- [Spring Cloud Vault](https://docs.spring.io/spring-cloud-vault/reference/index.html) và [Vault authentication](https://docs.spring.io/spring-cloud-vault/reference/authentication.html) — dynamic secret và workload/Kubernetes authentication.
- [Java 25 virtual threads](https://docs.oracle.com/en/java/javase/25/core/virtual-threads.html) và [JEP 444](https://openjdk.org/jeps/444) — throughput use case, non-pooling và ThreadLocal caveat.
- [Spring WebFlux overview](https://docs.spring.io/spring-framework/reference/web/webflux/new-framework.html) — khi reactive phù hợp và quan hệ với blocking APIs.

### Testing

- [Spring Boot Testcontainers](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html) — `@ServiceConnection`, container bean/lifecycle và context caching.
- [Spring Boot test slices](https://docs.spring.io/spring-boot/appendix/test-auto-configuration/index.html) — auto-configuration theo test slice.
- [Spring MockMvc](https://docs.spring.io/spring-framework/reference/testing/mockmvc.html) — MVC testing không cần server thật.
- [Spring Cloud Contract](https://docs.spring.io/spring-cloud-contract/reference/index.html) — consumer/producer contract testing.
- [Spring REST Docs](https://docs.spring.io/spring-restdocs/) — tài liệu API được kiểm chứng bởi test.
- [Testcontainers for Java](https://java.testcontainers.org/) — reference chính thức và current artifacts.
- [Testcontainers Java releases](https://github.com/testcontainers/testcontainers-java/releases) — breaking changes 2.x như module/package/JUnit 4 removal.
- [Testcontainers JUnit 5 integration](https://java.testcontainers.org/test_framework_integration/junit_5/) — lifecycle và parallel execution caveat.
- [Testcontainers reusable containers](https://java.testcontainers.org/features/reuse/) — trạng thái experimental và cảnh báo không phù hợp CI.

## 12. Chốt định hướng cho FinTradeCore

Technology target tốt nhất trong 12 tháng tới không phải “nhiều công nghệ nhất”, mà là một baseline có thể giải thích và phục hồi:

```text
Java 21 (đánh giá Java 25 riêng)
Spring Boot supported patch/minor + Boot BOM
Spring MVC + Spring Data JPA + MySQL
versioned migration + open-in-view=false
Spring Security Resource Server + policy test
Testcontainers MySQL cho critical persistence flow
Actuator/Micrometer + OTLP/Collector có kiểm soát
Spring Modulith/module rules
Kafka/outbox chỉ khi có async trigger được phê duyệt
microservice extraction chỉ sau boundary/ownership/SLO proof
```

Nguyên tắc principal-engineering xuyên suốt là: **giảm số failure mode trước khi tăng số runtime component**. Trong fintech, khả năng chứng minh invariant, replay/reconcile, authorize, audit, restore và rollback quan trọng hơn việc stack có vẻ hiện đại.
