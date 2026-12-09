[README.md](https://github.com/user-attachments/files/36077873/README.md)
## Anggota Kelompok

| No |       Nama Lengkap         |     NIM    |

| 1  | Nisrina Aslim              | 25.11.6342 |

| 2  | Niswa Novelda              | 25.11.6389 |

| 3  | tarsisia Theoddora Milly   | 25.11.6381 |

# Chatbot Jastip Konser & War Tiket

Aplikasi chatbot berbasis **Web (HTML, CSS, JavaScript)** dan **PHP (REST API + JSON)** untuk membantu calon pembeli mendapatkan informasi seputar layanan jasa titip (*jastip*) war tiket konser dan *official merchandise* berdasarkan basis pengetahuan `data.json`.

## Fitur Utama

- **Informasi Jastip Konser & War Tiket:** Menyediakan informasi jadwal *open slot*, rincian *fee* jasa war, cara pemesanan, syarat data diri, garansi *refund* 100%, serta tombol pertanyaan cepat (*quick replies*) di halaman awal.
- **Berbasis JSON (`data.json`):** Pencocokan pertanyaan menggunakan normalisasi teks (huruf kecil, hapus spasi dan tanda baca `. , ? !`) serta algoritma kemiripan string (`similar_text`) dengan variasi jawaban acak agar respons tidak monoton.
- **Terhubung ke Backend PHP (`index.php`):** Antarmuka web (`chat.html`) berkomunikasi langsung dengan REST API PHP menggunakan JavaScript `fetch()` dan validasi API Key.
- **Antarmuka Web Minimalis:** Tampilan responsif bernuansa navy dengan *chat bubble* interaktif dan tombol topik cepat.

## Struktur Proyek

| File | Peran |
|---|---|
| `index.php` | Endpoint API PHP (`GET index.php?key=...&input=...`) yang memvalidasi request dan mengembalikan respons JSON |
| `funcs.php` | Logika pencocokan teks (`load_data`, `normalize`, `get_response`) menggunakan `similar_text()` |
| `data.json` | Basis pengetahuan percakapan seputar jastip konser dan war tiket dalam format JSON |
| `chat.html` | Antarmuka web (*frontend*) chatbot berbasis HTML, CSS, dan JavaScript |
| `test.php` | Klien uji berbasis terminal (CLI) untuk mencoba `data.json` lewat terminal |
| `README.md` | Dokumentasi proyek dan panduan penggunaan |

## Topik Percakapan di `data.json`

Beberapa pertanyaan dan sapaan yang tersedia untuk dicek melalui chatbot:
- `halo` / `hai`
- `konser apa aja yang buka`
- `berapa fee jastip`
- `cara order`
- `data apa yang dibutuhkan`
- `sistem pembayaran`
- `kalau gagal war gimana`
- `apakah bisa jastip merch`
- `cara kirim tiketnya gimana`
- `apakah aman dan trusted`
- `terima kasih` / `makasih` / `oke` / `sampai jumpa`

## Spesifikasi Endpoint API PHP (`index.php`)

- **Method:** `GET`
- **Parameter wajib:**
  - `key`: API key server (default: `qna-st407`)
  - `input`: teks pertanyaan dari pengguna

Contoh request:

```text
GET /index.php?key=qna-st407&input=berapa%20fee%20jastip
```

Contoh respons JSON (`200 OK`):

```json
{
  "timestamp": "2026-12-09 12:00:00",
  "message": "OK",
  "input": "berapa fee jastip",
  "response": "Fee jastip war tiket mulai dari Rp100.000 (CAT/Festival) sampai Rp250.000 (VIP/Soundcheck) per tiket ya kak."
}
```

Kode status respons lainnya: `400` (parameter kurang), `401` (API key salah), `405` (method bukan GET), `500` (`data.json` gagal dimuat).

## Cara Menjalankan

### 1. Menjalankan Server PHP (Backend)

- Salin folder proyek ke `C:\xampp\htdocs\abot` lalu aktifkan **Apache** melalui **XAMPP Control Panel** (atau gunakan Laragon di `C:\laragon\www\abot`).
- Alternatif menggunakan PHP built-in server dari folder root proyek:
  ```bash
  php -S localhost:8000
  ```
- Untuk uji coba cepat lewat terminal (CLI):
  ```bash
  php test.php
  ```

### 2. Menjalankan Antarmuka Web (`chat.html`)

Pastikan layanan **Apache** sudah aktif, lalu buka browser dan akses alamat:

```text
http://localhost/abot/chat.html
```
