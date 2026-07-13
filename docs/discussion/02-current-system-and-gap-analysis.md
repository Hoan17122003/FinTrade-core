# Hệ Thống Hiện Tại Và Phân Tích Khoảng Trống

> **Audit snapshot:** 2026-07-12  
> **Phạm vi:** source, build, runtime configuration và test trong repository `FinTradeCore`.  
> **Kết luận ngắn:** code hiện tại là một **modular monolith lấy cảm hứng từ hexagonal architecture**, có một thin slice chạy xuyên suốt từ issuer/listing đến BUY order, portfolio và ba loại ledger entry. Đây là nền móng học tập tốt và có nhiều quyết định đúng; nó **chưa phải** brokerage core có thể xử lý tiền/chứng khoán thật.

## 1. Cách đọc tài liệu này

Tài liệu sử dụng đúng quy ước của handbook:

| Nhãn | Ý nghĩa trong file này |
| --- | --- |
| **AS-IS** | Có bằng chứng trực tiếp trong code/config/test tại thời điểm audit. |
| **TARGET** | Trạng thái đích được khuyến nghị trước khi production hoặc production-like. |
| **BLUEPRINT** | Sơ đồ, contract hoặc cách triển khai minh họa; chưa tồn tại trong source. |
| **OPEN** | Quyết định cần Product, Risk, Compliance, Operations hoặc Architecture chốt. |

Các từ **“thiếu”**, **“chưa có”** trong tài liệu không mặc nhiên có nghĩa phải thêm công nghệ ngay. Chúng cho biết chênh lệch giữa thin slice hiện tại và một hệ thống tài chính có yêu cầu tương ứng. Một capability chỉ nên được thêm khi scope nghiệp vụ thực sự cần nó.

### 1.1 Phạm vi xác minh

Audit đã kiểm tra:

- Gradle build, wrapper và dependency graph đã resolve;
- toàn bộ `src/main/java`, `src/main/resources`;
- toàn bộ `src/test/java`, `src/test/resources`;
- cấu trúc package, REST endpoint, transaction và persistence mapping;
- sự hiện diện hoặc vắng mặt của security, messaging, migration, observability, cache, testing và delivery assets;
- chạy `gradlew clean test` với profile test.

Audit không khẳng định:

- cấu hình MySQL, secret, gateway hoặc hạ tầng nằm ngoài repository;
- quy định pháp lý/chu kỳ settlement của một thị trường cụ thể;
- tải thực tế, SLO hoặc quy mô người dùng vì chưa có telemetry/load profile;
- các capability chỉ được mô tả trong `docs/architecture` nhưng chưa có code.

## 2. Kết luận kiến trúc AS-IS

**AS-IS:** FinTradeCore là một Gradle project, một Spring Boot process và một relational database. Source được chia theo business capability, sau đó mỗi capability lại chia thành `domain`, `application` và `adapter`.

```mermaid
flowchart LR
    CLIENT[HTTP client] --> WEB[adapter.in.web]
    WEB --> PIN[application.port.in]
    PIN --> APP[application.service]
    APP --> DOMAIN[domain.model]
    APP --> POUT[application.port.out]
    JPA[adapter.out.persistence] --> POUT
    JPA --> DOMAIN
    JPA --> SD[Spring Data JPA]
    SD --> DB[(MySQL runtime / H2 test)]
```

Luồng dependency trên là hướng thiết kế tốt. Tuy nhiên boundary chưa hoàn toàn kín: một số application service gọi output port/domain của context khác, và stock persistence trực tiếp dùng issuer persistence type. Vì vậy cách gọi chính xác là **“hexagonal-inspired modular monolith”**, chưa phải các module độc lập được compiler hoặc architecture test thực thi.

### 2.1 Bằng chứng nền tảng

