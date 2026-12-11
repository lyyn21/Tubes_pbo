# PRD: Sakura Onsen Front Desk (HRS untuk Resepsionis)

> Revisi: aplikasi web **khusus resepsionis** (internal, bukan untuk tamu). Turunan dari Proposal Tugas Besar PBO Kelompok 7, Sistem Reservasi Hotel (HRS), Telkom University Purwokerto.
> Nama "Sakura Onsen" adalah placeholder, silakan diganti.

## 1. Ringkasan

Web app internal untuk **resepsionis hotel** mencatat tamu, mengecek ketersediaan kamar, membuat reservasi (walk-in/telepon/pesan singkat), check-in/check-out, menghitung tarif otomatis, menerima pembayaran, mencetak invoice, dan melihat laporan shift. Seluruh logika memakai desain OOP dari proposal dan dibangun dengan **Java Spring Boot**.

Tema visual tetap **Jepang malam: pohon sakura di tengah onsen**, tetapi dipakai bijak: ilustrasi penuh di halaman login, lalu antarmuka kerja yang tenang, padat informasi, dan nyaman untuk shift panjang.

## 2. Tujuan

| # | Tujuan | Indikator |
|---|--------|-----------|
| 1 | Resepsionis membuat reservasi dengan cepat dan akurat | Reservasi walk-in selesai < 90 detik |
| 2 | Tidak ada double booking | Overlap selalu ditolak (unit test) |
| 3 | Tarif dihitung otomatis dan transparan | Total = `calculateTotal()`, rincian per malam ditampilkan |
| 4 | Operasional harian terlihat dalam satu layar | Dashboard menampilkan kedatangan, keberangkatan, tamu menginap, okupansi |
| 5 | OOP jelas untuk penilaian | 4 pilar OOP dapat ditunjuk di kode |

## 3. Pengguna

- **Resepsionis (satu-satunya peran):** login dengan akun pribadi, bekerja di meja depan, sering dalam shift malam, sering diburu waktu saat tamu menunggu.
- **Dosen/penguji (pengamat):** menilai kode dan demo.
- Tamu **tidak** punya akses ke sistem. Tidak ada halaman publik selain login.
- Peran Admin ditunda ke fase berikutnya (kelas `User` abstrak disiapkan agar `Admin` mudah ditambah).

## 4. Ruang Lingkup v1

### Termasuk
1. Login/logout resepsionis (sesi lokal, password di-hash)
2. Dashboard operasional harian
3. Papan status kamar dan kalender/timeline ketersediaan
4. Manajemen kamar (lihat, ubah status, ubah data dan tarif dasar)
5. Manajemen tamu (CRUD, cari, riwayat reservasi)
6. Cek ketersediaan berdasar rentang tanggal
7. Buat reservasi atas nama tamu (cari tamu lama atau buat baru)
8. Ubah dan batalkan reservasi
9. Check-in dan check-out
10. Harga dinamis (Regular, Weekend, Discount)
11. Pembayaran (Cash, QRIS simulasi) dan cetak invoice
12. Laporan okupansi dan pendapatan harian/bulanan + ekspor CSV

### Tidak termasuk (v1)
- Booking online oleh tamu, halaman publik/landing
- Peran Admin dan manajemen akun resepsionis
- Gateway pembayaran sungguhan, email/WhatsApp nyata
- Database eksternal (v1: in-memory + seed)

## 5. Kebutuhan Fungsional

