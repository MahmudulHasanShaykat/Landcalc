# Changed Files (আগের FIXED ZIP-এর তুলনায়)
| ফাইল | পরিবর্তন |
|---|---|
| studio/js/core/store.js | সীমা ১০, atomic মোছা+যোগ, সুরক্ষা, restore চিহ্ন, abort সামলানো |
| studio/js/ui/backup8.js | বিকল্প ও পরিষ্কার বোতামের code সরানো, বার্তা, restore চিহ্ন, নকশা hash যাচাই |
| studio/js/ui/projects.js | ১০টিই সুরক্ষিত হলে বার্তা |
| studio/index.html | সীমা বাছাই ও পরিষ্কার বোতাম সরানো |
| studio/tests/datasafety.test.js | পুরোনো `removable` test-এর জায়গায় `autoVictims` test (নিয়ম বদলেছে) |
| studio/tests/e2e_datasafety.py | ব্যাকআপ অংশ নতুন নিয়মে লেখা; check ৩৭ থেকে ৩৬ (সরানো সুবিধার কারণে) |
| studio/tests/e2e_backup_limit.py | নতুন, ৩২টি check |
| রিপোর্ট .md ও SHA256SUMS | হালনাগাদ |

Geometry, Calibration, Crash Recovery, Undo/Redo ও Layer module-এ কোনো পরিবর্তন নেই। Phase 9 শুরু হয়নি।
