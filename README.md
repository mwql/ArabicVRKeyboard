# Arabic Keyboard for Meta Quest 3 and Quest 3S — VR Beta

A standalone Arabic keyboard for Meta Quest 3 and Quest 3S, featuring the Arabic 101 layout, English language switching, built-in key click sounds, and text selection. The beta is intended for Horizon OS and can be sideloaded as an Android IME APK using SideQuest. Compatibility is still being tested.

[Download the beta APK](./ArabicVRKeyboard-Public-Beta.apk)

## Installation (English)

1. Download the APK from this repository.
2. Install it using SideQuest with a developer-enabled Quest and an authorized USB connection.
3. Open **Arabic VR Keyboard Beta** from **Unknown Sources**.
4. Tap **Enable keyboard** and enable Arabic VR Keyboard Beta in Android's input method settings.
5. Return to the app, tap **Select keyboard**, and choose Arabic VR Keyboard Beta.
6. Open a text field and use the language key to switch between Arabic and English.

If Horizon OS does not display the input method settings or picker, users with authorized ADB access can enable and select the keyboard through SideQuest's ADB interface:

```sh
adb shell ime enable com.mwq.arabicvrkeyboard.beta/com.mwq.questkeyboard.feedback.v6.KeyboardService
adb shell ime set com.mwq.arabicvrkeyboard.beta/com.mwq.questkeyboard.feedback.v6.KeyboardService
```

To return to the original Meta keyboard, use the system input method picker or enable and select it through ADB.

## Contact

For feedback and bug reports, email [m@mwq-dev.top](mailto:m@mwq-dev.top).

## Development credit

Created by ChatGPT with direction and feedback from the repository owner.

## Beta status and disclaimer

This is an independent, experimental beta. It is not affiliated with Meta. Compatibility across Quest models and Horizon OS versions has not been verified. Keyboard size, activation, touch behavior and persistence after reboot may vary. The APK is provided as is, without warranties. Installation and use are at your own risk. To the extent permitted by applicable law, the developer accepts no responsibility for damage, data loss, device malfunction or other issues resulting from installation or use.

## العربية

كيبورد عربي لنظارات ميتا كويست 3 وكويست 3S (Meta Quest 3 / Quest 3S)، بتخطيط Arabic 101 ودعم اللغة الإنجليزية وصوت ضغط مفاتيح مدمج. يمكن تثبيت لوحة المفاتيح العربية على Horizon OS باستخدام SideQuest. التوافق ما زال قيد الاختبار.

[تحميل النسخة التجريبية](./ArabicVRKeyboard-Public-Beta.apk)

### طريقة التثبيت

1. حمّل ملف APK من هذا المستودع.
2. ثبّته باستخدام SideQuest بعد تفعيل وضع المطور والموافقة على اتصال USB.
3. افتح تطبيق **Arabic VR Keyboard Beta** من **Unknown Sources**.
4. اضغط **Enable keyboard** وفعّل لوحة المفاتيح في إعدادات الإدخال.
5. ارجع للتطبيق واضغط **Select keyboard** واختر اللوحة.
6. افتح حقل كتابة واستخدم زر اللغة للتبديل بين العربية والإنجليزية.

إذا لم تظهر إعدادات الإدخال أو قائمة الاختيار، يمكن استخدام أوامر ADB المذكورة في التعليمات الإنجليزية أعلاه عبر SideQuest بعد الموافقة على الاتصال.

### التواصل

للملاحظات والإبلاغ عن الأخطاء، راسلنا على [m@mwq-dev.top](mailto:m@mwq-dev.top).

### التطوير

تم إنشاء هذا المشروع بواسطة ChatGPT بتوجيه وملاحظات من صاحب المستودع.

### تنبيه وإخلاء مسؤولية

هذه نسخة تجريبية مستقلة وغير تابعة لشركة Meta. قد لا تعمل كما هو متوقع على جميع أجهزة Quest أو إصدارات Horizon OS. قد يتغير حجم اللوحة أو وضعها الافتراضي بعد إعادة التشغيل. التطبيق مقدم كما هو دون ضمانات. التثبيت والاستخدام على مسؤوليتك الشخصية، ولا يتحمل المطور مسؤولية أي ضرر أو فقدان بيانات أو خلل بالجهاز ناتج عن استخدام التطبيق، في حدود ما يسمح به القانون.



