---
name: sakip-renstra
description: >-
  Menyusun Rencana Strategis (Renstra) Perangkat Daerah (OPD) periode lima tahun
  menjadi satu dokumen docx formal berstatus draf, mengikuti sistematika resmi
  Pasal 111 Peraturan Menteri Dalam Negeri Nomor 86 Tahun 2017 (delapan bab:
  pendahuluan, gambaran pelayanan, permasalahan dan isu strategis, tujuan dan
  sasaran, strategi dan arah kebijakan, rencana program dan kegiatan serta
  pendanaan, kinerja penyelenggaraan bidang urusan, penutup). Masukan wajib RPJMD
  dan Peraturan Bupati SOTK; masukan opsional untuk pengayaan berupa dosir-pokin.json
  dan dosir-indikator.json (dari skill sakip-pokin dan sakip-indikator), Renstra
  periode lalu, LKjIP, dan daftar nomenklatur program. Skill mengisi dokumen secara
  maksimal dari tiga saluran: dokumen unggahan, penelusuran web berkutipan (LKjIP dan
  data BPS terpublikasi, indeks resmi, nomenklatur Kemendagri, telaahan Renstra
  Kementerian), dan penalaran berlabel usulan; yang tidak ditemukan di manapun
  ditandai untuk diisi. WAJIB dipakai setiap kali pengguna minta: menyusun atau
  membuat Renstra OPD; menurunkan Renstra dari RPJMD; merumuskan tujuan, sasaran,
  strategi, arah kebijakan, program dan kegiatan lima tahunan OPD; atau menyusun
  rancangan awal Renstra Perangkat Daerah. Pemicu: 'susun Renstra [OPD]', 'buatkan
  rencana strategis [OPD]', 'turunkan Renstra dari RPJMD', 'buat dokumen Renstra
  OPD'. Basis Permendagri 86/2017 dan Permendagri 90/2019. Skill ini MANDIRI dari
  dua masukan wajib, dengan pengayaan opsional bila dosir tersedia.
---

# SAKIP Renstra OPD (sakip-renstra)

Skill mandiri untuk menyusun **Rencana Strategis (Renstra) Perangkat Daerah** periode lima tahun menjadi **satu dokumen docx formal berstatus draf**, mengikuti sistematika resmi **Pasal 111 Permendagri Nomor 86 Tahun 2017**. Nomenklatur program mengacu **Permendagri Nomor 90 Tahun 2019** beserta pemutakhirannya.

Fungsi tunggal: Renstra OPD. Skill ini TIDAK menyusun Renja (itu skill sakip-renja), pohon kinerja (sakip-pokin), atau menyimulasikan AKIP. Renstra Perubahan (mode UBAH) belum termasuk pada versi ini.

## Filosofi pengisian: mandiri, maksimal, tetapi selalu bersumber

Dokumen ini berstatus draf, sehingga skill mengisi sebanyak mungkin agar pengguna tidak menghadapi halaman kosong. Namun status draf TIDAK melonggarkan disiplin anti-fabrikasi. Prinsipnya tetap: jangan menyajikan sesuatu tanpa sumber seolah fakta. Yang berubah adalah saluran sumber diperluas menjadi tiga:

1. **Dokumen unggahan** (RPJMD, SOTK, dosir, LKjIP): dikutip, ditandai `[TERVALIDASI]`.
2. **Penelusuran web berkutipan**: fakta dari sumber daring resmi, ditandai `[WEB: sumber, tahun]`, membawa jejak asal dan menunggu konfirmasi.
3. **Penalaran skill**: usulan yang diturunkan dari struktur (mis. isu dari analisis, strategi dari cabang), ditandai `[USULAN]`.

Yang TETAP HARAM: mengisi sesuatu yang tidak ditemukan di manapun lalu menyajikannya polos. Itu tetap `[ISI:]`, apa pun status dokumen.

## Taksonomi penanda

