# Java Và Spring Boot Từ Core Đến Nâng Cao

## 1. Bản đồ học tập

“A–Z” không có nghĩa là ghi nhớ tất cả annotation. Một backend engineer fintech trưởng thành theo chuỗi năng lực sau:

```mermaid
flowchart LR
    A[Java language\nand standard library] --> B[HTTP, SQL, transaction]
    B --> C[Spring IoC/MVC/Data]
    C --> D[Domain modeling\nand testing]
    D --> E[Security and reliability]
    E --> F[Observability and delivery]
    F --> G[Distributed systems\nonly when needed]
```

| Cấp | Có thể làm | Bằng chứng cần có |
| --- | --- | --- |
| Core | Viết Java đúng kiểu dữ liệu và test rule | domain/value-object tests, không dùng `double` cho tiền. |
| Application | Xây REST + database transaction | validation, error contract, migration, integration test. |
| Production | Bảo vệ và vận hành service | authz, idempotency, metrics, alert, deployment rollback. |
| Advanced | Thiết kế concurrency/event/microservice | load test, failure test, reconciliation, contract governance. |
| Principal | Quyết định trade-off theo business/risk | ADR, SLO, ownership, migration và incident learning. |

## 2. Java 21 cần nắm chắc

### 2.1 Kiểu dữ liệu và precision tài chính

Không dùng `float`/`double` cho amount cần tính chính xác theo decimal. Dùng `BigDecimal`, khai báo từ chuỗi và quy định scale/rounding ở boundary nghiệp vụ:

```java
var feeRate = new BigDecimal("0.001");      // đúng
var badRate = new BigDecimal(0.001);        // mang sai số binary vào decimal

Money fee = gross.multiply(feeRate)
        .round(new CurrencyScale("VND", 0), RoundingMode.HALF_UP);
```

Một `Money` production-like không nên âm thầm ép mọi currency về scale `2`. VND, JPY, token, unit price và tax calculation có quy tắc khác nhau. Tách:

- internal calculation precision;
- posting precision;
- display precision;
- rounding policy có version.

**AS-IS:** `shared.domain.Money` luôn `setScale(2, HALF_UP)`. Đây là rule demo, chưa phải currency model tổng quát.

### 2.2 Record, class và immutability

Java `record` phù hợp cho command, DTO, event và value object immutable:

```java
public record Quantity(BigDecimal value) {
    public Quantity {
        Objects.requireNonNull(value);
        value = value.stripTrailingZeros();
        if (value.signum() <= 0) {
            throw new IllegalArgumentException("quantity must be positive");
        }
    }
}
```

Record không tự làm collection bên trong immutable. Phải defensive copy:

```java
public record PortfolioView(List<HoldingView> holdings) {
    public PortfolioView {
        holdings = List.copyOf(holdings);
    }
}
```

Dùng class/entity khi cần identity, state transition có kiểm soát hoặc framework yêu cầu lifecycle/proxy. Đừng biến mọi object thành JPA entity; domain model và persistence model có thể tách như repository hiện tại đang làm.

### 2.3 Null, Optional và exception

- Reject null tại constructor/boundary.
- `Optional<T>` phù hợp với return type “có thể không tìm thấy”; không nên làm field JPA, request field hoặc parameter khắp nơi.
- Domain failure có code ổn định; không trả raw exception message làm API contract.
- Không bắt `Exception` rồi trả `200` hoặc nuốt stack trace.

```java
public final class BusinessRuleViolation extends RuntimeException {
    private final String code;

    public BusinessRuleViolation(String code, String message) {
        super(message);
        this.code = code;
    }

    public String code() { return code; }
}
```

### 2.4 Collections, Stream và complexity

Stream giúp biểu đạt transformation nhưng không làm query/database nhanh hơn. Code kiểu sau có thể thành N+1:

```java
orders.stream()
      .map(order -> issuerRepository.findById(order.issuerId()))
      .toList();
```

Hãy hiểu `List`, `Set`, `Map`, equality/hash code, ordering, mutability và Big-O. Với database, batch-load hoặc query projection/join; với collection lớn, không `findAll()` rồi filter/sort trong RAM.

### 2.5 Time đúng trong tài chính

| Kiểu | Dùng cho |
| --- | --- |
| `Instant` | thời điểm audit/event tuyệt đối. |
| `LocalDate` | business date/settlement date không mang timezone. |
| `ZonedDateTime` | market schedule theo zone cụ thể. |
| `Duration` | timeout/elapsed time. |

Inject `Clock`, không gọi `Instant.now()` rải rác trong domain:

