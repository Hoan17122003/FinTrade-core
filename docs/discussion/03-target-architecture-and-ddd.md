# Kiến Trúc Đích, DDD Và Modular Monolith Cho FinTradeCore

## 1. Kết luận kiến trúc

**TARGET:** tiếp tục dùng **modular monolith** trong giai đoạn hiện tại, nhưng biến ranh giới package đang có thành ranh giới module kiểm chứng được, dùng một relational database với ownership bảng rõ ràng, local ACID transaction cho financial invariant và reliable event publication cho side effect thứ cấp.

Không tách microservice chỉ để có “kiến trúc lớn”. Một service phân tán làm tăng thêm network failure, eventual consistency, schema/event compatibility, observability, deployment, on-call và chi phí phục hồi. Chỉ tách khi có ít nhất một áp lực thật: team ownership độc lập, tải/latency khác biệt rõ, isolation bảo mật, release cadence riêng hoặc blast radius cần giảm.

```mermaid
flowchart TB
    UI[Investor / Backoffice clients] --> API[FinTradeCore deployable]
    subgraph API[Modular monolith]
        ID[Identity & Access]
        ISS[Issuer & Listing]
        SM[Stock Master]
        ORD[Order Management]
        EXEC[Execution & Settlement]
        PAY[Wallet & Payments]
        LED[Ledger & Accounting]
        PORT[Portfolio & PnL]
        RISK[Risk & Compliance]
        OPS[Operations & Reporting]
    end
    API --> DB[(Relational database\nschema ownership by module)]
    API --> OUTBOX[(Outbox / event publication registry)]
    OUTBOX --> EXT[eKYC / payment / market data / notification]
```

`Execution & Settlement`, `Wallet & Payments`, `Identity`, `Risk` và `Operations` trong sơ đồ là **TARGET**; chúng chưa tồn tại đầy đủ trong source hiện tại.

## 2. Ba mức kiến trúc cần phân biệt

| Mức | Câu hỏi | Ví dụ trong FinTradeCore |
| --- | --- | --- |
| Domain architecture | Business được chia thành năng lực nào? | order, ledger, listing, portfolio, risk. |
| Application architecture | Code gọi nhau và giữ invariant thế nào? | use-case port → application service → domain → output port. |
| Deployment architecture | Process/node/service chạy ở đâu? | hiện tại một Spring Boot process và một database. |

Một package đẹp không tự động là microservice; một microservice cũng không tự động có domain boundary tốt. Hãy ổn định hai mức đầu trước khi thay đổi mức deployment.

## 3. DDD bằng ngôn ngữ FinTradeCore

### 3.1 Ubiquitous language

Đội Business, Operations và Engineering phải dùng cùng một nghĩa:

- `Order`: ý định mua/bán, không phải bản thân giao dịch đã khớp.
- `Execution/Fill`: một lần khớp; một order có thể có 0..n fills.
- `Trade`: kết quả kinh tế được tạo từ một fill và đi vào clearing/settlement.
- `Settlement`: chuyển giao tiền và chứng khoán có hiệu lực; không đồng nghĩa lúc order được nhận.
- `Ledger entry`: fact tài chính bất biến; không phải cache số dư.
- `Position`: lượng chứng khoán được suy ra; phải nói rõ `trade-date`, `settled` hay `available`.
- `Balance`: luôn cần qualifier như `book`, `available`, `reserved`, `pending`.
- `Reversal`: entry đảo tác động một entry trước, không xóa entry trước.

Tên code/API/event phải giữ đúng ngôn ngữ này. Ví dụ `placeOrder()` không nên âm thầm ngụ ý `settleTrade()` trong production.

### 3.2 Entity, value object, aggregate

