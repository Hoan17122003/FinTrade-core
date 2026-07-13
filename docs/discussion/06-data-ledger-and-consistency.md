# Financial Truth, Ledger, Transaction Và Consistency

## 1. Kết luận trước

**AS-IS:** FinTradeCore ghi một `CashLedgerEntry`, một `SecuritiesLedgerEntry`, một `FeeEntry` cho mỗi order mô phỏng đã fill, rồi cập nhật trực tiếp `Portfolio`. Thiết kế này chứng minh được một thin slice local transaction nhưng chưa đáp ứng financial truth của `FTC-ARCH-001`.

**TARGET:** authoritative financial truth là các journal/posting bất biến, cân bằng theo asset, có idempotency, trace metadata và reversal. Balance/position/portfolio là projection có version/checkpoint, rebuild và reconcile được. Local ACID transaction ghi journal cùng outbox; event delivery và projection theo at-least-once nhưng idempotent.

```mermaid
flowchart LR
    CMD[Business command] --> TX[Local ACID transaction]
    TX --> J[(Journal + postings\nauthoritative)]
    TX --> O[(Outbox)]
    O --> P[Projection worker]
    P --> B[(Balance/position/portfolio\nrebuildable)]
    J --> R[Reconciliation]
    B --> R
    EXT[Bank / venue / custody] --> R
```

## 2. Năm khái niệm không được trộn

| Khái niệm | Ý nghĩa | Có được sửa? |
| --- | --- | --- |
| Business entity | Order, payment, trade và lifecycle | state có thể đổi qua transition/version. |
| Journal | Một sự kiện tài chính atomic có nhiều postings | không sửa sau khi `POSTED`. |
| Posting | Tác động vào một account/asset | append-only. |
| Projection | Balance, position, portfolio, dashboard | được rebuild/repair có kiểm soát. |
| Audit record | Ai làm gì, trước/sau, lý do/evidence | append-only theo retention/threat model. |

`Order.status = FILLED` không chứng minh tiền đã settle. `Portfolio.cashBalance` không giải thích nguồn tiền. Java record immutable không ngăn DBA/JPA update một database row.

## 3. Activity log so với double-entry ledger

### 3.1 Mô hình hiện tại

BUY 10 × 10,000 VND, fee 100 VND tạo:

```text
CashLedgerEntry       TRADE_BUY_DEBIT   100,000 VND
SecuritiesLedgerEntry BUY_CREDIT             10 FPT
FeeEntry              TRADING_FEE           100 VND
```

Các entry mô tả activity phía investor nhưng không chỉ ra account đối ứng. Không thể chứng minh tổng debit bằng tổng credit, platform cash ở đâu hoặc fee revenue được ghi thế nào. `Portfolio.cash` lại giảm 100,100 nên muốn rebuild phải biết kết hợp cash và fee stream bằng một equation chưa được đặc tả.

### 3.2 Journal/posting cân bằng

Một journal gom tất cả legs cần atomic. Với accounting journal, mỗi currency phải có tổng debit bằng tổng credit. Với operational asset ledger dùng signed quantity, tổng change theo asset/lot phải bằng zero.

Ví dụ deposit thành công 1,000,000 VND nhìn từ broker:

| Account | Debit | Credit | Giải thích |
| --- | ---: | ---: | --- |
| `BANK_CASH_ASSET` | 1,000,000 | 0 | broker nhận tiền ở bank/settlement account. |
| `CUSTOMER_CASH_PAYABLE:U1` | 0 | 1,000,000 | broker nợ khách hàng tương ứng. |

Thu trading fee 100 VND:

| Account | Debit | Credit |
| --- | ---: | ---: |
| `CUSTOMER_CASH_PAYABLE:U1` | 100 | 0 |
| `TRADING_FEE_REVENUE` | 0 | 100 |

Mô hình chart of accounts và legal accounting thực tế phải được Finance/Accounting phê duyệt. Ví dụ trên dạy invariant; không phải bút toán pháp lý mặc định cho mọi brokerage.

### 3.3 Operational subledger cho reservation