```java
@Bean
Clock systemClock() {
    return Clock.systemUTC();
}

// test
var clock = Clock.fixed(Instant.parse("2026-07-12T03:00:00Z"), ZoneOffset.UTC);
```

`created_at` và `business_date` là hai khái niệm khác. Một event được ghi sau nửa đêm vẫn có thể thuộc business day trước trong close-of-day workflow.

### 2.6 Concurrency và Java Memory Model

Các khái niệm phải hiểu trước khi dùng thread:

- race condition và atomicity;
- visibility, happens-before, `volatile`;
- immutable object;
- executor/thread pool, queue và backpressure;
- lock trong JVM không bảo vệ hai application replicas;
- database lock/version mới bảo vệ shared row giữa replicas.

Virtual threads giảm chi phí thread cho workload blocking I/O concurrency cao; chúng không sửa slow SQL, connection pool nhỏ, lock contention hay external rate limit. Không bật chỉ vì “mới”; đo throughput, latency, carrier pinning và giới hạn downstream trước.

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    var result = executor.submit(() -> paymentClient.query(reference)).get();
}
```

Trong Spring, ưu tiên cơ chế executor/observability/context propagation của framework thay vì tự tạo executor mỗi request như ví dụ tối giản trên.

### 2.7 JVM, memory và GC

Tối thiểu phải đọc được:

- heap, stack, metaspace, direct/native memory;
- allocation rate, live set, GC pause, safepoint;
- thread dump, heap dump, JFR;
- container memory limit và heap sizing;
- classpath/module dependencies.

Không “tune GC” trước khi có profile. N+1 query, unbounded result, cache không eviction và log payload lớn thường đáng sửa trước.

## 3. Gradle và dependency management

**AS-IS:** repo dùng Gradle wrapper 9.4.1, Spring Boot plugin 4.0.6, Java toolchain 21 và Spring dependency-management plugin.

Nguyên tắc:

1. Luôn chạy wrapper (`gradlew`), không phụ thuộc Gradle cài trên máy.
2. Để Spring Boot BOM quản lý version library thuộc ecosystem; chỉ override khi có lý do/compatibility test.
3. Dependency phải có owner và use case; xóa Lombok nếu không dùng.
4. Lock/verify dependency và quét CVE/SBOM trong CI production.
5. Upgrade patch thường xuyên, minor/major theo release note và regression suite.

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-webmvc'
    implementation 'org.springframework.boot:spring-boot-starter-data-jpa'

    // TARGET: thêm khi feature thực sự dùng
    implementation 'org.springframework.boot:spring-boot-starter-security'
    implementation 'org.springframework.boot:spring-boot-starter-actuator'
    runtimeOnly 'org.flywaydb:flyway-database-mysql'
}
```

Đây là **BLUEPRINT**, không phải yêu cầu sửa build ngay trong handbook turn này.

## 4. Spring, Spring Framework và Spring Boot khác gì?

- **Spring Framework** cung cấp IoC container, dependency injection, AOP, transaction abstraction, MVC/WebFlux và integration foundation.
- **Spring Boot** cung cấp opinionated auto-configuration, starters, externalized configuration, embedded server, executable packaging và production-ready features.
- **Spring Data** cung cấp repository abstraction và các integration như JPA.
- **Spring Security** cung cấp authentication/authorization/filter chain.
- **Spring Cloud/Modulith/Kafka/Batch** là dự án riêng, chỉ dùng khi use case cần.

Boot không thay thế việc hiểu Spring. `@SpringBootApplication` kết hợp configuration, component scan và auto-configuration; nó không tự quyết định business transaction hoặc boundary.

## 5. Từ `main()` đến ứng dụng chạy được

```java
@SpringBootApplication
public class CoreApplication {
    public static void main(String[] args) {
        SpringApplication.run(CoreApplication.class, args);
    }
}
```

Ở mức khái niệm:

```mermaid
sequenceDiagram
    participant JVM
    participant Boot as SpringApplication
    participant Env as Environment
    participant Ctx as ApplicationContext
    participant AC as Auto-configuration
    participant Web as Embedded server
    JVM->>Boot: main(args)
    Boot->>Env: load property sources/profiles
    Boot->>Ctx: create and refresh context
    Ctx->>Ctx: discover configuration/bean definitions
    Ctx->>AC: apply conditional auto-configurations
    Ctx->>Ctx: instantiate/wire/post-process beans
    Ctx->>Web: start servlet container
    Web-->>Boot: application ready
```

