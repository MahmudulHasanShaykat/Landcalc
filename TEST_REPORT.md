# Test Report (Data Safety সংশোধন)

| পরীক্ষা | আগে (মূল ZIP) | পরে |
|---|---|---|
| Unit | ৭৬ পাস | ৯১ পাস, ০ ব্যর্থ |
| Browser (Chromium) | ৫০৭ পাস | ৫৪৪ পাস (৫০৭ + নতুন ৩৭), ০ ব্যর্থ |

## নতুন test
- `tests/datasafety.test.js`: C1-এর ধাপ, পুরোনো অবস্থা, ভাঙা reference, স্তর, ইতিহাস, বিন্দু, ক্যালিব্রেশন, অপাঠ্য তথ্য, নকশা Undo, ব্যাকআপ পরিষ্কার; এবং ৬০০ × ১২০ ধাপের এলোমেলো সম্পাদনা।
- `tests/e2e_datasafety.py`: বোতাম দিয়ে C1, নকশা সরানো, ভাঙা প্রকল্প, সেভ ব্যর্থতা, ব্যাকআপ, লুকানো স্তর (M1)।

## কাজের মাঝে যা ব্যর্থ হয়েছিল
- `e2e_import.py` ও `e2e_pdf.py`: নকশা বদলানোর নতুন নিশ্চিতকরণে সাড়া দিত না। শুধু "হ্যাঁ" বলার handler যোগ হয়েছে; assertion বদলায়নি। কোনো test বাদ দেওয়া হয়নি।
- `e2e_import.py` অনিয়মিতভাবে ব্যর্থ হচ্ছিল: ব্যাকআপের আসল বাগ (BUG_FIX_REPORT দেখুন)। ঠিক করার পর টানা ১২ বার পাস।
- একটি রান মাঝপথে server বন্ধ হওয়ায় থেমেছিল; আবার চালিয়ে পাস।

## সীমা
- স্বাধীন দ্বিতীয় পর্যালোচনা শুরু করা হয়েছিল, ব্যবহার-সীমার কারণে হয়নি।
- আসল Android/iPhone, Safari, Firefox বা বাস্তব মৌজা নকশায় **পরীক্ষা হয়নি**।
- টেস্ট পরিবেশে Google Fonts বন্ধ ছিল।

---

# আগের রিপোর্ট (ইতিহাস হিসেবে রাখা)

# টেস্ট রিপোর্ট: Phase 8 (২৩ ডিসেম্বর ২০২৬)
পরিবেশ: Node 22.24.0, Python 3.12.3, Playwright 1.63.0 headless Chromium, Linux।

| পরীক্ষা | পাস | ব্যর্থ |
|---|---|---|
| ইউনিট (npm test; ৫টি নতুন) | 76 | 0 |
| e2e_migration (নতুন) | 15 | 0 |
| e2e_recovery (নতুন; localhost ও সাধারণ HTTP) | 34 | 0 |
| e2e_backup_large (নতুন) | 5 | 0 |
| e2e_labels (নতুন) | 5 | 0 |
| e2e / bound / calibration | 30 / 13 / 18 | 0 |
| e2e_import / large / layers / measure | 52 / 8 / 15 / 13 | 0 |
| e2e_pdf / phase5 / phase7 / phase8 | 10 / 22 / 18 / 13 | 0 |
| e2e_review / storage / touch | 8 / 1 / 26 | 0 |
| e2e_verify png / jpg / pdf / png http | 50 / 50 / 50 / 51 | 0 |
| ব্রাউজার মোট | 507 | 0 |

অতিরিক্ত একবারের পরীক্ষা: অপরিবর্তিত পুরোনো অ্যাপ দিয়ে তৈরি আসল v2 ডাটাবেস নতুন code-এ হালনাগাদ; রেকর্ড হুবহু একই।

## পথে যা ব্যর্থ হয়েছিল
- e2e_phase5 "quota warning": দ্বন্দ্বে পড়া ট্যাব বন্ধ হলে এখন recovery dialog আসে, যা পরের ধাপ আটকাচ্ছিল। এটি উদ্দিষ্ট নতুন আচরণ; test হালনাগাদ করে dialog-টিও যাচাই করা হয়েছে। script ব্যর্থ হলেও exit code 0 দেয়, তাই ফল PASS/FAIL লাইন গুনে দেখুন।
- ব্যর্থ migration-এ একটি uncaught error উঠত; upgrade এখন নিজে abort করে।
- e2e_labels প্রথমে স্তরের স্টাইল-নিয়ন্ত্রণের ইংরেজি নাম ও AM/PM ধরেছিল; ঠিক করা হয়েছে।