| Penanda | Arti |
|---|---|
| `[TERVALIDASI]` | Dari dokumen unggahan, verbatim (mis. sasaran RPJMD). |
| `[WEB: sumber, tahun]` | Hasil penelusuran daring, berkutipan, menunggu konfirmasi (mis. capaian dari LKjIP terpublikasi, data BPS). |
| `[USULAN]` | Penalaran skill (mis. kandidat isu strategis, pentahapan strategi). |
| `[ISI:]` | Tidak ditemukan di manapun (mis. pagu indikatif, data internal tak terpublikasi). |

Semua penanda ditaruh di kolom tabel atau catatan, bukan menyusup ke kalimat naratif. Tanpa em dash dan en dash pada dokumen keluaran.

## Masukan

**Wajib**: RPJMD (sumber tujuan/sasaran daerah) dan Peraturan Bupati SOTK (struktur dan tugas fungsi). Dengan dua ini skill sudah bisa jalan mandiri.

**Opsional, untuk pengayaan** (rincian di `references/input-dan-pengayaan.md`):
- `dosir-pokin.json` dan `dosir-indikator.json`: bila ada, tujuan/sasaran/indikator (Bab IV dan VII) diimpor, bukan dibangun ulang, dan temuannya (cabang yatim, ketergantungan lintas-OPD) menjadi bahan isu strategis Bab III.
- Renstra periode lalu dan LKjIP: untuk capaian periode lalu di Bab II.
- Daftar nomenklatur program urusan terkait: untuk Bab VI.

## Dua mode (v1.0)

| Mode | Kapan dipakai |
|---|---|
| **SUSUN** | Menyusun rancangan Renstra baru dari nol (mandiri) atau dengan pengayaan dosir. |
| **KOREKSI** | Menyinkronkan Renstra draf yang sudah ada dengan informasi baru (SOTK direvisi, RPJMD baru, dosir baru). |

Mode UBAH (Renstra Perubahan tengah periode) ditunda ke v1.1 karena memerlukan perbandingan sebelum-sesudah tersendiri.

## Alur mode SUSUN

### Langkah 1: Baca masukan wajib, deteksi pengayaan
Baca RPJMD (cari tujuan, sasaran, indikator, target yang relevan dengan urusan OPD, gunakan pencarian terarah) dan SOTK (struktur, tugas fungsi). Deteksi berkas pengayaan di unggahan. Tentukan OPD, kabupaten, dan periode Renstra.

### Langkah 2: Penelusuran web (pengisian maksimal berbukti)
Telusuri fakta yang dapat dipublikasi untuk Bab II dan III, dengan disiplin di `references/pengisian-per-bab.md`:
- LKjIP dan Renstra lama OPD (situs OPD atau PPID): capaian kinerja periode lalu.
- Data BPS kabupaten: demografi, IPM, indikator makro untuk konteks.
- Indeks resmi terpublikasi yang relevan (mis. indeks SPBE oleh Kemenpan untuk Diskominfo).
- Telaahan Renstra Kementerian terkait (langkah resmi Permendagri 86/2017; untuk Diskominfo, Renstra Komdigi).
- Nomenklatur program resmi (Permendagri 90/2019 dan pemutakhiran Kepmendagri terkini; telusuri nomor pemutakhiran, jangan mengarang).

Tiap fakta hasil penelusuran WAJIB: (a) diverifikasi identitas entitasnya (pastikan benar kabupaten dan OPD yang dimaksud, bukan daerah bernama mirip); (b) ditandai `[WEB: sumber, tahun]`; (c) dicatat di Lampiran Daftar Fakta Hasil Penelusuran dengan URL dan tanggal penelusuran. Bila tidak ditemukan atau situs mati, terdegradasi anggun ke `[ISI:]`, jangan memaksa.

