# Style Guide: "Sakura Onsen Front Desk"

Konsep: **malam di onsen Jepang**. Aplikasi ini alat kerja resepsionis, sering dipakai berjam-jam dan di shift malam. Karena itu ada dua mode ekspresi:

| Area | Peran visual |
|------|--------------|
| **Login** | Panggung penuh: pohon sakura di tengah onsen, bulan, lentera, uap, kelopak jatuh |
| **Aplikasi (dashboard dan seterusnya)** | Tenang, padat informasi, cepat dibaca. Sakura hadir sebagai **aksen** (warna, ornamen halus, ikon), bukan animasi besar |

Rasa yang dituju: **tenang, hangat, rapi, efisien**. Hindari ramai, norak, dan terlalu "anime".

## 1. Prinsip Desain
1. **Kecepatan dulu.** Aksi umum harus terlihat dan mudah dijangkau; tidak ada dekorasi yang memperlambat.
2. **Ma (間), ruang kosong.** Beri napas, tetapi tabel dan papan tetap padat secukupnya.
3. **Hangat di tengah gelap.** Latar gelap rendah silau; cahaya hangat (lentera) untuk hal penting.
4. **Status terbaca sekilas.** Warna + ikon + teks; tidak pernah warna saja.
5. **Gerak hanya saat bermakna.** Animasi dekoratif hanya di login.

## 2. Palet Warna

| Token | Hex | Pemakaian |
|-------|-----|-----------|
| `--night-950` | `#0B0A14` | Latar terdalam, sidebar |
| `--night-900` | `#12101F` | Latar halaman |
| `--night-800` | `#1B1830` | Kartu, panel, tabel |
| `--night-700` | `#2A2646` | Border, divider, hover baris |
| `--sakura-300` | `#F7C6D4` | Highlight lembut, ornamen |
| `--sakura-400` | `#F2A7BE` | Link, aksen, item menu aktif |
| `--sakura-500` | `#E57C9C` | Tombol utama, fokus |
| `--sakura-700` | `#B04E70` | Hover/pressed tombol utama |
| `--lantern-300` | `#FFD59A` | Cahaya, ring fokus |
| `--lantern-500` | `#F4A950` | Harga, angka penting, peringatan |
| `--moon-100` | `#F5F1E6` | Teks utama |
| `--moon-300` | `#CFC9D9` | Teks sekunder |
| `--water-300` | `#8FC3D9` | Info, "dikonfirmasi" |
| `--water-500` | `#3E6F8E` | Air onsen, grafik sekunder |
| `--success` | `#7FC8A0` | Tersedia, lunas, berhasil |
| `--warning` | `#F4A950` | Perlu perhatian |
| `--danger` | `#E5718A` | Error, batal, tertunggak |
| `--steam` | `rgba(245,241,230,.08)` | Lapisan uap (login) |

Aturan: tanpa `#FFF`/`#000`; satu aksen dominan per layar (sakura untuk aksi, lantern untuk angka/harga).

```css
:root{
  --night-950:#0B0A14; --night-900:#12101F; --night-800:#1B1830; --night-700:#2A2646;
  --sakura-300:#F7C6D4; --sakura-400:#F2A7BE; --sakura-500:#E57C9C; --sakura-700:#B04E70;
  --lantern-300:#FFD59A; --lantern-500:#F4A950;
  --moon-100:#F5F1E6; --moon-300:#CFC9D9;
  --water-300:#8FC3D9; --water-500:#3E6F8E;
  --success:#7FC8A0; --warning:#F4A950; --danger:#E5718A;
  --steam:rgba(245,241,230,.08);
  --radius-sm:8px; --radius-md:12px; --radius-lg:20px; --radius-pill:999px;
  --shadow-card:0 8px 24px rgba(0,0,0,.3);
  --glow-lantern:0 0 20px rgba(244,169,80,.4);
  --ease-soft:cubic-bezier(.22,.61,.36,1);
}
body{background:var(--night-900);color:var(--moon-100)}
```

## 3. Tipografi

| Peran | Font | Fallback |
|-------|------|----------|
| Judul halaman, angka besar | **Shippori Mincho** (600) | "Noto Serif JP", serif |
| UI, tabel, form | **Zen Kaku Gothic New** (400, 500, 700) | "Noto Sans JP", system-ui, sans-serif |

- Tabel dan angka uang: `font-variant-numeric: tabular-nums` agar kolom rapi.
- Skala: Judul halaman 28 px, seksi 20 px, isi 16 px, tabel 15 px, label/caption 13 px. Hero login: Display 40 → 64 px.
- Format uang konsisten: `Rp 1.250.000`, tanggal `Jum, 11 Des 2026`, jam 24 jam `14:00`.
- Ornamen kanji kecil (桜, 温泉) hanya dekoratif di login/sidebar.

