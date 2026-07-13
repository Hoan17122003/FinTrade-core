# API, Security, KYC/Risk Và Audit Cho FinTradeCore

## 1. Hiện trạng và mục tiêu

**AS-IS:** project chưa có Spring Security. Các API admin/investor đều public; `userId`, `submittedBy`, `reviewer` do caller gửi. Một người biết UUID có thể thử đọc portfolio/ledger của người khác hoặc gọi endpoint admin. Đây là blocker P0 trước mọi pilot có dữ liệu nhạy cảm hoặc tiền thật.

**TARGET:** dùng identity provider theo OAuth 2.0/OpenID Connect, FinTradeCore là resource server xác thực token; authorization kết hợp role/scope với resource ownership và account/risk state. Sensitive action dùng step-up/maker-checker khi policy yêu cầu. Mọi privileged/financial action có immutable audit evidence.

```mermaid
flowchart LR
    USER[User/Ops] --> IDP[OIDC/OAuth Authorization Server]
    IDP -->|signed access token| API[FinTradeCore Resource Server]
    API --> AUTHZ[Authorization policy]
    AUTHZ --> DOMAIN[Use case + account/risk state]
    DOMAIN --> AUDIT[(Audit evidence)]
    DOMAIN --> DATA[(Business/ledger data)]
```

Security là hệ thống kiểm soát nhiều lớp; một JWT filter không giải quyết IDOR, duplicate payment, insider fraud hay leaked PII.

## 2. Threat model tối thiểu

### Assets

- tiền, chứng khoán, order và payment instruction;
- credentials/token/session/key;
- identity/KYC/PII và documents;
- ledger/audit/reconciliation evidence;
- market-sensitive/operational data;
- administrative capabilities.

### Actors/threats

- account takeover;
- authenticated user truy cập object người khác (BOLA/IDOR);
- malicious/compromised operator;
- bot abuse sensitive flows;
- replay/duplicate API hoặc webhook;
- injection/deserialization/mass assignment;
- provider compromise/unsafe API response;
- secret leak/log leak;
- tampering/privilege escalation;
- denial of service hoặc resource exhaustion.

### Trust boundaries

```mermaid
flowchart TB
    INTERNET[Untrusted Internet] --> EDGE[WAF / ingress / rate control]
    EDGE --> API[Application trust boundary]
    API --> DB[(Database trust boundary)]
    API --> IDP[Identity provider]
    API --> PSP[Payment/eKYC/market providers]
    API --> OBS[Logs/metrics/traces]
    OPS[Privileged operators] --> ADMIN[Admin access boundary]
    ADMIN --> API
```

Mỗi boundary cần authentication, authorization, TLS, timeout/size limit, validation, telemetry và failure policy phù hợp. Internal network không đồng nghĩa trusted.

## 3. Authentication, authorization và domain eligibility

Ba câu hỏi độc lập:

1. **Authentication:** caller là ai? Token có signature/issuer/audience/time hợp lệ không?
2. **Authorization:** identity đó được gọi operation trên resource này không?
3. **Eligibility/business control:** account có active, KYC current, không frozen, trong limit/risk policy không?

Ví dụ user có scope `trade:write` nhưng account bị restricted: authentication và coarse authorization pass, domain eligibility phải reject order.

## 4. OAuth2/OIDC mental model

- OpenID Connect dùng cho identity/login trên OAuth foundation.
- Access token dùng để gọi resource API; ID token không nên được gửi như API access token.
- Resource server validate token, không chỉ base64 decode.
- JWT là token format, không phải authorization model.
- Opaque token + introspection có thể phù hợp khi central revocation/control quan trọng; JWT giảm call mỗi request nhưng cần short TTL/key rotation/revocation strategy.

Validation JWT tối thiểu:

- signature và thuật toán allowlist;
- `iss` đúng;
- `aud` chứa API audience;
- `exp`, `nbf`, clock skew có kiểm soát;
- token type/client/subject theo contract;
- scope/role mapping rõ;
- key rotation/JWKS cache/failure behavior;
- không tin claim tự phát ngoài issuer contract.

## 5. Spring Security resource server blueprint

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-security'
    implementation 'org.springframework.boot:spring-boot-starter-oauth2-resource-server'
}
```

```yaml
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: https://identity.example.com/realms/fintrade
          audiences: https://api.fintrade.example
