### Langkah-Langkah untuk membuat navigasi pada angular sbb:
1. pertama masukkan perintah ng g component pages/praktikum 1 ng g component pages/praktikum 2 ng g component pages/praktikum 3 untuk membuat isi baru pada folder pages yang terdapat pada folder app nya.

![ss1](https://user-images.githubusercontent.com/62319394/78216787-cc77f300-74e4-11ea-95d8-6684f581ca65.png)

2. apabila berkasil, cek isi dari folder pages, akan terdapat praktikum3.component.html, praktikum3.component.scss, praktikum3.component.spec.ts, praktikum3.component.ts.

![ss2](https://user-images.githubusercontent.com/62319394/78216904-1bbe2380-74e5-11ea-89d4-0b0418e02db0.png)

3. Buka app-routing.module.ts, untuk membuat path baru dengan nama praktikum1, praktikum2,& praktikum3. Dan component Praktikum1,2,&3Component.

![ss4](https://user-images.githubusercontent.com/62319394/78217244-dc440700-74e5-11ea-886a-c8d274a3c988.png)

4. Buka app.modules.ts untuk melihat import dan declarations yang telah kita buat

![ss6](https://user-images.githubusercontent.com/62319394/78228356-ca1f9400-74f8-11ea-9d7e-b8f02a6bfab3.png)

5. Bukalah halaman-utama.html, tambahkan bagian yang akan di link kan.

![ss7](https://user-images.githubusercontent.com/62319394/78228604-1f5ba580-74f9-11ea-959c-ccfeb2454d1e.png)

6. Kode menambahkan perintah untuk mengatur tata letak bagian.

![ss8](https://user-images.githubusercontent.com/62319394/78228875-6fd30300-74f9-11ea-9d2d-30a573d5636b.png)

7. Bagian ini membuat bagian “Back” yang berfungsi untuk kembali pada bagian awal.

![image](https://user-images.githubusercontent.com/62319394/78230486-95610c00-74fb-11ea-828b-f7aa1557a9f4.png)

8. Pada bagian ini adalah isi dari sebuah link praktikum, edit sesuai keinginan.

![image](https://user-images.githubusercontent.com/62319394/78230685-deb15b80-74fb-11ea-89bd-3cf3c101f0f0.png)
9. Maka hasilnya seperti dibawah ini, sebelum itu masuk cmd lalu cari posisi file projek kemudian masukkan perintah (ng serve) dan Kemudian open new tab pada browser lalu search localhost:4200 untuk melihat hasil projek yang sudah dibuat.

![ss9](https://user-images.githubusercontent.com/62319394/78230048-03590380-74fb-11ea-80df-05b1f587a0a3.png)
![ss10](https://user-images.githubusercontent.com/62319394/78230285-53d06100-74fb-11ea-98da-a185499253b3.png)