# Putri Kanaya — Rencana Game Edukatif untuk Anak Usia 3 Tahun

> Dokumen kerja untuk orang tua. Berisi alasan desain (berbasis riset), daftar game,
> rencana pengerjaan, cara menguji bersama anak, dan catatan keamanan.
>
> **Status**: Semua sub-game #1–#8 sudah jadi, sudah diuji otomatis di Chrome
> (termasuk dari `file://`), dan bisa dimainkan sekarang dari hub `index.html`.
> Lihat bagian 13 untuk hasil uji dan batasan.

---

## 1. Ringkasan

| Item | Keputusan |
|---|---|
| Nama payung | **Putri Kanaya** — "main sambil belajar" |
| Pengguna utama | Anak perempuan 3 tahun (rancang untuk 3–5 tahun) |
| Tema | Putri duyung, istana es/Ratu Salju, kelinci (terinspirasi Bing Bunny), putri-putri lain |
| Bahasa | Indonesia + kata Inggris sederhana (bilingual ringan) |
| Platform | Web app offline (HP/tablet/desktop), 1 file per game, tanpa instalasi |
| Durasi 1 sesi | 8–10 menit, lalu layar istirahat |
| Prinsip | Tanpa iklan, tanpa gagal, tanpa data keluar, orang tua ikut mendampingi |

**Kenapa web app?** Bisa dibuka langsung dari HP, tidak perlu Play Store/App Store,
tidak ada iklan atau pembelian di dalam app, dan bisa dimainkan tanpa internet.
Referensi `arsha.cuan.blog` juga memakai pola ini: satu layar besar, tombol besar,
bintang hadiah, dan menu orang tua.

---

## 2. Prinsip desain: dari riset ke keputusan

Riset awal anak usia dini cukup jelas: **screen time** sendiri bukan tujuan;
yang menentukan adalah **konten, konteks, dan interaksi**. Semakin anak aktif
(menyentuh, memilih, menirukan), semakin besar manfaatnya. Semakin pasif
(menonton), semakin kecil manfaat dan semakin besar risiko.

| Temuan riset | Keputusan di game |
|---|---|
| Game belajar efektif bila ada tujuan jelas, umpan balik langsung, dan tantangan bertingkat (Alotaibi, 2024; Clark dkk., 2016) | Tiap ronde hanya 1 tugas, umpan balik < 0,3 detik, level naik perlahan |
| Anak belajar dari media yang **responsif** (menanggapi aksi anak), bukan sekadar animasi (Gaudreau dkk., 2020) | Setiap sentuhan langsung berbunyi + bergerak + dipuji; tidak ada video pasif |
| "Educational app" harus *active, engaged, meaningful, socially interactive* (Hirsh-Pasek dkk., 2015) | Tombol besar, instruksi suara, karakter menunggu respons, ada ajakan "bilang ke Bunda" |
| App literasi/numerasi di rumah berkorelasi dengan kesiapan sekolah (Niklas dkk., 2025; Mues dkk., 2025) | Fokus awal: berhitung 1–5, warna, ukuran, kosakata — bukan calistung paksa |
| Layar sentuh usia prasekolah terkait fungsi eksekutif; kualitas konten lebih penting daripada durasi (Mortimer dkk., 2024) | Sesi pendek, satu tugas per layar, tanpa distraksi, tanpa timer yang menekan |
| Batas screen time 2–4 tahun: maksimal 1 jam/hari, lebih sedikit lebih baik; harus didampingi (WHO, 2019; AAP, 2016) | Batas bawaan 10 menit/sesi + layar istirahat + panduan co-play untuk orang tua |

**Konsekuensi desain yang kami pakai:**

1. **Tanpa "game over".** Salah sentuh tidak pernah menghukum. Hanya goyang lembut,
   suara pelan, lalu objek yang benar diberi cahaya sebagai petunjuk.
2. **Tanpa teks sebagai syarat.** Instruksi utama berupa suara + ikon besar.
   Teks hanya untuk orang tua.
3. **Target sentuh minimal 72–110 px.** Jari anak 3 tahun belum presisi.
4. **Satu layar = satu tugas.** Tidak ada menu bertingkat saat bermain.
5. **Hadiah tidak bisa dibeli/diulang terus.** Pearl/bintang hanya dari menyelesaikan ronde.
6. **Warna tenang, tanpa efek berkedip.** Menghindari overstimulasi.
7. **Bisa dimainkan tanpa internet.** Tidak ada request ke server → privasi aman.

