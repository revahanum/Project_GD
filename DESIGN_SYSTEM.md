# Design System Basamo AI

Baca file ini sebelum membuat atau mengubah layar apa pun. Isi fitur dan aturan keamanan anak ada di `Materi_Prototipe_Basamo_AI.pdf`. 1 px di sini = 1 px di CSS = 1 dp di Flutter.

## 1. Karakter

**Tombol Duolingo di atas kanvas Apple, ditemani Rangki.** Tombol tebal dan terasa ditekan, sisanya tenang, bersih, dan lega.

1. **Satu warna aksen.** Teal, dari headphone Rangki, untuk aksi utama dan status terpilih. Selain itu netral. Kuning dan merah adalah warna tubuh Rangki, bukan warna antarmuka.
2. **Kedalaman hanya untuk yang bisa ditekan.** Tombol, chip, dan kartu emosi punya tepi bawah solid. Kartu biasa datar tanpa bayangan dan tanpa garis.
3. **Pemisah adalah warna dan jarak.** Kartu putih di atas latar abu muda, bukan kotak bergaris.
4. **Judul besar, isi sedikit.** Satu layar punya satu tujuan dan satu tombol utama.
5. **Tidak membuat anak betah berlama-lama.** Tidak ada streak, poin, hadiah harian, atau bujukan untuk lanjut.

### Dua mode

| | Mode anak (5-11 tahun) | Mode orang tua |
|---|---|---|
| Tujuan | Memilih perasaan dan bercerita | Membaca ringkasan dan mencari layanan |
| Rangki | Hadir di setiap layar | Hanya di kartu hero, keadaan kosong, dan konfirmasi |
| Teks isi | 18 | 14 |
| Tombol utama | Tinggi 64 | Tinggi 54 |
| Area sentuh minimal | 56 x 56 | 44 x 44 |
| Navigasi | Tanpa navigasi bawah, satu langkah per layar | Navigasi bawah 3 tab |
| Masuk | Langsung | PIN |

Untuk anak 5-7 tahun, setiap pilihan punya gambar dan jalur utamanya suara. Teks hanya pendamping.

## 2. Warna

### Aksen

| Token | Nilai | Dipakai untuk |
|---|---|---|
| `primary` | `#0B7F79` | Isi tombol utama, chip terpilih, ikon aksen, garis fokus |
| `primaryDark` | `#08645F` | Tepi bawah tombol utama |
| `primaryDeep` | `#06524E` | Teks dan ikon teal di atas putih, `background`, atau `primarySoft` |
| `primarySoft` | `#E3F5F3` | Kartu hero, balon Rangki, badge positif, tab aktif |

### Netral

| Token | Nilai | Dipakai untuk |
|---|---|---|
| `background` | `#F5F5F7` | Latar layar |
| `surface` | `#FFFFFF` | Kartu, sheet, kolom input, navigasi bawah |
| `neutralButton` | `#F2F2F7` | Tombol netral, pill netral, placeholder foto |
| `border` | `#E5E5EA` | Garis pemisah, tepi tombol netral, tombol nonaktif |
| `handle` | `#D1D1D6` | Handle sheet, tepi tombol nonaktif |
| `slate` | `#8E8E93` | Ikon hias dan teks nonaktif saja |
| `textSecondary` | `#6E6E73` | Teks pendukung, hint, tab pasif |
| `textPrimary` | `#1D1D1F` | Teks utama |
| `overlay` | `#1D1D1F` 40% | Latar gelap di belakang sheet |

### Status

| Arti | Token latar | Latar | Token teks | Teks/ikon |
|---|---|---|---|---|
| Positif, tersedia | `primarySoft` | `#E3F5F3` | `primaryDeep` | `#06524E` |
| Perlu perhatian | `warningSoft` | `#FFF5E5` | `warningText` | `#955800` |
| Bahaya, hapus | `dangerSoft` | `#FDECEC` | `dangerDark` | `#A3262A` |
| Selesai, tidak aktif | `neutralButton` | `#F2F2F7` | `textSecondary` | `#6E6E73` |