Reservation có thể được biểu diễn bằng transfer giữa subaccounts cùng asset:

| Cash subaccount | Signed change |
| --- | ---: |
| `U1:AVAILABLE:VND` | -100,100 |
| `U1:RESERVED:ORDER-1:VND` | +100,100 |
| **Tổng VND** | **0** |

Khi cancel, transfer ngược. Khi execution, reserved gross chuyển sang settlement payable và fee chuyển sang fee receivable/revenue theo accounting policy. Việc tách `available`, `reserved`, `pending`, `settled` làm race condition có chỗ được kiểm soát thay vì chỉ “check rồi hy vọng”.

## 4. Chart of accounts tối thiểu

### Cash

- customer available cash;
- customer reserved cash theo order/withdrawal;
- customer pending cash;
- bank/settlement asset;
- payment clearing/suspense;
- trade settlement receivable/payable;
- fee/tax receivable/revenue/payable;
- correction/suspense account có owner và aging.

### Securities quantity ledger

- customer trade-date position;
- customer settled position;
- customer reserved-for-sell;
- custody/clearing/omnibus control account;
- pending receive/deliver;
- corporate action entitlement/fractional/suspense.

Cash và securities có unit khác nhau; không cộng VND với cổ phiếu. Balance invariant áp dụng theo `asset_code`/currency/instrument và dimension được chọn.

## 5. Data model đích

```mermaid
erDiagram
    LEDGER_ACCOUNT ||--o{ LEDGER_POSTING : receives
    LEDGER_JOURNAL ||--|{ LEDGER_POSTING : contains
    LEDGER_JOURNAL ||--o| LEDGER_JOURNAL : reverses
    LEDGER_JOURNAL ||--o{ OUTBOX_EVENT : emits
    LEDGER_ACCOUNT {
      uuid id PK
      string owner_type
      uuid owner_id
      string account_type
      string asset_code
      string normal_side
      string status
    }
    LEDGER_JOURNAL {
      uuid id PK
      string journal_type
      string source_system
      string source_reference
      string idempotency_key
      date business_date
      string status
      uuid reversal_of_journal_id FK
      uuid correlation_id
      uuid causation_id
      string actor_id
      instant recorded_at
      string previous_hash
      string journal_hash
    }
    LEDGER_POSTING {
      uuid id PK
      uuid journal_id FK
      uuid account_id FK
      string asset_code
      string side
      decimal amount
      int line_number
    }
    OUTBOX_EVENT {
      uuid event_id PK
      uuid aggregate_id
      string event_type
      int schema_version
      json payload
      instant occurred_at
      instant published_at
    }
```

### SQL migration minh họa

```sql
CREATE TABLE ledger_journal (
    id                    BINARY(16)    NOT NULL,
    journal_type          VARCHAR(64)   NOT NULL,
    source_system         VARCHAR(64)   NOT NULL,
    source_reference      VARCHAR(128)  NOT NULL,
    idempotency_key       VARCHAR(128)  NOT NULL,
    business_date         DATE          NOT NULL,
    status                VARCHAR(16)   NOT NULL,
    reversal_of_journal_id BINARY(16)   NULL,
    correlation_id        BINARY(16)    NOT NULL,
    causation_id          BINARY(16)    NULL,
    actor_id              VARCHAR(128)  NOT NULL,
    recorded_at           TIMESTAMP(6)  NOT NULL,
    previous_hash         CHAR(64)      NULL,
    journal_hash          CHAR(64)      NOT NULL,
    PRIMARY KEY (id),
    CONSTRAINT uq_journal_source UNIQUE
        (source_system, source_reference, journal_type),
    CONSTRAINT uq_journal_idempotency UNIQUE
        (source_system, idempotency_key),
    CONSTRAINT fk_journal_reversal FOREIGN KEY (reversal_of_journal_id)
        REFERENCES ledger_journal(id),
    CONSTRAINT ck_journal_status CHECK (status IN ('POSTED', 'REVERSED'))
);

CREATE TABLE ledger_posting (
    id             BINARY(16)    NOT NULL,
    journal_id     BINARY(16)    NOT NULL,
    line_number    SMALLINT      NOT NULL,
    account_id     BINARY(16)    NOT NULL,
    asset_code     VARCHAR(32)   NOT NULL,
    side           VARCHAR(6)    NOT NULL,
    amount         DECIMAL(38, 8) NOT NULL,
    PRIMARY KEY (id),
    CONSTRAINT uq_posting_line UNIQUE (journal_id, line_number),
    CONSTRAINT fk_posting_journal FOREIGN KEY (journal_id)
        REFERENCES ledger_journal(id),
    CONSTRAINT ck_posting_side CHECK (side IN ('DEBIT', 'CREDIT')),
    CONSTRAINT ck_posting_positive CHECK (amount > 0)
);

CREATE INDEX ix_journal_business_date
    ON ledger_journal(business_date, journal_type);
CREATE INDEX ix_posting_account
    ON ledger_posting(account_id, journal_id);
```

