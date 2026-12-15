# Kalkulator Hipotek (Mortgage Calculator)

Aplikasi CLI (*Command Line Interface*) sederhana berbasis **Java** untuk menghitung estimasi cicilan bulanan hipotek berdasarkan jumlah pokok pinjaman, suku bunga tahunan, dan tenor pinjaman.

---

## Fitur Utama

- **Validasi Input Otomatis:**
  - Nominal pinjaman dibatasi dalam rentang **$1,000 ($1k) – $1,000,000 ($1M)**.
  - Suku bunga tahunan dibatasi dalam rentang **1% – 30%**.
- **Perhitungan Cicilan Bulanan:** Menghitung pembayaran bulanan tetap menggunakan rumus amortisasi standar.
- **Format Mata Uang:** Menampilkan hasil perhitungan akhir dalam format mata uang menggunakan `java.text.NumberFormat`.

---

## Rumus Perhitungan

Perhitungan cicilan bulanan ($M$) menggunakan persamaan berikut:

$$M = P \frac{r(1 + r)^n}{(1 + r)^n - 1}$$

**Keterangan:**
- $P$ : Pokok pinjaman (*Principal*)
- $r$ : Suku bunga bulanan ($\text{Suku Bunga Tahunan} \div 100 \div 12$)
- $n$ : Total jumlah pembayaran dalam bulan ($\text{Periode Tahun} \times 12$)

---

## Prasyarat

- **Java Development Kit (JDK)** versi 8 atau lebih baru.
- IDE seperti **IntelliJ IDEA**, **VS Code**, atau terminal/CMD.

---

## Cara Menjalankan

1. **Clone repository** ini atau simpan file `Main.java` di dalam struktur package `com/syannadhan/`.
2. **Compile program** melalui terminal:
   ```bash
   javac com/syannadhan/Main.java