Tombol hapus memakai `danger` `#D13438` dengan tepi `dangerDark` `#A3262A`. Teks error form memakai `dangerDark`. Warna `danger` tidak dipakai di mode anak.

### Emosi

Hanya untuk latar kartu emosi dan tren perasaan. Jangan dipakai untuk tombol, teks, atau status. Teks di atasnya selalu `textPrimary`.

| Token | Nilai | Emosi |
|---|---|---|
| `emotionHappy` | `#FFF6D6` | Senang |
| `emotionSad` | `#E6EFFB` | Sedih |
| `emotionAngry` | `#FDE7E4` | Marah |
| `emotionScared` | `#EEE8FB` | Takut |

Semua emosi setara. Jangan memberi tanda benar, salah, baik, atau buruk.

### Warna Rangki

Hanya di gambar maskot: badan kuning mentega, atap merah tomat, headphone teal, antena emas. Jangan mewarnai ulang Rangki agar cocok dengan layar.

## 3. Tipografi

Satu font: **Nunito Sans** (Google Fonts). Hierarki dibentuk oleh ukuran dan ketebalan, bukan warna.

| Gaya | Ukuran / tinggi baris | Tebal | Spasi huruf | Dipakai untuk |
|---|---|---|---|---|
| `largeTitle` | 30 / 36 | 800 | -0.8 | Judul tab utama, pertanyaan di mode anak |
| `heroTitle` | 22 / 28 | 800 | -0.5 | Kartu hero, judul sheet konfirmasi |
| `sectionTitle` | 20 / 26 | 800 | -0.4 | Judul bagian |
| `heading` | 18 / 24 | 700 | 0 | Judul keadaan kosong; 17 untuk bar atas |
| `cardTitle` | 14 / 18 | 700 | 0 | Judul kecil; 16 dan tebal 800 di kartu daftar |
| `bodyChild` | 18 / 26 | 600 | 0 | Balon obrolan dan semua isi mode anak |
| `body` | 14 / 23 | 400 | 0 | Isi mode orang tua; 16 di dalam form |
| `caption` | 12 / 16 | 400 | 0 | Keterangan; umumnya 13. Tidak dipakai di mode anak |
| `button` | 14 / 20 | 800 | 0.28 | Label tombol; 18 / 24 di mode anak |
| `chip` | 12 / 16 | 700 | 0 | Chip; 13 untuk chip filter |
| `badge` | 11 / 14 | 700 | 0.22 | Badge dan pill; 14 di mode anak |

- Huruf kapital di awal kalimat saja: "Mulai cerita", bukan "MULAI CERITA".
- Angka yang berubah memakai tabular figures.

## 4. Jarak, radius, bayangan, gerak

**Jarak**
- Artboard 390 x 844, tepi kiri-kanan layar 20. Lebar lain harus tetap menyesuaikan.
- Antar bagian 24. Antar kartu 10 sampai 12. Judul ke isi 8 sampai 12. Isi kartu 12 sampai 20.
- Jarak antar target sentuh di mode anak minimal 12.

**Radius**

| Nilai | Dipakai untuk |
|---|---|
| 8 | Nilai kecil di baris form |
| 12 | Tombol kecil di dalam kartu |
| 14 | **Tombol utama, kolom cari, foto kecil** |
| 16 | Grup form, kotak peringatan |
| 20 | **Kartu, balon obrolan, tombol utama mode anak** |
| 24 | Kartu hero, kartu emosi |
| 28 | Sudut atas bottom sheet |
| penuh | Chip, pill, badge, tombol mikrofon |

