Pertama pastikan anda sudah install aplikasi node.js

Kemudian buka CMD dan tuliskan "ng new buku-alamat"
![](https://user-images.githubusercontent.com/62317016/79581333-7fa33780-80f4-11ea-9fa6-60fe95e36187.png)

Jika sudah kemudian tuliskan "ng serve"
![](https://user-images.githubusercontent.com/62317016/79581336-80d46480-80f4-11ea-8d2e-4aa82bf102a0.png)

Kemudian buka browser anda dan tuliskan "localhost:4200"

Kemudian memasangkan template, dengan menuliskan "ng add @angular/material"
![](https://user-images.githubusercontent.com/62317016/79581342-8336be80-80f4-11ea-9370-8e2c755024e8.png)

Memasang beberapa komponen UI kedalam aplikasi. Dengan Memasukkan modul komponen Material Desain kedalam modul "app.module.ts" Buka file "app.module.ts" dan import modul maerial desain
![](https://user-images.githubusercontent.com/62317016/79581347-83cf5500-80f4-11ea-9b7d-d2c01fc546b7.png)

Kemudian Memasukkan komponen desain pada app.component.html
![](https://user-images.githubusercontent.com/62317016/79581351-8631af00-80f4-11ea-979e-b45cc4734910.png)

Tambahkan CSS pada file app.component.css dengan kode berikut 
![](https://user-images.githubusercontent.com/62317016/79581354-86ca4580-80f4-11ea-827b-8f8c8457a004.png)

Tambahkan modul komponen Button pada app.module.ts
![](https://user-images.githubusercontent.com/62317016/79581357-8762dc00-80f4-11ea-92e2-5625570b78a3.png)

Tambahkan button pada app.component.html didalam Toolbar
![](https://user-images.githubusercontent.com/62317016/79581362-88940900-80f4-11ea-9d41-4a8d9e7f80c5.png)

Masukkan komponen Card, List, dan Icon kedalam app.module.ts
![](https://user-images.githubusercontent.com/62317016/79581367-892c9f80-80f4-11ea-80a1-b30a3a4ad961.png)

Buat desain card pada app.component.html. Gambar pada matListAvatar mengarah pada folder src/assets. Oleh sebab itu Anda perlu menambahkan gambar dengan nama avatar.png agar gambar tersebut muncul sebagai avatar pada list yang dibuat.
![](https://user-images.githubusercontent.com/62317016/79581370-8a5dcc80-80f4-11ea-98ee-7409482204cc.png)

![](https://user-images.githubusercontent.com/62317016/79581374-8af66300-80f4-11ea-816f-d0dbc6479811.png)

Tambahkan CSS pada app.component.css. CSS .container akan membuat tampilan card memiliki batas 100px di kanan dan kiri serta batas 50px di atas dan bawah.
![](https://user-images.githubusercontent.com/62317016/79581376-8b8ef980-80f4-11ea-9d3c-bef2d1e7caf4.png)

Kemudian membuat list menu. Tambahkan kode pada bagian berikut ini Pada app.module.ts.
![](https://user-images.githubusercontent.com/62317016/79581380-8cc02680-80f4-11ea-9498-9387982e9a85.png)

Tuliskan juga pada app.component.html
![](https://user-images.githubusercontent.com/62317016/79581382-8df15380-80f4-11ea-9957-d1c0f36dc5fa.png)

Kemudian menambahkan dialog. Tambahkan modul MatDialog, MatFormField, dan MatInput pada app.module.ts
![](https://user-images.githubusercontent.com/62317016/79581386-8f228080-80f4-11ea-8cb4-772545a4c9af.png)

Membuat Component baru untuk membuat desain dialog. Melalui terminal,tuliskan perintah berikut. " ng generate component tambah-alamat"
![](https://user-images.githubusercontent.com/62317016/79581392-9053ad80-80f4-11ea-9000-566a5d8f3a83.png)

Membuat desain HTML untuk menambahkan alamat baru. Pada file tambah-alamat/tambah-alamat.component.html buatlah kode HTML berikut
![](https://user-images.githubusercontent.com/62317016/79581397-9184da80-80f4-11ea-926c-3040f8e1386a.png)

Menambahkan perintah untuk menampilkan dialog dengan cara menambahkan kode pada file app.component.ts.
![](https://user-images.githubusercontent.com/62317016/79581403-921d7100-80f4-11ea-81de-dbfc92bd21b0.png)

Tambahkan perintah (click)="tambahAlamat()" pada file app.component.html
Hasilnya akan begini
![](https://user-images.githubusercontent.com/62317016/79581406-934e9e00-80f4-11ea-91aa-3fb8cf5bdabe.png)

Buatlah komponen baru dengan menuliskan perintah berikut ini pada terminal : ng generate component detail-alamat

Tambahkan kode HTML berikut ini pada detail-alamat.component.html:
![](https://user-images.githubusercontent.com/62317016/79581417-99dd1580-80f4-11ea-885c-1ea94b7e93d7.png)

Tambahkan juga komponen DetailAlamatComponent pada app.component.ts dan buat juga fungsi untuk membuka dialog.
![](https://user-images.githubusercontent.com/62317016/79581413-977abb80-80f4-11ea-8246-0303c22ee173.png)

Kemudian panggil fungsi detailAlamat() melalui tombol DETAIL pada list menu.

Mengunduh file dari repositori github https://github.com/faridsurya/restapi_codeigniter3. Ekstraksi file aplikasi dan pindahkan pada folder htdocs pada XAMPP. Ubah nama folder menjadi rest-api.
![](https://user-images.githubusercontent.com/62317016/79581429-9c3f6f80-80f4-11ea-89f2-0dcff4e00630.png)
![](https://user-images.githubusercontent.com/62317016/79581435-9d709c80-80f4-11ea-8d75-fb353632bc91.png)

Berikutnya adalah membuat api.service.ts dengan menjalankan perintah berikut ini melalui terminal. " ng g service api"
![](https://user-images.githubusercontent.com/62317016/79581440-9f3a6000-80f4-11ea-8034-2fa710a15fe8.png)

Perintah ng g service api akan menciptakan dua file yaitu api.service.spec.ts dan api.service.ts. Tuliskan kode berikut ini pada file api.service.ts.
![](https://user-images.githubusercontent.com/62317016/79581445-a1042380-80f4-11ea-97b1-255322c0cd57.png)

Setelah itu, memanggil data pada server melalui komponen app.component.ts. Tambahkan kode berikut ini pada file app.component.ts.
![](https://user-images.githubusercontent.com/62317016/79581446-a2cde700-80f4-11ea-85dd-97d93f567ad1.png)

Jalankan aplikasi Angular dan periksa halaman console pada browser. Fokus pada bagian Network dan perhatikan gambar berikut:
![](https://user-images.githubusercontent.com/62317016/79581466-a7929b00-80f4-11ea-99ac-0d5adc728ea9.png)

Membuat Mysql database. Untuk melakukan hal ini, buatlah data dummy pada Mysql database. Buka aplikasi Phpmyadmin melalui browser dengan alamat localhost/phpmyadmin. Buatlah database baru dengan nama buku_alamat.
![](https://user-images.githubusercontent.com/62317016/79588259-d9f4c600-80fd-11ea-96a7-b36e8fffa75f.png)

Buka file pada application/config/database.php dan isikan buku_alamat pada atribut database sesuai dengan nama database yang sudah kita buat pada langkah pertama.
![](https://user-images.githubusercontent.com/62317016/79581458-a5c8d780-80f4-11ea-9bcf-9e5f4efc2152.png)

Semua fungsi CRUD pada aplikasi Angular sudah tersedia. Tahap terakhir adalah mendistribusikan aplikasi Angular agar dapat dijalankan pada browser. Jalankan perintah berikut ini:
![](https://user-images.githubusercontent.com/62317016/79581528-b8431100-80f4-11ea-8e62-58a836c95c15.png)

Pindahkan isi folder tersebut pada folder htdocs pada Xampp. Pastikan nama folder pada htdocs adalah buku-alamat. Akses melalui browser dengan alamat localhost/buku-alamat.
![](https://user-images.githubusercontent.com/62317016/79581545-bb3e0180-80f4-11ea-81d8-793fba68b3c1.png)

dan beginilah hasilnya
![](https://user-images.githubusercontent.com/62317016/79581549-bd07c500-80f4-11ea-8299-15d93a13aca7.png)


Kesulitan dalam mengerjakan tugas ini adalah materi yang lumayan banyak, rumit banyak eror dan harus screenshot setiap langkah, karena di setiap beberapa langkah ada kegagalan/eror maka saya sering lupa untuk screenshot beberapa langkah dan hal tersebut mengganggu pekerjaan saya, oleh karena itu saya cuma screenshot beberapa gambar saja