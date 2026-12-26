# AzurePet 1.61.00

<p align="center">
  <img src="icon.png" width="140" alt="AzurePet">
</p>

<p align="center">
  Karakter 3D (.glb) yang berjalan-jalan di desktop kamu.
</p>

AzurePet adalah aplikasi desktop sederhana: pilih file model 3D `.glb` milikmu, dan karakternya langsung hidup di desktop — berdiri, berjalan, bisa di-drag, dan bereaksi saat diklik. Bisa banyak karakter sekaligus, dan setiap karakter bisa memakai animasi yang berbeda.

Tersedia untuk **Windows 10/11**, **macOS**, dan **Linux**.

---

## Fitur

- **Tiga bahasa** — installer bertanya dulu: **Bahasa Indonesia**, **English**, atau **Basa Sunda**. Aplikasi otomatis ikut bahasa pilihan itu (menunya, dialognya, jendela pengaturannya). Tidak ada tombol ganti bahasa di dalam aplikasi; mau bahasa lain, jalankan installer lagi dan pilih bahasa yang diinginkan — pengaturan karakternya tetap aman.
- **Situs resmi tiga bahasa** — halaman unduhan punya tombol **ID / EN / SU** di kanan atas; pilihannya diingat browser, jadi tidak perlu diklik ulang tiap kunjungan.
- **Model 3D milikmu sendiri** — muat file `.glb` / `.gltf`, bisa beberapa sekaligus (maksimal 12 karakter).
- **4 animasi bisa dipilih** per karakter, diambil dari animasi yang ada di dalam file model:
  - `diam (idle)`
  - `saat jalan`
  - `saat di-drag` (juga dipakai saat jatuh)
  - `saat diklik` — animasi diputar sekali, lalu kembali sendiri