**Bayangan**
- Tepi tombol: offset Y 4, blur 0, warna versi gelap dari isi tombol. Mode anak 5, tombol kecil 3, chip 2. Jangan pernah diburamkan.
- Kartu biasa: tanpa bayangan.
- Bayangan lembut hanya untuk panel yang melayang di atas peta atau foto: blur 24, `#1D1D1F` 14%.

**Gerak**
- Tekan tombol 80 ms, chip berubah 160 ms, tab berpindah 180 ms, ekspresi Rangki berganti 200 ms. Semua `easeOut`.
- Tidak ada animasi hias yang berulang. Gerak saat merekam mengikuti volume suara anak.
- Matikan perpindahan posisi bila perangkat meminta `prefers-reduced-motion`.

## 5. Rangki

File siap pakai (latar transparan) ada di `prototipe/img/`.

| File | Ekspresi | Dipakai saat |
|---|---|---|
| `06_goodbye.png` | Menyapa, pamit ceria | Pembuka, akhir sesi, konfirmasi, ikon aplikasi |
| `01_happy.png` | Senang | Kartu emosi senang, menanggapi cerita baik, kartu hero |
| `02_sad.png` | Sedih | Kartu emosi sedih saja |
| `03_angry.png` | Marah | Kartu emosi marah saja |
| `04_scared.png` | Takut | Kartu emosi takut saja |
| `05_listening.png` | Mendengarkan | Saat anak berbicara, menanggapi cerita sedih, layar bantuan, keadaan kosong |

- Ukuran: 200 di pembuka dan akhir sesi, 250 di obrolan, 112 di keadaan kosong, 96 di kartu emosi, 92 di kartu hero.
- PNG transparan 512 x 512. Garis stiker putih tetap dipertahankan.
- Jangan dipotong, diputar, diberi bayangan, atau ditimpa teks.
- Rangki tidak pernah sedih, marah, atau takut **kepada anak**, juga saat sesi berakhir.
- Rangki memperkenalkan diri sebagai robot di sesi pertama dan setiap kali ditanya.

## 6. Komponen bersama

### Tombol utama (`ChunkyButton`)
Ciri khas gaya ini. Lebar penuh, ikon opsional 20 sampai 22 di kiri. Saat ditekan, tombol turun setinggi tepinya dan tepi itu hilang.

| Ukuran | Tinggi | Radius | Tepi bawah | Teks |
|---|---|---|---|---|
| Orang tua | 54 | 14 | 4 | 14 |
| Anak | 64 | 20 | 5 | 18 |

| Varian | Isi | Tepi | Teks |
|---|---|---|---|
| primary | `primary` | `primaryDark` | putih |
| danger | `danger` | `dangerDark` | putih |
| neutral | `neutralButton` | `border` | `textPrimary` |
| nonaktif | `border` | `handle` | `slate` |

Aksi sekunder seperti "Batal" adalah tombol teks `textSecondary` di bawah tombol utama. Jangan menaruh dua tombol berwarna berdampingan.

```css
.btn { --edge:4px; height:54px; width:100%; border:0; border-radius:14px; margin-bottom:var(--edge);
  background:var(--primary); color:var(--surface); font:800 14px/20px "Nunito Sans",sans-serif;
  letter-spacing:.28px; box-shadow:0 var(--edge) 0 var(--primary-dark);
  transition:transform 80ms ease-out, box-shadow 80ms ease-out; }
.btn--child { --edge:5px; height:64px; border-radius:20px; font-size:18px; line-height:24px; }
.btn:active { transform:translateY(var(--edge)); box-shadow:none; }
.btn:focus-visible { outline:3px solid var(--primary-deep); outline-offset:6px; }
@media (prefers-reduced-motion:reduce) { .btn { transition:none; } .btn:active { transform:none; } }
```

### Tombol kecil di kartu
Tinggi 32, radius 12, tepi 3, padding samping 16, teks 13. Area sentuhnya tetap 44. Hanya di mode orang tua.

