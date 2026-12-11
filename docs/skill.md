---
name: sakura-onsen-frontdesk-builder
description: Panduan untuk AI agent saat membangun, memperluas, atau memperbaiki aplikasi web internal resepsionis hotel "Sakura Onsen Front Desk" (Java Spring Boot, tema malam Jepang dengan pohon sakura di onsen). Gunakan setiap kali mengerjakan kode, UI, atau dokumentasi proyek ini.
---

# Skill: Sakura Onsen Front Desk Builder

## 1. Konteks Proyek
Web app **internal untuk resepsionis** (bukan untuk tamu): login, dashboard harian, papan kamar, manajemen tamu, reservasi walk-in/telepon, check-in/out, harga dinamis, pembayaran, invoice, dan laporan okupansi/pendapatan (CSV). Tema visual: malam Jepang, **pohon sakura di tengah onsen** (ilustrasi penuh di halaman login, aksen halus di dalam aplikasi). Proyek ini adalah Tugas Besar PBO Kelompok 7 (Telkom University Purwokerto), sehingga **penerapan OOP harus jelas dan mudah dijelaskan**.

**Tidak ada** halaman publik, booking oleh tamu, atau peran Admin di v1. Jangan menambahkannya kecuali diminta.

## 2. Urutan Membaca (Wajib)
1. `prd.md`: fitur, aturan bisnis, model data, endpoint
2. `styleguide.md`: warna, font, komponen, animasi, aksesibilitas
3. `task.md`: urutan dan status pengerjaan

Konflik: **prd.md** menang untuk perilaku, **styleguide.md** untuk tampilan. Jangan menebak; catat asumsi di jawaban akhir.

## 3. Stack
- Java 17+, Spring Boot 3.x (Web, Thymeleaf, Validation, **Security**), JUnit 5, MockMvc
- Frontend: Thymeleaf + CSS/JS murni (tanpa framework SPA kecuali diminta)
- Penyimpanan v1: `InMemoryRepository<T>` + `SeedData`; `localStorage` hanya untuk draft form dan preferensi UI (selalu dalam try/catch)
- Build: `./mvnw spring-boot:run`, `./mvnw test`

## 4. Aturan OOP (Tidak Boleh Dilanggar)
| Konsep | Aturan |
|--------|--------|
| Inheritance | `Receptionist` mewarisi `User`; `StandardRoom`, `DeluxeRoom`, `Suite` mewarisi `Room` |
| Abstract class | `User` dan `Room` abstrak; `Room` punya `getRoomType()`, `getAmenities()` abstrak |
| Interface | `PricingStrategy`, `PaymentMethod`, `ReportGenerator`, `Repository<T>` |
| Polymorphism | `Booking.calculateTotal()` memanggil `PricingStrategy`; laporan lewat `ReportGenerator`; pembayaran lewat `PaymentMethod`, tanpa `if/switch` pada tipe |
| Encapsulation | Atribut `private`; validasi dan transisi status di model/service |

Larangan:
- Tidak memakai `instanceof`/`switch` pada tipe kamar, strategi harga, atau metode bayar
- Tidak menaruh logika bisnis di controller, template, atau JS saja
- Tidak memakai `double`/`float` untuk uang (pakai `BigDecimal`) dan tidak memakai `Date`/`Calendar` (pakai `java.time`)
- Menambah tipe kamar/strategi/metode bayar/format laporan baru **tidak boleh** mengubah service yang ada

## 5. Aturan Bisnis Kunci
- `checkOut > checkIn`, minimal 1 malam; tanggal lampau ditolak (kecuali pencatatan yang jelas diizinkan PRD)
- Overlap: `a.start < b.end && b.start < a.end`; back-to-back **diperbolehkan**
- Hanya `CONFIRMED` dan `CHECKED_IN` yang memblokir kamar; kamar `MAINTENANCE` tidak dapat dipesan
- Status booking: `CONFIRMED → CHECKED_IN → CHECKED_OUT`, `CONFIRMED → CANCELLED` (wajib alasan); transisi lain ditolak
- Check-in mengubah kamar menjadi `OCCUPIED`; check-out menjadi `CLEANING`
- Check-out dengan sisa tagihan butuh pelunasan atau konfirmasi eksplisit
- Hapus kamar/tamu ditolak jika punya booking aktif atau mendatang
- Total booking = jumlah rincian malam = total invoice; pembayaran sebagian (DP) menghitung sisa dengan benar
- Setiap pembayaran dan booking mencatat petugas (`Receptionist`) dan waktu
- Semua rute kecuali `/login` butuh sesi; validasi server selalu ada

