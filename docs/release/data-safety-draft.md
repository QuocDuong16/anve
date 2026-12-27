# AnVề — Data Safety working draft

Status: **Prepared for owner review, not submitted or approved.** Reviewed
2026-11-13 for profile photos/addressed invitations on the current branch;
M8-C inventory and provider decisions still require the final configured build.
This inventory covers AnVề flows and the resolved Android SDK graph. It is
not a published privacy policy or a replacement for observing the final
configured app, deployment, SDK behavior and provider retention settings.

The [review baseline](../../packages/privacy/android-release-baseline.json)
records the exact resolved coordinates, merged permission/component fields and
source policy digests. Its initial graph has 207 modules, including platforms
and support libraries; this count does not mean 207 independent collectors.
It is not an SBOM or proof that every resolved component survives shrinking.

## Form interpretation and working answers

Google's [Data Safety guidance](https://support.google.com/googleplay/android-developer/answer/10787469)
includes off-device SDK transfers and pseudonymous data. Do not answer “no
collection” because the app has no advertising feature. Sharing exemptions
for service providers and deliberate user transfers depend on the actual
relationship and flow; owner review must decide them. Treat the rows below
as candidate classifications, not an automatically importable form.

Working answers: data is collected; account identity supports account management;
location and event data support app functionality. Location sharing and push
setup are optional feature choices, while account access is required for the
family features. The source enforces HTTPS for release configuration, but
“all data encrypted in transit” still requires final ingress/provider checks.
AnVề is not end-to-end encrypted: its server can process location data.
Account/history deletion exist in-app and static HTML5 handlers for `/privacy`
and `/delete-account` exist on `apps/server`; public HTTPS publication at the
intended domain is **pending deployment and external verification**.

## First-party data inventory

“Backend” below means the owner-operated AnVề API and database. Actual host,
region, subprocessors, backups and log retention must be supplied by the owner.

