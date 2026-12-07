# Kiến trúc AnVề

> Tài liệu này là **source of truth** cho kiến trúc logic: ranh giới component
> Android, module Go dự kiến, các luồng dữ liệu chính, security/trust boundaries
> và các quyết định kỹ thuật chưa chốt. Toàn bộ sơ đồ phân biệt rõ phần **đã có
> trong source (M0–M4)** và phần **định hướng (Planned)** — không có component,
> endpoint hay bảng database nào được mô tả như đã tồn tại nếu source chưa có.

## 1. Kiến trúc tổng quan

Kiến trúc hiện tại được giữ nguyên: modular monorepo theo
[ADR 0001](../adr/0001-modular-monorepo-foundation.md) (một repo, một toolchain
pin, hai ứng dụng build độc lập), backend là **modular monolith** — một binary
Go, module nội bộ có ranh giới rõ, không microservices cho đến khi quy mô buộc
phải đổi.

M6 triển khai `internal/sos`, `internal/notifications` và outbox Android
mã hóa. SOS không mang tọa độ; FCM chỉ mang ID và loại sự kiện, sau đó thiết bị
phải kiểm tra lại quyền qua API. Provider acceptance không chứng minh thiết bị
đã nhận hoặc người dùng đã đọc. Xem [ADR 0011](../adr/0011-sos-notification-boundary.md);
FCM thật và kiểm thử trên thiết bị vật lý vẫn chưa được xác nhận. Sơ đồ đầu
tiên dưới đây mô tả nền tảng M0–M4; sơ đồ tiếp theo bổ sung M5–M6.

```mermaid
flowchart LR
    subgraph androidI["apps/android — Kotlin/Compose — implemented (M0–M4)"]
        UI["Splash · sign-in · account/circle · tracking · Live Map"]
        LE["Location engine + foreground service"]
        SQ["Room queue + WorkManager sync"]
    end
    subgraph serverI["apps/server — Go — implemented (M0–M4)"]
        API["cmd/api — chi router<br/>health · auth · circles · ingest · authorized reads"]
        MIG["cmd/migrate — custom migrator<br/>advisory lock · transaction per file"]
    end
    DB[("PostgreSQL + PostGIS<br/>extensions: postgis · uuid-ossp · pg_trgm")]
    UI --> API
    LE --> SQ
    SQ -. "HTTPS batch" .-> API
    MIG --> DB
    API --> DB
```

Kiến trúc hiện tại và các phần còn lại (M5–M6 đã kiểm thử tự động; M7 planned):

```mermaid
flowchart TB
    subgraph androidT["Android app — M5–M6 automated verified"]
        UIF["UI features<br/>Circle · Tracking · Live Map · History · Places · SOS; Diagnostics planned"]
        LE["Location Engine<br/>state machine, battery-aware (M3)"]
        SYNC["SyncManager — Room + WorkManager (M3)"]
        ROOM[("Room DB — location queue (M3)")]
        FCMC["FCM client (M6)"]
    end
    subgraph serverT["Go backend — M5–M6 automated verified"]
        AUTH["auth · devices (M1)"]
        CIRC["circles · membership (M2)"]
        ING["location ingestion + retention (M3)"]
        READ["locationaccess<br/>temporal audience + latest + history"]
        EVT["places worker + in-app events · SOS; journeys planned"]
        NOTIF["notification dispatcher (M6)"]
        AUDIT["audit · privacy enforcement (M1–M3)"]
    end
    PG[("PostgreSQL + PostGIS")]
    FCM["Firebase Cloud Messaging"]
    UIF --> LE
    UIF --> SYNC
    LE --> ROOM
    SYNC --> ROOM
    FCMC --> UIF
    SYNC -. "HTTPS batch" .-> ING
    UIF -. "HTTPS" .-> AUTH
    UIF -. "HTTPS" .-> CIRC
    READ -. "conditional HTTPS polling" .-> UIF
    NOTIF --> FCM
    AUTH --> PG
    CIRC --> PG
    ING --> PG
    EVT --> PG
    AUDIT --> PG
```

> Ranh giới và tên module phía trên là **định hướng** để tránh rơi vào trạng
> thái big ball of mud; đặt tên chính xác package khi hiện thực từng milestone,
> theo layout rule của [`../../AGENTS.md`](../../AGENTS.md): business logic nằm
> trong `internal/`, `cmd/` chỉ giữ entrypoint mỏng.

## 2. Ranh giới component Android