Đây là **BLUEPRINT gần MySQL**, cần điều chỉnh UUID/timestamp/check/index theo engine/version. Constraint tổng debit=credit xuyên nhiều row không làm được bằng `CHECK` đơn giản; enforce trong aggregate/application và kiểm lại bằng reconciliation/DB procedure tùy threat model. Một journal header `DRAFT` mutable có thể tồn tại khi authoring, nhưng chỉ `POSTED` mới là fact và phải immutable; cách đơn giản hơn là chỉ insert khi journal đã cân bằng.

## 6. Domain model bảo vệ cân bằng

```java
public enum Side { DEBIT, CREDIT }

public record Posting(
        AccountId accountId,
        String assetCode,
        Side side,
        BigDecimal amount
) {
    public Posting {
        Objects.requireNonNull(accountId);
        Objects.requireNonNull(assetCode);
        Objects.requireNonNull(side);
        Objects.requireNonNull(amount);
        if (amount.signum() <= 0) throw new DomainException("posting amount must be positive");
    }
}

public final class Journal {
    private final JournalId id;
    private final List<Posting> postings;

    public static Journal post(JournalId id, List<Posting> lines) {
        var safeLines = List.copyOf(lines);
        if (safeLines.size() < 2) throw new DomainException("journal needs at least two postings");

        safeLines.stream()
                .collect(Collectors.groupingBy(
                        Posting::assetCode,
                        Collectors.reducing(BigDecimal.ZERO,
                                p -> p.side() == Side.DEBIT ? p.amount() : p.amount().negate(),
                                BigDecimal::add)))
                .forEach((asset, difference) -> {
                    if (difference.signum() != 0) {
                        throw new DomainException("unbalanced journal for " + asset);
                    }
                });
        return new Journal(id, safeLines);
    }
}
```

Production code còn cần currency/asset scale policy, account status/type compatibility, deterministic ordering/hash, source metadata và maximum lines/amount controls.

## 7. Idempotency: xử lý retry như nghiệp vụ bình thường

### 7.1 Vì sao duplicate chắc chắn xuất hiện

Client gửi POST, server commit nhưng response mất. Client không biết kết quả nên retry. Payment provider cũng retry callback. Broker consumer rebalance có thể đọc event lại. Không thể giải quyết bằng “frontend disable nút”.

```mermaid
sequenceDiagram
    participant C as Client
    participant A as API
    participant DB as Database
    C->>A: POST key=K
    A->>DB: create order/journal; COMMIT
    A--xC: response lost
    C->>A: retry POST key=K
    A->>DB: lookup/insert K
    DB-->>A: return original result, no duplicate
    A-->>C: same semantic result
```

### 7.2 Contract

- Client gửi `Idempotency-Key` đủ entropy trong scope actor/operation.
- Server lưu key + request fingerprint + status/result reference.
- Cùng key/cùng payload trả kết quả cũ.
- Cùng key/khác payload trả `409 IDEMPOTENCY_KEY_REUSED`.
- In-progress duplicate có thể wait/poll hoặc trả `409/425` theo contract.
- Retention dài ít nhất bằng retry/replay window và requirement nghiệp vụ.