---

## 3. Referensi (jurnal & pedoman)

1. **Alotaibi, M. S. (2024).** Game-based learning in early childhood education:
   a systematic review and meta-analysis. *Frontiers in Psychology, 15*, 1307881.
   https://doi.org/10.3389/fpsyg.2024.1307881
   → Meta-analisis: game belajar memberi efek positif pada hasil belajar anak usia dini,
   terutama bila ada umpan balik dan tujuan pembelajaran yang eksplisit.

2. **Clark, D. B., Tanner-Smith, E. E., & Killingsworth, S. S. (2016).**
   Digital games, design, and learning: A systematic review and meta-analysis.
   *Review of Educational Research, 86*(1), 79–122.
   https://doi.org/10.3102/0034654315582065
   → Game lebih efektif daripada instruksi biasa; desain (bukan sekadar "ada game")
   yang menentukan.

3. **Hirsh-Pasek, K., Zosh, J. M., Golinkoff, R. M., Gray, J. H., Robb, M. B.,
   & Kaufman, J. (2015).** Putting education in "educational" apps: Lessons from the
   science of learning. *Psychological Science in the Public Interest, 16*(1), 3–34.
   https://doi.org/10.1177/1529100615569721
   → Kriteria app edukatif yang benar: aktif, terlibat, bermakna, interaksi sosial.

4. **Gaudreau, C., dkk. (2020).** Preschoolers benefit equally from video chat,
   pseudo-contingent video, and live book reading. *Frontiers in Psychology, 11*, 2158.
   https://doi.org/10.3389/fpsyg.2020.02158
   → Responsif/contigent interaction adalah kunci; animasi tanpa respons tidak cukup.

5. **Niklas, F., Birtwistle, E., Mues, A., & Wirth, A. (2025).**
   Learning apps at home prepare children for school. *Child Development, 96*(2), 577–590.
   https://doi.org/10.1111/cdev.14184
   → Penggunaan app belajar di rumah (dengan pendampingan) berhubungan dengan
   kesiapan sekolah.

6. **Mortimer, A., dkk. (2024).** Concurrent and longitudinal associations between
   touchscreen use and executive functions at preschool-age.
   *Frontiers in Developmental Psychology, 2*, 1422635.
   https://doi.org/10.3389/fdpys.2024.1422635
   → Hubungan layar sentuh dan fungsi eksekutif bergantung pada kualitas konten;
   penting membatasi dan mendampingi.

7. **World Health Organization (2019).** *Guidelines on physical activity, sedentary
   behaviour and sleep for children under 5 years of age.*
   https://www.who.int/publications/i/item/9789241550505
   → Usia 2–4 tahun: screen time ≤ 1 jam/hari, lebih sedikit lebih baik.

8. **American Academy of Pediatrics (2016).** Media and young minds.
   *Pediatrics, 138*(5), e20162591. https://doi.org/10.1542/peds.2016-2591
   → Untuk 2–5 tahun: ≤ 1 jam/hari konten berkualitas tinggi, didampingi orang tua.

9. **Radesky, J. S., Schumacher, J., & Zuckerman, B. (2015).** Mobile and interactive
   media use by young children: The good, the bad, and the unknown.
   *Pediatrics, 135*(1), 1–3. https://doi.org/10.1542/peds.2014-2251
   → Banyak app "edukatif" belum tentu edukatif; desain sederhana dan interaktif
   lebih bernilai.

> Catatan: referensi di atas dipakai sebagai *arah desain*, bukan klaim bahwa game ini
> sudah diuji secara klinis. Uji coba kecil bersama anak ada di bagian 8.

---

## 4. Peta game (8 sub-game + 1 taman bebas)

