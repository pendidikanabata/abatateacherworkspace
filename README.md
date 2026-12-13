# Abata Teacher Workspace

Ruang kerja digital guru Abata Islamic School (RA, SD, SMP): perencanaan pembelajaran, ATP, asesmen, modul ajar, dan rapor dalam satu aplikasi web.

- Website: https://pendidikanabata.github.io/abatateacherworkspace/
- Guru masuk dengan akun Google yang emailnya tercantum di Data Guru.
- Data guru dan siswa tersimpan di Google Firebase (Firestore) milik yayasan, bukan di repository ini.

## Isi repository

| File | Kegunaan |
| --- | --- |
| `index.html` | Seluruh aplikasi (satu file) |
| `vendor/` | Pustaka Firebase 11.10.0 (app, auth, firestore) |

Aturan keamanan database disimpan di Firebase Console (Firestore Database › Rules), tidak di repository ini.