### 7.3 DB unique constraint là bắt buộc

```java
@Transactional
public PlaceOrderResult place(PlaceOrderCommand command) {
    var hash = requestHasher.hash(command.businessPayload());
    var existing = idempotency.find(command.investorId(), command.key());
    if (existing.isPresent()) return existing.get().sameRequestResultOrThrow(hash);

    try {
        idempotency.insertStarted(command.investorId(), command.key(), hash);
    } catch (DuplicateKeyException concurrentRequestWon) {
        return idempotency.require(command.investorId(), command.key())
                .sameRequestResultOrThrow(hash);
    }

    var result = orderWorkflow.accept(command);
    idempotency.complete(command.investorId(), command.key(), result);
    return result;
}
```

Pseudo-code cần điều chỉnh cho transaction/isolation: nếu hai transaction đồng thời, row của winner có thể chưa visible lúc loser bắt duplicate. Thiết kế có thể dùng insert-on-conflict semantics, retry lookup bounded, advisory/key lock hoặc transaction per key. Điều không đổi là uniqueness phải ở database authoritative, không ở cache local.

## 8. Chống double-spend và double-sell

### 8.1 Race hiện tại

```mermaid
sequenceDiagram
    participant A as Buy request A
    participant DB as Portfolio cash = 100
    participant B as Buy request B
    A->>DB: read 100
    B->>DB: read 100
    A->>A: 100 >= required 80
    B->>B: 100 >= required 80
    A->>DB: append order/ledger; write cash 20
    B->>DB: append order/ledger; write cash 20
    Note over DB: two financial facts cost 160; projection may show 20
```

`@Transactional` trên cả hai request không tự serialize chúng.

### 8.2 Pattern A: pessimistic row lock

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select a from CashAccountEntity a where a.id = :id")
Optional<CashAccountEntity> findForUpdate(UUID id);
```

Trong transaction: lock account/reservation row, kiểm available, append reservation, update projection/version. Ưu: mental model trực tiếp. Nhược: contention/deadlock/timeout; cần lock ordering và transaction ngắn.

### 8.3 Pattern B: optimistic locking

Entity có `@Version`; hai writer cùng version thì một commit thất bại. Chỉ retry nếu toàn operation idempotent và rule được re-evaluate. Không retry vô hạn hoặc che conflict business.

### 8.4 Pattern C: atomic conditional update

```sql
UPDATE cash_balance
SET available_amount = available_amount - :required,
    reserved_amount  = reserved_amount + :required,
    version = version + 1
WHERE account_id = :accountId
  AND currency = :currency
  AND available_amount >= :required;
```

Affected rows `1` là reserve thành công; `0` là insufficient funds/conflict. Journal/reservation fact và update phải cùng transaction. Projection-only conditional update không thay ledger.

### 8.5 Pattern D: serialize command theo account

Partition event/command theo account để một consumer xử lý tuần tự có thể giảm contention, nhưng vẫn cần idempotency, durable state và recovery; partition ordering không bảo vệ write từ đường API khác.

Chọn pattern bằng contention, latency, database semantics và failure test—not by preference.

## 9. Reservation và balance equation

Định nghĩa rõ:

```text
book_balance      = tổng postings đã book
pending_credit    = credit chưa final theo policy
reserved_debit    = amount đã earmark cho open order/withdrawal
available_balance = book_balance + eligible_pending_credit - reserved_debit
```

Không dùng label `balance` một mình. Với securities:

```text
trade_date_position = settled + pending_receive - pending_deliver
available_to_sell   = policy(trade_date/settled) - reserved_for_sell - restricted
```

Policy có thể khác theo thị trường/product; ghi version/effective date.

Reservation lifecycle:

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: order accepted / funds reserved
    ACTIVE --> PARTIALLY_CONSUMED: partial fill
    PARTIALLY_CONSUMED --> CONSUMED: final fill
    ACTIVE --> RELEASED: rejected/cancelled/expired
    PARTIALLY_CONSUMED --> RELEASED: cancel remainder
    ACTIVE --> EXPIRED: TTL policy
```