## 4. Layout Aplikasi
- **Sidebar kiri** 240 px (collapse ke ikon 72 px): Dashboard, Kamar, Reservasi, Tamu, Laporan; di bawah: nama petugas dan Keluar.
- **Topbar:** pencarian global (kode booking, nama tamu, nomor kamar) + tombol **Reservasi Baru** (primer, selalu terlihat) + tanggal/jam.
- Konten maks 1440 px, gutter 24 px. Skala spasi: 4, 8, 12, 16, 24, 32, 48.
- Tablet/mobile: sidebar menjadi menu bawah atau drawer.

## 5. Komponen

### Tombol
| Varian | Gaya |
|--------|------|
| Primer | `sakura-500`, teks `night-950`, hover `sakura-700` |
| Sekunder | Border `sakura-400`, teks `sakura-300` |
| Bahaya | Border/teks `danger` (batalkan, hapus); selalu dengan konfirmasi |
| Hantu | Teks `moon-300` |
Tinggi 44 px (kompak 36 px di tabel). Fokus: ring 2 px `lantern-300`.

### Kartu Statistik (Dashboard)
Latar `night-800`, border `night-700`, angka besar Shippori Mincho, label `moon-300`, ikon garis tipis. Kartu: **Kedatangan**, **Keberangkatan**, **Menginap**, **Kamar Tersedia**, **Okupansi %**.

### Tabel Data
Header `night-950`, baris `night-800`, hover `night-700`, zebra opsional; kolom aksi di kanan; kolom angka rata kanan; header lengket saat scroll; maksimal 25 baris per halaman.

### Papan Kamar
Kartu kecil per kamar: nomor kamar besar, tipe, tamu (jika terisi). Warna sisi kiri sesuai status.

### Timeline Ketersediaan
Baris = kamar, kolom = hari. Blok booking berwarna sesuai status; akhir pekan kolom sedikit lebih terang; hari ini ditandai garis `lantern-500`. Klik sel kosong membuka Reservasi Baru dengan tanggal/kamar terisi.

### Badge Status
| Status | Warna | Ikon |
|--------|-------|------|
| CONFIRMED | `water-300` | kalender |
| CHECKED_IN | `success` | kunci |
| CHECKED_OUT | `moon-300` | centang |
| CANCELLED | `danger` | silang |
| Kamar AVAILABLE | `success` | titik |
| Kamar OCCUPIED | `sakura-400` | orang |
| Kamar CLEANING | `lantern-500` | sapu |
| Kamar MAINTENANCE | `moon-300` | kunci pas |

### Form
Input tinggi 44 px, label di atas, fokus border `sakura-400`. Error di bawah field dengan ikon, `aria-live="polite"`. Pencarian tamu: dropdown hasil dengan nama, telepon, ID; opsi "Tambah tamu baru" tanpa meninggalkan wizard.

### Wizard Reservasi
Stepper 5 langkah: **Tanggal → Kamar → Tamu → Ringkasan → Konfirmasi**. Ringkasan harga di panel kanan yang selalu terlihat: rincian per malam, strategi harga (badge), total (angka `lantern-500`, besar). Penanda langkah seperti lentera kecil; aktif menyala.

### Modal Pembayaran
Total, sudah dibayar, sisa; pilih metode (Cash/QRIS); input jumlah; untuk Cash tampil kembalian; tombol "Terima & Cetak Invoice".

### Modal Konfirmasi
Untuk tindakan tak terbalik (batalkan, check-out dengan tagihan belum lunas): jelaskan akibat, tombol bahaya di kanan, "Kembali" di kiri.

### Toast
Muncul dari bawah kanan, 4 detik; sukses (`success`), error (`danger`) dengan teks jelas.

### Grafik (Laporan)
Garis/batang sederhana, warna `sakura-400` (okupansi), `lantern-500` (pendapatan), `water-300` (pembanding); sumbu dan label `moon-300`; tabel data di bawah grafik; tidak ada 3D.

## 6. Halaman Login: Sakura di Onsen (Elemen Pusat)

