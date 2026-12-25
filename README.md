# Jadwal Sandbox Otomatis v2 (versi rapat, jeda 7 menit)

> Pakai v2 ini, bukan zip pertama. Perbaikannya: error API sekarang membuat run
> GitHub Actions benar-benar merah (sebelumnya curl tetap hijau walau API menolak),
> tes manual `exec` jalan di jam berapa pun, dan catatan kuota repo private di bawah.

Bot KontrakHub di sandbox InstaBox menyala hampir 24 jam, diatur GitHub Actions.
Sekali setup, sesudah itu berjalan sendiri. Laptop tidak perlu menyala.

## Jadwal harian (WIB)

| Jam | Aksi | Keterangan |
|---|---|---|
| 08.00 | Resume | Sesi pagi mulai |
| tiap 25 menit | Exec health | Sentuhan aktivitas, mencegah idle pause 30 menit |
| 12.02 | Suspend | Jeda 7 menit, timer run reset |
| 12.10 | Resume | Sesi siang-sore, 7 jam 50 menit |
| 20.01 | Suspend | Jeda 7 menit |
| 20.08 | Resume | Sesi malam, 7 jam 52 menit |
| 04.01 | Suspend | Jeda 7 menit |
| 04.09 | Resume | Sesi dini hari |
| 07.53 | Suspend | Jeda 7 menit, lalu resume 08.00 hari baru |

Semua sesi di bawah plafon sekali nyala 8 jam, jadi tidak ada cooldown.
Pesan WhatsApp yang masuk persis saat jeda 7 menit baru diproses sesudah mesin bangun.

## Setup sekali saja

1. Buat API key di dashboard InstaBox, menu **API keys**, scope `machines:write`.
   Key bentuknya `ibk_...`. Jangan kirim key ini ke chat atau commit ke repo.


ibk_63y2wlkbkstv2rzyaqx4rc5wlxbzht6zbfnwpt3poacbhukbuzoa

m_agrjchpa3b3xrp5cnezhjk446m

1. Catat ID mesin sandbox-mu dari dashboard (bentuknya `m_...`).
2. Buat repo GitHub baru, **public**, misalnya `jadwal-sandbox`.
   Alasannya kuota: jadwal ini menjalankan sekitar 66 job per hari, dan job
   private dibulatkan minimal 1 menit, jadi sekitar 1.980 menit per bulan —
   mepet kuota gratis private 2.000 menit dan bisa habis di bulan 31 hari.
   Repo public gratis tanpa kuota itu. API key tetap aman karena disimpan
   sebagai Secret, bukan di kode. Jadwal cron hanya berjalan dari branch
   default (biasanya `main`).
   Salin folder `.github/workflows/jadwal-sandbox.yml` dari paket ini ke repo itu,
   lalu push.
3. Di repo GitHub: **Settings > Secrets and variables > Actions**
   - Tab **Secrets**: tambah `INSTABOX_API_KEY` = API key dari langkah 1.
   - Tab **Variables**: tambah `INSTABOX_MACHINE_ID` = ID mesin dari langkah 2.
5. Tes manual dulu sebelum percaya jadwalnya:
   tab **Actions > Jadwal Sandbox InstaBox > Run workflow**, pilih aksi `resume`,
   lalu cek panel InstaBox berubah Running. Ulangi dengan `exec`, lalu `suspend`.

## SUDAH BISA DIGUNAKAN bila

- Tes manual `resume` membuat panel Running dan WAHA kembali WORKING tanpa scan QR.
- Tes manual `exec` mengembalikan hasil health backend `{"status":"ok"}`.
- Tes manual `suspend` membuat panel Paused.
- Sesudah itu jadwal cron berjalan sendiri tiap hari.

## Catatan jujur

- Cron GitHub Actions kadang telat beberapa menit, terutama jam sibuk.
  Jeda 7 menit bisa menyusut atau melebar sedikit; itu tidak merusak apa pun.
- Exec health singkat dihitung sebagai pemakaian, tetapi perpanjangan batas
  run bisa hanya +30 menit (bila 1–4 menit terpakai dalam 30 menit terakhir),
  bukan selalu +120 menit. Selama exec tiap 25 menit terus jalan, perpanjangan
  itu berulang di tiap batas. Ini belum teruji di akunmu: sesudah sesi pertama
  melewati 2 jam, cek **Max runtime** di panel InstaBox — angkanya harus sudah
  naik dari 2 jam. Kalau tidak naik, kabari Muse sebelum mengandalkan jadwal ini.
- Kalau suatu hari bot tidak membalas, cek tab Actions: run yang gagal
  menunjukkan respons API-nya. Penyebab paling umum: API key salah scope
  atau ID mesin keliru.
- API key ini bisa menyalakan dan mematikan mesinmu. Perlakukan seperti password:
  hanya di GitHub Secrets, tidak di kode, tidak di chat.
