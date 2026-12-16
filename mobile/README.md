# FlashFusions Android app

A Capacitor app that opens **https://flashfusions.us** full-screen. The app always loads the live
site, so a website deploy reaches every phone without a Play Store update. You only publish a
new app version when you change something in this folder (icon, name, native settings).

- Package name: `com.flashfusions.app` (permanent once published on Play)
- Offline screen: `www/offline.html`
- Icon and splash sources: `assets/` (re-generate with `npm run assets`)

## Builds

GitHub Actions (`.github/workflows/android-app.yml`) builds on every push that touches `mobile/`.
Open the run under **Actions → Android app** and download:

- `flashfusions-debug-apk`: install it on an Android phone to test.
- `flashfusions-release`: the signed `.aab` you upload to Play Console. It's only built once the
  signing secrets below are set.

## One-time signing setup

1. Create an upload key (keep the file and passwords safe; back them up):

   ```bash
   keytool -genkeypair -v -keystore upload.jks -alias upload -keyalg RSA -keysize 2048 -validity 10000
   base64 -w0 upload.jks > upload.jks.b64
   ```

2. In GitHub: **Settings → Secrets and variables → Actions → New repository secret**, add
   - `ANDROID_KEYSTORE_BASE64`: contents of `upload.jks.b64`
   - `ANDROID_KEYSTORE_PASSWORD`: keystore password
   - `ANDROID_KEY_ALIAS`: `upload`
   - `ANDROID_KEY_PASSWORD`: key password

3. Re-run the workflow (**Actions → Android app → Run workflow**).

Play App Signing (on by default) keeps Google's own app-signing key. If you lose the upload key,
Google can reset it, but that's slow, so back the key up.

## Publishing on Google Play

1. Create the app in [Play Console](https://play.google.com/console) and name it "FlashFusions".
2. Upload the `.aab` to **Testing → Internal testing** first, then to Production.
3. Store listing: 512×512 icon (`assets/play-store-icon-512.png`), a 1024×500 feature graphic,
   and at least 2 phone screenshots.
4. Privacy policy URL: the site's privacy policy page (add one if the site has none)
5. Fill in **Data safety**: declare what the website collects (account details, the health and diet details entered in the planner, and payment details for paid plans).
6. **Account deletion**: Play requires apps that let users create accounts to offer account
   deletion inside the app *and* on a web page. Add that to the website before submitting.
   (Skip this if the site has no user accounts.)
7. **Paid plans and Google Play billing**: if the 7-day and 30-day plans can be bought inside the
   app, Play's Payments policy generally requires Google Play Billing for digital goods. Paying by
   card on the website inside the app is the most common reason apps like this are rejected.
   Before submitting, either hide the buy buttons when the page is opened in the app (the app's
   user agent contains `FlashFusionsApp`) or add Play Billing.
8. **Health content**: the store listing must not promise medical outcomes, and Play may ask you
   to fill in the Health apps declaration.
9. New personal developer accounts must run a closed test with at least 12 testers for 14 days
   before they can publish to Production.

## Local build (optional)

Needs Node 24+, JDK 21 and Android Studio.

```bash
npm ci
npx cap sync android
npx cap open android      # or: cd android && ./gradlew assembleDebug
```