| Data and candidate Play category | Transfer, purpose and recipient | Control, retention and unresolved decisions |
| --- | --- | --- |
| Email, display name, Google subject and AnVề user ID — personal info/name/email/user IDs | Google ID token to backend for verification; backend stores the account profile. Circle members receive display name, user ID, role and join time; the member DTO does not contain email. Account management/functionality. | Sign-in is deliberate. Delete account removes the account and dependent operational rows. Audit records survive; do not promise immediate deletion of every identifier everywhere. |
| Selected profile photo — photos, associated user ID | System single-image picker; explicit Save sends normalized pixels to the AnVề backend. Current Circle members/self can fetch the current photo through authenticated API. Google avatar URLs are not fetched. | Optional. No broad media permission, camera capture or disk image cache. Client crop/resize and server re-encoding remove metadata; replace/remove/account deletion clear current DB bytes. Revision tombstone remains after removal. Backup/WAL/previously viewed copies are separate retention decisions. |
| Per-installation ID, device name/platform/app version, session use times and FCM token — device or other IDs, diagnostics/app activity where applicable | Installation registration and account/device security; token to backend and Google/Firebase for notification delivery. Access/refresh credentials are security material, never analytics identifiers or report fields. | App installation ID is not a hardware ID. Sessions are revocable; backend deletion does not prove deletion of SDK installation identifiers or provider logs. |
| Latitude/longitude, accuracy, time, optional altitude/speed/bearing, source and mock marker — precise and approximate location, associated activity | Explicitly started acquisition uploads to backend; authorized viewers receive permitted current/history samples. This is persisted data, not ephemeral processing. | Consent, OS permissions, membership and explicit audience grants apply. Local unsent queue: up to 5,000 points/7 days. Server location retention defaults to 30 days; owner setting and server ceiling bound actual retention. OFF purges unsent points; already delivered data cannot be recalled. |
| Saved Place coordinates/labels, monitoring choices and place events — location, other user content/app activity | Backend stores Places and explicit access/monitoring/recipient selections; event reads and dispatch recheck authorization. | Saved Places need explicit deletion; do not apply the point-history retention window to every Place definition. Events depend on retained evidence. |
| Journey destination label/coordinates, duration, lifecycle times, selected audience, optional arrival estimate and update-health metadata — location and other user content/app activity | Backend stores the manually started journey; selected recipients require the original current location grants. Optional per-trip automation consumes existing authorized points and does not start capture. Arrival is manual or explicitly labeled AUTOMATIC/estimated; neither proves safety. Missing updates can notify the owner and selected authorized viewers; FCM adds only an opaque episode counter. | Automation defaults OFF. Derived times/episode share the journey's maximum seven-day read window and shorter owner/server limits. History deletion/retention changes purge owner journey content. Minimal retired-ID fences remain until account deletion. Engineering thresholds still need field evidence. |
| SOS event IDs/times, recipient selections, acknowledgements and notification status — app activity/other user content | Backend and explicitly selected recipients; provider payload is opaque event ID plus kind and routing token. | SOS does not attach coordinates or start GPS. Active expiry is seven days; visibility limit is 30 days, with bounded asynchronous cleanup and retired-ID fences. Provider acceptance is distinct from receipt/acknowledgement. |
| Circle membership, roles, invite state and consent/audience changes — user IDs/app interactions | Backend for membership, access management and audit; recipient IDs identify deliberate sharing choices. | Joining a Circle does not enable location sharing. Grant revocation and leave/rejoin do not restore an old selection. Owner must classify user-directed transfers and any applicable sharing exemption. |
| Invitation code/link and preview — user-directed app interaction/capability | Owner explicitly shares through Android's chooser. Recipient authenticates and POSTs the code for a minimal name/ID/expiry preview before explicit redemption. Codes are not API URL parameters or diagnostic fields. | Pending links remain in process memory for at most 15 minutes, bind to the first authenticated account and clear on account changes. No saved-instance-state or backup copy is made. A custom scheme is not a verified HTTPS App Link. |
| Email-addressed invitation binding and private inbox — personal info/email, user IDs/app interactions | Sender enters email for a single-use invite. Backend stores a normalized email digest, resolves a currently registered recipient internally and queues an opaque FCM signal. Response exposes no account, device, acceptance or private-hide result. Recipient inbox/detail/preview/redeem require matching current email; hide is receiver-private. | Optional; link/code mode remains available. Digest is pseudonymous personal data. Content is retired in bounded batches 7 days after expiry; minimal UUID/input-hash fences until owner account deletion. Per-target notification budget retains current/prior UTC day and is cleaned in batches. No SMTP email is sent; future matching accounts can read live inbox entries, without promised retroactive FCM. Provider/backup handling remains open. |
| Coordinate-free diagnostic report — diagnostics/app performance and app activity | Generated locally; preview then Android sharesheet to the user's chosen app. No automatic report upload endpoint. | Fixed allowlist excludes coordinates, account/device/event IDs, tokens and raw exceptions. Counts/relative ages can still describe activity. A sharesheet launch does not prove recipient delivery. |
| Operational/audit records — user IDs/app activity/diagnostics as applicable | Backend audit and existing business logs; new HTTP completion metrics use bounded route/method/status data without caller IDs or bodies. | Audit deliberately retains actor UUIDs after account deletion. Collector/log/database backup access, retention, restore deletion handling and justification are owner decisions still open. HTTP metrics are not a comprehensive log audit. |

Source evidence: [API models](../../apps/android/app/src/main/java/com/anve/app/data/api/ApiModels.kt),
[journey models](../../apps/android/app/src/main/java/com/anve/app/data/api/JourneyModels.kt),
[privacy requirements](../product/privacy-and-safety.md), ADRs 0006–0012 and
ADR 0017, the [profile/email record](../implementation/profile-and-email-invitations.md), and
the [focused boundary review](../security/m8c-boundary-review.md).

## SDK review notes

