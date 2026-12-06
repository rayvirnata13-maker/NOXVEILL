NOXVEIL — PANDUAN SINGKAT

ISI FOLDER
- index.html: game utama
- manifest.webmanifest: identitas aplikasi web
- sw.js: cache agar game bisa dibuka offline setelah kunjungan pertama
- assets/: logo dan ikon aplikasi

MENJALANKAN DI KOMPUTER
1. Ekstrak NOXVEIL.zip.
2. Untuk uji coba cepat, buka index.html di browser. Permainan dapat dicoba.
3. Agar fitur instalasi dan offline PWA bekerja, jalankan melalui localhost atau hosting HTTPS.
   Contoh: di folder NOXVEIL jalankan `python -m http.server 8000`, lalu buka
   http://localhost:8000

MEMBUAT BISA DIAKSES ORANG LAIN
1. Upload seluruh isi folder ke hosting HTTPS statis, misalnya GitHub Pages atau Netlify.
2. Bagikan alamat web HTTPS tersebut.
3. Setiap pemain membuka alamat itu sekali saat online agar file game tersimpan.
4. Di HP pilih "Tambahkan ke layar utama" / "Install app". Di laptop gunakan ikon Install di browser.
5. Setelah file berhasil tersimpan, game dapat dimainkan offline.

CATATAN PENTING
- Offline tidak berarti orang lain bisa menemukan game tanpa pernah menerima file atau alamatnya.
- Untuk distribusi publik pertama kali diperlukan internet/hosting atau pengiriman folder game.
- Skor dan rekor tersimpan di perangkat masing-masing, belum tersinkron antar perangkat.
