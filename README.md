# Gochiusa 3D Storytime for Google Antigravity

Paket ini mengikuti format Agent Skills yang didukung Google Antigravity. Skill berisi protokol pembuatan cerita Gochiusa, storyboard 3D anime, arahan akting, prompt gambar, prompt video, dan pemeriksaan kontinuitas.

## Struktur paket

```text
.
├── README.md
└── .agents/
    └── skills/
        └── gochiusa-3d-storytime/
            ├── SKILL.md
            ├── references/
            │   ├── character-and-continuity.md
            │   └── storyboard-and-prompts.md
            └── examples/
                └── episode-request-examples.md
```

## Instalasi workspace/project (direkomendasikan)

1. Unduh dan ekstrak ZIP ini.
2. Salin folder `.agents` dari paket ke folder root proyek/workspace yang dibuka di Antigravity.
3. Pastikan file akhirnya berada di:
   `.agents/skills/gochiusa-3d-storytime/SKILL.md`
4. Buka atau muat ulang workspace Antigravity. Skill akan ditemukan sebagai skill workspace.
5. Panggil secara eksplisit dengan `/gochiusa-3d-storytime`, atau tulis permintaan Gochiusa yang relevan agar agent dapat memilih skill secara otomatis.

Jika proyek sudah memiliki folder `.agents`, gabungkan isinya. Jangan menimpa file skill atau konfigurasi lain yang sudah ada.

## Instalasi global (semua proyek)

Untuk Antigravity App/IDE/CLI pada Windows:

1. Ekstrak ZIP.
2. Salin hanya folder `gochiusa-3d-storytime` dari:
   `.agents/skills/gochiusa-3d-storytime/`
3. Tempel ke:
   `%USERPROFILE%\.gemini\config\skills\`
4. Pastikan file akhirnya berada di:
   `%USERPROFILE%\.gemini\config\skills\gochiusa-3d-storytime\SKILL.md`
5. Muat ulang skill atau mulai percakapan baru. Untuk Antigravity CLI yang masih berjalan, gunakan `/skills reload` jika perintah tersebut tersedia.

Buat folder `skills` jika belum ada. Lokasi global ini membuat skill tersedia lintas workspace pada instalasi Antigravity yang mendukung konfigurasi global.

## Cara menguji

Setelah skill terdeteksi, kirim:

`/gochiusa-3d-storytime Buat episode 1 berdurasi 60 detik tentang Chino dan Cocoa menyiapkan menu baru di Rabbit House. Buat storyboard 3D, dialog Jepang dengan terjemahan Indonesia, dan prompt video per shot.`

Atau tanyakan:

`Apa fungsi skill gochiusa-3d-storytime dan kapan kamu menggunakannya?`

## Catatan

- Paket ini berisi instruksi skill, bukan model 3D, file karakter, plugin video, atau generator gambar/video.
- Pembuatan media tetap bergantung pada model dan tool yang tersedia di Antigravity.
- Prompt produksi ditulis agar dapat dipakai lintas alat. Sesuaikan parameter teknis dengan generator yang digunakan.
- Skill menggunakan referensi visual dari pengguna jika tersedia dan menjaga kontinuitas; ia tidak menjamin hasil generasi identik pada semua model.

## Format dan lokasi resmi

Antigravity mendokumentasikan skill sebagai folder yang memiliki `SKILL.md` dengan YAML frontmatter. Lokasi workspace yang direkomendasikan adalah `.agents/skills/<skill-folder>/`. Lokasi global Antigravity App/IDE/CLI adalah `~/.gemini/config/skills/<skill-folder>/`.

Dokumentasi: https://antigravity.google/docs/skills/