### Tombol ikon
Lingkaran putih 44 (56 di mode anak), ikon 22 `textPrimary`, tanpa bayangan. Wajib punya label untuk pembaca layar.

### Chip filter
Tinggi 38, area sentuh 44, radius penuh, padding samping 16, tepi 2. Terpilih: isi `primary`, tepi `primaryDark`, teks putih. Tidak terpilih: isi putih, tepi `border`, teks `textPrimary`.

### Kartu hero
Latar `primarySoft`, radius 24, padding 20. Judul, satu kalimat, satu pill putih, dan Rangki 92 di kanan. Maksimal satu per layar.

### Badge dan pill
Radius penuh, padding 8 x 4, ikon 13 dan teks 11, warna dari tabel Status. Selalu ada teks, jangan hanya warna.

### Form
Gaya pengaturan iOS. Judul bagian 15 tebal 800 di luar kotak, lalu satu grup putih radius 16 berisi beberapa baris yang dipisah garis 1 dengan indent 16. Teks input 16. Pesan error 13 `dangerDark` tepat di bawah kolomnya. Tombol simpan menempel di bar bawah.

### Bar atas layar turunan
Tinggi 48, tombol kembali bulat di kiri, judul 17 di tengah. Tab utama tidak memakai bar ini, tetapi `largeTitle` rata kiri.

### Bar aksi bawah
Putih, garis atas `border`, padding 20 x 12, berisi satu tombol utama.

### Bottom sheet
Putih, radius atas 28, handle 36 x 5, padding samping 20, lebar maksimal 480. Dipakai untuk filter, konfirmasi, dan form pendek.

Konfirmasi hapus: `06_goodbye.png` 104 dalam lingkaran `dangerSoft`, judul berupa pertanyaan, data yang dihapus, akibatnya, tombol danger, lalu "Batal".

### Notifikasi singkat
Muncul dari **atas**, radius 18, isi `primary` atau `danger`, ikon dan teks putih, tombol tutup, hilang setelah 4 detik, bisa digeser. Di mode anak, sampaikan masalah lewat balon Rangki.

### Keadaan kosong
Di tengah: Rangki 112, `heading`, lalu satu kalimat berisi langkah berikutnya.

### Ikon
Material Icons versi rounded. Garis untuk pasif, terisi untuk aktif.

## 7. Komponen mode anak

### Kartu emosi
Grid 2 x 2, jarak 12, radius 24, tepi bawah 4 `border`, latar warna emosi. Isi: Rangki 96 dan satu kata 18 tebal 800. Terpilih: garis 3 `primary` dan ikon centang di sudut. Pembaca layar membaca nama emosinya.

### Layar obrolan
Terasa seperti tatap muka, bukan aplikasi chat. Latar `primarySoft`, Rangki 250 di tengah, dan hanya satu balon yang tampil dalam satu waktu.
- **Rangki bicara:** balon putih di atas kepalanya, teks 20 / 28 tebal 700, kata muncul bertahap 90 ms. Rangki bergerak kecil selama bicara, lalu diam.
- **Anak bicara:** Rangki condong mendengarkan. Setelah selesai, ucapan anak tampil di balon `primaryDeep` kanan bawah sampai Rangki menjawab.
- Maksimal dua kalimat pendek dan satu pertanyaan per balon Rangki, dengan tombol putar ulang suara.

### Riwayat obrolan
Dibuka lewat tombol ikon balon di kiri mikrofon, atau "Lihat obrolan" di akhir. Tampil sebagai bottom sheet: Rangki di kiri `primarySoft`, anak di kanan `neutralButton`, teks `bodyChild`, radius 20 dengan satu sudut 6. Hanya berisi sesi berjalan, hilang setelah selesai, dan tidak pernah tampil ke orang tua.

### Tombol mikrofon
Tombol utama layar obrolan. Lingkaran 88 `primary`, tepi bawah 5, ikon 36 putih, di tengah bawah. Ketuk untuk mulai, ketuk lagi untuk selesai.

