# G01–G05 Approved Predecessor Bundle — শুরু করার নির্দেশনা

এই ZIP-এ G01 থেকে G05 পর্যন্ত পাঁচটি বাস্তব Group Submission ZIP, তাদের checksum sidecar এবং approval/sequence evidence রাখা হয়েছে। G06 Agent-এর preflight-এর জন্য এটি তৈরি।

## অন্তর্ভুক্ত Group ZIP

- G01 — `Local_Voice_G01_Design_Foundation_v1.1.6.zip`
- G02 — `Local_Voice_G02_Implementation_and_Feasibility_v1.0.2.zip`
- G03 — `Local_Voice_G03_Native_App_Shell_and_Local_Data_v1.0.8.zip`
- G04 — `Local_Voice_G04_Implementation_and_Recording_Controls_v1.0.4.zip`
- G05 — `Local_Voice_G05_Model_Whisper_v1.0.0.zip`

## গুরুত্বপূর্ণ predecessor নিয়ম

G06-এর Original Master Operating Prompt v2.0.3 direct predecessor matrix অনুযায়ী G01, G02, G03 এবং G05-এর approved ZIP সরাসরি বাধ্যতামূলক। G04-ও এই ZIP-এ আছে, কারণ G04 হলো G05-এর আগের বাধ্যতামূলক sequential approval stage; তবে এটি আলাদা direct G06 ZIP predecessor নয়।

G06 Agent-কে অবশ্যই প্রতিটি ZIP-এর checksum ও CRC নিজে আবার যাচাই করতে হবে। শুধু এই bundle-এ থাকা manifest বা approval record দেখেই preflight সম্পন্ন বলা যাবে না।

## ফোল্ডার

- `01_APPROVED_GROUP_SUBMISSIONS/` — পাঁচটি আসল approved Group ZIP ও `.sha256` sidecar
- `02_APPROVAL_AND_SEQUENTIAL_AUTHORITY/` — G01–G05 approval/reference records এবং G06 start authorization
- `03_SUPPORTING_HANDOFF_AND_PROVENANCE/` — G05-এর original approved input handoff kit; এটি predecessor submission নয়
- `PREDECESSOR_BUNDLE_MANIFEST.json` — exact file identities ও predecessor policy
- `SHA256SUMS` — এই bundle-এর সব ফাইলের checksum

## সীমাবদ্ধতা

Android/Gradle/device/NDK/JNI tests Owner-এর নির্দেশ অনুযায়ী G09-পরবর্তী validation-এর জন্য স্থগিত। G05-এর LLM/Whisper catalogue release rows এখনও `STAGING`; বাস্তব model inference, performance benchmark বা production promotion অনুমোদিত নয়।
