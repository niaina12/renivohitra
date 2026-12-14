RENIVOHITRA – APK native (Capacitor)
Ao anatin'ity APK ity ny pejy rehetra, ka TSY mila Chrome na tranokala intsony. Mandeha tsy misy internet.

=== FOMBA 1: GitHub Actions (tsy mila Android Studio) ===
1. Manaova kaonty maimaim-poana ao amin'ny github.com, avy eo: New repository (anarana: renivohitra).
2. Esory (Extract) ity ZIP ity. Ao amin'ny repository: Add file > Upload files.
   Aloavy ao ny LAHATAHIRY www sy assets, ary ny rakitra package.json, capacitor.config.json, .gitignore.
   Tsindrio Commit changes.
3. Add file > Create new file. Ao amin'ny anarana, soraty:  .github/workflows/build-apk.yml
   (ny soratra "/" no mamorona ny lahatahiry). Adikao ao ny votoatin'ny rakitra build-apk.yml. Commit.
4. Tsindrio ny tabilao "Actions" > "Build APK" > "Run workflow". Andraso ~5-10 minitra.
5. Rehefa maitso ny dingana, sokafy izy > "Artifacts" > renivohitra-apk (ZIP). Esory: ao ny app-debug.apk.
6. Alefaso any amin'ny finday ny app-debug.apk ary apetraho (Allow from this source > Install).

=== FOMBA 2: Android Studio (ordinatera) ===
Mila Node.js 20, Java 17 ary Android Studio.
  npm install
  npx cap add android
  npx capacitor-assets generate --android
  npx cap sync android
  npx cap open android      (Build > Build APK(s))

Ny APK "debug" dia azo apetraka mivantana. Raha hapetraka ao amin'ny Google Play dia mila "release" voasonia.
