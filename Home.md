Langkah-Langkah :

Bagian 1 membuat front end (angular)

Untuk membuat front end kita mulai dari membuat beberapa halaman/component pada angular kemudian membuat tampilan atau UI desainnya.
1. Membuat component login dan tamu
Komponen yang kita buat ini digunakan sebagai halaman utama aplikasi, untuk membuatnya masuk ke folder project, kemudian ketikkan perintah berikut:
![1](https://user-images.githubusercontent.com/62321656/88641262-27afa000-d0e9-11ea-8406-caebb3aacfe5.jpg)

Maka akan tercipta dua buah folder untuk komponen login dan tamu.
![2](https://user-images.githubusercontent.com/62321656/88641321-372ee900-d0e9-11ea-91f4-03917ca7c0c4.jpg)

2. Menginstall material desain
Untuk membuat tampilan dari aplikasi kita perlu menginstallnya dulu dengan perintah berikut.
![3](https://user-images.githubusercontent.com/62321656/88641048-e15a4100-d0e8-11ea-8808-f6cb88392014.jpg)

Kemudian buat folder material di dalam folder app, lalu di folder material tersebut kita buat sebuah file dengan nama material.ts untuk memasukkan beberapa komponen material angular, sesuaikan menjadi seperti ini.
![4](https://user-images.githubusercontent.com/62321656/88641060-e4edc800-d0e8-11ea-9b7a-c24949848a5c.jpg)

Kemudian buka app.module.ts dan tambahkan module material desain yang sudah kita buat.
![5](https://user-images.githubusercontent.com/62321656/88641075-e8814f00-d0e8-11ea-94d0-adfafee37488.png)

3. Mengatur routing
Untuk memudahkan navigasi antar halaman maka kita perlu untuk mengatur routingnya.
Buka app-routing.module.ts kemudian import LoginComponent dan TamuComponent lalu tambahkan objek route di dalam Routes sehingga menjadi seperti ini.
![6](https://user-images.githubusercontent.com/62321656/88641097-ecad6c80-d0e8-11ea-9f05-c2fa0a7bbd20.png)
Jadi ketika path nya kosong misal localhost, maka akan redirect otomatis ke localhost/login.

4. Membuat desain UI halaman utama
dibagian ini buat desain tampilan untuk halaman utama, login, dan juga tamu.
Pertama buka app.component.html hapus semua kode yang ada kemudian tambahkan sebuah toolbar.
![7](https://user-images.githubusercontent.com/62321656/88640777-87f21200-d0e8-11ea-9b8f-27a429ff7ec9.png)

router-outlet kita gunakan untuk menampung atau menampilkan halaman yang sudah kita routing.
Lanjut ke file login.component.html kita akan membuat tampilan form login sederhana, kodenya adalah berikut.
![8](https://user-images.githubusercontent.com/62321656/88640802-8e808980-d0e8-11ea-8862-4ac297dbdbf8.png)

tambahkan css pada login.component.css dengan kode css berikut.
![9](https://user-images.githubusercontent.com/62321656/88640845-9e986900-d0e8-11ea-8ed4-19e3442a34b0.png)

menambahkan form module ke dalam app.module.ts supaya bisa memproses inputan pada form.
![10](https://user-images.githubusercontent.com/62321656/88640867-a6580d80-d0e8-11ea-9fdf-10c2c5e152c9.png)

Selanjutnya buka file login.component.ts disini kita akan menambahkan data dan fungsi untuk login ke aplikasi tamu, kita pakai logika if disini, dan ini kita buat sementara saja sebelum nantinya kita masuk ke bagain backend dan database, sesuaikan kodenya seperti berikut.
![11](https://user-images.githubusercontent.com/62321656/88640447-2e89e300-d0e8-11ea-86bd-77389574c9cd.png)

Sekarang tampilan halaman login menjadi seperti ini.
![12](https://user-images.githubusercontent.com/62321656/88640473-36e21e00-d0e8-11ea-97ad-3ceec1e5b4d9.png)

Kemudian kita lanjut mengatur tampilan halaman todo, buka tamu.component.html kemudian tambahkan kode html berikut. 
![13](https://user-images.githubusercontent.com/62321656/88640516-3ea1c280-d0e8-11ea-8d06-2f3aaaed275f.png)

Jangan lupa tambahkan css pada tamu.component.css
![14](https://user-images.githubusercontent.com/62321656/88640572-495c5780-d0e8-11ea-971a-2295e4bc5621.png)

Maka hasilnya akan seperti ini
![15](https://user-images.githubusercontent.com/62321656/88640110-c2a77a80-d0e7-11ea-9f18-692325c9a613.png)

Selanjutnya kita akan membuat dialog untuk menambahkan data / kegiatan. gunakan komponen dialog material desain.
Sebelumnya buat dulu komponen baru untuk tambah data, ketikka perintah berikut.
![16](https://user-images.githubusercontent.com/62321656/88640131-c89d5b80-d0e7-11ea-8658-63d31ed46543.jpg)

Setelah terbentuk filenya, buka tambah-data.component.html dan tambahkan kode berikut untuk mengatur tampilannya.
![17](https://user-images.githubusercontent.com/62321656/88640177-d8b53b00-d0e7-11ea-8832-1d95d4886203.png)

Karena kita akan menampilkan dialog, maka buka app.module.ts dan tambahkan entryComponents berikut.
![18](https://user-images.githubusercontent.com/62321656/88640224-e36fd000-d0e7-11ea-9415-90e7c090fde7.png)

pada tamu.component.ts tambahkan kode berikut.
![19](https://user-images.githubusercontent.com/62321656/88639672-3d23ca80-d0e7-11ea-84c0-afdab96a2edf.png)

Fungsi buatKegiatan() berfungsi untuk menampilkan dialog tambah-data yang sudah kita buat, sehingga tampilannya menjadi seperti ini.
![20](https://user-images.githubusercontent.com/62321656/88639782-5cbaf300-d0e7-11ea-9c14-3de501110219.png)


Bagian 2 membuat back end (codeigniter 4)
Sebelum membuat database pastikan rest api CodeIgniter 4 nya sudah siap untuk digunakan
![21](https://user-images.githubusercontent.com/62321656/88639796-60e71080-d0e7-11ea-973f-f106e6f76f0b.png)

5. Koneksi ke database
Sebelumnya buat databasenya terlebih dahulu, buat database dengan nama rest_ci4 lalu di dalamnya lalu buat sebuah tabel dengan nama tamu yang memiliki 4 kolom(id[auto increment], nama, Tanggal, NoHp) kemudian isi datanya.
![22](https://user-images.githubusercontent.com/62321656/88639824-680e1e80-d0e7-11ea-9aaa-8f1240815d2a.png)

Kemudian buka file .env dan cari bagian database lalu uncomment dan sesuaikan menjadi seperti ini.
![23](https://user-images.githubusercontent.com/62321656/88639157-a9ea9500-d0e6-11ea-8dc7-3ef0b9b261f8.png)

6.  Membuat Model
Pada folder Models silahkan buat file baru dengan nama Mtamu.php kemudian isi dengan kode berik
![24](https://user-images.githubusercontent.com/62321656/88639193-b242d000-d0e6-11ea-80b8-ee990ea1dcbb.png)


7.  Membuat controller
Pada folder Controllers buat sebuah file dengan nama Tamu.php yang akan kita jadikan sebagai controllernya. Setelah itu sesuaikan kodenya menjadi seperti berikut.
![25](https://user-images.githubusercontent.com/62321656/88639207-b7078400-d0e6-11ea-8d24-c59b79fd758f.png)

8. Mengatur resources tamu
Buka file Routes.php kemudian tambahkan kode berikut ini dibawah $routes->get('/', 'Home::index'); sehingga menjadi seperti berikut.
![26](https://user-images.githubusercontent.com/62321656/88639333-e1594180-d0e6-11ea-89d4-a4f6179f2a92.png)

9. Membuat fungsi tambah data
Buka file Mtamu.php dan tambahkan fungsi berikut ini.
![27](https://user-images.githubusercontent.com/62321656/88638784-28930280-d0e6-11ea-96e8-23ae334cb66c.png)

10. Menambahkan fungsi show dan edit
Masih di controller Tamu.php tambahkan kode berikut.
![28](https://user-images.githubusercontent.com/62321656/88638802-2df04d00-d0e6-11ea-8066-a3166574363c.png)

11. Menambah fungsi update
Buka file model Mtamu.php kemudian tambahkan fungsi updateTamu untuk melakukan update pada data.
![29](https://user-images.githubusercontent.com/62321656/88638804-2e88e380-d0e6-11ea-9de7-93f47e57891d.png)

Kemudian bukan file Tamu.php dan tambahkan fungsi update berikut.
![30](https://user-images.githubusercontent.com/62321656/88638808-30eb3d80-d0e6-11ea-9b21-39cde5403486.png)

12. Menambahkan fungsi delete
Terakhir kita tambahkan fungsi untuk menghapus data, buka Mtamu.php dan tambahkan fungsi deleteTamu berikut.
![31](https://user-images.githubusercontent.com/62321656/88638517-cc2fe300-d0e5-11ea-99c7-623c3fee1a6a.png)

Kemudian pada controllernya tambahkan fungsi delete.
![32](https://user-images.githubusercontent.com/62321656/88638552-d6ea7800-d0e5-11ea-98e0-b48dad763999.png)

Bagian 3 integrasi angular dan codeigniter
14. Koneksi ke rest api
Karena kita masih menggunakan local server, maka perlu disediakan web server lokal dan yang akan kita gunakan adalah xampp. lalu start xampp.
Kemudian pindahkan projek rest api yang sudah dibuat ke dalam folder htdocs di xampp kalian dan ganti namanya menjadi rest-api sehingga menjadi seperti ini.
![33](https://user-images.githubusercontent.com/62321656/88638577-df42b300-d0e5-11ea-9a43-fad5b810363c.png)

Lalu tambahkan module http client ke dalam app.module.ts.
![34](https://user-images.githubusercontent.com/62321656/88638616-ebc70b80-d0e5-11ea-9ab8-855be164cf25.png)

Selanjutnya buat api service pada angular dengan perintah berikut.
![35](https://user-images.githubusercontent.com/62321656/88638176-53c92200-d0e5-11ea-99de-b384bb211ce8.jpg)

Maka akan terbentuk dua file yaitu api.service.ts dan api.service.spec.ts. Di dalam file api.service.ts tambahkan dan sesuaikan kodenya sehingga menjadi seperti ini.
![36](https://user-images.githubusercontent.com/62321656/88638195-5a579980-d0e5-11ea-8586-0fea8e9c66a0.png)

Kemudian buka file tamu.component.ts dan tambah dan sesauikan kodenya menjadi seperti ini.
![37](https://user-images.githubusercontent.com/62321656/88638222-65aac500-d0e5-11ea-86ba-6ee44d965d10.png)

15. Menampilkan data ke user interface
Setelah front end dan backend berhasil kita integrasikan, sekarang kita tinggal menampilkan datanya ke dalam user interface yang sudah kita buat.
Buka file tamu.component.html dan sesuaikan kode yang ada menjadi seperti berikut.
![38](https://user-images.githubusercontent.com/62321656/88638264-74917780-d0e5-11ea-9d13-b005be3a5a89.png)

16. Membuat fungsi insert data
Buka file api.service.ts kemudian tambahkan fungsi simpan() dengan method http post untuk membuat data baru, sehingga fungsinya seperti berikut.
![39](https://user-images.githubusercontent.com/62321656/88637839-ddc4bb00-d0e4-11ea-98fe-9893a7e0fe3f.png)
Fungsi diatas akan memanggil method create yang sudah dibuat pada codeigniter 4 karena menggunakan ResourceController sebagai parent dari controller dalam pembuatan rest. Ada juga method show, edit, dan delete.

Lalu buka tambah-data.component.ts dan sesuaikan kodenya menjadi seperti berikut.
![40](https://user-images.githubusercontent.com/62321656/88637869-e7e6b980-d0e4-11ea-8a54-9946166b0fb8.png)

tambahkan fungsi insert untuk memanggil api dan melakukan penambahan data sesaui method pada api.
Sekarang buka tambah-data.component.html kemudian tambahkan ngModel dan juga onclick sehingga menjadi seperti ini.
![41](https://user-images.githubusercontent.com/62321656/88637912-f7fe9900-d0e4-11ea-8990-e362846abb81.png)

17. Membuat fungsi edit data
Buka kembali file api.service.ts dan tambahkan fungsi ubah seperti berikut.
![42](https://user-images.githubusercontent.com/62321656/88637970-0ba9ff80-d0e5-11ea-871a-a8b67eb80bd1.png)
Fungsi diatas akan melakukan edit data sesuai dengan id data dan kita menggunakan method put.

Lalu tambahkan fungsi editTamu pada file tamu.component.ts untuk memunculkan dialog edit.
![43](https://user-images.githubusercontent.com/62321656/88636662-6c383d00-d0e3-11ea-8eec-85b76f4272c9.png)

Dan jangan lupa di tamu.component.html tambahkan trigger click pada button edit seperti ini.
![44](https://user-images.githubusercontent.com/62321656/88637047-dd77f000-d0e3-11ea-80ef-7b94d11e3ded.png)

Selanjutnya buka tambah-data.component.ts dan sesuaikan fungsi insert menjadi seperti berikut.
![45](https://user-images.githubusercontent.com/62321656/88637068-e5d02b00-d0e3-11ea-938a-c1d48edc37dc.png)

18. Membuat fungsi hapus data
Buka lagi file api.service.ts dan tambahkan fungs hapus dengan method delete by id seperti berikut.
![46](https://user-images.githubusercontent.com/62321656/88637580-8cb4c700-d0e4-11ea-8108-d0b3d219c2ef.png)

Terakhir di tamu.component.ts tambahkan fungsi hapusTamu dengan paramter id sehingga seperti ini.
![47](https://user-images.githubusercontent.com/62321656/88636045-9e956a80-d0e2-11ea-9ab9-ac3761e9e70f.png)

Dan tambahkan trigger onclick pada button hapus di file tamu.component.html
![48](https://user-images.githubusercontent.com/62321656/88636085-aa812c80-d0e2-11ea-8109-79a8ccc1e738.png)

19. Penutup
Untuk hasilnya seperti berikut.

Halaman login :
![49](https://user-images.githubusercontent.com/62321656/88636110-b0770d80-d0e2-11ea-9e84-503663c5f27d.png)

Ketika login berhasil masuk ke halaman todo yang membuat CRUD :
![50](https://user-images.githubusercontent.com/62321656/88636117-b2d96780-d0e2-11ea-89ab-5d3ea32edcd9.png)

Tambah data :
![51](https://user-images.githubusercontent.com/62321656/88635896-70178f80-d0e2-11ea-876d-5daa80d55521.png)

Seperti itu kira-kira dokumentasi ketika saya mengerjakan tugas UAS Teknologi Web Lanjut ini, kurang dan lebihnya mohon dimaklumi.
Sekian, Terimakasih.
