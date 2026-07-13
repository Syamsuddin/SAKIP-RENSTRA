# sakip-renstra

![sakip-renstra banner](assets/sakip-renstra-banner.jpg)

**Menyusun Renstra OPD lima tahunan sesuai Permendagri 86/2017, terisi maksimal dari data dan penelusuran, dalam satu file Word.**

![License](https://img.shields.io/badge/License-GPLv3-blue.svg)
![Version](https://img.shields.io/badge/versi-1.0.0-green.svg)
![Basis](https://img.shields.io/badge/basis-Permendagri%2086%2F2017-orange.svg)
![Bahasa](https://img.shields.io/badge/bahasa-Indonesia-red.svg)

sakip-renstra adalah skill Claude mandiri untuk menyusun **Rencana Strategis (Renstra) Perangkat Daerah** periode lima tahun menjadi dokumen docx formal berstatus draf, mengikuti sistematika resmi delapan bab **Pasal 111 Permendagri Nomor 86 Tahun 2017**.

Karena dokumennya berstatus draf, skill mengisi sebanyak mungkin agar pengguna tidak menghadapi halaman kosong, tetapi tidak pernah dengan karangan: setiap isian membawa jejak sumbernya.

---

## Kenapa skill ini ada

Renstra itu berat: delapan bab, penuh capaian periode lalu, isu strategis, strategi, dan program lima tahunan. Banyak yang berhenti karena tidak tahu mengisi dari mana. sakip-renstra membalik alurnya: skill menelusuri dulu apa yang bisa ditemukan (LKjIP terpublikasi, data BPS, indeks resmi, nomenklatur Kemendagri, telaahan Renstra Kementerian), lalu pengguna tinggal mengonfirmasi, bukan memasok dari nol. Konfirmasi jauh lebih murah daripada mengisi.

Dan bila Anda sudah memakai sakip-pokin dan sakip-indikator, tujuan, sasaran, dan indikator tinggal diimpor, bukan dibangun ulang.

---

## Tiga saluran pengisian, selalu bersumber

| Penanda | Arti |
|---|---|
| `[TERVALIDASI]` | Dari dokumen unggahan, verbatim (mis. sasaran RPJMD). |
| `[WEB: sumber, tahun]` | Hasil penelusuran daring resmi, berkutipan, menunggu konfirmasi. |
| `[USULAN]` | Penalaran skill (mis. kandidat isu strategis, pentahapan strategi). |
| `[ISI:]` | Tidak ditemukan di manapun (mis. pagu indikatif). |

Semua fakta hasil penelusuran direkap di **Lampiran Daftar Fakta Hasil Penelusuran** (dengan URL dan tanggal), supaya draf dapat diverifikasi dalam sekali pindai sebelum naik status.

---

## Masukan dan keluaran

**Masukan wajib**: RPJMD dan Peraturan Bupati SOTK. Dengan dua ini skill jalan mandiri.

**Pengayaan opsional**: dosir-pokin.json dan dosir-indikator.json (tujuan, sasaran, indikator diimpor; temuannya jadi bahan isu strategis), Renstra periode lalu, LKjIP, dan daftar nomenklatur program.

**Keluaran**: satu berkas docx delapan bab sesuai Pasal 111, dengan tabel baku T-C.26, T-C.27 (landscape), dan T-C.28, plus Lampiran Daftar Fakta. Ditambah dosir-renstra.json.

---

## Struktur dokumen (Pasal 111)

1. BAB I Pendahuluan
2. BAB II Gambaran Pelayanan Perangkat Daerah
3. BAB III Permasalahan dan Isu Strategis
4. BAB IV Tujuan dan Sasaran
5. BAB V Strategi dan Arah Kebijakan (Tabel T-C.26)
6. BAB VI Rencana Program dan Kegiatan serta Pendanaan (Tabel T-C.27, halaman landscape)
7. BAB VII Kinerja Penyelenggaraan Bidang Urusan (Tabel T-C.28)
8. BAB VIII Penutup

---

## Dua mode

- **SUSUN**: menyusun rancangan Renstra baru, mandiri atau dengan pengayaan dosir.
- **KOREKSI**: menyinkronkan Renstra draf dengan informasi baru.

Mode UBAH (Renstra Perubahan tengah periode) direncanakan untuk v1.1.

---

## Disiplin anti-fabrikasi dan risiko

Status draf melisensikan isi-bersumber, bukan isi-karangan. Skill menjaga:
- Nomenklatur program tidak dikarang, dari nomenklatur resmi atau `[ISI:]`.
- Pagu indikatif selalu dari pengguna atau `[ISI:]`.
- Fakta penelusuran diverifikasi identitas entitasnya (agar tidak tertukar dengan daerah bernama mirip) dan terdegradasi anggun ke `[ISI:]` bila tak ditemukan.
- Tanpa mengarang nomor regulasi, tanpa em/en dash, penanda di kolom bukan narasi.

Risiko yang diakui jujur: penelusuran bisa memulangkan data basi atau salah entitas, dan draf yang terisi penuh bisa terlihat lebih jadi daripada kenyataannya. Mitigasinya penanda `[WEB:]` yang mencolok, Lampiran Daftar Fakta, dan pernyataan draf di Kata Pengantar.

---

## Instalasi

Repo ini adalah plugin sekaligus marketplace-nya sendiri (`.claude-plugin/plugin.json` dan `.claude-plugin/marketplace.json`). Di Claude Code:

```shell
/plugin marketplace add Syamsuddin/SAKIP-RENSTRA
/plugin install sakip-renstra@sakip-renstra
```

Skill bersifat model-invoked (Claude memanggilnya otomatis sesuai pemicu di atas), atau panggil eksplisit lewat `/sakip-renstra:sakip-renstra`.

Untuk uji coba lokal sebelum instalasi permanen:

```shell
claude --plugin-dir /path/ke/SAKIP-RENSTRA
```

Idealnya dipasang bersama sakip-pokin dan sakip-indikator (repo/marketplace terpisah).

---

## Contoh prompt

- "Susun Renstra Diskominfo HSS 2025 sampai 2030 dari RPJMD dan Perbup SOTK ini. Ini juga dosir-pokin.json dan dosir-indikator.json-nya."
- "Buatkan rancangan Renstra Dinas Kesehatan, telusuri capaian periode lalu yang bisa ditemukan."
- "Turunkan Renstra Bappeda dari RPJMD, saya belum punya dosir pohon kinerja."

Skill akan menelusuri data yang bisa ditemukan, menyodorkan tabel konfirmasi (fakta hasil penelusuran + sisa yang perlu diisi seperti pagu), lalu menghasilkan dokumen.

---

## Dependensi

- `docx` (npm) untuk membangun dokumen Word (mesin serupa sakip-pokin dan sakip-indikator, dengan tambahan section landscape).
- `soffice`, `pdftoppm`, `pandoc` untuk konversi, verifikasi, dan pembacaan.
- Akses penelusuran web untuk mode SUSUN.
- Skill publik `/mnt/skills/public/docx/` (bawaan lingkungan Claude resmi) sebagai panduan dasar docx-js. Bila dipasang di lingkungan yang tidak menyertakan skill publik ini pada path tersebut, Langkah 8 (rakit docx) perlu menyesuaikan rujukannya.

---

## Keterbatasan dan lingkup

sakip-renstra fokus pada Renstra OPD lima tahunan, dan tidak menyusun Renja (itu sakip-renja), pohon kinerja, atau menilai AKIP. Skill menghapus beban metodologi dan sebagian beban data (lewat penelusuran), tetapi tidak dapat mengarang realita OPD; pagu dan data internal tak terpublikasi tetap perlu dilengkapi pengguna.

---

## Lisensi

Skill ini dilisensikan di bawah **GNU General Public License v3.0 (GPL-3.0-only)**.

Hak Cipta (C) 2026 Syamsuddin.

sakip-renstra adalah perangkat lunak bebas: Anda dapat mendistribusikan ulang dan/atau memodifikasinya di bawah ketentuan GNU General Public License versi 3. Program ini didistribusikan dengan harapan berguna, tetapi TANPA JAMINAN APA PUN. Salinan lengkap lisensi ada pada berkas [LICENSE](LICENSE), atau lihat <https://www.gnu.org/licenses/gpl-3.0.txt>.

---

## Penulis

**Syamsuddin** (Pak Syams), praktisi tata kelola digital pemerintahan daerah, Kabupaten Hulu Sungai Selatan, Kalimantan Selatan. Bagian dari rangkaian alat SAKIP dengan disiplin anti-fabrikasi sebagai prinsip utama. Dirancang berpasangan dengan sakip-pokin, sakip-indikator, dan (berikutnya) sakip-renja.