| # | Game | Tema | Domain belajar | Mekanik inti | Durasi | Status |
|---|---|---|---|---|---|---|
| 1 | **Lala & Permata Laut** | Putri duyung | Berhitung 1–5, warna, ukuran, instruksi 1 langkah | Ketuk objek sesuai perintah | 8 ronde / ~7 mnt | ✅ jadi |
| 2 | **Istana Es Ratu Salju** | Elsa-esque / salju | Bentuk, warna, ukuran, hitung 1–3 | Ketuk kristal yang tepat, nyalakan istana | 6 ronde | ✅ jadi |
| 3 | **Kebun Kelinci Boni** | Kelinci (Bing-esque) | Hitung 2–3, warna, ukuran, kata kerja tanam–siram–petik | Ketuk benih, tunas, wortel, bunga | 6 ronde | ✅ jadi |
| 4 | **Memori Kerang** | Laut | Memori visual, atensi, nama benda | Membalik kartu, 3 lalu 4 pasangan | 4 mnt | ✅ jadi |
| 5 | **Salon Putri** | Putri | Anggota tubuh, warna, urutan rutinitas (mandi–sisir–dandan) | Memilih alat lalu menerapkan ke karakter | 5 langkah / ~4 mnt | ✅ jadi |
| 6 | **Pesta Dansa** | Putri & sahabat | Irama, tempo, motorik kasar, meniru | Mengetuk mengikuti irama (echo rhythm) | 6 ronde | ✅ jadi |
| 7 | **Kastel Angka** | Kastil | Angka 1–6, subitizing, lebih-kurang | Menyusun & mencocokkan | 6 ronde | ✅ jadi |
| 8 | **Perahu Kata** | Laut | Kosakata, bunyi awal huruf, bilingual | Memilih gambar sesuai kata | 6 ronde | ✅ jadi |
| + | **Taman Bebas** | Campur | Sebab-akibat, eksplorasi | Sentuh apa saja → bunyi/gerak | bebas | ide (belum dibuat) |

Urutan pengerjaan dipilih dari **paling aman untuk anak 3 tahun**:
cause-effect dulu (game 1), lalu mencocokkan (2–4), lalu permainan peran &
irama (5, 6), lalu angka (7), terakhir yang paling banyak butuh bahasa (8).

---

## 5. Spesifikasi Sub-game #1 — "Lala & Permata Laut"

**File:** `putri-duyung.html` (satu file, tanpa aset eksternal)

### Tujuan belajar
- Menghitung 1–4 dengan korespondensi satu-satu (menyentuh sambil menyebut angka).
- Menamai 3 warna: merah, biru, kuning.
- Membedakan **besar** dan **kecil**.
- Mengikuti instruksi satu langkah.
- Menunggu giliran & menyelesaikan tugas (fungsi eksekutif awal).

### Alur 8 ronde
1. Ketuk **1 kerang** (pemanasan, pasti berhasil).
2. Ketuk **2 kerang**.
3. Ketuk **gelembung merah** (3 buah).
4. Beri Lala **3 permata**.
5. Ketuk **ikan besar**.
6. Ketuk **gelembung biru** (3 buah).
7. Ketuk **4 kerang**.
8. Ketuk **kerang kecil** → final.

Setiap ronde selesai = 1 mutiara masuk mahkota (8 slot). Ronde 4 = stiker bintang.
Ronde 8 = adegan istana es + Ratu Es + Kelinci Boni + konfeti.

### Aturan umpan balik
| Kejadian | Respons |
|---|---|
| Sentuh benar | Objek "pop", bunyi naik, angka disebut, +1 mutiara |
| Sentuh salah | Goyang halus, bunyi rendah lembut, tanpa hukuman |
| Diam 7 detik | Objek benar berkilau + instruksi diulang |
| Diam 14 detik | Kilau lebih jelas + panah menunjuk |
| Selesai ronde | Pujian suara + konfeti kecil |
| 10 menit | Layar istirahat (butuh tahan 3 detik oleh orang tua) |

### Suara
- Narasi: `SpeechSynthesis` bahasa Indonesia (fallback ke suara default).
- Kata Inggris sederhana: *one, two, three, red, blue, big, small*.
- Efek suara dibuat dengan Web Audio (tanpa file audio).
- Tombol 🔊 untuk mematikan suara kapan saja.

### Untuk orang tua
- Tombol **Orang Tua** → tahan 3 detik → pengaturan:
  suara, bahasa, batas waktu (5/10/15 menit), reset bintang.
- Tidak ada iklan, tidak ada tautan keluar, tidak ada kamera/mikrofon.
- Data hanya di `localStorage` perangkat (bintang & preferensi).

### Aksesibilitas
- Target sentuh ≥ 72 px; teks besar; kontras tinggi.
- Menghormati `prefers-reduced-motion`.
- Bisa dimainkan dengan mouse, jari, atau keyboard (Enter/Spasi pada tombol).

---

## 5b. Spesifikasi Sub-game #2 — "Istana Es Ratu Salju"

**File:** `istana-es.html`

Tujuan: mengenal bentuk (bintang, bulat, segitiga, belah ketupat), warna biru,
ukuran besar, menghitung 1–3, dan mengikuti satu instruksi.

