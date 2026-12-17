# Sistem Desain — Poliban Academic Prestige

Dokumentasi desain visual untuk portal institusi **Politeknik Negeri Banjarmasin** yang diekspor dari proyek Stitch **Portal-Kampus-C030325021** (`projects/9132255840212826852`, Design System: *Poliban Academic Prestige*).

## Berkas Referensi di `design/`

| Halaman / Aset | HTML | Tangkapan Layar | Ukuran Viewport |
| :--- | :--- | :--- | :--- |
| Beranda — Politeknik Negeri Banjarmasin | [beranda.html](beranda.html) | [beranda.png](beranda.png) | `1440 × 2983` px |
| Formulir Pendaftaran PMB — Politeknik Negeri Banjarmasin | [formulir-pmb.html](formulir-pmb.html) | [formulir-pmb.png](formulir-pmb.png) | `1440 × 1985` px |

---

## 1. Warna (`colors`)

Pendekatan warna **Corporate / Modern Academic** memadukan **Deep Navy (`#0F172A`)** untuk wibawa institusi dan kontras tinggi, **Warm Gold (`#D97706`)** sebagai aksen prestisius untuk CTA utama dan sorotan, serta latar **Pure White (`#FFFFFF`)** dan **Soft Gray (`#F8FAFC`)** agar halaman tetap bersih dan mudah dibaca.

### Token Warna Brand & Aksen

| Token | Hex | Kegunaan |
| :--- | :--- | :--- |
| `deep-navy` | `#0F172A` | Warna utama header utilitas, hero, footer, badge nomor langkah, tipografi judul |
| `navy-surface` | `#131B2E` | Permukaan navy sekunder (switcher bahasa, ikon sosial footer) |
| `navy-elevated` | `#283044` | Garis pemisah (*border*) pada area gelap & status hover tombol sekunder |
| `warm-gold` | `#D97706` | Tombol CTA utama (*Daftar PMB*, *Daftar Sekarang*, *Kirim Pendaftaran PMB*), aksen aktif |
| `on-warm-gold` | `#0F172A` | Teks di atas `warm-gold` (memenuhi kontras WCAG AA ≥ 4.5:1) |
| `warm-gold-hover` | `#FA9129` | Status hover tombol `warm-gold` |
| `warm-gold-tint` | `#FFEDE3` | Latar badge status (mis. `D4 / Sarjana Terapan`, `Berita Utama`) |
| `on-warm-gold-tint` | `#4D2600` | Teks di atas `warm-gold-tint` |
| `warm-gold-text` | `#904D00` | Teks aksen emas di atas latar terang (`#FFFFFF` / `#F8FAFC`) |
| `pure-white` | `#FFFFFF` | Latar kartu utama & teks pada permukaan gelap |
| `soft-gray` | `#F8FAFC` | Latar halaman sekunder & section selang-seling |

### Token Semantik Mode Terang (`light-*`)

| Token | Hex | Kegunaan |
| :--- | :--- | :--- |
| `light-primary` | `#0F172A` | Warna primer (nav aktif, tab aktif, tombol sekunder, border fokus) |
| `light-on-primary` | `#FFFFFF` | Teks di atas `light-primary` |
| `light-primary-container` | `#DAE2FD` | Latar badge D3 (`badge-numeric`) & banner konfirmasi |
| `light-on-primary-container` | `#131B2E` | Teks di atas `light-primary-container` |
| `light-secondary` | `#904D00` | Warna sekunder pada mode terang |
| `light-on-secondary` | `#FFFFFF` | Teks di atas `light-secondary` |
| `light-secondary-container` | `#FFEDE3` | Kontainer sekunder hangat |
| `light-on-secondary-container` | `#4D2600` | Teks di atas `light-secondary-container` |
| `light-surface` | `#FFFFFF` | Permukaan utama kartu, navbar, input form |
| `light-surface-container-low` | `#F8FAFC` | Permukaan latar halaman & status hover kartu |
| `light-surface-container` | `#EEF0FF` | Permukaan kontainer netral |
| `light-surface-container-high` | `#E2E2E9` | Pemisah internal kartu (*divider*) & status tombol *disabled* |
| `light-on-surface` | `#0F172A` | Teks utama (judul & label form) |
| `light-on-surface-variant` | `#3F465C` | Teks sekunder (paragraf isi, metadata, subjudul) |
| `light-outline` | `#565E74` | Teks tombol *disabled* & garis bantu tegas |
| `light-outline-variant` | `#C6C6CD` | Garis tepi kartu, input, navbar, dan kontainer tab |
| `light-error` | `#BA1A1A` | Status kesalahan / validasi |
| `light-on-error` | `#FFFFFF` | Teks di atas `light-error` |

