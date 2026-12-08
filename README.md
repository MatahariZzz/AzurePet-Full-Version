# AzurePet 1.52.16


Karakter 3D yang hidup di desktop. Bisa berjalan-jalan sendiri, diangkat dengan kursor, diganti
modelnya, dan diajak ngobrol (teks di balon obrolan). Tersedia untuk **Windows, macOS, dan Linux**.

Versi ini (**1.52.16**) adalah versi stabil terakhir dari seri 1.52.x — sudah dibangun untuk:

| Platform | Berkas |
|---|---|
| Windows 32-bit (x86) | `AzurePet-1.52.16-Windows-x86-Setup.exe` |
| Windows ARM64 | `AzurePet-1.52.16-Windows-arm64-Setup.exe` |
| macOS Intel (x64) | `AzurePet-1.52.16-macOS-Intel.dmg` |
| macOS Apple Silicon (M1–M5) | `AzurePet-1.52.16-macOS-AppleSilicon.dmg` |
| Linux Debian/Ubuntu x64 | `azurepet_1.52.16_amd64.deb` |
| Linux Debian/Ubuntu ARM64 | `azurepet_1.52.16_arm64.deb` |
| Arch Linux x86_64 | `azurepet-1.52.16-1-x86_64.pkg.tar.zst` |
| Linux (semua distro, tanpa pasang) | `AzurePet-1.52.16-x86_64.AppImage` |

---

## 1. Apa yang bisa dilakukan

- **Karakter di desktop** — model 3D transparan, tanpa jendela, tanpa bingkai. Klik tembus ke
  aplikasi lain, kecuali tepat di badan karakter.
- **Jalan-jalan sendiri** (`AutoWalk`) — mondar-mandir di garis tanah, berhenti kalau sedang
  dipegang, dan menghindar kalau berdesakan dengan karakter lain.
- **Diangkat & digeser** — tarik dengan mouse; tombol tarik dan kotak obrolan hanya muncul saat
  kursor **dekat** karakter (sejak 1.52.15), jadi tidak mengganggu kerja.
- **Banyak karakter sekaligus** — sampai **12** karakter dalam satu layar
  (`MAX_PETS = 12`).
- **Obrolan** — tulis di kotak obrolan kecil di bawah karakter, atau buka jendela **Chat**.
  Balasan muncul di balon di atas kepala karakter.
- **AI (opsional)** — sambungkan kunci API Google Gemini supaya karakternya benar-benar menjawab.
  Tanpa kunci pun aplikasi jalan (balasan bawaan/persona).
- **Persona** — tiap karakter punya nama, kepribadian, gaya bicara, ingatan obrolan dengan
  karakter lain, dan "buku harian" harian.
- **Bahasa** — Indonesia, English, Basa Sunda (termasuk installer-nya).
- **Ukuran, cahaya, tema** — slider ukuran per karakter, pengatur cahaya, tema terang/gelap.
- **Ikut desktop virtual & taskbar** (Windows) — karakter pindah mengikuti desktop virtual, dan
  otomatis "menyingkir" saat kursor masuk area taskbar.
- **Pembaruan** — cek rilis terbaru dari GitHub dan pasang dari dalam aplikasi.

---

## 2. Format model yang didukung

| Ekstensi | Status | Keterangan |
|---|---|---|
| `.glb` / `.gltf` | ✅ | format utama; dukung animasi, DRACO, Meshopt |
| `.vrm` | ✅ | avatar VRM 0.x / 1.0 |
| `.fbx` | ✅ | animasi bawaan terbaca (mis. "Take 001") |
| `.dae` (Collada) | ✅ | tanpa animasi |
| `.pmx` / `.pmd` | ✅ | model MMD; tekstur harus ikut di folder yang sama |
| `.blend` | ⚠️ | **belum bisa** dipasang langsung — muncul pesan "ekspor dulu ke .glb/.fbx" |
| `.abc` (Alembic) | ⚠️ | sama seperti `.blend` |

Catatan tekstur: untuk `.gltf`/`.fbx`/`.dae`/`.pmx`, tekstur dicari **di folder yang sama** dengan
berkas modelnya. Paling aman memakai `.glb` (satu berkas, tekstur sudah di dalam).

Cara memasang model: **Setelan → Tambah karakter**, atau **seret berkas model ke jendela
karakter**.

---

## 3. Berkas setelan

Disimpan sebagai `config.json` di folder data aplikasi:

| OS | Lokasi |
|---|---|
| Windows | `%APPDATA%\AzurePet\config.json` |
| macOS | `~/Library/Application Support/AzurePet/config.json` |
| Linux | `~/.config/AzurePet/config.json` |