| ID | Kebutuhan | Prioritas | Aturan |
|----|-----------|-----------|--------|
| FR-01 | Login/logout | Must | Semua halaman selain `/login` butuh sesi; password BCrypt; logout otomatis setelah idle 30 menit |
| FR-02 | Dashboard hari ini | Must | Kartu: kedatangan hari ini, keberangkatan hari ini, tamu menginap, kamar tersedia, okupansi % |
| FR-03 | Papan kamar | Must | Grid semua kamar berwarna sesuai status (tersedia, terisi, dibersihkan, perawatan) |
| FR-04 | Timeline ketersediaan | Should | Baris = kamar, kolom = tanggal (14–30 hari), blok = booking |
| FR-05 | Ubah status kamar | Must | `AVAILABLE`, `OCCUPIED`, `CLEANING`, `MAINTENANCE`; kamar `MAINTENANCE` tidak bisa dipesan |
| FR-06 | CRUD kamar | Should | Nomor kamar unik; harga ≥ 0; hapus ditolak jika punya booking aktif/mendatang |
| FR-07 | CRUD tamu | Must | Validasi nama, nomor identitas unik, telepon; hapus ditolak jika punya booking aktif |
| FR-08 | Cari tamu | Must | Berdasarkan nama, telepon, nomor identitas; hasil muncul saat mengetik |
| FR-09 | Cek ketersediaan | Must | `check-out > check-in`; min 1 malam; filter tipe dan kapasitas |
| FR-10 | Cegah double booking | Must | Booking `CONFIRMED`/`CHECKED_IN` yang overlap ditolak (`AvailabilityChecker`); back-to-back diperbolehkan |
| FR-11 | Buat reservasi | Must | Wizard: tanggal → kamar → tamu → ringkasan harga → konfirmasi; kode booking unik |
| FR-12 | Ubah reservasi | Should | Ubah tanggal/kamar hanya saat `CONFIRMED`; validasi ulang overlap; hitung ulang tarif |
| FR-13 | Batalkan reservasi | Must | Hanya `CONFIRMED` ke `CANCELLED`; wajib isi alasan |
| FR-14 | Check-in | Must | Hanya `CONFIRMED` pada atau setelah tanggal check-in; kamar menjadi `OCCUPIED` |
| FR-15 | Check-out | Must | Hanya `CHECKED_IN`; wajib lunas dulu atau konfirmasi sisa tagihan; kamar menjadi `CLEANING` |
| FR-16 | Harga dinamis | Must | Lihat bagian 6 |
| FR-17 | Pembayaran | Must | Cash/QRIS; catat jumlah, metode, waktu, petugas; mendukung DP (sebagian) |
| FR-18 | Invoice | Must | Cetak lewat browser (`@media print`); nomor unik |
| FR-19 | Laporan okupansi dan pendapatan | Should | Harian dan bulanan; ekspor CSV; tampil juga di layar |
| FR-20 | Log aktivitas | Could | Siapa mengubah apa dan kapan (audit sederhana) |
| FR-21 | Pintasan keyboard | Could | `/` fokus pencarian, `N` reservasi baru |

### Siklus status booking
`CONFIRMED` → `CHECKED_IN` → `CHECKED_OUT`; `CONFIRMED` → `CANCELLED`. Transisi lain ditolak oleh `ReservationService`.

### Alur utama: walk-in
1. Dashboard → **Reservasi Baru**
2. Pilih tanggal dan jumlah tamu → daftar kamar tersedia + harga per malam
3. Pilih kamar → cari tamu (atau tambah baru, tanpa pindah halaman)
4. Ringkasan: rincian malam, strategi harga, total
5. Konfirmasi → (opsional) langsung **Check-in** dan **Terima pembayaran** → cetak invoice

## 6. Aturan Harga (PricingStrategy)

| Strategi | Aturan awal (dapat dikonfigurasi) |
|----------|-----------------------------------|
| `RegularPricing` | `basePrice` per malam |
| `WeekendPricing` | `basePrice × 1,25` untuk malam Jumat dan Sabtu |
| `DiscountPricing` | Diskon 10% untuk menginap ≥ 3 malam |

`Booking.calculateTotal()` memanggil `pricingStrategy.calculatePrice(room, dateRange)` tanpa mengetahui kelas konkret (polimorfisme). Resepsionis tidak bisa mengubah harga sembarangan; diskon manual (jika ada) harus lewat strategi dan tercatat. Angka di atas asumsi awal.

## 7. Arsitektur dan Desain OOP

**Stack:** Java 17+, Spring Boot 3.x (Web, Thymeleaf, Validation, Security), JUnit 5, MockMvc. Penyimpanan v1: `InMemoryRepository<T>` + `SeedData`. `localStorage` hanya untuk draft form dan preferensi tampilan.