### Token Semantik Mode Gelap (`dark-*`)

| Token | Hex | Token | Hex |
| :--- | :--- | :--- | :--- |
| `dark-primary` | `#BEC6E0` | `dark-surface` | `#0F172A` |
| `dark-on-primary` | `#131B2E` | `dark-surface-container-low` | `#131B2E` |
| `dark-primary-container` | `#283044` | `dark-surface-container` | `#283044` |
| `dark-on-primary-container` | `#DAE2FD` | `dark-surface-container-high` | `#3F465C` |
| `dark-secondary` | `#FFB77D` | `dark-on-surface` | `#FEFBFF` |
| `dark-on-secondary` | `#4D2600` | `dark-on-surface-variant` | `#BEC6E0` |
| `dark-secondary-container` | `#6E3900` | `dark-outline` | `#8990A8` |
| `dark-on-secondary-container` | `#FFEDE3` | `dark-outline-variant` | `#3F465C` |
| `dark-error` | `#FFB4AB` | `dark-on-error` | `#690005` |

> **Catatan:** Kelas `text-dark-on-surface-variant` (`#BEC6E0`) juga dipakai pada area gelap (top utility bar, page header, jadwal sidebar gelap, dan footer) untuk keterbacaan teks sekunder di atas `deep-navy`.

---

## 2. Tipografi & Ikon (`fontFamily` & `fontSize`)

### Jenis Huruf
- **Display, Headline, & Title (`font-display`, `font-headline`, `font-title`)**: `"Plus Jakarta Sans", sans-serif` (weights: `600`, `700`, `800`)
- **Body & Label (`font-body`, `font-label`)**: `"Inter", sans-serif` (weights: `400`, `600`)
- **Ikon**: `Material Symbols Outlined` (`wght,FILL@100..700,0..1`) + ikon SVG khusus untuk logo institusi dan media sosial.

### Skala Tipografi

| Token Tailwind | Font Family | Ukuran (`fontSize`) | Berat (`fontWeight`) | `lineHeight` | `letterSpacing` | Penggunaan |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `text-display-lg` | Plus Jakarta Sans | `52px` | `800` | `60px` | `-1px` | Judul utama Hero desktop |
| `text-display-lg-mobile` | Plus Jakarta Sans | `32px` | `800` | `38px` | `-0.5px` | Judul utama Hero mobile |
| `text-headline-lg` | Plus Jakarta Sans | `36px` | `700` | `44px` | `-0.5px` | Judul section & page header |
| `text-headline-lg-mobile` | Plus Jakarta Sans | `28px` | `700` | `34px` | `-0.25px` | Judul section mobile |
| `text-headline-md` | Plus Jakarta Sans | `28px` | `700` | `36px` | `-0.25px` | Judul sedang / statistik |
| `text-headline-sm` | Plus Jakarta Sans | `22px` | `700` | `28px` | `0px` | Judul berita utama & nominal biaya |
| `text-title-lg` | Plus Jakarta Sans | `20px` | `600` | `28px` | `0px` | Judul kartu, sub-bagian form, ringkasan |
| `text-title-md` | Plus Jakarta Sans | `16px` | `600` | `24px` | `0px` | Judul kartu agenda, nama kampus navbar, subjudul footer |
| `text-body-lg` | Inter | `18px` | `400` | `28px` | `0px` | Subjudul hero & paragraf pengantar |
| `text-body-md` | Inter | `15px` | `400` | `24px` | `0px` | Teks isi kartu, deskripsi prodi, input form |
| `text-body-sm` | Inter | `13px` | `400` | `20px` | `0px` | Metadata tanggal, jurusan, deskripsi kecil, footer |
| `text-label-lg` | Inter | `15px` | `600` | `20px` | `0px` | Link navigasi utama & teks tombol utama |
| `text-label-md` | Inter | `13px` | `600` | `18px` | `0.2px` | Label input, tab filter, tautan aksi kartu |
| `text-label-sm` | Inter | `12px` | `600` | `16px` | `0.3px` | Eyebrow section, badge jenjang, top utility bar, breadcrumb |

