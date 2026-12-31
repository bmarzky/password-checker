# Password Strength Checker

Halaman web untuk menilai kekuatan password saat diketik dan memeriksa apakah password itu pernah bocor. Password tidak pernah dikirim keluar dari browser.

## Fitur

- Penilaian Weak, Medium, atau Strong berdasarkan panjang dan jenis karakter
- Perkiraan entropi dalam bit
- Peringatan bila huruf besar, huruf kecil, angka, atau simbol belum ada
- Pemeriksaan kebocoran lewat API Pwned Passwords dari Have I Been Pwned

## Cara kerja

### Penilaian

| Kriteria | Nilai |
|---|---|
| Panjang 12 karakter atau lebih | 30 |
| Panjang 8 sampai 11 karakter | 20 |
| Panjang kurang dari 8 karakter | 5 |
| Setiap jenis karakter (huruf besar, huruf kecil, angka, simbol) | 10 |

Nilai di bawah 30 berarti Weak, di bawah 60 berarti Medium, dan selebihnya Strong. Entropi dihitung dengan rumus `panjang × log2(jumlah kemungkinan karakter)`.

### Pemeriksaan kebocoran

1. Password di-hash dengan SHA-1 di browser.
2. Hanya lima karakter pertama hash yang dikirim ke API (k-anonymity).
3. API mengembalikan semua akhiran hash yang cocok beserta jumlah kebocorannya.
4. Pencocokan dilakukan di browser.

## Menjalankan

```bash
git clone https://github.com/bmarzky/password-checker.git
cd password-checker
python -m http.server 8000
```

Buka `http://localhost:8000`. Pemeriksaan kebocoran memerlukan koneksi internet.

## Struktur proyek

| File | Isi |
|---|---|
| `index.html` | Halaman utama |
| `script.js` | Penilaian, entropi, dan pemeriksaan kebocoran |
| `style.css` | Tampilan |
| `index.php` | Salinan halaman utama untuk server PHP |

## Teknologi

HTML, CSS, JavaScript, dan Web Crypto API.