### Langkah 3: Tujuan dan sasaran (Bab IV)
Bila dosir tersedia, impor tujuan/sasaran/indikator dari `dosir-pokin.json` dan `dosir-indikator.json` (satu-fakta-satu-rumah). Bila tidak, turunkan dari RPJMD (sasaran daerah yang relevan dengan urusan OPD) dan tugas fungsi SOTK, dengan logika ringkas. Kutip sasaran RPJMD verbatim `[TERVALIDASI]`.

### Langkah 4: Isu strategis (Bab III), usulan berbukti
Susun kandidat isu strategis dari bukti, bukan jargon (rincian di `references/pengisian-per-bab.md`): cabang yatim Arah B dan ketergantungan lintas-OPD dari dosir-pokin (isu kelembagaan dan koordinasi); indikator berstatus perlu perbaikan dari dosir-indikator (isu kapasitas pengukuran); sasaran RPJMD yang menuntut lompatan besar (isu kesiapan); gap tugas fungsi SOTK terhadap tuntutan sasaran; serta hasil telaahan Renstra Kementerian `[WEB:]`. Tiap isu berlabel `[USULAN]` dengan jejak asalnya, untuk dikonfirmasi, ditambah, atau dicoret pengguna.

### Langkah 5: Strategi dan arah kebijakan (Bab V)
Strategi pada dasarnya adalah cabang pohon kinerja yang dibahasakan sebagai jalur tindakan. Usulkan strategi per sasaran dari struktur cabang, lalu arah kebijakan sebagai pentahapan strategi antar tahun (mis. tahun awal fondasi, tengah perluasan, akhir pemantapan). Pentahapan berlabel `[USULAN]` karena keputusan kebijakan. Sajikan mengikuti format Tabel T-C.26.

### Langkah 6: Program dan pendanaan (Bab VI), zona paling rawan
Dua aturan keras: (a) nomenklatur program, kegiatan, dan subkegiatan TIDAK boleh dikarang; ambil dari nomenklatur resmi (unggahan pengguna atau `[WEB:]` Permendagri 90/2019 dan pemutakhiran). Bila tidak tersedia, kolom program `[ISI:]`. Skill boleh mengusulkan pemetaan cabang ke program bila daftar nomenklatur tersedia, ditandai `[USULAN]`. (b) Pagu indikatif SELALU dari pengguna melalui gerbang batch, atau `[ISI:]` per baris. Sajikan mengikuti format Tabel T-C.27 (lihat catatan landscape di referensi docx).

### Langkah 7: GERBANG BATCH (berhenti sekali, terbatch)
Karena browsing sudah dilakukan, gerbang ini ringan: konfirmasi, bukan pasok. Sodorkan dalam satu tabel:
- Fakta hasil penelusuran `[WEB:]` untuk dicek benar oleh pengguna (mis. capaian 2024 dari LKjIP yang ditemukan).
- Konfirmasi kandidat isu strategis dan pentahapan strategi.
- Sisa yang benar-benar tak ditemukan, terutama pagu indikatif lima tahunan.

**Hentikan giliran di sini**, jangan merakit dokumen sebelum pengguna membalas. Berhenti hanya sekali. **Klausa sebagian**: terima yang sudah diisi, sisanya tetap `[ISI:]`, jangan menyandera dokumen. Jelaskan istilah dalam bahasa sederhana untuk pengguna awam.

### Langkah 8: Rakit docx, verifikasi, sajikan
Rakit dokumen delapan bab mengikuti Pasal 111 dan tabel baku (lihat `references/struktur-dokumen-dan-docx.md`; Tabel T-C.27 memakai section landscape). Sertakan Lampiran Daftar Fakta Hasil Penelusuran. Verifikasi render (konversi PDF, periksa halaman, khususnya section landscape). Perbarui `dosir-renstra.json`. Sajikan docx dan dosir via present_files.

## Mode KOREKSI
Baca Renstra draf dan dosir yang ada, bandingkan dengan informasi baru, terapkan koreksi, catat di `log_koreksi`, rakit ulang, sajikan.

