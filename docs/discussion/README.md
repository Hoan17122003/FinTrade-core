# FinTradeCore Engineering Handbook

> Bộ tài liệu học và thiết kế một nền tảng fintech giao dịch chứng khoán bằng Java/Spring Boot, bám theo repository `FinTradeCore` tại thời điểm **2026-07-12**.

## 1. Mục tiêu và cách đọc đúng

Bộ handbook này phục vụ đồng thời ba mục tiêu:

1. Giải thích nghiệp vụ brokerage/chứng khoán như một hệ thống thực tế: tiền đi đâu, chứng khoán đi đâu, lệnh khác khớp lệnh thế nào, vì sao cần ledger, đối soát, kiểm soát rủi ro và audit.
2. Giải thích Java/Spring Boot từ nền tảng đến production: IoC, bean, proxy, MVC, validation, transaction, JPA, security, testing, observability, event-driven và microservices.
3. Chuyển code hiện tại thành một lộ trình kỹ thuật có kiểm soát, không “nhảy” từ demo sang distributed system trước khi financial truth đủ chắc.

Mỗi nhận định quan trọng dùng một trong các nhãn sau:

| Nhãn | Ý nghĩa |
| --- | --- |
| **AS-IS** | Đã quan sát thấy trong code/config/test hiện tại. |
| **TARGET** | Thiết kế đích được khuyến nghị cho production hoặc production-like. |
| **BLUEPRINT** | Code/SQL/YAML minh họa có chủ đích; chưa được thêm vào source code và cần được đặc tả/test trước khi dùng. |
| **OPTION** | Một lựa chọn chỉ nên áp dụng khi có nhu cầu đo được. |
| **OPEN** | Quyết định nghiệp vụ/kỹ thuật chưa đủ dữ kiện để chốt. |

> Đây là tài liệu kỹ thuật và mô hình nghiệp vụ phục vụ học tập/thiết kế, không phải tư vấn pháp lý, kế toán hay khuyến nghị đầu tư. Chu kỳ thanh toán, KYC/AML, lưu ký, thuế và quy tắc thị trường phải được xác nhận lại theo thị trường, giấy phép và thời điểm triển khai.

## 2. Bản đồ tài liệu

| File | Câu hỏi được trả lời | Nên đọc khi |
| --- | --- | --- |
| [01-fintech-business-handbook.md](01-fintech-business-handbook.md) | Một công ty chứng khoán/brokerage vận hành từ onboarding đến cuối ngày như thế nào? | Muốn hiểu nghiệp vụ trước khi đọc code. |
| [02-current-system-and-gap-analysis.md](02-current-system-and-gap-analysis.md) | Code hiện có làm gì, chưa làm gì và rủi ro nằm ở đâu? | Bắt đầu sửa hoặc mở rộng repository. |
| [03-target-architecture-and-ddd.md](03-target-architecture-and-ddd.md) | Chia bounded context, ports-and-adapters và modular monolith thế nào? | Thiết kế module/ownership/dependency. |
| [04-java-spring-boot-a-to-z.md](04-java-spring-boot-a-to-z.md) | Java 21 và Spring Boot cần học theo thứ tự nào, dùng ra sao theo quy mô? | Học từ core đến nâng cao. |
| [05-spring-runtime-internals.md](05-spring-runtime-internals.md) | Request, bean, proxy, transaction và JPA thực sự chạy bên trong thế nào? | Debug lỗi khó hoặc muốn hiểu cơ chế. |
| [06-data-ledger-and-consistency.md](06-data-ledger-and-consistency.md) | Thiết kế financial truth, double-entry, idempotency, locking, outbox và reconciliation ra sao? | Làm tiền, holdings, fee, ledger. |
| [07-api-security-and-compliance.md](07-api-security-and-compliance.md) | Thiết kế API, OAuth2/OIDC, authorization, PII, audit và maker-checker thế nào? | Đưa API tới production-like. |
| [08-events-microservices-and-distributed-systems.md](08-events-microservices-and-distributed-systems.md) | Khi nào dùng Kafka, saga, CQRS; khi nào mới tách microservice? | Scale team/hệ thống và tích hợp async. |
| [09-testing-delivery-and-observability.md](09-testing-delivery-and-observability.md) | Test, CI/CD, metrics, tracing, SLO, deploy và vận hành thế nào? | Xây quality gate và run production. |
| [10-production-case-studies.md](10-production-case-studies.md) | Áp dụng các pattern vào listing, deposit, buy/sell, reversal và close-of-day ra sao? | Muốn học qua case và code chi tiết. |
| [11-technology-radar-and-roadmap.md](11-technology-radar-and-roadmap.md) | Stack cập nhật 2026, lựa chọn theo quy mô và roadmap nâng cấp là gì? | Lập kế hoạch kỹ thuật/ADR. |
| [12-checklists-glossary-and-runbooks.md](12-checklists-glossary-and-runbooks.md) | Checklist review, thuật ngữ và xử lý incident thường gặp là gì? | Tra cứu nhanh, review PR, trực vận hành. |

Các tài liệu discovery/spec ban đầu vẫn là nguồn yêu cầu quan trọng:

- [Discovery summary](../architecture/01-discovery-summary.md)
- [Domain và kiến trúc high-level](../architecture/04-domain-and-architecture.md)
- [Các luồng E2E](../architecture/05-e2e-flows.md)
- [FTC-ARCH-001 financial truth spec pack](../changes/FTC-ARCH-001/spec-pack.md)