| Khái niệm | Nhận diện | Ví dụ |
| --- | --- | --- |
| Entity | Có identity và lifecycle | `Order`, `ListingApplication`, `PaymentTransaction`. |
| Value object | Quan trọng ở giá trị, immutable | `Money`, `Quantity`, `Ticker`, `BusinessDate`. |
| Aggregate | Consistency boundary; chỉ sửa qua aggregate root | `Order` cùng state transition và executions thuộc nó. |
| Domain service | Rule không thuộc tự nhiên một entity | fee calculation, eligibility policy. |
| Domain event | Fact business đã xảy ra, dùng thì quá khứ | `OrderAccepted`, `TradeExecuted`. |

Aggregate không phải “object graph càng lớn càng tốt”. `Portfolio` không nên chứa mọi order, ledger entry và price vì sẽ tạo lock nóng, load graph khổng lồ và transaction quá rộng.

### 3.3 Invariant và policy

- **Invariant** phải đúng ngay khi transaction commit: cùng một idempotency key không tạo hai order; debit và credit của một journal phải cân bằng; order không fill quá remaining quantity.
- **Policy** có thể thay đổi/version: fee rate, risk threshold, listing criteria.
- **Projection** có thể tạm trễ và rebuild: portfolio dashboard, allocation theo ngành, daily chart.

Sai lầm phổ biến là dùng async event cho invariant cần atomic, hoặc giữ mọi read model trong transaction chỉ vì muốn “nhất quán tuyệt đối”.

## 4. Context map đích

```mermaid
flowchart LR
    IAM[Identity & Access] -->|principal, account state| ORD[Order]
    KYC[KYC Integration] -->|verification status| IAM
    ISS[Issuer & Listing] -->|approved listing| SM[Stock Master]
    MD[Market Data] -->|tradable price/reference| ORD
    SM -->|instrument terms/status| ORD
    RISK[Risk & Compliance] -->|decision / restriction| ORD
    ORD -->|order accepted| EXEC[Execution]
    EXEC -->|trade executed| LED[Ledger & Accounting]
    PAY[Wallet & Payments] -->|cash journal| LED
    LED -->|ledger facts| PORT[Portfolio & PnL]
    MD -->|price ticks/snapshots| PORT
    LED -->|financial facts| OPS[Reconciliation / EOD]
    PAY -->|provider statement| OPS
    EXEC -->|venue/custody records| OPS
```

### Ownership đề xuất

| Context | Sở hữu authoritative data | Không nên sở hữu |
| --- | --- | --- |
| Identity & Access | identity link, roles, account restriction | cash balance, order. |
| Issuer & Listing | issuer, application, criteria decision | live price, holding. |
| Stock Master | instrument terms, status, taxonomy | order lifecycle. |
| Order | command/lifecycle/reservation reference | authoritative cash/holding ledger. |
| Execution | fill/trade lifecycle, venue reference | user portfolio view. |
| Wallet & Payments | payment intent/callback/payout lifecycle | tự sửa ledger history. |
| Ledger & Accounting | journals/postings, fee facts, period state | market-price cache. |
| Portfolio & P&L | rebuildable positions/valuation/read models | financial truth gốc. |
| Risk & Compliance | versioned rules, decisions, cases | sửa order/ledger ngoài governed command. |
| Operations | reconciliation batch, breaks, statements, evidence | bypass các context để patch dữ liệu. |

## 5. Hexagonal architecture áp dụng đúng

### 5.1 Dependency direction

```mermaid
flowchart TB
    WEB[adapter.in.web] --> PIN[application.port.in]
    PIN --> APP[application.service]
    APP --> DOM[domain.model]
    APP --> POUT[application.port.out]
    JPA[adapter.out.persistence] --> POUT
    JPA --> DOM
    WEB -. không được gọi .-> JPA
    DOM -. không phụ thuộc .-> SPRING[Spring/JPA/HTTP]
```

Quy tắc cốt lõi:

1. Domain model không import Spring, JPA, HTTP hoặc Kafka.
2. Input adapter chuyển transport DTO thành command/query; không đặt business rule ở controller.
3. Application service điều phối transaction và port; rule cốt lõi nằm trong aggregate/policy.
4. Output port diễn tả nhu cầu domain, không sao chép máy móc API của `JpaRepository`.
5. Persistence adapter chịu trách nhiệm mapping domain ↔ entity và tối ưu query.