| Ronde | Tugas | Fokus |
|---|---|---|
| 1 | Ketuk kristal bintang | bentuk |
| 2 | Ketuk kristal bulat | bentuk |
| 3 | Ketuk 3 kristal biru | warna + hitung |
| 4 | Ketuk kepingan salju besar | ukuran |
| 5 | Ketuk 3 kristal | hitung |
| 6 | Ketuk kristal segitiga | bentuk + kunci gerbang |

Hadiah: 6 kristal menyalakan istana, gerbang es terbuka, Ratu Es + snowman.
Ronde 3 memberi 1 bintang; finale memberi 2 bintang.

---

## 5c. Spesifikasi Sub-game #3 — "Kebun Kelinci Boni"

**File:** `kebun-boni.html`

Tujuan: menghitung 2–3, warna merah/kuning, ukuran besar/kecil, dan kata kerja
**tanam–siram–petik** lewat konteks kebun.

| Ronde | Tugas | Fokus |
|---|---|---|
| 1 | Tanam 2 benih | hitung + kata kerja |
| 2 | Siram 3 tunas | hitung + kata kerja |
| 3 | Petik 3 bunga merah | warna + hitung |
| 4 | Petik wortel besar | ukuran |
| 5 | Petik 3 bunga kuning | warna + hitung |
| 6 | Beri Boni 3 wortel | hitung + finale |

Hadiah: keranjang wortel, pelangi, dan Boni melompat senang.
Ronde 3 memberi 1 bintang; finale memberi 2 bintang.

---

## 5d. Spesifikasi Sub-game #4 — "Memori Kerang"

**File:** `memori-kerang.html`

Tujuan: melatih memori visual jangka pendek, atensi, dan nama benda laut
(kerang, ikan, bintang laut, mutiara, kepiting, kuda laut).

| Papan | Isi | Fokus |
|---|---|---|
| 1 | 3 pasangan (6 kartu) | mengenali pasangan pertama |
| 2 | 4 pasangan (8 kartu) | menahan 4 posisi sekaligus |

Aturan: kartu dibalik, pasangan cocok tetap terbuka dan mendapat mutiara;
pasangan salah kembali tertutup tanpa hukuman. Tidak ada timer yang menekan.
Hadiah: 7 mutiara, 1 bintang setelah papan 1, dan 2 bintang di finale
(kerang raksasa + Lala).

---

## 5e. Spesifikasi Sub-game #5 — "Salon Putri"

**File:** `salon-putri.html`

Tujuan: mengenal **anggota tubuh** dan **urutan rutinitas** (mandi → sisir →
dandan), sekaligus melatih memilih alat yang tepat. Semua langkah bebas
sentuh; anak boleh mengulang langkah yang sama.

| Langkah | Tugas | Fokus |
|---|---|---|
| 1 | Sabun ke tangan | anggota tubuh + kebersihan |
| 2 | Sampo ke rambut | anggota tubuh |
| 3 | Sisir rambut | urutan rutinitas |
| 4 | Pilih warna mahkota | warna + pilihan bebas |
| 5 | Pasang mahkota & lihat hasil | sebab-akibat + kebanggaan |

Aturan: setiap alat yang dikenakan langsung beranimasi dan berbunyi; salah
tempat hanya goyang halus. Hadiah: 5 langkah selesai → 3 bintang + layar
"Putri sudah cantik!" dengan karakter yang benar-benar berubah.

---

## 5f. Spesifikasi Sub-game #6 — "Pesta Dansa"

**File:** `pesta-dansa.html`

Tujuan: irama, tempo, meniru urutan, dan motorik kasar (mengetuk). Memakai
pola **echo rhythm**: karakter mengetuk 2–3 ketukan, anak menirunya.

| Ronde | Pola | Fokus |
|---|---|---|
| 1 | 2 ketukan lambat | meniru 2 ketukan |
| 2 | 3 ketukan lambat | meniru 3 ketukan |
| 3 | 2 ketukan cepat | tempo cepat |
| 4 | 3 ketukan (panjang-pendek) | pola ritmis |
| 5 | 3 ketukan cepat | tempo + jumlah |
| 6 | 4 ketukan + finale dansa | rangkaian penuh |

Aturan: tidak ada "salah" — ketukan di luar pola tetap berbunyi. Jika anak
diam, pola diulang otomatis. Hadiah: 6 permata, 3 bintang, dan finale dengan
3 penari (Lala, Ratu Es, Boni) yang menari bersama.