## Ilusi otoritas (peringatan yang harus dijaga)
Draf yang terisi penuh terlihat lebih jadi daripada kenyataannya. Mitigasi: penanda `[WEB:]` yang mencolok, Lampiran Daftar Fakta, dan kalimat tegas di Kata Pengantar bahwa fakta hasil penelusuran belum dikonfirmasi dan dokumen berstatus draf. Mode SUSUN memakai banyak panggilan penelusuran dan hasilnya dapat berbeda antar-waktu karena web berubah; tanggal penelusuran di lampiran menjawab itu.

## Kontrak Data: Dosir Renstra (ringkas)

`dosir-renstra.json`, rumah bagi hasil kerja Renstra. Skema (lihat `assets/dosir-renstra-template.json`):

```
opd, kabupaten, periode,
sumber { rpjmd, perbup_sotk, pengayaan[] },
gambaran_pelayanan { struktur, capaian_lalu[] },  // capaian menandai [WEB:]/[ISI:]
isu_strategis[],                                    // teks + asal + status
tujuan_sasaran[],                                   // impor dosir atau turunan, target_pertahun {tahun_1..tahun_5}
strategi_arah_kebijakan[],                          // arah_kebijakan_pertahun {tahun_1..tahun_5}
program_pendanaan[],                                // nomenklatur + pagu_pertahun {tahun_1..tahun_5} (pagu [ISI:])
fakta_penelusuran[],                                // rekap [WEB:] dengan url dan tanggal
isi_terbuka[],                                      // bab + kolom yang belum terisi
log_koreksi[]                                       // jejak perubahan mode KOREKSI: field, nilai lama/baru, alasan
```

Persistensi memakai pola unggah-ulang yang sama dengan skill SAKIP lain.

## Referensi (baca sesuai kebutuhan)
- `references/sistematika-renstra-86-2017.md` - Sistematika Pasal 111, tabel baku T-C.26/27/28, dan tahapan resmi. **Baca saat merancang struktur dan Bab IV sampai VII.**
- `references/pengisian-per-bab.md` - Saluran pengisian per bab, disiplin penelusuran web, verifikasi entitas, dan aturan mutu sumber. **Baca di Langkah 2 sampai 6.**
- `references/struktur-dokumen-dan-docx.md` - Struktur bab, helper docx-js (serupa sakip-pokin), section landscape untuk T-C.27, dan verifikasi. **Baca di Langkah 8.**
- `references/input-dan-pengayaan.md` - Cara membaca masukan wajib dan pengayaan opsional. **Baca di Langkah 1 dan 3.**
- `assets/dosir-renstra-template.json` - Kerangka Dosir Renstra.

## Versi dan Changelog

**Versi saat ini: v1.0.0**

- **v1.0.0** - Rilis awal. Dua mode: SUSUN dan KOREKSI. Masukan wajib RPJMD dan Perbup SOTK, mandiri, dengan pengayaan opsional dari dosir-pokin.json, dosir-indikator.json, Renstra lama, dan LKjIP. Pengisian maksimal berbasis tiga saluran (unggahan, penelusuran web berkutipan, penalaran) dengan taksonomi penanda [TERVALIDASI], [WEB:], [USULAN], [ISI:]. Isu strategis dan strategi diusulkan berbukti dari struktur dan penelusuran. Gerbang batch ringan berbasis konfirmasi. Keluaran satu dokumen docx delapan bab mengikuti Pasal 111 Permendagri 86/2017 dengan tabel baku T-C.26/27/28 dan Lampiran Daftar Fakta Hasil Penelusuran. Mesin docx serupa sakip-pokin dan sakip-indikator, dengan tambahan section landscape untuk tabel program lima tahunan. Disiplin anti-fabrikasi diperluas ke penelusuran web dengan verifikasi entitas dan degradasi anggun. Dosir Renstra dengan pola unggah-ulang. Ruang lingkup berikutnya: mode UBAH (Renstra Perubahan) di v1.1, dan penarikan nomenklatur program otomatis yang lebih dalam.