Handbook này mở rộng chúng bằng giải thích cơ chế, code blueprint và đánh giá AS-IS; không thay thế quyết định nghiệp vụ cần Product, Risk, Compliance và Operations phê duyệt.

## 3. Lộ trình đọc theo vai trò

### Backend engineer mới với Spring

```mermaid
flowchart LR
    A[01 Nghiệp vụ] --> B[04 Java/Spring A-Z]
    B --> C[05 Spring internals]
    C --> D[02 Code hiện tại]
    D --> E[10 Case studies]
    E --> F[09 Test và vận hành]
```

### Senior/Principal engineer

```mermaid
flowchart LR
    A[02 Gap analysis] --> B[03 Target architecture]
    B --> C[06 Ledger và consistency]
    C --> D[07 Security]
    D --> E[08 Distributed systems]
    E --> F[11 Radar và roadmap]
```

### Product, Business Analyst, Operations hoặc Risk

Đọc `01`, các flow trong `10`, rồi dùng glossary/checklist ở `12`. Chỉ cần đi sâu `06` khi phải quyết định balance, reversal, settlement và reconciliation.

## 4. Bức tranh repository trong một phút

**AS-IS:** ứng dụng là một Gradle project deploy đơn, dùng Java 21, Spring Boot 4.0.6, Spring MVC, Bean Validation, Spring Data JPA/Hibernate, MySQL runtime, H2 test và springdoc OpenAPI. Package chính đã được chia theo domain:

```text
com.fintrade.core
├── issuerlisting     # công ty phát hành, hồ sơ listing, duyệt và tạo stock
├── stock             # stock master, classification, index basket
├── order             # đặt và tìm kiếm lệnh; mô phỏng fill đồng bộ
├── portfolio         # cash/position/watchlist projection
├── ledger            # cash, securities và fee entries
└── shared            # Money, DomainException, API error handler
```

Code sử dụng cấu trúc gần với hexagonal architecture trong từng domain:

```mermaid
flowchart LR
    HTTP[Web controller\ninput adapter] --> IN[Use-case port]
    IN --> APP[Application service]
    APP --> DOMAIN[Domain records/rules]
    APP --> OUT[Repository port]
    OUT --> JPA[JPA adapter]
    JPA --> DB[(MySQL/H2)]
```

**AS-IS quan trọng:** `OrderApplicationService` đang hoàn tất `submit → accept → fill`, ghi order + ba loại entry và cập nhật portfolio trong cùng local database transaction. Đây là một thin slice học tập tốt, nhưng chưa phải execution/settlement engine của brokerage production.

## 5. Nguyên tắc kiến trúc xuyên suốt

1. **Financial truth không được đồng nhất với màn hình số dư.** Ledger là facts; balance/portfolio là projection có thể rebuild và reconcile.
2. **Không sửa lịch sử tài chính.** Sai thì append reversal/correction có liên kết tới entry gốc.
3. **At-least-once là trạng thái mặc định khi có network.** Idempotency key, unique constraint và inbox/outbox quan trọng hơn lời hứa “exactly once” chung chung.
4. **Transaction boundary đi theo invariant, không đi theo controller.** Một local ACID transaction chỉ bảo vệ tài nguyên cùng database/transaction manager.
5. **Security lấy identity từ token/session đã xác thực.** Không tin `userId` do client tự gửi cho nghiệp vụ investor.
6. **Modular monolith là đích hợp lý hiện tại.** Tách microservice khi boundary, ownership, tải và nhu cầu deploy độc lập đã được chứng minh.
7. **Đo trước khi scale.** SLO, throughput, latency, lock contention và recovery objective phải dẫn dắt lựa chọn công nghệ.
8. **Mọi đường ghi tiền/chứng khoán đều phải audit và reconcile được.** Admin endpoint không được “upsert balance” trực tiếp trong production.

## 6. Quy ước cho code blueprint

- Package `example.*` hoặc tên class chưa tồn tại biểu thị code đích minh họa.
- Ví dụ ưu tiên Java 21, constructor injection, immutable command/event và `Clock` được inject khi thời gian ảnh hưởng nghiệp vụ.
- Đoạn code được rút gọn import/getter để tập trung vào invariant; khi triển khai thật phải thêm migration, authorization, error contract, metrics và test tương ứng.
- SQL dùng cú pháp gần PostgreSQL/MySQL và sẽ ghi chú khi phụ thuộc engine.
- Con số fee, limit, timeout, retry, SLO chỉ là ví dụ; không được copy vào production nếu chưa có owner và dữ liệu hiệu chỉnh.

## 7. Definition of done cho một nghiệp vụ tài chính

Một feature chưa “done” chỉ vì happy-path API trả `200`. Tối thiểu cần trả lời được:

- Invariant nào phải luôn đúng và transaction nào bảo vệ nó?
- Request lặp lại, callback trùng, timeout không rõ kết quả sẽ xử lý ra sao?
- Entry nào là authoritative, projection nào có thể rebuild?
- Ai được làm gì; maker và checker có cần tách người không?
- Log/audit có correlation, causation, actor, business date nhưng không lộ PII/secret không?
- Reversal/correction và reconciliation chạy thế nào?
- Test concurrency, crash window, retry, partial failure và recovery ở đâu?
- Metric/SLO/alert/runbook nào cho feature?
- Schema/event/API thay đổi có backward-compatible trong lúc rolling deployment không?

Nếu chưa trả lời được, hãy ghi rõ **OPEN** và chốt qua spec/ADR trước khi đưa tiền thật vào hệ thống.
