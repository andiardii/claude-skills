---
name: deskripsi-tiket
description: Tulis deskripsi tiket Jira yang ringkas bergaya Product/Project Manager, hanya berisi Deskripsi dan Goals, sebagai teks siap copy-paste ke kolom Description Jira. Pakai hanya saat user mengetik /deskripsi-tiket atau /deskripsi-tiket <catatan kasar>. Jangan dijalankan otomatis.
disable-model-invocation: true
---

# /deskripsi-tiket — deskripsi tiket ala PM

User butuh isi kolom **Description** tiket Jira yang singkat: orang yang membuka tiket langsung paham *apa* tugasnya, *kenapa* ada, dan *hasil apa* yang dituju. Isinya hanya dua bagian, **Deskripsi** dan **Goals**. Hasilnya cuma teks. Skill ini tidak mengirim apa pun ke Jira dan tidak mengubah file.

## Langkah

1. **Ambil ID tiket dari judul sesi** dengan `mcp__ccd_session_mgmt__get_session` (`session_id: "self"`). Kalau tool belum ter-load, load lewat ToolSearch (`select:mcp__ccd_session_mgmt__get_session`). Judul dianggap ID tiket kalau seluruhnya berpola `<PREFIX>-<nomor>` (mis. `PROFIL-12`). Selain itu, anggap tidak ada ID. Jangan menanyakan ID ke user; ID hanya dipakai untuk konteks, tidak wajib muncul di teks.

2. **Kumpulkan bahan**, dari yang paling diutamakan:
   - Argumen user (`/deskripsi-tiket tambah filter tanggal di laporan absensi`): ini inti tugasnya. Lengkapi dari konteks sesi kalau ada.
   - Tanpa argumen: pakai pekerjaan yang dibahas atau dikerjakan di sesi ini (percakapan, perubahan kode, `git diff`/`git log` di repo yang sedang dipakai kalau relevan).
   - Kalau dua-duanya kosong, minta user menulis satu-dua kalimat tentang tugasnya. Jangan mengarang tugas.

3. **Tulis** memakai template di bawah, dalam bahasa Indonesia yang baku tapi luwes. Template yang sama dipakai untuk fitur, request, maupun bug.
   - **Deskripsi**: satu paragraf, 2–4 kalimat. Masalah atau kebutuhannya, siapa yang terdampak, lalu apa yang dikerjakan secara garis besar. Untuk bug: apa yang salah, kapan terjadi, dan apa yang seharusnya terjadi.
   - **Goals**: 2–5 butir, satu kalimat per butir. Tulis hasil yang dirasakan pengguna atau bisnis, bukan daftar langkah kerja atau skenario tes.
   - Pekerjaan besar tetap sepanjang ini. Gabungkan rincian jadi gambaran umum, jangan mendaftar semua menu, kolom, atau kasus.
   - Jangan menambah bagian lain (Ruang Lingkup, Kriteria Penerimaan, Catatan Teknis, Pertanyaan Terbuka, dan sejenisnya) kecuali user memintanya. Jangan menyelipkan isinya ke Deskripsi atau Goals.
   - Hindari nama file, fungsi, tabel, dan konfigurasi.
   - Jangan mengarang angka, nama klien, tenggat, atau keputusan yang tidak ada di bahan.

4. **Tampilkan hasil** di dalam satu blok kode ```` ```markdown ```` supaya user tinggal klik copy. Editor Jira Cloud mengubah Markdown jadi format saat ditempel. Di luar blok kode cukup satu baris, mis. `Deskripsi untuk PROFIL-12, siap ditempel ke Jira.`

Kalau user minta revisi (lebih singkat, ganti nada, tambah poin), tulis ulang seluruh blok, jangan hanya potongan.

## Template

```markdown
## Deskripsi
<Satu paragraf, 2–4 kalimat.>

## Goals
- <Hasil yang dituju>
- <...>
```

## Contoh

```markdown
## Deskripsi
Laporan absensi saat ini selalu menampilkan seluruh data, sehingga admin harus mencari sendiri catatan pada periode yang dibutuhkan. Tiket ini menambahkan filter rentang tanggal di halaman laporan, yang juga berlaku saat laporan diunduh.

## Goals
- Admin bisa melihat absensi pada periode tertentu tanpa mencari manual.
- Laporan yang diunduh sesuai dengan periode yang dipilih.
- Rekap absensi berkala lebih cepat disiapkan.
```