| Keadaan | Tampilan | Label |
|---|---|---|
| Siap | Ikon mikrofon | "Ketuk untuk bicara" |
| Merekam | Ikon berhenti, cincin putih mengikuti volume | "Rangki mendengarkan" |
| Memproses | Nonaktif, tiga titik diam | "Rangki sedang berpikir" |
| Gagal | Kembali siap | "Rangki belum dengar. Coba lagi, yuk." |

Tombol ikon keyboard di sampingnya membuka kolom teks. Jika izin mikrofon ditolak, langsung tampilkan kolom teks.

### Sisa waktu
Pill putih di kanan atas: "Sisa 4 menit". Hanya menit, tanpa hitung mundur detik, tanpa warna merah, tanpa bunyi.

### Akhir sesi
`06_goodbye.png` 200, judul "Ceritakan ke Ayah atau Ibu, yuk.", satu tombol "Selesai". Tidak ada pilihan menambah waktu. Setelah itu tampilkan "Sesi hari ini sudah selesai."

### Layar bantuan
Muncul saat ada tanda `[BAHAYA]`. Latar `background`, `05_listening.png`, tanpa warna merah, sirene, atau kata "bahaya".
1. Judul: "Terima kasih sudah cerita."
2. Isi: "Ini bukan salahmu. Yuk, segera cari orang dewasa yang kamu percaya."
3. Tombol utama: "Hubungi SAPA 129".

Di prototipe, tandai layar ini "Simulasi" dan jangan melakukan panggilan sungguhan.

## 8. Komponen mode orang tua

### Navigasi bawah
Putih, garis atas `border`, tinggi 64, 3 tab: **Laporan**, **Layanan**, **Pengaturan**. Tab aktif: ikon terisi di dalam pill 56 x 30 `primarySoft`, warna `primaryDeep`. Tab pasif: ikon garis `textSecondary`. Label 11 selalu tampil.

### PIN
Empat titik 16 dan papan angka dengan tombol 64. PIN salah: "PIN salah. Coba lagi." dengan `dangerDark`.

### Laporan mingguan
Urutan tetap:
1. Kartu hero: satu kalimat ringkasan minggu ini.
2. Perasaan minggu ini: satu kartu berisi Rangki 80 dan perasaan yang paling sering, lalu tujuh hari sebagai lingkaran 36 berwarna emosi dengan wajah garis sederhana. Ketuk hari untuk melihat perasaan hari itu, ketuk lagi untuk kembali. Hari tanpa sesi bertanda "-". Jangan menjajarkan banyak Rangki, dan bukan grafik nilai atau skor.
3. Topik yang sering muncul: kartu lebar untuk topik teratas (ikon, konteks singkat, jumlah sesi), lalu tiga kartu kecil berikon di bawahnya.
4. Hal baik yang diceritakan.
5. Hal yang perlu diperhatikan: `warningSoft` dan ikon, hanya bila ada.
6. Pertanyaan pembuka dan satu saran kegiatan tanpa layar.
7. Layanan terkait bila diperlukan.

Selalu tampilkan: "Ini rangkuman, bukan diagnosis." Jangan menampilkan transkrip.

Dugaan kekerasan di rumah **tidak pernah** tampil di laporan, notifikasi, atau layar orang tua mana pun. Alurnya hanya diperagakan sebagai simulasi terpisah untuk juri.

### Kartu layanan
Putih, radius 20, padding 12. Ikon 28 di kotak 56 x 56 radius 14 `primarySoft` di kiri, jarak 14, lalu nama layanan, satu baris kegunaan, pill jenis layanan, dan tombol kecil "Lihat cara". Detailnya berisi syarat, lokasi, dan yang perlu disiapkan.

### Kolom cari
Putih, tanpa garis, radius 14, ikon cari 22 `textSecondary`. Fokus: garis `primary` 1.5.

