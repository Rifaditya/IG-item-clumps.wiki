# Item Clumps Wiki

🌐 **Languages**: [[🇺🇸 English|id_id-Home]] | [[🇨🇳 简体中文|zh_cn-Home]] | [[🇭🇰 繁體中文|zh_tw-Home]] | [[🇷🇺 Русский|ru_ru-Home]] | [[🇪🇸 Español|es_es-Home]] | [[🇩🇪 Deutsch|de_de-Home]] | [[🇫🇷 Français|fr_fr-Home]] | [[🇧🇷 Português|pt_br-Home]] | [[🇯🇵 日本語|ja_jp-Home]] | [[🇮🇩 Bahasa Indonesia|id_id-Home]] | [[🇰🇷 한국어|ko_kr-Home]]

---


Selamat datang di dokumentasi teknis dan gameplay resmi untuk **Item Clumps** (Koleksi Instant Gratification), dirancang oleh **Dasik (Rifaditya)**.

> 📌 **Pemberitahuan Sumber Repositori**: Dokumentasi di Wiki ini mencerminkan **kondisi kode sumber saat ini di repositori**, yang mungkin mencakup komit terbaru yang belum dirilis atau fitur pengembangan yang mendahului build rilis publik di CurseForge dan Modrinth.

---

## 🧭 Portal Switchboard Multi-Versi

Item Clumps dirancang di seluruh versi target Minecraft khusus. Pilih versi Minecraft target Anda di bawah ini untuk membuka panduan dokumentasinya:

| Versi Minecraft | Era Rilis | Build Didukung | Versi Java | Toolchain Loom | Entri Wiki |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **Minecraft 26.2** | Era Modern Sovereign | `1.0.23+26.2` | Java 25 | Loom 1.15.2 | [[👉 Masuk ke Wiki MC 26.2|id_id-26.2-Home]] |
| **Minecraft 26.1.2** | Era Modern Sovereign | `1.0.4+26.1.2` | Java 25 | Loom 1.15.2 | [[👉 Masuk ke Wiki MC 26.1.2|id_id-26.1.2-Home]] |

---

## ⚡ Filosofi Inti & Arsitektur

Item Clumps termasuk dalam lini desain **Instant Gratification (IG)**. Prinsip utamanya adalah **"Utamakan Kinerja. Bebas Hambatan."**

```
+-------------------------------------------------------------------------+
|                       VANILLA ITEM BEHAVIOR                             |
|  6,400 Cobblestone dropped = 100 Item Entities = Severe Server/FPS Lag  |
+-------------------------------------------------------------------------+
                                     │
                                     ▼ (Item Clumps Transformation)
+-------------------------------------------------------------------------+
|                         ITEM CLUMPS BEHAVIOR                            |
|  6,400 Cobblestone dropped = 1 Mega-Stack Entity = 0 Entity Lag         |
|  - Floating Label: "Cobblestone x6400" (Vanilla Name Tag rendering)    |
|  - Smart Pickup: Feeds into player inventory in standard 64x stacks     |
|  - Hopper Drip: Transfers 1 item per 8 ticks (Vanilla automation parity)|
+-------------------------------------------------------------------------+
```

### Pilar Arsitektur Utama
1. **Agregasi Mega-Stack Agresif**: Batas entitas tanah 64-item dihilangkan. Ribuan item yang jatuh memadat menjadi satu entitas, menghapus beban pemrosesan tick dan rendering.
2. **Arsitektur Murni Sisi-Server**: Berjalan 100% di server logis. Sepenuhnya kompatibel dengan klien vanilla tanpa mod dan tidak memerlukan instalasi apa pun di sisi klien.
3. **Distribusi Inventaris Cerdas**: Saat pemain berjalan di atas kelompok item, item disalurkan secara aman ke dalam inventaris dalam ukuran tumpukan vanilla standar (misal: 64) dengan **nol polusi tag atau NBT kustom**.
4. **Paritas Otomasi & Corong**: Corong menyedot item dari mega-clump pada laju transfer vanilla (2,5 item/detik / 1 item per 8 tick), menjaga keseimbangan otomasi.
5. **Perlindungan Despawn Item Termuda**: Entitas kelompok mewarisi umur dari item termuda, mencegah hilangnya item secara prematur pada farm aktif.
6. **Kompatibilitas Lintas-Mod**: Terintegrasi penuh dengan mod **Magnet** dan **Stack Size Adjuster**.

---

## 📚 Navigasi Global & Sumber Daya

* [[Matriks Kompatibilitas Versi|id_id-Version-Compatibility]]
* [[26.2 Ikhtisar|id_id-26.2-Home]]
* [[26.1.2 Ikhtisar|id_id-26.1.2-Home]]
* [Halaman Platform CurseForge](https://curseforge.com/minecraft/mc-mods/item-clumps)
* [Halaman Platform Modrinth](https://modrinth.com/mod/item-clumps)
* [Repositori Kode Sumber GitHub](https://github.com/Rifaditya/IG-item-clumps)
