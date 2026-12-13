# Deploy Lintrix ke Vercel

## Struktur penting
- `app.py`: entry point Flask yang dikenali Vercel.
- `backend/`: API dan mesin perhitungan.
- `frontend/`: HTML aplikasi.
- `public/static/`: CSS, JavaScript, dan gambar yang disajikan CDN Vercel.
- `requirements.txt`: dependency Python.

## Langkah deploy
1. Unggah seluruh isi folder ini ke root repository GitHub (jangan unggah folder pembungkus `lintrix_vercel_ready`).
2. Pastikan Root Directory Vercel menunjuk ke root repository.
3. Framework Preset: Other atau biarkan deteksi otomatis Flask.
4. Build Command dan Output Directory: kosongkan / gunakan default otomatis.
5. Deploy ulang.

## Catatan database
Di Vercel, SQLite diarahkan ke `/tmp/lintrix_history.db` agar endpoint riwayat tidak gagal karena filesystem deployment tidak dapat ditulis. `/tmp` bersifat sementara dan tidak menjamin riwayat permanen lintas deployment atau instance. Untuk arsip permanen, gunakan database eksternal seperti PostgreSQL/Supabase.

## Pengujian lokal
Dari root project:
`pip install -r requirements.txt`
`python -m backend.app`

Buka `http://127.0.0.1:5000`.
