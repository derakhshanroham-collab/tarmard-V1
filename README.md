# تارمرد 🕸️ — بازی موبایلی (Capacitor + PWA)

بازی نوسان بین برج‌ها. کل بازی یک فایل است: `www/index.html`.
این پروژه همان فایل را به اپ اندروید/iOS (با Capacitor) و نسخه‌ی وب نصب‌شدنی (PWA) تبدیل می‌کند.

## ساختار

```
www/                    ← خود بازی (index.html) + PWA (manifest, sw.js, icons)
assets/                 ← آیکون و اسپلش برای ساخت خودکار آیکون اپ
capacitor.config.json   ← تنظیمات اپ (appId: com.tarmard.game)
.github/workflows/
  android.yml           ← ساخت خودکار APK با GitHub Actions
  pages.yml             ← انتشار نسخه‌ی وب روی GitHub Pages
```

## ۱) ساخت APK بدون نصب هیچ چیز (ساده‌ترین راه)

1. یک ریپوی جدید در GitHub بساز و همه‌ی فایل‌های این پوشه را در شاخه‌ی `main` آپلود/پوش کن.
2. به تب **Actions** برو. ورک‌فلوی **Build Android APK** خودش اجرا می‌شود (یا Run workflow بزن).
3. بعد از چند دقیقه، در پایین صفحه‌ی همان اجرا، فایل **tarmard-debug-apk** را دانلود کن و `app-debug.apk` را روی گوشی نصب کن.

> این APK از نوع debug است و برای نصب مستقیم روی گوشی مناسب است. برای انتشار در گوگل‌پلی باید نسخه‌ی release با امضای خودت بسازی (بخش ۴).

## ۲) نسخه‌ی وب (PWA) روی GitHub Pages

1. در ریپو: **Settings → Pages → Source: GitHub Actions**.
2. بعد از اجرای ورک‌فلوی **Deploy web version**، بازی روی آدرس `https://USERNAME.github.io/REPO/` بالا می‌آید.
3. روی گوشی در مرورگر باز کن و **Add to Home Screen** بزن؛ مثل یک اپ تمام‌صفحه اجرا می‌شود.

## ۳) ساخت روی کامپیوتر خودت

نیازها: Node 18+، و برای اندروید Android Studio (JDK 17).

```bash
npm install
npx cap add android          # فقط بار اول
npx capacitor-assets generate --android
npx cap sync android
npx cap open android         # در Android Studio: Run ▶
```

iOS (فقط روی مک و با Xcode):

```bash
npx cap add ios
npx capacitor-assets generate --ios
npx cap sync ios
npx cap open ios
```

بعد از هر تغییر در `www/index.html` فقط `npx cap sync` را اجرا کن.

برای تست سریع در مرورگر: `npm run serve`

## ۴) انتشار در گوگل‌پلی

1. در Android Studio: **Build → Generate Signed Bundle / APK** و یک Keystore بساز (آن را جایی امن نگه دار).
2. فایل `.aab` را در Google Play Console آپلود کن.
3. `appId` را در `capacitor.config.json` به شناسه‌ی دلخواه خودت (مثلاً `com.yourname.tarmard`) تغییر بده، قبل از `cap add android`.

## نکته‌ها

- **جهت صفحه:** اپ روی حالت افقی (landscape) قفل می‌شود. برای تغییر، مقدار `sensorLandscape` را در `.github/workflows/android.yml` عوض کن (مثلاً `sensorPortrait` یا حذفش).
- **فونت فارسی:** فونت «وزیرمتن» از Google Fonts لود می‌شود و بدون اینترنت جایش را فونت سیستم می‌گیرد. برای کاملاً آفلاین شدن، فایل‌های `woff2` را در `www/fonts/` بگذار و با `@font-face` در `index.html` معرفی کن.
- **ذخیره‌ی اطلاعات:** رکورد، اسکین و مرحله در `localStorage` ذخیره می‌شود.
- **کنترل‌ها:** لمس/Space = تار و پرش، F = ضربه، E = شتاب، Q = انفجار، T = زمان، Z = سپر، M = قطع صدا.


## ۵) انتشار نسخه امضاشده در مایکت (اولین انتشار)

این پروژه برای ساخت نسخه Release امضاشده از GitHub Actions استفاده می‌کند. فایل کلید امضا را داخل مخزن GitHub یا ZIP قرار نده؛ آن را محرمانه نگه دار و از آن نسخه پشتیبان امن تهیه کن.

### ساخت کلید در ویندوز

در PowerShell و در پوشه‌ای امن، دستور زیر را اجرا کن:

```powershell
keytool -genkeypair -v -keystore myket-release.jks -alias tarmard -keyalg RSA -keysize 2048 -validity 10000
$bytes = [System.IO.File]::ReadAllBytes(".\myket-release.jks")
[Convert]::ToBase64String($bytes) | Set-Content -NoNewline keystore-base64.txt
```

رمزها را خودت انتخاب کن و در جای امن نگه دار. فایل `myket-release.jks` و رمزها را برای هیچ‌کس ارسال نکن.

### افزودن Secrets در GitHub

در مخزن GitHub به مسیر **Settings → Secrets and variables → Actions → New repository secret** برو و این چهار Secret را بساز:

- `ANDROID_KEYSTORE_BASE64`: تمام محتوای فایل `keystore-base64.txt`
- `ANDROID_KEYSTORE_PASSWORD`: رمز keystore
- `ANDROID_KEY_ALIAS`: نام alias (در مثال بالا `tarmard`)
- `ANDROID_KEY_PASSWORD`: رمز کلید

بعد از ذخیره Secretها، از **Actions → Build signed Android release for Myket → Run workflow** اجرا کن. فایل‌های APK و AAB امضاشده را از بخش Artifacts همان اجرا دریافت کن. برای مایکت، نوع فایل و الزامات روز پنل انتشار را هنگام ثبت نسخه بررسی کن.

**مهم:** کلید و رمزها را گم نکن. برای نسخه‌های بعدی همین کلید و شناسه بسته (`com.tarmard.game`) را حفظ کن. فایل `keystore-base64.txt` را هم در مخزن commit نکن.
