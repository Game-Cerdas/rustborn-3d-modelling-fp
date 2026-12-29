# PRD — RUSTBORN Intro Cutscene & 3D Animation Showcase

- **Document Path:** `Rustborn/Docs/Cutscene/PRD_Rustborn_Intro_Cutscene.md`
- **Status:** Approved Design & Production Specification
- **Target Use:**
  1. **Final Project 3D Modelling (ITS — Departemen Teknik Informatika):** Memenuhi spesifikasi kombinasi **Opsi 1 (Aplikasi Interaktif 3D Unity)** dan **Opsi 2 (Video Animasi 3D Blender ≥ 60 detik, format `.mp4`)** beserta klaim bonus (+10%) rigging lengkap, procedural modeling, dan AI Unity.
  2. **RUSTBORN Game Experience:** Memberikan konteks cerita pembuka (*worldbuilding & objective onboarding*) sebelum pemain masuk ke lantai pertama bunker ketika memulai permainan.

---

## 1. Latar Belakang & Tujuan

### Masalah yang Diselesaikan
1. Saat pemain menekan **Play** di game RUSTBORN, pemain langsung masuk ke bunker tanpa pengenalan visual mengapa karakter (*Rust Scavenger*) harus menyusup dan merebut **Core Cell** dari penjagaan robot.
2. Untuk kebutuhan mata kuliah **3D Modelling**, diperlukan luaran animasi 3D sinematik berbasis **Blender** berdurasi minimal 60 detik (`.mp4`) dengan minimal 5 objek pemodelan sendiri, material/tekstur, pencahayaan, dan file `.blend` yang dapat diperiksa dosen secara langsung.

### Tujuan Produk
- Menghasilkan **Intro Cutscene 3D berdurasi ~78 detik (1 menit 18 detik)** yang sepenuhnya dirender dari **6 scene `.blend` modular baru** di Blender `5.2.2 LTS` menggunakan seluruh aset orisinal RUSTBORN (karakter, robot, senjata, Core Cell, dan environment Batch 01–02).
- Menggunakan **narasi Bahasa Inggris (Voiceover TTS)**, **subtitle sinematik Bahasa Indonesia**, **musik latar (BGM)**, dan **SFX atmosferik** dari pustaka audio orisinal RUSTBORN (`Rustborn/Assets/RustbornAudio/Clips/`).
- Menyediakan dua format output:
  - **Master 1080p (`1920×1080`, 24 fps, H.264/AAC):** untuk pengumpulan FP 3D Modelling & presentasi akhir.
  - **WebGL-Ready 720p (`1280×720`, 24 fps, H.264/AAC bitrate hemat):** untuk integrasi ke Unity `StreamingAssets/` tanpa membebani ukuran build WebGL maupun batas file GitHub.

---

## 2. Lore & Premis Cerita (Konsisten dengan Rancangan RUSTBORN)

> *"300 tahun setelah peradaban runtuh, manusia hidup dalam suku kecil tanpa teknologi modern. Desa di permukaan dilanda kekeringan berkepanjangan. Seorang Pencari (Rust Scavenger) diutus menyusup ke bunker bawah tanah kuno untuk mengambil **Sel Inti (Core Cell)** demi menghidupkan kembali pompa air desanya. Namun bunker tersebut masih dijaga robot otomatis di bawah kendali **WARDEN**, sistem tua yang menjalankan perintah terakhirnya: jangan biarkan siapa pun masuk."*

---

## 3. Spesifikasi Teknis Produksi

| Parameter | Spesifikasi |
|---|---|
| **Software Produksi** | Blender `5.2.2 LTS` (`BLENDER_EEVEE` + Blender Video Sequence Editor) |
| **Jumlah Scene `.blend`** | 6 file `.blend` baru & modular di `Rustborn_Cutscene_Intro/Source/` |
| **Durasi Target** | `78.0 detik` (`1 menit 18 detik`, `1,872 frame` pada `24 fps`) |
| **Resolusi Output** | Master: `1920×1080` (`16:9`); WebGL: `1280×720` (`16:9`) |
| **Audio — Voiceover** | Bahasa Inggris, neural TTS (`en-US-ChristopherNeural`), intonasi dramatis & tempo terkontrol |
| **Audio — BGM & SFX** | Pustaka audio internal RUSTBORN (`RB_Menu`, `RB_Explore`, `RB_Suspicious`, `RB_Chase`, `RB_Factory`, `RB_CoreHum`, `RB_Vent`, `RB_Spark`, `RB_Foot*`, `RB_MetalStep*`, `RB_DroneMotor`, `RB_TowerMotor`, `RB_Scan`, `RB_Rustle`, `RB_Servo`, `RB_Arrows`, `RB_Alarm`, `RB_Lockdown`) |
| **Subtitle** | Bahasa Indonesia (*burned-in* sinematik di video + file `.srt` terpisah) |
| **Aset 3D Buatan Sendiri** | > 25 model orisinal tampil aktif (Player Rust Scavenger, Sentinel, Scout Drone, Hunter, Sensor Tower, Controller, Recurve Bow `W01`, Quiver `W03`, Core Cell `M01` + Housing, Battery `M02`, serta environment `D01–D06`, `V01–V08`, `C01–C06`, `R01–R05`, `I01–I08`, `P01–P07`, `L01–L05`, `T01–T05`) |