```

```java
@Configuration
@EnableMethodSecurity
class SecurityConfiguration {
    @Bean
    SecurityFilterChain apiSecurity(HttpSecurity http) throws Exception {
        return http
                .authorizeHttpRequests(auth -> auth
                        .requestMatchers("/actuator/health/liveness").permitAll()
                        .requestMatchers("/api/admin/**").hasAuthority("ROLE_OPERATIONS")
                        .requestMatchers(HttpMethod.POST, "/api/orders")
                            .hasAuthority("SCOPE_trade:write")
                        .requestMatchers("/api/**").authenticated()
                        .anyRequest().denyAll())
                .oauth2ResourceServer(oauth -> oauth.jwt(Customizer.withDefaults()))
                .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
                .build();
    }
}
```

Đây là **BLUEPRINT**, issuer/audience/authority mapping phải lấy từ identity architecture thật. `anyRequest().denyAll()` giúp endpoint mới không vô tình public. Health readiness/detail và Actuator endpoints khác phải ở management boundary được bảo vệ.

### CSRF và CORS

- Stateless bearer token API không tự động đồng nghĩa mọi CSRF risk biến mất; xem token được browser lưu/gửi thế nào.
- Cookie-based session/auth cần CSRF protection.
- CORS là browser policy, không phải authorization. Allow exact origins/methods/headers, không wildcard với credential tùy tiện.
- XSS ở frontend có thể lấy token; cân nhắc BFF/secure cookie và threat model.

## 6. Không tin `userId` trong request

**AS-IS:** `PlaceOrderRequest` chứa `userId`; portfolio/ledger dùng path `userId`. **TARGET:** identity đến từ validated principal; account ownership được lookup/authorize.

```java
@PostMapping("/v1/orders")
ResponseEntity<OrderAcceptedResponse> placeOrder(
        @AuthenticationPrincipal Jwt jwt,
        @RequestHeader("Idempotency-Key") @Size(max = 128) String key,
        @Valid @RequestBody PlaceOrderRequest request) {
    var actor = ActorId.fromSubject(jwt.getSubject());
    var result = placeOrder.handle(request.toCommand(actor, key));
    return ResponseEntity.accepted().body(OrderAcceptedResponse.from(result));
}
```

```java
@PreAuthorize("@accountAuthorization.canTrade(authentication, #command.accountId())")
@Transactional
public PlaceOrderResult handle(PlaceOrderCommand command) {
    var account = accounts.requireOwnedBy(command.accountId(), command.actorId());
    account.requireTradingAllowed();
    // business validation + reservation...
}
```

Không chỉ so path UUID với token subject nếu một user có nhiều account, delegated access hoặc organization relationship; dùng ownership/entitlement model authoritative.

Đối với query resource không được sở hữu, có thể trả `404` thay `403` để giảm enumeration, nhưng policy phải nhất quán và audit denied attempt.

## 7. RBAC, scopes và ABAC

### Coarse roles/scopes

| Authority ví dụ | Capability |
| --- | --- |
| `SCOPE_portfolio:read` | đọc portfolio thuộc quyền. |
| `SCOPE_trade:write` | gửi/cancel order thuộc quyền. |
| `ROLE_OPERATIONS` | xử lý workflow operations được cấp. |
| `ROLE_COMPLIANCE_REVIEWER` | review risk/compliance cases. |
| `ROLE_LISTING_APPROVER` | quyết định listing theo workflow. |
| `ROLE_AUDITOR` | read-only evidence có scope. |

### Attribute/domain policy

Authorization còn phụ thuộc:

- owner/tenant/organization;
- environment/market/product;
- account restriction/KYC status;
- amount threshold;
- maker khác checker;
- trading window và approval state;
- data classification và purpose.

Đừng encode toàn business policy vào một SpEL string dài. Tạo typed policy có unit tests và trả decision/reason code.

```java
public record AuthorizationDecision(boolean allowed, String reasonCode) {}

public interface WithdrawalAuthorizationPolicy {
    AuthorizationDecision decide(Actor actor, Account account, Money amount);
}
```

## 8. Maker-checker và privileged operations

Một actor không nên vừa tạo vừa duyệt action nhạy cảm nếu policy yêu cầu four-eyes.

```mermaid
stateDiagram-v2
    [*] --> DRAFT
    DRAFT --> PENDING_APPROVAL: maker submits
    PENDING_APPROVAL --> APPROVED: different authorized checker
    PENDING_APPROVAL --> REJECTED: checker + reason
    APPROVED --> EXECUTED: idempotent executor
    APPROVED --> EXPIRED: deadline
