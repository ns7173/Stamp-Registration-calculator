# Registry Calculator: APK aur EXE kaise banayein

Ye project Registry Calculator (bhumi/bhawan, flat aur lease deed) ko Android APK aur Windows EXE me badalta hai. Sab kuch offline chalta hai.

## GitHub par upload karna (PC se)

1. ZIP par right-click karke **Extract All** karein. GitHub ZIP ko khud nahi kholta.
2. Nayi repository banayein (github.com, New repository).
3. Repository me **Add file** aur phir **Upload files** dabayein.
4. Khule hue folder ke andar ki saari chizein (`www`, `electron`, `assets`, `build`, `package.json`, `capacitor.config.json`, `.gitignore`, `README.md`) Ctrl + A se chunkar browser me kheench kar chhodein. Chrome ya Edge use karein.
5. **Commit changes** dabayein.
6. `.github` folder aksar chhoot jata hai. Use is tarah banayein: **Add file**, **Create new file**, naam me `.github/workflows/build.yml` likhein, aur `build.yml` ki saari saamagri paste karke **Commit changes** dabayein. (Agar `.github` upar upload ho gaya hai to ye step chhod dein.)
7. Repository ke pehle page par `package.json`, `www` aur `.github` dikhne chahiye.

## APK aur EXE banana (GitHub se, PC par kuch install nahi)

1. **Actions** tab kholein, **Build APK and EXE** chunein, **Run workflow** dabayein.
2. Lagbhag 8 se 12 minute baad run ke page ke neeche **Artifacts** me:
   - `Registry-Calculator-APK`: ZIP ke andar `app-debug.apk`. Mobile me copy karke install karein (Unknown sources allow karna hoga).
   - `Registry-Calculator-EXE`: ZIP ke andar Setup EXE (installer) aur Portable EXE (bina install chalne wala).
3. Agar koi step laal (X) ho to us step ka naam aur log ki aakhri 20-30 line bhejein.

## Calculator me badlav karna

Calculator ka poora code `www/index.html` me hai. GitHub par us file ko badal kar commit karte hi naya build shuru ho jata hai.

## Apne PC par banana (optional)

Zaroori: Node.js 20 ya naya. APK ke liye Android Studio aur Java 17 bhi.

EXE:
```
npm install
npm run build:win
```
EXE `dist` folder me milega. Seedha chalakar dekhne ke liye `npm start`.

APK:
```
npm install
npx cap add android
npx capacitor-assets generate --android
npx cap sync android
cd android
gradlew assembleDebug
```
APK `android/app/build/outputs/apk/debug/app-debug.apk` me milega.

## Dhyan dein

- Ye APK "debug" signed hai, apne mobile par install karne ke liye theek hai. Play Store ke liye alag release key chahiye.
- Windows par pehli baar EXE chalane par SmartScreen "Unknown publisher" dikha sakta hai. "More info" aur "Run anyway" dabayein.
- Stamp duty ki dar (5% / 4%) public sources se hai. Final rakam se pehle Sub-Registrar se pushti kar lein.
