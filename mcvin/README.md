# McVin — Runtime Intercept Engine (prototipe front end)

Prototipe antarmuka lapisan keamanan CLI untuk AI agent: context-aware runtime intercept,
dynamic risk thresholding, skor risiko Bayesian, dan human-in-the-loop.

> **Status:** hanya front end. Login, API key, skor risiko, dan perintah `mcvin` adalah simulasi.
> Jangan dipakai sebagai autentikasi atau pengaman sungguhan.

## Menjalankan

Buka `index.html` di browser, atau jalankan server lokal:

```bash
python3 -m http.server 8000
```

Lalu buka http://localhost:8000. Internet diperlukan untuk memuat Google Fonts.

## Struktur

| File | Isi |
| --- | --- |
| `index.html` | Landing, Login, dan Console |
| `style.css` | Tata letak, warna, animasi |
| `script.js` | Navigasi, terminal, threshold, sandbox, wordmark |
| `*.png` | Logo Google, TikTok, Instagram |

HTML, CSS, dan JavaScript murni, tanpa framework dan tanpa proses build.

## Catatan

- Ganti `get.example.com` dan tautan media sosial dengan alamat asli.
- Logo Google, TikTok, dan Instagram adalah merek milik pemiliknya masing-masing;
  ikuti panduan brand resmi mereka.