```

Invariant:

- `maker_id != checker_id`;
- checker authority valid tại thời điểm decision;
- request payload/hash frozen sau submit;
- thay amount/account làm approval cũ mất hiệu lực;
- decision, reason, evidence, policy version, timestamps immutable;
- execution tham chiếu approval và idempotent;
- break-glass có scope/time/justification và alert riêng.

**AS-IS:** listing request gửi boolean `criteriaSatisfied`, approve endpoint gửi string `reviewer`, rồi active stock trong cùng call. **TARGET:** evidence/checklist versioned, identity từ principal, maker-checker và activation tách khi business cần.

## 9. API contract production-like

### Resource naming và versioning

```text
POST   /api/v1/orders
GET    /api/v1/orders/{orderId}
POST   /api/v1/orders/{orderId}/cancellations
GET    /api/v1/portfolios/me
POST   /api/v1/admin/listing-applications/{id}/approval-decisions
```

State transition quan trọng nên là resource/action command explicit, không `PUT status=APPROVED` cho client tùy set.

Version API khi có breaking contract; ưu tiên additive change và deprecation window. Event/API/database version khác nhau.

### HTTP semantics

| Operation | Response gợi ý |
| --- | --- |
| create sync resource | `201 Created` + `Location`. |
| accept async command | `202 Accepted` + status resource. |
| no response body | `204 No Content`. |
| duplicate same idempotency request | original semantic response. |
| same key/different payload | `409 Conflict`. |
| precondition version mismatch | `412 Precondition Failed` hoặc `409` theo contract. |

### Pagination

Không trả `List` không giới hạn. Offset pagination đơn giản nhưng kém ổn định/hiệu năng ở dataset lớn; cursor/keyset phù hợp audit/order history.

```json
{
  "items": [],
  "nextCursor": "base64url(opaque-signed-state)",
  "hasMore": true
}
```

Cursor opaque, validate/signed, ràng buộc filter/sort; giới hạn page size server-side. Stable order dùng `(createdAt, id)`.

### Optimistic HTTP concurrency

Read trả `ETag`; update/cancel dùng `If-Match`. API precondition hỗ trợ UX/concurrency nhưng DB `@Version`/state invariant vẫn là hàng rào thật.

## 10. Problem Details và error catalog

```java
@RestControllerAdvice
class ApiExceptionHandler {
    @ExceptionHandler(InsufficientFunds.class)
    ResponseEntity<ProblemDetail> insufficient(InsufficientFunds ex, HttpServletRequest req) {
        var problem = ProblemDetail.forStatus(HttpStatus.CONFLICT);
        problem.setType(URI.create("https://fintrade.example/problems/insufficient-funds"));
        problem.setTitle("Order cannot be accepted");
        problem.setProperty("code", "ORD-INSUFFICIENT-FUNDS");
        problem.setProperty("traceId", traceId.current());
        return ResponseEntity.status(problem.getStatus()).body(problem);
    }
}
```

Error response không chứa current balance/PII nếu caller không cần. Stable `code` dành cho client/alert; human message có thể localization. Không trả raw SQL/stack trace/class name. Log server-side giữ exception với trace/correlation, đã redaction.

## 11. Input/output safety

### Validation

- allowlist enum/value; normalize ticker/currency trước uniqueness;
- maximum string/list/body/page size;
- decimal precision/scale/range;
- reject unknown fields cho command nhạy cảm nếu compatibility policy cho phép;
- content type/encoding;
- file type/size/malware scan và object storage quarantine cho KYC docs;
- URL allowlist/SSRF defense cho callback/document fetch.

### Mass assignment

Không bind JSON trực tiếp vào JPA/domain entity. Request không được set:

- `id`, `status`, `reviewer`, `approvedAt`;
- owner/user ID lấy từ principal;
- fee/price từ source authoritative;
- audit/time/hash/version nội bộ.

### Output minimization

DTO theo use case/role. Operations không mặc định thấy full KYC document; investor không thấy internal risk reason có thể giúp bypass detection; log/traces không chứa token/document/secret.

## 12. Rate limit và sensitive business flow

Áp dụng nhiều dimension:

- IP/device/client/account/user;
- endpoint/capability;
- global downstream capacity;
- burst + sustained rate;
- amount/count velocity business rule.

Order/payment/onboarding cần bot/abuse control, nhưng rate limiter không thay risk engine. Fail-open/fail-closed tùy operation: portfolio read có thể degrade, withdrawal không nên bỏ qua control vì limiter store lỗi.

Response `429` có `Retry-After` khi hợp lý. Không làm rate limit key từ user-controlled header chưa xác thực.

## 13. Webhook/callback security

Payment/eKYC provider callback là untrusted external input dù đến từ vendor.

```mermaid
sequenceDiagram
    participant P as Provider
    participant E as Edge/API
    participant I as Inbox
    participant W as Workflow
    P->>E: callback + eventId + timestamp + signature
    E->>E: verify mTLS/signature, timestamp, body hash
    E->>I: insert unique(provider,eventId)
    I-->>E: new or duplicate
    E-->>P: deterministic 2xx after durable acceptance
    I->>W: process idempotently
    W->>P: optional server-to-server status verification
