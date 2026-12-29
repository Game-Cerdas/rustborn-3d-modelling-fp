# Panduan Membuka File Source Blender — RUSTBORN (FP 3D Modelling)

Paket ini berisi **27 file `.blend` terkurasi** yang telah di-**Pack External Data (`pack_all`)** dan dikompresi, sehingga seluruh tekstur dan material PBR dapat langsung dibuka di komputer dosen/asisten tanpa tekstur hilang (*pink shader*).

## Versi Blender yang Disarankan
- **Blender 5.2 LTS** (versi produksi) atau Blender 4.2+.
- Untuk melihat shading PBR & aksen emissive secara langsung, ubah *Viewport Shading* ke **Material Preview (`Z` → `2`)** atau **Rendered (`Z` → `8`)**.
- Untuk memutar animasi cutscene atau rig karakter/takedown, tekan **Spacebar** pada *Timeline*.

## Daftar Isi Paket (27 File `.blend`)

| Folder | File `.blend` | Ukuran (MB) | Mesh | Armature | Status Pack |
|---|---|---:|---:|---:|---|
| `01_Cutscene_6Shots` | `Shot01_ReruntuhanBunker.blend` | 4.47 | 35 | 0 | OK |
| `01_Cutscene_6Shots` | `Shot02_SangPencari.blend` | 7.82 | 34 | 2 | OK |
| `01_Cutscene_6Shots` | `Shot03_SelIntiCoreChamber.blend` | 3.61 | 37 | 0 | OK |
| `01_Cutscene_6Shots` | `Shot04_PenjagaWarden.blend` | 4.50 | 51 | 5 | OK |
| `01_Cutscene_6Shots` | `Shot05_TaktikStealth.blend` | 9.34 | 38 | 3 | OK |
| `01_Cutscene_6Shots` | `Shot06_LockdownTitle.blend` | 6.74 | 34 | 2 | OK |
| `02_Characters_Robots_Rigged` | `Player_RustScavenger_Final.blend` | 2.61 | 4 | 2 | OK |
| `02_Characters_Robots_Rigged` | `Robot_Sentinel_Final.blend` | 1.51 | 5 | 1 | OK |
| `02_Characters_Robots_Rigged` | `Robot_Hunter_Final.blend` | 1.08 | 2 | 1 | OK |
| `02_Characters_Robots_Rigged` | `Robot_Controller_Final.blend` | 1.52 | 5 | 1 | OK |
| `02_Characters_Robots_Rigged` | `Robot_ScoutDrone_Final.blend` | 0.83 | 2 | 1 | OK |
| `02_Characters_Robots_Rigged` | `Prop_SensorTower_Final.blend` | 0.80 | 2 | 1 | OK |
| `02_Characters_Robots_Rigged` | `Takedown_Paired_Final.blend` | 4.25 | 18 | 6 | OK |
| `03_Weapons_MissionItems` | `W01_ScavengerRecurveBow.blend` | 1.29 | 2 | 1 | OK |
| `03_Weapons_MissionItems` | `W02_StandardArrow.blend` | 0.89 | 1 | 0 | OK |
| `03_Weapons_MissionItems` | `W03_Quiver.blend` | 1.49 | 5 | 0 | OK |
| `03_Weapons_MissionItems` | `W04_Rocks.blend` | 0.73 | 3 | 0 | OK |
| `03_Weapons_MissionItems` | `M01_CoreCell_Modular.blend` | 1.09 | 4 | 0 | OK |
| `03_Weapons_MissionItems` | `M02_RobotBattery_Cartridge.blend` | 1.07 | 1 | 0 | OK |
| `04_Environment_HeroSamples` | `D01_StandardBunkerDoor.blend` | 2.02 | 7 | 0 | OK |
| `04_Environment_HeroSamples` | `D06_SecurityShutter.blend` | 2.03 | 9 | 0 | OK |
| `04_Environment_HeroSamples` | `V03_TallDenseStealthGrass.blend` | 1.25 | 1 | 0 | OK |
| `04_Environment_HeroSamples` | `C01_CoreChamberPlatform.blend` | 2.01 | 3 | 0 | OK |
| `04_Environment_HeroSamples` | `R01_RobotChargingStation.blend` | 2.01 | 3 | 0 | OK |
| `04_Environment_HeroSamples` | `D02_ReinforcedSecurityDoorway.blend` | 2.02 | 7 | 0 | OK |
| `04_Environment_HeroSamples` | `C04_AuxiliaryPowerGenerator.blend` | 2.02 | 3 | 0 | OK |
| `04_Environment_HeroSamples` | `R03_RobotMaintenanceStation.blend` | 2.03 | 5 | 0 | OK |

## Catatan Struktur
- Shot 02, 05, dan 06 memakai `W01`, `W02`, `W03`, dan batu `W04_Rock_MediumIrregular` yang menempel ke socket karakter. Ketiga file ini disimpan dengan Blender 5.3.1.
- `W02_StandardArrow`, `W03_Quiver`, dan `W04_Rocks` disusun dari FBX yang dipakai di proyek Unity dan disimpan dengan Blender 5.3.1. Bentuk mesh sama dengan FBX sumbernya.
- **`01_Cutscene_6Shots/`**: 6 *shot* animasi terpisah untuk video cutscene intro 78 detik (24 fps, total 1.872 frame) dengan kamera, pencahayaan EEVEE Next, serta karakter & properti bunker.
- **`02_Characters_Robots_Rigged/`**: 6 aset karakter/robot utama (*Rust Scavenger*, *Sentinel*, *Hunter*, *Controller*, *Scout Drone*, *Sensor Tower*) lengkap dengan *Armature*, *Action* animasi, serta `Takedown_Paired_Final.blend` untuk animasi cabut baterai tersinkronisasi.
- **`03_Weapons_MissionItems/`**: Senjata utama (*Scavenger Recurve Bow*), anak panah, *quiver*, tiga variasi batu, *Core Cell* modular (objektif utama), dan *Robot Battery Cartridge* (*detachable*).
- **`04_Environment_HeroSamples/`**: 8 sampel *hero asset* dari total 50 aset katalog *environment* (pintu permanen, *security shutter* animasi, rumput stealth `V03`, *Core Chamber Platform*, *Robot Charging Station*, generator, dan *maintenance station*) lengkap dengan *collision proxy* (`COL_*`) dan *socket/anchor*.
