# Focus Time — website + Android starter

## What's included
- Responsive mobile-first web app.
- Custom date-based routines (add/edit/delete/check off).
- Local-device routine storage.
- Focus timer, pause/resume/reset and repeating in-page alarm.
- Focus mode and number-memory mini game.
- PWA manifest and service worker for install/offline shell.

## Run locally
Serve this folder over HTTP (service workers require localhost or HTTPS):
```bash
python -m http.server 8080
```
Open http://localhost:8080

## Publish the website
1. Create a GitHub repository and upload the contents of this folder (keep `index.html` at repository root).
2. In Netlify, choose Add new site → Import an existing project, connect GitHub, select the repository.
3. Build command: leave blank. Publish directory: `.`.
4. Deploy. Add a custom domain in Site configuration → Domain management if desired.
5. Test the HTTPS URL on Android Chrome. Use browser menu → Install app / Add to Home screen.
Alternative: upload the folder to Netlify Drop for a quick static deployment.

## Android app (Capacitor wrapper)
This starter is a web/PWA. To create a Play Store Android app, use Capacitor and Android Studio:
1. Install current Node.js LTS and Android Studio (including Android SDK).
2. In this project folder run:
```bash
npm init -y
npm install @capacitor/core @capacitor/android
npm install -D @capacitor/cli
npx cap init "Focus Time" "com.yourcompany.focustime" --web-dir .
npx cap add android
npx cap sync android
npx cap open android
```
3. In Android Studio, test on a real Android phone, set app name/icon, version and signing configuration.
4. Generate a signed Android App Bundle (.aab): Build → Generate Signed Bundle / APK → Android App Bundle.
5. Create a Google Play Console developer account, complete identity/account verification and app setup, upload the AAB to an internal test first, then complete the testing requirements shown in Play Console for your account, and submit for review.
6. Complete store listing, screenshots, privacy policy URL, Data safety form, content rating, target audience and app access declarations accurately.

Important: use a unique reverse-domain application ID (e.g. `com.yourbrand.focustime`) that you control; it cannot easily be changed after publishing. Do not use the example ID as-is.

## Important alarm limitation
The repeating sound in this starter works while the web app/WebView is alive and audio has been unlocked by a user gesture. Browsers and Android can suspend or stop web audio when the app is backgrounded, force-stopped, battery-restricted, or the device restarts. A Capacitor wrapper alone does NOT make alarms reliable in the background. For reliable Android alarms, implement native Android alarm scheduling (AlarmManager + exact-alarm permission where eligible, notification channel, foreground service only when policy-permitted) and a native alarm audio service with a persistent Stop action. Verify current Android/Google Play policy and permission eligibility before implementation. Never promise an alarm after force-stop or if the user revokes permissions.

## Data and privacy
Routines currently live in localStorage on that device/browser. They do not sync between devices and can be cleared by browser data cleanup. Add export/import or a backend with authentication if cross-device backup is required. Publish a privacy policy that describes the actual data collection and permissions. This starter has no analytics or account system.

## Before release
- Test on multiple screen sizes and Android versions.
- Verify routine persistence after refresh and app update.
- Test timer, ringtone, pause/resume and notification behavior.
- Add app icon assets (the included icons are placeholders).
- Configure HTTPS, privacy policy and support contact.
- Do not submit until Android native alarm behavior and policy declarations are tested.
