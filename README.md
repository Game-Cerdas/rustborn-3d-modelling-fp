# RUSTBORN — Final Project 3D Modelling (ITS / RMK GIGA)

Repositori aset 3D orisinal, animasi karakter/robot, serta 7 *scene* animasi cutscene intro **RUSTBORN** yang dibangun di **Blender 5.2.2 LTS** dan terintegrasi ke game stealth 3D **Unity 6 URP**.

- **Repositori Game Unity (Final Project mata kuliah Game Cerdas):** [Game-Cerdas/Rustborn](https://github.com/Game-Cerdas/Rustborn)
- **Topik Visual:** *Reclaimed Industrial Bunker* (Stylized Low-to-Mid Poly PBR)
- **Deliverable FP 3D Modelling:** Opsi 2 — Video Animasi 3D, yaitu cutscene intro game RUSTBORN (76 detik, 24 fps, 1.824 frame, dengan narasi TTS Inggris, BGM/SFX, dan subtitle Indonesia)

## Anggota Kelompok
| Nama | NRP | Fokus Kontribusi di Repositori Ini |
|---|---|---|
| **Muhammad Farhan** | `5054241018` | Karakter *Rust Scavenger*, 5 Robot Rigged, Paired Takedown, Intro Cutscene 3D, & Narasi TTS |
| **Muhammad Fathur Aziz** | `5054241043` | Weapon & Mission Items (*Bow*, *Core Cell*, *Battery*), Hero Environment Assets, & Dokumentasi QA |

## Spesifikasi Opsi 2: Video Animasi 3D
| Spesifikasi minimal | Di proyek ini |
|---|---|
| Durasi minimal 60 detik | 76 detik, terdiri dari 7 adegan (`Blender/01_Cutscene_7Adegan/`) |
| Minimal 5 objek 3D hasil pemodelan sendiri | Karakter utama, anak panah, quiver, busur, dan batu |
| Animasi objek, kamera, atau karakter | Animasi karakter dan robot dengan *armature* (39 bone), animasi memanah dan melempar batu, serta 32 sudut kamera |
| Material, tekstur, dan pencahayaan | Tekstur PBR, lampu *key* dan *rim* di adegan karakter dan robot, *depth of field*, dan *motion blur*, dirender dengan EEVEE |
| Hasil akhir MP4 | [RUSTBORN_Cutscene_Intro.mp4](Video/RUSTBORN_Cutscene_Intro.mp4) (1080p, narasi TTS Inggris, BGM/SFX, dan subtitle Indonesia) |

### Lima Objek Utama
![Lima objek 3D utama](Previews/Weapons/02_Lima_Objek_Utama.jpg)

| Objek | File `.blend` | Segitiga |
|---|---|---:|
| Karakter utama | `02_Characters_Robots_Rigged/Player_RustScavenger_Final.blend` | 10.406 |
| Anak panah | `03_Weapons_MissionItems/W02_StandardArrow.blend` | 188 |
| Quiver | `03_Weapons_MissionItems/W03_Quiver.blend` | 1.252 |
| Busur | `03_Weapons_MissionItems/W01_ScavengerRecurveBow.blend` | 2.012 |
| Batu (3 variasi) | `03_Weapons_MissionItems/W04_Rocks.blend` | 80 per batu |

## Struktur Repositori
- `Blender/01_Cutscene_7Adegan/` — 7 file `.blend` video final 76 detik (seluruh tekstur *packed*, disimpan dengan Blender 5.3.1).
- `Blender/01_Cutscene_6Shots/` — 6 file `.blend` cutscene versi awal 78 detik, dasar dari versi final.
- `Blender/02_Characters_Robots_Rigged/` — 7 file `.blend` karakter & robot lengkap dengan *Armature*, *Action* animasi, dan `Takedown_Paired_Final.blend`.
- `Blender/03_Weapons_MissionItems/` — 6 file `.blend` senjata & objek misi (*Scavenger Recurve Bow*, *Standard Arrow*, *Quiver*, *Rocks*, *Core Cell* modular, *Robot Battery Cartridge*).
- `Blender/04_Environment_HeroSamples/` — 8 sampel *hero asset* dari katalog 50 aset environment modular (dilengkapi *collision proxy* `COL_*` & *socket/anchor*).
- `Previews/` — Render aktual dari Blender 5.2 LTS.
- `Video/` — Video final cutscene intro (`.mp4`) dan subtitle Indonesia (`.srt`).
- `Video/Shots/` — Render MP4 1080p Shot 02, 05, dan 06 dari versi awal (tanpa suara).
- `Presentation/` — PPT presentasi final project.
- `Docs/` — PRD Cutscene Intro & ringkasan QA aset environment.

## Galeri Karakter, Robot & Intro Cutscene

### Karakter Utama & 5 Unit Robot (Rigged)
![Lineup Karakter & Robot](Previews/Characters/00_Lineup_Revised.jpg)
![Before vs Revised Controller](Previews/Characters/Before_vs_Revised_Controller.jpg)

### Animasi Player & Paired Takedown (Cabut Baterai)
![Animasi Dasar Player](Previews/Characters/AnimationPreview_Player_BasicMoves.jpg)
![Paired Takedown](Previews/Characters/10_Updated_Takedown_Compat.jpg)

### Intro Cutscene 3D (76 Detik — 7 Scene `.blend`)
![Storyboard 7 Adegan](Previews/Cutscene/Cutscene_Storyboard_7Adegan.jpg)

Adegan memanah (`Shot06_BidikanPemanah.blend`) memperlihatkan karakter utama mengambil anak panah dari quiver, memasangnya di busur, lalu menembak sel daya di punggung Sentinel. Batu dilempar sebagai pengalih perhatian di `Shot05_PengalihanBatu.blend`.

#### Versi Awal (6 Shot)
![Storyboard 6 Shots](Previews/Cutscene/Cutscene_Storyboard_6Shots.jpg)
![Subtitle Indonesia](Previews/Cutscene/FinalCheck_Subtitle_Frame.jpg)
![Title Card RUSTBORN](Previews/Cutscene/FinalCheck_TitleCard_Frame.jpg)

## Galeri Weapon, Mission Items & 50 Environment Assets

### Weapon, Core Cell & Collectibles
![Weapon & Collectible Lineup](Previews/Weapons/01_Weapon_Collectible_Lineup.jpg)
![Core Cell Modular States](Previews/Weapons/M01_CoreCell_States.jpg)

### Katalog 50 Aset Environment Custom (Batch 01 & Batch 02 — 50/50 PASS)
![Master Lineup 50 Aset Environment](Previews/Environment/00_Combined_Master_Lineup_50_Assets.jpg)
![Doorway Fit Wall-Ceiling](Previews/Environment/01_Door_Fit_D01_D02_D05_WallCeiling.jpg)
![Modular Pipes & Exhaust Fan](Previews/Environment/03_Modular_Pipes_Cables_ExhaustFan.jpg)
![Stealth Grass V03 Scale](Previews/Environment/04_StealthGrass_Player_Scale.jpg)
![Core Chamber Assembly](Previews/Environment/Env05_Core_Chamber.jpg)
![Robot Maintenance Room](Previews/Environment/Env04_Robot_Maintenance_Room.jpg)

## Panduan Membuka File Blender
Seluruh 34 file `.blend` telah di-`pack_all` (tekstur tertanam langsung di dalam `.blend`). Baca panduan ringkas di [`Blender/README_Cara_Buka_Blender.md`](Blender/README_Cara_Buka_Blender.md).

## Tautan Video & Build
- **Repositori Unity (Game Interaktif + Integrasi Cutscene WebGL):** [https://github.com/Game-Cerdas/Rustborn](https://github.com/Game-Cerdas/Rustborn)
- **Render shot versi awal (.mp4, tanpa suara):** [Shot 02](Video/Shots/Shot02_SangPencari.mp4), [Shot 05](Video/Shots/Shot05_TaktikStealth.mp4), [Shot 06](Video/Shots/Shot06_LockdownTitle.mp4)
- **PPT presentasi (21 slide, sinkron 7 adegan & TTS):** [PPT_RUSTBORN_Video_Animasi.pptx](Presentation/PPT_RUSTBORN_Video_Animasi.pptx)
- **Video Intro Cutscene Master 1080p (.mp4, 76 detik + TTS + subtitle ID):** [RUSTBORN_Cutscene_Intro.mp4](Video/RUSTBORN_Cutscene_Intro.mp4)
- **Video Demonstrasi Proyek (.mp4):** *(Tautkan YouTube / Google Drive di sini setelah perekaman)*