- **Interaksi**: klik kiri = animasi, tahan-geser = memindahkan karakter, klik kanan = menu.
- **Klik tembus**: di luar badan karakter, klik tetap masuk ke aplikasi di belakangnya.
- **Pengaturan ringkas**: ukuran, kecepatan jalan, arah hadap, area jalan (**di atas taskbar** / **taskbar + jendela aplikasi** / **bebas ke seluruh layar**), jalan otomatis.
- **Selalu di atas jendela lain**, dan karakter tetap terlihat walau ada aplikasi fullscreen (macOS).
- **Jalankan otomatis** saat komputer menyala.
- **Ringan**: 30 fps saat bergerak, 20 fps saat diam, render dihentikan saat karakter disembunyikan.
- **Chatbot karakter (1.50.0)** — setiap `.glb` punya tab **Obrolan** sendiri:
  - **103 karakter Blue Archive + Arisu + Key** siap diajak ngobrol, masing-masing dengan **aksen sendiri** (Hina yang lelah, Mutsuki yang menggoda, Shiroko yang datar, Koharu yang mudah panik, Izuna yang ninja, dan seterusnya). Dikelompokkan per sekolah dan bisa dicari;
  - **persona rinci (1.33.0)**: setiap karakter punya identitas, 2 sifat inti, **5–7 aturan aksen**, daftar kata khas, **3 contoh dialog**, dan larangan khas (±2.950 karakter per persona, dikirim utuh) — aksennya wajib muncul minimal dua ciri di **setiap** balasan;
  - **balasan ringkas (1.34.0)**: **satu paragraf pendek, 2–4 kalimat** (±35–70 kata; paling banyak 6 kalimat kalau minta cerita) — padat tapi aksennya tetap kentara;
  - **pemeriksa aksen & event (1.50.0)**: tiap balasan diperiksa, yang datar atau keluar dari event ditulis ulang sekali diam-diam, hasilnya tampil sebagai *Skor aksen* di Setelan;  
  - **buku harian (1.50.0)**: ringkasan obrolan per hari disimpan, jadi karakter ingat kemarin;  
  - **tahan banting (1.50.0)**: permintaan AI berbatas waktu, karakter ditarik kembali kalau monitor berubah, setelan disimpan aman + cadangan otomatis, skala per monitor;  
  - **topik sesuai event (1.47.0)**: 240 bahan obrolan (10 per versi) masuk ke prompt, plus 14 topik khas Kivotos untuk obrolan antar karakter, dengan pagar "aksen wajib" dan "pakaian/event" supaya tidak keluar dari karakter maupun event;  
  - **versi pakaian / event (1.45.0, 24 versi di 1.46.0)**: renang, cheerleader, olahraga/track, kemah, pemandu wisata, balapan, tempur, piama, Natal, musim dingin, kimono, qipao, onsen, bunny girl, maid, Halloween, band, idol, perawat, gaun/opera, paruh waktu, kasual, versi kecil, seragam — otomatis ditebak dari nama berkas `.glb` atau dipilih sendiri; isi obrolan menyesuaikan pakaian, jadi yang berbikini tidak lagi mengajak tidur di kasur;  
  - **karakter menyapa duluan (1.43.0)**: tiap 3–9 menit satu karakter bertanya lewat balonnya; dijawab dalam 30 detik = senang, tidak dijawab = kecewa, dan karakter lain tidak boleh nimbrung selama menunggu (bisa dimatikan di Setelan → Obrolan);  
  - **obrolan tidak muter-muter (1.42.0)**: sudut jawaban diputar tiap giliran + daftar balasan lama dimasukkan ke prompt + permintaan ulang otomatis sekali kalau jawabannya nyaris sama;  
  - **karakter bebas jalan, tanpa pembatas (1.44.0)**: boleh berpapasan dan berhenti di tempat yang sama; hanya berdiri yang hampir menyatu (>65%) yang digeser sedikit, dan jendela yang lewat dinaikkan sekali supaya tidak kedip;  
  - **karakter tidak saling menimpa (1.42.0)**: penjagaan jarak saat jalan, posisi awal disebar, dan tombol tarik/kotak obrolan hanya muncul di satu karakter;  
  - **balasan selalu ditujukan ke Sensei (1.41.0)**: aturan alamat balasan + percobaan ulang otomatis sekali kalau jawabannya salah menyapa karakter lain;  
  - **sebut nama di ruang Semua (1.40.0)**: menyebut satu/dua nama → hanya mereka yang menjawab; menulis "semua"/"kalian" → semua menjawab; tanpa nama → semua menjawab;  
  - **satu jendela obrolan bertab (1.39.0)**: tidak lagi 12 jendela untuk 12 karakter — sekarang satu jendela dengan tab per karakter + tab **Semua** yang menjawab bergiliran;  
  - **balon pendek, tidak bertabrakan (1.38.0)**: baris obrolan antar karakter maksimal 60 huruf (±3–8 kata), balonnya lebih sempit (268 px), dan otomatis pindah sisi kalau akan menutupi karakter lain;  
  - **125 persona karakter (1.37.0)**: 21 karakter yang dulu belum punya persona sudah dilengkapi — Noa, Himari, Toki, Chihiro, Ako, Fuuka, Juri, Megu, Hanako, Hanae, Yoshimi, Suzumi, Kazusa, Chise, Niya, Tsubaki, Umika, Nodoka, Shigure, Yukino, Niko;  
  - **baris obrolan antar karakter pendek (1.36.0)**: satu kalimat, ±4–12 kata, maksimal 90 huruf — ceplas-ceplos, bukan pidato;  
  - **karakter saling mengobrol (1.35.0)**: dengan 2+ karakter, mereka kadang mengobrol bertiga giliran (masing-masing pakai aksennya sendiri), karakter lain bisa **ikut nimbrung** saat kamu mengobrol dengan satu karakter (tampil di balonnya dan di jendela Chat sebagai gelembung garis putus-putus), dan obrolan itu diingat sampai beberapa baris. Bisa dimatikan di tab **Obrolan**, atau dipicu manual lewat klik kanan → **Ajak ngobrol karakter lain**;
  - **Arisu Tendou** tetap persona bawaan: sering membuka dengan "Pampakapan!", menyebut dirinya "Arisu", memanggilmu "Sensei", selalu menyelipkan topik game;
  - **cepat**: model ringan tanpa mode berpikir + jawaban dikirim bertahap (streaming), jadi kata pertama muncul hampir seketika dan latensinya ditampilkan (mis. *0,7 dtk*),
  - **tahan model pensiun**: daftar model diambil dari Google (**Muat daftar model**), dan kalau sebuah model sudah dihentikan (mis. `gemini-2.5-flash-lite`, pensiun 1 Juni 2026) aplikasi pindah model sendiri lalu memberi catatan *"Model diganti otomatis: … → …"*,
  - saat menjawab, karakter **berhenti jalan dan memutar animasi bicara** (slot **Saat bicara** di tab Karakter), lalu **balon percakapan ber-ekor bergradasi warna karakter → putih** muncul di sampingnya dan ikut tumbuh selama jawaban mengalir (Arisu biru, Yuuka ungu, Yukari merah jambu, …; bisa diganti di **Warna balon**),
  - **mode gelap** dengan aksen pink yang tetap khas, sementara **bahasa dikunci ke pilihan saat instalasi** (Indonesia / English / Basa Sunda) — UI *dan* balasan karakternya ikut bahasa itu,
  - **tombol tarik di atas kepala** karakter (hanya tombol itu yang bisa memindahkan; klik badan = animasi reaksi), dan karakter **bisa mendarat & jalan di atap jendela aplikasi lain**,
  - **banyak karakter sekaligus**: tiap karakter punya tombol tarik & kotak obrolan sendiri, dan tetap bisa diklik walaupun jendelanya tertutup karakter lain (posisi kursor dikirim ke tiap karakter sejak 1.32.0; sejak 1.36.0 proses utama memilih **satu** karakter yang menerima klik, jadi tombol tarik & kotak obrolan tidak lagi "ditelan" jendela karakter di depannya),
  - **kotak obrolan kecil di tengah badan karakter**: muncul dengan animasi saat kursor mendekat dan **hilang dengan animasi saat kursor menjauh** — bersama **tombol tarik di atas kepala** (keduanya ikut posisi kursor sungguhan, jeda ±0,26 dtk supaya tidak berkedip, tulisan yang belum terkirim tidak hilang), karakter berhenti jalan selama kotak dipakai, dan tersambung ke riwayat yang sama dengan jendela Chat,
  - karakter **memberi tahu ada versi baru** dan bisa memasangnya sendiri dari menu tray (cek otomatis 12 detik setelah dibuka, lalu tiap 6 jam),
  - karakter yang sedang berdiri di atap jendela **turun ke taskbar saat jendela itu di-maximize** (mode "Bebas ke seluruh layar" tetap di posisinya),
  - jendela pengaturan/obrolan **tidak pernah dipaksa selalu di atas**: karakter yang menyingkir selama jendela itu dipakai dan naik lagi setelah ditutup,
  - **satu jendela obrolan per karakter**: 2 karakter = 2 jendela (bisa terbuka bersamaan), sampai 12 karakter = 12 jendela; kartu **Jendela obrolan** di pengaturan mendaftar semua karaktermu, dengan tombol **buka semua chat** dan **tutup semua**; kalau satu karakter dihapus, jendela obrolannya ikut tertutup,
  - riwayat obrolan **terpisah untuk setiap karakter** dan bisa dihapus kapan saja,
  - **hanya karakter yang `.glb`-nya ditambahkan** yang bisa diajak ngobrol — daftar persona disaring sesuai model yang terpasang,
  - jendela **Pengaturan** dan **Obrolan** bisa digeser dengan menarik bagian header-nya (dikerjakan aplikasi sendiri, selalu ikut kursor).
  - (Fitur suara/TTS dihapus sejak 1.14.0 — Arisu sekarang menjawab dalam bentuk teks.)