## পুরনো test-এ বদল
e2e_large, e2e_phase5, e2e_verify-এ 'Import হয়নি' → 'ইমপোর্ট হয়নি'; e2e_phase5-এ ওপরের recovery যাচাই।

## বাদ গেছে / হয়নি
আসল Android ও iPhone, Safari, Firefox, বাস্তব মৌজা নকশা, সত্যিকারের ডিস্ক পূর্ণ (নকল error দিয়ে পরীক্ষা), বিদ্যুৎ চলে যাওয়া, বড় v2 ডাটাবেসের migration, পুরোনো ট্যাব খোলা রেখে migration, পুরনো Phase-এর unit test পুনরায় চালানো।

---
## আগের রিপোর্ট (Integration যাচাই)
# টেস্ট রিপোর্ট: Integration যাচাই (২৩ ডিসেম্বর ২০২৬)
পরিবেশ: Node 22.24.0, Python 3.12.3, Playwright 1.63.0 (headless Chromium), Pillow 13.0.0, reportlab 5.0.1, psutil 7.2.2। Phase 8 `studio/`-এর কপিতে চালানো।

| পরীক্ষা | পাস | ব্যর্থ |
|---|---|---|
| ইউনিট (npm test) | ৭১ | ০ |
| e2e | ৩০ | ০ |
| e2e_bound | ১৩ | ০ |
| e2e_calibration | ১৮ | ০ |
| e2e_import | ৫২ | ০ |
| e2e_large (৯৭.৯ MiB) | ৮ | ০ |
| e2e_layers | ১৫ | ০ |
| e2e_measure (১০০০/৫০০০ বিন্দু) | ১৩ | ০ |
| e2e_pdf | ১০ | ০ |
| e2e_phase5 (দুই ট্যাব, migration) | ২১ | ০ |
| e2e_phase7 | ১৮ | ০ |
| e2e_phase8 | ১৩ | ০ |
| e2e_review | ৮ | ০ |
| e2e_storage | ১ | ০ |
| e2e_touch | ২৬ | ০ |
| e2e_verify png / jpg / pdf / png http | ৫০ / ৫০ / ৫০ / ৫১ | ০ |
| ব্রাউজার মোট | ৪৪৭ | ০ |

চলার পথে: প্রথম দফায় কয়েকটি টেস্ট একসঙ্গে চালাতে গিয়ে সময়সীমায় কেটে যায়; সেগুলো আলাদা করে পুরো চালিয়ে ওপরের ফল।

## ৯৭.৯ MiB PNG (একবারের মাপ, সব browser process মিলিয়ে peak)
| ধাপ | সময় | peak |
|---|---|---|
| import ও auto-save | ১.৪ s | ৫৫৩ MiB |
| reload | ১.০ s | ৮৯০ MiB |
| complete export / import | ৬.৯ / ৭.৮ s | ১৭৯৮ / ২২৭৫ MiB |
| light export / import | ৩.০ / ১.৪ s | ৮৮৪ / ১২৭৭ MiB |

আগের রিপোর্টে complete import ২৭৭৫–২৯০২ MiB ছিল। কোড বদলায়নি, তাই পার্থক্যকে উন্নতি ধরবেন না।

## পুরনো ইউনিট টেস্ট বর্তমান কোডে (পাস/ব্যর্থ)
phase1 23/3, phase2 28/3, phase3 32/4, pre-phase4 38/3, pre-phase4-fixed 45/3, phase4 49/3, phase4-final 58/3, phase5 60/3, phase5(1) 62/3, phase6 67/2, phase7 71/0। ব্যর্থতার কারণ INTEGRATION_REPORT.md-এ।

## চালানো হয়নি
Crash Recovery (ফিচার নেই); বড় প্রকল্পের backup/restore, IndexedDB save ও undo/redo benchmark; আসল Android ও iPhone Safari; Firefox; বাস্তব মৌজা নকশা ও মাঠের নির্ভুলতা।

আগের ইতিহাস: `studio/TEST_REPORT.md`।
