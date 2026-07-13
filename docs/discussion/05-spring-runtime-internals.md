# Spring Runtime Internals: Bean, Proxy, MVC, Transaction Và JPA Hoạt Động Thế Nào

## 1. Mental model quan trọng nhất

Spring không “chui vào” mọi object Java. Spring chỉ áp dụng dependency injection, lifecycle callback và AOP cho object do `ApplicationContext` quản lý—gọi là bean. Phần lớn annotation như `@Transactional`, `@Async`, method security và cache hoạt động nhờ **proxy/interceptor**, không phải JVM tự đổi semantics của method.

```mermaid
flowchart LR
    Caller --> Proxy[Spring proxy]
    Proxy --> I1[Security interceptor]
    I1 --> I2[Transaction interceptor]
    I2 --> I3[Observation/cache/...]
    I3 --> Target[Application service target]
    Target --> Repo[Repository proxy]
```

Từ mental model này suy ra các lỗi kinh điển:

- tự tạo `new MyService()` thì Spring không inject/proxy object đó;
- method nội bộ gọi method khác trên `this` có thể bypass proxy;
- transaction chỉ bao phủ lời gọi đi qua proxy;
- một annotation không tự mở transaction qua HTTP/Kafka/database khác;
- bean singleton không được giữ mutable request state.

## 2. `ApplicationContext` được xây ra sao

### 2.1 Bean definition trước, bean instance sau

Trong lúc startup, Spring thu thập metadata từ:

- `@Configuration` + `@Bean`;
- component scan (`@Component`, `@Service`, `@Repository`, `@Controller`);
- auto-configuration imports;
- programmatic registrars/initializers.

Metadata trở thành `BeanDefinition`: type, scope, factory method, qualifiers, lazy/primary và lifecycle metadata. Sau đó context mới instantiate các non-lazy singleton và wire dependencies.

```mermaid
sequenceDiagram
    participant Boot
    participant BF as BeanFactory
    participant PP as Factory/Post Processors
    participant B as Bean
    Boot->>BF: register bean definitions
    BF->>PP: BeanFactoryPostProcessor changes metadata
    BF->>B: instantiate constructor
    BF->>B: inject dependencies/properties
    BF->>PP: BeanPostProcessor before init
    BF->>B: @PostConstruct / init
    BF->>PP: BeanPostProcessor after init / wrap proxy
    BF-->>Boot: singleton ready
```

`BeanFactoryPostProcessor` thay bean metadata trước khi object tồn tại. `BeanPostProcessor` can thiệp instance; infrastructure cho AOP có thể trả về proxy thay vì target trực tiếp.

### 2.2 Dependency resolution

Spring resolve chủ yếu theo type, rồi dùng `@Qualifier`, `@Primary`, tên bean hoặc collection. Constructor có hai implementation cùng interface mà không qualifier sẽ fail startup—đây là fail-fast tốt.

```java
interface MarketPricePort { Price load(Ticker ticker); }

@Component("primaryMarketData")
final class VendorAMarketPriceAdapter implements MarketPricePort { /* ... */ }

@Component("fallbackMarketData")
final class VendorBMarketPriceAdapter implements MarketPricePort { /* ... */ }

@Service
final class ValuationService {
    ValuationService(@Qualifier("primaryMarketData") MarketPricePort prices) { /* ... */ }
}
```

Constructor cycle (`A -> B -> A`) thường báo thiết kế responsibility sai. Đừng che bằng field injection/lazy nếu chưa xem lại boundary; domain event hoặc tách orchestration có thể hợp lý hơn.

### 2.3 Scope và thread safety

| Scope | Lifecycle | Lưu ý |
| --- | --- | --- |
| singleton | một instance mỗi context | mặc định; phải stateless/thread-safe. |
| prototype | tạo mỗi lần resolve | Spring không quản lý đầy đủ destruction. |
| request | một instance mỗi HTTP request | cần web context/proxy nếu inject vào singleton. |
| session | một instance mỗi HTTP session | tránh lưu authoritative state. |

Service hiện tại dùng local variables và final dependencies nên phù hợp singleton. Nếu thêm field như `private UUID currentUserId`, nhiều request sẽ ghi đè lẫn nhau.

## 3. Auto-configuration không phải phép màu

Auto-configuration dùng điều kiện như:

- class có trên classpath;
- bean chưa được user định nghĩa;
- property có giá trị;
- loại application là servlet/reactive;
- resource/configuration tồn tại.

Ví dụ khái niệm:

```java
@AutoConfiguration
@ConditionalOnClass(DataSource.class)
@ConditionalOnMissingBean(DataSource.class)
class DataSourceAutoConfiguration { /* ... */ }
```

