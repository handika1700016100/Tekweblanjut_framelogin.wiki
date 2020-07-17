Pada kesempatan kali ini saya akan membuat Form Login dengan CI

1. kita membuat **database** dahulu.
![1](https://user-images.githubusercontent.com/62321356/87171887-8ad5c000-c2fd-11ea-81b9-f3775645e018.png)

2. Menggunakan aplikasi Visual Studio Code, kita mengedit bagian **App.php**.
![2](https://user-images.githubusercontent.com/62321356/87172169-059edb00-c2fe-11ea-9413-348a67130d49.png)

3. Mengedit bagian **Database.php** 
![3](https://user-images.githubusercontent.com/62321356/87172477-81992300-c2fe-11ea-96a2-4771c2fb7447.png)

4. Mengedit bagian nama file **env** menjadi **.env** dan pada line 17 menjadi **CI_ENVIRONMENT = development**
![4](https://user-images.githubusercontent.com/62321356/87172801-0421e280-c2ff-11ea-80b9-a26a9398f9bb.png)

5. Pada baian **Views** kita membuat folder baru dengan nama **templates** yang berisikan **content.php,footer.php,header.php, wrapper.php.**

![5](https://user-images.githubusercontent.com/62321356/87173707-5dd6dc80-c300-11ea-91a5-2f4e934ea782.png)

6. Menambahkan pada bagian **login.php**
![6](https://user-images.githubusercontent.com/62321356/87174269-1ef55680-c301-11ea-9878-429b3b0aa43b.png)

7. Menambahkan pada bagian **footer.php**
![7](https://user-images.githubusercontent.com/62321356/87174516-7693c200-c301-11ea-85c0-a3547bc225a8.png)

8. Pada bagian **controllers** kita menambahkan file baru bernama **user.php** dan memberinya isi.
![8](https://user-images.githubusercontent.com/62321356/87174862-06397080-c302-11ea-97d8-8e62118c9f30.png)

9. Mengedit dan menambahkan di bagian **content.php,footer.php,header.php, wrapper.php** sbb;
![9](https://user-images.githubusercontent.com/62321356/87176005-a93eba00-c303-11ea-8a9d-21cf5a30449d.png)
![10](https://user-images.githubusercontent.com/62321356/87176010-ab087d80-c303-11ea-81dd-381c37f439f3.png)
![11](https://user-images.githubusercontent.com/62321356/87176012-ac39aa80-c303-11ea-8b77-3d7d563c8e48.png)
![12](https://user-images.githubusercontent.com/62321356/87176017-acd24100-c303-11ea-81c5-be01e0f00228.png)

10. Mengedit bagian Routes.php
![13](https://user-images.githubusercontent.com/62321356/87176295-1baf9a00-c304-11ea-9e49-31f731ce7d86.png)

11. Mengedit bagian **Register.php**
![14](https://user-images.githubusercontent.com/62321356/87176897-f2433e00-c304-11ea-8057-596b4cea80d5.png)

12. Pada bagian **models** menambahkan folder baru yakni **M_User.php** dan memberi isi sbb;
![16](https://user-images.githubusercontent.com/62321356/87177326-a9d85000-c305-11ea-9442-7a9c72baad5d.png)

13. Tampilan akhir 
![uuuuu](https://user-images.githubusercontent.com/62321356/87177699-439ffd00-c306-11ea-9bdf-9008cb971eec.png)
![ppppppp](https://user-images.githubusercontent.com/62321356/87177697-43076680-c306-11ea-9d02-40dd86026c84.png)
![------------](https://user-images.githubusercontent.com/62321356/87177691-413da300-c306-11ea-9013-8c06668669c5.png)

============================= TAMBAHAN ===================================

1. Tambahkan link 'Tambah'  untuk menampilkan form Add Data.
2. Tambahkan peringatan (alert) "Apakah anda yakin untuk menghapus data?" ketika link Delete di klik
seperti pada gambar di attachment.

- Sudah terdapat link **'Tambah'** untuk menampilkan form Add Data.
![1](https://user-images.githubusercontent.com/62321356/87789961-0ab5da00-c86a-11ea-95bd-fc15242de5a1.png)

- Sudah terdapat peringatan **(alert)** "Apakah anda yakin untuk menghapus data?" ketika link Delete di klik.
![2](https://user-images.githubusercontent.com/62321356/87789953-08538000-c86a-11ea-8eda-89302a8ea682.png)

- Data sudah dapat ditambahkan.
![3](https://user-images.githubusercontent.com/62321356/87789958-0a1d4380-c86a-11ea-8ccd-c458f3f809a5.png)


============================= LANGKAH - LANGKAH ===================================

- Menambahkan file baru **User_login.php** di dalam folder **Controllers**.
![4](https://user-images.githubusercontent.com/62321356/87792530-35a22d00-c86e-11ea-9ea9-2c80c7b3c172.png)

- Menambahkan file baru **User_model.php** di dalam folder **Models**.
![5](https://user-images.githubusercontent.com/62321356/87792546-3a66e100-c86e-11ea-87f5-e26c02d77c82.png)

- Menambahkan file baru **User_view.php** di dalam folder **Views**.
![6](https://user-images.githubusercontent.com/62321356/87792549-3d61d180-c86e-11ea-8333-6d1ec68b1635.png)

- MengEdit bagian **login.php** pada folder **Views** pada line (77) dengan memasukan **user_login/index**.
![7a](https://user-images.githubusercontent.com/62321356/87792557-3f2b9500-c86e-11ea-8107-7a80c600ad44.png)