Hiện tại (M1–M3, Implemented): `MainActivity`, `ui/splash`, `ui/signin`,
`ui/home` (account, consent, devices), `ui/circle`, `ui/tracking` (tracking
status, permission flow, disclosure), `data/auth` (session storage sealed by
Keystore, SessionInterceptor, pending revocation), `data/circles`,
`data/api` (Retrofit/Moshi, ADR 0003), `data/location` (Room queue,
WorkManager sync engine), `tracking` (location provider interface, adaptive
policy, coordinator, foreground service), backup/data extraction rules
excluding `sharedpref`, `database` and `file/datastore`. Location
permissions and foreground service type `location` are declared in the
manifest; ingestion, retention and consent enforcement live in
`internal/locations` on the server.

Consent writes cross one app-scoped coordinator and an encrypted DataStore
outbox keyed by owner. Local persistence is serialized, but HTTP calls do not
hold the mutex; the server's `location_sharing_version` compare-and-set is the
ordering boundary across devices/processes. Pending OFF blocks new collection
and upload, survives sign-out, and cannot be consumed by a later account.
See [ADR 0006](../adr/0006-m3-location-engine.md) for the lifecycle,
[ADR 0007](../adr/0007-location-read-audience-authorization.md) for temporal
read authorization and [ADR 0008](../adr/0008-m4-polling-confidence-and-map.md)
for conditional polling, confidence and map behavior.

Các ranh giới planned (thứ tự các nhóm, không phải thứ tự thư mục bắt buộc):