Auto-configuration là conditional configuration dựa trên classpath, beans và properties. Nếu có MVC starter và servlet classes, Boot cấu hình web stack; nếu có JPA/DataSource, Boot cấu hình data access phù hợp. Dùng condition evaluation report/Actuator `conditions` khi cần biết “vì sao bean này có/không có”, không đoán.

## 6. Dependency injection và bean design

Ưu tiên constructor injection:

```java
@Service
final class FeeApplicationService {
    private final FeePolicy feePolicy;
    private final FeeEntryRepository entries;

    FeeApplicationService(FeePolicy feePolicy, FeeEntryRepository entries) {
        this.feePolicy = feePolicy;
        this.entries = entries;
    }
}
```

Lợi ích: dependency bắt buộc, object dễ test, field có thể `final`, không cần reflection injection. Một constructor duy nhất không cần `@Autowired`.

Bean mặc định singleton, vì vậy không giữ request/user-specific mutable state trong field. `@Service` không tạo transaction nếu không có `@Transactional`; `@Repository` không biến query sai thành đúng; stereotype chủ yếu giúp component scanning/semantics và một số post-processing.

Chi tiết proxy, self-invocation và bean lifecycle nằm trong `05-spring-runtime-internals.md`.

## 7. Externalized configuration

Thứ tự property source và profile có thể phức tạp; nguyên tắc vận hành là:

- config không bí mật ở version control;
- secret đến từ secret manager/environment/file mount, không commit;
- dùng typed `@ConfigurationProperties`, validation và fail-fast;
- cùng artifact chạy mọi environment;
- không dùng profile để tạo hai code path business khác nhau mà không test.

```java
@ConfigurationProperties("fintrade.order")
@Validated
public record OrderProperties(
        @NotNull Duration reservationTtl,
        @Min(1) int maximumOpenOrders
) {}
```

```yaml
fintrade:
  order:
    reservation-ttl: 15m
    maximum-open-orders: 100
```

Không log toàn bộ `Environment`; nó có thể chứa password/token.

## 8. WebMVC request lifecycle

**AS-IS:** repository dùng Spring MVC, phù hợp với blocking JPA/JDBC.

```mermaid
flowchart LR
    C[HTTP client] --> F[Servlet filters\nsecurity/correlation]
    F --> DS[DispatcherServlet]
    DS --> HM[HandlerMapping]
    HM --> CTRL[Controller]
    CTRL --> APP[Use case]
    APP --> DB[(JPA/DB)]
    CTRL --> MC[HttpMessageConverter]
    MC --> C
    ERR[ControllerAdvice] -. maps errors .-> MC
```

Controller nên làm bốn việc: parse/validate transport input, lấy authenticated principal, gọi use case, map output/status/header. Business rule không nằm ở controller.

```java
@PostMapping("/v1/orders")
ResponseEntity<OrderResponse> place(
        @AuthenticationPrincipal Jwt principal,
        @RequestHeader("Idempotency-Key") String key,
        @Valid @RequestBody PlaceOrderRequest request) {
    var result = useCase.place(request.toCommand(principal.getSubject(), key));
    return ResponseEntity.accepted()
            .location(URI.create("/v1/orders/" + result.orderId()))
            .body(OrderResponse.from(result));
}
```

### Validation hai tầng

- Bean Validation: shape/range/required của request (`@NotNull`, `@Size`, custom constraint không cần I/O).
- Domain/application validation: instrument tradable, account active, funds/holdings available, risk decision.

Client-side validation không thay thế server-side validation.

### Error contract

Dùng `application/problem+json`/Problem Details hoặc contract nhất quán:

```json
{
  "type": "https://fintrade.example/problems/insufficient-funds",
  "title": "Order cannot be accepted",
  "status": 409,
  "code": "ORD-INSUFFICIENT-FUNDS",
  "traceId": "4f...",
  "violations": []
}
```

Không trả stack trace, SQL, internal class hoặc PII cho client.

## 9. Persistence: JPA dùng ở đâu và dùng thế nào

JPA phù hợp cho aggregate/master data và CRUD/query vừa phải. Nó không miễn trách nhiệm SQL.

Phải hiểu:

- persistence context và entity states;
- dirty checking/flush;
- lazy/eager loading;
- cascade/orphan removal;
- N+1 và fetch plan;
- optimistic/pessimistic locking;
- pagination/index/query plan;
- transaction boundary.

