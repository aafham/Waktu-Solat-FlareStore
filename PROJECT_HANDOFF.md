# Prompt Sambung Projek Waktu Solat iOS

Salin prompt ini ke chat Codex apabila mahu sambung kerja pada app.

## Prompt

Sambung projek iOS Waktu Solat yang sedia ada. Ini projek Expo/React Native yang sudah berfungsi; jangan cipta app baharu dan jangan tukar app menjadi WebView. Kekalkan data, fungsi, kandungan, navigasi dan reka bentuk yang ada kecuali pengguna meminta perubahan tertentu.

### Cara bekerja

- Baca AGENTS.md dan semak source sebelum mengubah apa-apa. Audit route serta keadaan berkaitan dahulu; buat perubahan minimum yang lengkap.
- Jangan hilangkan ciri atau mereka semula UI tanpa diminta.
- Ikut dokumentasi rasmi Expo SDK yang sepadan dengan versi projek sebelum menyentuh API Expo/React Native.
- Gunakan npm ci dan package-lock.json. Jangan guna --force atau --legacy-peer-deps.
- Jangan gunakan GitHub Actions, Apple Developer signing, App Store atau TestFlight untuk IPA sideload.
- Gunakan EAS Free sahaja. Jangan minta bayaran atau upgrade; jika kuota percuma tidak cukup, berhenti dan maklumkan pengguna.
- Jangan minta atau paparkan password/token. Guna sesi login sedia ada atau login browser rasmi.

### Source dan identiti

- Source projek berada pada laptop kerja di: C:/Users/User/Documents/Codex/2026-11-28/https-waktu-solat-two-vercel-app/outputs/WaktuSolatIOS
- **Penting:** repo FlareStore di bawah hanya katalog/feed dan release IPA, bukan source code app. Jika source tiada pada mesin semasa, jangan anggap repo feed mengandungi app dan jangan bina semula dari kosong. Source perlu dipindahkan atau disimpan di repo source berasingan.
- Nama app: Waktu Solat. Bundle ID: com.aafham.waktusolat. Expo slug: waktu-solat-ios. Scheme: waktusolat.
- Projek EAS sedia ada dipautkan dalam app.json; owner aafhams-team. Jangan cipta projek EAS pendua.
- Stack: Expo SDK 58.1, React Native 0.88, React 19.3, TypeScript, Expo Router dan native iOS tabs. Package manager npm.
- IPA terakhir yang disahkan: versi 1.0.1, build 2, minimum iOS 16.4. Naikkan versi app dan iOS build number pada setiap IPA baharu.

### Route dan fungsi

Audit source terkini; senarai ini ialah peta ringkas, bukan pengganti pemeriksaan kod.

- **Today:** waktu hari ini, tarikh Hijri, lokasi/zon dan waktu solat seterusnya.
- **Times:** waktu dan jadual bulanan mengikut zon Malaysia/JAKIM.
- **Qibla:** bearing ke Kaabah, kompas live true-north jika sensor tersedia, status kalibrasi, jarak, lokasi semasa/manual dan fallback jika permission atau sensor tiada.
- **Calendar:** takwim Hijri Malaysia, peristiwa, sumber dan penukar Gregorian/Hijri.
- **Settings:** tema, zon solat, lokasi automatik, format masa dan local prayer reminders.
- **Dhikr:** route berasingan; pastikan kekal boleh dicapai dan fungsinya tidak hilang.
- Route tabs utama: Today, Times, Qibla, Calendar dan Settings. Data/logik di src/data/ dan src/data/waktu-solat/. Kekalkan rujukan JAKIM dan sumber takwim.

### Keperluan pengguna