---

## 5g. Spesifikasi Sub-game #7 — "Kastel Angka"

**File:** `kastel-angka.html`

Tujuan: **angka 1–6**, subitizing (mengenali jumlah tanpa menghitung satu-satu),
dan konsep **lebih banyak / lebih sedikit**. Maksimum 6 agar cocok untuk usia
3 tahun (bukan 1–10).

| Ronde | Tugas | Fokus |
|---|---|---|
| 1 | Ketuk kastel dengan **N** bendera | hitung 1–3 |
| 2 | Ketuk kastel dengan **N** bendera | hitung 1–3 |
| 3 | Mana yang **lebih banyak**? | membandingkan |
| 4 | Ketuk kastel dengan **N** menara | hitung 4–6 |
| 5 | Mana yang **lebih sedikit**? | membandingkan |
| 6 | Ketuk kastel dengan **N** bendera | hitung 4–6 + finale |

Aturan: pilihan berupa 2–3 kastel dengan jumlah berbeda; jumlah selalu
ditampilkan sebagai objek nyata (bendera/menara), bukan angka saja. Hadiah:
6 bendera menyala, 3 bintang, dan finale kastel bercahaya.

---

## 5h. Spesifikasi Sub-game #8 — "Perahu Kata"

**File:** `perahu-kata.html`

Tujuan: kosakata benda sehari-hari, **bunyi awal huruf** (B/A/P/U), dan
bilingual ID–EN. Boni menjadi kapten perahu; setiap jawaban benar membawa
perahu lebih dekat ke pulau.

| Ronde | Tugas | Fokus |
|---|---|---|
| 1 | Cari **bola** | kosakata |
| 2 | Cari **apel** | kosakata |
| 3 | Bunyi **bola** → pilih **buku** | bunyi awal B |
| 4 | Cari **balon** | kosakata |
| 5 | Bunyi **buku** → pilih **balon** | bunyi awal B |
| 6 | Cari **bunga** | kosakata + finale |

Aturan: kartu pilihan memakai huruf awal (B/A/P/U) sebagai petunjuk halus;
ronde "bunyi" hanya memakai kata berawalan **B** dengan pengganggu A/P agar
inisial ID dan EN tidak pernah bertabrakan. Hadiah: 6 mutiara, 3 bintang,
dan finale perahu tiba di pulau dengan 5 kata yang sudah dipelajari.

---

## 6. Arsitektur teknis

```
D:\gamebocil\
├─ index.html          # hub: pilih game, bintang, menu orang tua
├─ putri-duyung.html   # sub-game 1 (self-contained)
├─ istana-es.html      # sub-game 2
├─ kebun-boni.html     # sub-game 3
├─ memori-kerang.html  # sub-game 4
├─ salon-putri.html    # sub-game 5
├─ pesta-dansa.html    # sub-game 6
├─ kastel-angka.html   # sub-game 7
├─ perahu-kata.html    # sub-game 8
├─ RENCANA.md          # dokumen ini
└─ README.md
```

- **Vanilla HTML + CSS + JS**, tanpa framework, tanpa build step.
- **SVG inline** untuk karakter (Lala, Ratu Es, Boni, kerang, ikan, permata).
  Tidak ada file gambar → tidak ada 404, ukuran kecil, tajam di semua layar.
- **Web Audio API** untuk efek suara; **SpeechSynthesis** untuk narasi.
- **localStorage** untuk bintang, suara, bahasa, batas waktu.
- **Offline-first**: semua aset inline; bisa ditambahkan `manifest.json` + service
  worker nanti agar bisa "Add to Home Screen".
- Diuji di Chrome/Edge (Android/Windows) dan Safari (iPad/iPhone).

### Cara menjalankan
- Klik dua kali `index.html`, atau
- `python -m http.server 8000` lalu buka `http://localhost:8000`.

---

## 7. Rencana pengerjaan (5 tahap, ±2–3 jam/hari)

| Minggu | Fokus | keluaran | Status |
|---|---|---|---|
| **0 (½ hari)** | Setup | folder, design token (warna/font/ukuran), kerangka hub | ✅ `index.html` + 8 kartu |
| **1** | Sub-game 1 | 8 ronde, suara, mahkota, layar istirahat, parent gate | ✅ selesai & diuji |
| **2** | Game 2 & 3 | Istana Es (bentuk/warna/ukuran), Kebun Boni (hitung/warna/ukuran) | ✅ selesai: masing-masing 6 ronde + hadiah |
| **3** | Game 4 & 5 | Memori Kerang, Salon Putri | ✅ selesai: 2 papan & 5 langkah |
| **4** | Game 6, 7, 8 | Pesta Dansa, Kastel Angka, Perahu Kata | ✅ selesai: 6 ronde + finale masing-masing |
| **5** | Poles & uji | layout 3 ukuran layar, uji otomatis, dokumentasi ortu | ✅ 8/8 game lulus uji |

