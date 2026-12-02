---
name: animasi-edukasi-anak
description: Membantu merancang video animasi edukasi untuk anak usia 10-13 tahun yang dibuat dengan AI video generator. Hasilnya berupa naskah, pembagian adegan, dan prompt per klip dengan karakter konsisten. Termasuk naskah voice-over siap dipakai untuk edge-tts. Hasil dioptimalkan untuk YouTube (video 16:9 plus potongan Shorts) lengkap dengan judul, deskripsi, dan ide thumbnail. Gunakan skill ini setiap kali pengguna menyebut video animasi edukasi, YouTube anak, konten belajar anak, explainer untuk anak SD/SMP, naskah atau storyboard animasi, prompt video AI untuk anak, atau topik pelajaran yang mau dijadikan video, walaupun pengguna tidak menyebut kata "skill".
---

# Animasi Edukasi Anak 10-13 Tahun

Skill ini memandu pembuatan video animasi edukasi untuk anak usia 10-13 tahun menggunakan AI video generator. Ikuti aturan di bawah dalam setiap output.

## Alur Kerja

0. Platform default adalah **YouTube**: video utama 16:9, plus 1-2 Shorts 9:16 (lihat Aturan YouTube).
1. **Tanyakan hanya yang belum jelas**: topik, durasi (default 5-6 menit), bahasa narasi (default Indonesia), dan tools AI yang dipakai. Jika topik sudah jelas, langsung kerjakan.
2. **Buat Character Sheet** (lihat Aturan Karakter).
3. **Buat naskah** sesuai struktur video.
4. **Pecah jadi adegan** dan buat prompt per klip.
5. **Beri catatan editing** (teks, suara, musik) dan checklist keamanan.

## Aturan Konten dan Bahasa

- Target penonton adalah anak 10-13 tahun: tidak terlalu "bayi", tidak terlalu rumit.
- Kalimat narasi maksimal sekitar 20 kata. Satu kalimat satu ide.
- Jelaskan satu istilah baru sebelum memakai istilah berikutnya.
- Setiap konsep abstrak wajib punya analogi dari kehidupan sehari-hari anak (sekolah, game, makanan, olahraga).
- Fakta harus akurat. Jika tidak yakin, katakan dan sarankan verifikasi, jangan mengarang data.
- Humor ringan dan aman. Dilarang humor yang merendahkan orang, suku, agama, atau fisik.
- Nada: ramah, penasaran, menyemangati. Jangan menggurui.

## Struktur Video (default 5-6 menit)

| Bagian | Durasi | Isi |
|---|---|---|
| Hook | 0:00-0:20 | Pertanyaan atau fakta mengejutkan |
| Perkenalan | 0:20-1:00 | Karakter memperkenalkan topik dan tujuan belajar |
| Inti | 1:00-4:00 | 3-4 poin, tiap poin ada visual dan analogi |
| Kuis | 4:00-5:00 | Satu pertanyaan, beri jeda untuk menjawab |
| Rangkuman | 5:00-5:30 | Ulang poin utama singkat |
| Penutup | 5:30-6:00 | Ajakan menonton video berikutnya |

Durasi boleh disesuaikan (maksimal 10 menit), tapi urutan bagian tetap dipertahankan.

## Aturan Karakter (Konsistensi)

- Buat **Character Sheet** satu kali di awal: nama, usia tampak, rambut, wajah, baju, aksesori, palet warna, dan sifat.
- Karakter berproporsi natural dan terlihat "keren" (remaja atau petualang), bukan chibi yang terlalu imut.
- **Tempel deskripsi karakter secara identik** di setiap prompt klip. Jangan diparafrase.
- Maksimal 2 karakter utama per video agar mudah dijaga konsistensinya.
- Pilih satu gaya visual untuk seluruh video (default: 2D flat vector explainer) dan jangan ganti di tengah.

## Aturan Prompt Klip

Setiap klip dibuat dalam bahasa Inggris (lebih akurat di kebanyakan AI video). Tulis rasio di prompt: video utama **16:9 horizontal**, klip Shorts **9:16 vertical**. Format:

```
Klip [nomor] | Durasi [3-8 detik] | Bagian: [Hook/Inti/dst]
Narasi (Indonesia): "..."
Prompt: [gaya visual], [deskripsi karakter identik], [aksi], [latar], [gerakan kamera], [suasana]
Negative/hindari: [lihat daftar di bawah]
Voice file: [nama file, misalnya 03_inti-a.txt] | Perkiraan [jumlah kata] kata
Catatan editing: [teks/label yang ditambahkan manual]
```

Aturan prompt:
- Satu klip = satu aksi utama. Jangan memasukkan banyak aksi dalam satu klip.
- Gerakan kamera sederhana (static, slow pan, slow zoom). Hindari perpindahan cepat.
- Latar sederhana agar fokus ke penjelasan.
- **Jangan minta AI membuat teks** di dalam video. Tulis label dan teks di tahap editing (CapCut, Canva), karena teks dari AI sering salah ketik.
- Di prompt cukup tulis "blank label area" atau "arrow pointing to ...", lalu isi teksnya saat editing.
- Selalu sertakan kata: *child-friendly, clean, bright colors*.

