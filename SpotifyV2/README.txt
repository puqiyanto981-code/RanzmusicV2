SPOTIFY V2 (APK) - cara membuat APK

CARA 1 - GitHub (tanpa install apa pun, paling mudah)
1. Buat repo baru di GitHub, upload SELURUH isi folder ini (termasuk folder .github).
2. Buka tab Actions > "Build APK" > Run workflow (atau otomatis jalan setelah upload).
3. Setelah hijau, buka run-nya, unduh artifact "Spotify-v2-APK" > unzip > app-debug.apk.
4. Pasang di HP (izinkan "pasang dari sumber tidak dikenal").

CARA 2 - Android Studio
Open folder ini > tunggu sync > Build > Build APK(s).

Ganti nama aplikasi: app/src/main/res/values/strings.xml
Isi web ada di: app/src/main/assets/www/index.html