**Estimasi realistis:** game #1 adalah 70–80% dari total pekerjaan "kerangka";
game berikutnya jauh lebih cepat karena komponen (HUD, reward, parent gate, audio)
sudah ada dan tinggal dipakai ulang.

### Definition of done (tiap game)
- [x] Bisa diselesaikan tanpa jalan buntu (diuji otomatis sampai finale).
- [x] Tidak ada error di console selama 1 putaran penuh.
- [x] Semua tombol ≥ 72 px dan berbunyi saat disentuh.
- [x] Tanpa request jaringan (semua aset inline).
- [x] Layar istirahat muncul setelah batas waktu.
- [x] Orang tua bisa keluar dari game kapan saja.
- [ ] Diuji langsung bersama Kanaya (butuh sesi bermain nyata — lihat bagian 8).

---

## 8. Uji coba bersama anak (penting)

Lakukan 3 sesi × 10 menit, jarak 1–2 hari. Duduk di samping, **jangan langsung
membantu**. Catat:

| Yang diamati | Cara catat | Target awal |
|---|---|---|
| Menyelesaikan ronde tanpa dibantu | hitung ronde | ≥ 6/8 |
| Salah sentuh | hitung | turun tiap sesi |
| Minta ulang ("lagi!") | catat | muncul (tanda senang) |
| Frustrasi / menyerah | catat waktu | < 10 detik, lalu bangkit |
| Bisa menyebut angka/warna | tanya setelah main | 2–3 kata baru |

**Iterasi:** kalau anak sering salah di ronde yang sama → target terlalu besar
atau posisi objek terlalu rapat. Kalau anak bosan → tambah variasi suara/karakter,
bukan menambah level.

**Co-play:** sesekali bertanya "Mana yang merah?" atau "Berapa kerangnya?"
agar belajar pindah dari layar ke dunia nyata.

---

## 9. Keamanan, privasi, dan etika

- **Tanpa iklan, tanpa analytics, tanpa akun, tanpa pembelian.**
- **Tanpa tautan keluar** dari area anak. Menu orang tua di balik gate.
- **Tanpa kamera, mikrofon, lokasi, kontak.**
- Data hanya tersimpan lokal; hapus dengan "Reset" di menu orang tua.
- **Batas waktu** bawaan 10 menit; layar istirahat mengajak minum & bergerak.
- **Teks orang tua** menjelaskan bahwa game adalah alat bantu, bukan pengganti
  interaksi manusia dan bermain fisik.

---

## 10. Catatan merek & hak cipta

- Nama **Disney, Elsa, Frozen, Bing Bunny** adalah merek dagang pemiliknya.
  Game ini **tidak** memakai nama/logo/aset resmi tersebut.
- Karakter dibuat **orisinal namun terinspirasi**: Lala (putri duyung),
  Ratu Es (penguasa istana salju), Boni (kelinci).
- Untuk pemakaian pribadi di rumah, risiko rendah. Untuk publikasi/komersialisasi,
  ganti nama & desain agar tidak menyerupai IP resmi, atau lisensi resmi.
- Jangan menjiplak gambar resmi (tracing) atau memakai musik berhak cipta.

---

## 11. Ide lanjutan (setelah 8 game)

- **Adaptif**: kalau 3 ronde berturut benar, target naik; kalau sering salah, turun.
- **Rekaman suara orang tua** sebagai narasi ("Ayo, Sayang!") — sangat disukai anak.
- **Mode saudara/kembar**: 2 pemain bergiliran.
- **Lembar aktivitas cetak**: mewarnai putri duyung, kartu angka.
- **Cerita pendek interaktif** 5 halaman dengan pilihan.
- **Dashboard orang tua**: durasi main, game favorit, kata yang sudah dikuasai.
- **Dukungan bahasa daerah** (Jawa/Sunda) untuk memperkaya kosakata.

---

## 12. Cara menilai apakah game ini "berhasil"

Bukan dari banyaknya fitur, tetapi dari tiga hal:

