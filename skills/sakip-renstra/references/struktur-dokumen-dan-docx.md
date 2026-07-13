# Struktur Dokumen dan Teknis DOCX

Dibaca di Langkah 8. Mesin docx dibuat SERUPA dengan sakip-pokin dan sakip-indikator (docx-js, tabel lebar-ganda, HeadingLevel untuk Daftar Isi, verifikasi render). Yang baru di sini: section berorientasi landscape untuk tabel program lima tahunan (T-C.27) yang sangat lebar.

**Sebelum menulis skrip apa pun:** baca `/mnt/skills/public/docx/SKILL.md`. File ini melengkapi, bukan menggantikan, panduan docx umum.

## Bagian 1: Struktur bab

Ikuti sistematika Pasal 111 (delapan bab) di `references/sistematika-renstra-86-2017.md`. Dokumen berstatus draf. Judul dokumen: "Rencana Strategis [Nama OPD] Tahun [awal] sampai [akhir]".

### Halaman pembuka
- **Sampul.** Judul, nama OPD, Pemda, periode, "Disusun oleh Subbagian Perencanaan", dan baris "Dokumen Bahan Kerja (Draf), fakta hasil penelusuran belum dikonfirmasi".
- **Kata Pengantar.** Nada draf kerja. WAJIB memuat kalimat tegas bahwa dokumen berstatus draf dan fakta bertanda hasil penelusuran (`[WEB:]`) belum dikonfirmasi serta perlu diverifikasi melalui Lampiran Daftar Fakta.
- **Daftar Isi, Daftar Tabel.** Otomatis dari heading dan caption.

### Bab I sampai VIII
Delapan bab sesuai Pasal 111. Tabel baku: T-C.26 (Bab V), T-C.27 (Bab VI, landscape), T-C.28 (Bab VII). Legenda penanda (`[TERVALIDASI]`, `[WEB:]`, `[USULAN]`, `[ISI:]`) dijelaskan sekali di Bab I sebelum pembaca masuk isi.

### Lampiran
Wajib: **Daftar Fakta Hasil Penelusuran** (tabel: No, Fakta, Nilai, Sumber, URL, Tanggal, Bab). Opsional: catatan Dosir.

## Bagian 2: Helper docx-js (serupa dua skill sebelumnya)

`require('docx')` langsung. Terapkan disiplin yang sama:
- **Daftar Isi otomatis**: judul pakai `HeadingLevel.HEADING_1` dan `HEADING_2`, gunakan `TableOfContents`, set `features: { updateFields: true }`.
- **Tabel lebar ganda**: `columnWidths` pada tabel dan `width` DXA pada tiap sel, jumlah sama; hindari `PERCENTAGE`; header `ShadingType.CLEAR` fill abu-abu.
- **PageBreak** di dalam `Paragraph`; jangan `\n`.
- **Dot leader** dengan `PositionalTab`.
- **Penomoran** lewat konfigurasi `numbering`.

## Bagian 3: Section landscape untuk T-C.27 (elemen baru)

Tabel T-C.27 memuat program dikali (target dan pagu untuk setiap tahun sepanjang periode), sangat lebar dan tidak muat pada halaman potret. Solusinya: taruh Bab VI (atau minimal tabel T-C.27) pada **section terpisah berorientasi landscape**, sementara bab lain tetap potret.

docx-js mendukung banyak section dalam satu dokumen, masing-masing dengan orientasi sendiri. Pola:

```
sections: [
  { properties: { page: { size: { orientation: PageOrientation.PORTRAIT } }, ... }, children: [ ...bab I sampai V... ] },
  { properties: { page: { size: { orientation: PageOrientation.LANDSCAPE }, margin: {...} } }, children: [ ...Bab VI dengan tabel T-C.27... ] },
  { properties: { page: { size: { orientation: PageOrientation.PORTRAIT } }, ... }, children: [ ...Bab VII, VIII, lampiran... ] },
]
```

Catatan penting:
- Pada section landscape, lebar area kerja bertambah; sesuaikan `columnWidths` T-C.27 mengikuti lebar landscape (A4 landscape kira-kira 16838 twip dikurangi margin), bukan lebar potret.
- Daftar Isi tetap dari satu dokumen; TableOfContents di section pertama tetap menghimpun heading di semua section.
- Nomor halaman berlanjut antar section; pasang footer nomor halaman pada tiap section bila diperlukan.
- Import `PageOrientation` dari `docx`.

Bila T-C.27 masih terlalu lebar meski landscape (periode panjang), pertimbangkan memecah tabel per kelompok tahun dan memberi rujukan, jangan memaksa satu tabel yang tak terbaca.

## Bagian 4: Verifikasi wajib (sama dengan skill sebelumnya)

Setelah docx jadi, render dan periksa:

```bash
python /mnt/skills/public/docx/scripts/office/soffice.py --headless --convert-to pdf output.docx
pdftoppm -jpeg -r 100 output.pdf hal
ls hal-*.jpg
```

Periksa khusus: Daftar Isi terisi; **halaman Bab VI benar-benar landscape** dan tabel T-C.27 tidak terpotong; tabel lain tidak rusak; Lampiran Daftar Fakta tampil; penanda `[WEB:]` dan `[ISI:]` ada di kolom, tidak bocor ke narasi; tidak ada em/en dash. Perbaiki sebelum present_files.