---

## 4. Storyboard & Breakdown 6 Scene (`.blend`)

| Shot | File `.blend` | Timecode | Durasi | Visual, Kamera & Animasi | English Voiceover | Subtitle Bahasa Indonesia | Audio Layer (BGM + SFX) |
|---|---|---|---:|---|---|---|---|
| **01** | `Shot01_ReruntuhanBunker.blend` | `00:00–00:12` | `12 s` | *Slow dolly-in* lorong masuk bunker terbengkalai (`D05`, `V07` akar, `V04/V06/V08`, `P06`), animasi kedipan lampu rusak `L05` | *"Three hundred years after the collapse, the surface world withered under endless drought."* | *"300 tahun setelah peradaban runtuh, permukaan bumi mengering tanpa akhir."* | `RB_Menu` + `RB_Factory` + `RB_Spark` |
| **02** | `Shot02_SangPencari.blend` | `00:12–00:24` | `12 s` | *Tracking → hero close-up* `Player_RustScavenger_Final` berjalan (`PL_Walk` → siap siaga) membawa busur `W01` & quiver `W03` memasuki ambang `D01` | *"Sent by a dying tribe, a lone Scavenger descends into the forgotten bunker — carrying their last hope to revive the village water pump."* | *"Diutus sukunya yang sekarat, seorang Pencari turun ke bunker kuno—membawa harapan terakhir demi menghidupkan pompa air desa."* | `RB_Explore` + `RB_FootA/B/C` + `RB_Vent` |
| **03** | `Shot03_SelIntiCoreChamber.blend` | `00:24–00:37` | `13 s` | *Orbiting crane shot* di Core Chamber (`D03`, `C01–C06`, `L04`) mengelilingi **M01 Core Cell** berpendar cyan + animasi putaran kipas `C06` | *"Deep within its heart, the Core Cell still burns — an ancient power source strong enough to save them all."* | *"Jauh di ruang terdalamnya, Sel Inti masih menyala—sumber energi kuno yang sanggup menyelamatkan mereka."* | `RB_Explore` + `RB_CoreHum` + `RB_Core` |
| **04** | `Shot04_PenjagaWarden.blend` | `00:37–00:52` | `15 s` | *Sweeping dolly* koridor keamanan (`D02`, `R01`, `R02`, `R05`, `I01–I08`, kipas `I08` berputar): **Sentinel** patroli, **Scout Drone** melayang, **Sensor Tower** memindai 360°, **Hunter** & **Controller** siaga | *"But the bunker is not abandoned. Under the watchful system known as WARDEN, its mechanical guardians still obey their final directive: let no one enter."* | *"Namun bunker ini tidak kosong. Di bawah kendali sistem WARDEN, mesin penjaganya masih mematuhi perintah terakhir: jangan biarkan siapa pun masuk."* | `RB_Suspicious` + `RB_MetalStep*` + `RB_DroneMotor` + `RB_TowerMotor` + `RB_Scan` |
| **05** | `Shot05_TaktikStealth.blend` | `00:52–01:05` | `13 s` | *Low-angle push-in* dari dalam **`V03` Tall Dense Stealth Grass**: Rust Scavenger merunduk (`PL_CrouchIdle` → siap membidik busur) mengintai Sentinel yang mengisi daya di `R01` dengan baterai punggung `M02` terekspos | *"Outmatched and outgunned, survival demands silence. Shadows, tall reeds, a wooden bow — and the vulnerable power cell on their backs."* | *"Tanpa senjata modern, bertahan hidup menuntut kesunyian. Bayangan, ilalang tinggi, busur kayu—dan sel daya rentan di punggung mereka."* | `RB_Suspicious` + `RB_Rustle` + `RB_Servo` + `RB_Arrows` |
| **06** | `Shot06_LockdownTitle.blend` | `01:05–01:18` | `13 s` | Transisi pencahayaan amber → **merah lockdown** (`L02` beacon berputar), **Security Shutter (`D06`)** bergerak turun/naik mekanis, siluet Rust Scavenger menghadap bunker → *fade* ke judul **`RUSTBORN`** | *"Move unseen. Claim the Core Cell. Make it out alive."* | *"Masuk tanpa terlihat. Ambil Sel Inti. Kembali hidup-hidup."* | `RB_Alarm` + `RB_Lockdown` + `RB_Chase` sting |