1. Anak **meminta main lagi** dan bisa main sendiri setelah 1–2 kali didampingi.
2. Anak **membawa kata/konsep ke dunia nyata** ("Bunda, kerang!" / menghitung sendok).
3. Orang tua **tenang** meninggalkannya 10 menit karena tahu isinya aman.

Kalau salah satu belum tercapai, perbaiki desain — jangan menambah game baru dulu.

---

## 13. Status implementasi

### Yang sudah jadi

**`index.html` — hub Putri Kanaya**
- 8 kartu game, **semuanya sudah bisa dimainkan** (tidak ada lagi "SEGERA").
- Bintang total tersimpan di perangkat dan dipakai bersama semua game.
- Tombol "Untuk Orang Tua" berisi ringkasan tujuan, batas waktu, dan privasi.

**`putri-duyung.html` — Lala & Permata Laut**
- 8 ronde: hitung 1–4, warna merah/biru/kuning, besar/kecil.
- Instruksi suara Indonesia + kata Inggris (opsional English penuh).
- Mahkota 8 mutiara dengan animasi mutiara terbang.
- Stiker bintang di ronde 4, adegan istana es + Ratu Es + Kelinci Boni di akhir.
- Panah tutorial di ronde pertama (anak bisa main tanpa bisa membaca).
- Petunjuk otomatis: kilau + instruksi diulang setelah diam 7 detik.
- Tanpa hukuman: salah sentuh hanya goyang lembut + bunyi pelan.
- Layar istirahat setelah batas waktu (5/10/15 menit).
- Gate orang tua (tahan 3 detik) untuk pengaturan suara, bahasa, batas sesi, reset bintang.
- Efek suara dibuat dengan Web Audio, narasi dengan SpeechSynthesis.
- Semua aset inline; tidak ada request jaringan; bisa dibuka dari `file://`.

**`istana-es.html` — Istana Es Ratu Salju**
- 6 ronde: bentuk bintang/bulat/segitiga/belah ketupat, warna biru, ukuran, hitung 3.
- 6 kristal menyalakan istana; gerbang es terbuka di akhir.
- Ratu Es + snowman; efek salju dan kristal terbang.
- Panah tutorial, petunjuk otomatis, gate orang tua, dan layar istirahat sama.

**`kebun-boni.html` — Kebun Kelinci Boni**
- 6 ronde: tanam 2 benih, siram 3 tunas, petik bunga merah, wortel besar,
  bunga kuning, beri Boni 3 wortel.
- Konteks kebun: matahari, awan, bukit, pagar, tanah, dan Boni.
- Finale: keranjang wortel + pelangi + Boni melompat.
- Panah tutorial, petunjuk otomatis, gate orang tua, dan layar istirahat sama.

**`memori-kerang.html` — Memori Kerang**
- Papan 1: 3 pasangan (kerang, ikan, bintang laut).
- Papan 2: 4 pasangan (kerang, mutiara, kepiting, kuda laut).
- Kartu flip 3D, pasangan cocok menyala; salah kembali tertutup tanpa hukuman.
- 7 mutiara, 1 bintang setelah papan 1, 2 bintang di finale.
- Petunjuk kilau, gate orang tua, layar istirahat, dan bahasa ID/EN sama.

**`salon-putri.html` — Salon Putri**
- 5 langkah: sabun ke tangan, sampo ke rambut, sisir, pilih warna mahkota, pasang.
- Karakter berubah nyata di setiap langkah (rambut, warna, mahkota terpasang).
- Salah tempat hanya goyang halus; langkah bisa diulang sesuka anak.
- 3 bintang + layar "Putri sudah cantik!" di akhir.

**`pesta-dansa.html` — Pesta Dansa**
- 6 ronde pola *echo rhythm*: 2–4 ketukan, tempo lambat lalu cepat.
- Tiga penari (Lala, Ratu Es, Boni); ketukan di luar pola tetap berbunyi.
- Pola otomatis diulang bila anak diam; tidak ada istilah "salah".
- 6 permata, 3 bintang, finale dansa bersama 3 penari.

**`kastel-angka.html` — Kastel Angka**
- 6 ronde: hitung bendera 1–3, lebih banyak, hitung menara 4–6, lebih sedikit, finale.
- Jumlah selalu ditampilkan sebagai objek nyata (bendera/menara), bukan angka saja.
- Karena target usia 3 tahun, angka dibatasi **1–6** (bukan 1–10).
- 6 bendera menyala, 3 bintang, finale kastel bercahaya.