| Resolved SDK family | Source invocation/configuration | Disclosure and validation work |
| --- | --- | --- |
| Credential Manager 1.6.0, Google ID 1.2.1 and transitive Google auth/FIDO/identity libraries | `GoogleCredentialSource` obtains a Google ID token; AnVề verifies it on its own backend. The dependency graph also contains auth API phone/blockstore modules; presence alone does not prove these APIs are invoked. | Verify actual OAuth consent/data handling and installed-app signing-certificate restrictions. Do not infer SMS/contact collection from a module name, or assume all Google SDKs follow the core-library disclosure. |
| Maps Compose 10.1.0 / Maps SDK 20.1.0 | Map rendering and camera controls use Google Maps. Authorized member markers and viewport selection can be sensitive even when the viewer is not sharing their own location. | [Maps guidance](https://developers.google.com/maps/documentation/android-sdk/play-data-disclosure) describes request/device metadata, SDK crash metrics, IP address, a pseudonymous Maps identifier and configuration-dependent camera interactions. Reconcile location-associated requests, purpose/category, provider terms and retention with the exact SDK/runtime; do not promise that Google only receives tile images. |
| Play services location 21.4.0 | Fused provider behind AnVề's consent/permission/start gates. | Review the location service's own provider disclosures and configured device behavior. The [core Play services page](https://developers.google.com/android/guides/play-data-disclosure) covers base/basement/tasks, not every Google SDK. Provider-specific behavior remains an external evidence item. |
| Firebase Messaging 26.0.3, Firebase Analytics 24.0.0, Installations 20.0.1 and measurement/transport support | Manifest `firebase_messaging_auto_init_enabled` and `firebase_analytics_collection_enabled` are `false`; `AD_ID` and `ACCESS_ADSERVICES_*` permissions are stripped (`tools:node="remove"`) and `google_analytics_adid_collection_enabled` is `false`. When explicit `ANVE_FIREBASE_*` build inputs are present, `FirebaseSetup.initialize` initializes `FirebaseApp` and enables `FirebaseAnalytics`, and `AnalyticsTracker` logs non-identifying UI navigation events (`home_tab_viewed`) without coordinates, custom place names, emails, or account IDs; an authenticated owner's notification-setup path schedules FCM token registration. | [Firebase guidance](https://firebase.google.com/docs/android/play-data-disclosure) includes FID, Firebase user-agent handling via Installations, app-instance/analytics interaction events, and messaging app-version data. Reconcile Google Analytics / Firebase Data Safety categories (app activity, app info/performance, device/app-instance IDs) and retention settings in Firebase/GA4 console before Play submission. |
| Play In-App Updates 2.1.0 (`app-update`, `app-update-ktx`, `core-common` 2.0.3) | `PlayAppUpdateGateway` queries `AppUpdateManager` on resume to detect a newer Google Play release and presents a blocking update dialog; no new permissions are added and `PlayCoreDialogWrapperActivity` remains non-exported. | Review Play Core's update-availability metadata and Store IPC behavior on real Play-installed builds; fails open when offline or Play Services is unavailable. |
| WorkManager, Room, DataStore, Compose, Retrofit/OkHttp/Moshi and other support modules | Background work, local state/rendering and AnVề API calls; `ApiFactory` installs no HTTP body logger. | They are not blanket “no data” exemptions. App-defined use is reflected above. SDK boot/wake/job components do not authorize starting hidden location acquisition. Review every changed resolved coordinate. |

Provider guidance generally describes current SDKs; it is not evidence that
the pinned versions or a restricted real key were exercised. No real provider
traffic was captured in this phase.

## Owner decisions before submission

| Required decision/evidence | Current status |
| --- | --- |
| Public privacy-policy URL, operator identity/contact, hosting regions and subprocessors | Owner Nguyễn Võ Quốc Dương (NianD), email nvqduong.dev@gmail.com and intended anve.niand.id.vn supplied; content drafted in M8-D. Public URL/hosting/region/subprocessor verification remains pending; see [handoff](m8d-owner-handoff.md). |
| Public account-deletion request resource, identity verification and support handling | Required alongside in-app deletion under [Google's deletion guidance](https://support.google.com/googleplay/android-developer/answer/13327111). In-app Circle-owner refusal must have an understandable resolution; test the actual web request and completion path. |
| Final categories/purposes, required/optional answers and sharing exceptions | Review every first-party and SDK row; no form has been submitted. |
| Audit/fence/log/backup retention, legal justification, restore procedures and SDK identity deletion | Open. Existing cascade tests do not establish provider or backup erasure. |
| Target audience/age groups, Families applicability, distribution countries and safety claims | Owner decision; “family app” alone does not establish a child-directed Play classification or policy eligibility. |
| Real HTTPS deployment, OAuth/Maps/FCM, app-signing restrictions, permission video and physical devices | Pending; follow [permission drafts](permission-declarations.md), M7 validation and the release procedure. |

Retain this draft with the exact source/AAB record. Refresh it whenever SDKs,
permissions, data paths, provider configuration or the release window changes.
