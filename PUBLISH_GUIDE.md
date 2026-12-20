# دليل استخراج ملف APK الرسمي ونشر تطبيق «أسرة البطاركة»

هذا المشروع جاهز تماماً للتحويل إلى **تطبيق أندرويد رسمي (APK / AAB)** بطريقتين مجانيتين 100%:

---

## الطريقة الأولى (الأسهل والأقوى — تلقائياً من GitHub Actions مجاناً)

تمت إضافة Workflow تلقائي في `.github/workflows/build-apk.yml` يقوم ببناء ملف **APK رسمي أصلي (Capacitor Android)** كامل بالأيقونة وأذونات الكاميرا لمسح QR Code، بدون شريط متصفح نهائياً!

### كيفية تحميل ملف الـ APK:
1. بعد دمج التحديث على فرع `main`، افتح صفحة المشروع على GitHub:
   `https://github.com/kerochristy2-collab/thanawy-banin`
2. اضغط على تبويب **Releases** (أو **Actions** ← `Build Android APK`).
3. ستجد ملف **`thanawy-banin-patriarchs.apk`** جاهزاً للتحميل المباشر على أي موبايل أندرويد.
4. أرسل الملف على جروب الواتساب للخدام والمخدومين، وأي شخص يضغط عليه سيُثبّت التطبيق مباشرة على موبايله.

> **ملاحظة:** كل مرة تقوم فيها بتحديث `index.html` على `main`، يقوم GitHub تلقائياً ببناء نسخة APK محدثة ونشرها في Releases مجاناً!

---

## الطريقة الثانية (باستخدام PWABuilder — لإنشاء APK و AAB لجوجل بلاي)

1. افتح موقع [PWABuilder.com](https://www.pwabuilder.com).
2. ضع رابط الموقع المباشر:
   `https://kerochristy2-collab.github.io/thanawy-banin/index.html`
3. اضغط **Start** ثم **Package For Stores** ← اختر **Android**.
4. سيعطيك ملف مضغوط يحتوي على:
   - ملف **`.apk`** للتثبيت المباشر على الموبايل.
   - ملف **`.aab`** للرفع على **Google Play Console**.
   - ملف `assetlinks.json` (لإخفاء شريط المتصفح لو استخدمت TWA).

---

## متطلبات النشر على Google Play (اختياري لاحقاً)
- حساب مطور Google Play (رسوم مرة واحدة مدى الحياة \$25).
- رابط سياسة الخصوصية جاهز بالفعل في المشروع:
  `https://kerochristy2-collab.github.io/thanawy-banin/privacy-policy.html`
- لتوقيع نسخة Release رسمية من GitHub Actions، يمكنك إضافة الـ Secrets التالية في إعدادات الريبو (`Settings -> Secrets and variables -> Actions`):
  - `ANDROID_KEYSTORE_BASE64`
  - `ANDROID_KEYSTORE_PASSWORD`
  - `ANDROID_KEY_ALIAS`
  - `ANDROID_KEY_PASSWORD`
