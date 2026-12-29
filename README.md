# RUSTBORN — Final Project 3D Modelling (ITS / RMK GIGA)

Repositori aset 3D orisinal, animasi karakter/robot, serta 6 *scene* animasi cutscene intro **RUSTBORN** yang dibangun di **Blender 5.2.2 LTS** dan terintegrasi ke game stealth 3D **Unity 6 URP**.

- **Repositori Game Unity (Opsi 1 — Aplikasi Interaktif 3D):** [Game-Cerdas/Rustborn](https://github.com/Game-Cerdas/Rustborn)
- **Topik Visual:** *Reclaimed Industrial Bunker* (Stylized Low-to-Mid Poly PBR)
- **Kombinasi Deliverable:** Aplikasi Interaktif 3D Unity + Video Intro Cutscene Animasi 3D (78 detik, 24 fps, 1.872 frame)

## Anggota Kelompok
| Nama | NRP | Fokus Kontribusi di Repositori Ini |
|---|---|---|
| **Muhammad Farhan** | `5054241018` | Karakter *Rust Scavenger*, 5 Robot Rigged, Paired Takedown, & 6-Shot Intro Cutscene 3D |
| **Muhammad Fathur Aziz** | `5054241043` | Weapon & Mission Items (*Bow*, *Core Cell*, *Battery*), Hero Environment Assets, & Dokumentasi QA |

## Struktur Repositori
- `Blender/01_Cutscene_6Shots/` — 6 file `.blend` animasi intro cutscene 78 detik (seluruh tekstur *packed*).
- `Blender/02_Characters_Robots_Rigged/` — 7 file `.blend` karakter & robot lengkap dengan *Armature*, *Action* animasi, dan `Takedown_Paired_Final.blend`.
- `Blender/03_Weapons_MissionItems/` — 3 file `.blend` senjata & objek misi (*Scavenger Recurve Bow*, *Core Cell* modular, *Robot Battery Cartridge*).
- `Blender/04_Environment_HeroSamples/` — 8 sampel *hero asset* dari katalog 50 aset environment modular (dilengkapi *collision proxy* `COL_*` & *socket/anchor*).
- `Previews/` — Render aktual dari Blender 5.2 LTS.
- `Docs/` — PRD Cutscene Intro & ringkasan QA aset environment.

## Galeri Karakter, Robot & Intro Cutscene

### Karakter Utama & 5 Unit Robot (Rigged)
![Lineup Karakter & Robot](Previews/Characters/00_Lineup_Revised.jpg)
![Before vs Revised Controller](Previews/Characters/Before_vs_Revised_Controller.jpg)

### Animasi Player & Paired Takedown (Cabut Baterai)
![Animasi Dasar Player](Previews/Characters/AnimationPreview_Player_BasicMoves.jpg)
![Paired Takedown](Previews/Characters/10_Updated_Takedown_Compat.jpg)

### Intro Cutscene 3D (78 Detik — 6 Scene `.blend`)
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
Seluruh 24 file `.blend` telah di-`pack_all` (tekstur tertanam langsung di dalam `.blend`). Baca panduan ringkas di [`Blender/README_Cara_Buka_Blender.md`](Blender/README_Cara_Buka_Blender.md).

## Tautan Video & Build
- **Repositori Unity (Game Interaktif + Integrasi Cutscene WebGL):** [https://github.com/Game-Cerdas/Rustborn](https://github.com/Game-Cerdas/Rustborn)
- **Video Intro Cutscene Master 1080p (.mp4):** *(Tautkan GitHub Release / Google Drive di sini setelah upload)*
- **Video Demonstrasi Proyek (.mp4):** *(Tautkan YouTube / Google Drive di sini setelah perekaman)*