| Component | Trách nhiệm | Ghi chú |
| --- | --- | --- |
| **UI features** (`ui/` theo feature) | Màn hình cho từng nhóm tính năng; Composable previewable | Không chứa logic thu thập/gửi dữ liệu vị trí |
| **Location Engine** (`tracking/`) | Motion state `IDLE/STATIONARY/MOVING/JOURNEY` + operational `ACTIVE/DEGRADED/OFFLINE/PAUSED`; `LocationProvider` (Fused); foreground service type `location` | **Implemented (M3)**; quan sát được qua tab Vị trí; không viết trực tiếp vào network |
| **SyncManager** (`data/location/`) | Durable queue → batch upload → retry/backoff → idempotency | **Implemented (M3)**; WorkManager unique/network-constrained; dữ liệu không đi thẳng từ Engine ra network |
| **Room persistence** | Location Point chờ gửi, retry metadata | **Implemented (M3)**: owner-scoped, eventId PK, 5.000 điểm/7 ngày, schema export, không destructive migration; domain `database` bị backup rules loại trừ |
| **Network client** | Authenticated HTTPS APIs; foreground conditional polling for Live Map | Contract theo [`../../packages/api-contracts/openapi.yaml`](../../packages/api-contracts/openapi.yaml) |
| **FCM client** | Nhận push sự kiện; không nhận GPS | Xem [Push notification flow](#43-push-notification-flow-planned--m6) |

## 3. Module Go

Module nội bộ `internal/` và trạng thái hiện tại:

| Module | Trách nhiệm | Trạng thái |
| --- | --- | --- |
| `httpapi`, `httpserver`, `config`, `observability` | Router, lifecycle listener, error envelope, metrics loopback | **Implemented — Automated Verified** |
| `auth` | Đăng nhập Google/dev, phiên opaque, thiết bị, consent switch, xóa tài khoản | **Implemented — Verified** (M1) |
| `avatars` | Chuẩn hóa ảnh đại diện (loại metadata) và đọc có xác thực trong nhóm | **Implemented — Automated Verified** |
| `circles` | Circle, membership, link/email invite, vai trò, giải tán | **Implemented — Verified** (M2) |
| `contacts` | Trang công khai (`/`, `/privacy`, `/delete-account`), form liên hệ & thông báo | **Implemented — Unit/Router Verified** |
| `audit` | Ghi sự kiện privacy trong cùng transaction với nghiệp vụ | **Implemented** (ADR 0004) |
| `testdb` | Scratch database cho integration tests | **Implemented** (test infrastructure) |
| `locations` | Ingestion, idempotency, retention, deletion fences và durable place queue | **Implemented — Automated Verified** (M3/M5) |
| `locationaccess` | Explicit audience, temporal authorization, latest snapshot và history | **Implemented — Automated Verified** (M4/M5-A) |
| `places` | Place access riêng, opt-in của chủ thể, worker xử lý mẫu M3 và feed sự kiện | **Implemented — Automated Verified** (M5-B) |
| `sos` | Vòng đời sự kiện SOS (không đính kèm tọa độ), người nhận & xác nhận | **Implemented — Automated Verified** (M6) |
| `journeys` | Safe Journey có thời hạn, ước tính đến nơi tùy chọn & nhắc thiếu cập nhật | **Implemented — Automated Verified** (M7-B) |
| `notifications` | Dispatcher FCM, kiểm tra quyền trước khi gửi (fake provider trong test) | **Implemented — Automated Verified** (M6; chờ Firebase thật) |

Nguyên tắc giữ nguyên: contract-first (đổi OpenAPI trước handler); API server
chạy được không cần database cho đến khi tính năng đầu tiên cần; `log/slog`
JSON; version inject lúc build.

## 4. Luồng dữ liệu

### 4.1 Location ingestion + offline sync (Implemented — M3)

```mermaid
sequenceDiagram
    autonumber
    participant E as Location Engine (Android)
    participant Q as Sync Queue — Room (Android)
    participant I as Ingestion API (Go)
    participant P as PostgreSQL/PostGIS

    E->>E: ghi nhận theo engine state (tần suất thích ứng)
    E->>Q: ghi bền vững ngay cả khi offline
    Q->>I: batch upload khi có mạng, retry với backoff
    I->>I: xác thực · authorization · idempotency check
    I->>P: ghi Location Point (device time + server time, cờ backfill)
    I-->>Q: xác nhận → đánh dấu điểm đã gửi
```

Bất biến của luồng này (đã automated-verified ở M3): điểm đã ghi vào Room
không bị mất chỉ vì upload thất bại; gửi lại không sinh trùng
(`(user_id, event_id)` unique + `ON CONFLICT DO NOTHING`); original
timestamps được giữ nguyên — backfill không làm sai thứ tự thời gian; tắt
chia sẻ lưu intent trước, xóa các điểm chưa gửi và chặn request mới trong khi
operation chưa được reconcile; request đang bay được phân xử theo lock
ordering của transaction phía server; rời
Circle/device bị thu hồi làm server từ chối và client purge queue. Chi tiết:
ADR 0006 và [`product/features.md`](../product/features.md#7-offline-sync).

### 4.2 Near-realtime latest snapshot (Implemented — M4)

```mermaid
sequenceDiagram
    autonumber
    participant I as Ingestion API (Go)
    participant R as LocationAccess read API (Go)
    participant V as Viewer client (Android)

    I->>PG: commit point + active sharing epoch
    V->>R: GET visible/latest + If-None-Match
    R->>PG: authorize membership periods + grant + epoch + retention
    PG-->>R: latest authorized rows only
    R-->>V: 200 snapshot or 304; private/no-store
    Note over V: poll 10s while foreground; age advances monotonically
```

Mỗi request đọc lại quyền trong PostgreSQL. Consent OFF, grant revoke, leave,
removal hoặc Circle dissolution làm snapshot tiếp theo không còn trả tọa độ.
Polling chỉ là convergence path; no-store memory display cache is not an
authorization source. Tối đa 10 giây là mục tiêu phát hiện revoke khi mạng hoạt
động, không phải guarantee khi mất mạng. Dữ liệu đã giao không thể thu hồi.

### 4.3 Push notification flow (Implemented — Automated Verified M6; chờ Firebase thật)

```mermaid
sequenceDiagram
    autonumber
    participant X as Sự kiện (SOS / Place Alert / Journey)
    participant N as Notification dispatcher (Go)
    participant F as Firebase Cloud Messaging
    participant R as Receiver device (Android)

    X->>N: sự kiện cần thông báo
    N->>N: lọc người nhận theo quyền hiện tại
    N->>F: push — payload không chứa tọa độ
    F->>R: thông báo đến thiết bị
    Note over X,R: ba mốc phân biệt: đã gửi · FCM chấp nhận · người nhận xác nhận
```

FCM chỉ mang **sự kiện**, không mang GPS liên tục. FCM data message có thể dùng
làm tín hiệu "có dữ liệu mới, hãy fetch" — mẫu này không vi phạm ràng buộc nhưng
là quyết định mở (xem §7).

## 5. Security boundaries

Các ranh giới tin cậy và biện pháp tương ứng:

| Ranh giới | Mức tin cậy | Biện pháp |
| --- | --- | --- |
| Android device → Go API | **Không tin cậy** — mọi request từ client đều có thể giả mạo | Authorization per-request từ backend (không dựa UI); validation; idempotency; không tin timestamp client một cách mù quáng (ghi cả hai mốc) |
| Internet → chi router | Bán tin cậy | Không dùng `middleware.RealIP` (spoofing `X-Forwarded-For` — bất biến Implemented); allowlist trusted-proxy là việc của deployment |
| Go API → PostgreSQL | Tin cậy nội bộ | Dev: postgres publish **loopback only** qua network `db-host`; production: database trên internal network, không publish port |
| Development listener → dev-login fixture | Chỉ nên là máy dev | `LISTEN_ADDR` mặc định loopback; non-loopback cần opt-in + CIDR allowlist; route tự kiểm tra `RemoteAddr`, không tin proxy header; Compose publish `127.0.0.1` và `compose-lint` chặn publish ra ngoài |
| Go API → FCM | Dịch vụ bên thứ ba | FCM chỉ nhận payload sự kiện, không chứa tọa độ; kênh một chiều từ dispatcher |
| Device storage | Tin cậy thiết bị | Backup/data-extraction rules loại trừ `sharedpref` + `database` + `file/datastore` (session, installation id, pending-revocation queue, Room location queue; Implemented). Room không được mã hóa thêm ở tầng ứng dụng trong M3: threat model/residual risk ở ADR 0006 §6. |
| Logs | — | Không log token, tọa độ nhạy cảm, credentials (quy tắc chung, cả Go và Android) |

## 6. Technical decisions đã chốt (tham chiếu)

- Modular monorepo — [ADR 0001](../adr/0001-modular-monorepo-foundation.md).
- Authentication (Google Sign-In + opaque sessions) — [ADR 0002](../adr/0002-authentication-google-signin-opaque-sessions.md).
- Android JSON (Moshi) — [ADR 0003](../adr/0003-android-json-moshi.md).
- M1/M2 hardening: xóa tài khoản không giải tán Circle có thành viên, cách ly
  identity dev/Google, audit một sự kiện một dòng trong transaction, session
  lifecycle offline, backup exclusion, installation identity, consent ≠
  tracking — [ADR 0004](../adr/0004-m1-m2-hardening.md).
- Final M1/M2 hardening: listener/allowlist cho development login, hàng đợi
  pending-revocation có giới hạn, deletion serialize với tạo Circle, thông
  báo offline sign-out ở app scope — [ADR 0005](../adr/0005-network-boundary-and-offline-revocation.md).
- M3 Location Engine: atomic idempotent ingestion, consent/Circle/device
  authorization trong transaction, retention 30 ngày, adaptive policy,
  foreground-service lifecycle, Room/WorkManager offline delivery, privacy-first
  consent revocation — [ADR 0006](../adr/0006-m3-location-engine.md).
- M4 location read audience authorization — [ADR 0007](../adr/0007-location-read-audience-authorization.md);
  conditional polling, freshness and map key behavior — [ADR 0008](../adr/0008-m4-polling-confidence-and-map.md).
- Custom migrator (không golang-migrate), advisory lock, transaction per file,
  bookkeeping table `schema_migrations` do migrator sở hữu — Implemented, có
  integration test chạy thủ công qua `make server-test-integration` (không nằm
  trong `make quality-check` của CI).
- Runtime images pin bằng digest; tag và digest được nâng tay cùng nhau (không
  còn Dependabot).
- Toolchain pin qua `mise.toml`/`mise.lock` với drift check.

## 7. Các quyết định kỹ thuật chưa chốt

Những quyết định này **cần được chốt trước khi hiện thực milestone tương ứng**
và nên có ADR riêng khi quyết:

1. **Location history authorization API** — M5-A đã triển khai retention và
   phân trang dựa trên membership/epoch/grant hiện tại; thiết kế và giới hạn
   checkpoint được ghi trong [ADR 0009](../adr/0009-history-authorization-and-deletion.md).
2. ~~**Phương thức authentication**~~ — đã chốt: Google Sign-In + opaque
   session ([ADR 0002](../adr/0002-authentication-google-signin-opaque-sessions.md)).
3. **FCM data message làm tín hiệu fetch** — dùng hay không, và cơ chế debounce.
4. ~~**Idempotency key của Location Point**~~ — đã chốt `(user_id, event_id)`
   với client UUID, server trả `duplicates`; ADR 0006 §1.
5. **Retention mặc định** — history chọn 1–30 ngày và còn chịu giới hạn
   `LOCATION_RETENTION_DAYS`; event phụ thuộc các mẫu chứng cứ. Chính sách riêng
   cho các loại sự kiện khác vẫn mở.
6. **Confidence calibration** — phương pháp nếu tiến tới confidence score.
7. **Production deployment** — target (VPS, cloud, managed Postgres…) chưa quyết;
   ảnh hưởng observability và SLO đo được.
8. **Một-Circle trong MVP** — xác nhận giữ một-Circle hay nới sớm; ảnh hưởng
   schema membership và UX switcher. M3 hiện yêu cầu đúng một Circle active.
9. **Rate limiting SOS/invite** — ngưỡng và cơ chế chống lạm dụng.
10. ~~**Chính sách backup từng file Room**~~ — đã chốt: toàn bộ domain
    `database` bị loại khỏi backup/transfer; Room không mã hóa thêm ở M3 với
    threat model ghi ở ADR 0006 §6.
11. ~~**Pending-revocation retry ngoài app start**~~ — đã chốt: WorkManager
    unique + network constraint (ADR 0006 §7 dùng cùng mô hình cho location
    sync).
12. **Mã hóa Room khi có History/M5** — SQLCipher hoặc payload seal; tiêu chí
    đã ghi trong ADR 0006 §6.

Mỗi quyết định khi chốt cần ADR mới trong [`../adr/`](../adr/) và cập nhật tài
liệu liên quan ở `docs/product/`.