**`perahu-kata.html` — Perahu Kata**
- 6 ronde: cari bola, cari apel, bunyi "bola" → buku, cari balon, bunyi "buku" → balon, cari bunga.
- Boni sebagai kapten; perahu bergerak mendekati pulau setiap jawaban benar.
- Kartu pilihan memakai huruf awal (B/A/P/U) sebagai jembatan bunyi–huruf.
- 6 mutiara, 3 bintang, finale perahu tiba di pulau + 5 kata yang dipelajari.

### Hasil uji otomatis (Chrome 158, Desember 2026)

| Aspek | Hasil |
|---|---|
| Ukuran 390×844 (HP), 360×640 (HP kecil) | Layout pas, tanpa scroll |
| 844×390 (landscape) | Objek dan karakter tidak bertumpuk |
| 1280×900 (desktop) | Hub 5 kolom rapi |
| Lala: 8 ronde | Selesai, 8 mutiara, 3 bintang, finale tampil |
| Istana: 6 ronde | Selesai, 6 kristal, gerbang terbuka, finale tampil |
| Kebun: 6 ronde | Selesai, 6 panen, 3 bintang, finale tampil |
| Memori: 7 pasangan | Selesai, 7 mutiara, 3 bintang, finale tampil |
| Salon: 5 langkah | Selesai, 5 langkah tercatat, 3 bintang |
| Pesta Dansa: 6 ronde | Selesai, 6 permata, 3 bintang, 3 penari di finale |
| Kastel Angka: 6 ronde | Selesai, 6 bendera menyala, 3 bintang, gate terbuka |
| Perahu Kata: 6 ronde | Selesai, 6 mutiara, 3 bintang, 5 kata di finale |
| Gate orang tua 3 detik | Terbuka, pengaturan bisa diubah |
| Ganti bahasa ID/EN | Prompt berubah, layout tetap |
| Layar istirahat | Muncul dan bisa dilanjutkan |
| Sentuh objek salah | Animasi goyang, tidak mengurangi progres |
| `file://` (klik dua kali) | Berjalan, tanpa error console |
| Request jaringan | Tidak ada (offline) |

Catatan: ini uji teknis, **bukan** uji klinis. Uji bersama anak ada di bagian 8.

### Batasan yang perlu diketahui
- **Suara** bergantung pada mesin TTS perangkat. Di Windows/Chrome biasanya ada suara
  Indonesia; di iPhone mungkin perlu mengunduh suara Indonesia di
  *Settings → Accessibility → Spoken Content → Voices*. Tanpa suara, teks tetap tampil.
- **Belum PWA**: belum ada tombol "Install/Add to Home Screen". Untuk sekarang buka
  `index.html` dari file atau host statis.
- **Kastel Angka hanya 1–6**, bukan 1–10 — disengaja agar sesuai usia 3 tahun.
- **Taman Bebas** (ide ke-9) belum dibuat.
- **Belum ada musik latar** — disengaja agar tidak menutupi narasi dan tidak
  overstimulasi.
- **Belum menyimpan progres per ronde**; kalau ditutup, mulai dari ronde 1 lagi
  (bintang tetap tersimpan).

### Mode pratinjau (untuk pengembang/orang tua)
- `putri-duyung.html?demo=1` — langsung mulai tanpa menekan tombol.
- `?demo=1&r=3` — langsung ke ronde 3. Berlaku juga untuk `istana-es.html`,
  `kebun-boni.html`, `pesta-dansa.html`, `kastel-angka.html`, dan `perahu-kata.html`.
- `memori-kerang.html?demo=1&board=2` — langsung ke papan kedua (4 pasangan).
- `salon-putri.html?demo=1` — langsung mulai dari langkah pertama (belum ada
  lompat-langkah, karena tiap langkah mengubah penampilan karakter).
- `?lang=en` — pratinjau bahasa Inggris.
- Mode ini tidak muncul di UI dan tidak mengubah data.

### Langkah berikutnya yang paling berdampak
1. Uji 3 sesi bersama Kanaya (bagian 8), catat ronde yang paling sering salah.
2. Tambah **rekaman suara orang tua** untuk narasi — biasanya paling disukai anak.
3. Tambah PWA (manifest + service worker) supaya bisa dibuka seperti aplikasi.
4. Kalau Kanaya bosan, tambah **Taman Bebas** (ide ke-9) sebagai zona eksplorasi.
