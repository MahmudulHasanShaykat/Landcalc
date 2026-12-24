# Phase 9: Browser Test (headless Chromium, Linux)
Google Fonts পরীক্ষার Phase 9 অংশে বন্ধ রাখা হয়েছিল, তাই সঙ্গের ফন্ট ব্যবহার হয়েছে।

## Phase 9 (`tests/e2e_export9.py`)
- ছোট প্রকল্প (`PART=small`): ২৮/২৮ পাস।
- ১০০০ ও ৫০০০ বিন্দু (`PART=large`): ১৮/১৮ পাস।
- ৫০০০ বিন্দুর PDF: ১০৩ পৃষ্ঠা, প্রায় ১০–১৩ সেকেন্ড, ২৫.৪ MB; main thread একটানা সর্বোচ্চ প্রায় ০.৬৫ সেকেন্ড আটকে ছিল।

## Phase 1–8 Regression
পাস: e2e, bound, calibration, import, labels, layers, measure, pdf, phase5, phase7, phase8, review, storage, touch, migration, recovery, datasafety, backup_limit, backup_large, large, verify (png, jpg, pdf: ৫০/৫০ করে; png/jpg/pdf http: ৫১/৫১ করে)।
`bench.py` চালানো হয়নি (এটি শুধু পরিমাপ)।

দ্রষ্টব্য: `e2e_labels.py`-র ইংরেজি শব্দের ছাড়ের তালিকায় XLSX, CSV, JSON, GeoJSON, WGS যোগ করা হয়েছে (ফরম্যাট ও মানের নাম)।

## পরীক্ষা হয়নি
আসল Android/iPhone, Safari, Firefox, Windows, আসল প্রিন্টার, Noto Sans Bengali দিয়ে export, আসল মৌজা নকশা।