> **Aturan angka:** Gunakan utilitas `tabular-nums` pada angka statistik, tanggal acara, nomor langkah, NIK, WhatsApp, dan nominal biaya (`Rp 250.000`).

---

## 3. Tata Letak, Jarak, Bentuk, & Transisi

### Grid & Lebar Kontainer
- **Lebar viewport desktop acuan**: `1440px`
- **Kontainer utama**: `max-w-7xl mx-auto` (`1280px`) dengan padding horizontal `px-gutter-lg lg:px-gutter-xl` (`24px` / `32px`)
- **Grid halaman**: Grid 12 kolom (`grid-cols-12`) untuk area terpisah (mis. Berita & Agenda `7:5`, Formulir PMB & Sidebar Ringkasan `8:4`, Footer `4:2:3:3`), serta grid 3 kolom (`grid-cols-1 md:grid-cols-2 lg:grid-cols-3`) untuk Program Studi dan 4 kolom untuk Stats Bar.

### Token Jarak (`spacing`)

| Token | Nilai | Penggunaan Umum |
| :--- | :--- | :--- |
| `gutter-xs` | `4px` | Jarak ikon-teks rapat, jarak antar elemen header kartu |
| `gutter-sm` | `8px` | Jarak antar elemen dalam kartu, gap tab & tombol |
| `gutter-md` | `16px` | Padding internal elemen kecil/input, gap opsi pilihan |
| `gutter-lg` | `24px` | Gap antar-kartu grid (3 & 4 kolom), padding standar kartu (`p-gutter-lg`) |
| `gutter-xl` | `32px` | Padding kartu besar/form (`p-gutter-xl`), jarak antar kartu form |
| `section-sm` | `48px` | Padding vertikal page header & pemisah footer |
| `section-lg` | `80px` | Padding vertikal antar-bagian utama halaman (`py-section-lg`) |
| `page-margin` | `64px` | Margin halaman desktop acuan |

### Bentuk & Radius Sudut (`borderRadius`)

| Token | Nilai | Penggunaan |
| :--- | :--- | :--- |
| `rounded-sm` | `6px` | Tombol tab aktif/inaktif, switcher bahasa, checkbox |
| `rounded` (`DEFAULT`) | `8px` | Radius dasar |
| `rounded-md` | `12px` | Standar kartu, tombol utama/sekunder, input, select, kontainer tab |
| `rounded-lg` | `16px` | Kontainer besar |
| `rounded-xl` | `24px` | Kontainer hero/elevasi ekstra besar |
| `rounded-full` | `9999px` | Badge jenjang (`badge-numeric`, `badge-status`), `badge-dot`, nomor langkah |

### Elevasi & Kedalaman
- Mengandalkan kontras permukaan (`#FFFFFF` di atas `#F8FAFC`) dengan border halus `border-light-outline-variant` (`#C6C6CD`).
- Kartu & navbar menggunakan `shadow-sm`; hover pada `card-action` beralih ke `shadow-md`; bilah statistik melayang menggunakan `shadow-lg` dengan `-mt-12` menumpuk tepi bawah hero.

### Transisi (`motion`)

