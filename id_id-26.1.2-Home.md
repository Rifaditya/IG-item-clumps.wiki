# Pusat Dokumentasi Minecraft 26.1.2

Selamat datang di panduan dokumentasi khusus untuk **Item Clumps** di **Minecraft 26.1.2** (`1.0.4+26.1.2`), dirancang oleh **Dasik (Rifaditya)**.

> 📌 **Pemberitahuan Sumber Repositori**: Dokumentasi di Wiki ini mencerminkan **kondisi kode sumber saat ini di repositori**, yang mungkin mencakup komit terbaru yang belum dirilis atau fitur pengembangan yang mendahului build rilis publik di CurseForge dan Modrinth.

---

## 📊 Kotak Info Versi

| Properti | Nilai |
| :--- | :--- |
| **Versi Game Sasaran** | Minecraft `26.1.2` (`>=26.1.2`) |
| **Versi Mod** | `1.0.4+26.1.2` |
| **ID Mod** | `item_clumps` |
| **Jalur Rilis** | Instant Gratification (IG) |
| **Lingkungan** | Sisi Server Saja (`environment: *`) |
| **Persyaratan Java** | Java 25+ (`release = 25`) |
| **Dependensi Wajib** | `fabricloader >=0.19.1`, `fabric-api >=0.145.4+26.1.2`, `dasik-library >=1.6.9+build.22` |
| **Penyedia GUI Opsional** | `cloth-config *` (Cloth Config v2), `modmenu *` |
| **Jalur Konfigurasi** | `config/item-clumps.json` |

---

## ⚡ Navigasi Cepat Fitur (MC 26.1.2)

Pelajari seluruh sistem teknis dan gameplay dalam rilis 26.1.2:

### 🎮 Gameplay & Mekanisme
* [[26.1.2 Penggabungan Mega-Stack|id_id-26.1.2-Clumping-Mechanics-and-Mega-Stacks]] — Agregasi item di tanah, pelebaran kotak batas, dan perhitungan penggabungan.
* [[26.1.2 Sistem Pengambilan Pintar|id_id-26.1.2-Smart-Pickup-and-Inventory-Distribution]] — Pengambilan inventaris bertahap, simulasi kapasitas, dan pembuatan tumpukan vanilla bersih.
* [[26.1.2 Integrasi Hopper & Otomasi|id_id-26.1.2-Hopper-and-Automation-Integration]] — Ekstraksi tetesan 1-item ($2,5\text{ item/detik}$) menjaga ketepatan waktu otomasi vanilla.
* [[26.1.2 Waktu Despawn & Pewarisan Usia|id_id-26.1.2-Despawn-Timer-and-Age-Inheritance]] — Pewarisan usia termuda ($\min(\text{age}_A, \text{age}_B)$) melindungi farm berpenghasilan tinggi.
* [[26.1.2 Label Holografis|id_id-26.1.2-Holographic-Labels]] — Rendering name tag kustom vanilla dan format jumlah item.

### ⚙️ Administrasi & Konfigurasi
* [[26.1.2 Tabel GameRules|id_id-26.1.2-GameRules]] — Tabel referensi lengkap dari 4 GameRules bernamespace, nilai bawaan, batas min/maks, dan judul terjemahan.
* [[26.1.2 Perintah & Administrasi|id_id-26.1.2-Commands-and-Administration]] — Administrasi via perintah `/gamerule` standar dan antarmuka Game Rules (verifikasi Kebijakan Ketiadaan).
* [[26.1.2 Kemajuan & Statistik|id_id-26.1.2-Advancements]] — Pelacakan statistik asli Minecraft via `Stats.ITEM_PICKED_UP` (verifikasi Kebijakan Ketiadaan).
* [[26.1.2 Konfigurasi & GUI|id_id-26.1.2-Configuration]] — Skema JSON, integrasi GUI Cloth Config v2, dan nilai dasar bawaan dunia baru.

### 💻 Pengembang & Rekayasa Perangkat Lunak
* [[26.1.2 Arsitektur & Target Mixin|id_id-26.1.2-Architecture-and-Mixins]] — Hierarki paket, target Mixin (`ItemEntityMixin`, `HopperBlockEntityMixin`), dan titik injeksi.
* [[26.1.2 Penyiapan & Kompilasi Loom|id_id-26.1.2-Developer-Setup-and-Building]] — Pengaturan JDK 25, perintah build Loom Gradle (`./gradlew build --no-daemon`), dan penerbitan maven lokal.
* [[26.1.2 API & Integrasi Addon|id_id-26.1.2-API-and-Addon-Integration]] — Pola ekstensi dan integrasi API DasikLibrary.
* [[26.1.2 FAQ & Diagnostik|id_id-26.1.2-Troubleshooting-and-FAQ]] — Langkah diagnostik, FAQ despawn, dan tolok ukur kinerja.

---

## 🧭 Kembali ke Hub Pusat
* [[🏠 Kembali ke Portal Pusat|id_id-Home]]
* [[📋 Lihat Matriks Versi Multi-Era|id_id-Version-Compatibility]]