Release/consume phải tham chiếu reservation ID và không vượt original amount. Unique relationship giữa order transition và reservation journal ngăn double release.

## 10. Append-only phải được bảo vệ nhiều lớp

### Application/API

- không expose `save/delete` chung ở ledger port;
- command chỉ `post`/`reverse`;
- không có update endpoint cho journal;
- state transition journal chỉ trước posting hoặc append status event, tùy model.

### Persistence

- entity không public setter ngoài mapper cần thiết;
- adapter fail nếu ID đã tồn tại;
- unique source reference/idempotency/reversal constraint;
- optimistic metadata nếu header mutable trước post.

### Database

- application DB role chỉ `SELECT/INSERT` trên posted ledger tables;
- không grant `UPDATE/DELETE`; migration role riêng;
- trigger/WORM/archive/tamper evidence tùy threat model;
- backups, PITR, replicas và access audit.

Ví dụ guard trigger **cần điều chỉnh theo engine**:

```sql
CREATE TRIGGER prevent_posting_update
BEFORE UPDATE ON ledger_posting
FOR EACH ROW
SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'ledger postings are immutable';

CREATE TRIGGER prevent_posting_delete
BEFORE DELETE ON ledger_posting
FOR EACH ROW
SIGNAL SQLSTATE '45000' SET MESSAGE_TEXT = 'ledger postings are immutable';
```

DBA/migration privilege vẫn có thể bypass trigger; threat model phải nói rõ hệ thống cần chống lỗi ứng dụng, privileged insider hay chứng minh pháp lý đến mức nào.

## 11. Reversal và correction

Không update entry sai từ 1,000 thành 100. Quy trình:

1. append full reversal của journal gốc;
2. append corrected journal nếu cần;
3. liên kết `reversal_of_journal_id`, case/evidence/actor/reason;
4. projection apply cả hai;
5. reconciliation chứng minh net effect.

```mermaid
flowchart LR
    J1[Original J1\n+1000] --> R1[Reversal R1\n+-1000\nreversalOf=J1]
    R1 --> J2[Corrected J2\n+100]
    J1 --> NET[Net effect]
    R1 --> NET
    J2 --> NET
```

Reversal postings swap debit/credit, không dùng amount âm nếu schema yêu cầu positive. Chặn reverse cùng journal hai lần bằng unique constraint/filter trên `reversal_of_journal_id`; partial correction cần policy riêng thay vì gọi nhầm “full reversal”.

```java
@Transactional
public JournalId reverse(JournalId originalId, CorrectionCase correction) {
    var original = journals.requirePosted(originalId);
    if (journals.hasReversal(originalId)) throw new AlreadyReversed(originalId);

    var reversedLines = original.postings().stream()
            .map(p -> new Posting(p.accountId(), p.assetCode(), opposite(p.side()), p.amount()))
            .toList();
    var reversal = Journal.reversalOf(original, reversedLines, correction, clock.instant());
    journals.append(reversal);
    outbox.append(JournalReversed.from(reversal));
    return reversal.id();
}
```

## 12. Hash-chain và tamper evidence

Hash-chain giúp **phát hiện** thay đổi nếu hash anchor đáng tin cậy; nó không tự ngăn xóa toàn bộ suffix, không thay access control/backup và không biến database thành blockchain phân tán.

```text
journal_hash = SHA-256(
    canonical(header fields) ||
    canonical(sorted postings) ||
    previous_hash
)
```

Yêu cầu khó nhất là canonicalization:

- field order và encoding cố định;
- decimal normalized, timezone/instant cố định;
- postings sort bằng line number;
- schema/hash version;
- không hash field mutable như publish retry count;
- anchor hash định kỳ sang storage/system có quyền độc lập.

Partitioned chain theo account/stream tăng concurrency nhưng cần root/batch anchor để verify toàn cục. Sequence allocation có thể là contention hotspot; benchmark và document ordering guarantee.

## 13. Transactional outbox

### Crash window không có outbox

```text
1. COMMIT journal
2. process crash
3. publish event             <-- không bao giờ xảy ra
```

Ghi journal và outbox row trong cùng local transaction đóng window đó:

