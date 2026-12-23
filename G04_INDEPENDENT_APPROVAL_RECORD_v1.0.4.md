# G04 Independent Approval Record — v1.0.4

**Decision:** APPROVED  
**Decision time (UTC):** 2026-12-22T15:29:53Z  
**Package:** `Local_Voice_G04_Implementation_and_Recording_Controls_v1.0.4`  
**Baseline:** G04 v1.0.3, SHA-256 `f5a8189dc227a21c6b66e301f860b72ccaaf8ca68feaef30405132f99a18867d`  
**Independent reviewer decision:** Approved for the G04 group gate and downstream G05 start.  
**Self-approval:** false.

## Approval basis

The remaining P23 composition-root ownership defect was corrected directly in the v1.0.4 candidate:

- The concrete `M03M04ShellPreferencesAdapter` and `P23RecordingSettingsBinding` are staged under `integration/P23_G09/src/main/kotlin/com/localvoice/app/integration/` with package `com.localvoice.app.integration`.
- The two invalid P10 patches that placed the adapter in `:feature:shell` and added `:feature:shell -> :core:security-data` were removed.
- The active G03 integration patch registry contains exactly 20 patches (4 P11/M04 and 16 P10/M03).
- All 20 patches were independently applied to the exact immutable G03 v1.0.8 source using `patch --batch --forward --fuzz=0 -p1`; all 20 base and resulting SHA-256 values matched the registry.
- The resulting M03 Gradle dependency remains `:feature:shell -> :core:contracts` only. The P23-owned `:app` composition root is the only layer joining M03 and M04.
- The P01 `INV-05` segment-rollover addendum OD-G04-REC-001 remains present and unchanged: five minutes is the maximum individual storage segment; rollover may occur only within the same active user-initiated recording session; no microphone/session auto-restart is allowed after a terminal stop.

## Executed verification evidence

- P12 Bengali phonetic differential: **44/44 PASS**, plus 6/6 lexical checks and 6/6 Kotlin invariants.
- P13 recording-control logic verification: **17/17 PASS**.
- Combined G04 static/security/JSON/XML/policy/ownership verification: **45/45 PASS**.
- G03 patch application: **20/20 PASS**, zero fuzz; 20/20 base/result SHA-256 matches.
- Current final package SHA-256 is recorded in the external `.sha256` sidecar and the separate approval/G05 authorization record delivered alongside this ZIP.

## Explicit limitations

Android/Gradle build, Kotlin compilation, JVM test execution, Android SDK-dependent tests, Compose/IME runtime tests, Android Lint and physical-device testing were **NOT RUN**. They remain deferred by the project owner until G01–G09 development is complete. The declared test methods/specifications are source declarations, not executed runtime results. This approval is for the G04 source/integration group gate; it is not a final APK, device-validation or release approval.

## Decision

**G04 v1.0.4 is APPROVED. G05 is AUTHORIZED TO START in the required sequential order P14 → P15.** P15 may begin only after P14 is independently approved. G06 is not authorized by this record.