| Token | Durasi | Delay | Timing Function | Penggunaan |
| :--- | :--- | :--- | :--- | :--- |
| `state-change` | `150ms` | `0ms` | `ease-out` | Perubahan warna hover tombol, tautan, tab, & bayangan kartu |
| `surface-enter` | `250ms` | `0ms` | `cubic-bezier(0.2, 0, 0, 1)` | Kemunculan panel/elemen permukaan |
| `surface-exit` | `150ms` | `0ms` | `cubic-bezier(0.3, 0, 1, 1)` | Penutupan elemen permukaan |

---

## 4. Komponen UI

### A. Komponen Inti Design System (Sticker Sheet)

1. **Badge (`badge`)**
   - `badge-numeric` (`D3 / Diploma 3`): Pil penuh (`rounded-full px-3 py-1`), latar `bg-light-primary-container` (`#DAE2FD`), teks `text-light-on-primary-container` (`#131B2E`), `font-label text-label-sm`.
   - `badge-status` (`D4 / Sarjana Terapan`, `Berita Utama`): Pil penuh (`rounded-full px-3 py-1`), latar `bg-warm-gold-tint` (`#FFEDE3`), teks `text-on-warm-gold-tint` (`#4D2600`), `font-label text-label-sm`.
   - `badge-dot`: Titik indikator aktif (`w-2.5 h-2.5 rounded-full bg-warm-gold`).

2. **Button (`button`)**
   - `button-primary` (*Daftar PMB*): `rounded-md bg-warm-gold text-on-warm-gold px-gutter-lg py-3 font-label text-label-lg shadow-sm hover:bg-warm-gold-hover`.
   - `button-secondary` (*Lihat Program Studi*): `rounded-md bg-light-primary text-light-on-primary px-gutter-lg py-3 font-label text-label-lg shadow-sm hover:bg-navy-elevated` (pada hero gelap menggunakan varian outline `bg-navy-surface/80 border border-navy-elevated text-pure-white`).
   - `button-primary-disabled` (*Pendaftaran Ditutup*): `bg-light-surface-container-high text-light-outline cursor-not-allowed`.
   - `button-icon`: Tombol kotak `w-10 h-10 rounded-md border border-light-outline-variant bg-light-surface hover:bg-light-surface-container-low`.
   - `button-with-icon` (*Daftar Sekarang*, *Kirim Pendaftaran PMB*): `button-primary` ditambah ikon `material-symbols-outlined` berukuran `text-title-lg` di sisi kiri label.

3. **Card (`card`)**
   - `card-elevated` (Berita Utama): `rounded-md bg-light-surface border border-light-outline-variant shadow-sm overflow-hidden`, berisi gambar sampul, metadata tanggal/kategori (`body-sm`), judul (`headline-sm` / `title-lg`), ringkasan (`body-md`), dan tautan aksi.
   - `card-action` (Kartu Program Studi): `flex flex-col justify-between rounded-md bg-light-surface border border-light-outline-variant p-gutter-lg shadow-sm hover:shadow-md`, berisi badge jenjang, judul prodi (`title-lg`), jurusan (`body-sm`), deskripsi (`body-md`), dan footer berpemisah `border-t` dengan tautan `Detail Prodi →` (`text-warm-gold-text`).
   - `card-interactive` & `card-interactive-2` (Kartu Agenda & Tautan): `rounded-md bg-light-surface border border-light-outline-variant p-gutter-lg shadow-sm hover:bg-light-surface-container-low`. Pada beranda dikombinasikan dengan kotak tanggal `bg-deep-navy text-pure-white` (`bulan` emas + `tanggal` putih tebal) di sisi kiri dan ikon `chevron_right` di kanan.

4. **Tabs (`tabs`)**
   - `tabs-horizontal` (Filter Jenjang Prodi): Kontainer `inline-flex flex-wrap gap-gutter-sm rounded-md bg-light-surface-container-low p-1.5 border border-light-outline-variant`. Tab aktif memakai `bg-light-primary text-light-on-primary rounded-sm px-gutter-md py-2`; tab nonaktif transparan dengan `hover:bg-light-surface`.
   - `tabs-with-icon`: Varian `tabs-horizontal` dengan tambahan ikon `material-symbols-outlined text-title-md` sebelum label.

