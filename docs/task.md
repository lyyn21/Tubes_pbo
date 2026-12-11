# Task List: Sakura Onsen Front Desk (Resepsionis)

Legenda: `[ ]` belum, `[x]` selesai. Estimasi: S ≤ 2 jam, M ≤ 1 hari, L > 1 hari.
Urutan: **domain OOP dan test dulu, UI menyusul**.

## Fase 0: Persiapan
- [x] (S) Putuskan nama hotel, harga dasar tiap tipe, jam check-in/out, jawab pertanyaan terbuka di PRD
- [x] (S) Buat repo Git, branch `main`/`dev`, bagi tugas anggota
- [x] (S) Inisialisasi Spring Boot 3 (Web, Thymeleaf, Validation, Security, Test), Java 17+
- [x] (S) Susun struktur paket sesuai PRD
- [x] (S) Taruh `prd.md`, `task.md`, `styleguide.md`, `skill.md` di `/docs`

## Fase 1: Domain dan OOP
- [ ] (M) `DateRange` (`overlaps`, `nights`, validasi `end > start`)
- [ ] (S) Enum `BookingStatus`, `RoomStatus` + aturan transisi
- [ ] (M) `User` (abstract) + `Receptionist`
- [ ] (M) `Room` (abstract) + `StandardRoom`, `DeluxeRoom`, `Suite`
- [ ] (S) `Customer` (validasi nama, identitas, telepon, email)
- [ ] (M) `PricingStrategy` + `RegularPricing`, `WeekendPricing`, `DiscountPricing`
- [ ] (M) `Booking` (`calculateTotal`, `cancel`, `checkIn`, `checkOut`) dengan transisi status tervalidasi
- [ ] (S) `PaymentMethod` + `CashPayment`, `QrisPayment`; `Payment`
- [ ] (S) `Invoice` + generator nomor invoice dan kode booking
- [ ] (S) `Repository<T>` + `InMemoryRepository<T>`; repository turunan
- [ ] (M) `AvailabilityChecker` (overlap, cari kamar kosong, abaikan `MAINTENANCE`)
- [ ] (M) `ReservationService` (buat, ubah, batalkan, check-in, check-out)
- [ ] (M) `BillingService` (terima pembayaran, sisa tagihan, buat invoice)
- [ ] (S) `RoomService`, `CustomerService` (CRUD + aturan hapus)
- [ ] (M) `AuthService` + BCrypt
- [ ] (M) `ReportGenerator` + `CsvReportGenerator`, `ConsoleReportGenerator`; `ReportService` (okupansi dan pendapatan harian/bulanan)
- [ ] (S) `SeedData`: 8–12 kamar, 2 akun resepsionis, 10 tamu, 15 booking campur status

## Fase 2: Pengujian Unit
- [ ] (M) `DateRange.overlaps` (overlap, bersebelahan, di dalam, identik)
- [ ] (M) `AvailabilityChecker` (back-to-back diterima, maintenance dikecualikan)
- [ ] (M) Tiap `PricingStrategy` + perbandingan polimorfik Suite vs Standard
- [ ] (M) Transisi status booking dan status kamar
- [ ] (S) Validasi: check-out ≤ check-in, tanggal lampau, harga negatif
- [ ] (M) `BillingService`: DP, pelunasan, sisa, total invoice = total booking
- [ ] (S) `ReportService` dan keluaran CSV
- [ ] (S) Target cakupan ≥ 80% untuk `service`, `pricing`

## Fase 3: Keamanan dan API
- [ ] (M) `SecurityConfig`: form login, logout, CSRF, idle timeout 30 menit, proteksi semua rute
- [ ] (S) DTO + Bean Validation
- [ ] (S) `@ControllerAdvice`: 400 validasi, 401, 404, 409 bentrok
- [ ] (M) Endpoint kamar dan ketersediaan
- [ ] (M) Endpoint tamu (+ pencarian `q`)
- [ ] (M) `POST /api/quote` dan `POST/PUT /api/bookings`
- [ ] (M) Aksi booking: cancel, check-in, check-out, payments
- [ ] (S) Endpoint invoice dan dashboard `GET /api/dashboard/today`
- [ ] (M) Endpoint laporan + `export.csv`
- [ ] (M) Test integrasi (MockMvc): login, alur walk-in lengkap, akses tanpa login ditolak

## Fase 4: Fondasi Desain
- [ ] (S) Token CSS, font Shippori Mincho + Zen Kaku Gothic New (+ font angka tabular)
- [ ] (M) Layout aplikasi: sidebar, topbar (pencarian global, nama petugas, logout), fragment Thymeleaf
- [ ] (M) Komponen: tombol, input, tabel data, badge status, kartu statistik, modal, toast, tab, date-range picker
- [ ] (S) Tampilan kosong, memuat, dan error
- [ ] (S) `prefers-reduced-motion` dan fokus keyboard

## Fase 5: Halaman
- [ ] (L) `/login`: hero sakura di onsen malam (lapisan SVG, kelopak Canvas, uap, lentera) + form
- [ ] (M) `/dashboard`: kartu ringkas, daftar kedatangan/keberangkatan hari ini, aksi cepat
- [ ] (M) `/rooms`: papan status + ubah status cepat
- [ ] (L) Timeline ketersediaan 14–30 hari
- [ ] (M) Form tambah/ubah kamar
- [ ] (M) `/guests` + profil + riwayat; pencarian instan
- [ ] (L) `/bookings/new`: wizard 5 langkah dengan tambah tamu inline dan ringkasan harga langsung
- [ ] (M) `/bookings`: tabel, filter, cari
- [ ] (L) `/bookings/{code}`: detail + aksi (check-in, check-out, ubah, batalkan, bayar)
- [ ] (M) Modal pembayaran (DP/pelunasan, Cash/QRIS)
- [ ] (M) `/invoices/{code}`: tampilan cetak
- [ ] (M) `/reports`: grafik/tabel + ekspor CSV
- [ ] (S) Halaman 404/403 bertema (kelopak jatuh)
- [ ] (S) Pintasan keyboard (`/`, `N`) dan draft form di `localStorage`

## Fase 6: Kualitas dan Penyelesaian
- [ ] (M) Uji alur penuh sebagai resepsionis (walk-in, telepon, batal, ubah, check-in/out, laporan shift)
- [ ] (S) Uji responsif (360, 768, 1280 px)
- [ ] (S) Audit kontras dan aksesibilitas (Lighthouse ≥ 90)
- [ ] (S) Uji performa animasi login di perangkat menengah
- [ ] (M) Dokumentasi: UML final (relasi 1-N + tipe data), README, cara menjalankan, akun demo
- [ ] (M) Siapkan demo dan skenario presentasi (tunjukkan 4 pilar OOP di kode)
- [ ] (S) Sinkronkan laporan/proposal dengan implementasi

## Fase 7 (Opsional)
- [ ] Peran Admin + manajemen akun resepsionis
- [ ] `FileRepository<T>` atau SQLite
- [ ] Log aktivitas penuh dan laporan shift per petugas
- [ ] Multi-bahasa, notifikasi

## Definition of Done
- Semua test hijau; tidak ada double booking pada skenario uji
- Semua rute (kecuali `/login`) butuh sesi
- Total booking = invoice = jumlah pembayaran + sisa
- Mengikuti `styleguide.md`
- Berjalan dengan `./mvnw spring-boot:run` tanpa konfigurasi tambahan
