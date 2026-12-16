# Family Control 0.6.2 — Build fixes

هذه الحزمة تحتوي على ملفين بديلين لإصلاح إعداد البناء في المستودع الحالي.

## الملفات التي يجب استبدالها في GitHub

1. `FamilyControl/app/build.gradle.kts`
2. `.github/workflows/android-build.yml`

## التعديلات

- رفع `minSdk` من 23 إلى 24 لأن Firebase Authentication 25.x يتطلب API 24.
- تحديث رقم التطبيق إلى `versionCode 8` و`versionName 0.6.2`.
- تثبيت Java target على 17.
- استخدام Gradle 8.11.1 مع JDK 17 وAndroid SDK 35.
- إضافة فحص مسبق لوجود ملفات المشروع وقيم minSdk وversionName.
- بناء APK Debug ورفع artifact حتى عند فشل خطوة البناء (إن كان الملف قد أُنتج).

## طريقة الاستبدال من المتصفح

افتح المستودع:
https://github.com/xdz19880-sys/android-build-1797454311608

لكل ملف:
1. افتح المسار المطابق.
2. اضغط Edit (أيقونة القلم).
3. استبدل المحتوى كاملاً بمحتوى الملف الموجود في هذه الحزمة.
4. اضغط Commit changes.

ابدأ بملف `FamilyControl/app/build.gradle.kts` ثم عدّل Workflow في المسار `.github/workflows/android-build.yml`.

بعد حفظ الملفين افتح تبويب Actions وشغّل `Family Control Android CI` عبر Run workflow أو انتظر التشغيل التلقائي بعد Commit.

ملاحظة: هذه إصلاحات إعدادات بناء معقولة ومبنية على الخطأ الذي ظهر سابقاً، لكنها ليست دليلاً على نجاح البناء. يجب انتظار نتيجة GitHub Actions. لم يتم تغيير منطق التطبيق أو الادعاء بأن ميزات Firebase والربط أصبحت منفذة.
