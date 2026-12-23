# G06 Start Authorization — v1.0.0

<badge>AUTHORIZED_TO_START</badge>

**Group:** G06 — P16 -> P17  
**Authorization date:** 2026-12-22  
**Approved current G05 predecessor:** `Local_Voice_G05_Model_Whisper_v1.0.0.zip`  
**G05 version:** 1.0.0  
**G05 SHA-256:** `4d5e866d0fc6dc3e91e2a19074bcb0d195f85cd186eb725f8869ee1da3dce8ab`  
**G05 approval record:** `G05_FINAL_APPROVAL_RECORD_v1.0.0.md`  
**G05 approval:** `APPROVED`  
**G06 implementation has not been started by this reviewer:** `true`

## 1. Group-level predecessor preflight

The original Master Operating Prompt v2.0.3 requires G06 direct predecessor ZIPs exactly G01, G02, G03 and G05, with the global sequential order G01 -> G02 -> G03 -> G04 -> G05 -> G06. The approved G04 v1.0.4 gate is also confirmed in the sequence before G05. G04 is not an additional direct G06 ZIP predecessor in the original matrix.

| Required direct predecessor | Exact approved package | SHA-256 | Evidence |
|---|---|---|---|
| G01 | `Local_Voice_G01_Design_Foundation_v1.1.6.zip` | `df507c3058a2e7551f92c58110cf756585329391177222d9dce18ca1bd9c7da5` | G01 Independent Approval Record v1.0.0 in G05 source kit |
| G02 | `Local_Voice_G02_Implementation_and_Feasibility_v1.0.2.zip` | `6aba7270ed7daa21f09682d56b1b89053dbe13d4c16e5ab25b8bcf7c8768d23a` | G02 Approved Baseline Reference and preflight hash/CRC verification |
| G03 | `Local_Voice_G03_Native_App_Shell_and_Local_Data_v1.0.8.zip` | `5a97cbd0e75428d94e895d60777f19d56149e89c2297078ca4cf774e0cb132dc` | G03 Independent Approval Record v1.0.0 in G05 source kit |
| G05 | `Local_Voice_G05_Model_Whisper_v1.0.0.zip` | `4d5e866d0fc6dc3e91e2a19074bcb0d195f85cd186eb725f8869ee1da3dce8ab` | G05 Final Independent Reviewer Approval Record v1.0.0 |

Sequential predecessor G04: `Local_Voice_G04_Implementation_and_Recording_Controls_v1.0.4.zip`, SHA-256 `cf4c875223cb7890b045bedcb7cb26294c64f1781b337c751f865ea9145e6797`, independently `APPROVED` before G05.

G06 agent must still independently recalculate the bytes and ZIP CRC for every supplied predecessor at its own preflight. This authorization does not replace G06-side hash verification.

## 2. Authorized G06 execution sequence

**P16 first — M13 Configurable Local LLM Runtime, Slot Registry & Single-Model Memory Lifecycle.** Start only after exact preflight of P06/P07 (G01), P08/P09 (G02), P11 (G03), P14 (G05) and the approved runtime/design identity. Implement the single primary Release 1 runtime `llama.cpp v1.2.0` (MIT), pinned by P01 D06/TD-11 to commit `7b923e60af99239b876f33c192b736623ab573cf`. Preserve exactly three slots `ai_quick`, `ai_balanced`, `ai_advanced`, user selection and unload-before-load; **only one local LLM may be resident in RAM**. Downloaded local models must not require API keys. Model payloads are data/weights only; runtime binaries ship in the signed application, never through the CDN.

**P17 second — M14 BYOK Cloud Providers, Local/LAN Endpoints & Secure API Key Handling.** Start only after P16 is complete and passes its internal review gate, then execute P17 using the approved P06/P07/P08/P11 inputs and execution-date primary provider documentation. Verify current provider endpoint/auth/request formats, region-specific hosts, streaming/errors, HTTPS and key redaction; never put real keys or credentials in source, test fixtures or logs. Follow the P17 exact prompt and existing provider decisions.

G06 produces one final cumulative G06 Agent Submission ZIP containing P16 and P17 source/evidence. This authorization does not authorize G07.

## 3. P16 artifact and benchmark limitation

P14 v1.0.3 currently carries exact LLM catalogue identities and licence metadata, but its catalogue release rows are still `STAGING`, not `ACTIVE`. Current slot mappings remain the P01 owner-approved defaults:

- `ai_quick` -> `llm_quick_qwen25_05b_v1`
- `ai_balanced` -> `llm_balanced_qwen25_15b_v1`
- `ai_advanced` -> `llm_advanced_gemma2_2b_v1`

P16 is authorized to implement its runtime boundary, strict template/config validation, slot lifecycle, mock/fake tests, installation auto-connection interfaces and fail-closed error paths. **Actual model loading/inference, hardware compatibility claims, memory/tok/speed/cancellation benchmarks and production-active promotion are BLOCKED/NOT RUN** until P14 signed release records are ACTIVE with exact artifact payloads and P09/P16/P21 validation evidence exists. P16 must not invent or fabricate weights, release records, benchmark numbers or approval status. The P09 physical hardware tests were not run in G02 and remain unverified.

P01 D06 is locked to the single `llama.cpp v1.2.0` runtime. Do not substitute a different runtime or add a second engine as fallback.

## 4. Approval and stop boundary

- G06: `AUTHORIZED_TO_START`.
- P16: may start after its mandatory input SHA/CRC and approval-state preflight.
- P17: internal successor only after P16 completion/review.
- G07: `NOT_AUTHORIZED`.
- No model promotion, release signing, live API credential use, Play submission or production deployment is authorized by this record.
