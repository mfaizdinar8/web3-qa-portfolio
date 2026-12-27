# Minggu 1 — Test Plan JSONPlaceholder

Tanggal: 27 Desember 2026
Objek: https://jsonplaceholder.typicode.com (API latihan publik, gratis)
Ruang lingkup: endpoint /posts, /users, /comments. Di luar lingkup: autentikasi (tidak ada), beban/kinerja, keamanan.
Catatan: Project 03 di repo ini sudah menguji JSONPlaceholder dengan Postman (15 test cases, 48 assertions, 27 November 2026). File ini adalah test plan Minggu 1 roadmap THINK-CREATE-MANAGE-GROW dan tidak menggantikan Project 03.

## 15 Test Cases

| # | Skenario | Expected | Actual | Status |
|---|----------|----------|--------|--------|
| 1 | GET /posts/1 | 200 | 200 | VERIFIED |
| 2 | GET /posts/9999 | 404 | 404 | VERIFIED |
| 3 | GET /users/1 | 200 | 200 | VERIFIED |
| 4 | GET /comments?postId=1 | 200 | 200 | VERIFIED |
| 5 | POST /posts data valid | 201, id 101 | 201, id 101 | VERIFIED |
| 6 | GET /posts | 200, 100 item | belum dijalankan | NOT VERIFIED |
| 7 | GET /posts/0 | 404 | belum dijalankan | NOT VERIFIED |
| 8 | GET /posts/abc | 404 | belum dijalankan | NOT VERIFIED |
| 9 | PUT /posts/1 | 200 | belum dijalankan | NOT VERIFIED |
| 10 | PATCH /posts/1 | 200 | belum dijalankan | NOT VERIFIED |
| 11 | DELETE /posts/1 | 200 | belum dijalankan | NOT VERIFIED |
| 12 | POST /posts body kosong | dicatat apa adanya | belum dijalankan | NOT VERIFIED |
| 13 | GET /users/9999 | 404 | belum dijalankan | NOT VERIFIED |
| 14 | GET /posts/1/comments | 200 | belum dijalankan | NOT VERIFIED |
| 15 | GET /tidakada | 404 | belum dijalankan | NOT VERIFIED |

## Review dan pemeriksaan ulang
- Cakupan positif dan negatif sudah ada. Kekurangan: validasi tipe data, Content-Type salah, konsistensi skema respons; kandidat Minggu 2.
- JSONPlaceholder tidak menyimpan POST/PUT/DELETE permanen; perilaku terdokumentasi, bukan bug.

## Checklist Minggu 1
- [x] Pilih website/API
- [x] Baca dokumentasi dan ruang lingkup
- [x] Minimal 15 test cases
- [x] Jalankan pengujian mandiri (5 VERIFIED, 10 NOT VERIFIED)
- [x] AI review test cases
- [x] Periksa ulang masukan AI
- [x] Simpan hasil dan bukti di GitHub