5. **Typography (`typography`)**
   - `typography-display`: `<h1>` dengan `font-display text-display-lg`.
   - `typography-body`: `<p>` dengan `font-body text-body-md text-light-on-surface-variant`.
   - `typography-label`: `<span>` dengan `font-label text-label-md text-warm-gold-text` (eyebrow section).

---

### B. Komponen & Pola Halaman pada Ekspor Stitch

| Komponen / Section | Halaman | Deskripsi & Struktur |
| :--- | :--- | :--- |
| **Top Utility Bar** | Beranda, Formulir PMB | Bilah tipis `h-10 bg-deep-navy border-b border-navy-elevated`: teks status resmi berikon `verified` di kiri; tautan cepat (*SIAKAD*, *E-Learning*, *Perpustakaan*) + pengubah bahasa `ID \| EN` di kanan. |
| **Sticky Main Navbar** | Beranda, Formulir PMB | `sticky top-0 z-40 h-20 bg-light-surface border-b border-light-outline-variant shadow-sm`: logo perisai Poliban + tagline, 5 menu navigasi (`Profil`, `Akademik`, `PMB`, `Riset`, `Berita`) dengan garis bawah `border-b-2 border-warm-gold` untuk halaman aktif, dan CTA `Daftar PMB`. |
| **Hero Section** | Beranda | Latar foto kampus + overlay gradien navy (`#0F172A`), badge dot status PMB, `display-lg` 3 baris, deskripsi `body-lg`, serta dua tombol CTA (`Daftar Sekarang` & `Lihat Program Studi`). |
| **Floating Excellence Stats Bar** | Beranda | Grid 4 kolom (`rounded-md bg-light-surface border shadow-lg -mt-12`) menampilkan 4 metrik institusi (`Akreditasi Unggul`, `24+ Program Studi`, `96% Serapan Kerja`, `120+ Mitra Industri`) dengan ikon dalam kotak `w-11 h-11 bg-light-surface-container-low`. |
| **Program Studi Grid + Filter** | Beranda | Header section (eyebrow + `headline-lg` + deskripsi) sejajar dengan `tabs-horizontal` (*Unggulan (6)*, *D4 (10)*, *D3 (11)*, *D2 (1)*, *Semua (22)*), diikuti grid 3 kolom berisi `card-action`. |
| **Berita & Agenda Kampus** | Beranda | Split layout 12 kolom (`7:5`): kiri `card-elevated` untuk *Berita Utama* lengkap dengan gambar dan badge; kanan 3 buah `card-interactive` agenda kampus bertanggal. |
| **Page Header + Breadcrumb** | Formulir PMB | Section `bg-deep-navy py-section-sm` berisi breadcrumb (`Beranda > Halaman`), judul `headline-lg`, dan subjudul `body-md`. |
| **Form Bertahap & Input** | Formulir PMB | Kolom kiri (`lg:col-span-8`): kartu langkah bernomor lingkaran `deep-navy` (`1`, `2`, `3`), kartu pilihan radio jalur seleksi, input teks/email/tel/select (`rounded-md border-light-outline-variant px-gutter-md py-2.5`), checkbox pernyataan, tombol submit `button-with-icon`, dan banner konfirmasi (`bg-light-primary-container`). |
| **Sidebar Ringkasan & Jadwal** | Formulir PMB | Kolom kanan (`lg:col-span-4`): kartu putih `Ringkasan Pendaftaran` (`<dl>` + total biaya `Rp 250.000`) dan kartu gelap `bg-deep-navy` untuk `Jadwal Penting PMB 2026`. |
| **Structured Dark Navy Footer** | Beranda, Formulir PMB | `bg-deep-navy pt-section-lg pb-gutter-xl`: grid 12 kolom (`4:2:3:3`) berisi identitas & alamat kampus + 4 ikon media sosial, *Tautan Cepat*, *Layanan Akademik*, dan *Kontak Resmi*, diikuti baris hak cipta di bagian bawah. |