Kalau berkas ini rusak, aplikasi otomatis membuat cadangan dan memakai setelan bawaan (sejak
1.50.0). Field yang sering dipakai:

```jsonc
{
  "onTop": true,          // selalu di atas jendela lain
  "bahasa": "id",         // id | en | su
  "tema": "terang",       // terang | gelap
  "cahaya": 1.15,         // pengatur cahaya
  "ikutDesktop": true,    // ikut pindah desktop virtual (Windows)
  "satuJendela": true,    // semua karakter dalam satu jendela; false = satu jendela per karakter
  "interaksi": true,      // karakter bereaksi saat diklik/diambil
  "ai": { "kunci": "", "model": "gemini-3.5-flash-lite",
          "url": "https://generativelanguage.googleapis.com" },
  "nextId": 2,
  "pets": [
    { "id": 1, "modelPath": "C:/.../karakter.glb",
      "size": 280, "speed": 90, "mode": "bottom", "yaw": 0, "autoWalk": true,
      "anims": { "idle": "", "walk": "", "drag": "", "click": "", "bicara": "" },
      "bicara": { "persona": "arisu", "nama": "", "kepribadian": "", "gaya": "",
                  "gelembung": true, "warna": "", "riwayat": [], "ingatan": [] } }
  ]
}
```

`mode` karakter: `bottom` (menapak garis tanah), `jendela` (menempel jendela lain), `free`
(bebas di mana saja).

---

## 4. Struktur kode sumber

Semua berkas ada di satu folder (tidak ada build step untuk JS — langsung dijalankan Electron).

| Berkas | Ukuran | Isi |
|---|---|---|
| `main.js` | 196 KB | **proses utama**: jendela, posisi karakter, gerak, klik-tembus, tray, config, IPC, updater |
| `pet.js` | 54 KB | renderer karakter: three.js, pemuatan model, animasi, kamera, halo, kotak obrolan |
| `stage.js` | 3,6 KB | renderer "panggung" (1.52.0): satu jendela penuh yang menampung semua karakter |
| `vendor.js` | 984 KB | bundel three.js 0.160.0 + GLTFLoader, DRACOLoader, MeshoptDecoder, FBXLoader, ColladaLoader, MMDLoader |
| `bubble.js` | 2,7 KB | balon teks di atas kepala karakter |
| `chat.js` | 16 KB | jendela obrolan (daftar karakter + percakapan) |
| `settings.js` / `settings.html` | 25 KB / 20 KB | jendela Setelan |
| `persona.js` | 250 KB | kumpulan persona bawaan + aturan gaya bicara |
| `bahasa.js` | 41 KB | kamus 3 bahasa (id / en / su) |
| `desktop.js` | 7 KB | dukungan desktop virtual Windows |
| `update.js` / `update.html` | 4,3 KB / 7,8 KB | kendali jendela pembaruan |
| `draco/` | — | decoder DRACO (`draco_decoder.wasm` dll.) |
| `sunda/` | — | bahasa Sunda untuk installer NSIS |
| `installer.nsi` | 7,5 KB | skrip installer Windows (NSIS, 3 bahasa) |
| `buat-kiri.py` | 1,5 KB | pembuat gambar samping installer (`kiri.bmp`) |
| `icon.ico`, `icon.png`, `tray.png` | — | ikon aplikasi, ikon tray |
| `package.json` | 99 B | nama, versi, `main` |

### Alur singkat

```
main.js (proses utama)
 ├─ stage.js  ← satu BrowserWindow transparan seluas layar
 │    └─ iframe pet.html/pet.js  (satu per karakter) → three.js render model
 ├─ bubble.html/bubble.js  ← balon teks (jendela terpisah, selalu di atas)
 ├─ chat.html/chat.js      ← jendela obrolan
 ├─ settings.html/settings.js
 └─ update.html/update.js
```

Koordinat karakter disimpan dalam **koordinat layar** di proses utama; renderer hanya menggambar.
Karena itu karakter tidak bergeser saat jendela dipindah atau ukuran layar berubah.

---

## 5. Cara menjalankan dari sumber

```bash
npm install electron@31.7.7 --save-dev     # atau pakai Electron 31.7.7 yang sudah ada
npx electron .                             # jalankan langsung
```

Opsi `--hidden` membuat aplikasi mulai tanpa jendela setelan (langsung ke karakter).

## 6. Cara membangun paket

Semua build dilakukan dengan **Electron 31.7.7** dan berkas aplikasi yang sama — hanya binarinya
yang berbeda per platform:

