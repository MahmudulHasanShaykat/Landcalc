# Browser Test Report
Python Playwright, Chromium (headless)। প্রতিটি ফাইল `python3 tests/<ফাইল>.py`।

**মোট ৫৭৫ পাস, ০ ব্যর্থ।**

| Test | পাস | ব্যর্থ |
|---|---|---|
| e2e | 30 | 0 |
| e2e_backup_large | 5 | 0 |
| e2e_backup_limit | 32 | 0 |
| e2e_bound | 13 | 0 |
| e2e_calibration | 18 | 0 |
| e2e_datasafety | 36 | 0 |
| e2e_import | 52 | 0 |
| e2e_labels | 5 | 0 |
| e2e_large | 8 | 0 |
| e2e_layers | 15 | 0 |
| e2e_measure | 13 | 0 |
| e2e_migration | 15 | 0 |
| e2e_pdf | 10 | 0 |
| e2e_phase5 | 22 | 0 |
| e2e_phase7 | 18 | 0 |
| e2e_phase8 | 13 | 0 |
| e2e_recovery | 34 | 0 |
| e2e_review | 8 | 0 |
| e2e_storage | 1 | 0 |
| e2e_touch | 26 | 0 |
| e2e_verify_jpg | 50 | 0 |
| e2e_verify_pdf | 50 | 0 |
| e2e_verify_png | 50 | 0 |
| e2e_verify_png_http | 51 | 0 |

## ১৪টি বাধ্যতামূলক test (e2e_backup_limit, ৩২/৩২)
১ প্রথম ব্যাকআপ · ২ দশটি · ৩ ১১তম ও ৩৬তমের পরও ১০ · ৪ সবচেয়ে পুরোনোটি মোছে · ৫ manual অক্ষত · ৬ recovery snapshot অক্ষত · ৭ restored অক্ষত · ৮ checksum · ৯ transaction ব্যর্থতা · ১০ দুই ট্যাব থেকে ২৪টি একসঙ্গে · ১১ reload · ১২ পুরোনো প্রকল্প migration · ১৩ cleanup ব্যর্থতায় ক্ষতি নেই · ১৪ restore-এর পর geometry ও পরিমাপ অক্ষত। সবগুলো পাস।

## চলার পথে যা ব্যর্থ হয়েছিল
- `e2e_backup_limit`: বাতিল transaction থেকে page error। app code ঠিক করা হয়েছে।
- `e2e_phase8` "corrupted backup marked, no restore button": আমার নতুন সারি-লেবেলে "পুনরুদ্ধার" শব্দ থাকায় test সেটিকে বোতাম ধরে। লেবেল বদলানো হয়েছে; পুরোনো test অপরিবর্তিত।
- `e2e_verify_png`: একবার সময়সীমায় ব্যাচ কেটে যাওয়ায় অসম্পূর্ণ ছিল; আলাদা করে পুরো চালিয়ে ৫০/৫০।

Log-এর Google Fonts 403 নেটওয়ার্ক বন্ধ থাকার কারণে।