## 6. Aturan Desain (Ringkasan styleguide.md)
- Hanya token warna di `styleguide.md`; tanpa `#FFF`/`#000`
- Font: Shippori Mincho (judul/angka besar), Zen Kaku Gothic New (UI); angka `tabular-nums`; uang `Rp 1.250.000`
- Login: hero sakura di onsen penuh animasi. Di dalam aplikasi: tenang, padat, **tanpa animasi dekoratif besar**
- Status selalu ikon + teks + warna
- Aksi utama ≤ 3 klik dari dashboard; tombol **Reservasi Baru** selalu terlihat; pintasan `/` dan `N`
- Hormati `prefers-reduced-motion`; kontras ≥ 4,5:1; target sentuh ≥ 44 px
- Prioritas desktop/tablet, tetap berfungsi di 360 px

## 7. Cara Bekerja
1. Ambil **satu** tugas dari `task.md`, urut per fase (domain dan test dulu, UI belakangan)
2. Tulis test bersama kodenya; jalankan `./mvnw test` sebelum menyatakan selesai
3. Tandai `[x]` di `task.md` hanya jika kode, test, dan perilaku sesuai PRD
4. Perubahan kecil dan terarah; jangan merombak struktur paket tanpa alasan
5. Komentar kode berbahasa Indonesia secukupnya; nama kelas/method berbahasa Inggris sesuai proposal
6. Bila permintaan bertentangan dengan PRD atau butuh keputusan bisnis (harga, diskon, hak akses, jam check-in), **tanyakan atau catat sebagai asumsi**

## 8. Struktur Paket
```
com.sakuraonsen
├── model        User, Receptionist, Room, StandardRoom, DeluxeRoom, Suite, Customer, Booking, BookingStatus, RoomStatus, DateRange, Payment, Invoice
├── pricing      PricingStrategy, RegularPricing, WeekendPricing, DiscountPricing
├── payment      PaymentMethod, CashPayment, QrisPayment
├── report       ReportGenerator, CsvReportGenerator, ConsoleReportGenerator, ReportSummary
├── repository   Repository<T>, InMemoryRepository<T>, User/Room/Customer/BookingRepository
├── service      AuthService, RoomService, CustomerService, ReservationService, AvailabilityChecker, BillingService, ReportService
├── web          controller, dto
└── config       SecurityConfig, SeedData, WebConfig
```

## 9. Konvensi Kode
- REST di `/api/...`, halaman Thymeleaf; error via `@ControllerAdvice` (400 validasi, 401 belum login, 404, 409 bentrok jadwal)
- DTO terpisah dari model; jangan mengekspos model langsung
- Bean Validation pada DTO; password BCrypt; CSRF aktif; escape output
- CSS: variabel di `:root`, kelas BEM sederhana; JS modular tanpa jQuery
- Akun seed demo didokumentasikan di README (jangan memakai password lemah di dokumentasi produksi)

## 10. Checklist Sebelum Menyatakan Selesai
- [ ] Sesuai `prd.md` dan `styleguide.md`
- [ ] Tidak ada `instanceof`/`switch` tipe pada harga, bayar, laporan
- [ ] Test baru ditulis dan seluruh test lulus
- [ ] Overlap, back-to-back, check-out ≤ check-in, transisi status, DP/pelunasan teruji
- [ ] Rute tanpa login ditolak
- [ ] Animasi mati saat reduced-motion; responsif 360/768/1280 px
- [ ] `task.md` diperbarui; asumsi dan pertanyaan terbuka dicatat

## 11. Format Jawaban Akhir
Singkat, Bahasa Indonesia: (1) apa yang diubah, (2) file yang disentuh, (3) cara menjalankan/menguji, (4) asumsi atau pertanyaan terbuka.