- Tanpa iklan, tanpa akun AzurePet. Semua model dan pengaturan tersimpan di komputer sendiri; fitur obrolan (opsional) memakai **API key Gemini milikmu sendiri**.

---

## Unduh

Ambil file dari halaman **[Releases](../../releases)** repo ini.

| Platform | File | Catatan |
|---|---|---|
| Windows 10/11 (32 & 64-bit) | `AzurePet-Windows-x86-Setup.exe` (68.319.846 B) | **Sudah tersedia.** Paling aman: jalan di Windows 32-bit maupun 64-bit |
| Windows 10/11 (64-bit) | `AzurePet-Windows-x64-Setup.exe` (72.543.558 B) | **Sudah tersedia.** Khusus Windows 64-bit |
| Windows 10/11 (ARM) | `AzurePet-Windows-arm64-Setup.exe` (68.877.607 B) | **Sudah tersedia.** Build ARM64 asli untuk Windows on ARM (Snapdragon X, Surface Pro X/11, dll.) |
| macOS (Apple Silicon) | `AzurePet-arm64.dmg` | Buka `.dmg`, jalankan app-nya, aplikasi memasang dirinya ke folder Applications |
| macOS (Intel) | `AzurePet-x64.dmg` | Sama seperti di atas |
| Linux 64-bit | `AzurePet-Linux-x64.deb` / `AzurePet-Linux-x64.AppImage` | Klik dua kali, lalu Install |
| Linux ARM64 | `AzurePet-Linux-arm64.deb` | Untuk Raspberry Pi / laptop ARM |