```

Yêu cầu:

- verify trên exact raw body theo vendor spec;
- signature/key rotation, timestamp/nonce/replay window;
- unique provider event/reference;
- không dùng callback amount/account làm truth nếu không match payment intent;
- callback out-of-order đi qua state machine;
- timeout/duplicate trả response giúp provider dừng retry nhưng không mất event;
- reconciliation vẫn cần vì webhook có thể không đến.

## 14. KYC, AML/risk và account state

Đây là mô hình kỹ thuật tổng quát, không thay yêu cầu pháp lý theo jurisdiction.

### KYC lifecycle

```mermaid
stateDiagram-v2
    [*] --> NOT_STARTED
    NOT_STARTED --> PENDING: submit
    PENDING --> VERIFIED: provider + policy pass
    PENDING --> NEEDS_REVIEW
    PENDING --> REJECTED
    VERIFIED --> EXPIRED: validity elapsed
    VERIFIED --> NEEDS_REVIEW: material change / rescreen
    NEEDS_REVIEW --> VERIFIED: reviewer decision
    NEEDS_REVIEW --> REJECTED
```

Lưu provider reference, status events, policy/model/vendor version, consent/purpose, evidence link và retention category. Không copy biometric/raw documents nếu không cần/được phép. Provider response không tự động là final account eligibility nếu internal policy còn rule.

### Account state

Tách:

- identity login enabled/disabled;
- account lifecycle;
- deposit allowed;
- withdrawal allowed;
- trading buy/sell allowed;
- reason, effective interval, source case/rule;
- manual vs automatic restriction.

Một boolean `locked` không đủ. Ví dụ user vẫn được login/view statement nhưng không được trade/withdraw.

### Risk decision

Rule phải versioned/effective-dated và decision ghi input references + rule version + outcome/reason. High-risk action có thể `REVIEW_REQUIRED` thay vì binary pass/fail. Không log chi tiết detection cho client nếu tạo evasion risk.

## 15. Data classification và protection

| Class | Ví dụ | Control tối thiểu |
| --- | --- | --- |
| Public | stock master công khai | integrity, cache/version. |
| Internal | operational metrics | employee/service authorization. |
| Confidential | portfolio/order/account data | encryption, least privilege, audit, masking. |
| Restricted | KYC docs, government ID, secrets/keys | field/token encryption where justified, strict purpose/access, short exposure, key separation. |

### Encryption

- TLS in transit với certificate validation;
- storage/database/backup encryption at rest;
- field/application encryption/tokenization khi threat model yêu cầu;
- KMS/HSM, key version/rotation/separation;
- không hard-code key; không dùng encryption deterministic nếu không hiểu leakage;
- hash password bằng password hashing algorithm do identity platform quản lý, không SHA-256 thuần.

Encryption không thay authorization; application có key vẫn có thể leak plaintext qua API/log.

### Secrets

**AS-IS:** datasource có default `root/root`. Chỉ phù hợp local convenience. Production:

- secret manager/workload identity/short-lived credential;
- DB application role least privilege, migration role riêng;
- rotate/revoke/audit;
- secret scanning;
- không đưa secret vào image, Git, command line, error, Actuator env hoặc support bundle.

## 16. Audit log khác application log

| Application log | Audit evidence |
| --- | --- |
| debug/vận hành, có sampling/rotation | chứng minh actor/action/resource/outcome. |
| có thể thay format thường xuyên | schema/version/retention chặt. |
| đôi khi chứa stack trace | không dựa vào stack trace làm evidence. |
| access cho engineering | access hạn chế/audited. |

Audit record tối thiểu:

```json
{
  "eventId": "uuid",
  "occurredAt": "2026-07-12T03:00:00Z",
  "actor": {"type": "USER", "id": "subject", "authContext": "mfa"},
  "action": "LISTING_APPROVAL_DECIDED",
  "resource": {"type": "LISTING_APPLICATION", "id": "uuid"},
  "outcome": "APPROVED",
  "reasonCode": "ALL_CRITERIA_MET",
  "correlationId": "uuid",
  "policyVersion": "listing-v4",
  "evidenceRefs": ["object://immutable-evidence/..."],
  "dataClassification": "CONFIDENTIAL"
}
```

Không ghi access token, password, full document/ID, CVV/private key. “Before/after” chỉ lưu field cần chứng minh và redacted. Audit write failure policy phải định nghĩa: privileged/financial mutation thường fail-closed hoặc ghi atomic outbox, không im lặng bỏ audit.

## 17. API security test matrix

| Nhóm | Cases |
| --- | --- |
| Authentication | no token, invalid signature, wrong issuer/audience, expired/not-yet-valid, rotated key. |
| Authorization | investor gọi admin, owner A đọc B, role đúng nhưng account restricted, maker tự approve. |
| Input | over-precision, negative/huge values, unknown fields, huge body/page, malicious file/URL. |
| Replay | same idempotency key same/different payload, duplicate/out-of-order webhook. |
| Data exposure | error/log/trace/OpenAPI/Actuator không leak secret/PII. |
| Abuse | rate/velocity/bot, pagination scraping, expensive filter. |
| Session/token | logout/revocation policy, refresh rotation, clock skew, key outage. |
| Privileged | break-glass, approval expiry, policy version, audit completeness. |

Mock JWT test kiểm authorization mapping nhanh; integration test với real/test issuer metadata/JWKS kiểm cấu hình. Pen test/DAST/SAST/dependency scan bổ sung, không thay code review/threat modeling.

## 18. Lộ trình sửa security cho repository

### P0

1. Chọn IdP/trust model, resource server dependency và deny-by-default.
2. Bỏ investor `userId` tự khai; map principal → account ownership.
3. Bảo vệ `/api/admin/**`, định nghĩa roles/scopes và method authorization.
4. Tắt/default credential production, tách DB roles/secrets.
5. Thêm stable error contract, correlation và audit financial/admin actions.
6. Idempotency cho write API; webhook inbox/signature khi có provider.
7. Security tests cho IDOR/role/maker-checker.

### P1

1. KYC/account restriction state machine.
2. Approval case và four-eyes cho threshold/action nhạy cảm.
3. PII inventory/classification/retention/encryption decision.
4. Rate/velocity/fraud controls và risk decision evidence.
5. Protected Actuator/management plane và centralized security telemetry.

### P2

1. Workload/service identity cho extracted services.
2. Sender-constrained token/mTLS/private-key client authentication nếu threat model yêu cầu.
3. Continuous access review, key/secret rotation drills, incident playbook và evidence export.

## 19. Security definition of done

- Threat model và data classification được review.
- Authentication validate issuer/audience/signature/time; key rotation được test.
- Deny-by-default request rule + method/resource ownership policy.
- Không có user/actor/reviewer spoof từ payload.
- Sensitive command idempotent và concurrency-safe.
- Maker-checker/step-up đúng threshold, actor khác nhau.
- PII/secret redaction và minimum response.
- Audit evidence atomic/durable/reconcile được.
- Rate/size/timeout/SSRF protections tại boundaries.
- Tests negative path, alert và incident runbook.

## 20. Nguồn chuẩn

- [Spring Security OAuth2 Resource Server JWT](https://docs.spring.io/spring-security/reference/servlet/oauth2/resource-server/jwt.html)
- [Spring Security request authorization](https://docs.spring.io/spring-security/reference/servlet/authorization/authorize-http-requests.html)
- [Spring Security method authorization](https://docs.spring.io/spring-security/reference/servlet/authorization/method-security.html)
- [RFC 9700 — OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700.html)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
- [NIST SP 800-63 Digital Identity Guidelines](https://www.nist.gov/identity-access-management/projects/nist-special-publication-800-63-digital-identity-guidelines)

Các chuẩn trên cung cấp control nền. KYC/AML, maker-checker, retention và legal accounting cụ thể phải được Compliance/Legal/Risk của thị trường mục tiêu xác nhận và cập nhật thường xuyên.
