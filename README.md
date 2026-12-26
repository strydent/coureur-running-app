# COUREUR — Offline-first Running Coach (PWA)

نسخة أولية مجانية قابلة للتجربة على iPhone عبر Safari.

## التشغيل
1. ارفع محتويات المجلد إلى استضافة HTTPS ثابتة (مثل GitHub Pages).
2. افتح رابط الموقع في Safari على iPhone.
3. اختر مشاركة ← إضافة إلى الشاشة الرئيسية.
4. افتح التطبيق واسمح بالوصول إلى الموقع أثناء الاستخدام.

يمكن تشغيل المشروع محلياً عبر أي خادم static يدعم HTTPS. لا يعمل GPS في سياق HTTP غير الآمن (باستثناء localhost).

## ما يتضمنه الإصدار الأول
- تخطيط مسافة ووقت مستهدف ووتيرة.
- تتبع GPS أثناء بقاء الصفحة نشطة.
- فلترة أولية لنقاط GPS الشاذة.
- رسم مسار محلي وتقسيمات كيلومترية.
- إيقاف مؤقت واستئناف وإنهاء وحفظ محلي.
- Service Worker لتخزين ملفات التطبيق والعمل دون إنترنت بعد أول تحميل.
- إعدادات صوت Balanced والموسيقى المسموحة.

## قيود معروفة — يجب عدم تجاهلها
- **هذا PWA وليس تطبيق iOS أصلياً.** لا نضمن استمرار GPS عند قفل الشاشة أو انتقال Safari للخلفية؛ يلزم تطبيق أصلي واختبارات أجهزة لذلك.
- الصوت في هذا النموذج يستخدم `speechSynthesis` المتاح على الجهاز، وهو صوت TTS وليس تسجيلات بشرية أصلية. يلزم تسجيل ممثل صوتي/حزمة صوتية بشرية للمتطلب النهائي.
- لا يمكن التحكم بتوقيت أو مستوى صوت Strava. إعداد Balanced هنا سياسة داخل تطبيقنا فقط؛ مزج الصوت الفعلي يخضع لـ iOS والتطبيقات الأخرى.
- الخريطة في هذا الإصدار رسم للمسار من إحداثيات GPS وليست خريطة شوارع. يمكن إضافة خرائط offline بعد تحديد مزود الترخيص والبيانات.
- حفظ الجلسة يتم عند إنهائها؛ استعادة جلسة نشطة بعد إغلاق قسري ليست مفعلة بعد.
- لا يوجد تصدير Strava أو HealthKit في هذه النسخة.

## هيكل المشروع
- `index.html` واجهة التطبيق
- `styles.css` التصميم
- `app.js` منطق الخطة وGPS والصوت والتخزين
- `sw.js` التخزين المؤقت Offline
- `manifest.webmanifest` إعدادات التثبيت كـ PWA

## الخصوصية
تُخزّن بيانات الجلسات محلياً في المتصفح على الجهاز. لا يرسل هذا النموذج إحداثياتك إلى خادم. حذف بيانات الموقع/المتصفح قد يحذف سجل التمارين.

## Languages
The interface supports English, French and Arabic. On first launch it detects the device language when it is supported; otherwise it defaults to English. Users can change the language at any time using the selector in the top bar. Arabic switches the page to right-to-left layout. The selected language is stored locally on the device.

Voice prompts use the device's speech synthesis voice with a language tag for the selected language. This is still system-generated speech, not the planned professional human voice recordings.
