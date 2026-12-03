# Monev Eucalyptus

Aplikasi pencatatan monitoring dan evaluasi tanaman eucalyptus dan coppice. Project ini berupa Progressive Web App (PWA), jadi dapat dipasang dari browser Android maupun iPhone melalui tautan HTTPS. Project tidak memerlukan APK untuk pemasangan dari web.

## Menjalankan secara lokal

Buka `index.html` di browser untuk mencoba antarmuka. Pemasangan PWA dan mode offline memerlukan HTTPS atau `localhost`; file `file://` tidak mendukung service worker.

## Publikasi melalui GitHub Pages

Workflow pada `.github/workflows/pages.yml` menerbitkan isi repository setiap ada push ke branch `main`.

1. Di GitHub, buka **Settings → Pages** dan pilih **GitHub Actions** sebagai sumber build.
2. Push project ini ke branch `main`.
3. Tunggu workflow **Deploy Monev Eucalyptus PWA** selesai. Tautan akan tersedia di **Settings → Pages** dan ringkasan workflow.
4. Buka tautan itu di ponsel. Android: menu browser → **Install app / Tambahkan ke layar utama**. iPhone: Safari → **Bagikan → Tambahkan ke Layar Utama**.

Setelah aplikasi dibuka sekali dengan internet, shell aplikasi dapat dibuka offline. Data pencatatan disimpan di browser pada perangkat tersebut; ekspor CSV secara berkala sebagai cadangan.

## Aset

Ikon aplikasi disediakan sebagai SVG dan PNG untuk PWA, Android maskable icon, dan Apple touch icon. Tidak ada foto JPG yang diperlukan oleh antarmuka saat ini; gambar UI menggunakan logo vektor sehingga tetap tajam dan ukuran unduhan tetap kecil.