> Catatan: pilihan "mock/localStorage" diterjemahkan sebagai data seed di memori server. Data hilang saat server restart. Fase berikutnya: `FileRepository<T>`/SQLite.

### Paket
```
com.sakuraonsen
├── model        User(abstract), Receptionist, Room(abstract), StandardRoom, DeluxeRoom, Suite,
│                Customer, Booking, BookingStatus, RoomStatus, DateRange, Payment, Invoice
├── pricing      PricingStrategy(interface), RegularPricing, WeekendPricing, DiscountPricing
├── payment      PaymentMethod(interface), CashPayment, QrisPayment
├── report       ReportGenerator(interface), CsvReportGenerator, ConsoleReportGenerator, ReportSummary
├── repository   Repository<T>(interface), InMemoryRepository<T>, UserRepository, RoomRepository, CustomerRepository, BookingRepository
├── service      AuthService, RoomService, CustomerService, ReservationService, AvailabilityChecker, BillingService, ReportService
├── web          controller (halaman + REST), dto
└── config       SecurityConfig, SeedData, WebConfig
```

### Penerapan OOP
| Konsep | Penerapan |
|--------|-----------|
| Inheritance | `Receptionist` mewarisi `User`; `StandardRoom`, `DeluxeRoom`, `Suite` mewarisi `Room` |
| Abstract class | `User` dan `Room` tidak dapat diinstansiasi; `Room` memiliki `getRoomType()`, `getAmenities()` abstrak |
| Interface | `PricingStrategy`, `PaymentMethod`, `ReportGenerator`, `Repository<T>` |
| Polymorphism | `Booking` memegang `Room` + `PricingStrategy`; laporan dapat dicetak ke CSV atau konsol lewat `ReportGenerator` |
| Encapsulation | Atribut `private`; validasi tanggal, overlap, harga negatif, dan transisi status di model/service |

## 8. Model Data dan Relasi

### Relasi
- `Customer` **1 — N** `Booking`
- `Room` **1 — N** `Booking`
- `Booking` **1 — N** `Payment` (mendukung DP + pelunasan)
- `Booking` **1 — 0..1** `Invoice`
- `Receptionist` **1 — N** `Booking` (dibuat oleh) dan **1 — N** `Payment` (diterima oleh)
- `Booking` **N — 1** `PricingStrategy` (referensi)

### Atribut dan tipe data
| Kelas | Atribut |
|-------|---------|
| `User` (abstract) | `-userId: Long`, `-username: String`, `-passwordHash: String`, `-fullName: String` |
| `Room` (abstract) | `-roomNumber: String`, `-basePrice: BigDecimal`, `-capacity: int`, `-status: RoomStatus` |
| `Suite` | `-jumlahRuang: int`, `-aksesLounge: boolean` |
| `Customer` | `-customerId: Long`, `-name: String`, `-identityNumber: String`, `-phone: String`, `-email: String`, `-notes: String`, `-bookings: List<Booking>` |
| `Booking` | `-bookingCode: String`, `-customer: Customer`, `-room: Room`, `-checkIn: LocalDate`, `-checkOut: LocalDate`, `-guests: int`, `-status: BookingStatus`, `-pricingStrategy: PricingStrategy`, `-createdBy: Receptionist`, `-createdAt: LocalDateTime`, `-cancelReason: String` |
| `DateRange` | `-start: LocalDate`, `-end: LocalDate`, `+overlaps(DateRange): boolean`, `+nights(): int` |
| `Payment` | `-paymentId: Long`, `-booking: Booking`, `-amount: BigDecimal`, `-method: PaymentMethod`, `-paidAt: LocalDateTime`, `-receivedBy: Receptionist` |
| `Invoice` | `-invoiceNumber: String`, `-booking: Booking`, `-total: BigDecimal`, `-issuedAt: LocalDateTime` |

Uang memakai `BigDecimal`; tanggal memakai `java.time`.

## 9. Halaman

