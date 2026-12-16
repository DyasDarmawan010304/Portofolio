# DESIGN.md: Portofolio Dyas Aulia Darmawan

Versi 3.0 (Desember 2026). Menggantikan konsep "lembar koreksi" versi 2.1.

## Arah

Minimalis, gelap, tegas, tidak kaku. Referensinya portofolio developer berlatar navy dengan satu aksen biru dan headline besar. Karakter datang dari tiga hal saja: satu font judul yang tebal, satu warna aksen, dan nada tulisan yang manusiawi. Bukan dari banyak efek.

Mode: **gelap saja** untuk versi pertama. Token disiapkan lewat variabel CSS supaya mode terang bisa ditambahkan nanti.

Pembaca utama: HR dan user IT di perusahaan lokal, sering membuka dari HP lewat tautan WhatsApp. Jadi mobile first.

## Warna

Semua nilai sudah dicek kontrasnya (WCAG, rasio dihitung langsung).

| Token | Nilai | Peran | Catatan kontras |
|---|---|---|---|
| `--bg` | `#161922` | latar halaman | |
| `--surface` | `#1E2330` | latar section bergantian | |
| `--surface-2` | `#272D3C` | kartu dan bingkai screenshot | |
| `--line` | `#343B4D` | garis pemisah dekoratif | 1,57:1 pada bg, hanya dekoratif, jangan untuk batas elemen penting |
| `--text` | `#F2F4F8` | teks utama | 15,9:1 pada bg |
| `--text-muted` | `#A9B0C0` | teks pendukung, keterangan | 6,3:1 sampai 8,1:1 pada semua latar |
| `--primary` | `#2559E0` | isi tombol utama | putih di atasnya 5,86:1 |
| `--primary-hover` | `#1D4ACB` | tombol utama saat hover | lebih gelap dari `--primary`, putih tetap terbaca |
| `--accent` | `#2F6BFF` | garis, lingkaran tombol scroll, bentuk di belakang foto | 3,9:1 pada bg, **hanya non-teks** |
| `--accent-text` | `#7FA6FF` | tautan dan teks biru kecil | 5,8:1 sampai 7,4:1 pada semua latar |
| `--success` | `#3DDC97` | status berhasil (jika perlu) | 9,9:1 pada bg |
| `--warning` | `#F5B94A` | peringatan (jika perlu) | 10:1 pada bg |
| `--error` | `#FF7A7A` | galat (jika perlu) | 7:1 pada bg |

Aturan:
- Biru `--accent` tidak dipakai untuk teks. Teks biru selalu `--accent-text`.
- Tombol utama memakai `--primary`, bukan `--accent`, karena putih di atas `--accent` hanya 4,5:1 (tepat di batas).
- Hover tombol utama menjadi lebih gelap, bukan lebih terang, supaya kontras tidak turun.
- Satu aksen saja. Tidak ada warna kedua.

## Tipografi

- **Judul:** Space Grotesk, bobot 600 dan 700.
- **Isi:** Inter, bobot 400, 500, dan 600.
- Dimuat dari Google Fonts dengan `font-display: swap`. Fallback: `system-ui, -apple-system, "Segoe UI", sans-serif`.
- `lang="id"` di elemen `html`.

| Token | Ukuran | Tinggi baris | Dipakai untuk |
|---|---|---|---|
| `--text-xs` | 13px | 1,5 | label huruf kapital (letter-spacing 0,08em, bobot 600) |
| `--text-sm` | 14px | 1,55 | keterangan gambar, catatan |
| `--text-base` | 16px | 1,65 | isi |
| `--text-lg` | 18px | 1,6 | paragraf pembuka |
| `--text-xl` | 24px | 1,3 | judul kecil (h3) |
| `--text-2xl` | `clamp(28px, 4vw, 40px)` | 1,2 | judul section (h2) |
| `--text-3xl` | `clamp(36px, 7vw, 72px)` | 1,05 | hero (h1) |

- Isi tidak pernah di bawah 16px. Lebar baris isi maksimal 68 karakter.
- Satu `h1` per halaman, urutan judul tidak melompat.

## Jarak dan lebar