Khi dependency JPA và JDBC driver có mặt cùng `spring.datasource.*`, Boot tạo `DataSource`, entity manager factory, transaction manager và repository infrastructure. User-defined bean thường “back off” auto-config tương ứng.

Debug startup:

1. bật `--debug` hoặc xem condition evaluation report;
2. đọc bean creation exception từ nguyên nhân gốc cuối cùng;
3. kiểm tra active profiles/property source;
4. dùng Actuator `conditions`, `beans`, `configprops` chỉ trong management network được bảo vệ;
5. không sửa bằng cách thêm ngẫu nhiên `@ComponentScan` rộng hơn.

## 4. AOP proxy hoạt động thế nào

### 4.1 JDK proxy và class-based proxy

- JDK dynamic proxy triển khai interface của target.
- Class-based proxy tạo subclass runtime; final class/method và visibility có giới hạn tùy cơ chế.
- Caller giữ reference tới proxy; proxy chạy interceptor rồi delegate target.

Bạn không nên phụ thuộc chi tiết proxy type trong business code. Đặt cross-cutting annotation trên public application methods và gọi qua injected bean.

### 4.2 Self-invocation trap

```java
@Service
class SettlementService {
    public void settleBatch(List<Trade> trades) {
        for (var trade : trades) {
            settleOne(trade); // gọi this.settleOne(), không qua proxy
        }
    }

    @Transactional(propagation = Propagation.REQUIRES_NEW)
    public void settleOne(Trade trade) { /* ... */ }
}
```

Ý định “mỗi trade một transaction mới” có thể không xảy ra vì `settleOne` được gọi nội bộ. Các hướng đúng tùy use case:

- tách `SettleOneTradeUseCase` thành bean riêng;
- dùng `TransactionTemplate` khi transaction boundary động là bản chất workflow;
- đổi batch design/chunking;
- tránh self-inject/AopContext vì làm code khó hiểu/test.

### 4.3 Advice ordering

Security, retry, transaction, metrics có thể cùng wrap một method. Thứ tự thay đổi semantics: retry bên ngoài transaction tạo transaction mới mỗi attempt; retry bên trong có thể lặp trong transaction đã rollback-only. Phải thiết kế/test thứ tự, không mặc định annotation combination luôn đúng.

## 5. `@Transactional` bên trong

### 5.1 Luồng cơ bản

```mermaid
sequenceDiagram
    participant C as Caller
    participant P as Transaction proxy
    participant TM as TransactionManager
    participant S as Service target
    participant EM as EntityManager
    participant DB as Database
    C->>P: handle(command)
    P->>TM: get/start transaction
    TM->>EM: bind persistence context to thread
    P->>S: invoke target
    S->>EM: load/change/persist
    S-->>P: return
    P->>TM: commit
    TM->>EM: flush SQL
    EM->>DB: statements + COMMIT
    DB-->>C: durable result
```

Nếu target ném exception phù hợp rollback rule, interceptor yêu cầu rollback. Mặc định Spring `@Transactional` rollback cho unchecked exception/error, không phải mọi checked exception; `jakarta.transaction.Transactional` có semantics cấu hình tương tự nhưng ít option Spring-specific hơn. Chọn một style nhất quán.

### 5.2 Transaction không bắt đầu lúc annotation được đọc

Nó bắt đầu khi runtime call đi qua proxy. Các trường hợp hay không có hiệu lực:

- object không phải Spring bean;
- self-invocation;
- method không proxy được trong cấu hình tương ứng;
- gọi từ lifecycle quá sớm trước proxy hoàn tất;
- test gọi object tự new;
- dùng transaction manager khác data source/resource cần bảo vệ.

### 5.3 Propagation

| Propagation | Nghĩa thực tế | Khi dùng |
| --- | --- | --- |
| `REQUIRED` | join transaction hiện có, nếu không thì tạo | mặc định use case. |
| `REQUIRES_NEW` | suspend transaction ngoài, tạo transaction độc lập | audit/outcome cần commit riêng rất có chủ đích; tốn connection. |
| `MANDATORY` | phải có transaction ngoài | internal operation không được gọi độc lập. |
| `SUPPORTS` | có thì join, không thì chạy ngoài | read/helper ít dùng cho financial write. |
| `NOT_SUPPORTED` | suspend transaction | I/O dài không nên giữ DB transaction. |
| `NESTED` | savepoint nếu manager/resource hỗ trợ | không phải transaction độc lập; cần hiểu driver. |

`REQUIRES_NEW` trong loop có thể làm cạn pool: transaction ngoài giữ một connection, mỗi thread cần thêm connection trong. Đừng dùng để “cứu” thiết kế batch chưa rõ.