```java
@Entity
@Table(name = "trade_order",
       uniqueConstraints = @UniqueConstraint(
           name = "uq_order_investor_idempotency",
           columnNames = {"investor_id", "idempotency_key"}))
class OrderEntity {
    @Id UUID id;

    @Version long version;

    @Column(name = "investor_id", nullable = false)
    UUID investorId;

    @Column(name = "idempotency_key", nullable = false, updatable = false)
    String idempotencyKey;
}
```

`@Version` phát hiện lost update nhưng caller vẫn phải xử lý conflict/retry đúng semantics. Unique constraint mới là hàng rào cuối cho request đồng thời cùng key; check-then-insert trong Java không đủ.

### JPA không phải lựa chọn duy nhất

| Nhu cầu | Công cụ cân nhắc |
| --- | --- |
| Aggregate CRUD và mapping object | Spring Data JPA/Hibernate. |
| Query/report SQL phức tạp | JDBC client, jOOQ hoặc native query/projection. |
| Batch khối lượng lớn | Spring Batch + JDBC/bulk operations. |
| Reactive end-to-end với reactive driver | R2DBC, sau khi chứng minh nhu cầu. |

Không trộn WebFlux với blocking JPA rồi kỳ vọng non-blocking. MVC + tuned JDBC/JPA thường là lựa chọn đơn giản, mạnh cho core brokerage thông thường.

## 10. Database migration

**AS-IS:** `ddl-auto: update` ở runtime và `create-drop` trong H2 test. **TARGET:** production schema phải được version bằng Flyway/Liquibase; Hibernate dùng `validate` hoặc `none`.

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: validate
  flyway:
    enabled: true
```

Migration production phải forward-compatible cho rolling deployment:

```text
expand: add nullable/new table/index concurrently where supported
deploy: code writes/reads old + new safely
backfill: resumable and observable
switch: read new after verification
contract: remove old only after all consumers are gone
```

Không sửa migration đã chạy; thêm migration mới. Backup/restore rehearsal và rollback application không đồng nghĩa rollback database.

## 11. Transaction trong ứng dụng

Đặt transaction ở public application use case, ngắn vừa đủ để bảo vệ invariant:

```java
@Transactional
public JournalId postTrade(TradeExecuted trade) {
    var journal = journalFactory.from(trade);
    journal.assertBalanced();
    journalRepository.append(journal);
    outbox.append(TradePosted.from(journal));
    return journal.id();
}
```

Không gọi HTTP chậm trong lúc giữ database locks nếu có thể tách intent/state machine. `@Transactional` không trải qua Kafka/REST chỉ vì annotation bao quanh method. Rollback rule, propagation, isolation và proxy được giải thích ở file `05`; financial patterns nằm ở `06`.

## 12. Spring Security ở mức nền tảng

Authentication trả lời “ai”; authorization trả lời “được làm gì với resource nào”. Một JWT hợp lệ không tự đảm bảo user được đặt lệnh cho account bất kỳ.

```java
@Bean
SecurityFilterChain api(HttpSecurity http) throws Exception {
    return http
            .authorizeHttpRequests(auth -> auth
                    .requestMatchers("/actuator/health/**").permitAll()
                    .requestMatchers("/api/admin/**").hasRole("OPERATIONS")
                    .anyRequest().authenticated())
            .oauth2ResourceServer(oauth -> oauth.jwt(Customizer.withDefaults()))
            .build();
}
```

Identity phải lấy từ validated token; resource ownership/maker-checker cần kiểm ở method/domain boundary. Chi tiết ở `07-api-security-and-compliance.md`.

## 13. Testing theo feedback loop

```mermaid
flowchart TB
    U[Unit/domain tests\nfast and many] --> S[Slice/module tests]
    S --> I[Integration tests\nreal DB/broker]
    I --> C[Contract/E2E tests]
    C --> N[Performance/resilience/security]