- Skala 8: 4, 8, 16, 24, 32, 48, 64, 96, 128.
- Padding section: 64px di HP, 96 sampai 128px di desktop.
- Lebar konten maksimal 1120px, padding samping 20px (HP) dan 32px (desktop).

## Bentuk dan kedalaman

- Radius: `--radius-sm` 6px (tombol), `--radius-md` 12px (kartu, bingkai screenshot), `--radius-full` (tombol bulat).
- **Tanpa bayangan.** Kedalaman dari lapisan warna (`--bg`, `--surface`, `--surface-2`) dan garis 1px `--line`.

## Komponen

**Tombol utama.** Isi `--primary`, teks putih 15px bobot 600, tinggi minimal 48px, padding horizontal 24px, radius sm. Dipakai satu kali per layar ("Lihat studi kasus").

**Tombol kedua.** Transparan, garis 1,5px `--text-muted`, teks `--text`. Hover: garis menjadi `--text`. Dipakai untuk "Unduh CV".

**Tautan aksi** (gaya referensi). Huruf kapital 13px bobot 600, letter-spacing 0,08em, garis bawah 2px `--accent`, diikuti panah. Untuk tautan di dalam section ("Buka di GitHub →").

**Tombol scroll bulat.** Lingkaran 56px `--accent`, ikon chevron putih, `aria-label="Ke studi kasus"`. Satu-satunya elemen dekoratif berkarakter di hero.

**Fokus.** Semua elemen interaktif punya outline 2px putih, offset 3px. Tidak boleh dihapus.

**Navigasi.** Logo teks "Dyas" di kiri, tautan Proyek, Keahlian, Tentang, Kontak di kanan. Di HP menjadi tombol menu. Ada skip link "Lewati ke konten" di paling atas.

**Kartu proyek.** Latar `--surface-2`, radius md, garis 1px `--line`, padding 24 sampai 32px. Kartu tidak dibuat seragam: studi kasus AEG selebar penuh, proyek lain lebih kecil.

**Bingkai screenshot.** Latar `--surface-2`, radius md, garis 1px `--line`. Selalu ada `<figcaption>` 14px `--text-muted` di bawahnya yang menjelaskan asal gambar (misalnya "diambil dari soal uji coba yang berbeda"). Ukuran gambar ditulis eksplisit, `loading="lazy"` kecuali yang di hero, dan `alt` yang menjelaskan isi.

**Tabel keahlian.** Dua sampai tiga kolom (keahlian, level, bukti). Garis horizontal `--line`, tanpa warna bergantian.

**Footer.** Email, GitHub, LinkedIn sebagai tautan teks. Tidak ada nomor telepon.

## Hero

- Teks di kiri, foto di kanan (desktop). Di HP: teks dulu, foto di bawahnya.
- Foto: PNG transparan yang sudah dibersihkan dari sisa merah. Jas hitam menyatu dengan latar, jadi di belakang bahu ditaruh **lingkaran besar `--accent` dengan opacity 20 sampai 25%** supaya siluet terbaca.
- Tepi bawah foto menyatu ke `--bg` lewat gradasi (mask), bukan terpotong lurus.
- Foto tidak dibentangkan lebih besar dari sekitar 600px tingginya (resolusi aslinya terbatas). Disajikan dalam WebP.

## Citra dan ikon

- Satu set ikon garis (Lucide) untuk panah, chevron, GitHub, LinkedIn, email. Tanpa emoji.
- Screenshot plugin selalu dipotong ke area inti. Tidak boleh mengubah isi atau angka di dalam gambar.
- Tidak ada ilustrasi stok.

## Gerak

Muncul perlahan (fade dan geser naik kecil, maksimal 300ms) saat section masuk layar. Semua gerak dimatikan bila `prefers-reduced-motion: reduce`.

## Yang dihindari

Gradasi ungu-biru, glassmorphism, semua section rata tengah, tiga kartu fitur yang sama, emoji sebagai ikon, teks gradasi di judul, teks kecil berwarna `--accent`, ikon media sosial di luar GitHub dan LinkedIn, menu Blog atau Pages.

## Dasar yang wajib ada

Judul halaman, meta description, gambar pratinjau untuk dibagikan lewat WhatsApp, favicon, `alt` di semua gambar, tidak ada gulir horizontal di lebar 375px, target sentuh minimal 44px.
