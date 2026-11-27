# [NAMA PROYEK: contoh "Sistem Cetak Dokumen Transaksi Toko"]

Sistem pencetakan dokumen transaksi toko (struk penjualan, laporan harian, nota utang)
yang dapat dikeluarkan lewat berbagai media (printer thermal, PDF, WhatsApp)
menggunakan **Bridge Pattern**.

> Tugas Mata Kuliah: [PEMROGRAMAN BERORIENTASI OBJEK] | Dosen: [Ermin, S.Kom., M.Kom.] | Kelompok: [KELOMPOK 2 KELAS A]

---

## 1. Latar Belakang Masalah
<!-- 2-3 kalimat. Contoh: toko kecil butuh mencetak struk, laporan, dan nota utang,
     tetapi media keluarannya berbeda-beda. Tanpa pola yang tepat, kelas bertambah banyak
     dan sulit dirawat (3 dokumen x 3 media = 9 kelas). -->
[ISI]

## 2. Solusi: Bridge Pattern
Program dipisah menjadi dua sisi yang berdiri sendiri:

| Sisi | Fungsi | Kelas |
|---|---|---|
| **Abstraction** | Apa yang dicetak | `DokumenTransaksi`, `StrukPenjualan`, `LaporanHarian`, `NotaUtang` |
| **Implementor** | Dicetak/dikirim lewat apa | `MediaKeluaran`, `PrinterThermal`, `DokumenPDF`, `WhatsApp` |

Penghubungnya adalah variabel `media` di dalam `DokumenTransaksi`.
`MediaFactory` membuat media sesuai `config.properties`, dan fitur *fallback*
memakai media cadangan jika media utama gagal.


## 3. Struktur Folder
<!-- Sesuaikan dengan isi repo yang sebenarnya -->
```
[nama-repo]/
├── java/
│   ├── DokumenTransaksi.java
│   ├── StrukPenjualan.java
│   ├── LaporanHarian.java
│   ├── NotaUtang.java
│   ├── MediaKeluaran.java
│   ├── PrinterThermal.java
│   ├── DokumenPDF.java
│   ├── WhatsApp.java
│   ├── MediaFactory.java
│   ├── config.properties
│   └── [FILE MAIN / TES]
├── python/
│   └── [FILE PYTHON]
├── docs/
│   ├── class-diagram.png
│   ├── sequence-diagram.png
│   └── laporan.pdf
└── README.md
```

## 4. Persyaratan
- Java JDK [VERSI, contoh 17] atau lebih baru
- Python [VERSI, contoh 3.10] atau lebih baru
- [Library lain bila ada, contoh: pustaka PDF]

## 5. Cara Menjalankan

### Program Java
```bash
cd java
javac *.java
java [NAMA_KELAS_MAIN]
```

Untuk pengujian bagian Abstraction:
```bash
java TesAbstraction
```

### Program Python
```bash
cd python
python [NAMA_FILE].py
```

## 6. Konfigurasi (`config.properties`)
<!-- Isi sesuai file Dev -->
```properties
# contoh, sesuaikan dengan file asli
media.utama=[printer/pdf/whatsapp]
media.cadangan=[printer/pdf/whatsapp]
```

| Kunci | Arti | Nilai yang valid |
|---|---|---|
| `[KUNCI]` | [ARTI] | [NILAI] |

## 7. Contoh Penggunaan
```java
StrukPenjualan struk = new StrukPenjualan(printer, "001", "Stella");
struk.tambahItem("Beras 5kg", 1, 68000);
struk.tambahItem("Minyak 1L", 2, 18000);
struk.setBayar(110000);
struk.kirim();          // keluar lewat printer

struk.setMedia(wa);     // ganti media
struk.kirim();          // dokumen yang sama, keluar lewat WhatsApp
```

**Contoh keluaran:**
```
[TEMPEL HASIL TERMINAL DI SINI]
```

## 8. Pengujian
| No | Skenario | Hasil yang diharapkan | Status |
|---|---|---|---|
| 1 | Struk 2 barang | Total Rp 104.000 | [LULUS/GAGAL] |
| 2 | Ganti media Printer ke WhatsApp | Isi sama, media berbeda | [LULUS/GAGAL] |
| 3 | Struk tanpa barang | Ditolak | [LULUS/GAGAL] |
| 4 | Cicilan 50.000 dari 150.000 | Sisa Rp 100.000 | [LULUS/GAGAL] |
| 5 | Cicilan melebihi sisa | Ditolak | [LULUS/GAGAL] |
| 6 | Laporan harian 1 struk + 1 utang | Total penjualan Rp 104.000 | [LULUS/GAGAL] |
| 7 | Media null | Ditolak | [LULUS/GAGAL] |
| 8 | Media utama gagal, fallback aktif | Pindah ke media cadangan | [LULUS/GAGAL] |

## 9. Pembagian Tugas
| Anggota | Tanggung jawab |
|---|---|
| **Abigael** | Analisis dan perancangan sistem, UML Class & Sequence Diagram, program Python, bagian awal laporan, penggabungan hasil |
| **Stella** | Abstraction (`DokumenTransaksi`, `StrukPenjualan`, `LaporanHarian`, `NotaUtang`), kode Java Abstraction, pengujian, laporan Abstraction dan cara kerja sistem |
| **Dev** | Implementor (`MediaKeluaran`, `PrinterThermal`, `DokumenPDF`, `WhatsApp`), `MediaFactory`, `config.properties`, fitur fallback, pengujian, laporan Implementor dan Factory |
| **Bersama** | Pengujian Java dan Python, README, video demo dan presentasi, pemeriksaan laporan |

## 10. Demo
Video demonstrasi: [LINK VIDEO]

## 12. Anggota Tim
- [Nama Sa], [NIM]
- Stella, [NIM]
- Dev, [NIM]