> Saat ini yang sudah dibangun **tiga installer Windows di atas** (x86, x64, ARM64); baris macOS dan Linux di tabel adalah rencana, belum ada berkasnya. Isi ketiganya sama persis (versi 1.50.0): yang berbeda hanya mesin Electron di dalamnya.

> Aplikasi ini **belum ditandatangani secara digital** (sertifikat Apple Developer dan code signing Windows berbayar tahunan). Windows dan macOS akan memberi peringatan sekali saat pertama dijalankan — caranya ada di bagian [Install](#install) di bawah. Aplikasinya tidak berisi malware; seluruh kodenya ada di repo ini.

---

## Install

### Windows 10 / 11

1. Unduh keempat file ke satu folder, misalnya `Downloads`.
2. Klik dua kali **`Pasang AzurePet.bat`**.
3. Kalau muncul **"Windows protected your PC"** → klik **More info** → **Run anyway**.
4. Tunggu ±10–30 detik. Setelah muncul tulisan "Selesai", AzurePet terbuka dan sudah terpasang.

Setelah itu ada shortcut di **Desktop** dan aplikasinya bisa dicari di menu Start dengan kata kunci **AzurePet**.

Kenapa dipecah jadi tiga file? Supaya tiap file di bawah 24 MB dan bisa dikirim lewat email atau chat. File `.bat` menggabungkannya kembali secara otomatis.

**Uninstall**: Settings → Apps → Installed apps → AzurePet → Uninstall.

### macOS

1. Buka `AzurePet.dmg`, lalu **klik kanan** ikon **AzurePet** → **Open** → **Open**.
   (Jangan klik dua kali biasa — macOS akan menolak karena aplikasinya belum bersertifikat Apple.)
2. Setelah dibuka sekali, aplikasi **menyalin dirinya ke folder Applications** dan terbuka lagi dari sana. Setelah itu `AzurePet.dmg` boleh dihapus, dan aplikasi akan selalu ada walau ditutup berkali-kali.
3. Berikutnya, buka lewat **Launchpad** atau **Spotlight** (⌘ + Spasi → "AzurePet").

Kalau macOS versi 15 (Sequoia) atau lebih baru tidak menampilkan tombol Open: buka **System Settings → Privacy & Security**, gulir ke bawah, klik **Open Anyway**.

Berjalan di Mac Intel (native) dan Apple Silicon (lewat Rosetta).

**Uninstall**: seret `AzurePet.app` dari folder Applications ke Trash.

### Linux (64-bit, Debian/Ubuntu/Mint/Pop!_OS)

1. Klik dua kali `AzurePet-Linux-x64.deb`.
2. Klik **Install** di Software Center / GDebi.
3. Cari **AzurePet** di menu aplikasi.

**Uninstall**: lewat Software Center, atau `sudo dpkg -r azurepet`.

---

## Cara pakai

1. Buka AzurePet. Jendela pengaturan berwarna pink akan muncul.
2. Klik **+ Tambah karakter (.glb)...** lalu pilih file model 3D milikmu (bisa juga menyeret file `.glb` ke jendela pengaturan).
3. Pilih animasi untuk tiap keadaan di bagian **2. Animasi**.
4. Atur ukuran, kecepatan, dan area jalan di bagian **3. Gerakan karakter**.
5. Menutup jendela pengaturan tidak mematikan karakter — buka lagi lewat shortcut, ikon tray, atau klik kanan pada karakternya.

### Ngobrol dengan karakter (tab **Obrolan**)

1. Buka pengaturan → tab **Obrolan**.
2. Tempel **API key Google Gemini** (gratis di <https://aistudio.google.com/apikey>), lalu klik **Simpan koneksi**.
3. Pilih **persona** (bawaan: **Arisu Tendou**), atau tulis sendiri nama panggilan, kepribadian, dan gaya bicaranya.
4. Pilih **Model obrolan**: **Tercepat (flash-lite)** untuk balasan paling ngebut, **Seimbang (flash)**, atau **Paling pintar (pro)**.
5. Klik **Ngobrol** untuk membuka jendela obrolan karakter itu, tulis di kotak **Pesananmu**, tekan **Enter** untuk kirim (Shift+Enter untuk baris baru).

Jawaban muncul di jendela obrolan **dan** sebagai balon percakapan di samping karakter (bisa dimatikan dengan tanda centang di tab Obrolan). Panduan lengkap: **CARA-OBROLAN-AzurePet.md**.

**Pintasan:**

| Aksi | Hasil |
|---|---|
| Klik kiri pada karakter | memutar animasi "saat diklik" |
| Tahan lalu geser | memindahkan karakter |
| Klik kanan pada karakter | menu: atur / hapus / keluar |

---

## Persyaratan

- **Windows** 10 atau 11 (32-bit maupun 64-bit). Windows 7/8 tidak didukung.
- **macOS** 10.15 Catalina atau lebih baru.
- **Linux** 64-bit x86, dengan compositor aktif (GNOME/KDE/Cinnamon default sudah aktif) agar latar karakter transparan.
- RAM 4 GB (8 GB lebih nyaman untuk banyak karakter sekaligus).
- File model berformat `.glb` / `.gltf` — model tidak disertakan.

---

## Kalau ada masalah

| Masalah | Solusi |
|---|---|
| Karakter tidak muncul / jendela hitam | Update driver kartu grafis. Di dalam Remote Desktop, efek transparan biasanya tidak jalan. |
| Model gagal dimuat | Pastikan file benar-benar `.glb`/`.gltf` dan tidak rusak. Pesan error muncul di daftar karakter. |
| "Windows protected your PC" | Klik **More info** → **Run anyway**. |
| macOS menolak membuka app | Klik kanan app → **Open**, atau System Settings → Privacy & Security → **Open Anyway**. |
| Autostart tidak jalan | Windows: Task Manager → tab Startup. Linux: cek `~/.config/autostart/azurepet.desktop`. |
| Ikon tray tidak terlihat | Windows 11 menyembunyikan ikon baru — klik tanda `^` di taskbar. GNOME butuh ekstensi AppIndicator. |
| Tidak ada kabar versi baru | AzurePet mengecek 12 detik setelah dibuka lalu tiap 6 jam. Cek manual: menu tray → **Cek pembaruan**, atau tombol **Cek pembaruan** di jendela Setelan. Kalau rilis terbaru memang belum ada, jawabannya "sudah versi terbaru" |

---

## Struktur repo

```
.
├── README.md                  file ini
├── icon.png                   ikon aplikasi
├── BACA SAYA - AzurePet.txt   panduan install versi teks (untuk dibagikan bersama installer)
├── CARA-OBROLAN-AzurePet.md   panduan chatbot karakter + aksen Arisu (API key Gemini)
├── CARA-UPDATE-AzurePet.md    cara merilis versi baru supaya pengguna lama dapat pemberitahuan
├── AzurePet.dmg               installer macOS
└── AzurePet-source/           kode sumber aplikasi (Electron 31 + three.js)
    ├── main.js                proses utama: jendela karakter, tray, pengaturan
    ├── pet.html / pet.js      renderer 3D untuk setiap karakter
    ├── settings.html / .js    jendela pengaturan (2 tab: Karakter & Obrolan)
    ├── chat.html / chat.js    jendela obrolan per karakter (streaming)
    ├── bubble.html / .js      balon percakapan di samping karakter
    ├── persona.js             persona bawaan (Arisu Tendou, Key) + contoh dialog aksen
    ├── bahasa.js              kamus Indonesia / English / Basa Sunda
    ├── vendor.js              three.js
    ├── draco/                 dekoder kompresi Draco
    ├── icon.png / icon.ico    ikon aplikasi
    ├── tray.png               ikon tray
    └── installer.nsi          skrip installer Windows (NSIS)
```

### Build dari source

```bash
# siapkan folder aplikasi Electron (Electron v31.7.7) lalu isi resources/app dengan isi AzurePet-source/
# Windows : pakai electron-v31.7.7-win32-ia32.zip  → makensis installer.nsi
#           (folder sunda/ + kiri.bmp harus ada di sebelah installer.nsi)
# macOS   : pakai electron-v31.7.7-darwin-x64.zip  → bungkus jadi .app + .dmg
# Linux   : pakai electron-v31.7.7-linux-x64.zip   → bungkus jadi .deb
```

---

## Keamanan & privasi

- Aplikasi ini **tidak butuh internet** untuk memuat dan menjalankan karakter.
- Fitur **Obrolan** (opsional) mengirim teks pesanmu ke **Google Gemini** memakai API key milikmu sendiri; tidak ada server AzurePet yang terlibat, dan tidak ada suara yang direkam/dikirim. Tanpa API key, fitur obrolan tidak aktif dan aplikasi tetap jalan seperti biasa.
- API key disimpan **hanya** di `config.json` di komputermu (tidak diunggah ke mana pun, tidak ikut terkirim ke GitHub).
- Model `.glb` dan pengaturan hanya dibaca dan disimpan di komputer sendiri:
  - Windows: `%APPDATA%\AzurePet\config.json`
  - macOS: `~/Library/Application Support/AzurePet/config.json`
  - Linux: `~/.config/AzurePet/config.json`
- Aplikasi belum ditandatangani secara digital. Peringatan dari Windows/macOS saat pertama dijalankan adalah konsekuensi dari hal itu, bukan tanda aplikasi berbahaya.

---

## Kredit

- Dibuat dengan [Electron](https://www.electronjs.org/) 31 dan [three.js](https://threejs.org/).
- Ikon aplikasi: milik pembuat proyek ini.
- Model uji coba pengembangan: [Fox dari Khronos glTF Sample Models](https://github.com/KhronosGroup/glTF-Sample-Models) (tidak disertakan dalam paket).