| Target | Cara singkat |
|---|---|
| Windows (NSIS) | siapkan `win/` dari `electron-v31.7.7-win32-{ia32,arm64,x64}.zip`, taruh berkas app di `win/resources/app`, `makensis -DOUTNAME=... installer.nsi` |
| macOS | `Electron.app` → `AzurePet.app`, ganti nama biner + 4 helper, sunting `Info.plist`, tanda tangani ad-hoc, bungkus jadi `.dmg` |
| Linux `.deb` | `/opt/AzurePet` + `/usr/bin/azurepet` + `.desktop` + `chrome-sandbox` setuid lewat `postinst`, lalu `dpkg-deb --build` |
| Arch | `.PKGINFO` + `.MTREE` + `.INSTALL`, lalu `tar --zstd` |
| AppImage | AppDir (`AppRun`, `.desktop`, ikon, `usr/lib/azurepet`) + `appimagetool` |

Detail langkah tiap platform ada di berkas `LAPORAN-*.md` di folder ini.

---

## 7. Pembaruan otomatis

`main.js` mengecek rilis terbaru dari:

```
https://api.github.com/repos/MatahariZzz/AzurePet-Full-Version/releases/latest
```

Bisa dialihkan tanpa membangun ulang aplikasi: isi `"updateUrl"` di `config.json`, atau set
variabel lingkungan `AZUREPET_RILIS_UJI` (untuk pengujian). Catatan rilis ditampilkan rapi di
jendela pembaruan (sejak 1.51.2).

---

## 8. Masalah yang sering muncul

| Gejala | Sebab & solusi |
|---|---|
| Karakter tidak muncul | model gagal dimuat — cek ekstensi dan tekstur di folder yang sama; status muncul di Setelan |
| `.blend` / `.abc` ditolak | memang belum didukung, ekspor dulu ke `.glb` (Blender: File ▸ Export ▸ glTF 2.0) |
| Balon tidak hilang | sudah diperbaiki di 1.52.14; kalau masih, kirim log |
| Kursor "tertutup" jendela karakter | jendela karakter tembus klik; klik hanya ditangkap tepat di badan karakter (1.52.15) |
| macOS: "unidentified developer" | normal (belum dinotarisasi Apple) — klik kanan ▸ Open, atau `xattr -dr com.apple.quarantine /Applications/AzurePet.app` |
| Linux AppImage error FUSE | `sudo pacman -S fuse2` (Arch) atau jalankan `--appimage-extract-and-run` |
| Linux: layar hitam / GPU error | jalankan dengan `--disable-gpu` |

---

## 9. Riwayat singkat seri 1.52.x

| Versi | Perubahan utama |
|---|---|
| 1.52.16 | **jenis berkas model baru**: `.fbx`, `.dae`, `.pmx`/`.pmd` (+ `.blend`/`.abc` diterima dengan pesan jelas) |
| 1.52.15 | jangkauan kursor dipersempit — tombol tarik & kotak obrolan hanya muncul saat dekat |
| 1.52.14 | obrolan dari kotak kecil maupun jendela Chat selalu terkirim & dijawab; balon tidak berkedip |
| 1.52.13 | karakter tidak lagi "menghilang" saat semua disembunyikan; pose skeleton tidak dibuang |
| 1.52.12 | ukuran karakter & garis tanah dirapikan |
| 1.52.11 | slider Ukuran kembali berfungsi |
| 1.52.10 | ukuran karakter disamakan dengan acuan 1.52.9/1.51.x |
| 1.52.9 | seluruh badan karakter terlihat (tidak terpotong) |
| 1.52.0 | **satu jendela panggung** untuk semua karakter (sebelumnya satu jendela per karakter) |

(Catatan: 1.52.17 sempat dibuat — jendela karakter mengikuti badan — tetapi dibatalkan atas
permintaan, karena mengganggu. Versi yang dipakai adalah 1.52.16.)

---

## 10. Lisensi & pihak ketiga

- Kode aplikasi AzurePet: milik pembuatnya (MatahariZzz).
- **Electron** 31.7.7 — MIT.
- **three.js** 0.160.0 + loader (GLTF, DRACO, Meshopt, FBX, Collada, MMD) — MIT.
- Model 3D yang dipakai untuk pengujian (`Soldier.glb`, `a.vrm`, dll.) **bukan** bagian dari
  aplikasi dan tidak disertakan dalam paket — itu milik proyek masing-masing.

---

*README ini untuk AzurePet 1.52.16 — dibuat 15 November 2026.*