### 5.4 Rollback-only và `UnexpectedRollbackException`

```java
@Transactional
public void post() {
    try {
        repository.save(invalidEntity); // flush/DB error có thể mark rollback-only
    } catch (RuntimeException ignored) {
        auditRepository.save(...);       // vẫn ở transaction đã hỏng
    }
}
```

Bắt exception không tự làm transaction lành lại. Khi outer method return, commit có thể ném `UnexpectedRollbackException`. Audit outcome độc lập cần boundary riêng có chủ đích hoặc out-of-band evidence, nhưng không được làm mất atomic link với business fact.

### 5.5 Isolation và anomaly

| Anomaly | Minh họa fintech |
| --- | --- |
| dirty read | đọc balance chưa commit. |
| non-repeatable read | cùng transaction đọc account hai lần ra hai version. |
| phantom | hai lần query open orders có thêm row mới. |
| lost update | hai buy cùng đọc cash 1 triệu rồi ghi đè nhau. |
| write skew | hai rule check ở hai row riêng cùng pass nhưng invariant tổng bị phá. |

Isolation name không đủ để kết luận; behavior phụ thuộc database/engine/query/index. `@Version`, row lock, unique/check constraint, atomic update hoặc serialization theo account có thể cần kết hợp.

### 5.6 Read-only

`@Transactional(readOnly = true)` là hint/optimization tùy driver/provider, không phải security control cấm mọi write. DB account/permission, code boundary và test mới bảo vệ append-only/read-only thật.

## 6. Persistence context và Hibernate

### 6.1 Unit of work

Trong một persistence context, cùng entity identity thường map tới cùng Java instance. Hibernate theo dõi snapshot/dirty state và phát SQL ở flush, không nhất thiết ngay khi gọi setter/save.

```mermaid
stateDiagram-v2
    [*] --> Transient
    Transient --> Managed: persist
    Managed --> Detached: clear/close
    Detached --> Managed: merge returns managed copy
    Managed --> Removed: remove
    Removed --> [*]: flush/commit
```

`merge(detached)` không biến chính instance truyền vào thành managed; nó copy state vào managed instance trả về. Đây là một lý do mapping domain record ↔ JPA entity nên rõ và test kỹ.

### 6.2 Flush khác commit

- Flush đồng bộ changes thành SQL; transaction vẫn có thể rollback.
- Query đôi khi trigger auto-flush để kết quả nhất quán.
- Constraint violation có thể xuất hiện ở flush/commit, không đúng dòng `save()` bạn tưởng.
- `saveAndFlush()` không làm data durable nếu transaction chưa commit.

### 6.3 `save()` không có nghĩa append-only

Spring Data `JpaRepository.save()` có thể `persist` hoặc `merge` tùy entity-new detection. Nếu ID đã tồn tại, SQL update có thể xảy ra. Vì vậy domain `record` immutable và adapter chỉ gọi `save(new Entity())` chưa chứng minh ledger table append-only.

Financial ledger cần nhiều lớp:

- repository interface chỉ expose `append`/query;
- unique keys và immutable metadata;
- DB role không có update/delete hoặc trigger/temporal/tamper-evidence theo threat model;
- monitoring/audit/reconciliation;
- reversal thay mutation.

### 6.4 Lazy loading và OSIV

**AS-IS:** `spring.jpa.open-in-view=false`. Đây là lựa chọn tốt: không giữ persistence context xuyên web rendering và không để controller vô tình query DB. Hệ quả mong muốn là application/query layer phải fetch đủ data và map DTO trong transaction.

Nếu truy cập lazy association ngoài context sẽ có `LazyInitializationException`; cách sửa không phải bật OSIV ngay, mà thiết kế fetch plan/projection/use case đúng.

### 6.5 N+1

```java
var orders = orderRepository.findAll();           // 1 query
for (var order : orders) {
    order.getExecutions().size();                  // có thể N query
}
```

Công cụ sửa tùy query:

- fetch join/entity graph;
- DTO projection;
- batch fetch;
- explicit bulk query `WHERE id IN (...)`;
- read model riêng.

Luôn giữ pagination semantics: fetch-join nhiều collection với page có thể nhân row/sai page. Đo SQL/query plan thay vì đặt `EAGER` toàn hệ thống.

### 6.6 Mapping precision và enums

- `BigDecimal` cần `precision/scale` phù hợp và test round-trip.
- `EnumType.STRING` an toàn hơn ordinal, nhưng rename value là data migration/event compatibility change.
- `Instant` cần quy ước UTC tại driver/database.
- UUID storage/index trade-off khác giữa engine (`CHAR`, binary, native type); đo và thống nhất.

