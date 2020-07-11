

# Berikut Ini Adalah Cara Membuat Form Login dengan CI (CodeIgniter)


***
**Sebelum membuat, nyalakan XAMPP. Jika XAMPP tidak dinyalakan maka program tidak bisa jalan**
![1](https://user-images.githubusercontent.com/62319228/87219312-3b86a280-c384-11ea-9343-cd68c7f68dd6.png)

**codeigniter digoogle, pilih codeigniter 4.**
![2](https://user-images.githubusercontent.com/62319228/87219310-39bcdf00-c384-11ea-9a5b-4ecc9feb32bd.png)

**Jika sudah download, ekstrak dan pindahkan pada folder xampp>htdocs dan rename nama projeknya. Saya beri nama FormLogin**
![3](https://user-images.githubusercontent.com/62319228/87219317-43464700-c384-11ea-8170-bcc77a777a91.png)

![4](https://user-images.githubusercontent.com/62319228/87219318-45a8a100-c384-11ea-8452-45f14466f999.png)

**Lalu buat database dengan cara masukan pencarin localhost/xampp klik parent directory lalu klik php my admin**
![5](https://user-images.githubusercontent.com/62319228/87219320-46d9ce00-c384-11ea-9df2-8ed378c81ac4.png)

**isikan username atau email dan password pada tabel database untuk bisa login**
![6](https://user-images.githubusercontent.com/62319228/87219322-49d4be80-c384-11ea-814b-946df8e4ae19.png)

**Ketika sudah membuat database kita buka folder projek kita. Saya menggunakan notepad++**
![7](https://user-images.githubusercontent.com/62319228/87219323-4b05eb80-c384-11ea-9dd7-21d88ceae4bc.png)

**Koneksikan ke codeIgniternya dengan membuka app > config > file database.php lalu kita masukan nama file database tadia ke file database.php.**
![8](https://user-images.githubusercontent.com/62319228/87219324-4ccfaf00-c384-11ea-919a-a6a4e22ca890.png)

**buka folder controllers lalu buat 2 file baru dengan nama login.php dan user.php yang berguna untuk mengontrol tampilan login.**
![9](https://user-images.githubusercontent.com/62319228/87219326-4e00dc00-c384-11ea-91f1-2bdb6de57ffa.png)

![10](https://user-images.githubusercontent.com/62319228/87219327-4f320900-c384-11ea-8578-16a3d4bf7c0a.png)

**Selanjutnya, buka folder view dan buat 2 file baru dengan nama user_form.php dan user_view.php yang nantinya berguna untuk membuat tampilan tersebut.**
 ![11](https://user-images.githubusercontent.com/62319228/87219329-4fca9f80-c384-11ea-92b4-8c19a35c4463.png)

**File user_view.php ini yang akan ditampilkan pada tampilan home setelah kita**
![12](https://user-images.githubusercontent.com/62319228/87219330-50633600-c384-11ea-8b45-ac30254752a4.png)

**buka folder models dan buat file M_user untuk membuat modelling pada email dan password pada login form nanti.**
![13](https://user-images.githubusercontent.com/62319228/87219332-50fbcc80-c384-11ea-8944-464961a6f6a2.png)

**Saatnya kita coba untuk menjalankan projek**
Buka CMD lalu ketik perintah seperti dibawah ini
c:/xampp/php/php spark serve lalu akan muncul localhost project

**terdapat perintah untuk mengupdate php xampp karena disini php pada xampp saya masih versi 7.1 jadi harus di update terlebih dahulu**
![14](https://user-images.githubusercontent.com/62319228/87219333-522cf980-c384-11ea-94ba-f4cd9d5dff75.png)

**Setelah update php xampp ke 7.3 maka akan keluar alamat localhost** 
![15](https://user-images.githubusercontent.com/62319228/87219335-52c59000-c384-11ea-913f-c4a744abe0e3.png)

**Setelah itu salin alamat localhost ke crome lalu buka dengan menambahkan /login pada locallhost yang nantinya akan langsung muncul tampilan login seperti gambar di bawah.**
![16](https://user-images.githubusercontent.com/62319228/87219337-53f6bd00-c384-11ea-95c4-e43f68b1efc3.png)

**Jika kita salah dalam melakukan login maka hasilnya seperti ini**
![17](https://user-images.githubusercontent.com/62319228/87219316-3fb2c000-c384-11ea-8257-2984d79a5686.png)

**Langkah terakhir push code ke github.caranya buka folder projek kita tadi lalu klik kanan > klik git bash**
![18](https://user-images.githubusercontent.com/62319228/87219514-1430d500-c386-11ea-8f12-c6bf85be5234.png)

 **Selanjutnya ketik perintah seperti dibawah ini**
![19](https://user-images.githubusercontent.com/62319228/87219516-16932f00-c386-11ea-8150-426aa00c16e4.png)
![20](https://user-images.githubusercontent.com/62319228/87219518-172bc580-c386-11ea-827a-5df1fbe0fe22.png)
![21](https://user-images.githubusercontent.com/62319228/87219519-17c45c00-c386-11ea-96ef-c0ad3d65885d.png)

**TERIMAKASIH,MOHON MAAF KARENA TERKENDALA WAKTU MASIH SANGAT BANYAK KEKURANGAN**