### 5.2 Ví dụ use case

```java
// application/port/in/AcceptOrderUseCase.java
public interface AcceptOrderUseCase {
    AcceptOrderResult accept(AcceptOrderCommand command);

    record AcceptOrderCommand(
            UUID investorId,
            UUID instrumentId,
            Side side,
            Quantity quantity,
            Money limitPrice,
            String idempotencyKey
    ) {}
}
```

```java
// application/service/AcceptOrderService.java
@Service
final class AcceptOrderService implements AcceptOrderUseCase {
    private final LoadAccountPort accounts;
    private final LoadInstrumentPort instruments;
    private final ReserveAssetPort reservations;
    private final OrderRepository orders;
    private final DomainEventPublisher events;
    private final Clock clock;

    @Override
    @Transactional
    public AcceptOrderResult accept(AcceptOrderCommand cmd) {
        return orders.findResultByIdempotencyKey(cmd.investorId(), cmd.idempotencyKey())
                .orElseGet(() -> acceptFirstTime(cmd));
    }

    private AcceptOrderResult acceptFirstTime(AcceptOrderCommand cmd) {
        var account = accounts.requireTradable(cmd.investorId());
        var instrument = instruments.requireTradable(cmd.instrumentId());
        var order = Order.submit(cmd, account, instrument, clock.instant());

        // Reserve là invariant đồng bộ; notification là side effect bất đồng bộ.
        var reservation = reservations.reserveFor(order);
        order.accept(reservation.id(), clock.instant());
        orders.save(order);
        events.publish(order.pullDomainEvents());
        return AcceptOrderResult.from(order);
    }
}
```

Đây là **BLUEPRINT**: tên port và entity chưa có trong repository. Điểm thiết kế cần học là command không biết HTTP, service đặt transaction ở use case, `Clock` kiểm soát thời gian, và retry được chặn bởi idempotency ở cả code lẫn database.

## 6. Package/module layout đích

Một layout có thể tiến hóa từ code hiện tại:

```text
com.fintrade.core
├── identity
├── issuerlisting
├── stock
├── order
│   ├── api                 # public contracts cho module khác
│   ├── domain
│   ├── application
│   └── adapter
├── execution
├── payment
├── ledger
├── portfolio
├── risk
├── operations
└── sharedkernel            # rất nhỏ: IDs, Money; không thành “misc”
```

Trong mỗi module, package mặc định nên private với module khác; chỉ `api` hoặc named interface được dùng. Tránh `shared` chứa repository, DTO hoặc utility business từ mọi nơi vì nó phá ownership.

### Spring Modulith như guardrail

Spring Modulith có thể mô hình hóa, verify, test và document logical modules trong một Spring Boot app. Ví dụ test kiến trúc **BLUEPRINT**:

```java
class ModularityTest {
    @Test
    void moduleBoundariesMustBeValid() {
        ApplicationModules.of(CoreApplication.class).verify();
    }

    @Test
    void writeModuleDocumentation() {
        new Documenter(ApplicationModules.of(CoreApplication.class))
                .writeModulesAsPlantUml()
                .writeIndividualModulesAsPlantUml();
    }
}
```

Không thêm dependency chỉ để trang trí. Trước hết phải thống nhất public API và allowed dependencies, sau đó mới bật verification trong CI.

## 7. Transaction boundary và event boundary

### 7.1 Đồng bộ trong local transaction

Giữ cùng transaction nếu failure của một bước bắt buộc rollback toàn bộ invariant:

- tạo journal header và tất cả postings cân bằng;
- ghi order acceptance và reservation tương ứng;
- chuyển state với optimistic version check;
- ghi business data cùng outbox record.

### 7.2 Sau commit hoặc async