## 7. Spring Data repository proxy

Khi interface kế thừa `JpaRepository`, Spring tạo implementation runtime. Derived query name được parse thành query; custom implementation/specification/projection vẫn có thể dùng.

```java
interface SpringDataOrderRepository
        extends JpaRepository<OrderEntity, UUID>,
                JpaSpecificationExecutor<OrderEntity> {
    Optional<OrderEntity> findByInvestorIdAndIdempotencyKey(UUID investorId, String key);
}
```

Đừng để Spring Data interface tràn vào domain/application port. Output port nên dùng business vocabulary:

```java
interface OrderRepository {
    Optional<Order> findByClientRequest(UUID investorId, String idempotencyKey);
    void append(Order order);
}
```

Adapter quyết định dùng JPA Specification/SQL. Nhờ đó application không biết `Pageable`, entity manager hoặc query method internals trừ khi pagination là part của use-case contract.

## 8. Spring MVC bên trong một request

### 8.1 Filter, interceptor, advice khác nhau

| Cơ chế | Vị trí | Hợp cho |
| --- | --- | --- |
| Servlet `Filter` | trước/sau `DispatcherServlet` | security chain, correlation, request wrapper. |
| `HandlerInterceptor` | quanh controller selection/invocation | locale, handler metadata; không thay security core. |
| `@ControllerAdvice` | exception/binding/response concerns | Problem Details/error mapping. |
| AOP | quanh Spring bean method | transaction, metric, policy cross-cutting có kiểm soát. |

Security filter chạy trước controller. Nếu client gửi `userId`, controller vẫn phải bỏ qua/đối chiếu với authenticated principal; validation chỉ chứng minh UUID đúng format.

### 8.2 Argument resolution và conversion

`DispatcherServlet` tìm handler, argument resolvers lấy path/query/header/body/principal, `HttpMessageConverter` (thường Jackson) deserialize JSON, Bean Validation chạy với `@Valid`, sau đó controller được gọi. Return value lại qua handler/converter để serialize.

Deserialization không nên có side effect. API DTO tách domain để không cho client set field nội bộ như `status`, `reviewer`, `createdAt`.

### 8.3 Exception mapping

Map theo semantics ổn định:

| Failure | HTTP thường dùng |
| --- | --- |
| malformed JSON / field validation | `400` |
| unauthenticated | `401` |
| authenticated nhưng không đủ quyền | `403` |
| resource không tồn tại/không được lộ | `404` tùy policy |
| state conflict/duplicate/idempotency mismatch | `409` |
| semantic rule không xử lý được | `422` nếu contract chọn |
| rate limit | `429` |
| dependency tạm lỗi | `503`/domain async status, không luôn pass-through |

**AS-IS:** `ApiErrorHandler` map mọi `DomainException` về `400`, đủ cho demo nhưng làm client khó phân biệt not-found, conflict và business rejection.

## 9. Luồng `POST /api/orders` hiện tại

```mermaid
sequenceDiagram
    participant HTTP as HTTP client
    participant MVC as DispatcherServlet/controller
    participant TX as Transaction proxy
    participant OS as OrderApplicationService
    participant Repos as JPA adapters/repositories
    participant DB as H2/MySQL
    HTTP->>MVC: POST body includes userId
    MVC->>MVC: deserialize + @Valid
    MVC->>TX: placeOrderUseCase.handle(command)
    TX->>OS: begin local transaction
    OS->>Repos: load stock and portfolio
    OS->>OS: submit.accept.fill + validate cash/holding
    OS->>Repos: save order + cash + securities + fee + portfolio
    TX->>DB: flush and commit
    DB-->>HTTP: IDs serialized as JSON
```

Điều đang được transaction bảo vệ: các write trong cùng datasource rollback cùng nhau nếu exception xảy ra trước commit.

Điều transaction **không** tự bảo vệ:

- hai request đồng thời đều đọc cùng portfolio vì không lock/version;
- POST retry tạo order khác vì không idempotency key;
- append-only ở lần gọi repository khác;
- user ownership vì không security;
- external market/payment operation;
- financial balance vì ledger/projection model chưa chốt.

## 10. Transactional event và async

Spring application event mặc định đồng bộ trên calling thread. `@TransactionalEventListener` có phase như AFTER_COMMIT, nhưng event in-memory sau commit có thể mất nếu process chết. `@Async` chỉ đổi thread/executor; nó không tạo durability.

