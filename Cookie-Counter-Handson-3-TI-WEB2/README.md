Eksperimen 1 <br>
sessionTest: hilang <br>
persistentTest: ada <br>

Eksperimen 2
| Halaman                     | cookieRoot | cookieAdmin  |
| --------------------------- | -----------| -----------  |
| /index.html                 | muncul     | tidak muncul |
| /admin/index.html           | muncul     | muncul       |
| /admin/dashboard/index.html | muncul     | muncul       |

Cookie dengan Path=/admin akan dikirim ke:
- /admin ✓
- /admin/dashboard ✓
- /profile ✗
- / ✗

Eksperimen 3 <br>
Cookie Secure tersimpan di localhost HTTP? Ya <br>
Mengapa bisa tersimpan? Karena browser modern memberikan pengecualian khusus untuk localhost atau 127.0.0.1 agar developer bisa mengetes fitur keamanan tanpa harus setup SSL/HTTPS yang ribet di komputer sendiri. Jika di website asli, ini pasti ditolak jika tidak pakai HTTPS. <br>

**Pertanyaan Refleksi** <br>
Jawab pertanyaan berikut di bagian "Catatan Eksperimen":
1. **Mengapa session cookie (tanpa Max-Age) berguna untuk login?**
Jawaban: Karena session cookie otomatis terhapus saat pengguna menutup browser. Ini meningkatkan keamanan, terutama jika pengguna lupa logout di warnet atau kampus. Saat browser ditutup, sesi login hilang, sehingga orang berikutnya tidak bisa mengakses akun tersebut.

2. **Jika kamu membuat aplikasi e-commerce, atribut apa yang akan kamu gunakan untuk cookie session ID? Jelaskan alasannya.**
Jawaban: Aku akan menggunakan atribut
HttpOnly dengan alasan agar session ID tidak bisa dicuri oleh script jahat (serangan XSS).
Secure dengan alasan agar cookie hanya dikirim lewat jaringan terenkripsi (HTTPS), mencegah pencurian data di WiFi publik.
SameSite=Strict/Lax dengan alasan untuk mencegah serangan CSRF (orang lain membuatkan request palsu atas nama kita).
Max-Age dengan alasan jika ada fitur "Keep me signed in", set Max-Age panjang (misal 30 hari). Jika tidak, kosongkan agar jadi session cookie.

3. **Apa risiko keamanan jika cookie session TIDAK menggunakan HttpOnly?**
Jawaban: Risikonya adalah serangan Cross-Site Scripting (XSS). Jika website memiliki celah keamanan yang memungkinkan hacker menyuntikkan kode JavaScript, hacker bisa menulis document.cookie untuk membaca session ID pengguna dan mengirimkannya ke server hacker. Dengan session ID itu, hacker bisa membajak akun pengguna.

4. **Kapan sebaiknya menggunakan Expires vs Max-Age?**
Jawaban: Sebaiknya selalu prioritaskan Max-Age karena lebih modern dan tidak terpengaruh oleh jam komputer pengguna yang mungkin salah (misal jam komputer user telat 1 jam). Gunakan Expires hanya untuk kompatibilitas dengan browser yang sangat tua (seperti Internet Explorer) yang tidak mendukung Max-Age.

5. **Apa yang terjadi jika Domain cookie di-set ke `.example.com`?**
Jawaban: Cookie tersebut akan bisa diakses oleh example.com DAN semua subdomain-nya. Contohnya Cookie akan terbaca di www.example.com, blog.example.com, shop.example.com, dll. Ini berguna untuk fitur Single Sign-On (login sekali bisa akses semua layanan di subdomain berbeda).