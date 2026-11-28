# بناء ونشر تطبيق ثامر بدون ماك (Codemagic)

كل الخطوات هنا تقدر تسويها من **جوالك الآيفون** عن طريق Safari.
Codemagic يبني التطبيق على أجهزته (ماك وأندرويد) ويرفعه للمتاجر.

الملف `codemagic.yaml` فيه 5 عمليات، وكل وحدة تشغلها يدوياً بزر **Start new build**:

| العملية | وش تسوي | متى تحتاجها |
|---|---|---|
| **Firebase → نشر السيرفر** | تنشر القواعد والـ Functions والصفحات القانونية | أول مرة، وبعد أي تعديل في السيرفر |
| **Android → APK للتجربة** | ملف تنزله على أي جوال أندرويد | للتجربة السريعة |
| **Android → توليد مفتاح التوقيع** | ينشئ مفتاح التوقيع حق أندرويد | **مرة وحدة فقط** |
| **Android → Google Play** | يبني ويرفع للاختبار الداخلي في Google Play | لكل نسخة جديدة |
| **iOS → TestFlight** | يبني نسخة الآيفون ويرفعها لـ TestFlight | لكل نسخة جديدة |

> ⚠️ **مهم:** كل التعديلات الجديدة موجودة في الفرع `claude/magical-newton-1k25vc`.
> اختر هذا الفرع عند تشغيل البناء، أو ادمجه في `main` أولاً.

---

## الخطوة 1: التسجيل في Codemagic

