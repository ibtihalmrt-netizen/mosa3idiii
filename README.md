# مساعدي — Mosa3idi

بداية مشروع Flutter لتطبيق Android باللغة العربية.

## المتطلبات
- Flutter SDK (stable)
- Android Studio أو Android SDK

## تشغيل المشروع
1. أنشئ هيكل Android الأساسي داخل هذا المجلد:
   `flutter create --platforms=android --org com.mosa3idi.app .`
2. نفّذ:
   `flutter pub get`
3. شغّل على هاتف موصول أو محاكي:
   `flutter run`
4. أنشئ APK:
   `flutter build apk --release`

ملف APK الناتج سيكون عادة في:
`build/app/outputs/flutter-apk/app-release.apk`

## ملاحظات
هذه هي النسخة التأسيسية: واجهة عربية، تنقل سفلي، لوحة رئيسية وبطاقات الخدمات. لم تُربط بعد قواعد البيانات أو التنبيهات أو تسجيل الدخول أو خدمات الذكاء الاصطناعي. سنضيفها على مراحل مع الاختبار.