Có thể eventual consistent nếu rebuild/retry được:

- notification;
- search index;
- portfolio dashboard;
- analytics;
- report không quyết định ngay việc chấp nhận lệnh.

```mermaid
sequenceDiagram
    participant C as Controller
    participant A as Application service
    participant DB as Database
    participant O as Outbox relay
    participant P as Projection consumer
    C->>A: command + idempotency key
    A->>DB: business rows + outbox (one TX)
    DB-->>A: commit
    A-->>C: accepted
    O->>DB: claim unpublished event
    O->>P: at-least-once delivery
    P->>P: deduplicate by eventId
    P-->>O: ack
```

Outbox đóng crash window giữa database commit và publish; nó không loại bỏ duplicate. Consumer vẫn cần inbox/unique constraint và handler idempotent.

## 8. Kiến trúc theo quy mô

| Giai đoạn | Dấu hiệu | Kiến trúc nên dùng | Chưa cần |
| --- | --- | --- | --- |
| Learning/demo | 1 người, simulated fill, dữ liệu không thật | một Boot app, H2/MySQL, domain test | Kafka, service mesh, Kubernetes. |
| Production-like nhỏ | 1 team, tiền mô phỏng/limited pilot | modular monolith, PostgreSQL/MySQL HA, Flyway, security, ledger, outbox, observability | tách database/service đại trà. |
| Product tăng trưởng | nhiều instance, integration thật, worker tải khác | stateless app scale ngang, queue/Kafka cho async, read replicas/cache có kiểm soát | saga ở mọi nơi. |
| Multi-team/regulated | ownership độc lập, SLO/blast radius khác | tách service theo bounded context đã ổn định, database per service, contract governance | shared DB cross-service writes. |
| High-throughput trading | latency/throughput được đo và rất cao | execution path chuyên biệt, partitioning, careful concurrency, có thể event log riêng | ép toàn hệ thống reactive/low-latency. |

### Modular monolith scale ngang được không?

Có. Process stateless có thể chạy nhiều replica sau load balancer. Cần chuyển session/job lock ra hạ tầng phù hợp, dùng optimistic/pessimistic locking đúng chỗ, idempotency, connection-pool sizing và singleton scheduler có distributed coordination. “Monolith” nói về deployable boundary, không đồng nghĩa chỉ chạy một máy.

## 9. Khi và cách tách microservice

### Fitness function trước khi tách

Một candidate chỉ nên tách nếu trả lời “có” cho phần lớn câu hỏi:

- Domain và public contract đã ổn định qua nhiều iteration?
- Có team sở hữu code, dữ liệu, deploy và on-call end-to-end?
- Có nhu cầu scale/release/security isolation khác phần còn lại?
- Chấp nhận eventual consistency và có compensating workflow?
- Có tracing, contract test, event catalog, SLO và runbook?
- Có kế hoạch migrate/backfill/dual-read mà không mất financial truth?

### Strangler sequence

```mermaid
flowchart LR
    A[Enforce package boundary] --> B[Replace direct calls with module API/events]
    B --> C[Separate schema ownership]
    C --> D[Run consumer in-process]
    D --> E[Extract worker/service]
    E --> F[Route traffic gradually]
    F --> G[Remove old path after reconciliation]
```

Không bắt đầu bằng việc copy bảng sang database mới. Bắt đầu bằng ownership, contract và quan sát dependency.

## 10. C4 deployment view đề xuất cho production-like

```mermaid
flowchart TB
    USER[Investor / Operations] --> WAF[WAF / Load balancer]
    WAF --> A1[FinTradeCore replica 1]
    WAF --> A2[FinTradeCore replica 2]
    A1 --> DB[(Primary relational DB)]
    A2 --> DB
    DB --> RR[(Read replica - optional)]
    A1 --> CACHE[(Redis - optional, non-authoritative)]
    A2 --> CACHE
    A1 --> MQ[(Kafka/queue - when justified)]
    A2 --> MQ
    MQ --> WORKER[Async workers]
    A1 --> OTEL[OTel Collector]
    A2 --> OTEL
    WORKER --> OTEL
    OTEL --> OBS[Metrics / logs / traces backend]
    A1 --> SECRETS[Secrets/KMS]
    A2 --> SECRETS
```

