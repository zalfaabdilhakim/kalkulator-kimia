# Kalkulator Larutan Kimia

Aplikasi web satu halaman untuk menghitung **pengenceran larutan** (M₁V₁ = M₂V₂) dan **normalitas**. Tampilannya bergaya game pixel dengan tema gelap, ungu, dan hijau neon. Hasil muncul otomatis saat kamu mengetik.

## Fitur

### Tab Pengenceran
- Cari salah satu dari M₁, V₁, M₂, atau V₂. Isi tiga variabel lainnya.
- Satuan molaritas: M atau mM. Satuan volume: mL, L, atau µL.
- Menampilkan langkah perhitungan, faktor pengenceran, dan perkiraan volume pelarut yang ditambahkan.
- Bilah komposisi menunjukkan perbandingan stok dan pelarut di larutan akhir.
- Memberi peringatan jika data bukan pengenceran (M₂ > M₁ atau V₂ < V₁).

### Tab Normalitas
- **MASSA→N**: hitung normalitas dari massa zat, Mr, valensi (z), dan volume. Hasil juga memuat molaritas, mol, dan gram ekuivalen (grek).
- **M→N**: N = M × z.
- **N→M**: M = N / z.
- Pilihan senyawa opsional (HCl, HNO₃, CH₃COOH, H₂SO₄, H₃PO₄, NaOH, KOH, Ca(OH)₂, Na₂CO₃) yang mengisi Mr dan z otomatis. Nilainya tetap bisa diubah manual.
- Satuan massa: g, mg, kg. Satuan volume: mL, L. Satuan N: N atau mN.

### Umum
- Tombol **CONTOH** mengisi data contoh, tombol **RESET** mengosongkan semua isian di tab tersebut.
- Input desimal boleh memakai titik atau koma.
- Validasi: nilai harus positif, dan z harus bilangan bulat ≥ 1.

## Rumus

| Perhitungan | Rumus |
|---|---|
| Pengenceran | M₁ × V₁ = M₂ × V₂ |
| Normalitas dari molaritas | N = M × z |
| Normalitas dari massa | N = (g × z) / (Mr × V), dengan V dalam liter |

## Contoh

- Mengencerkan HCl 12 M menjadi 1 M sebanyak 100 mL: V₁ ≈ 8,333 mL.
- 4,9 g H₂SO₄ dilarutkan hingga 500 mL (Mr 98,08; z = 2): N ≈ 0,1998 N, setara ≈ 0,0999 M.

## Cara Menjalankan

Tidak perlu instalasi. Unduh repositori ini lalu buka `index.html` di browser.

## Catatan

- z adalah jumlah ekuivalen per mol: jumlah H⁺ atau OH⁻ untuk reaksi asam-basa, dan jumlah elektron untuk reaksi redoks. Nilai preset hanya berlaku untuk asam-basa, jadi isi z manual untuk reaksi redoks.
- Preset Na₂CO₃ (z = 2) mengasumsikan reaksi penuh dengan asam kuat.
- Untuk pengenceran normalitas (N₁V₁ = N₂V₂), pakai tab Pengenceran dan isi nilai N pada kolom M.
- Font Press Start 2P dan VT323 dimuat dari Google Fonts, jadi perlu internet saat pertama dibuka. Tanpa internet, tampilan memakai font monospace biasa.

## Teknologi

HTML, CSS, dan JavaScript dalam satu file (`index.html`), tanpa framework dan tanpa dependensi.
