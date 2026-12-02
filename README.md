# Jelajah Cilik — Remotion Shorts Generator

Proyek **Remotion** (`1080×1920`, `30 fps`) untuk membuat video edukasi anak vertikal bergaya **Modern Motion Graphics** dengan voice-over **Gemini TTS** (`google-genai`) dan subtitle karaoke otomatis menggunakan **Faster-Whisper** (`word_timestamps=True`).

---

## Prasyarat

- **Node.js** `>= 20.19` (atau `22.13+` / `24+`) & `npm`
- **Python** `3.10+` dengan `venv`
- **Google Chrome** (atau sesuaikan path browser di `remotion.config.ts`)
- **Gemini API Key** dari Google AI Studio

---

## 1. Instalasi & Setup Awal

### A. Dependensi Node.js (Remotion)

```bash
npm install
```

### B. Virtual Environment Python (`venv`)

```bash
python -m venv venv
```

Aktifkan `venv` lalu instal paket Python yang dibutuhkan:

- **Windows (PowerShell):**
  ```powershell
  .\venv\Scripts\Activate.ps1
  pip install "google-genai>=2.25.0" faster-whisper python-dotenv
  ```
- **macOS / Linux:**
  ```bash
  source venv/bin/activate
  pip install "google-genai>=2.25.0" faster-whisper python-dotenv
  ```

### C. Konfigurasi `.env`

Buat file `.env` di root proyek (file ini sudah masuk `.gitignore` dan tidak akan ter-commit):

```env
GEMINI_API_KEY=masukkan_api_key_gemini_anda_di_sini
```

---

## 2. Struktur Proyek

```text
jelajah-cilik/
├── public/
│   └── bgm_ceria.mp3          # Musik latar bersama (volume 0.12, loop)
├── src/
│   ├── index.ts               # Entry point Remotion
│   └── Root.tsx               # Registrasi <Composition /> episode
├── remotion.config.ts         # Konfigurasi Remotion (Rspack, format, browser)
├── package.json
├── skill.md                   # Panduan/skill penulisan konten edukasi anak
└── README.md
```

> Folder `node_modules/`, `venv/`, `out/`, dan file `.env` otomatis diabaikan oleh `.gitignore`.

---

## 3. Panduan Membuat Episode Baru

### Langkah 1: Buat Audio Voice-Over & Transkrip Kata

1. Buat skrip generator Python (misalnya `generate_topik.py`) yang memanggil model TTS Gemini (`gemini-2.5-flash-preview-tts`, voice `Leda` atau `Puck`).
2. Simpan output audio ke `public/vo_<topik>.wav` dalam format **WAV PCM 24000 Hz, mono (1 channel), 16-bit**.
3. Transkripsikan `public/vo_<topik>.wav` menggunakan `faster-whisper` (`word_timestamps=True`, `compute_type="int8"`) ke `public/transcript_<topik>.json`.
4. Jalankan menggunakan Python dari `venv`:
   ```bash
   ./venv/Scripts/python.exe generate_<topik>.py
   ```

### Langkah 2: Buat Komponen Video (`src/<Topik>Video.tsx`)

- Baca audio `staticFile("vo_<topik>.wav")` dan BGM `staticFile("bgm_ceria.mp3")` (`volume={0.12}`, `loop`).
- Gunakan timestamp kata dari `transcript_<topik>.json` untuk memicu pergantian scene secara dinamis (jangan hardcode durasi scene).
- Gunakan animasi `spring()` dan `interpolate()` dari Remotion dengan format `1080×1920`, `30 fps`.
- Tambahkan komponen subtitle karaoke di area aman bawah-tengah (`bottom: 350`).

### Langkah 3: Daftarkan di `src/Root.tsx`

Daftarkan `<Composition />` dengan `calculateMetadata` yang membaca durasi aktual dari header WAV ditambah jeda penutup `1.5` detik:

```tsx
durationInFrames: Math.ceil((wavDurationSec + 1.5) * 30)
```

---

## 4. Perintah Utama

| Perintah | Fungsi |
| --- | --- |
| `npm run dev` | Membuka Remotion Studio untuk preview interaktif |
| `npm run lint` | Menjalankan ESLint dan pengecekan tipe TypeScript (`eslint src && tsc`) |
| `npx remotion still <IdKomposisi> out/preview.png --frame=100` | Render 1 frame (still image) untuk cek tata letak |
| `npx remotion render <IdKomposisi> out/<NamaVideo>.mp4` | Render video final MP4 ke folder `out/` |
| `npm run build` | Build bundle Remotion |

---

## 5. Catatan Sebelum Push ke GitHub

- Pastikan `.env`, `venv/`, `node_modules/`, dan `out/` tidak ikut di-commit (`git status`).
- Jika menjalankan proyek di mesin selain Windows atau tanpa Chrome di path default, sesuaikan `Config.setBrowserExecutable(...)` di `remotion.config.ts`.