```java
@Transactional
public JournalId post(PostingCommand command) {
    var journal = journalFactory.create(command);
    journals.append(journal);
    outbox.append(new OutboxEvent(
            UUID.randomUUID(), journal.id(), "LedgerJournalPosted", 1,
            eventJson.serialize(journal.toEvent()), clock.instant()));
    return journal.id();
}
```

Relay claim rows, publish rồi mark. Crash sau publish trước mark tạo duplicate—consumer phải deduplicate bằng `event_id`:

```sql
INSERT INTO consumer_inbox(consumer_name, event_id, processed_at)
VALUES (:consumer, :eventId, CURRENT_TIMESTAMP)
ON DUPLICATE KEY UPDATE event_id = event_id;
```

Handler và inbox insert phải cùng transaction với projection update nếu muốn atomic consumption.

## 14. Projection rebuild

Projection record nên có:

- key (`account_id`, `asset_code`);
- derived values;
- last processed sequence/event ID;
- projection version;
- updated timestamp;
- optional checksum/source watermark.

```java
@Transactional
public void on(JournalPosted event) {
    if (!inbox.tryStart("portfolio-v1", event.eventId())) return;

    for (var posting : event.postings()) {
        balances.apply(posting.accountId(), posting.assetCode(), signed(posting));
    }
    inbox.complete("portfolio-v1", event.eventId());
}
```

Rebuild strategy:

```mermaid
flowchart LR
    FACTS[(Immutable journals)] --> NEW[Build projection_v2]
    NEW --> CHECK[Compare totals/checksums/sample accounts]
    CHECK -->|pass| SWITCH[Switch reads atomically]
    CHECK -->|fail| FIX[Fix projector and replay]
    FIX --> NEW
```

Không truncate live projection trước khi rebuild. Build side-by-side, kiểm tra, cutover và giữ rollback window. Event schema evolution hoặc projector version phải được lưu.

## 15. Reconciliation: consistency có thể chứng minh

Reconciliation không chỉ là cron “so sánh hai số”. Cần scope, source, cutoff/watermark, tolerance, ownership và evidence.

### Các lớp

1. **Internal ledger balance:** debit = credit theo asset/journal.
2. **Ledger vs projection:** tổng postings = balance/position projection tại cùng watermark.
3. **Internal vs external:** bank statement, payment provider, execution venue, custodian/depository.
4. **Control totals:** count, amount, hash, first/last sequence theo batch.
5. **Aging:** break chưa xử lý theo tuổi/severity/owner.

```mermaid
sequenceDiagram
    participant E as External statement
    participant L as Internal ledger
    participant R as Reconciliation engine
    participant Q as Exception queue
    participant O as Operations
    R->>E: load snapshot at cutoff W
    R->>L: load entries at same cutoff W
    R->>R: exact/reference/amount matching
    R->>Q: create immutable break cases
    O->>Q: investigate + attach evidence
    O->>L: governed correction/reversal command
    R->>R: rerun; never patch totals directly
```

Match key điển hình: provider reference, amount/currency, direction, value date, account và bounded time window. Fuzzy matching phải tạo case review, không auto-correct tùy tiện.

## 16. Close-of-day và business date

Close-of-day là state machine resumable:

```mermaid
stateDiagram-v2
    [*] --> STARTED
    STARTED --> INPUT_FROZEN
    INPUT_FROZEN --> RECONCILED
    RECONCILED --> VALUED
    VALUED --> STATEMENTS_GENERATED
    STATEMENTS_GENERATED --> CLOSED
    STARTED --> FAILED
    INPUT_FROZEN --> FAILED
    RECONCILED --> FAILED
    VALUED --> FAILED
    FAILED --> STARTED: governed retry/resume
```

Mỗi step có unique key `(market, business_date, step)`, input watermark, status, attempt, timestamps và evidence. Retry không tạo hai statement/journal. Late event đi theo late-arrival policy hoặc next-day adjustment, không lén thay closed report.

## 17. Database choice và isolation thực tế