```mermaid
flowchart LR
    TX[Business transaction] --> MEM[In-memory event]
    MEM --> ASYNC[Async listener]
    CRASH{{Crash after commit?}} -. event can be lost .-> ASYNC
```

Cho notification không quan trọng, rủi ro có thể chấp nhận. Cho portfolio/accounting integration cần recovery, dùng transactional outbox hoặc Spring Modulith event publication registry với retry/republication phù hợp, rồi consumer idempotent.

## 11. `@Async`, scheduler và context

- `@Async` cũng dựa trên proxy; self-invocation trap vẫn tồn tại.
- Thread pool phải bounded, có rejection/backpressure và metrics.
- Transaction/thread-local security/MDC không tự truyền sang thread mới trừ khi được framework/instrumentation hỗ trợ.
- Scheduled job chạy trên nhiều replicas sẽ chạy nhiều lần nếu không coordinate; design job idempotent và dùng leader/DB lock/partition ownership.
- Không giữ một transaction cho cả batch hàng triệu row; chunk/checkpoint/restart.

```java
@Scheduled(cron = "${fintrade.eod.cron}", zone = "Asia/Bangkok")
void requestCloseOfDay() {
    closeOfDayCoordinator.startIfAbsent(businessCalendar.currentDate());
}
```

`startIfAbsent` phải có unique constraint theo market/business date; scheduler lock đơn thuần không thay business idempotency.

## 12. Security proxy và method authorization

Spring Security servlet chain xác thực request và đặt `Authentication` vào security context. Method security lại dùng interceptor quanh bean method:

```java
@PreAuthorize("hasAuthority('SCOPE_trade') and @ownership.canTrade(#accountId, authentication)")
public OrderId place(UUID accountId, PlaceOrder command) { /* ... */ }
```

URL rule là hàng rào đầu; method/domain authorization bảo vệ use case được gọi từ HTTP, message hoặc admin tool. Không dùng method expression phức tạp đến mức business policy ẩn trong chuỗi; policy quan trọng nên là typed component/domain decision và có test.

## 13. Cách debug theo tầng

### Startup fail

1. Tìm root `Caused by`, bean name và condition.
2. Kiểm classpath/version/BOM, profile và property binding.
3. Kiểm duplicate bean/cycle/component scan.
4. Dùng condition report; không thêm annotation mò.

### Transaction không rollback

1. Object có phải bean/proxy không?
2. Lời gọi có self-invocation không?
3. Exception type có khớp rollback rule, có bị catch không?
4. Repository có dùng cùng transaction manager/datasource không?
5. Có async/new thread không?
6. Test có tự tạo object hay wrap transaction ngoài không?

### Query chậm/N+1

1. Bật SQL timing/query metrics ở non-production có kiểm soát.
2. Capture query plan và rows scanned/returned.
3. Xem fetch plan, pagination, index, connection pool.
4. Đo lại bằng data volume thật; không chỉ H2 vài row.

### Connection pool cạn

1. Slow query/external I/O trong transaction?
2. `REQUIRES_NEW` lồng nhau?
3. Leak/stream chưa đóng?
4. Pool size có vượt DB capacity khi nhân số replicas?
5. Thread concurrency có lớn hơn downstream capacity quá nhiều?

## 14. Best practices tóm tắt

1. Constructor injection, singleton stateless.
2. Transaction ở application use-case boundary, không ở controller tùy tiện.
3. Không dựa vào self-invoked annotations.
4. Domain object không phụ thuộc Spring/JPA.
5. OSIV tắt; explicit query/projection.
6. Migration quản lý schema; Hibernate validate.
7. DB constraint + lock/version bảo vệ invariant, validation Java cho error sớm.
8. Async/event durable khi business cần recovery; consumer idempotent.
9. Security principal từ framework, ownership ở use case.
10. Debug bằng call path, proxy, transaction, SQL và telemetry—không bằng annotation cargo cult.

## 15. Nguồn chính thức

- [Spring IoC container](https://docs.spring.io/spring-framework/reference/core/beans.html)
- [Spring AOP proxying mechanisms](https://docs.spring.io/spring-framework/reference/core/aop/proxying.html)
- [Spring declarative transaction implementation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-decl-explained.html)
- [Using `@Transactional`](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/annotations.html)
- [Spring MVC `DispatcherServlet`](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet.html)
- [Spring Data JPA reference](https://docs.spring.io/spring-data/jpa/reference/)
- [Spring Modulith application events](https://docs.spring.io/spring-modulith/reference/events.html)

Những phần “bên trong” được mô tả ở mức mental model ổn định. Chi tiết implementation có thể đổi theo version; khi debug class cụ thể, đối chiếu reference/Javadoc đúng version được resolve trong Gradle.
