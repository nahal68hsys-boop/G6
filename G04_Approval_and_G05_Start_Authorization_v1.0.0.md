# G04 Approval and G05 Start Authorization

## G04 independent approval

**Decision:** APPROVED  
**Approved package:** `Local_Voice_G04_Implementation_and_Recording_Controls_v1.0.4.zip`  
**Final ZIP SHA-256:** `cf4c875223cb7890b045bedcb7cb26294c64f1781b337c751f865ea9145e6797`  
**SHA-256 sidecar:** `Local_Voice_G04_Implementation_and_Recording_Controls_v1.0.4.zip.sha256`  
**Decision scope:** G04 source and integration group gate.  
**Self-approval:** false.

G04 v1.0.4 is approved after the direct correction of the P23/M03/M04 ownership issue. The concrete `M03M04ShellPreferencesAdapter` and `P23RecordingSettingsBinding` are now staged at the P23/G09 application-composition source root. The invalid feature-shell dependency and feature-owned adapter patches are removed. The active G03 patch registry has 20 patches (4 P11/M04 and 16 P10/M03), independently applied to exact G03 v1.0.8 source using zero fuzz with all base/result SHA-256 values matching.

Executed evidence:

- P12 Bengali phonetic differential: 44/44 PASS; 6/6 lexical and 6/6 Kotlin invariants PASS.
- P13 recording-control logic: 17/17 PASS.
- Combined static/security/JSON/XML/policy/ownership verification: 45/45 PASS.
- G03 integration patch application: 20/20 zero-fuzz PASS; 20/20 base/result hashes PASS.
- Internal `SHA256SUMS`: 122/122 entries verified; all JSON files valid; final ZIP CRC PASS.

**Not executed:** Android/Gradle build, Kotlin compilation, JVM/Android runtime test execution, Compose/IME runtime tests, Android Lint and real-device testing. These remain explicitly deferred by Owner until all nine groups are complete. G04 approval is not APK/release approval.

## G05 authorization

**Decision:** AUTHORIZED TO START  
**Group:** G05  
**Sequence:** P14 → P15  
**Required predecessor group ZIPs:** G01 v1.1.6, G02 v1.0.2 and approved G04 v1.0.4.  
**No parallel execution:** P15 must not start until P14 has been completed, submitted and independently approved.  
**G06:** Not authorized by this record.

### P14 first — M08 + M09

Use the authoritative P14 prompt from the approved 24-Prompt Package v2.2.0:

`P14_M08_M09_Signed_Model_Registry_Catalogue_Verification_Resumable_Download_Manager.md`

P14 owns the complete M08 model registry/distribution and M09 Android model catalogue/download/install manager vertical slice. Its exact approved input gate is P01, P02, P06, P07, P08 and P09. Verify the exact approved source ZIP versions, hashes, contracts and decisions before execution.

Deliver and verify the signed catalogue/manifest, model metadata and licence/attribution registry, immutable artifact identity and hashes, signing/public-key verification arrangement, publishing/release-state/rollback tooling, storage/CDN contributions, Android catalogue verification, resumable Range/ETag/If-Range downloads, atomic install/registration, compatibility tests, tamper tests, local test server and operational evidence. Follow P01's selected hosting/security/region decisions; do not silently substitute hosting or region. Do not include model weights, private signing keys, secrets or executable code payloads. Do not implement Whisper speech inference in P14.

P14's output is submitted for independent review. Do not self-approve it.

### P15 second — M10 + M11

P15 may start only after P14 is independently APPROVED. Use the authoritative P15 prompt:

`P15_M10_M11_Whisper_Runtime_Adapter_Complete_On_Device_Speech_Pipeline.md`

Its exact approved input gate is P05, P06, P07, P08, P09, P13 and P14, plus approved Whisper artifact release records and audio-to-transcription contracts. Use the approved P13 handoff from G04 v1.0.4 and the independently approved P14 installed-artifact contract.

P15 owns only the Whisper runtime adapter and on-device speech/transcription pipeline. It does not take ownership of microphone capture, foreground-service lifecycle or model downloading. Implement offline inference after model installation, model-resolution/health checks, preprocessing, inference lifecycle, cancellation/recovery, segment reconciliation, language handling and transcript handoff under its prompt. Do not bundle unlicensed/private model weights or invent artifact release records.

### Binding G04 policy for G05

Carry forward `OD-G04-REC-001` and `P01_INV-05_Recording_Segment_Rollover_Addendum_v1.0.0.md` from approved G04 v1.0.4:

- Five minutes is the maximum individual persisted audio segment duration.
- Same-session segment rollover is allowed only while the same visible, explicitly user-initiated recording session remains active.
- A terminal stop, silence stop, interruption, permission revocation, user cancel or service/process teardown must never trigger microphone/session auto-restart.
- Keep the existing CTR-02 handoff contract and session/segment identity semantics.

P14/P15 must consume this decision as current Owner-authorized policy and must not reintroduce the conflicting pre-amendment rule.

A model must not become production-active merely because G05 completes. Follow the P14/P15 prompt gates and later P16/P21/P22 release-validation and owner-promotion rules.

### Group delivery and stop boundary

G05 is one sequential execution group and produces one final G05 ZIP after P14 and P15 stage completion. Maintain per-stage evidence and SHA-256 records. The G05 agent must independently verify every required input package/hash and stop only the dependent work if any mandatory approved input is missing or mismatched. Do not begin G06, run P16, or change later-group deliverables under this authorization.