| Halaman | Isi |
|---------|-----|
| `/login` | Hero sakura di onsen (penuh animasi), form login |
| `/dashboard` | Kartu ringkas + daftar kedatangan/keberangkatan hari ini + aksi cepat |
| `/rooms` | Papan status + timeline; ubah status; tambah/ubah kamar |
| `/bookings` | Tabel reservasi, filter status/tanggal, cari kode/nama |
| `/bookings/new` | Wizard reservasi baru |
| `/bookings/{code}` | Detail, aksi: check-in, check-out, ubah, batalkan, bayar, invoice |
| `/guests`, `/guests/{id}` | Daftar, cari, profil + riwayat |
| `/invoices/{code}` | Invoice cetak |
| `/reports` | Okupansi dan pendapatan harian/bulanan, ekspor CSV |

### Endpoint REST (utama)
```
POST /api/auth/login | /api/auth/logout
GET  /api/dashboard/today
GET  /api/rooms?type=&status=        PUT /api/rooms/{id}/status      POST/PUT/DELETE /api/rooms
GET  /api/availability?checkIn=&checkOut=&guests=&type=
GET  /api/customers?q=               POST/PUT/DELETE /api/customers
POST /api/quote
POST /api/bookings                   GET /api/bookings?status=&from=&to=&q=
GET  /api/bookings/{code}            PUT /api/bookings/{code}
POST /api/bookings/{code}/cancel | /check-in | /check-out | /payments
GET  /api/invoices/{code}
GET  /api/reports/occupancy?period=daily|monthly&date=
GET  /api/reports/export.csv?period=&date=
```

## 10. Kebutuhan Non-Fungsional
- **Kecepatan kerja:** semua aksi utama ≤ 3 klik dari dashboard; pencarian instan.
- **Keamanan:** semua rute terlindungi sesi, BCrypt, proteksi CSRF, validasi server-side, escape output, tidak menyimpan data kartu.
- **Ergonomi shift malam:** tema gelap, kontras ≥ 4,5:1, teks isi ≥ 16 px.
- **Performa:** halaman kerja responsif < 200 ms pada data seed; animasi hanya di login.
- **Responsif:** utama desktop/tablet (≥ 768 px); tetap terpakai di 360 px.
- **Kualitas:** cakupan unit test ≥ 80% untuk `AvailabilityChecker`, `PricingStrategy`, `ReservationService`, `BillingService`.

## 11. Skenario Uji Kunci
1. Dua booking overlap pada kamar sama ditolak; back-to-back diterima.
2. `check-out ≤ check-in` dan tanggal lampau ditolak.
3. Kamar `MAINTENANCE` tidak muncul di hasil ketersediaan.
4. Check-in hanya dari `CONFIRMED`; check-out hanya dari `CHECKED_IN`; kamar berubah status sesuai.
5. Pembatalan hanya dari `CONFIRMED` dan butuh alasan.
6. Suite + WeekendPricing ≠ StandardRoom + RegularPricing untuk malam yang sama.
7. Total booking = jumlah rincian malam = total invoice; pembayaran sebagian menghitung sisa dengan benar.
8. Akses halaman tanpa login diarahkan ke `/login`.
9. Laporan harian/bulanan sesuai data seed; CSV valid.

## 12. Fase
- **Fase 1 (v1):** semua di bagian 4.
- **Fase 2:** peran Admin, manajemen akun, `FileRepository`/SQLite, log aktivitas penuh.
- **Fase 3:** multi-bahasa, notifikasi, portal tamu (jika diinginkan).

## 13. Risiko dan Asumsi
| Risiko/Asumsi | Mitigasi |
|---------------|----------|
| Data in-memory hilang saat restart | Seed otomatis; jelaskan sebagai batasan demo |
| Resepsionis boleh mengubah data kamar | Dibatasi: tidak bisa hapus kamar yang punya booking; log aktivitas |
| Harga, diskon, nama brand masih asumsi | Konfirmasi dengan kelompok |
| Ilustrasi hero belum ada | SVG buatan sendiri atau aset berlisensi bebas |

## 14. Pertanyaan Terbuka
1. Apakah resepsionis boleh menambah/mengubah/menghapus kamar, atau hanya mengubah status?
2. Apakah perlu pembayaran DP dan denda pembatalan?
3. Berapa jam check-in/check-out standar (mis. 14:00/12:00) dan perlu late check-out?
4. Jumlah akun resepsionis seed untuk demo?