1. ادخل [codemagic.io](https://codemagic.io) وسجّل **بحساب GitHub**.
2. **Add application** ← اختر مستودع `THAMER-APP`.
3. نوع المشروع: **Flutter App**. Codemagic يكتشف ملف `codemagic.yaml` تلقائياً.

## الخطوة 2: المتغيرات (المفاتيح)

من صفحة التطبيق في Codemagic ← **Environment variables**.
أضف كل متغير داخل **المجموعة (Group)** المكتوبة، وفعّل **Secure** للمتغيرات السرية.

| المجموعة | المتغير | القيمة | سري؟ |
|---|---|---|---|
| `moyasar` | `MOYASAR_PUBLISHABLE_KEY` | مفتاح ميسّر العام (`pk_test_...` للتجربة، ثم `pk_live_...`) | لا |
| `moyasar` | `APPLE_PAY_MERCHANT_ID` | اختياري، بعد تفعيل Apple Pay | لا |
| `firebase` | `FIREBASE_SERVICE_ACCOUNT` | محتوى ملف JSON (الخطوة 3) | ✅ |
| `firebase` | `MOYASAR_SECRET_KEY` | مفتاح ميسّر السري (`sk_...`) | ✅ |
| `firebase` | `MOYASAR_WEBHOOK_SECRET` | كلمة سر طويلة تختارها (نفسها في لوحة ميسّر) | ✅ |
| `keystore` | `KEYSTORE_PASSWORD` | كلمة سر لمفتاح أندرويد (8 أحرف أو أكثر) | ✅ |
| `google_play` | `GCLOUD_SERVICE_ACCOUNT_CREDENTIALS` | محتوى ملف JSON (الخطوة 6) | ✅ |

> 🔐 **احفظ `KEYSTORE_PASSWORD` في مكان آمن** (مثل كلمات السر في الآيفون). تحتاجه دائماً.

## الخطوة 3: صلاحية نشر Firebase

1. افتح [console.cloud.google.com](https://console.cloud.google.com) ← اختر مشروع `thamer-e0fdd`.
2. **IAM & Admin ← Service Accounts ← Create service account** باسم `codemagic-deploy`.
3. أعطه هذه الأدوار (Roles):
   - Firebase Admin
   - Cloud Functions Admin
   - Cloud Run Admin
   - Secret Manager Admin
   - Cloud Tasks Admin
   - Service Account User
4. افتح الحساب ← **Keys ← Add key ← JSON**، وينزل ملف.
5. من تطبيق **الملفات** افتح الملف، وانسخ النص كامل، والصقه في المتغير `FIREBASE_SERVICE_ACCOUNT`.

بعدها شغّل **Firebase → نشر السيرفر**. ✅

## الخطوة 4: تجربة سريعة على أندرويد (اختياري)

شغّل **Android → APK للتجربة** ← نزّل ملف `app-release.apk` على جوال أندرويد وثبّته.

## الخطوة 5: مفتاح توقيع أندرويد (مرة وحدة)

1. تأكد أنك أضفت `KEYSTORE_PASSWORD` في مجموعة `keystore`.
2. شغّل **Android → توليد مفتاح التوقيع**.
3. من صفحة البناء نزّل الملفين:
   - `thamer-upload.jks`: **المفتاح**. احفظ نسخة في iCloud Drive ولا تشاركه مع أحد.
   - `fingerprints.txt`: فيه بصمتي **SHA1** و **SHA256**.
4. في Codemagic: **Team settings ← Code signing identities ← Android keystores ← Upload**:
   - الملف: `thamer-upload.jks`
   - Reference name: `thamer_upload_key`
   - Keystore password و Key password: نفس `KEYSTORE_PASSWORD`
   - Key alias: `upload`
5. في Firebase Console ← إعدادات المشروع ← تطبيق أندرويد ← **Add fingerprint**: أضف SHA1 و SHA256 من الملف.

## الخطوة 6: Google Play

> ⚠️ **قبل أول رفع:** لازم يتغير اسم الحزمة من `com.example.my_first_app` إلى `com.thamer.thamer`،
> لأن اسم الحزمة **ما يتغير أبداً** بعد أول رفع. أرسل لي App ID حق أندرويد من Firebase وأغيّره لك.

1. في [Play Console](https://play.google.com/console) أنشئ التطبيق.
2. **أول نسخة ترفعها يدوياً** (شرط من Google):
   - شغّل **Android → Google Play** في Codemagic.
   - النشر التلقائي بيفشل في أول مرة، وهذا طبيعي. نزّل ملف `.aab` من صفحة البناء.
   - في Play Console ← **Testing ← Internal testing ← Create release** ← ارفع الملف.
3. **للنشر التلقائي بعدها:**
   - في Google Cloud أنشئ Service account ثاني، ونزّل مفتاح JSON له.
   - في Play Console ← **Users and permissions ← Invite** ← إيميل الـ Service account، وأعطه صلاحية **Release** للتطبيق.
   - الصق ملف JSON في المتغير `GCLOUD_SERVICE_ACCOUNT_CREDENTIALS`.
4. **مهم لتسجيل الدخول بالجوال:**
   - Play Console ← **Setup ← App integrity** ← انسخ **SHA-256** حق مفتاح Google.
   - أضفه في Firebase مثل الخطوة 5.

## الخطوة 7: الآيفون ← TestFlight

1. **Apple Developer** ([developer.apple.com](https://developer.apple.com)) ← **Identifiers ← +** ← App ID:
   - Bundle ID: `com.thamer.thamer`
   - فعّل **Push Notifications**
2. **App Store Connect** ← **Apps ← +** ← أنشئ التطبيق بنفس الـ Bundle ID.
3. **مفتاح API حق Codemagic:**
   - App Store Connect ← **Users and Access ← Integrations ← App Store Connect API ← +**، والصلاحية **App Manager**.
   - نزّل ملف `.p8` (**ينزل مرة وحدة بس، احفظه**)، وسجّل **Issuer ID** و **Key ID**.
   - في Codemagic ← **Team settings ← Integrations ← Developer Portal ← Connect**:
     - الاسم: `Thamer ASC Key` (لازم نفس الاسم بالضبط)
     - ارفع ملف `.p8`، وحط Issuer ID و Key ID.
4. **مفتاح الإشعارات:**
   - developer.apple.com ← **Keys ← +** ← فعّل **Apple Push Notifications service** ← نزّل ملف `.p8`.
   - Firebase Console ← إعدادات المشروع ← **Cloud Messaging** ← تطبيق iOS ← ارفع المفتاح مع Key ID و Team ID.
5. شغّل **iOS → TestFlight**.
6. نزّل تطبيق **TestFlight** على آيفونك، وجرّب ثامر. 🎉

---

## نصائح

- **الدقائق المجانية:** Codemagic يعطي دقائق بناء مجانية كل شهر، وبناء الآيفون يستهلك أكثر. لا تشغّل البناء إلا لما تحتاج.
- **لو فشل بناء:** افتح صفحة البناء، وصوّر الخطوة الحمراء وأرسلها لي.
- **بعد أي تعديل في السيرفر** (القواعد أو الـ Functions): شغّل **Firebase → نشر السيرفر** قبل بناء التطبيق.
