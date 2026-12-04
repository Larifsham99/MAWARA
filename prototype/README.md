# Mawar Ikhlas — Magic Wedding Invitation (Prototaip Visual)

Tema pertama: **Malay Royal Songket**. Ini prototaip visual sahaja: tiada backend, pangkalan data atau pembayaran.

## Cara buka
Buka `prototype/index.html` terus dalam pelayar (Chrome/Safari/Firefox, telefon atau desktop). Tiada build atau pemasangan diperlukan.

- `index.html?scene=5` membuka terus scene tertentu (1–8).
- Bar "SCENE 1–8" di bawah ialah navigasi prototaip untuk menguji setiap scene.
- Kekunci ← / → juga menukar scene di desktop.

## Teknologi
HTML + CSS 3D transforms + Canvas 2D (partikel & kelopak) + SVG (watak, istana, corak songket) + Web Audio API (muzik). Sifar dependency; satu-satunya sumber luar ialah Google Fonts (ada fallback).

## Scene
1. **Magical Introduction**: sampul ungu songket terapung, partikel emas, "Sentuh Untuk Membuka".
2. **Magic Wax Seal**: kamera mendekat, cop lilin "F&A" retak bercahaya, pecah dua, partikel meletus, penutup sampul terbuka (3D).
3. **Grand Reveal**: kad keluar daripada sampul, kamera "dolly" ke hadapan, nama ditulis huruf demi huruf. Muzik bermula selepas sentuhan pertama.
4. **Royal Wedding World**: taman istana berlapis (parallax tetikus/giroskop), sinar cahaya volumetrik, gerbang songket, tanglung berayun, kelopak bunga, pasangan pengantin dengan kain bergerak lembut.
5. **Wedding Details**: nama, ibu bapa, tarikh, masa, lokasi, butang Google Maps, countdown langsung.
6. **Interactive RSVP**: Ya hadir / Maaf tidak dapat hadir, nama, bilangan tetamu (disimpan dalam `localStorage` sahaja).
7. **Wishing Wall**: hantar ucapan, dipaparkan sebagai kad krim berbingkai songket.
8. **Grand Finale**: pasangan dilihat dari belakang berjalan menuju istana, cahaya keemasan memenuhi skrin, ucapan terima kasih dan butang "Ulang Pengalaman".

## Placeholder (bukan aset akhir)
- **Watak pengantin**: ilustrasi vektor SVG ringkas, bukan model 3D atau ilustrasi profesional.
- **Istana, gerbang, taman**: siluet SVG bergaya; bukan seni bina terperinci atau render 3D.
- **"3D"**: kedalaman dicipta melalui lapisan parallax 2.5D dan CSS 3D (sampul), bukan enjin WebGL.
- **Muzik**: skor ambien yang dijana kod (Web Audio), bukan rakaman muzik sebenar.
- **Data majlis** (nama, tarikh, lokasi, ibu bapa, ucapan contoh): rekaan semata-mata.
- **RSVP & ucapan**: disimpan dalam pelayar sahaja.

---

# Tema 2: Glasshouse 3D (Motion Video)

Buka `prototype/glasshouse.html` (perlu `vendor/three-r147-bundle.js` dalam folder yang sama).

**Teknologi:** Three.js r147 (WebGL, disimpan setempat dalam `vendor/`, lesen MIT) + UnrealBloom + ACES tone mapping. Dunia 3D sebenar dibina secara prosedur: rumah kaca gaya Victoria (rangka besi, bumbung lengkung kaca, kipas cahaya), lorong, 96 kerusi, pelamin dengan gerbang bunga, wisteria tergantung, candelier, lampu tali, pokok palma, taman luar dengan tanglung dan kunang-kunang, langit senja dan bulan.

**Pengalaman "filem":**
1. Skrin mula: kamera dron mengelilingi rumah kaca, butang "Mainkan Jemputan".
2. Filem 46 saat dengan kamera berskrip: dron mendekat → pintu kaca terbuka → dolly menyusuri lorong → orbit pengantin di pelamin → crane ke bumbung kaca → berhenti di pelamin. Bar letterbox, tajuk sinematik, butang main/jeda, garis masa boleh diseret, "Langkau".
3. Mod jemputan: panel kaca kabur (Butiran + countdown + Google Maps / RSVP / Ucapan); seret skrin untuk memusing kamera.
4. Penutup (18 saat): pasangan berjalan dari pelamin keluar ke taman, kamera mengikut dari belakang, cahaya emas memenuhi skrin, ucapan terima kasih.

Parameter ujian: `?t=28` (lompat ke saat tertentu), `?mode=invite`, `?mode=finale`, `&pause`.
Butang HD/LITE menukar kualiti (bloom & resolusi) untuk telefon perlahan.

**Placeholder:** pengantin ialah ilustrasi 2D pada papan (billboard) dalam dunia 3D, bukan model 3D. Bunga ialah sfera ringkas berinstans. Seni bina rumah kaca dibina daripada bentuk asas, bukan model GLTF. Muzik dijana kod.
