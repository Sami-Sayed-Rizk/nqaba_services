تشغيل التطبيق على GitHub Pages (PWA)
====================================
1) أنشئ مستودعًا جديدًا على GitHub (مثال: nqaba-dashboard).
2) ارفع محتويات هذا المجلد بالكامل إلى جذر المستودع:
   index.html, manifest.webmanifest, sw.js, icons/
3) من Settings > Pages اختر Source: Deploy from a branch ثم main / root.
4) سيكون الرابط: https://<username>.github.io/nqaba-dashboard/
5) افتح الرابط من الموبايل:
   - Android (Chrome): قائمة ⋮ ثم "تثبيت التطبيق" أو "Add to Home screen".
   - iPhone (Safari): زر المشاركة ثم "إضافة إلى الشاشة الرئيسية".
ملاحظة: PWA تتطلب HTTPS، وGitHub Pages يوفره تلقائيًا.
