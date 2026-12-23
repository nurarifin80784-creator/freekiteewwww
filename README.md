# 📻 freekiteewwww

Aplikasi **Chat & HT (Walkie-Talkie / Push-to-Talk)** personal berbasis **Progressive Web App (PWA)** dengan tampilan menyerupai WhatsApp. Dapat di-install langsung di semua perangkat (Android, iOS, & Desktop) tanpa perlu mengunduh file APK/IPA.

## ✨ Fitur Utama
- **Tampilan ala WhatsApp:** Antarmuka bersih, responsif, dan familier di layar HP.
- **Mode HT (Push-to-Talk):** Tahan tombol merah untuk merekam dan mengirim pesan suara secara instan.
- **Channel / Room Personal:** Cukup masukkan Nama dan Kode Ruangan yang sama untuk bergabung.
- **Installable (PWA):** Mendukung instalasi ke layar utama (*Home Screen*) Android & iOS.
- **Auto-Deploy:** Terintegrasi dengan GitHub Actions untuk rilis otomatis ke GitHub Pages.

## 📂 Struktur Proyek
```text
freekiteewwww/
├── .github/
│   └── workflows/
│       └── deploy.yml   # Workflow auto-deploy GitHub Pages
├── index.html           # Kode utama UI & logika Chat/HT
├── manifest.json        # Konfigurasi PWA (nama & ikon aplikasi)
├── sw.js                # Service Worker untuk dukungan offline & install
└── README.md            # Dokumentasi proyek