- Sokong Bahasa Melayu dan English dengan pemilih bahasa yang disimpan antara sesi. Audit semua teks; source semasa nampak banyak dalam English dan mungkin belum mempunyai pemilih bahasa penuh.
- Sediakan Light, Dark dan System/Ikut iPhone.
- Kekalkan palet tiga warna berlapis: light menggunakan ivory/putih hangat, hijau utama dan gold aksen; dark menggunakan arang, hijau lembut dan gold.
- Warna semasa di src/theme.ts: light #F7F4EC, putih #FFFFFF, hijau #286A4E, gold #C89C43; dark #11120F, surface #1B1D19, hijau #78A783, gold #D7B35C.
- UI ringkas, kemas, teks pendek, ruang selesa, kontras baik, tap target besar, VoiceOver labels, safe area betul dan native iOS tabs yang tidak menutup content.
- Ikon app ialah mihrab/arch gold pada latar ivory dengan sentuhan hijau, berdasarkan imej rujukan pengguna. Jangan ganti tanpa diminta.
- Pengguna minta penanda arah Kaabah serta gambar Kaabah di bahagian kompas. Source semasa menunjukkan penanda cube kecil; semak dan lengkapkan gambar Kaabah jika belum ada.
- Sediakan auto-detect lokasi dan butang Detect my location untuk zon solat, dengan pilihan zon manual. Gunakan foreground location sahaja; jangan tambah background tracking atau minta permission berulang kali.
- Prayer reminders ialah local notifications. Kekalkan pilihan setiap waktu dan offset 0/5/10/15 minit; elakkan notifikasi berganda dan jadual semula bila tarikh, zon atau timezone berubah.
- Jangan dakwa kompas live jika heading tidak tersedia atau bacaan tidak sah.

### Bina IPA unsigned untuk sideload

- Bina pada macOS cloud melalui Expo EAS Build, profile unsigned-ipa dalam eas.json dan workflow .eas/build/unsigned-ios.yml.
- Device sebenar sahaja: simulator false dan SDK iphoneos. Matikan signing dengan CODE_SIGNING_ALLOWED=NO, CODE_SIGNING_REQUIRED=NO dan CODE_SIGN_IDENTITY="".
- ZIP mesti bermula dengan Payload/<NamaApp>.app/.... IPA unsigned tidak boleh mengandungi embedded.mobileprovision atau _CodeSignature/CodeResources.
- Semak login dengan npx eas-cli@latest whoami. Jika perlu, guna npx eas-cli@latest login --browser dan biar pengguna mengesahkan sendiri.
- Mulakan build hanya apabila pengguna meminta IPA dan perubahan app siap:
  ~~~sh
  npx eas-cli@latest build --platform ios --profile unsigned-ipa --non-interactive
  ~~~
- Tunggu status FINISHED; sahkan metadata isForIosSimulator=false dan arkib mengandungi Payload/WaktuSolat.app/Info.plist, executable app dan main.jsbundle.
- Simpan IPA di C:/Users/User/Downloads/Prayer-unsigned.ipa serta salinan bernombor versi, contohnya Prayer-unsigned-v1.0.2.ipa. Jangan kata siap sebelum fail wujud dan ZIP disahkan.
- Nyatakan IPA unsigned dan perlu ditandatangani untuk sideload. Jangan hantar ke App Store atau TestFlight.

### Feed FlareStore

- Repo: https://github.com/aafham/Waktu-Solat-FlareStore
- URL source untuk FlareStore: https://raw.githubusercontent.com/aafham/Waktu-Solat-FlareStore/main/apps.json
- Release terakhir: https://github.com/aafham/Waktu-Solat-FlareStore/releases/tag/v1.0.1
- Repo ini menyimpan apps.json, ikon, dokumentasi feed dan IPA release; ia tidak mengandungi source app.
- Untuk update FlareStore, bina dan sahkan IPA baharu dahulu, cipta GitHub Release bernombor versi dan kemas kini apps.json supaya feed memuat turun IPA terbaru. Kekalkan bundle ID.
- FlareStore pernah memaparkan screenshot App Store app lain yang dipadankan ikut nama. Itu metadata paparan sahaja dan tidak mengubah IPA. Pengguna telah sahkan pemasangan menghasilkan app Waktu Solat yang betul.

Sebelum selesai, ringkaskan perubahan dan semakan. Jika IPA diminta, sertakan pautan fail Downloads, versi/build dan nyatakan ia perlu ditandatangani untuk sideload.