Lapisan dari belakang ke depan:
1. **Langit malam**: gradien `night-950` ke `night-800`, bintang berkelip sangat pelan
2. **Bulan**: `moon-100` dengan halo lembut di belakang pohon
3. **Siluet pegunungan/kabut**: dua lapis gelap dengan blur
4. **Pohon sakura**: besar di tengah, kanopi `sakura-300/400` dengan cahaya bulan di tepi, batang gelap melengkung
5. **Kolam onsen**: batu gelap melingkar, air `water-500`, pantulan pohon dan bulan (terbalik, blur, opasitas 35%)
6. **Lentera batu (tōrō)** kiri dan kanan, glow `lantern-300` berkedip lambat
7. **Uap**: 3 lapis gradien `--steam` naik dan menyamping
8. **Kelopak jatuh** (Canvas) di depan, sebagian mendarat di air
9. **Kartu login** di sisi kanan (desktop) atau di bawah pohon (mobile): latar `night-800` 85% + blur, logo, field username/password, tombol primer "Masuk"

Pesan error login: "Username atau password salah." (tidak membocorkan yang mana).

### Di dalam aplikasi
Ornamen sakura hanya: logo kelopak di sidebar, pola *seigaiha* 4% di latar kartu kosong, ilustrasi kecil di empty state (ranting sakura), dan halaman 404 dengan kelopak jatuh. Tanpa animasi besar.

## 7. Gerak dan Animasi
| Elemen | Durasi | Catatan |
|--------|--------|---------|
| Kelopak jatuh (login) | 8–16 s | 20 (mobile) / 50 (desktop) kelopak |
| Uap (login) | 18–30 s loop | Opasitas 0–0,12 |
| Lentera berkedip (login) | 3–5 s | ±15% intensitas |
| Hover/transisi UI | 150–200 ms | `--ease-soft` |
| Modal/toast | 200 ms | fade + naik 8 px |
| Skeleton memuat | 1,2 s | denyut halus |

Pada `prefers-reduced-motion: reduce`: matikan kelopak, uap, kedip, denyut; hero statis.
```css
@media (prefers-reduced-motion: reduce){
  *{animation:none!important;transition:none!important}
  .petal-canvas,.steam{display:none}
}
```

## 8. Ikon dan Citra
- Ikon garis 1,5 px sudut membulat (Lucide/Phosphor), `moon-300`, aktif `sakura-400`.
- Ilustrasi login: semi-flat dengan gradien dan cahaya lembut (SVG), bukan kartun.
- Foto kamar (jika dipakai di detail kamar): tone hangat, kontras rendah.
- Hindari: karakter anime, simbol agama, bendera, stereotip.

## 9. Nada Bahasa (UI Copy)
- Singkat, sopan, jelas, Bahasa Indonesia. Istilah Jepang hanya di login/sapaan ("Selamat malam, Rina").
- Tombol berupa kata kerja: "Reservasi Baru", "Check-in", "Terima Pembayaran", "Cetak Invoice".
- Error membantu: "Kamar 204 sudah dipesan 12–14 Des. Pilih tanggal atau kamar lain."
- Empty state menenangkan dan memberi aksi: "Belum ada kedatangan hari ini."

## 10. Aksesibilitas
- Kontras teks ≥ 4,5:1 (periksa `sakura-500` sebagai latar tombol dengan teks `night-950`).
- Status memakai ikon + teks, bukan warna saja.
- Semua aksi dapat dicapai keyboard; urutan tab logis; target sentuh ≥ 44 px.
- Pintasan: `/` fokus pencarian, `N` reservasi baru, `Esc` tutup modal.
- Kanvas animasi `aria-hidden="true"`; gambar bermakna punya `alt`.
- Tabel memakai `<th scope>`; form `label` terhubung; error `aria-live`.

## 11. Responsif
| Breakpoint | Lebar | Catatan |
|------------|-------|---------|
| `sm` | ≥ 480 px | |
| `md` | ≥ 768 px | Tablet: sidebar collapse, tabel scroll horizontal |
| `lg` | ≥ 1024 px | Layout penuh |
| `xl` | ≥ 1280 px | Konten maks 1440 px |

Prioritas: desktop/tablet meja depan; mobile tetap berfungsi.

## 12. Cetak (Invoice)
Latar putih, teks `night-900`, aksen `sakura-700`; tanpa sidebar/topbar/animasi; berisi logo, nomor invoice, tamu, kamar, rincian per malam, strategi harga, pembayaran, sisa, petugas, tanda tangan.

## 13. Daftar Periksa Sebelum Rilis
- [ ] Hanya memakai token di atas
- [ ] Font termuat dengan `font-display: swap`; angka memakai `tabular-nums`
- [ ] Animasi dekoratif hanya di login dan mati saat reduced-motion
- [ ] Status selalu ikon + teks
- [ ] Kontras lolos di semua halaman
- [ ] Alur walk-in dapat dilakukan murni dengan keyboard
- [ ] Invoice tampil benar saat dicetak
