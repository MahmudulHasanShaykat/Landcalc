# Phase 9: Export ফরম্যাট যাচাই
| ফরম্যাট | অ্যাপের নিজস্ব যাচাই | বাইরের যাচাই (test-এ) |
|---|---|---|
| PDF | xref অবস্থান ও পৃষ্ঠা সংখ্যা | pypdf: A4, দুই orientation, পৃষ্ঠা সংখ্যা, বাংলা শিরোনাম; পৃষ্ঠা render করে চোখে দেখা |
| প্রিন্ট | ছবি decode | Chromium প্রিন্ট-PDF: A4 landscape, প্রতি ছবিতে এক পৃষ্ঠা |
| PNG/JPG | ধরন, মাপ, কোণার alpha | Pillow: মাপ, ফরম্যাট, স্বচ্ছতা, JPG মান |
| XLSX | ZIP CRC, ঘর ও সংখ্যা | openpyxl; LibreOffice-এ একবার হাতে খোলা |
| CSV | পুনরায় parse, BOM | Python csv: সারি, বাংলা, ফর্মুলা নিরপেক্ষকরণ |
| JSON | `readBundle` দিয়ে পড়া ও তুলনা | অ্যাপে পুনরায় import |
| GeoJSON | বিপরীত রূপান্তরে পিক্সেল মেলানো | Python json: CRS, ring বন্ধ ও ঘড়ির উল্টো দিকে, সীমার ভেতরে |

GeoJSON অ্যাপে import করার ব্যবস্থা নেই (চাওয়া যাচাইটি parse করে করা হয়েছে)। QGIS-এ খোলা হয়নি। Microsoft Excel-এ খোলা হয়নি।