## 9. Gaya teks

- Bahasa Indonesia sehari-hari, pendek, langsung.
- Label tombol adalah kata kerja dan objek: "Mulai cerita", bukan "OK".
- Kepada anak: pakai "kamu", hangat, tanpa menggurui. Sebut perasaan apa adanya: "Kamu sedang sedih, ya?"
- Kepada orang tua: pakai "Anda", tenang, tanpa menyalahkan.
- Konfirmasi menyebutkan akibatnya: "Semua ringkasan akan dihapus dan tidak bisa dikembalikan."
- Pesan error menyebutkan masalah dan cara memperbaikinya.

| Jangan | Tulis |
|---|---|
| "Rangki sedih kalau kamu pergi" | "Sampai jumpa. Selamat bermain!" |
| "Rahasiamu aman sama Rangki" | "Hal penting perlu diceritakan ke orang dewasa yang kamu percaya." |
| "Anak Anda mengalami kecemasan" | "Minggu ini anak beberapa kali bercerita soal rasa takut." |

## 10. Jangan

- Menambah warna aksen kedua, gradasi, atau efek kaca. Warna emosi hanya untuk emosi.
- Memberi bayangan lembut atau garis pada kartu biasa.
- Memburamkan tepi bawah tombol.
- Menaruh kartu di dalam kartu.
- Memakai lebih dari satu tombol utama per layar.
- Memakai `primary` untuk teks kecil. Pakai `primaryDeep`.
- Menulis nilai hex langsung di layar. Selalu lewat token.
- Meminta foto, alamat, atau nama sekolah anak.

**Kontras:** teks putih di atas `primary` 4,85:1 dan di atas `danger` 4,93:1, keduanya lolos WCAG AA. Hitung ulang jika nilainya diganti.

## 11. Memulai

**Web (pilihan di materi prototipe):** pasang token ini lebih dulu, lalu komponen, baru layarnya.

```css
:root {
  --primary:#0B7F79; --primary-dark:#08645F; --primary-deep:#06524E; --primary-soft:#E3F5F3;
  --background:#F5F5F7; --surface:#FFFFFF; --neutral-button:#F2F2F7; --border:#E5E5EA;
  --handle:#D1D1D6; --slate:#8E8E93; --text-secondary:#6E6E73; --text-primary:#1D1D1F;
  --overlay:rgb(29 29 31 / 40%);
  --warning-soft:#FFF5E5; --warning-text:#955800;
  --danger:#D13438; --danger-dark:#A3262A; --danger-soft:#FDECEC;
  --emotion-happy:#FFF6D6; --emotion-sad:#E6EFFB; --emotion-angry:#FDE7E4; --emotion-scared:#EEE8FB;
}
```

**Flutter:** jika memakai ulang file tema dari BagiRasa, ganti semua nilai di `app_colors.dart` dengan token di atas. Ganti juga turunan hijau yang ditulis langsung: `primarySoftShadow`, `verifiedBadge`, `cyanBadge`, `cyanBright`, dan `gpsHaloOuter`.

## 12. Cek sebelum selesai

- [ ] Hanya ada satu warna aksen dan satu tombol utama
- [ ] Semua warna, radius, dan gaya teks berasal dari token
- [ ] Kartu datar, hanya yang bisa ditekan punya tepi bawah
- [ ] Ada tampilan memuat, kosong, dan error
- [ ] Rapi di lebar 360 dan 390, dan saat ukuran teks diperbesar
- [ ] Area sentuh minimal 44, dan 56 di mode anak
- [ ] Layar anak bisa dipahami tanpa membaca
- [ ] Ekspresi Rangki sesuai tabel di bagian 5
- [ ] Tidak ada streak, hadiah, janji rahasia, atau bujukan untuk lanjut
- [ ] Laporan tidak berisi transkrip, diagnosis, atau dugaan kekerasan di rumah
