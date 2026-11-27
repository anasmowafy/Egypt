# حافظ — طريقة عمل ملف APK

## الطريقة الأسهل (من غير Android Studio) — GitHub
1. اعمل حساب على github.com وانشئ Repository جديد (اسمه hafez).
2. ارفع كل محتوى الفولدر ده (مع فولدر .github).
3. افتح تبويب Actions ← Build APK ← Run workflow.
4. استنى 5 دقايق، افتح التشغيل واسحب ملف hafez-apk من Artifacts.
5. فك الضغط، هتلاقي app-debug.apk، ابعته لموبايلك وثبّته.

## الطريقة التانية — على جهازك
محتاج Node.js و Android Studio، وفي الفولدر:
    npm install
    npx cap add android
    npx capacitor-assets generate --android
    npx cap sync android
    npx cap open android     (ومنه Build ← Build APK)

## ملاحظات
- ده APK تجريبي (debug). للنشر على Google Play محتاج نسخة موقّعة (release).
- الشاشات وتصميم التطبيق في www/index.html، واللوجو في assets/logo.svg.