MySQL hoặc PostgreSQL đều có thể phục vụ modular monolith production-like nếu schema/query/HA/ops tốt. Chọn theo năng lực team, ecosystem, operational support và semantics cần thiết; không migrate chỉ vì trend.

Checklist database:

- transaction engine và isolation được hiểu/test;
- primary keys/index không tạo hotspot quá mức;
- connection pool × replicas không vượt DB limit;
- replica lag không dùng cho authorization/balance decision;
- backup, PITR, restore drill và RPO/RTO;
- online/expand-contract migration;
- encryption, audit và least-privilege roles;
- partition/archive theo volume/retention có evidence.

## 18. Kiểm thử financial consistency

### Domain/property tests

```java
@Property
void everyGeneratedJournalBalances(@ForAll("validCommands") PostingCommand command) {
    var journal = factory.create(command);
    assertThat(netByAsset(journal.postings())).allSatisfy((asset, net) ->
            assertThat(net).isZero());
}
```

### Integration tests cần có

- unique idempotency với hai threads/processes;
- concurrent reserve không âm available;
- transaction rollback nếu posting thứ N fail;
- append-only DB role/trigger từ chối update/delete;
- duplicate event chỉ apply projection một lần;
- rebuild projection bằng live totals;
- reversal hai lần bị chặn;
- MySQL/PostgreSQL Testcontainers thay H2 cho locking/decimal/migration;
- crash simulation tại commit/publish/ack boundaries;
- reconciliation phát hiện một row thiếu/sai/duplicate.

## 19. Mapping từ AS-IS sang TARGET

| AS-IS | Vấn đề | Bước chuyển an toàn |
| --- | --- | --- |
| `CashLedgerEntry` one-sided | không account đối ứng | đặc tả chart/accounting; thêm journal/posting mới song song. |
| `FeeEntry` riêng | cash equation mơ hồ | ghi fee legs cân bằng; projection v2. |
| admin upsert portfolio cash | không có source fact | thay bằng deposit/correction command; deprecate endpoint. |
| order fill ngay | không reservation/fill | tách acceptance, reservation, execution event. |
| repository `save` | có thể update | append port + unique constraints + DB privilege/trigger. |
| không metadata | không trace/reconcile | source ref, correlation, causation, actor, business date. |
| projection cùng transaction | lock/lost update | trước hết thêm lock/version; sau đó outbox projector khi cần. |

Không big-bang rewrite. Có thể dual-write/dual-calculate trong một thời gian, nhưng phải so sánh control totals và có exit criteria. Dual-write hai database trực tiếp không atomic; outbox/CDC/migration workflow cần được thiết kế.

## 20. Definition of done cho ledger feature

- Journal type và postings được Finance/Domain owner duyệt.
- Cân bằng theo asset/currency và account compatibility được enforce.
- Source reference + idempotency unique ở DB.
- Concurrent commands không overspend/double-sell.
- Posted facts không update/delete qua app role.
- Reversal/correction có evidence và test.
- Projection apply/replay/deduplicate được.
- Internal/external reconciliation có cutoff/control totals.
- Audit/correlation/business date đầy đủ, không chứa PII dư thừa.
- Metrics/alerts cho imbalance, duplicate, lag, break và posting failure.
- Backup/restore/rebuild được diễn tập, không chỉ viết trong tài liệu.

## 21. Nguồn chính thức và phạm vi suy luận

- [Spring Framework transaction management](https://docs.spring.io/spring-framework/reference/data-access/transaction.html)
- [Spring declarative transactions](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative.html)
- [Spring Data JPA locking](https://docs.spring.io/spring-data/jpa/reference/jpa/locking.html)
- [Spring Modulith event publication registry](https://docs.spring.io/spring-modulith/reference/events.html)
- [Flyway migrations](https://documentation.red-gate.com/flyway/flyway-concepts/migrations)

Spring giải thích transaction/persistence/event mechanics; journal, postings, chart of accounts và reconciliation ở trên là **reference design suy luận cho FinTradeCore**, phải được kiểm định với Accounting, Operations, Risk và luật/thị trường mục tiêu trước khi dùng tiền thật.
