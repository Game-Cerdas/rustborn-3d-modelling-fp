# RUSTBORN — Final Project 3D Modelling (ITS / RMK GIGA)

Repositori Final Project Pemodelan 3D (**Opsi 2 — Video Animasi 3D**), berisi video cutscene intro **RUSTBORN** (`76 detik`, `24 fps`, `1.824 frame`), seluruh file sumber `.blend` yang digunakan dalam 7 adegan animasi, serta slide presentasi akhir.

- **Repositori Game Unity (Final Project mata kuliah Game Cerdas):** [Game-Cerdas/Rustborn](https://github.com/Game-Cerdas/Rustborn)
- **Topik Visual:** *Reclaimed Industrial Bunker* (Stylized Low-to-Mid Poly PBR)
- **Deliverable FP 3D Modelling:** Opsi 2 — Video Animasi 3D ([RUSTBORN_Cutscene_Intro.mp4](Video/RUSTBORN_Cutscene_Intro.mp4), 1080p, 76 detik, narasi TTS Inggris, BGM/SFX, dan subtitle Indonesia)

## Anggota Kelompok
| Nama | NRP | Fokus Kontribusi |
|---|---|---|
| **Muhammad Farhan** | `5054241018` | Karakter *Rust Scavenger* (Rig 39 bone), Robot Rigged, Cutscene 3D, & Narasi TTS |
| **Muhammad Fathur Aziz** | `5054241043` | Anak Panah, Quiver, Busur, Batu, Cutscene 7 Adegan, & Slide Presentasi |

## Spesifikasi Opsi 2: Video Animasi 3D
| Spesifikasi minimal | Di proyek ini |
|---|---|
| Durasi minimal 60 detik | 76 detik (`1.824 frame`), terdiri dari 7 adegan (`Blender/01_Cutscene_7Adegan/`) |
| Minimal 5 objek 3D hasil pemodelan sendiri | Karakter utama, anak panah, quiver, busur, dan batu |
| Animasi objek, kamera, atau karakter | Rig karakter 39 bone (Bonus `+10%`), animasi lempar batu & memanah, robot, dan 32 sudut kamera |
| Material, tekstur, dan pencahayaan | Tekstur PBR, *key/rim lighting*, *depth of field*, dan *motion blur*, dirender dengan EEVEE |
| Hasil akhir MP4 | [RUSTBORN_Cutscene_Intro.mp4](Video/RUSTBORN_Cutscene_Intro.mp4) (1080p, narasi TTS Inggris, BGM/SFX, dan subtitle Indonesia) |

### Lima Objek Utama
![Lima objek 3D utama](Previews/Weapons/02_Lima_Objek_Utama.jpg)

| Objek | File `.blend` | Segitiga |
|---|---|---:|
| Karakter utama | [`Blender/02_Characters_Robots_Rigged/Player_RustScavenger_Final.blend`](Blender/02_Characters_Robots_Rigged/Player_RustScavenger_Final.blend) | 10.406 |
| Anak panah | [`Blender/03_Weapons_MissionItems/W02_StandardArrow.blend`](Blender/03_Weapons_MissionItems/W02_StandardArrow.blend) | 188 |
| Quiver | [`Blender/03_Weapons_MissionItems/W03_Quiver.blend`](Blender/03_Weapons_MissionItems/W03_Quiver.blend) | 1.252 |
| Busur | [`Blender/03_Weapons_MissionItems/W01_ScavengerRecurveBow.blend`](Blender/03_Weapons_MissionItems/W01_ScavengerRecurveBow.blend) | 2.012 |
| Batu (3 variasi) | [`Blender/03_Weapons_MissionItems/W04_Rocks.blend`](Blender/03_Weapons_MissionItems/W04_Rocks.blend) | 80 per batu |

## Storyboard Cutscene 3D (76 Detik — 7 Adegan)
![Storyboard 7 Adegan](Previews/Cutscene/Cutscene_Storyboard_7Adegan.jpg)

- `Shot01_Reruntuhan.blend` — Lorong bunker yang runtuh dan ditumbuhi akar pohon.
- `Shot02_SangPencari.blend` — Pengenalan karakter utama (*Rust Scavenger*) lengkap dengan busur, quiver, dan *close-up* batu di tangan.
- `Shot03_SelInti.blend` — Ruang *Core Chamber* tempat Sel Inti menyala.
- `Shot04_PenjagaWarden.blend` — Robot penjaga WARDEN (Sentinel, Controller, Hunter, Scout Drone, Sensor Tower).
- `Shot05_PengalihanBatu.blend` — Karakter melempar batu (`W04`) untuk mengalihkan perhatian robot.
- `Shot06_BidikanPemanah.blend` — Menarik anak panah dari quiver, memasangnya di busur, membidik, dan menembak sel daya di punggung Sentinel.
- `Shot07_Lockdown.blend` — Alarm *lockdown* merah, shutter menutup, dan kartu judul **RUSTBORN**.

## Karakter, Robot & Siklus Animasi
![Lineup Karakter & Robot](Previews/Characters/00_Lineup_Revised.jpg)
![Animasi Dasar Player](Previews/Characters/AnimationPreview_Player_BasicMoves.jpg)

## Struktur Repositori
- `Video/` — Video final cutscene intro ([RUSTBORN_Cutscene_Intro.mp4](Video/RUSTBORN_Cutscene_Intro.mp4)) dan subtitle Indonesia ([RUSTBORN_Cutscene_Intro.srt](Video/RUSTBORN_Cutscene_Intro.srt)).
- `Presentation/` — Slide presentasi akhir ([PPT_RUSTBORN_Video_Animasi.pptx](Presentation/PPT_RUSTBORN_Video_Animasi.pptx), 21 slide).
- `Blender/01_Cutscene_7Adegan/` — 7 file `.blend` adegan video final 76 detik (seluruh tekstur *packed*).
- `Blender/02_Characters_Robots_Rigged/` — 6 file `.blend` karakter utama & 5 robot *rigged* yang tampil di cutscene.
- `Blender/03_Weapons_MissionItems/` — 5 file `.blend` perlengkapan & objek misi (*Bow*, *Arrow*, *Quiver*, *Rocks*, *Core Cell*).
- `Blender/04_Environment_HeroSamples/` — 8 file `.blend` properti lingkungan bunker yang muncul dalam 7 adegan.
- `Previews/` — Gambar pratinjau storyboard, 5 objek utama, dan karakter/animasi.

## Panduan Membuka File Blender
Seluruh 26 file `.blend` telah di-`pack_all` (tekstur tertanam di dalam file `.blend`). Baca panduan ringkas di [`Blender/README_Cara_Buka_Blender.md`](Blender/README_Cara_Buka_Blender.md).

## Tautan Utama
- **Video Cutscene Final 1080p (.mp4, 76 detik + TTS + subtitle ID):** [RUSTBORN_Cutscene_Intro.mp4](Video/RUSTBORN_Cutscene_Intro.mp4)
- **PPT Presentasi Akhir (21 slide):** [PPT_RUSTBORN_Video_Animasi.pptx](Presentation/PPT_RUSTBORN_Video_Animasi.pptx)
- **Repositori Game Unity:** [https://github.com/Game-Cerdas/Rustborn](https://github.com/Game-Cerdas/Rustborn)