---

## 5. Kontrak Integrasi UX & Unity 6 URP / WebGL (Untuk Tahap Integrasi)

> **Catatan Scope:** Produksi aset 3D & video dilakukan terlebih dahulu di `Rustborn_Cutscene_Intro/`. Integrasi ke Unity dikerjakan setelah video disetujui.

1. **Alur UX yang Benar (Anti-Forced Wait):**
   - Cutscene diputar otomatis **hanya sekali** saat pemain menekan **Play / New Game** (atau secara manual dari tombol **"Watch Intro"** di Main Menu).
   - **WAJIB tersedia tombol `Skip [Space / Esc]`** sejak detik `0.0` agar pemain maupun penguji presentasi bisa langsung masuk ke gameplay kapan saja.
   - Jangan memutar ulang cutscene secara paksa saat pemain melakukan *Retry / Restart Floor*.
2. **Kompatibilitas Unity `VideoPlayer` di WebGL:**
   - Letakkan file `Rustborn_Intro_Cutscene_WebGL_720p.mp4` di `Rustborn/Assets/StreamingAssets/Cutscenes/intro_cutscene.mp4`.
   - Konfigurasi `VideoPlayer.source = VideoSource.Url` dengan `System.IO.Path.Combine(Application.streamingAssetsPath, "Cutscenes/intro_cutscene.mp4")`.
   - Karena pemutaran dipicu langsung dari *onClick* tombol **Play** (*user gesture*), audio di WebGL tidak terkena blokir *autoplay* browser.
   - Siapkan *fallback timeout / error handler* (`videoPlayer.errorReceived`) agar jika browser gagal memuat video, game otomatis langsung lanjut masuk ke scene gameplay tanpa *soft-lock*.

---

## 6. Struktur Deliverables (`Rustborn_Cutscene_Intro/`)

```text
Rustborn_Cutscene_Intro/
  Source/
    Shot01_ReruntuhanBunker.blend
    Shot02_SangPencari.blend
    Shot03_SelIntiCoreChamber.blend
    Shot04_PenjagaWarden.blend
    Shot05_TaktikStealth.blend
    Shot06_LockdownTitle.blend
    Master_Cutscene_Edit.blend        # Blender VSE multi-track audio, video & subtitle edit
  Audio/
    vo_shot01.mp3 .. vo_shot06.mp3    # English neural TTS voiceover clips
  Subtitles/
    Rustborn_Intro_ID.srt             # Bahasa Indonesia subtitle track
  Previews/
    Cutscene_Storyboard_6Shots.png    # Contact sheet visual QA seluruh 6 shot
  Output/
    Rustborn_Intro_Cutscene_Master_1080p.mp4
    Rustborn_Intro_Cutscene_WebGL_720p.mp4
  Scripts/
    ...                               # Reproducible Blender Python & audio scripts
```

---

## 7. Kriteria Penerimaan (Definition of Done)
- [ ] Seluruh 6 file `.blend` dapat dibuka mandiri di Blender `5.2.2 LTS` dengan animasi kamera, cahaya, dan karakter/robot aktif saat *Play*.
- [ ] Durasi video final `≥ 60 detik` (target `~78 detik`) pada `24 fps`.
- [ ] Voiceover Bahasa Inggris terdengar jelas (tidak tenggelam oleh BGM/SFX), selaras dengan subtitle Bahasa Indonesia yang terbaca bersih.
- [ ] Kedua file output `.mp4` (`Master_1080p` & `WebGL_720p`) terverifikasi dapat diputar, memiliki stream video H.264 + audio AAC, dan bebas error frame/clipping.
- [ ] Storyboard contact sheet dan frame aktual telah diverifikasi secara visual.
