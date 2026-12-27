HASSAN AI - Flutter starter source

اہم:
یہ ابتدائی قابلِ تعمیر ورژن ہے: Premium chat UI، typed chat، tap-to-talk speech recognition،
Urdu TTS، YouTube/Google web opening، اور Android flashlight command۔
یہ ابھی مکمل AI/LLM سے منسلک نہیں۔ اگلے مرحلے میں محفوظ backend API اور مزید Android
system integrations شامل ہوں گی۔ API key کو Flutter app کے اندر hard-code نہ کریں۔

ضروری سافٹ ویئر:
1) Windows پر Git for Windows، Flutter SDK، Android Studio اور Android SDK نصب کریں۔
2) VS Code میں Flutter اور Dart extensions نصب کریں۔
3) Terminal میں:
   flutter doctor
   flutter create --org com.hassanai --platforms=android,ios hassan_ai
4) اس ZIP کے pubspec.yaml اور lib/main.dart کو نئے پروجیکٹ میں replace کریں۔
5) Android package namespace/applicationId کو com.hassanai.mobile رکھیں، اور
   MainActivity.kt کو اسی package path میں رکھیں۔ اگر flutter create نے MainActivity.kt
   دوسرے package میں بنایا ہے تو اسی package declaration/path کے مطابق فائل رکھیں۔
6) AndroidManifest.permissions.txt میں دی گئی permissions کو
   android/app/src/main/AndroidManifest.xml کے <manifest> حصے میں شامل کریں۔
7) iOS کے لیے Info.plist.additions.txt کی keys ios/Runner/Info.plist کے <dict> میں شامل کریں۔
   iOS build کے لیے Mac اور Xcode درکار ہیں۔
8) Terminal میں:
   flutter pub get
   flutter devices
   flutter run
9) Android APK:
   flutter build apk --release
   APK: build/app/outputs/flutter-apk/app-release.apk

ٹیسٹ کمانڈز:
- YouTube کھولو / open youtube
- Google کھولو / open google
- ٹارچ آن / flashlight on
- ٹارچ بند / flashlight off

Speech recognition ڈیوائس کی زبانوں اور دستیاب speech service پر منحصر ہے۔
Urdu locale ہر فون پر یکساں دستیاب نہیں؛ ضرورت پڑنے پر locale کو installed languages
کی فہرست سے منتخب کرنا ہوگا۔