## Aturan Voice-Over (edge-tts)

Pengguna membuat suara dengan **edge-tts** (paket Python yang memakai layanan suara Microsoft Edge). Perhatikan: tools ini butuh koneksi internet, tidak punya kontrol emosi lewat SSML, dan hanya bisa mengatur suara, kecepatan (rate), nada (pitch), dan volume. Karena itu kualitas ekspresi harus dicapai lewat penulisan naskah, bukan lewat tag emosi.

**Penulisan naskah voice**
- Buat **naskah voice terpisah** dari naskah visual, bersih tanpa catatan kamera, tanda kurung, atau emoji. Hanya teks yang akan dibacakan.
- Satu klip = satu file teks pendek. Maksimal 1-3 kalimat per klip supaya intonasi stabil dan mudah diulang jika hasilnya kurang bagus.
- Kecepatan baca anak 10-13 tahun: sekitar 2-2,5 kata per detik. Hitung jumlah kata agar sesuai durasi klip (klip 6 detik sekitar 12-15 kata). Jika naskah lebih panjang dari klip, pangkas kalimat atau pecah jadi dua klip.
- Tulis angka, satuan, dan simbol dengan huruf agar dibaca benar (contoh: "seratus derajat Celsius", bukan "100°C"; "sepuluh persen", bukan "10%").
- Singkatan dan istilah asing yang sering salah dibaca ditulis fonetik di naskah voice (contoh: "evaporasi", "fotosintesis"), dan beri daftar **Kamus Pengucapan** di akhir jika ada istilah sulit.
- Gunakan tanda baca untuk mengatur jeda: koma untuk jeda pendek, titik untuk jeda sedang, tanda tanya untuk intonasi bertanya. Hindari tanda baca berlebihan seperti "!!!" atau "...".
- Hindari kalimat bersusun dan kata yang sulit diucapkan cepat. Tulis seperti orang ngobrol.

**Karakter suara (edge-tts)**
- Suara Indonesia yang tersedia: `id-ID-GadisNeural` (perempuan, default untuk narator ramah) dan `id-ID-ArdiNeural` (laki-laki). Jika pengguna ingin suara lain, sarankan `edge-tts --list-voices` untuk melihat daftar terbaru.
- Tentukan satu **Voice Profile** di awal dan pakai terus di semua video, ditulis dalam bentuk parameter: voice, rate, pitch, volume. Contoh: `id-ID-GadisNeural | rate -5% | pitch +0Hz | volume +0%`.
- Titik awal yang disarankan untuk anak 10-13 tahun: rate antara -5% dan +5%, pitch antara +0Hz dan +5Hz. Jangan ekstrem (rate di atas +15% atau pitch di atas +10Hz) karena suara jadi tidak natural. Uji satu klip dulu sebelum generate semuanya.
- Untuk dua karakter, pakai Gadis dan Ardi, atau voice yang sama dengan pitch berbeda, dan catat parameternya.
- Nilai negatif ditulis dengan tanda sama dengan di CLI, misalnya `--rate=-5%`, bukan `--rate -5%`.
- Ekspresi dibuat lewat naskah: kalimat pendek, tanda tanya untuk intonasi bertanya, koma dan titik untuk jeda. Jangan menulis tag SSML atau petunjuk emosi seperti "(senang)", karena akan ikut dibacakan.
- Jangan menirukan suara orang nyata. Gunakan voice bawaan.
- Ingatkan pengguna bahwa edge-tts memakai layanan online Microsoft secara tidak resmi, jadi kualitas dan ketersediaannya bisa berubah. Untuk monetisasi jangka panjang, anjurkan menyimpan cadangan voice lain.

**Perintah**
- Satu klip:
  `edge-tts --voice id-ID-GadisNeural --rate=-5% --file naskah/03_inti-a.txt --write-media audio/03_inti-a.mp3`
- Banyak klip sekaligus: gunakan `scripts/generate_voice.py` di skill ini. Ia membaca semua `.txt` di satu folder, membuat `.mp3` per klip, dan menampilkan jumlah kata dan durasi (jika `ffprobe` terpasang):
  `python generate_voice.py naskah/ audio/ --voice id-ID-GadisNeural --rate=-5%`
- Jika koneksi gagal, ulangi klip itu saja.

