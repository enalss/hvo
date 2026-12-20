# Handover Conote - APK

Cara dapat APK (tanpa install apa pun di PC):
1. Buat repo baru di GitHub, upload semua isi folder ini (termasuk folder .github).
2. Buka tab Actions > "Build APK" > Run workflow (atau otomatis saat push).
3. Setelah hijau, download artifact "Handover-Conote-APK" > app-debug.apk, lalu install di HP.

Cara lokal (butuh Node 20, JDK 17, Android SDK):
  npm install && npx cap add android && npx cap sync android
  cd android && ./gradlew assembleDebug

Ubah tampilan: edit www/index.html, lalu build ulang.