Redis không được là nguồn duy nhất của balance; read replica không phục vụ read-after-write nếu replication lag làm sai quyết định; Kafka không thay thế ledger database.

## 11. Architecture Decision Record mẫu

```markdown
# ADR-00X: Use modular monolith for phase 1

## Status
Accepted

## Context
Một team, execution đang mô phỏng, cần local ACID cho financial truth,
chưa có nhu cầu deploy/scale độc lập được đo.

## Decision
Một Spring Boot deployable, modules theo bounded context, schema ownership,
outbox cho integration events, không cross-module repository access.

## Consequences
+ Debug và transaction đơn giản hơn.
+ Có thể verify boundary và tách về sau.
- Scale/deploy độc lập chưa có.
- Cần CI guardrail để tránh package boundary bị xuyên thủng.

## Revisit when
Hai team có release cadence độc lập hoặc một module cần SLO/scale/isolation riêng.
```

ADR lưu lý do và trade-off tại thời điểm quyết định; nó không phải tài liệu marketing “chúng ta dùng công nghệ X”.

## 12. Các anti-pattern cần chặn trong review

| Anti-pattern | Hậu quả | Hướng sửa |
| --- | --- | --- |
| Controller gọi `JpaRepository` | business rule/transaction rải rác | gọi input port/application service. |
| Module A import persistence entity của B | ownership giả, schema coupling | public module API hoặc event. |
| One aggregate cho toàn portfolio/account | contention và object graph lớn | ledger facts + aggregate nhỏ + projection. |
| Publish event sau commit bằng lời gọi thường | crash window mất event | transactional outbox/publication registry. |
| Event chứa toàn entity JPA | lazy loading, PII leak, contract khó version | explicit immutable event schema. |
| “Shared” chứa mọi thứ | distributed/layered big ball of mud | shared kernel cực nhỏ, ownership rõ. |
| Tách service nhưng vẫn cùng bảng | deploy không độc lập, lock/coupling ẩn | database ownership và API/event contract. |
| Dùng distributed transaction cho mọi flow | coupling và vận hành khó | local transaction + saga/reconciliation khi thích hợp. |

## 13. Trình tự áp dụng vào repository

1. Ghi decision về execution model, reservation, settlement semantics và ledger model.
2. Thêm architecture test để đóng băng dependency hợp lệ hiện tại.
3. Tách public module API; loại cross-module access vào adapter/entity.
4. Đưa financial truth vào schema migration và DB constraints có kiểm thử.
5. Tách order acceptance khỏi simulated fill; mô hình hóa execution/fill rõ ràng.
6. Thêm outbox/event publication cho projection/side effect.
7. Xây portfolio từ facts và thêm reconciliation, thay vì admin upsert authoritative balance.
8. Chỉ sau khi observability cho thấy pressure mới scale cache, broker hoặc extract service.

## 14. Nguồn chính thức để học tiếp

- [Spring Modulith overview](https://docs.spring.io/spring-modulith/reference/index.html)
- [Spring Modulith fundamentals](https://docs.spring.io/spring-modulith/reference/fundamentals.html)
- [Spring Modulith application events và publication registry](https://docs.spring.io/spring-modulith/reference/events.html)
- [Spring Framework transaction management](https://docs.spring.io/spring-framework/reference/data-access/transaction.html)
- [Spring Boot structuring code](https://docs.spring.io/spring-boot/reference/using/structuring-your-code.html)

Các nguồn trên mô tả capability framework. Quyết định boundary/invariant trong tài liệu này là thiết kế được suy luận cho FinTradeCore và vẫn cần ADR/spec của dự án.