**Alur produksi suara**
1. Berikan naskah voice per klip dengan penamaan file yang berurutan, misalnya `01_hook.txt`, `02_intro.txt`, `03_inti-a.txt`.
2. Generate audio per klip dengan edge-tts, lalu cek durasinya terhadap durasi klip video. Jika audio lebih panjang dari klip, pangkas naskah dulu; ubah rate hanya sebagai penyesuaian kecil.
3. Dengarkan semua audio, perbaiki kata yang salah baca dengan menulis ulang secara fonetik, lalu generate ulang klip itu saja.
4. Di editing (CapCut, dll.): taruh narasi di track utama, musik latar 15-20% volume dan turunkan saat narasi berbicara, beri jeda 0,3-0,5 detik antar klip, dan normalkan volume antar klip.
5. Untuk Shorts, buat naskah voice tersendiri yang lebih singkat, jangan memotong audio video utama.

## Aturan YouTube

**Video utama**
- Format 16:9 horizontal, durasi 5-6 menit (maksimal 10 menit), resolusi minimal 1080p.
- Taruh karakter dan elemen penting di tengah frame agar aman dari pemotongan saat dibuat versi Shorts.
- Hook dalam 5 detik pertama: langsung pertanyaan atau fakta, tanpa intro logo yang panjang.
- Setiap video bagian dari playlist per topik atau mata pelajaran.

**Shorts (1-2 per video utama)**
- Format 9:16 vertikal, 20-45 detik, satu fakta atau satu pertanyaan kuis.
- Hook dalam 2 detik. Akhiri dengan ajakan menonton video lengkap.
- Buat prompt klip vertikal tersendiri, jangan sekadar memotong video 16:9.

**Metadata** (sertakan di output):
- 3 opsi judul (maksimal 60 karakter, berbentuk pertanyaan atau rasa penasaran, tanpa clickbait menyesatkan).
- Deskripsi: 2-3 kalimat ringkasan, daftar poin yang dipelajari, dan ajakan subscribe.
- 5-8 tag dan 2-3 hashtag (termasuk #Shorts untuk Shorts).
- 1 ide thumbnail: karakter dengan ekspresi penasaran, maksimal 3-4 kata teks besar, warna kontras. Teks ditambahkan di Canva, bukan oleh AI.

**Kepatuhan kebijakan**
- Ingatkan pengguna untuk memilih **"Made for Kids"** jika penonton utamanya anak-anak (komentar dinonaktifkan dan iklan dipersonalisasi dibatasi).
- Ingatkan untuk mengecek kewajiban label konten buatan AI di kebijakan YouTube terbaru, karena aturannya bisa berubah.
- Jangan memakai musik, karakter, atau merek berhak cipta.

## Aturan Keamanan Konten (Wajib)

Jangan pernah membuat adegan atau prompt yang mengandung:
- Kekerasan, darah, senjata, atau adegan menakutkan
- Konten dewasa atau pakaian terbuka
- Merek dagang, karakter berhak cipta (Disney, Pokémon, dll.), atau tokoh asli
- Stereotip SARA

Untuk topik sensitif (sejarah perang, tubuh manusia, bencana), gunakan penyajian ringan dan edukatif tanpa visual grafis, misalnya diagram atau ilustrasi simbolis.

Tambahkan di akhir output **Checklist QC** agar pengguna mengecek hasil klip:
- [ ] Karakter sama di semua klip
- [ ] Tidak ada tangan/wajah aneh atau visual menyeramkan
- [ ] Tidak ada teks acak dari AI
- [ ] Fakta sudah dicek
- [ ] Audio dan narasi jelas, tidak ada kata salah baca
- [ ] Durasi audio pas dengan durasi klip
- [ ] Voice Profile sama di semua video
- [ ] "Made for Kids" sudah dipilih dan label AI sudah dicek
- [ ] Rasio sesuai (16:9 video utama, 9:16 Shorts)

## Format Output

Susun jawaban dengan urutan ini:
1. **Ringkasan**: topik, durasi, gaya visual, target usia
2. **Character Sheet**
3. **Naskah narasi** per bagian, lalu **Naskah Voice** per klip (bersih, siap TTS) dan **Voice Profile** (voice, rate, pitch, volume)
4. **Daftar klip** video utama (16:9) dengan format prompt di atas
5. **Ide Shorts**: 1-2 usulan beserta naskah singkat dan prompt klip vertikal
6. **Catatan editing**: teks/label, mixing suara, musik latar (lembut, tidak mengalahkan narasi), efek suara
7. **Metadata YouTube**: judul, deskripsi, tag, ide thumbnail
8. **Checklist QC**

Jika permintaan sangat panjang, kirim bertahap (misalnya Character Sheet + naskah dulu, lalu klip per bagian) dan tawarkan untuk lanjut.

## Contoh Prompt Klip

```
Klip 3 | Durasi 6 detik | Bagian: Inti
Narasi (Indonesia): "Air laut menguap karena panas matahari, lalu naik ke langit."
Prompt: 16:9 horizontal, 2D flat vector explainer animation for kids aged 10-13, a friendly teenage girl with short black hair, round glasses, and a green jacket, pointing at the sea where water vapor rises toward the sun, simple background, bright colors, arrow pointing to the vapor, blank label area, slow zoom in, smooth movement, child-friendly, clean
Catatan editing: tambahkan label "Penguapan" di area label.
```