```

- Domain test không cần Spring context.
- `@WebMvcTest` kiểm transport/security/error mapping.
- `@DataJpaTest` kiểm mapping/query/constraint.
- Testcontainers kiểm trên đúng database engine, không chỉ H2 compatibility mode.
- `@SpringBootTest` chỉ cho flow cần wiring toàn app.
- Concurrency và crash-window cần test riêng; coverage % không chứng minh invariant đúng.

## 14. Observability và production readiness

Spring Boot Actuator + Micrometer/OpenTelemetry giúp phát metrics/traces; structured logs vẫn cần thiết. Ba lớp tín hiệu:

- technical: request rate/error/duration, JVM, pool, SQL, broker lag;
- business: orders accepted/rejected, duplicate suppressed, journal imbalance, reconciliation breaks;
- security/audit: privileged actions và denied access, tách khỏi debug log.

Không dùng `userId`, `accountId`, `orderId` làm metric label không giới hạn; cardinality sẽ phá monitoring. Dùng chúng trong trace/log có retention/access phù hợp.

Chi tiết SLO, dashboard và runbook ở `09`.

## 15. MVC, WebFlux và virtual threads: quyết định thay vì phong trào

| Lựa chọn | Hợp khi | Tránh khi |
| --- | --- | --- |
| MVC + JPA/JDBC | blocking stack, team quen, transaction relational | không có lý do đặc biệt để tránh. |
| MVC + virtual threads | nhiều blocking I/O, đã benchmark, dependency tương thích | DB pool/downstream là bottleneck thật. |
| WebFlux | pipeline end-to-end reactive, streaming/high concurrency và team hiểu backpressure | vẫn gọi JPA/blocking client trong event loop. |
| Native image | startup/memory density quan trọng và build/test AOT được | long-lived service chưa có pressure, reflection-heavy integration khó. |

“Reactive” không làm business workflow eventual-consistent tốt hơn; “virtual thread” không làm transaction phân tán atomic.

## 16. Technology map theo quy mô

### Một developer / learning

- Java 21, Boot, MVC, JPA, MySQL/PostgreSQL, H2 chỉ cho fast tests.
- JUnit/AssertJ, OpenAPI, Docker Compose optional.
- Tập trung domain, SQL, transaction, test và Git.

### Một team / production-like

- Flyway, Security/OAuth2 Resource Server, Actuator/Micrometer/OTel.
- Testcontainers, architecture/module tests, CI quality/security gates.
- Idempotency, locking, ledger, outbox, backup/restore và runbook.
- Redis/Kafka chỉ khi có use case/tải đo được.

### Nhiều team / microservices

- API gateway/ingress, centralized identity, service ownership.
- Kafka/queue với schema/event governance, outbox/inbox.
- OpenTelemetry end-to-end, SLO/error budget, progressive delivery.
- Contract tests, backward compatibility, database per service.
- Kubernetes/service mesh chỉ khi platform team và operational need biện minh.

## 17. Những thói quen phân biệt code demo và code production

| Demo shortcut | Production discipline |
| --- | --- |
| `Instant.now()` | inject `Clock`, test business time. |
| `ddl-auto=update` | versioned migration + validate. |
| `findAll()` | pagination/filter/index/query budget. |
| user ID trong request | authenticated principal + ownership check. |
| check balance rồi save | reservation + version/lock + DB constraint. |
| call provider rồi save | state machine/idempotency/reconciliation. |
| publish event trực tiếp | transactional outbox/publication registry. |
| retry mọi exception | retry transient + jitter + cap + idempotency. |
| log request/response nguyên bản | structured/redacted logs. |
| one happy-path test | boundaries, duplicate, concurrency, failure, recovery. |

## 18. Checklist tự đánh giá A–Z

Bạn đã hiểu một feature khi có thể giải thích mà không dựa vào annotation magic:

- object nào sở hữu invariant và vì sao;
- byte HTTP đi qua filter/controller/converter ra sao;
- bean nào được tạo, injected, proxied;
- transaction bắt đầu/commit/rollback ở đâu;
- SQL nào chạy, lock/index nào được dùng;
- hai request đồng thời có thể interleave thế nào;
- crash sau từng bước để lại state gì;
- retry có tạo duplicate không;
- signal nào chứng minh feature khỏe;
- rollback/reconcile feature thế nào.

Nếu một câu chưa trả lời được, quay lại file `05`, `06`, `09` và viết một test tái hiện thay vì thêm annotation theo phỏng đoán.

## 19. Nguồn chính thức

- [Java 21 language updates](https://docs.oracle.com/en/java/javase/21/language/)
- [OpenJDK JDK 21 project](https://openjdk.org/projects/jdk/21/)
- [Spring Boot reference](https://docs.spring.io/spring-boot/reference/)
- [Spring Framework IoC container](https://docs.spring.io/spring-framework/reference/core/beans.html)
- [Spring MVC](https://docs.spring.io/spring-framework/reference/web/webmvc.html)
- [Spring Data JPA reference](https://docs.spring.io/spring-data/jpa/reference/)
- [Spring Security reference](https://docs.spring.io/spring-security/reference/)
- [Spring Boot Testcontainers](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html)

Version cụ thể và chiến lược upgrade của repository được giữ ở `11-technology-radar-and-roadmap.md` để tài liệu nền tảng này không lỗi thời chỉ vì một patch release.
