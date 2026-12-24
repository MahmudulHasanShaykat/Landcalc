# BHUMIPRO Land Measurement Studio: Handoff (Phase 8)
## চালানো
ZIP খুলে এই ফোল্ডারে `python3 -m http.server 8000`, তারপর http://localhost:8000/studio/ । `file://` দিয়ে চলবে না। বিল্ড লাগে না। ওয়েবসাইটে বসাতে `studio/` ফোল্ডারটি রাখুন, এবং পুরোনো cache যেন না চলে তা নিশ্চিত করুন।

**হালনাগাদের আগে:** অন্য স্টুডিও ট্যাব বন্ধ করুন; সতর্কতা এলে প্রতিটি প্রকল্প সম্পূর্ণ এক্সপোর্ট করুন।

## Test
- `cd studio && npm test`
- `pip install -r requirements-test.txt && playwright install chromium`, তারপর `cd studio && python3 tests/<নাম>.py` (একটি একটি করে)। `tests/bench.py` শুধু পরিমাপ।

## পড়ার ক্রম
PHASE8, TEST_REPORT, KNOWN_ISSUES, CHANGED_FILES, PHASE9_READINESS। INTEGRATION_REPORT ও FILE_VERSION_AUDIT আগের (Phase 8 শেষ করার পূর্বের) ইতিহাস। `sha256sum -c SHA256SUMS` দিয়ে ফাইল যাচাই।

## নতুন অংশ
`js/core/recovery.js`, `js/core/integrity.js`, `js/ui/safety8.js`; database `bhumipro-studio` v3।