| Thành phần | AS-IS | Traceability |
| --- | --- | --- |
| Deployable | Một root project tên `core`; không có Gradle subproject | [`settings.gradle:1`](../../settings.gradle#L1) |
| Java | Toolchain Java 21 | [`build.gradle:10`](../../build.gradle#L10) |
| Spring Boot | Plugin `4.0.6` | [`build.gradle:1`](../../build.gradle#L1) |
| Gradle | Wrapper `9.4.1` | [`gradle-wrapper.properties:3`](../../gradle/wrapper/gradle-wrapper.properties#L3) |
| HTTP | Spring Web MVC, servlet/Tomcat stack | [`build.gradle:23`](../../build.gradle#L23) |
| Validation | Jakarta Bean Validation starter | [`build.gradle:22`](../../build.gradle#L22) |
| Persistence | Spring Data JPA/Hibernate | [`build.gradle:21`](../../build.gradle#L21) |
| Runtime DB | MySQL Connector/J | [`build.gradle:27`](../../build.gradle#L27) |
| API discovery | springdoc OpenAPI UI `3.0.2` | [`build.gradle:24`](../../build.gradle#L24) |
| Test | Spring Boot Test + H2 + JUnit Platform | [`build.gradle:29`](../../build.gradle#L29) |
| Entry point | `@SpringBootApplication` tại root package | [`CoreApplication.java:6`](../../src/main/java/com/fintrade/core/CoreApplication.java#L6) |

Dependency runtime được Gradle resolve tại ngày audit gồm Spring Framework `7.0.7`, Spring Data JPA `4.0.5`, Hibernate ORM `7.2.12.Final`, HikariCP `7.0.2`, MySQL Connector/J `9.7.0` và Tomcat `11.0.21`. Test runtime gồm H2 `2.4.240`, JUnit `6.0.3`, AssertJ `3.27.7` và Mockito `5.20.0`.

> **AS-IS:** Lombok được khai báo cho main/test nhưng source không dùng annotation Lombok. Đây là dependency có thể bỏ nếu không có kế hoạch sử dụng; không phải lỗi chức năng.

### 2.2 Quy mô source

| Chỉ số | Giá trị audit |
| --- | ---: |
| Main Java files | 103 |
| Main Java LOC xấp xỉ | 4.604 |
| Test Java files | 2 |
| Test Java LOC | 114 |
| Domain files | 23 |
| Application files | 38 |
| Adapter files | 41 |
| REST controllers | 5 |
| REST advice | 1 |
| HTTP routes | 17 |
| Application services | 4 |
| JPA entities | 12 |
| Spring Data repositories | 10 |
| Persistence adapters | 10 |
| JPA Specifications | 3 |

Các con số là inventory, không phải quality metric. Nhiều class hoặc nhiều microservice không đồng nghĩa hệ thống trưởng thành hơn.

## 3. Bản đồ package và trách nhiệm

```mermaid
flowchart TB
    ROOT[com.fintrade.core]
    ROOT --> ISS[issuerlisting\n20 files]
    ROOT --> STOCK[stock\n29 files]
    ROOT --> ORDER[order\n13 files]
    ROOT --> PORT[portfolio\n18 files]
    ROOT --> LEDGER[ledger\n19 files]
    ROOT --> SHARED[shared\n3 files]

    ISS --> ISSD[domain: issuer + listing lifecycle]
    STOCK --> STOCKD[domain: stock master + taxonomy]
    ORDER --> ORDERD[domain: order lifecycle]
    PORT --> PORTD[domain: cash + positions + watchlist view]
    LEDGER --> LEDGERD[domain: cash + securities + fee entries]
    SHARED --> MONEY[Money + DomainException + ProblemDetail]

    ISS -. creates active stock .-> STOCK
    ORDER -. reads tradability .-> STOCK
    ORDER -. checks and updates .-> PORT
    ORDER -. creates entries .-> LEDGER
    PORT -. enriches holdings .-> STOCK
```

### 3.1 `issuerlisting`

**AS-IS responsibilities:**

- đăng ký issuer và chống trùng business registration number;
- submit listing application;
- tìm application theo status/issuer name;
- approve application, chuyển issuer thành listed, tạo và activate stock.

Application service thực thi cả bốn input port tại [`IssuerListingApplicationService.java:20`](../../src/main/java/com/fintrade/core/issuerlisting/application/service/IssuerListingApplicationService.java#L20). Approval thay đổi issuer, listing và stock trong cùng transaction tại [`IssuerListingApplicationService.java:78`](../../src/main/java/com/fintrade/core/issuerlisting/application/service/IssuerListingApplicationService.java#L78).

**Giới hạn hiện tại:** criteria là `boolean + summary` do caller gửi; chưa có checklist/version/evidence/maker-checker hoặc rejection use case. Request cho thấy điều này tại [`AdminIssuerListingController.java:99`](../../src/main/java/com/fintrade/core/issuerlisting/adapter/in/web/AdminIssuerListingController.java#L99).

### 3.2 `stock`

**AS-IS responsibilities:**

- stock master tạo từ listing được duyệt;
- classification theo `SECTOR`, `INDEX`, `THEME`, `MARKET_CAP_BAND`;
- index basket và membership;
- search/detail qua JPA Specification.

Stock có lifecycle/trading status và immutable domain record tại [`Stock.java:12`](../../src/main/java/com/fintrade/core/stock/domain/model/Stock.java#L12). Mapping JPA hỗ trợ issuer, classifications và baskets tại [`StockEntity.java:24`](../../src/main/java/com/fintrade/core/stock/adapter/out/persistence/entity/StockEntity.java#L24).

**Boundary leak:** stock JPA adapter import trực tiếp `SpringDataIssuerCompanyRepository` tại [`JpaStockRepositoryAdapter.java:3`](../../src/main/java/com/fintrade/core/stock/adapter/out/persistence/JpaStockRepositoryAdapter.java#L3); `StockEntity` tham chiếu `IssuerCompanyEntity` tại [`StockEntity.java:3`](../../src/main/java/com/fintrade/core/stock/adapter/out/persistence/entity/StockEntity.java#L3). Điều này chấp nhận được cho một schema dùng chung nhỏ, nhưng làm stock không còn persistence-independent với issuer.

### 3.3 `order`

**AS-IS responsibilities:**

- nhận BUY/SELL limit order;
- kiểm tra stock đang `TRADING`;
- kiểm tra cash hoặc holding;
- mô phỏng `submit → accept → fill` ngay trong một method;
- ghi order, cash entry, securities entry, fee entry và portfolio;
- search order và cung cấp ledger query qua cùng service/controller.

Input port giữ command/result transport-independent tại [`PlaceOrderUseCase.java:8`](../../src/main/java/com/fintrade/core/order/application/port/in/PlaceOrderUseCase.java#L8). Domain transition nằm trong [`Order.java:44`](../../src/main/java/com/fintrade/core/order/domain/model/Order.java#L44). Orchestration nằm tại [`OrderApplicationService.java:65`](../../src/main/java/com/fintrade/core/order/application/service/OrderApplicationService.java#L65).

**Giới hạn hiện tại:** không có order book, exchange adapter, execution aggregate, partial fill, cancel/replace, reservation hoặc settlement lifecycle. Limit price đang được dùng như execution price.

### 3.4 `portfolio`

**AS-IS responsibilities:**

- lưu cash balance;
- lưu position với quantity/average cost/market price;
- watchlist;
- tính market value, unrealized P&L và allocation theo sector.

Domain dùng immutable record/copy tại [`Portfolio.java:9`](../../src/main/java/com/fintrade/core/portfolio/domain/model/Portfolio.java#L9) và [`Position.java:10`](../../src/main/java/com/fintrade/core/portfolio/domain/model/Position.java#L10).

**Giới hạn hiện tại:** portfolio vừa được admin upsert trực tiếp, vừa được order cập nhật. Chưa có một financial truth đủ mạnh để rebuild/reconcile projection. Persistence adapter xóa/dựng lại collections mỗi lần save tại [`JpaPortfolioRepositoryAdapter.java:35`](../../src/main/java/com/fintrade/core/portfolio/adapter/out/persistence/JpaPortfolioRepositoryAdapter.java#L35).

### 3.5 `ledger`

**AS-IS responsibilities:**

- `CashLedgerEntry` cho debit/credit gắn với order;
- `SecuritiesLedgerEntry` cho quantity movement;
- `FeeEntry` cho trading fee;
- query ba stream theo user.

Cash entry được tạo immutable ở domain tại [`CashLedgerEntry.java:9`](../../src/main/java/com/fintrade/core/ledger/domain/model/CashLedgerEntry.java#L9). Adapter luôn dựng entity mới tại [`JpaCashLedgerEntryRepositoryAdapter.java:22`](../../src/main/java/com/fintrade/core/ledger/adapter/out/persistence/JpaCashLedgerEntryRepositoryAdapter.java#L22).

**Giới hạn hiện tại:** ba bảng là event-like records, chưa phải accounting journal có accounts/postings cân bằng; database chưa enforce append-only, reversal link, idempotency hoặc hash/tamper evidence.

### 3.6 `shared`

`Money` bảo vệ cùng currency khi cộng/trừ nhưng ép mọi amount về scale 2, `HALF_UP` tại [`Money.java:7`](../../src/main/java/com/fintrade/core/shared/domain/Money.java#L7). `DomainException` là lỗi chung; `ApiErrorHandler` chuyển domain/validation exception thành `400 ProblemDetail` tại [`ApiErrorHandler.java:11`](../../src/main/java/com/fintrade/core/shared/adapter/in/web/ApiErrorHandler.java#L11).

**TARGET:** error phải có code ổn định; monetary scale/rounding phải theo loại amount, currency, market và policy version thay vì một rule global.

## 4. HTTP surface AS-IS

### 4.1 Bản đồ HTTP

```mermaid
flowchart LR
    INV[Investor client] --> STOCKQ[StockQueryController]
    INV --> ORDER[OrderController]
    INV --> PORT[PortfolioController]
    OPS[Admin / backoffice client] --> ISS[AdminIssuerListingController]
    OPS --> STOCKA[AdminStockMasterController]
    OPS --> PORT

    STOCKQ --> SVC1[Stock use-case ports]
    ORDER --> SVC2[Order + ledger use-case ports]
    PORT --> SVC3[Portfolio use-case ports]
    ISS --> SVC4[Issuer/listing use-case ports]
    STOCKA --> SVC1

    ADVICE[ApiErrorHandler] -. ProblemDetail .-> INV
    ADVICE -. ProblemDetail .-> OPS
```

### 4.2 Endpoint inventory

| Method/path | Controller line | Use case/ý nghĩa | AS-IS caveat |
| --- | --- | --- | --- |
| `POST /api/admin/issuers` | [`AdminIssuerListingController.java:47`](../../src/main/java/com/fintrade/core/issuerlisting/adapter/in/web/AdminIssuerListingController.java#L47) | Đăng ký issuer | Admin chưa được authenticate/authorize. |
| `POST /api/admin/listings` | [`AdminIssuerListingController.java:57`](../../src/main/java/com/fintrade/core/issuerlisting/adapter/in/web/AdminIssuerListingController.java#L57) | Submit listing | `criteriaSatisfied`, `submittedBy` do request khai báo. |
| `POST /api/admin/listings/{id}/approve` | [`AdminIssuerListingController.java:74`](../../src/main/java/com/fintrade/core/issuerlisting/adapter/in/web/AdminIssuerListingController.java#L74) | Approve và trả stock ID | `reviewer` do request khai báo; chưa maker-checker. |
| `GET /api/admin/listings` | [`AdminIssuerListingController.java:82`](../../src/main/java/com/fintrade/core/issuerlisting/adapter/in/web/AdminIssuerListingController.java#L82) | Filter listing | Trả `List`, không page/sort/limit. |
| `POST /api/admin/stocks/classifications` | [`AdminStockMasterController.java:40`](../../src/main/java/com/fintrade/core/stock/adapter/in/web/AdminStockMasterController.java#L40) | Tạo classification | Chưa authz/audit. |
| `POST /api/admin/stocks/index-baskets` | [`AdminStockMasterController.java:52`](../../src/main/java/com/fintrade/core/stock/adapter/in/web/AdminStockMasterController.java#L52) | Tạo basket | Chưa effective dating/versioning. |
| `POST /api/admin/stocks/{stockId}/classifications/{classificationId}` | [`AdminStockMasterController.java:63`](../../src/main/java/com/fintrade/core/stock/adapter/in/web/AdminStockMasterController.java#L63) | Gán classification | Trả `200` mặc định, chưa idempotency/audit contract. |
| `POST /api/admin/stocks/index-baskets/{basketId}/members/{stockId}` | [`AdminStockMasterController.java:68`](../../src/main/java/com/fintrade/core/stock/adapter/in/web/AdminStockMasterController.java#L68) | Thêm stock vào basket | Chưa membership effective date. |
| `GET /api/stocks` | [`StockQueryController.java:28`](../../src/main/java/com/fintrade/core/stock/adapter/in/web/StockQueryController.java#L28) | Search stock | Không pagination; keyword `%...%` khó tận dụng B-tree index. |
| `GET /api/stocks/{stockId}` | [`StockQueryController.java:47`](../../src/main/java/com/fintrade/core/stock/adapter/in/web/StockQueryController.java#L47) | Stock detail | Not-found hiện thành domain `400`, không phải stable `404` contract. |
| `POST /api/orders` | [`OrderController.java:43`](../../src/main/java/com/fintrade/core/order/adapter/in/web/OrderController.java#L43) | Đặt và mô phỏng fill order | Tin `userId`; không idempotency; mặc định trả `200`. |
| `GET /api/orders` | [`OrderController.java:54`](../../src/main/java/com/fintrade/core/order/adapter/in/web/OrderController.java#L54) | Search order | Có thể query mọi user; không page/sort. |
| `GET /api/investors/{userId}/ledger` | [`OrderController.java:64`](../../src/main/java/com/fintrade/core/order/adapter/in/web/OrderController.java#L64) | Merge ba ledger stream | Không ownership check; unbounded in-memory merge/sort. |
| `GET /api/investors/portfolios/{userId}` | [`PortfolioController.java:43`](../../src/main/java/com/fintrade/core/portfolio/adapter/in/web/PortfolioController.java#L43) | Portfolio view | Không ownership check. |
| `PUT /api/admin/portfolios/{userId}/cash` | [`PortfolioController.java:48`](../../src/main/java/com/fintrade/core/portfolio/adapter/in/web/PortfolioController.java#L48) | Upsert cash trực tiếp | Nguy hiểm với tiền thật; bypass payment/ledger/reconciliation. |
| `PUT /api/admin/portfolios/{userId}/positions/{stockId}` | [`PortfolioController.java:57`](../../src/main/java/com/fintrade/core/portfolio/adapter/in/web/PortfolioController.java#L57) | Upsert position trực tiếp | Bypass securities ledger/custody/correction workflow. |
| `POST /api/investors/portfolios/{userId}/watchlist/{stockId}` | [`PortfolioController.java:68`](../../src/main/java/com/fintrade/core/portfolio/adapter/in/web/PortfolioController.java#L68) | Add watchlist | Không ownership check; endpoint gần-idempotent nhờ `Set`, DB chưa có unique pair. |

**AS-IS:** Bean Validation kiểm tra request DTO. Ví dụ order yêu cầu non-null, quantity tối thiểu `0.0001`, price tối thiểu `0.01` tại [`OrderController.java:69`](../../src/main/java/com/fintrade/core/order/adapter/in/web/OrderController.java#L69).

**TARGET:** validation transport không thay thế domain/risk validation. Một request hợp lệ về JSON vẫn có thể vi phạm lot size, tick size, price band, account restriction, buying power hoặc trading session.

### 4.3 HTTP request lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant C as HTTP client
    participant D as DispatcherServlet
    participant V as Bean Validation
    participant W as Web controller
    participant P as Input port proxy
    participant S as Application service
    participant A as JPA adapter
    participant R as Spring Data/Hibernate
    participant DB as MySQL/H2

    C->>D: HTTP + JSON
    D->>V: bind record + validate
    alt Request invalid
        V-->>C: 400 ProblemDetail
    else Request valid
        D->>W: controller method
        W->>P: command/query
        P->>S: @Transactional method
        S->>A: output port
        A->>R: repository/specification
        R->>DB: SQL
        DB-->>R: rows/commit
        R-->>A: entity
        A-->>S: domain model
        S-->>W: result/view
        W-->>C: JSON or ProblemDetail
    end
```

`@Transactional` ở đây được Spring proxy áp dụng tại public service method. Nó bảo vệ các write cùng transaction manager/database; nó không tự tạo idempotency, không ngăn lost update nếu thiếu locking và không bảo vệ side effect qua network.

## 5. Persistence và schema AS-IS

### 5.1 Runtime configuration

| Cấu hình | AS-IS | Đánh giá |
| --- | --- | --- |
| JDBC URL | MySQL local, có `createDatabaseIfNotExist=true` và `serverTimezone=UTC` | Hữu ích local; production cần provision DB ngoài app. |
| Credential | Env override, fallback `root/root` | Fallback chỉ phù hợp local; không dùng production. |
| Hibernate DDL | `ddl-auto: update` | Không deterministic/rollback/audit được. |
| OSIV | `false` | Điểm tốt: buộc query/mapping trong application boundary. |
| SQL formatting | `format_sql: true` | Chỉ format SQL; không phải structured application logging. |

Trace: [`application.yaml:4`](../../src/main/resources/application.yaml#L4).

Test profile dùng H2 in-memory, `MODE=MySQL`, `create-drop` tại [`application-test.yaml:1`](../../src/test/resources/application-test.yaml#L1).

### 5.2 Bản đồ bảng

```mermaid
erDiagram
    ISSUER_COMPANY ||--o{ LISTING_APPLICATION : submits
    ISSUER_COMPANY ||--o{ STOCK : issues
    STOCK }o--o{ STOCK_CLASSIFICATION : classified_by
    STOCK }o--o{ INDEX_BASKET : member_of
    PORTFOLIO ||--o{ PORTFOLIO_POSITION : contains
    PORTFOLIO ||--o{ WATCHLIST_ITEM : watches

    TRADE_ORDER ||..o{ CASH_LEDGER_ENTRY : references_by_order_id
    TRADE_ORDER ||..o{ SECURITIES_LEDGER_ENTRY : references_by_order_id
    TRADE_ORDER ||..o{ FEE_ENTRY : references_by_order_id
    STOCK ||..o{ TRADE_ORDER : references_by_stock_id
    STOCK ||..o{ PORTFOLIO_POSITION : references_by_stock_id

    ISSUER_COMPANY {
        UUID id PK
        string business_registration_number UK
        string status
    }
    LISTING_APPLICATION {
        UUID id PK
        UUID issuer_company_id FK
        string status
        decimal par_value
    }
    STOCK {
        UUID id PK
        string ticker UK
        UUID issuer_company_id FK
        string trading_status
    }
    PORTFOLIO {
        UUID user_id PK
        decimal cash_balance
        string base_currency
    }
    TRADE_ORDER {
        UUID id PK
        UUID user_id
        UUID stock_id
        decimal quantity
        decimal limit_price
        string status
    }
    CASH_LEDGER_ENTRY {
        UUID id PK
        UUID order_id
        UUID user_id
        decimal amount
    }
    SECURITIES_LEDGER_ENTRY {
        UUID id PK
        UUID order_id
        UUID user_id
        UUID stock_id
        decimal quantity
    }
    FEE_ENTRY {
        UUID id PK
        UUID order_id
        UUID user_id
        decimal amount
    }
```

Đường liền thể hiện JPA association/FK rõ trong mapping. Đường chấm thể hiện logical reference bằng UUID scalar; không nên suy diễn rằng database đang enforce tất cả quan hệ đó.

### 5.3 Kiểu số và constraint

- Money columns thường dùng `precision = 19, scale = 2`, ví dụ [`CashLedgerEntryEntity.java:32`](../../src/main/java/com/fintrade/core/ledger/adapter/out/persistence/entity/CashLedgerEntryEntity.java#L32).
- Quantity dùng `precision = 19, scale = 4`, ví dụ [`SecuritiesLedgerEntryEntity.java:38`](../../src/main/java/com/fintrade/core/ledger/adapter/out/persistence/entity/SecuritiesLedgerEntryEntity.java#L38).
- Ticker unique tại [`StockEntity.java:31`](../../src/main/java/com/fintrade/core/stock/adapter/out/persistence/entity/StockEntity.java#L31).
- Business registration number unique tại [`IssuerCompanyEntity.java:24`](../../src/main/java/com/fintrade/core/issuerlisting/adapter/out/persistence/entity/IssuerCompanyEntity.java#L24).
- Classification/index code unique tại [`StockClassificationEntity.java:20`](../../src/main/java/com/fintrade/core/stock/adapter/out/persistence/entity/StockClassificationEntity.java#L20) và [`IndexBasketEntity.java:17`](../../src/main/java/com/fintrade/core/stock/adapter/out/persistence/entity/IndexBasketEntity.java#L17).
- Không tìm thấy `@Version`, explicit `@Index`, repository lock hoặc idempotency unique key.

**TARGET:** schema production phải được tạo bằng versioned migration; mỗi hot query có index dựa trên execution plan; mỗi invariant chống trùng có database constraint; chiến lược locking được test trên đúng DB engine.

## 6. Luồng nghiệp vụ đang chạy

### 6.1 Issuer → listing → active stock

```mermaid
sequenceDiagram
    autonumber
    actor Admin
    participant IC as IssuerListingController
    participant IS as IssuerListingApplicationService
    participant IR as Issuer repository
    participant LR as Listing repository
    participant SR as Stock repository
    participant DB as Database

    Admin->>IC: POST /api/admin/issuers
    IC->>IS: CreateIssuerCompanyCommand
    IS->>IR: findByBusinessRegistrationNumber
    IS->>IR: save PENDING_REVIEW issuer
    IR->>DB: INSERT issuer_company
    DB-->>Admin: issuerId

    Admin->>IC: POST /api/admin/listings
    IC->>IS: SubmitListingApplicationCommand
    IS->>IR: verify issuer exists
    IS->>LR: save SUBMITTED application
    LR->>DB: INSERT listing_application
    DB-->>Admin: listingApplicationId

    Admin->>IC: POST /api/admin/listings/{id}/approve
    IC->>IS: ApproveListingApplicationCommand
    IS->>LR: load application
    IS->>IR: load issuer
    IS->>IS: application.approve + issuer eligible/listed
    IS->>IS: Stock.createApproved().activate()
    IS->>IR: save issuer
    IS->>SR: save stock
    IS->>LR: save activated application
    Note over IS,DB: Cùng local transaction
    DB-->>Admin: stockId
```

Trace chính:

- duplicate check và issuer creation: [`IssuerListingApplicationService.java:43`](../../src/main/java/com/fintrade/core/issuerlisting/application/service/IssuerListingApplicationService.java#L43);
- listing submit: [`IssuerListingApplicationService.java:58`](../../src/main/java/com/fintrade/core/issuerlisting/application/service/IssuerListingApplicationService.java#L58);
- approval và ba write: [`IssuerListingApplicationService.java:78`](../../src/main/java/com/fintrade/core/issuerlisting/application/service/IssuerListingApplicationService.java#L78);
- domain guards `SUBMITTED → APPROVED → ACTIVATED`: [`ListingApplication.java:84`](../../src/main/java/com/fintrade/core/issuerlisting/domain/model/ListingApplication.java#L84).

**Strength:** lifecycle rule không nằm trong controller/JPA entity; service transaction giữ ba thay đổi atomic trong cùng DB.

**Gap:** một boolean criteria và reviewer string chưa đại diện quy trình listing thật. Không có tài liệu/evidence, rejection path, separation of duties, exchange/venue confirmation hoặc effective trading date.

### 6.2 BUY order thin slice

```mermaid
sequenceDiagram
    autonumber
    actor Investor
    participant OC as OrderController
    participant OS as OrderApplicationService
    participant SR as StockRepository
    participant PR as PortfolioRepository
    participant OR as OrderRepository
    participant CR as CashLedgerRepository
    participant QR as SecuritiesLedgerRepository
    participant FR as FeeRepository
    participant DB as Database

    Investor->>OC: POST /api/orders(userId, stockId, BUY, qty, limitPrice)
    OC->>OS: PlaceOrderCommand
    OS->>SR: load stock
    SR-->>OS: stock must be TRADING
    OS->>OS: submit().accept().fill()
    OS->>PR: load portfolio
    PR-->>OS: cash + positions
    OS->>OS: gross = price × quantity
    OS->>OS: fee = gross × 0.001
    OS->>OS: ensure cash >= gross + fee
    OS->>OR: save FILLED order
    OS->>CR: save TRADE_BUY_DEBIT
    OS->>QR: save BUY_CREDIT
    OS->>FR: save TRADING_FEE
    OS->>PR: save reduced cash + merged position
    Note over OS,DB: Một local ACID transaction
    DB-->>Investor: orderId + 3 entry IDs
```

Trace chính:

- fee rate `0.001`: [`OrderApplicationService.java:40`](../../src/main/java/com/fintrade/core/order/application/service/OrderApplicationService.java#L40);
- tradability và instant fill: [`OrderApplicationService.java:66`](../../src/main/java/com/fintrade/core/order/application/service/OrderApplicationService.java#L66);
- cash/holding check: [`OrderApplicationService.java:173`](../../src/main/java/com/fintrade/core/order/application/service/OrderApplicationService.java#L173);
- ghi năm aggregate/table group: [`OrderApplicationService.java:87`](../../src/main/java/com/fintrade/core/order/application/service/OrderApplicationService.java#L87);
- weighted average cost: [`OrderApplicationService.java:238`](../../src/main/java/com/fintrade/core/order/application/service/OrderApplicationService.java#L238).

**Strength:** happy path thể hiện đầy đủ orchestration, domain type, transaction rollback và kết quả có IDs để trace.

**Gap:** đây là simulator fill đồng bộ, không phải OMS/execution/clearing. Order không có reservation, remaining quantity, fills, venue reference hoặc settlement state.

### 6.3 Ledger query

`GetUserLedgerUseCase` hiện được `OrderApplicationService` implement. Service chạy ba query theo `userId`, map thành một view chung và sort trong memory tại [`OrderApplicationService.java:119`](../../src/main/java/com/fintrade/core/order/application/service/OrderApplicationService.java#L119).

Điều này đơn giản và dễ hiểu với dataset nhỏ. Khi dữ liệu lớn, cần một trong các hướng:

- page từng stream bằng `(createdAt, id)` cursor rồi merge có giới hạn;
- tạo unified read model/projection;
- hoặc thiết kế journal/posting thống nhất nếu business chốt một accounting ledger duy nhất.

Lựa chọn cuối cùng là **OPEN**, không nên đổi schema chỉ vì muốn một query đẹp hơn.

## 7. Strengths nên giữ lại

### 7.1 Package-by-business capability

Package `issuerlisting`, `stock`, `order`, `portfolio`, `ledger` tốt hơn cách chia toàn hệ thống thành một `controller/service/repository` khổng lồ. Nó tạo điểm bắt đầu hợp lý cho modular monolith và ownership sau này.

### 7.2 Domain model không phụ thuộc framework

Các domain records import Java types và shared domain types, không mang `@Entity`, `@Service` hoặc HTTP annotation. `Order` tự giữ transition guard tại [`Order.java:61`](../../src/main/java/com/fintrade/core/order/domain/model/Order.java#L61); `ListingApplication` tự giữ approval guard tại [`ListingApplication.java:84`](../../src/main/java/com/fintrade/core/issuerlisting/domain/model/ListingApplication.java#L84).

### 7.3 Tách domain model và JPA entity

Persistence adapter map domain ↔ entity thay vì biến domain thành object graph do Hibernate điều khiển. Ví dụ [`JpaOrderRepositoryAdapter.java:25`](../../src/main/java/com/fintrade/core/order/adapter/out/persistence/JpaOrderRepositoryAdapter.java#L25). Đây là trade-off có thêm mapping code nhưng giúp domain rõ và test độc lập.

### 7.4 Constructor injection và port rõ

Không có field injection trong production source. Controller phụ thuộc input use case; application service phụ thuộc output ports. Điều này hỗ trợ test doubles và thay adapter.

### 7.5 Local transaction bao quanh invariant hiện tại

Bốn application service đều có class-level `@Transactional`. Với một database hiện tại, issuer approval và order thin slice có all-or-nothing behavior tốt hơn publish event/network giữa chừng.

### 7.6 Validation nhiều lớp

Controller có Bean Validation, domain constructor/transition kiểm tra invariant, database có `nullable` và một số unique constraints. Không lớp nào đủ một mình; việc đã có cả ba là nền tốt.

### 7.7 OSIV đã tắt

`spring.jpa.open-in-view: false` tránh lazy load ngẫu nhiên trong JSON serialization và làm query boundary rõ hơn.

### 7.8 Một E2E thin slice thực sự chạy

`TradingFlowIntegrationTest` đi từ issuer → listing → stock → cash → BUY → portfolio/ledger/order assertion tại [`TradingFlowIntegrationTest.java:50`](../../src/test/java/com/fintrade/core/TradingFlowIntegrationTest.java#L50). Đây là executable documentation có giá trị, dù coverage còn nhỏ.

## 8. Gap matrix theo ưu tiên

Priority ở đây được định nghĩa theo **điều kiện đưa tiền/chứng khoán thật vào scope**, không theo độ hấp dẫn công nghệ:

- **P0 — Financial/safety blocker:** không được xử lý real money/live holdings khi chưa đóng.
- **P1 — Production-like blocker:** cần cho service có user thật, tải thật và on-call đáng tin cậy.
- **P2 — Scale/integration maturity:** thêm sau khi core invariants đã chắc và nhu cầu xuất hiện.
- **P3 — Option theo số đo:** không mặc định triển khai; chỉ làm khi có pressure/ADR rõ.

### 8.1 P0 — Financial và security blockers

| ID | Gap AS-IS và evidence | Rủi ro | TARGET / acceptance signal |
| --- | --- | --- | --- |
| P0-01 | Không có Spring Security dependency/config; API nhận `userId`, `submittedBy`, `reviewer` từ client. | Đọc/sửa dữ liệu người khác, giả mạo admin/reviewer, không có non-repudiation. | OIDC/OAuth2 resource server; principal từ verified token; object ownership + role/policy checks; negative security tests cho mọi route. |
| P0-02 | Admin có thể upsert cash/position trực tiếp tại [`PortfolioController.java:48`](../../src/main/java/com/fintrade/core/portfolio/adapter/in/web/PortfolioController.java#L48). | Tạo/xóa giá trị tài chính ngoài payment, ledger, approval và reconciliation. | Thay bằng governed deposit/withdrawal/correction command; maker-checker khi cần; mọi thay đổi tạo journal/audit/reconciliation reference. |
| P0-03 | `POST /api/orders` không có idempotency key/unique result. Domain tạo UUID mới mỗi lần. | Retry do timeout tạo nhiều order, ledger entry và trừ tiền nhiều lần. | Idempotency scope + unique DB constraint + stored response/result; concurrent duplicate integration test. |
| P0-04 | Portfolio không `@Version`, không lock; check rồi save tách bằng nhiều câu SQL tại [`OrderApplicationService.java:173`](../../src/main/java/com/fintrade/core/order/application/service/OrderApplicationService.java#L173). | Hai BUY cùng thấy một balance; overspend/lost update. Hai SELL có thể bán cùng holding. | Chốt optimistic/pessimistic/atomic reservation strategy; test race trên MySQL Testcontainers; invariant không âm. |
| P0-05 | Ba ledger table là entry đơn; không có account/journal/balanced postings/reversal reference. | Không chứng minh tổng debit=credit; khó correction, close period, rebuild và reconciliation. | Financial truth spec được duyệt; journal/posting hoặc mô hình tương đương có invariant cân bằng; reversal append-only; immutable DB path. |
| P0-06 | `ddl-auto:update`, không migration; thiếu index/constraint/idempotency schema. | Schema drift, deploy không tái lập, lock lâu, invariant chỉ ở Java, rollback khó. | Flyway/Liquibase baseline; `ddl-auto:validate`; migration CI trên empty + previous schema; unique/FK/check/index có owner. |
| P0-07 | Fee hard-code và `Money` global scale 2. | Sai phí/thuế/rounding, reconciliation break, khó giải thích lịch sử. | Versioned fee/tax/rounding policy; effective date; currency/instrument-specific precision; golden test cases được Finance/Operations duyệt. |
| P0-08 | Không immutable audit trail; actor strings do request gửi. | Không điều tra được ai làm gì; không đủ evidence cho privileged/financial action. | Authenticated actor, correlation/causation/business reference, before/after metadata phù hợp, append-only audit storage, retention/access control. |

### 8.2 P1 — Production-like reliability và maintainability

| ID | Gap AS-IS và evidence | Rủi ro | TARGET / acceptance signal |
| --- | --- | --- | --- |
| P1-01 | Order tự `submit().accept().fill()` tại [`OrderApplicationService.java:73`](../../src/main/java/com/fintrade/core/order/application/service/OrderApplicationService.java#L73). | Nhầm order với execution/settlement; không xử lý partial fill/cancel/reject/venue timeout. | Tách lifecycle Order, Execution/Fill, Trade, Settlement; state transition và overfill invariant được test. |
| P1-02 | Không lot size/tick size/price band/session/account restriction/risk decision. | Nhận lệnh không hợp lệ hoặc vượt risk policy. | Versioned instrument terms + pre-trade risk pipeline + explainable decision code. |
| P1-03 | Search trả unbounded `List`; repository dùng `findAll(spec)`, ví dụ [`JpaOrderRepositoryAdapter.java:49`](../../src/main/java/com/fintrade/core/order/adapter/out/persistence/JpaOrderRepositoryAdapter.java#L49). | Memory/latency tăng tuyến tính, data scraping và DB overload. | Cursor/page contract, max page size, deterministic sort, indexes/explain plan và rate limit. |
| P1-04 | N+1 ở listing, stock, portfolio enrichment. | Query count tăng theo row; lock/connection pool pressure. | Projection query/entity graph/batch fetch tùy use case; query-count tests và latency/load budget. |
| P1-05 | Tất cả domain failure thành `400` với raw message tại [`ApiErrorHandler.java:14`](../../src/main/java/com/fintrade/core/shared/adapter/in/web/ApiErrorHandler.java#L14). | Client không phân biệt 404/409/422; message đổi phá contract; có thể lộ internal detail. | Error code ổn định, status taxonomy, field errors, trace ID; contract tests. |
| P1-06 | Chỉ có hai `@SpringBootTest`; business paths ngoài một BUY happy path chưa test. | Regression ở SELL, rollback, duplicates, state transition và SQL dialect. | Test pyramid: pure domain, service, repository/Testcontainers, MVC/security, contract, concurrency, migration. |
| P1-07 | Chỉ có default logging; không Actuator/export registry/tracing/application metrics. | Không biết latency/error/DB pool/financial operation thất bại; MTTR cao. | Health groups, metrics, structured logs, trace/correlation, redaction; SLO/alert/runbook cho critical flow. |
| P1-08 | Không CI/quality/security scan/deployment asset trong project. | Build không reproducible ở pipeline; dependency/secret/vulnerability và migration lỗi lọt vào deploy. | CI chạy compile/test/migration/architecture/static/SCA/container scan; immutable artifact/SBOM; rollback verified. |
| P1-09 | Portfolio save dựng lại toàn bộ position/watchlist children tại [`JpaPortfolioRepositoryAdapter.java:35`](../../src/main/java/com/fintrade/core/portfolio/adapter/out/persistence/JpaPortfolioRepositoryAdapter.java#L35). | Delete/insert amplification, ID churn, contention và audit khó. | Incremental write hoặc rebuildable projection updater; unique `(portfolio, stock)`; measured write/query plan. |
| P1-10 | Time/UUID gọi trực tiếp `Instant.now`, `LocalDate.now`, `UUID.randomUUID`. | Test không deterministic; business date khác server date; replay khó. | Inject `Clock`, business calendar và ID generator tại boundary có ý nghĩa. |

### 8.3 P2 — Integration, operations và growth

| ID | Gap AS-IS | Khi nào cần | TARGET / acceptance signal |
| --- | --- | --- | --- |
| P2-01 | Không outbox/inbox/event publication. | Khi side effect hoặc module integration cần async/retry. | Transactional outbox, idempotent consumer, retry/DLQ ownership, lag/replay metrics. |
| P2-02 | Không payment/eKYC/market data/exchange/custody adapters. | Khi tích hợp provider thật hoặc simulator riêng. | Port + anti-corruption adapter; timeout/retry/circuit breaker; signed callback; contract sandbox. |
| P2-03 | Không reconciliation, EOD, statement hoặc period close. | Trước khi financial truth được vận hành liên ngày. | Versioned batch, control totals, break workflow, rerun/idempotency và evidence package. |
| P2-04 | Portfolio chưa phải projection rebuildable từ ledger/execution/price facts. | Khi cần recovery, audit hoặc scale read. | Checkpoint/rebuild/reconcile procedure; lineage từ source facts; staleness metric. |
| P2-05 | Không backup/restore/PITR/DR evidence trong repo. | Khi có RPO/RTO và dữ liệu cần bảo toàn. | RPO/RTO được duyệt; restore drill; runbook; checksum/reconciliation sau restore. |
| P2-06 | Module boundaries không được tự động kiểm tra. | Khi codebase/team tăng và coupling bắt đầu lan rộng. | ArchUnit/Spring Modulith test; package visibility/API events; dependency rule trong CI. |
| P2-07 | Không load/performance/capacity model. | Trước khi cam kết SLO/tải. | Workload model, p95/p99, throughput, pool/lock measurements, capacity headroom và failure test. |
| P2-08 | OpenAPI hiện chỉ auto-generate từ controller. | Khi có client/team độc lập hoặc public API. | API-first/version/compatibility policy; examples/error/security schemes; diff/contract gate. |

### 8.4 P3 — Chỉ làm khi có áp lực đo được

| ID | OPTION, không phải mặc định | Trigger hợp lý | Không nên làm chỉ vì |
| --- | --- | --- | --- |
| P3-01 | Tách microservices | Team ownership/deploy cadence/blast radius/tải khác biệt đã đo | “Dự án fintech lớn phải có microservice”. |
| P3-02 | Kafka cluster | Event volume/replay/multi-consumer cần durable log | Có vài background task đơn giản. |
| P3-03 | CQRS/event sourcing toàn hệ thống | Audit/replay/model demand đủ mạnh và team vận hành được | Muốn tránh CRUD hoặc dùng từ khóa kiến trúc. |
| P3-04 | Redis distributed cache | Hot-read, latency và DB load được profiling chứng minh | Mọi API đều “cần cache”. |
| P3-05 | Database-per-service/sharding | Service ownership và scale độc lập đã thật sự tồn tại | Muốn vẽ sơ đồ giống Big Tech. |
| P3-06 | Reactive/WebFlux | I/O concurrency profile và end-to-end stack phù hợp | Tưởng reactive tự làm trading nhanh hơn. |
| P3-07 | Native image/GraalVM | Cold start/memory density là constraint đo được | Chỉ để dùng công nghệ mới. |

## 9. Giải thích các rủi ro khó thấy

### 9.1 Race condition: transaction vẫn có thể overspend

Hai request có thể chạy trong hai transaction riêng. Mỗi transaction atomic, nhưng cả hai đều đọc cùng balance cũ trước khi bên kia commit.

```mermaid
sequenceDiagram
    participant A as BUY request A
    participant DB as portfolio row: cash=100
    participant B as BUY request B

    A->>DB: SELECT cash -> 100
    B->>DB: SELECT cash -> 100
    A->>A: require 80 -> pass
    B->>B: require 80 -> pass
    A->>DB: UPDATE cash=20
    B->>DB: UPDATE cash=20
    Note over A,B: Hai order đã tiêu tổng 160 nhưng projection còn 20
```

`@Transactional` không tự khóa row và entity không có `@Version`. Có ba nhóm giải pháp, phải benchmark/test trên DB thật:

1. optimistic version + retry có giới hạn;
2. pessimistic row lock theo account/instrument;
3. atomic reservation/update có condition, ví dụ `UPDATE ... WHERE available >= required`.

**OPEN:** chọn cách nào phụ thuộc contention, account model, reservation semantics và throughput target.

### 9.2 Retry không rõ kết quả và idempotency

Nếu client timeout sau khi DB commit, client không biết order đã tồn tại. Retry hiện tạo UUID/order mới. Idempotency production cần đồng thời:

- business scope, ví dụ `(investor_id, idempotency_key)`;
- hash request để cùng key khác payload bị reject;
- unique DB constraint, không chỉ `find-then-insert`;
- stored terminal/in-progress response;
- policy hết hạn và behavior khi request đầu còn processing;
- test hai request cùng key chạy đồng thời.

### 9.3 “Ledger entry” chưa đồng nghĩa double-entry accounting

AS-IS BUY tạo một cash debit, một securities credit và một fee record. Đây là trace nghiệp vụ hữu ích nhưng chưa trả lời:

- debit tài khoản nào, credit tài khoản đối ứng nào;
- journal có cân bằng theo currency/unit không;
- fee receivable/revenue/tax được post ra sao;
- reserved, unsettled và settled nằm ở account nào;
- correction liên kết entry gốc thế nào;
- period close và backdated posting xử lý ra sao.

**TARGET:** financial truth cần spec riêng trước khi đổi code. Không nên “nâng cấp” bằng cách thêm cột debit/credit ngẫu nhiên mà chưa có chart of accounts và posting rules.

### 9.4 Portfolio có hai con đường ghi

Order service cập nhật portfolio sau fill, trong khi admin API có thể upsert cash/position trực tiếp. Hai nguồn ghi làm khó trả lời “số này đến từ đâu?”. Hướng đích nên là:

```mermaid
flowchart LR
    PAY[Payment facts] --> LEDGER[Authoritative ledger]
    EXEC[Execution/settlement facts] --> LEDGER
    CORR[Approved correction] --> LEDGER
    LEDGER --> PROJ[Portfolio/balance projection]
    PROJ --> API[Investor read API]
    RECON[Reconciliation] --> LEDGER
    RECON --> PROJ
```

Admin không sửa projection như financial truth. Khi cần sửa sai, admin tạo correction/reversal được phê duyệt; projector cập nhật lại view.

### 9.5 Time và business date

Code dùng `Instant.now()` và `LocalDate.now()` trực tiếp, ví dụ [`Stock.java:69`](../../src/main/java/com/fintrade/core/stock/domain/model/Stock.java#L69). Trong tài chính cần phân biệt:

- event timestamp UTC;
- exchange/local trading date;
- settlement date theo calendar;
- accounting/business date và close status;
- effective date của fee/risk/instrument terms.

Một clock của server không đủ cho tất cả khái niệm trên.

### 9.6 Query correctness và performance

Ba mẫu N+1 nổi bật:

- listing search load issuer cho mỗi application tại [`IssuerListingApplicationService.java:104`](../../src/main/java/com/fintrade/core/issuerlisting/application/service/IssuerListingApplicationService.java#L104);
- stock search gọi issuer, classifications, baskets cho mỗi stock tại [`StockMasterApplicationService.java:87`](../../src/main/java/com/fintrade/core/stock/application/service/StockMasterApplicationService.java#L87);
- portfolio gọi stock/classification theo holding và stock theo watchlist tại [`PortfolioApplicationService.java:60`](../../src/main/java/com/fintrade/core/portfolio/application/service/PortfolioApplicationService.java#L60).

Không nên sửa mù bằng `EAGER`. Hãy thiết kế query/read projection đúng response, page có giới hạn, đo query count và xem execution plan.

## 10. Những điều không được hiểu nhầm

| Nhận định sai | Cách hiểu đúng |
| --- | --- |
| “Có package `order`, vậy đây là matching engine.” | **AS-IS:** order được fill ngay tại limit price; không order book/venue/execution engine. |
| “Có ba bảng ledger, vậy đã có double-entry accounting.” | **AS-IS:** có financial event-like entries; chưa có balanced journal/postings/chart of accounts. |
| “Domain record immutable nên database append-only.” | Record không ngăn SQL `UPDATE/DELETE`; append-only cần write path, constraint/privilege/audit/reversal design. |
| “Có `@Transactional` nên không thể sai số dư.” | Nó cho local atomicity, không tự giải quyết race, idempotency hoặc distributed side effect. |
| “Một database nghĩa là các module đã tách biệt.” | Các package dùng chung schema và có direct cross-context persistence dependency. |
| “Enum có `REJECTED/SUSPENDED/DELISTED` nên workflow đã có.” | Nhiều trạng thái chưa có command/authorization/transition/test tương ứng. |
| “Springdoc dependency nghĩa là API đã được governance.” | Auto OpenAPI chưa thay thế versioning, examples, error/security contract và compatibility gate. |
| “Micrometer Observation có transitively nên đã observability.” | Chưa có Actuator/exporter, business metrics, traces, SLO, alerts hoặc runbook. |
| “H2 MODE=MySQL test pass nghĩa là MySQL behavior đúng.” | H2 không xác minh đầy đủ dialect, locking, isolation, index, migration và production collation/timezone. |
| “Modular monolith là tạm bợ, phải tách microservice.” | Với team/scope hiện tại, local ACID và deploy đơn là lợi thế; chỉ tách theo pressure đo được. |
| “Admin upsert tiện cho operations nên có thể dùng production.” | Direct balance/position mutation bypass financial truth; production cần governed correction workflow. |
| “Existing architecture docs đều đã implement.” | `docs/architecture` chứa nhiều target/assumption: identity, payment, risk, outbox, audit, EOD chưa có trong source. |

## 11. Test và delivery posture

### 11.1 Kết quả hiện tại

`gradlew clean test` thành công tại audit:

| Test | Số test | Kết quả | Ý nghĩa |
| --- | ---: | --- | --- |
| `CoreApplicationTests` | 1 | Pass | Spring context load với test profile. |
| `TradingFlowIntegrationTest` | 1 | Pass | BUY happy path xuyên issuer/listing/stock/order/portfolio/ledger. |

Test profile và annotations tại [`CoreApplicationTests.java:7`](../../src/test/java/com/fintrade/core/CoreApplicationTests.java#L7) và [`TradingFlowIntegrationTest.java:22`](../../src/test/java/com/fintrade/core/TradingFlowIntegrationTest.java#L22).

### 11.2 Coverage còn thiếu

- pure domain tests cho mọi state transition/invalid input;
- SELL và insufficient cash/holdings;
- rollback khi write thứ ba/thứ tư thất bại;
- duplicate/idempotency/concurrency;
- listing reject, repeated approval, duplicate ticker;
- MVC serialization, validation details, HTTP status và OpenAPI;
- security ownership/role negative tests;
- JPA query count/pagination/index behavior;
- migration compatibility;
- MySQL Testcontainers;
- contract, load, resilience, backup/restore và reconciliation tests.

**TARGET test pyramid:** rule chạy nhanh ở unit/domain layer; database semantics chạy trên real engine; HTTP/security contract chạy ở adapter boundary; chỉ giữ một số E2E flow có business value cao.

### 11.3 Delivery inventory

Repository có Gradle Wrapper và `.gitignore`, nhưng không tìm thấy project-local CI workflow, Dockerfile/Compose, Kubernetes/Helm, IaC, JaCoCo, Checkstyle, SpotBugs, Sonar hoặc dependency/security scanning configuration.

Điều này không chứng minh tổ chức bên ngoài không có pipeline; nó chỉ có nghĩa repository chưa tự mô tả và kiểm chứng delivery path.

## 12. OPEN decision register

Các quyết định sau phải được chốt trước khi implementation lớn. “Principal engineer tự chọn công nghệ” không thay thế business/risk decision.

| ID | Câu hỏi OPEN | Owner cần tham gia | Ảnh hưởng kỹ thuật |
| --- | --- | --- | --- |
| O-01 | Hệ thống là simulated trading, internal matching hay kết nối venue thật? | Product, Trading, Architecture | Order/execution state, adapter, latency, reconciliation. |
| O-02 | Balance nào phải hiển thị: book, available, reserved, unsettled, settled? | Finance, Operations, Product | Account model, reservation, API contract. |
| O-03 | Settlement cycle/calendar và custody source of truth là gì? | Operations, Legal/Compliance | Trade/settlement lifecycle, business date, reconciliation. |
| O-04 | Một unified ledger hay tách cash/securities ledger? | Finance, Architecture | Chart of accounts, query, posting/reversal model. |
| O-05 | Fee/tax/tier/rounding/effective-date policy là gì? | Finance, Product | Calculation service, precision, historical reproducibility. |
| O-06 | Listing approval có maker-checker, documents và exchange confirmation không? | Listing Ops, Compliance | Workflow, evidence, roles, audit. |
| O-07 | Identity provider, investor/account hierarchy và authorization policy? | Security, Product | Token claims, resource ownership, account model. |
| O-08 | KYC/AML scope và PII nào được lưu nội bộ? | Compliance, Privacy, Security | Encryption, retention, provider adapter, audit. |
| O-09 | Throughput, p95/p99 latency, availability, RPO/RTO? | Product, SRE/Platform | DB/pool/cache/event/deployment choices. |
| O-10 | MySQL có phải target production cố định; version/collation/isolation nào? | DBA/Platform, Architecture | Migration, locking, index, Testcontainers matrix. |
| O-11 | Audit retention, legal hold và evidence export yêu cầu gì? | Compliance, Security, Operations | Storage immutability, access, archival. |
| O-12 | Correction/reversal và break approval vận hành ra sao? | Finance, Operations, Risk | Ledger commands, maker-checker, reconciliation workflow. |

## 13. Recommended next steps

Không bắt đầu bằng Kafka hoặc tách service. Thứ tự sau giảm risk trong khi vẫn giữ project dễ học.

### Bước 0 — Chốt vocabulary và financial truth spec

1. Chốt O-01 đến O-06 tối thiểu.
2. Định nghĩa `Order`, `Execution`, `Trade`, `Settlement`, `Balance`, `Position`, `Ledger Entry`, `Reversal` bằng một nghĩa duy nhất.
3. Viết invariant và examples có số cụ thể cho BUY, SELL, fee, insufficient funds, reversal và retry.
4. Chốt đâu là authoritative fact, đâu là projection.

**Exit signal:** Product/Operations/Finance/Engineering duyệt spec; test cases có expected postings/balances.

### Bước 1 — Hardening nền modular monolith

1. Thêm Flyway/Liquibase baseline; chuyển Hibernate sang `validate` ngoài local scratch profile.
2. Thêm schema constraints/indexes có migration và execution-plan evidence.
3. Thêm Spring Security resource server, ownership/RBAC và audit actor từ principal.
4. Chuẩn hóa error code/status/trace ID và API pagination.
5. Thêm ArchUnit/Spring Modulith test; loại direct stock-persistence → issuer-persistence dependency qua module API hoặc ID reference được thiết kế rõ.
6. Thêm Testcontainers MySQL, MVC/security tests và CI quality gate.

**Exit signal:** clean environment migrate/start/test được; unauthorized cross-user/admin calls fail; module rule và API contract ở CI.

### Bước 2 — Idempotency, concurrency và ledger correctness

1. Thêm idempotency contract + unique constraint cho every externally retried financial command.
2. Thiết kế reservation và lock/version strategy.
3. Thay direct portfolio financial upsert bằng governed commands.
4. Implement ledger/journal theo spec, reversal-only correction và projection rebuild.
5. Viết concurrency/crash-window/retry/reconciliation tests.

**Exit signal:** duplicate/race/rollback tests chứng minh không double-post, không overspend và projection rebuild ra cùng control totals.

### Bước 3 — Order/execution/settlement đúng nghĩa

1. Tách order intent khỏi fills/trades/settlement.
2. Thêm remaining quantity, partial fill, reject, cancel/replace và overfill guard.
3. Thêm instrument terms, trading calendar và pre-trade risk decisions.
4. Tích hợp venue/simulator qua port với correlation/idempotency/reconciliation reference.

**Exit signal:** state-machine tests và case studies BUY/SELL/partial/cancel/venue-timeout được Operations chấp nhận.

### Bước 4 — Operability

1. Actuator health/readiness, Micrometer metrics, OpenTelemetry trace nếu platform hỗ trợ.
2. Structured/redacted logs với correlation, causation, actor, business reference.
3. SLO/alerts/runbooks; Hikari/DB/lock/outbox/reconciliation metrics.
4. Backup/PITR/restore drill; migration rollback/roll-forward; SBOM/scanning.
5. EOD/reconciliation/statement pipeline có control totals và rerun semantics.

**Exit signal:** team phát hiện, chẩn đoán, rollback/recover và reconcile một failure scenario trong drill.

### Bước 5 — Async và microservices chỉ theo trigger

1. Dùng transactional outbox cho side effect thật sự cần async.
2. Bắt đầu broker đơn giản hoặc Kafka theo retention/replay/throughput/multi-consumer need.
3. Chỉ tách context thành service khi ownership, deploy independence hoặc scale/isolation pressure đủ rõ.
4. Trước khi tách phải có API/event contract, idempotent consumer, observability, data migration và reconciliation plan.

**Exit signal:** ADR nêu số đo/owner/trade-off và rollback plan; không dùng số lượng service làm KPI.

## 14. Đề xuất chuỗi pull request nhỏ

Đây là thứ tự kỹ thuật tham khảo sau khi các OPEN item liên quan được chốt:

1. `build: remove unused Lombok or add explicit rationale`.
2. `db: baseline versioned migrations and ddl validate`.
3. `test: add MySQL Testcontainers and migration smoke test`.
4. `arch: enforce module dependency rules`.
5. `api: stable ProblemDetail codes and pagination contract`.
6. `security: OIDC resource server, principal ownership, admin roles`.
7. `audit: authenticated actor and privileged-action audit trail`.
8. `order: idempotency key with unique constraint`.
9. `portfolio: optimistic/atomic reservation with race tests`.
10. `ledger: approved journal/posting/reversal thin slice`.
11. `projection: rebuildable cash/position views and reconciliation`.
12. `ops: Actuator, metrics, tracing/log correlation and alerts`.

Mỗi PR phải giữ build xanh và có migration/rollback/compatibility notes tương ứng. Không gộp security, ledger redesign, Kafka và microservice extraction vào một “big bang”.

## 15. Traceability index

### 15.1 Build/config/test

| Chủ đề | File:line |
| --- | --- |
| Plugins, Boot version | [`build.gradle:1-5`](../../build.gradle#L1) |
| Java 21 toolchain | [`build.gradle:10-14`](../../build.gradle#L10) |
| Dependencies | [`build.gradle:20-34`](../../build.gradle#L20) |
| JUnit Platform | [`build.gradle:36-38`](../../build.gradle#L36) |
| Single module name | [`settings.gradle:1`](../../settings.gradle#L1) |
| Gradle wrapper | [`gradle-wrapper.properties:1-7`](../../gradle/wrapper/gradle-wrapper.properties#L1) |
| MySQL/JPA config | [`application.yaml:1-15`](../../src/main/resources/application.yaml#L1) |
| H2 test config | [`application-test.yaml:1-9`](../../src/test/resources/application-test.yaml#L1) |
| Context smoke test | [`CoreApplicationTests.java:7-13`](../../src/test/java/com/fintrade/core/CoreApplicationTests.java#L7) |
| Trading happy path | [`TradingFlowIntegrationTest.java:50-98`](../../src/test/java/com/fintrade/core/TradingFlowIntegrationTest.java#L50) |

### 15.2 Architecture/code paths

| Chủ đề | File:line |
| --- | --- |
| Input port/command/result | [`PlaceOrderUseCase.java:8-22`](../../src/main/java/com/fintrade/core/order/application/port/in/PlaceOrderUseCase.java#L8) |
| Output repository port | [`OrderRepository.java:10-16`](../../src/main/java/com/fintrade/core/order/application/port/out/OrderRepository.java#L10) |
| Application transaction/orchestration | [`OrderApplicationService.java:36-98`](../../src/main/java/com/fintrade/core/order/application/service/OrderApplicationService.java#L36) |
| JPA adapter mapping | [`JpaOrderRepositoryAdapter.java:16-70`](../../src/main/java/com/fintrade/core/order/adapter/out/persistence/JpaOrderRepositoryAdapter.java#L16) |
| Spring Data repository | [`SpringDataOrderRepository.java:9`](../../src/main/java/com/fintrade/core/order/adapter/out/persistence/repository/SpringDataOrderRepository.java#L9) |
| JPA dynamic filter | [`OrderSpecifications.java:12-31`](../../src/main/java/com/fintrade/core/order/adapter/out/persistence/specification/OrderSpecifications.java#L12) |
| Domain order transitions | [`Order.java:44-79`](../../src/main/java/com/fintrade/core/order/domain/model/Order.java#L44) |
| Listing transitions | [`ListingApplication.java:52-133`](../../src/main/java/com/fintrade/core/issuerlisting/domain/model/ListingApplication.java#L52) |
| Stock lifecycle | [`Stock.java:49-105`](../../src/main/java/com/fintrade/core/stock/domain/model/Stock.java#L49) |
| Money semantics | [`Money.java:7-40`](../../src/main/java/com/fintrade/core/shared/domain/Money.java#L7) |
| Portfolio valuation | [`PortfolioApplicationService.java:50-115`](../../src/main/java/com/fintrade/core/portfolio/application/service/PortfolioApplicationService.java#L50) |
| Ledger merge query | [`OrderApplicationService.java:119-170`](../../src/main/java/com/fintrade/core/order/application/service/OrderApplicationService.java#L119) |
| REST error mapping | [`ApiErrorHandler.java:11-33`](../../src/main/java/com/fintrade/core/shared/adapter/in/web/ApiErrorHandler.java#L11) |

## 16. Tổng kết

**AS-IS:** repository đã có một skeleton đáng giá: Java 21/Spring Boot hiện đại, package theo domain, input/output ports, immutable domain records, JPA adapters tách biệt, validation, local transaction và một integration flow chạy được.

**TARGET gần nhất:** không phải microservices. Mục tiêu đúng là một modular monolith được harden bằng migration, security, idempotency, concurrency control, financial truth/reversal/reconciliation, test trên MySQL và observability.

**OPEN quan trọng nhất:** execution model, balance semantics, settlement/custody source, ledger model và fee/rounding policy. Nếu chưa chốt các câu hỏi này, thêm Kafka, cache hoặc nhiều service chỉ phân tán sự mơ hồ.

**BLUEPRINT guiding principle:** giữ local ACID cho invariant tài chính; dùng projection cho read model; dùng outbox cho side effect async; tách service chỉ khi boundary và pressure đã được chứng minh.
