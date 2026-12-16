# Rapat Bidang Pendidikan & TPQ Al-Hikmah

- **Tanggal:** Selasa, 15 Desember 2026, ba'da Isya
- **Tempat:** Takmir Masjid Jami' Al-Hikmah, Perumda Deket Permai, Lamongan
- **Bahan presentasi:** [Rapat-Bidang-Pendidikan-TPQ-Al-Hikmah-15-Des-2026.pptx](Rapat-Bidang-Pendidikan-TPQ-Al-Hikmah-15-Des-2026.pptx)
- **Peserta (8 orang):**
  1. KH Khoirul Anam
  2. H. Tri Joko
  3. H. Kholil
  4. Ust. Kholil
  5. Ustdzh. Uswatun
  6. M Roziq Rizal
  7. H. Ichwanudin
  8. H. Daim
- **Status:** hasil rapat sudah diisi (16 Des 2026); penanggung jawab belum ditentukan di rapat

## Ringkasan keputusan

| # | Topik | Keputusan | Penanggung jawab | Tenggat |
|---|---|---|---|---|
| 1 | Diklat metode An-Nahdliyah | Dilaksanakan Januari 2027, diusahakan Sabtu–Minggu, di TPQ lantai 2, peserta seluruh asatidz dan anggota divisi. Biaya diklat mandiri ditanyakan dulu ke koordinator kecamatan Lamongan | Belum ditentukan | Januari 2027 |
| 2 | Sistem TPQ & Madin baru | Digitalisasi berbasis web dan aplikasi Android (Play Store), empat role, di cloud server sementara milik pribadi Rizal; pengisian administratif oleh TU | Rizal (sistem) | Menunggu TU |
| 3 | Rekrutmen TU | Segera. Dua jalur: open recruitment dengan flyer, dan sowan KH Muhaimin | Belum ditentukan | Segera |
| 4 | Jadwal piket bidang | Piket untuk tugas administratif dinilai kurang efektif; prioritasnya mencari TU dulu | - | - |
| 5 | Program donatur | Dijalankan setelah sistem berjalan beberapa minggu/bulan | Belum ditentukan | Setelah sistem berjalan |
| 6 | Kurikulum Madin & pengajar | Belum ada poin hasil rapat | - | - |
| 7 | Pertemuan rutin | Divisi TPQ dan pendidikan bertemu tiap bulan untuk update progress dan evaluasi | Belum ditentukan | Bulanan |

## 1. Diklat metode An-Nahdliyah

- Perihal biaya diklat mandiri ditanyakan ke **koordinator kecamatan Lamongan**.
- **Waktu:** bulan Januari 2027, diusahakan hari Sabtu atau Minggu.
- **Tempat:** TPQ lantai 2.
- **Peserta:** seluruh asatidz yang ada sekarang (existing), proyeksi asatidz, dan semua anggota divisi pendidikan dan TPQ.

## 2. Sistem TPQ & Madin yang baru

- Sistem berupa digitalisasi **berbasis web dan aplikasi mobile Android**; aplikasi Android akan diunggah ke Play Store.
- **Role yang berwenang masuk aplikasi:** asatidz, pengurus, TU, dan wali santri.
- Tiap role punya **tampilan berbeda** sesuai kebutuhannya:
  - Asatidz: memasukkan perkembangan pembelajaran santri.
  - Wali santri: melihat perkembangan santri (anaknya).
  - TU dan pengurus: mengakses semuanya (super user).
- Aplikasi memakai **cloud server**. Untuk sementara memakai server pribadi Rizal sampai petugas TU direkrut.
- **Pengisian administratif dilakukan oleh petugas TU.**

## 3. Rekrutmen TU

Rekrutmen TU dilakukan segera. Untuk sementara didalami dengan dua cara:

1. Open recruitment memakai flyer.
2. Matur/sowan langsung ke KH Muhaimin, barangkali beliau punya pandangan santri yang sesuai kebutuhan TU.

**Requirement TU:**

1. Bisa mengaji.
2. Bisa bersih-bersih dan melakukan tugas marbot, serta bisa berkomunikasi dengan Mas Kholil yang menjadi senior.
3. Bisa menangani administrasi TU TPQ.
4. Paham IT (opsional, karena nanti bisa dibimbing Rizal).

## 4. Jadwal piket bidang

Piket bidang pendidikan untuk tugas administratif dirasa **kurang efektif**. Prioritasnya adalah mencari TU terlebih dahulu. Jadwal piket per hari tidak disusun.

## 5. Program donatur

Program donatur dijalankan setelah sistem benar-benar berjalan, setidaknya beberapa minggu atau bulan.

## 6. Kurikulum Madin & pengajar

Belum ada poin hasil rapat untuk topik ini. Bahannya ada di slide 11–13 pada bahan presentasi (rintisan 11 santri, soft launch Maret 2027).

## 7. Pertemuan rutin

Divisi TPQ dan pendidikan mengadakan **pertemuan rutin setiap bulan** untuk update progress agar timeline proyek berjalan sesuai rencana, sekaligus evaluasi.

## Tindak lanjut

- [ ] Tanyakan biaya diklat mandiri ke koordinator kecamatan Lamongan
- [ ] Tetapkan tanggal diklat (Januari 2027, Sabtu/Minggu) dan umumkan ke peserta
- [ ] Buat flyer open recruitment TU
- [ ] Sowan ke KH Muhaimin soal calon TU
- [ ] Tetapkan penanggung jawab rekrutmen TU, diklat, dan program donatur (belum ada nama di rapat)
- [ ] Jadwalkan pertemuan rutin bulanan divisi TPQ dan pendidikan
- [ ] Bahas topik kurikulum Madin dan pengajar di pertemuan berikutnya

## Catatan untuk pengembangan sistem

Dua hal dari hasil rapat yang perlu dicek terhadap sistem yang sekarang (lihat `api-contract.md` di repo `yayasanpendidikanalhikmah-web-app`):

- Rapat menyebut pengurus dan TU sebagai super user. Di sistem sekarang Admin/TU bisa mengisi semua data, sedangkan Pengawas hanya melihat. Perlu dipastikan pengurus dipetakan ke role yang mana.
- Rapat tidak memasukkan piket sebagai role. Di sistem sekarang ada role Piket (absensi ustadz); perlu diputuskan apakah absensi ustadz dicatat TU.
