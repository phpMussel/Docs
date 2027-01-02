## Dokumentasi untuk phpMussel v3 (Bahasa Indonesia).

### Daftar Isi
- 1. [SEPATAH KATA](#user-content-SECTION1)
- 2. [BAGAIMANA CARA MENGINSTAL](#user-content-SECTION2)
- 3. [BAGAIMANA CARA MENGGUNAKAN](#user-content-SECTION3)
- 4. [MEMPERLUAS PHPMUSSEL](#user-content-SECTION4)
- 5. [OPSI KONFIGURASI](#user-content-SECTION5)
- 6. [FORMAT TANDA TANGAN](#user-content-SECTION6)
- 7. [MASALAH KOMPATIBILITAS DIKETAHUI](#user-content-SECTION7)
- 8. [PERTANYAAN YANG SERING DIAJUKAN (FAQ)](#user-content-SECTION8)
- 9. [INFORMASI HUKUM](#user-content-SECTION9)

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project change, it doesn't make sense for me to spend money on translations. Because I'm the sole author/developer/maintainer for the project and I'm not a polyglot, any translations I produce are very likely to contain errors. Unfortunately, that isn't likely to change. If you find any such errors, your help in correcting them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too difficult to work with, please refer to the original English source. If a translation is incomprehensible beyond repair, let me know which, and I can delete it. If you're not sure how to create a pull request, please ask; I can help.*

---


### 1. <a name="SECTION1"></a>SEPATAH KATA

Terima kasih telah menggunakan phpMussel, sebuah skrip PHP yang dirancang untuk mendeteksi trojan, virus, perangkat perusak, dan ancaman lain di dalam file yang diunggah ke sistem Anda, di mana pun skrip ini diintegrasikan, berdasarkan tanda tangan dari [ClamAV](https://www.clamav.net/) dan sumber lainnya.

[PHPMUSSEL](https://phpmussel.github.io/) HAK CIPTA 2013 dan seterusnya, GNU/GPLv2 oleh [Caleb M (Maikuolan)](https://github.com/Maikuolan).

Skrip ini adalah perangkat lunak bebas; Anda dapat mendistribusikannya kembali dan/atau memodifikasinya di bawah ketentuan Lisensi Publik Umum GNU (GNU General Public License) sebagaimana diterbitkan oleh Free Software Foundation; baik versi 2 dari lisensi tersebut, atau (sesuai pilihan Anda) versi yang lebih baru. Skrip ini didistribusikan dengan harapan dapat berguna, tetapi TANPA JAMINAN APA PUN; tanpa jaminan DIPERDAGANGKAN atau KESESUAIAN UNTUK TUJUAN TERTENTU. Lihat GNU General Public License untuk detail lebih lanjut; lisensi ini ada di file `LICENSE.txt` dan juga tersedia di:
- <https://www.gnu.org/licenses/>.
- <https://opensource.org/licenses/>.

Terima kasih khusus kepada [ClamAV](https://www.clamav.net/) atas inspirasi proyek dan tanda tangan yang digunakan oleh skrip ini; tanpanya, skrip ini kemungkinan besar tidak akan ada, atau setidaknya hanya memiliki nilai yang sangat terbatas.

Terima kasih khusus kepada GitHub dan Bitbucket karena telah meng-host file proyek ini, dan kepada sumber tambahan untuk sejumlah tanda tangan yang digunakan oleh phpMussel: [PhishTank](https://www.phishtank.com/), [NLNetLabs](https://nlnetlabs.nl/), [Malware.Expert](https://malware.expert/) dan lainnya. Terima kasih juga kepada semua orang yang mendukung proyek ini, kepada siapa pun yang mungkin terlupakan untuk saya sebutkan, dan kepada Anda karena telah menggunakan skrip ini.

---


### 2. <a name="SECTION2"></a>BAGAIMANA CARA MENGINSTAL

#### 2.0 MENGINSTAL DENGAN COMPOSER

Cara yang disarankan untuk menginstal phpMussel v3 adalah melalui Composer.

Untuk kemudahan, Anda dapat menginstal dependensi phpMussel yang paling umum dibutuhkan melalui repositori utama phpMussel yang lama:

`composer require phpmussel/phpmussel`

Atau, Anda dapat memilih sendiri dependensi yang Anda butuhkan untuk implementasi Anda. Anda mungkin hanya membutuhkan dependensi tertentu dan tidak membutuhkan semuanya.

Untuk melakukan apa pun dengan phpMussel, Anda membutuhkan basis kode inti phpMussel:

`composer require phpmussel/core`

Menyediakan fasilitas administrasi front-end untuk phpMussel:

`composer require phpmussel/frontend`

Menyediakan pemindaian unggahan file otomatis untuk situs web Anda:

`composer require phpmussel/web`

Menyediakan kemampuan untuk menggunakan phpMussel sebagai aplikasi mode CLI interaktif:

`composer require phpmussel/cli`

Menyediakan jembatan antara phpMussel dan PHPMailer, sehingga phpMussel dapat menggunakan PHPMailer untuk autentikasi dua faktor, pemberitahuan email tentang unggahan file yang diblokir, dan lain-lain:

`composer require phpmussel/phpmailer`

Agar phpMussel dapat mendeteksi apa pun, Anda harus menginstal tanda tangan. Tidak ada paket khusus untuk itu. Untuk menginstal tanda tangan, lihat bagian berikutnya dari dokumen ini.

Atau, jika Anda tidak ingin menggunakan Composer, Anda dapat mengunduh ZIP siap pakai dari sini:

https://github.com/phpMussel/Examples

ZIP siap pakai mencakup semua dependensi yang disebutkan di atas, serta semua file tanda tangan standar phpMussel, beserta contoh penggunaan phpMussel dalam implementasi Anda.

#### <a name="INSTALLING_SIGNATURES"></a>2.1 MENGINSTAL TANDA TANGAN

Tanda tangan dibutuhkan oleh phpMussel untuk mendeteksi ancaman tertentu. Ada 2 metode utama untuk menginstal tanda tangan:

1. Buat tanda tangan menggunakan "SigTool" dan instal secara manual.
2. Unduh tanda tangan dari "phpMussel/Signatures" atau "phpMussel/Examples" dan instal secara manual.

##### 2.1.0 Buat tanda tangan menggunakan "SigTool" dan instal secara manual

*Lihat: [Dokumentasi SigTool](https://github.com/phpMussel/SigTool#documentation).*

*Catatan: SigTool hanya memproses tanda tangan dari ClamAV. Untuk mendapatkan tanda tangan dari sumber lain, seperti yang ditulis khusus untuk phpMussel (termasuk tanda tangan yang diperlukan untuk mendeteksi sampel uji phpMussel), metode ini perlu dilengkapi dengan salah satu metode lain yang disebutkan di sini.*

##### 2.1.1 Unduh tanda tangan dari "phpMussel/Signatures" atau "phpMussel/Examples" dan instal secara manual

Pertama, buka [phpMussel/Signatures](https://github.com/phpMussel/Signatures). Repositori ini berisi berbagai file tanda tangan yang dikompresi dengan GZ. Unduh file yang Anda perlukan, dekompresi, lalu salin ke direktori tanda tangan instalasi Anda.

Atau, unduh ZIP terbaru dari [phpMussel/Examples](https://github.com/phpMussel/Examples). Anda kemudian dapat menyalin/menempelkan tanda tangan dari arsip tersebut ke instalasi Anda.

---


### 3. <a name="SECTION3"></a>BAGAIMANA CARA MENGGUNAKAN

#### 3.0 MENGONFIGURASI PHPMUSSEL

Setelah menginstal phpMussel, Anda memerlukan file konfigurasi agar dapat mengonfigurasinya. File konfigurasi phpMussel dapat diformat sebagai file INI atau YML. Jika Anda menggunakan salah satu ZIP contoh, Anda sudah memiliki dua file konfigurasi contoh, yaitu `phpmussel.ini` dan `phpmussel.yml`; Anda dapat memilih salah satunya untuk digunakan. Jika Anda tidak menggunakan salah satu ZIP contoh, Anda harus membuat file baru.

Jika Anda puas dengan konfigurasi default phpMussel dan tidak ingin mengubah apa pun, Anda dapat menggunakan file kosong sebagai file konfigurasi Anda. Apa pun yang tidak dikonfigurasi oleh file konfigurasi Anda akan menggunakan nilai default-nya, jadi Anda hanya perlu mengonfigurasi sesuatu secara eksplisit jika Anda ingin nilainya berbeda dari default (file konfigurasi yang kosong akan membuat phpMussel menggunakan semua konfigurasi default-nya).

Jika Anda ingin menggunakan front-end phpMussel, Anda dapat mengonfigurasi semuanya dari halaman konfigurasi front-end. Namun, sejak v3, informasi login front-end disimpan dalam file konfigurasi Anda, jadi untuk masuk ke front-end, Anda setidaknya harus mengonfigurasi satu akun untuk login, dan setelah itu, Anda dapat masuk dan menggunakan halaman konfigurasi front-end untuk mengonfigurasi hal-hal lainnya.

Kutipan di bawah ini akan menambahkan akun baru ke front-end dengan nama pengguna "admin" dan kata sandi "password".

Untuk file INI:

```INI
[user.admin]
password='$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK'
permissions='1'
```

Untuk file YML:

```YAML
user.admin:
 password: "$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK"
 permissions: 1
```

Anda dapat memberi nama file konfigurasi Anda dengan nama apa pun (selama Anda mempertahankan ekstensinya, agar phpMussel tahu format yang digunakan), dan Anda dapat menyimpannya di mana pun Anda inginkan. Anda dapat memberi tahu phpMussel lokasi file konfigurasi Anda dengan menyediakan jalurnya saat menginstansiasi loader. Jika tidak ada jalur yang disediakan, phpMussel akan mencoba mencarinya di direktori induk dari direktori vendor.

Di beberapa lingkungan, seperti Apache, Anda juga dapat menyembunyikan file konfigurasi dan mencegah akses publik dengan menempatkan titik di awal namanya.

Lihat bagian konfigurasi dokumen ini untuk informasi lebih lanjut tentang berbagai direktif konfigurasi yang tersedia untuk phpMussel.

#### 3.1 PHPMUSSEL CORE

Terlepas dari cara Anda ingin menggunakan phpMussel, hampir setiap implementasi akan berisi setidaknya sesuatu seperti ini:

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
```

Seperti namanya, loader bertugas untuk mempersiapkan kebutuhan dasar penggunaan phpMussel, dan pemindai bertugas untuk semua fungsionalitas pemindaian inti.

Konstruktor untuk loader menerima lima parameter, semuanya opsional.

```PHP
public function __construct(
    string $ConfigurationPath = '',
    string $CachePath = '',
    string $QuarantinePath = '',
    string $SignaturesPath = '',
    string $VendorPath = ''
)
```

Parameter pertama adalah jalur lengkap ke file konfigurasi Anda. Jika tidak ditentukan, phpMussel akan mencari file konfigurasi bernama `phpmussel.ini` atau `phpmussel.yml` di direktori induk dari direktori vendor.

Parameter kedua adalah jalur ke direktori yang Anda izinkan untuk digunakan phpMussel sebagai tempat penyimpanan cache dan file sementara. Jika tidak ditentukan, phpMussel akan mencoba membuat direktori baru bernama `phpmussel-cache` di direktori induk dari direktori vendor. Jika Anda ingin menentukan jalur ini sendiri, sebaiknya pilih direktori kosong, untuk menghindari hilangnya data lain di direktori yang ditentukan.

Parameter ketiga adalah jalur ke direktori yang Anda izinkan untuk digunakan phpMussel sebagai tempat karantina. Jika tidak ditentukan, phpMussel akan mencoba membuat direktori baru bernama `phpmussel-quarantine` di direktori induk dari direktori vendor. Jika Anda ingin menentukan jalur ini sendiri, sebaiknya pilih direktori kosong, untuk menghindari hilangnya data lain di direktori yang ditentukan. Sangat disarankan agar Anda mencegah akses publik ke direktori yang digunakan untuk karantina.

Parameter keempat adalah jalur ke direktori yang berisi file tanda tangan untuk phpMussel. Jika tidak ditentukan, phpMussel akan mencoba mencari file tanda tangan di direktori bernama `phpmussel-signatures` di direktori induk dari direktori vendor.

Parameter kelima adalah jalur ke direktori vendor Anda. Parameter ini tidak boleh menunjuk ke tempat lain. Jika tidak ditentukan, phpMussel akan mencoba mencarinya sendiri. Parameter ini disediakan untuk memudahkan integrasi dengan implementasi yang mungkin tidak memiliki struktur yang sama dengan proyek Composer pada umumnya.

Konstruktor untuk pemindai hanya menerima satu parameter, dan parameter ini wajib: objek loader yang telah diinstansiasi. Karena dikirim melalui referensi, loader harus diinstansiasi ke dalam variabel (menginstansiasi loader langsung ke pemindai untuk mengirimnya sebagai nilai bukan cara yang benar untuk menggunakan phpMussel).

```PHP
public function __construct(\phpMussel\Core\Loader &$Loader)
```

#### 3.2 PEMINDAIAN UNGGAHAN FILE OTOMATIS

Untuk menginstansiasi penangan unggahan:

```PHP
$Web = new \phpMussel\Web\Web($Loader, $Scanner);
```

Untuk memindai unggahan file:

```PHP
$Web->scan();
```

Secara opsional, phpMussel dapat mencoba memperbaiki nama unggahan jika ada yang salah:

```PHP
$Web->demojibakefier();
```

Sebagai contoh lengkap:

```PHP
<?php
// Path to vendor directory.
$Vendor = __DIR__ . DIRECTORY_SEPARATOR . 'vendor';

// Composer's autoloader.
require $Vendor . DIRECTORY_SEPARATOR . 'autoload.php';

$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
$Web = new \phpMussel\Web\Web($Loader, $Scanner);
$Loader->Events->addHandler('sendMail', new \phpMussel\PHPMailer\Linker($Loader));

// Scans file uploads (execution terminates here if the scan finds anything).
$Web->scan();

// Fixes possible corrupted file upload names (Warning: modifies the content of $_FILES).
$Web->demojibakefier();

// Cleanup.
unset($Web, $Scanner, $Loader);

?><html>
    <form enctype="multipart/form-data" name="upload" action="" method="post">
      <div class="spanner">
        <input type="file" name="upload_test[]" value="" />
        <input type="submit" value="OK" />
      </div>
    </form>
</html>
```

*Mencoba mengunggah file `ascii_standard_testfile.txt`, sampel jinak yang disediakan semata-mata untuk tujuan pengujian phpMussel:*

![Screenshot](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/web-v3.0.0-alpha2.png)

#### 3.3 MODE CLI

Untuk menginstansiasi dalam mode CLI:

```PHP
$CLI = new \phpMussel\CLI\CLI($Loader, $Scanner);
```

Sebagai contoh lengkapnya:

```PHP
<?php
// Path to vendor directory.
$Vendor = __DIR__ . DIRECTORY_SEPARATOR . 'vendor';

// Composer's autoloader.
require $Vendor . DIRECTORY_SEPARATOR . 'autoload.php';

$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
$CLI = new \phpMussel\CLI\CLI($Loader, $Scanner);

unset($CLI, $Scanner, $Loader);
```

*Screenshot:*

![Screenshot](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/cli-v3.5.0.png)

#### 3.4 FRONT-END

Untuk menginstansiasi front-end:

```PHP
$FrontEnd = new \phpMussel\FrontEnd\FrontEnd($Loader, $Scanner);
```

Sebagai contoh lengkapnya:

```PHP
<?php
// Path to vendor directory.
$Vendor = __DIR__ . DIRECTORY_SEPARATOR . 'vendor';

// Composer's autoloader.
require $Vendor . DIRECTORY_SEPARATOR . 'autoload.php';

$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
$FrontEnd = new \phpMussel\FrontEnd\FrontEnd($Loader, $Scanner);
$Web = new \phpMussel\Web\Web($Loader, $Scanner);
$Loader->Events->addHandler('sendMail', new \phpMussel\PHPMailer\Linker($Loader));

// Scans file uploads (execution terminates here if the scan finds anything).
$Web->scan();

// Fixes possible corrupted file upload names (Warning: modifies the content of $_FILES).
$Web->demojibakefier();

// Load the front-end.
$FrontEnd->view();

// Cleanup.
unset($Web, $FrontEnd, $Scanner, $Loader);
```

*Screenshot:*

![Screenshot](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/frontend-v3.4.0.png)

#### 3.5 API PEMINDAI

Anda juga dapat mengimplementasikan API pemindai phpMussel di dalam program dan skrip lain.

Sebagai contoh lengkapnya:

```PHP
// Path to vendor directory.
$Vendor = __DIR__ . DIRECTORY_SEPARATOR . 'vendor';

// Composer's autoloader.
require $Vendor . DIRECTORY_SEPARATOR . 'autoload.php';

// Location of the test files.
$Samples = sprintf($Vendor . '%1$sphpmussel%1$score%1$stests%1$s_support%1$ssamples', DIRECTORY_SEPARATOR);

$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
$Loader->Events->addHandler('sendMail', new \phpMussel\PHPMailer\Linker($Loader));

// Execute the scan.
$Results = $Scanner->scan($Samples);

// Cleanup.
unset($Scanner, $Loader);

var_dump($Results);
```

Bagian terpenting untuk diperhatikan dari contoh ini adalah metode `scan()`. Metode `scan()` menerima dua parameter:

```PHP
public function scan(mixed $Files, int $Format = 0): mixed
```

Parameter pertama dapat berupa string atau array, dan memberi tahu pemindai apa yang harus dipindai. Parameter ini dapat berupa string yang menunjukkan file atau direktori tertentu, atau array berisi string untuk menentukan beberapa file/direktori.

Jika berupa string, nilainya harus menunjuk ke lokasi data dapat ditemukan. Jika berupa array, kunci array harus menunjukkan nama asli item yang akan dipindai, dan nilainya harus menunjuk ke lokasi data dapat ditemukan.

Parameter kedua adalah bilangan bulat, dan memberi tahu pemindai bagaimana hasil pemindaian harus dikembalikan.

Tentukan 1 untuk mengembalikan hasil pemindaian sebagai array yang berisi bilangan bulat untuk setiap item yang dipindai.

Bilangan bulat ini memiliki arti sebagai berikut:

Hasil | Deskripsi
--:|:--
-5 | Menunjukkan bahwa pemindaian gagal diselesaikan karena alasan lain.
-4 | Menunjukkan bahwa data tidak dapat dipindai karena enkripsi.
-3 | Menunjukkan bahwa masalah ditemukan pada file tanda tangan phpMussel.
-2 | Menunjukkan bahwa data rusak terdeteksi selama pemindaian dan karena itu pemindaian gagal diselesaikan.
-1 | Menunjukkan bahwa ekstensi yang dibutuhkan oleh PHP untuk menjalankan pemindaian tidak ada, dan karena itu pemindaian gagal diselesaikan.
0 | Menunjukkan bahwa target pemindaian tidak ada, dan karena itu tidak ada yang dipindai.
1 | Menunjukkan bahwa target berhasil dipindai dan tidak ada masalah yang terdeteksi.
2 | Menunjukkan bahwa target berhasil dipindai, tetapi ada masalah yang terdeteksi.

Tentukan 2 untuk mengembalikan hasil pemindaian sebagai boolean.

Hasil | Deskripsi
:-:|:--
`true` | Masalah terdeteksi (target pemindaian buruk atau berbahaya).
`false` | Masalah tidak terdeteksi (target pemindaian kemungkinan aman).

Tentukan 3 untuk mengembalikan hasil pemindaian sebagai array yang berisi teks yang dapat dibaca manusia untuk setiap item yang dipindai.

*Contoh output:*

```
array(3) {
  ["dcacac499064454218823fbabff7e09b5b011c0c877ee6f215f35bffb195b6e9:654:ascii_standard_testfile.txt"]=>
  string(73) "Detected phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)!"
  ["c845b950f38399ae7fe4b3107cab5b46ac7c3e184dddfec97d4d164c00cb584a:491:coex_testfile.rtf"]=>
  string(53) "Detected phpMussel-Testfile.CoEx (coex_testfile.rtf)!"
  ["d45d5d9df433aefeacaece6162b835e6474d6fcb707d24971322ec429707c58f:185:encrypted.zip"]=>
  string(105) "Detected encrypted archive or container; Encrypted archives and containers not permitted (encrypted.zip)!"
}
```

Tentukan 4 untuk mengembalikan hasil pemindaian sebagai string teks yang dapat dibaca manusia (seperti 3, tetapi digabungkan menjadi satu string).

*Contoh output:*

```
Detected phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)! Detected phpMussel-Testfile.CoEx (coex_testfile.rtf)! Detected encrypted archive or container; Encrypted archives and containers not permitted (encrypted.zip)!
```

Tentukan *nilai lain* untuk mengembalikan teks yang diformat (seperti hasil pemindaian yang terlihat saat menggunakan mode CLI).

*Contoh output:*

```
string(1826) "Fri, 17 Jul 2020 18:50:47 +0800 Started.
─→ Checking "ascii_standard_testfile.txt".
──→ Detected phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)!
─→ Checking "coex_testfile.rtf".
──→ Detected phpMussel-Testfile.CoEx (coex_testfile.rtf)!
─→ Checking "encrypted.zip".
──→ Detected encrypted archive or container; Encrypted archives and containers not permitted (encrypted.zip)!
─→ Checking "exe_standard_testfile.exe".
──→ Filetype blacklisted (exe_standard_testfile.exe)!
─→ Checking "general_standard_testfile.txt".
──→ Detected phpMussel-Testfile.General.Standard (general_standard_testfile.txt)!
─→ Checking "graphics_standard_testfile.gif".
──→ Detected phpMussel-Testfile.Graphics.Standard (graphics_standard_testfile.gif)!
─→ Checking "hash_testfile_md5.txt".
──→ Detected phpMussel-Testfile.HASH.MD5 (hash_testfile_md5.txt)!
─→ Checking "hash_testfile_sha1.txt".
──→ Detected phpMussel-Testfile.HASH.SHA1 (hash_testfile_sha1.txt)!
─→ Checking "hash_testfile_sha256.txt".
──→ Detected phpMussel-Testfile.HASH.SHA256 (hash_testfile_sha256.txt)!
─→ Checking "hello.txt".
──→ No problems found.
─→ Checking "html_standard_testfile.html".
──→ Detected phpMussel-Testfile.HTML.Standard (html_standard_testfile.html)!
─→ Checking "ole_testfile.ole".
────→ Detected phpMussel-Testfile.OLE.Standard (ole_testfile.bin)!
─→ Checking "pdf_standard_testfile.pdf".
──→ Detected phpMussel-Testfile.PDF.Standard (pdf_standard_testfile.pdf)!
─→ Checking "pe_sectional_testfile.exe".
──→ Filetype blacklisted (pe_sectional_testfile.exe)!
─→ Checking "swf_standard_testfile.swf".
──→ Detected phpMussel-Testfile.SWF.Standard (swf_standard_testfile.swf)!
Fri, 17 Jul 2020 18:50:50 +0800 Finished.
"
```

##### Pemindaian parsial

Terkadang, phpMussel tidak dapat memindai semua yang ada di dalam suatu target. Ini dapat terjadi ketika target lebih besar dari `scannable_threshold`, ketika isi file terkompresi atau arsip dipotong pada salah satu batas yang diterapkan saat membongkarnya (seperti `max_decompressed_entry_size` dan `max_decompressed_total_size`), atau ketika arsip atau dokumen terenkripsi dan `block_encrypted_archives` dinonaktifkan. Dalam kasus seperti itu, target tidak diblokir, dan apa yang dapat dipindai dilaporkan tanpa masalah. Untuk membedakan antara "tidak ditemukan masalah" dan "tidak ditemukan masalah, tetapi tidak semuanya dapat diperiksa", pemindai mencatat target seperti itu:

- `$Scanner->wasPartial()` mengembalikan `true` ketika ada target dalam pemindaian terakhir yang hanya dapat dipindai sebagian.
- `$Loader->ScanResultsPartial` adalah array target yang hanya dipindai sebagian. Kuncinya adalah nama target (seperti yang digunakan dalam hasil pemindaian), dan nilainya adalah array alasan: `scannable_threshold` (batas ukuran untuk data yang dapat dipindai), `decompression_limit` (dekompresi terpotong), `archive_limit` (isi arsip terpotong) atau `encrypted` (konten terenkripsi).
- Teks terformat yang dikembalikan untuk target tanpa masalah (misalnya, output saat menggunakan mode CLI) berbunyi "No problems found, but the scan was only partial." alih-alih "No problems found."

Format hasil lainnya (bilangan bulat, boolean, dan teks tanpa pemformatan) tidak terpengaruh.

*Lihat juga: [Bagaimana cara mengakses rincian spesifik tentang file saat dipindai?](#user-content-SCAN_DEBUGGING)*

#### 3.6 AUTENTIKASI DUA FAKTOR

Anda dapat membuat front-end lebih aman dengan mengaktifkan autentikasi dua faktor ("2FA"). Saat masuk ke akun yang mengaktifkan 2FA, email dikirim ke alamat email yang terkait dengan akun tersebut. Email ini berisi "kode 2FA", yang kemudian harus dimasukkan oleh pengguna, selain nama pengguna dan kata sandi, agar dapat masuk menggunakan akun tersebut. Ini berarti bahwa mendapatkan kata sandi akun tidak cukup bagi penyerang untuk masuk ke akun tersebut, karena mereka juga harus memiliki akses ke alamat email yang terkait dengan akun tersebut agar dapat menerima dan menggunakan kode 2FA yang terkait dengan sesi tersebut.

Setelah menginstal PHPMailer, Anda harus mengisi direktif konfigurasi untuk PHPMailer melalui halaman konfigurasi phpMussel atau file konfigurasi. Informasi lebih lanjut tentang direktif konfigurasi ini ada di bagian konfigurasi dokumen ini. Setelah Anda mengisi direktif konfigurasi PHPMailer, atur `enable_two_factor` ke `true`. Autentikasi dua faktor sekarang harus aktif.

Selanjutnya, Anda harus mengaitkan alamat email dengan akun, agar phpMussel tahu ke mana harus mengirim kode 2FA saat masuk dengan akun tersebut. Untuk melakukannya, gunakan alamat email sebagai nama pengguna akun tersebut (seperti `foo@bar.tld`), atau sertakan alamat email sebagai bagian dari nama pengguna dengan cara yang sama seperti saat mengirim email normal (seperti `Foo Bar <foo@bar.tld>`).

---


### 4. <a name="SECTION4"></a>MEMPERLUAS PHPMUSSEL

phpMussel dirancang dengan mempertimbangkan ekstensibilitas. Pull request ke salah satu repositori di organisasi phpMussel, dan [kontribusi](https://github.com/phpMussel/.github/blob/master/CONTRIBUTING.md) pada umumnya, selalu diterima. Namun, jika Anda perlu memodifikasi atau memperluas phpMussel dengan cara yang tidak cocok untuk dikontribusikan kembali ke repositori tertentu, hal itu dimungkinkan (misalnya, untuk modifikasi atau ekstensi yang khusus untuk implementasi Anda, yang tidak dapat dipublikasikan karena kebutuhan kerahasiaan atau privasi di organisasi Anda, atau yang lebih baik dipublikasikan di repositori sendiri, seperti untuk plugin dan paket Composer baru yang membutuhkan phpMussel).

Sejak v3, semua fungsionalitas phpMussel tersedia sebagai kelas, yang berarti bahwa dalam beberapa kasus, mekanisme [pewarisan objek](https://www.php.net/manual/en/language.oop5.inheritance.php) yang disediakan oleh PHP dapat menjadi cara yang mudah dan tepat untuk memperluas phpMussel.

phpMussel juga menyediakan mekanismenya sendiri untuk ekstensibilitas. Sebelum v3, mekanisme yang disukai adalah sistem plugin terintegrasi untuk phpMussel. Sejak v3, mekanisme yang disukai adalah orkestrator acara.

Kode boilerplate untuk memperluas phpMussel dan untuk menulis plugin baru tersedia untuk umum di [repositori boilerplates](https://github.com/phpMussel/plugin-boilerplates). Repositori ini juga memuat daftar [semua acara yang saat ini didukung](https://github.com/phpMussel/plugin-boilerplates/tree/master/boilerplate-v3#currently-supported-events) dan petunjuk yang lebih rinci tentang cara menggunakan kode boilerplate.

Anda akan melihat bahwa struktur kode boilerplate v3 identik dengan struktur berbagai repositori phpMussel v3 di organisasi phpMussel. Ini bukan kebetulan. Jika memungkinkan, saya menyarankan penggunaan kode boilerplate v3 untuk tujuan ekstensibilitas, dengan prinsip desain yang mirip dengan phpMussel v3 sendiri. Jika Anda memilih untuk mempublikasikan ekstensi atau plugin baru Anda, Anda dapat mengintegrasikan dukungan Composer untuknya, dan secara teoritis orang lain kemudian dapat menggunakan ekstensi atau plugin Anda dengan cara yang persis sama seperti phpMussel v3 sendiri: cukup menyertakannya bersama dependensi Composer mereka yang lain, dan menerapkan penangan acara yang diperlukan dalam implementasi mereka. (Tentu saja, jangan lupa menyertakan instruksi dalam publikasi Anda, agar orang lain tahu tentang penangan acara yang mungkin diperlukan, dan informasi lain yang diperlukan untuk instalasi dan penggunaan publikasi Anda yang benar.)

---


### 5. <a name="SECTION5"></a>OPSI KONFIGURASI

Berikut adalah daftar direktif konfigurasi yang diterima oleh phpMussel, beserta deskripsi tujuan dan fungsinya.

```
Konfigurasi (v3)
│
├───core
│       scan_log [string]
│       scan_log_serialized [string]
│       error_log [string]
│       outbound_request_log [string]
│       truncate [string]
│       log_rotation_limit [int]
│       log_rotation_action [string]
│       timezone [string]
│       time_offset [int]
│       time_format [string]
│       ipaddr [string]
│       delete_on_sight [bool]
│       lang [string]
│       lang_override [bool]
│       scan_cache_expiry [int]
│       maintenance_mode [bool]
│       statistics [bool]
│       hide_version [bool]
│       disabled_channels [string]
│       request_proxy [string]
│       request_proxyauth [string]
│       default_timeout [int]
├───signatures
│       active [string]
│       fail_silently [bool]
│       fail_extensions_silently [bool]
│       detect_adware [bool]
│       detect_joke_hoax [bool]
│       detect_pua_pup [bool]
│       detect_packer_packed [bool]
│       detect_shell [bool]
│       detect_deface [bool]
│       detect_encryption [bool]
│       heuristic_threshold [int]
├───files
│       filesize_limit [string]
│       filesize_response [bool]
│       filetype_whitelist [string]
│       filetype_blacklist [string]
│       filetype_greylist [string]
│       check_archives [bool]
│       filesize_archives [bool]
│       filetype_archives [bool]
│       max_recursion [int]
│       block_encrypted_archives [bool]
│       max_files_in_archives [int]
│       max_decompressed_entry_size [string]
│       max_decompressed_total_size [string]
│       chameleon_from_php [bool]
│       can_contain_php_file_extensions [string]
│       chameleon_from_exe [bool]
│       chameleon_to_archive [bool]
│       chameleon_to_doc [bool]
│       chameleon_to_img [bool]
│       chameleon_to_pdf [bool]
│       archive_file_extensions [string]
│       block_control_characters [bool]
│       corrupted_exe [bool]
│       decode_threshold [string]
│       scannable_threshold [string]
│       allow_leading_trailing_dots [bool]
│       block_macros [bool]
│       only_allow_images [bool]
│       entropy_limit [float]
│       entropy_filesize_limit [string]
├───quarantine
│       quarantine_key [string]
│       quarantine_max_filesize [string]
│       quarantine_max_usage [string]
│       quarantine_max_files [int]
├───virustotal
│       vt_public_api_key [string]
│       vt_suspicion_level [int]
│       vt_weighting [int]
│       vt_quota_rate [int]
│       vt_quota_time [int]
├───urlscanner
│       google_api_key [string]
│       maximum_api_lookups [int]
│       maximum_api_lookups_response [bool]
│       cache_time [int]
├───legal
│       pseudonymise_ip_addresses [bool]
│       privacy_policy [string]
├───supplementary_cache_options
│       prefix [string]
│       enable_apcu [bool]
│       enable_memcached [bool]
│       enable_redis [bool]
│       enable_pdo [bool]
│       memcached_host [string]
│       memcached_port [int]
│       redis_host [string]
│       redis_port [int]
│       redis_timeout [float]
│       redis_database_number [int]
│       pdo_dsn [string]
│       pdo_username [string]
│       pdo_password [string]
├───frontend
│       frontend_log [string]
│       max_login_attempts [int]
│       numbers [string]
│       default_algo [string]
│       theme [string]
│       theme_mode [string]
│       magnification [float]
│       custom_header [string]
│       custom_footer [string]
├───web
│       uploads_log [string]
│       forbid_on_block [bool]
│       unsupported_media_type_header [bool]
│       max_uploads [int]
│       ignore_upload_errors [bool]
│       theme [string]
│       theme_mode [string]
│       magnification [float]
│       custom_header [string]
│       custom_footer [string]
└───phpmailer
        event_log [string]
        enable_two_factor [bool]
        enable_notifications [string]
        skip_auth_process [bool]
        host [string]
        port [int]
        smtp_secure [string]
        smtp_auth [bool]
        username [string]
        password [string]
        set_from_address [string]
        set_from_name [string]
        add_reply_to_address [string]
        add_reply_to_name [string]
```

#### "core" (Kategori)
Konfigurasi umum (konfigurasi inti apa pun yang bukan milik kategori lain).

##### "scan_log" `[string]`
- Nama dari file untuk mencatat semua hasil pemindaian. Spesifikasikan nama atau biarkan kosong untuk menonaktifkan.

Kiat yang berguna: Anda dapat melampirkan informasi tanggal/waktu ke nama file log dengan menggunakan placeholder format waktu. Placeholder format waktu yang tersedia ditampilkan di <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "scan_log_serialized" `[string]`
- Nama dari file untuk mencatat semua hasil pemindaian (menggunakan format serial). Spesifikasikan nama atau biarkan kosong untuk menonaktifkan.

Kiat yang berguna: Anda dapat melampirkan informasi tanggal/waktu ke nama file log dengan menggunakan placeholder format waktu. Placeholder format waktu yang tersedia ditampilkan di <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "error_log" `[string]`
- File untuk mencatat kesalahan tidak fatal yang terdeteksi. Spesifikasikan nama file, atau biarkan kosong untuk menonaktifkan.

Kiat yang berguna: Anda dapat melampirkan informasi tanggal/waktu ke nama file log dengan menggunakan placeholder format waktu. Placeholder format waktu yang tersedia ditampilkan di <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "outbound_request_log" `[string]`
- File untuk mencatat hasil permintaan keluar apa pun. Spesifikasikan nama file, atau biarkan kosong untuk menonaktifkan.

Kiat yang berguna: Anda dapat melampirkan informasi tanggal/waktu ke nama file log dengan menggunakan placeholder format waktu. Placeholder format waktu yang tersedia ditampilkan di <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "truncate" `[string]`
- Memotong file log ketika mereka mencapai ukuran tertentu? Nilai adalah ukuran maksimum dalam B/KB/MB/GB/TB yang bisa ditambahkan untuk file log sebelum dipotong. Nilai default 0KB menonaktifkan pemotongan (file log dapat tumbuh tanpa batas waktu). Catat: Berlaku untuk file log individu! Ukuran file log tidak dianggap secara kolektif.

##### "log_rotation_limit" `[int]`
- Rotasi log membatasi jumlah file log yang seharusnya ada pada satu waktu. Ketika file log baru dibuat, jika jumlah total file log melebihi batas yang ditentukan, tindakan yang ditentukan akan dilakukan. Anda dapat menentukan batas yang diinginkan di sini. Nilai 0 akan menonaktifkan rotasi log.

##### "log_rotation_action" `[string]`
- Rotasi log membatasi jumlah file log yang seharusnya ada pada satu waktu. Ketika file log baru dibuat, jika jumlah total file log melebihi batas yang ditentukan, tindakan yang ditentukan akan dilakukan. Anda dapat menentukan tindakan yang diinginkan di sini.

```
log_rotation_action
├─Delete ("Hapus file log tertua, hingga batasnya tidak lagi terlampaui.")
└─Archive ("Pertama arsipkan, lalu hapus file log tertua, hingga batasnya tidak lagi terlampaui.")
```

##### "timezone" `[string]`
- Ini digunakan untuk menentukan zona waktu yang akan digunakan (misalnya, Africa/Cairo, America/New_York, Asia/Tokyo, Australia/Perth, Europe/Berlin, Pacific/Guam, dsb). Menentukan "SYSTEM" untuk membiarkan PHP menangani ini untuk Anda secara otomatis.

```
timezone
├─SYSTEM ("Gunakan zona waktu default sistem.")
├─UTC ("UTC")
└─…Lain
```

##### "time_offset" `[int]`
- Offset zona waktu dalam hitungan menit.

##### "time_format" `[string]`
- Format notasi tanggal/waktu yang digunakan oleh phpMussel. Opsi tambahan dapat ditambahkan atas permintaan.

```
time_format
├─{Day}, {dd} {Mon} {yyyy} {hh}:{ii}:{ss} {tz} ("{Day}, {dd} {Mon} {yyyy} {hh}:{ii}:{ss} {tz}")
├─{Day}, {dd} {Mon} {yyyy} {hh}:{ii}:{ss} ("{Day}, {dd} {Mon} {yyyy} {hh}:{ii}:{ss}")
├─{Day}, {dd} {Mon} {yyyy} ("{Day}, {dd} {Mon} {yyyy}")
├─{yyyy}.{mm}.{dd} {hh}:{ii}:{ss} {tz} ("{yyyy}.{mm}.{dd} {hh}:{ii}:{ss} {tz}")
├─{yyyy}.{mm}.{dd} {hh}:{ii}:{ss} ("{yyyy}.{mm}.{dd} {hh}:{ii}:{ss}")
├─{yyyy}.{mm}.{dd} ("{yyyy}.{mm}.{dd}")
├─{yyyy}-{mm}-{dd} {hh}:{ii}:{ss} {tz} ("{yyyy}-{mm}-{dd} {hh}:{ii}:{ss} {tz}")
├─{yyyy}-{mm}-{dd} {hh}:{ii}:{ss} ("{yyyy}-{mm}-{dd} {hh}:{ii}:{ss}")
├─{yyyy}-{mm}-{dd} ("{yyyy}-{mm}-{dd}")
├─{yyyy}/{mm}/{dd} {hh}:{ii}:{ss} {tz} ("{yyyy}/{mm}/{dd} {hh}:{ii}:{ss} {tz}")
├─{yyyy}/{mm}/{dd} {hh}:{ii}:{ss} ("{yyyy}/{mm}/{dd} {hh}:{ii}:{ss}")
├─{yyyy}/{mm}/{dd} ("{yyyy}/{mm}/{dd}")
├─{dd}.{mm}.{yyyy} {hh}:{ii}:{ss} {tz} ("{dd}.{mm}.{yyyy} {hh}:{ii}:{ss} {tz}")
├─{dd}.{mm}.{yyyy} {hh}:{ii}:{ss} ("{dd}.{mm}.{yyyy} {hh}:{ii}:{ss}")
├─{dd}.{mm}.{yyyy} ("{dd}.{mm}.{yyyy}")
├─{dd}-{mm}-{yyyy} {hh}:{ii}:{ss} {tz} ("{dd}-{mm}-{yyyy} {hh}:{ii}:{ss} {tz}")
├─{dd}-{mm}-{yyyy} {hh}:{ii}:{ss} ("{dd}-{mm}-{yyyy} {hh}:{ii}:{ss}")
├─{dd}-{mm}-{yyyy} ("{dd}-{mm}-{yyyy}")
├─{dd}/{mm}/{yyyy} {hh}:{ii}:{ss} {tz} ("{dd}/{mm}/{yyyy} {hh}:{ii}:{ss} {tz}")
├─{dd}/{mm}/{yyyy} {hh}:{ii}:{ss} ("{dd}/{mm}/{yyyy} {hh}:{ii}:{ss}")
├─{dd}/{mm}/{yyyy} ("{dd}/{mm}/{yyyy}")
├─{mm}.{dd}.{yyyy} {hh}:{ii}:{ss} {tz} ("{mm}.{dd}.{yyyy} {hh}:{ii}:{ss} {tz}")
├─{mm}.{dd}.{yyyy} {hh}:{ii}:{ss} ("{mm}.{dd}.{yyyy} {hh}:{ii}:{ss}")
├─{mm}.{dd}.{yyyy} ("{mm}.{dd}.{yyyy}")
├─{mm}-{dd}-{yyyy} {hh}:{ii}:{ss} {tz} ("{mm}-{dd}-{yyyy} {hh}:{ii}:{ss} {tz}")
├─{mm}-{dd}-{yyyy} {hh}:{ii}:{ss} ("{mm}-{dd}-{yyyy} {hh}:{ii}:{ss}")
├─{mm}-{dd}-{yyyy} ("{mm}-{dd}-{yyyy}")
├─{mm}/{dd}/{yyyy} {hh}:{ii}:{ss} {tz} ("{mm}/{dd}/{yyyy} {hh}:{ii}:{ss} {tz}")
├─{mm}/{dd}/{yyyy} {hh}:{ii}:{ss} ("{mm}/{dd}/{yyyy} {hh}:{ii}:{ss}")
├─{mm}/{dd}/{yyyy} ("{mm}/{dd}/{yyyy}")
├─{yy}.{mm}.{dd} {hh}:{ii}:{ss} {tz} ("{yy}.{mm}.{dd} {hh}:{ii}:{ss} {tz}")
├─{yy}.{mm}.{dd} {hh}:{ii}:{ss} ("{yy}.{mm}.{dd} {hh}:{ii}:{ss}")
├─{yy}.{mm}.{dd} ("{yy}.{mm}.{dd}")
├─{yy}-{mm}-{dd} {hh}:{ii}:{ss} {tz} ("{yy}-{mm}-{dd} {hh}:{ii}:{ss} {tz}")
├─{yy}-{mm}-{dd} {hh}:{ii}:{ss} ("{yy}-{mm}-{dd} {hh}:{ii}:{ss}")
├─{yy}-{mm}-{dd} ("{yy}-{mm}-{dd}")
├─{yy}/{mm}/{dd} {hh}:{ii}:{ss} {tz} ("{yy}/{mm}/{dd} {hh}:{ii}:{ss} {tz}")
├─{yy}/{mm}/{dd} {hh}:{ii}:{ss} ("{yy}/{mm}/{dd} {hh}:{ii}:{ss}")
├─{yy}/{mm}/{dd} ("{yy}/{mm}/{dd}")
├─{dd}.{mm}.{yy} {hh}:{ii}:{ss} {tz} ("{dd}.{mm}.{yy} {hh}:{ii}:{ss} {tz}")
├─{dd}.{mm}.{yy} {hh}:{ii}:{ss} ("{dd}.{mm}.{yy} {hh}:{ii}:{ss}")
├─{dd}.{mm}.{yy} ("{dd}.{mm}.{yy}")
├─{dd}-{mm}-{yy} {hh}:{ii}:{ss} {tz} ("{dd}-{mm}-{yy} {hh}:{ii}:{ss} {tz}")
├─{dd}-{mm}-{yy} {hh}:{ii}:{ss} ("{dd}-{mm}-{yy} {hh}:{ii}:{ss}")
├─{dd}-{mm}-{yy} ("{dd}-{mm}-{yy}")
├─{dd}/{mm}/{yy} {hh}:{ii}:{ss} {tz} ("{dd}/{mm}/{yy} {hh}:{ii}:{ss} {tz}")
├─{dd}/{mm}/{yy} {hh}:{ii}:{ss} ("{dd}/{mm}/{yy} {hh}:{ii}:{ss}")
├─{dd}/{mm}/{yy} ("{dd}/{mm}/{yy}")
├─{mm}.{dd}.{yy} {hh}:{ii}:{ss} {tz} ("{mm}.{dd}.{yy} {hh}:{ii}:{ss} {tz}")
├─{mm}.{dd}.{yy} {hh}:{ii}:{ss} ("{mm}.{dd}.{yy} {hh}:{ii}:{ss}")
├─{mm}.{dd}.{yy} ("{mm}.{dd}.{yy}")
├─{mm}-{dd}-{yy} {hh}:{ii}:{ss} {tz} ("{mm}-{dd}-{yy} {hh}:{ii}:{ss} {tz}")
├─{mm}-{dd}-{yy} {hh}:{ii}:{ss} ("{mm}-{dd}-{yy} {hh}:{ii}:{ss}")
├─{mm}-{dd}-{yy} ("{mm}-{dd}-{yy}")
├─{mm}/{dd}/{yy} {hh}:{ii}:{ss} {tz} ("{mm}/{dd}/{yy} {hh}:{ii}:{ss} {tz}")
├─{mm}/{dd}/{yy} {hh}:{ii}:{ss} ("{mm}/{dd}/{yy} {hh}:{ii}:{ss}")
├─{mm}/{dd}/{yy} ("{mm}/{dd}/{yy}")
├─{yyyy}年{m}月{d}日 {hh}時{ii}分{ss}秒 ("{yyyy}年{m}月{d}日 {hh}時{ii}分{ss}秒")
├─{yyyy}年{m}月{d}日 {hh}:{ii}:{ss} {tz} ("{yyyy}年{m}月{d}日 {hh}:{ii}:{ss} {tz}")
├─{yyyy}年{m}月{d}日 ("{yyyy}年{m}月{d}日")
├─{yy}年{m}月{d}日 {hh}時{ii}分{ss}秒 ("{yy}年{m}月{d}日 {hh}時{ii}分{ss}秒")
├─{yy}年{m}月{d}日 {hh}:{ii}:{ss} {tz} ("{yy}年{m}月{d}日 {hh}:{ii}:{ss} {tz}")
├─{yy}年{m}月{d}日 ("{yy}年{m}月{d}日")
├─{yyyy}년 {m}월 {d}일 {hh}시 {ii}분 {ss}초 ("{yyyy}년 {m}월 {d}일 {hh}시 {ii}분 {ss}초")
├─{yyyy}년 {m}월 {d}일 {hh}:{ii}:{ss} {tz} ("{yyyy}년 {m}월 {d}일 {hh}:{ii}:{ss} {tz}")
├─{yyyy}년 {m}월 {d}일 ("{yyyy}년 {m}월 {d}일")
├─{yy}년 {m}월 {d}일 {hh}시 {ii}분 {ss}초 ("{yy}년 {m}월 {d}일 {hh}시 {ii}분 {ss}초")
├─{yy}년 {m}월 {d}일 {hh}:{ii}:{ss} {tz} ("{yy}년 {m}월 {d}일 {hh}:{ii}:{ss} {tz}")
├─{yy}년 {m}월 {d}일 ("{yy}년 {m}월 {d}일")
├─{yyyy}-{mm}-{dd}T{hh}:{ii}:{ss}{t:z} ("{yyyy}-{mm}-{dd}T{hh}:{ii}:{ss}{t:z}")
├─{d}. {m}. {yyyy} ("{d}. {m}. {yyyy}")
└─…Lain
```

__*Placeholder – Penjelasan – Contoh berdasarkan 2024-04-30T18:27:49+08:00.*__<br />
`{yyyy}` – Tahun – Misalnya, 2024.<br />
`{yy}` – Tahun yang disingkat – Misalnya, 24.<br />
`{Mon}` – Nama bulan yang disingkat (dalam bahasa Inggris) – Misalnya, Apr.<br />
`{mm}` – Bulan dengan angka nol di depannya – Misalnya, 04.<br />
`{m}` – Bulan – Misalnya, 4.<br />
`{Day}` – Nama hari yang disingkat (dalam bahasa Inggris) – Misalnya, Tue.<br />
`{dd}` – Hari dengan angka nol di depannya – Misalnya, 30.<br />
`{d}` – Hari – Misalnya, 30.<br />
`{hh}` – Jam dengan angka nol di depannya (menggunakan waktu 24 jam) – Misalnya, 18.<br />
`{h}` – Jam (menggunakan waktu 24 jam) – Misalnya, 18.<br />
`{ii}` – Menit dengan angka nol di depannya – Misalnya, 27.<br />
`{i}` – Menit – Misalnya, 27.<br />
`{ss}` – Detik dengan angka nol di depannya – Misalnya, 49.<br />
`{s}` – Detik – Misalnya, 49.<br />
`{tz}` – Zona waktu (tanpa titik dua) – Misalnya, +0800.<br />
`{t:z}` – Zona waktu (dengan titik dua) – Misalnya, +08:00.

##### "ipaddr" `[string]`
- Di mana menemukan alamat IP dari permintaan yang terhubung? Berguna untuk layanan seperti Cloudflare. Default = REMOTE_ADDR. PERINGATAN: Jangan ganti ini kecuali Anda memahami konsekuensinya.

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (Default)")
└─…Lain
```

Lihat juga:
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid forwarded_for configuration directive](https://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### "delete_on_sight" `[bool]`
- Mengaktifkan direktif ini akan menginstruksikan skrip untuk berusaha secepatnya menghapus file apa pun yang ditemukannya selama scan yang mencocokkan pada kriteria deteksi apa pun, baik melalui tanda tangan atau yang lain. File yang diidentifikasi sebagai "bersih" tidak akan disentuh. Dalam kasus arsip, seluruh arsip akan dihapus, terlepas dari apakah file tersebut hanya salah satu dari beberapa file yang terdapat dalam arsip. Untuk kasus pemindaian upload file biasanya, tidak cocok untuk Mengaktifkan direktif ini, karena biasanya, PHP akan secara otomatis menyatukan isi dari cache ketika eksekusi selesai, berarti bahwa dia akan selalu menghapus file terupload apa pun melalui server jika tidak dipindahkan, dikopi, atau dihapus sebelumnya. Direktif tersebut ditambahkan di sini sebagai ukuran keamanan ekstra untuk semua salinan PHP yang tidak selalu bersikap pada perilaku yang diharapkan. False = Setelah pemindahaian, biarkan file [Default]; True = Setelah pemindaian, jika bukan bersih, menghapusnya langsung.

##### "lang" `[string]`
- Tentukan bahasa default untuk phpMussel.

```
lang
├─af ("Afrikaans")
├─ar ("العربية")
├─bg ("Български")
├─bn ("বাংলা")
├─bs ("Bosanski")
├─ca ("Català")
├─cs ("Čeština")
├─de ("Deutsch")
├─en ("English (AU/GB/NZ)")
├─en-CA ("English (CA)")
├─en-US ("English (US)")
├─es ("Español")
├─fa ("فارسی")
├─fr ("Français (FR)")
├─fr-CA ("Français (CA)")
├─gl ("Galego")
├─gu ("ગુજરાતી")
├─he ("עברית")
├─hi ("हिंदी")
├─hr ("Hrvatski")
├─id ("Bahasa Indonesia")
├─it ("Italiano")
├─ja ("日本語")
├─ko ("한국어")
├─lv ("Latviešu")
├─ml ("മലയാളം")
├─mr ("मराठी")
├─ms ("Bahasa Melayu")
├─nl ("Nederlands")
├─no ("Norsk")
├─pa ("ਪੰਜਾਬੀ")
├─pl ("Polski")
├─pt-BR ("Português (Brasil)")
├─pt-PT ("Português (Europeu)")
├─ro ("Română")
├─ru ("Русский")
├─sv ("Svenska")
├─sr ("Српски")
├─ta ("தமிழ்")
├─th ("ภาษาไทย")
├─tr ("Türkçe")
├─uk ("Українська")
├─ur ("اردو")
├─vi ("Tiếng Việt")
├─zh-Hans ("中文（简体）")
└─zh-Hant ("中文（傳統）")
```

##### "lang_override" `[bool]`
- Melokalisasikan sesuai dengan HTTP_ACCEPT_LANGUAGE jika memungkinkan? True = Ya [Default]; False = Tidak.

##### "scan_cache_expiry" `[int]`
- Untuk berapa lama harus phpMussel cache hasil-hasil? Nilai adalah jumlah detik untuk cache hasil-hasil untuk. Default adalah 21600 detik (6 jam); Nilai 0 akan menonaktifkan caching hasil-hasil.

##### "maintenance_mode" `[bool]`
- Aktifkan modus perawatan? True = Ya; False = Tidak [Default]. Nonaktifkan semuanya selain front-end. Terkadang berguna saat memperbarui CMS, kerangka kerja, dll.

##### "statistics" `[bool]`
- Lacak statistik penggunaan phpMussel? True = Ya; False = Tidak [Default].

##### "hide_version" `[bool]`
- Sembunyikan informasi versi dari log dan output halaman? True = Ya; False = Tidak [Default].

##### "disabled_channels" `[string]`
- Ini dapat digunakan untuk mencegah phpMussel dari menggunakan saluran tertentu saat mengirim permintaan.

```
disabled_channels
├─GitHub ("GitHub")
├─BitBucket ("BitBucket")
├─VirusTotal_HTTPS ("VirusTotal (HTTPS)")
└─VirusTotal_HTTP ("VirusTotal (HTTP)")
```

##### "request_proxy" `[string]`
- Jika Anda ingin permintaan keluar dikirim melalui proxy, tentukan proxy tersebut di sini. Jika tidak, biarkan ini kosong.

##### "request_proxyauth" `[string]`
- Jika mengirim permintaan keluar melalui proxy dan jika proxy tersebut memerlukan nama pengguna dan kata sandi, tentukan nama pengguna dan kata sandi tersebut di sini (misalnya, `user:pass`). Jika tidak, biarkan ini kosong.

##### "default_timeout" `[int]`
- Batas waktu default yang digunakan untuk permintaan eksternal? Default = 12 detik.

#### "signatures" (Kategori)
Konfigurasi untuk tanda tangan, file tanda tangan, dll.

##### "active" `[string]`
- Daftar file tanda tangan yang aktif, dipisahkan oleh koma. Catat: File tanda tangan harus diinstal pertama-tama, sebelum Anda dapat mengaktifkannya. Agar file test berfungsi dengan benar, file tanda tangan harus diinstal dan diaktifkan.

##### "fail_silently" `[bool]`
- Seharusnya laporan phpMussel ketika file tanda tangan hilang atau dikorup? Jika `fail_silently` dinonaktifkan, file dikorup dan hilang akan dilaporkan ketika pemindaian, dan jika `fail_silently` diaktifkan, file dikorup dan hilang akan diabaikan, dengan pemindaian melaporkan untuk file-file ini bahwa tidak ada masalah. Harus ini dibiarkan sendirian jika Anda pernah mengalami crash atau masalah lain. False = Dinonaktifkan; True = Diaktifkan [Default].

##### "fail_extensions_silently" `[bool]`
- Seharusnya laporan phpMussel ketika ekstensi hilang? Jika `fail_extensions_silently` dinonaktifkan, ekstensi hilang akan dilaporkan ketika pemindaian, dan jika `fail_extensions_silently` diaktifkan, ekstensi hilang akan diabaikan, dengan pemindaian melaporkan untuk file-file ini bahwa tidak ada masalah. Menonaktifkan direktif ini berpotensi dapat meningkatkan keamanan Anda, tetapi juga dapat menyebabkan peningkatan positif palsu. False = Dinonaktifkan; True = Diaktifkan [Default].

##### "detect_adware" `[bool]`
- Harus phpMussel menggunakan tanda tangan untuk mendeteksi adware? False = Tidak; True = Ya [Default].

##### "detect_joke_hoax" `[bool]`
- Harus phpMussel menggunakan tanda tangan untuk mendeteksi lelucon/kebohongan malware/virus? False = Tidak; True = Ya [Default].

##### "detect_pua_pup" `[bool]`
- Harus phpMussel menggunakan tanda tangan untuk mendeteksi PUAs/PUPs? False = Tidak; True = Ya [Default].

##### "detect_packer_packed" `[bool]`
- Harus phpMussel menggunakan tanda tangan untuk mendeteksi pengepakan dan file dikemas? False = Tidak; True = Ya [Default].

##### "detect_shell" `[bool]`
- Harus phpMussel menggunakan tanda tangan untuk mendeteksi skrip shell? False = Tidak; True = Ya [Default].

##### "detect_deface" `[bool]`
- Harus phpMussel menggunakan tanda tangan untuk mendeteksi perusakan dan perusak? False = Tidak; True = Ya [Default].

##### "detect_encryption" `[bool]`
- Harus phpMussel mendeteksi dan memblokir file terenkripsi? False = Tidak; True = Ya [Default].

##### "heuristic_threshold" `[int]`
- Ada tanda tangan tertentu dari phpMussel yang dimaksudkan untuk mengidentifikasi kualitas yang mencurigakan dan berpotensi berbahaya pada file-file yang di-upload tanpa di diri mereka mengidentifikasi file-file yang di-upload spesifik sebagai berbahaya. Ini "threshold" nilai memberitahu phpMussel apa total berat maksimum untuk kualitas yang mencurigakan dan berpotensi berbahaya pada file-file yang di-upload yang diijinkan adalah sebelum file-file yang akan diidentifikasi sebagai berbahaya. Definisi berat dalam konteks ini adalah jumlah total kualitas mencurigakan dan berpotensi berbahaya diidentifikasi. Secara default, nilai ini akan ditetapkan sebagai 3. Sebuah nilai lebih rendah umumnya akan menghasilkan sebagai lebih tinggi positif palsu kejadian tetapi sebuah jumlah lebih tinggi file berbahaya diidentifikasi, sedangkan sebuah nilai lebih tinggi umumnya akan menghasilkan sebagai lebih rendah positif palsu kejadian tetapi sebuah jumlah lebih rendah pada file berbahaya yang diidentifikasi. Ini umumnya terbaik untuk meninggalkan nilai ini di default kecuali jika Anda mengalami masalah berhubungan dengan itu.

#### "files" (Kategori)
Rincian cara menangani file saat memindai.

##### "filesize_limit" `[string]`
- Batas ukuran file dalam KB. 65536 = 64MB [Default]; 0 = Tidak ada batasa (selalu bertanda abu-abu), nilai angka positif apa pun diterima. Ini dapat berguna ketika batasan konfigurasi PHP Anda membatasi jumah memori dari proses yang dapat ditampungnya atau jika konfigurasi PHP Anda membatasi jumlah ukuran upload Anda.

##### "filesize_response" `[bool]`
- Apa yang Anda lakukan dengan file-file yang melebihi batasan ukuran (jika ada). False = Bertanda putih; True = Bertanda hitam [Default].

##### "filetype_whitelist" `[string]`
- Daftar Putih:

__Bagaimana ini bekerja.__ Jika sistem Anda hanya mengizinkan jenis file spesifik menjadi diupload, atau jika sistem Anda secara eksplisit menolak jenis file-file tertentu, menspesifikasikan jenis file dalam bertanda putih, bertanda hitam dan bertanda abu-abu dapat menaikkan kecepatan dari pemindaian dilakukan dengan mengizinkan skrip untuk mengabaikan jenis file tertentu. Format adalah CSV (nilai yang dipisahkan koma).

__Urutan pemrosesan logis.__ Jika jenis file bertanda putih, jangan memindai dan jangan memblokir file, dan jangan memeriksa file terhadap daftar hitam atau daftar abu-abu. Jika jenis file bertanda hitam, jangan memindai file tetapi memblokir bagaimanapun, dan jangan memeriksa file terhadap daftar abu-abu. Jika daftar abu-abu yang kosong atau jika daftar abu-abu tidak kosong dan jenis file bertanda abu-abu, memindai file seperti biasa dan menentukan apakah untuk memblokir berdasarkan hasil memindai, tetapi jika daftar abu-abu tidak kosong dan jenis file tidak bertanda abu-abu, memperlakukan seolah olah bertanda hitam, demikian tidak memindai tetapi memblokir itu bagaimanapun.

##### "filetype_blacklist" `[string]`
- Daftar Hitam:

__Bagaimana ini bekerja.__ Jika sistem Anda hanya mengizinkan jenis file spesifik menjadi diupload, atau jika sistem Anda secara eksplisit menolak jenis file-file tertentu, menspesifikasikan jenis file dalam bertanda putih, bertanda hitam dan bertanda abu-abu dapat menaikkan kecepatan dari pemindaian dilakukan dengan mengizinkan skrip untuk mengabaikan jenis file tertentu. Format adalah CSV (nilai yang dipisahkan koma).

__Urutan pemrosesan logis.__ Jika jenis file bertanda putih, jangan memindai dan jangan memblokir file, dan jangan memeriksa file terhadap daftar hitam atau daftar abu-abu. Jika jenis file bertanda hitam, jangan memindai file tetapi memblokir bagaimanapun, dan jangan memeriksa file terhadap daftar abu-abu. Jika daftar abu-abu yang kosong atau jika daftar abu-abu tidak kosong dan jenis file bertanda abu-abu, memindai file seperti biasa dan menentukan apakah untuk memblokir berdasarkan hasil memindai, tetapi jika daftar abu-abu tidak kosong dan jenis file tidak bertanda abu-abu, memperlakukan seolah olah bertanda hitam, demikian tidak memindai tetapi memblokir itu bagaimanapun.

##### "filetype_greylist" `[string]`
- Daftar Abu-Abu:

__Bagaimana ini bekerja.__ Jika sistem Anda hanya mengizinkan jenis file spesifik menjadi diupload, atau jika sistem Anda secara eksplisit menolak jenis file-file tertentu, menspesifikasikan jenis file dalam bertanda putih, bertanda hitam dan bertanda abu-abu dapat menaikkan kecepatan dari pemindaian dilakukan dengan mengizinkan skrip untuk mengabaikan jenis file tertentu. Format adalah CSV (nilai yang dipisahkan koma).

__Urutan pemrosesan logis.__ Jika jenis file bertanda putih, jangan memindai dan jangan memblokir file, dan jangan memeriksa file terhadap daftar hitam atau daftar abu-abu. Jika jenis file bertanda hitam, jangan memindai file tetapi memblokir bagaimanapun, dan jangan memeriksa file terhadap daftar abu-abu. Jika daftar abu-abu yang kosong atau jika daftar abu-abu tidak kosong dan jenis file bertanda abu-abu, memindai file seperti biasa dan menentukan apakah untuk memblokir berdasarkan hasil memindai, tetapi jika daftar abu-abu tidak kosong dan jenis file tidak bertanda abu-abu, memperlakukan seolah olah bertanda hitam, demikian tidak memindai tetapi memblokir itu bagaimanapun.

##### "check_archives" `[bool]`
- Berusaha mencek isi file terkompress? False = Tidak (Tidak mencek); True = Ya (Mencek) [Default]. Didukung: 7Z/7ZIP, AAR, APK, AR/DEB, BZ/BZIP2, CAB, EAR, GZ/GZIP, ISO, JAR, LHA/LZH, LZF, LZMA, PHAR, RAR, TAR, TBZ, TGZ, TXZ, TZST, WAR, XZ, Z, ZIP, ZSTD.

##### "filesize_archives" `[bool]`
- Memperlalaikan ukuran daftar hitam/putih dari isi file terkompress? False = Tidak (Bertanda abu-abu semua); True = Ya [Default].

##### "filetype_archives" `[bool]`
- Memperlalaikan jenis file daftar hitam/putih dari isi file terkompress? False = Tidak (Bertanda abu-abu semua) [Default]; True = Ya.

##### "max_recursion" `[int]`
- Batas kedalaman rekursi maksimum untuk arsip. Default = 3.

##### "block_encrypted_archives" `[bool]`
- Mendeteksi dan memblokir arsip terenkripsi serta kontainer terenkripsi lainnya (seperti dokumen PDF dan dokumen Microsoft Office yang dilindungi kata sandi)? Karena phpMussel tidak mampu memindai isi arsip dan kontainer terenkripsi, itu mungkin bahwa enkripsi dapat digunakan oleh penyerang sebagai sarana mencoba untuk memotong phpMussel, anti-virus pemindai dan perlindungan mirip lainnya. Memblokir hal-hal ini dapat membantu mengurangi risiko tersebut. Jika tidak diblokir, pemindaian dilaporkan hanya bersifat parsial. False = Tidak; True = Ya [Default].

##### "max_files_in_archives" `[int]`
- Jumlah maksimum file yang akan dipindai dari dalam arsip sebelum membatalkan pemindaian. Default = 0 (tidak ada maksimal).

##### "max_decompressed_entry_size" `[string]`
- Ukuran maksimum yang diperbolehkan bagi suatu bagian konten setelah didekompresi atau didekode saat phpMussel memindai file terkompresi (seperti GZ, BZ, XZ, Zstandard, LZMA, Z, dan LZF), file di dalam arsip (seperti ZIP, RAR, 7Z, CAB, ISO, LHA, PHAR, dan AR), serta konten dalam dokumen PDF dan file majemuk OLE (seperti dokumen Microsoft Office versi lama). Arsip TAR tidak terdampak, karena isinya tidak dikompresi. Konten yang melebihi ukuran ini akan dipotong hingga mencapai ukuran tersebut. Default = 32MB. Nilai nol atau kurang dari itu akan mengembalikan pengaturan ke default (sengaja tidak disediakan pengaturan untuk "tanpa batas", karena hal tersebut akan membuat phpMussel rentan terhadap "bom dekompresi"). Proses pemindaian membutuhkan memori beberapa kali lebih besar daripada ukuran data yang dipindai, oleh karena itu, seperti halnya direktif scannable_threshold, nilai ini sebaiknya tidak melebihi kira-kira seperlima dari memori yang dialokasikan untuk PHP (phpMussel akan mengurangi batas tersebut secara otomatis jika memori yang tersedia untuk PHP terbatas). Nilai ini tidak boleh melebihi batas ukuran total.

##### "max_decompressed_total_size" `[string]`
- Ukuran gabungan maksimum yang dapat dicapai oleh seluruh, konten setelah didekompresi atau didekode, yang diekstrak dari satu arsip (seperti ZIP, RAR, 7Z, CAB, ISO, LHA, PHAR, atau AR), dokumen PDF atau file majemuk OLE (seperti dokumen Microsoft Office versi lama) saat phpMussel memindai isi file tersebut. Setelah ukuran ini tercapai, konten selanjutnya tidak lagi diekstraksi. Default = 128MB. Nilai nol atau kurang dari itu akan mengembalikan pengaturan ke default. Direktif ini ada untuk mencegah sebuah berkas kecil menghabiskan memori secara berlebihan saat didekode. Seperti halnya batas ukuran entri, nilai ini dikurangi secara otomatis saat memori yang tersedia untuk PHP tinggal sedikit.

##### "chameleon_from_php" `[bool]`
- Cari header PHP tidak di dalam file-file PHP atau file terkompress. False = Dinonaktifkan; True = Diaktifkan.

##### "can_contain_php_file_extensions" `[string]`
- Daftar ekstensi file diperbolehkan untuk berisi kode PHP, dipisahkan oleh koma. Jika deteksi serangan chameleon PHP diaktifkan, file yang berisi kode PHP, yang memiliki ekstensi yang tidak ada dalam daftar ini, akan terdeteksi sebagai serangan chameleon PHP.

##### "chameleon_from_exe" `[bool]`
- Cari header yang dapat dieksekusi di dalam file-file yang dapat dieksekusi atau file terkompress yang dikenali dan untuk file dapat dieksekusi yang headernya tidak benar. False = Dinonaktifkan; True = Diaktifkan.

##### "chameleon_to_archive" `[bool]`
- Mendeteksi header yang salah dalam arsip dan file terkompresi. Didukung: 7Z/7ZIP, AAR, APK, AR/DEB, BZ/BZIP2, CAB, EAR, GZ/GZIP, JAR, LHA/LZH, LZ4, LZIP, RAR, TBZ, TGZ, TXZ, TZST, WAR, XZ, ZIP, ZSTD. False = Dinonaktifkan; True = Diaktifkan.

##### "chameleon_to_doc" `[bool]`
- Cari dokumen office yang header nya tidak benar. Didukung: DOC, DOCM, DOCX, DOT, DOTM, DOTX, ODF, ODG, ODP, ODS, ODT, OTG, OTP, OTS, OTT, POT, POTM, POTX, PPA, PPAM, PPS, PPSM, PPSX, PPT, PPTM, PPTX, SLDM, SLDX, WIZ, XLA, XLAM, XLM, XLS, XLSB, XLSM, XLSX, XLT, XLTM, XLTX, XLW. False = Dinonaktifkan; True = Diaktifkan.

##### "chameleon_to_img" `[bool]`
- Cari gambar yang header nya tidak benar. Didukung: BMP, DIB, PNG, GIF, JPEG, JPG, XCF, PSD, PDD, WEBP. False = Dinonaktifkan; True = Diaktifkan.

##### "chameleon_to_pdf" `[bool]`
- Cari file PDF yang headernya tidak benar. False = Dinonaktifkan; True = Diaktifkan.

##### "archive_file_extensions" `[string]`
- Ekstensi file terkompres yang dikenali (format nya CSV; seharusnya hanya menambah atau menghapus ketika masalah terjadi; tidak cocok langsung menghapus karena dapat menyebabkan angka positif yang salah terjadi pada file terkompres, di mana juga menambahkan deteksi; memodifikasi dengan peringatan; juga dicatat bahwa ini tidak memberi efek pada file terkompress apa yang dapat dan tidak dapat di analisis pada level isi). Daftar sebagaimana defaultnya, memberi daftar format-format yang digunakan yang paling umum melalui melalui mayoritas sistem dan CMS, tetapi bermaksud tidak komprehensif.

##### "block_control_characters" `[bool]`
- Memblokir file apa pun yang berisi karakter pengendali (lain dari baris baru)? Jika Anda hanya sedang mengupload file teks biasa, maka Anda dapat menghidupkan opsi ini untuk menyediakan perlindungan tambahan ke sistem Anda. Bagaimanapun jika Anda mengupload apa pun lebih dari file teks biasa, menghidupkan opsi ini mungkin mengakibatkan angka positif salah. False = Jangan memblokirnya [Default]; True = Memblokirnya.

##### "corrupted_exe" `[bool]`
- File korup dan diurai kesalahan. False = Mengabaikan; True = Memblokir [Default]. Mendeteksi dan memblokir file PE (Portable Executable) berpotensi korup? Sering (tetapi tidak selalu), ketika aspek-aspek tertentu dari file PE yang korup atau tidak bisa diurai dengan benar, itu dapat menjadi indikasi dari infeksi virus. Proses yang digunakan oleh sebagian besar program anti-virus untuk mendeteksi virus dalam file PE memerlukan parsing file-file dengan cara tertentu, yang, jika programmer virus menyadari, secara khusus akan mencoba untuk mencegah, untuk memungkinkan virus mereka untuk tetap tidak terdeteksi.

##### "decode_threshold" `[string]`
- Ambang batas dengan panjang file mentah yang dalam decode perintah harus terdeteksi (dalam kasus ada masalah kinerja sementara pemindaian). Default = 512KB. Nol atau nilai null menonaktifkan ambang batas (menghapus apa pun batasan berdasarkan ukuran file).

##### "scannable_threshold" `[string]`
- Ambang batas dengan panjang file mentah yang phpMussel diperbolehkan untuk membaca dan memindai (dalam kasus ada masalah kinerja sementara pemindaian). Default = 32MB. Nol atau nilai null menonaktifkan ambang batas. Umumnya, nilai ini tidak seharusnya kurang dari ukuran file rata-rata upload file yang Anda inginkan dan Anda harapkan untuk menerima ke server atau website, tidak seharusnya lebih dari direktif filesize_limit, dan tidak seharusnya lebih dari sekitar seperlima dari total alokasi memori yang diijinkan ke PHP melalui file konfigurasi "php.ini". Direktif ini ada untuk mencegah phpMussel menggunakan terlalu banyak memori (yang bisa mencegah dari yang berhasil memindai file di atas tertentu ukuran file).

##### "allow_leading_trailing_dots" `[bool]`
- Izinkan memimpin dan mengikuti titik-titik dalam nama file? Ini kadang-kadang dapat digunakan untuk menyembunyikan file, atau untuk mengelabui beberapa sistem agar memungkinkan direktori traversal. False = Jangan izinkan [Default]. True = Izinkan.

##### "block_macros" `[bool]`
- Cobalah memblokir semua file yang mengandung macro? Beberapa jenis dokumen dan spreadsheet mungkin berisi makro yang dapat dijalankan, sehingga menyediakan vektor berbahaya berpotensi. False = Jangan blokirkan [Default]; True = Blokirkan.

##### "only_allow_images" `[bool]`
- Bila diset ke true, file apa pun ditemukan oleh pemindai yang bukan gambar akan segera ditandai, tanpa dipindai. Ini dapat membantu mengurangi waktu yang dibutuhkan untuk menyelesaikan pemindaian dalam beberapa kasus. Diset ke false secara default.

##### "entropy_limit" `[float]`
- Batas entropi untuk tanda tangan yang menggunakan data yang dinormalisasi (defaultnya 7.7). Dalam konteks ini, entropi didefinisikan sebagai entropi shannon dari konten file yang sedang dipindai. Ketika batas entropi dan batas ukuran file entropi terlampaui, untuk mengurangi risiko positif palsu, beberapa tanda tangan yang menggunakan data ternormalisasi akan diabaikan.

##### "entropy_filesize_limit" `[string]`
- Batas ukuran file entropi untuk tanda tangan yang menggunakan data yang dinormalisasi (defaultnya 256KB). Ketika batas entropi dan batas ukuran file entropi terlampaui, untuk mengurangi risiko positif palsu, beberapa tanda tangan yang menggunakan data ternormalisasi akan diabaikan.

#### "quarantine" (Kategori)
Konfigurasi untuk karantina.

##### "quarantine_key" `[string]`
- phpMussel dapat mengarantina upload file yang diblokir, jika ini adalah sesuatu yang Anda ingin lakukan. Pengguna biasa dari phpMussel yang hanya ingin memproteksi website mereka dan/atau lingkungan hosting mereka tanpa memiliki minat dalam-dalam menganalisis setiap ditandai upload file harus meninggalkan fungsi ini dinonaktifkan, tetapi setiap pengguna yang tertarik pada analisis lebih lanjut dari ditandai upload file bagi penelitian malware atau untuk hal-hal seperti serupa harus mengaktifkan fungsi ini. Mengarantina ditandai upload file dapat kadang-kadang juga membantu dalam men-debug false-positif, jika ini adalah sesuatu yang sering terjadi untuk Anda. Untuk menonaktifkan fungsi karantina, meninggalkan `quarantine_key` direktif kosong, atau menghapus isi dari direktif ini jika tidak sudah kosong. Untuk mengaktifkan fungsi karantina, masukkan beberapa nilai dalam direktif ini. `quarantine_key` adalah fitur keamanan penting dari fungsi karantina diharuskan sebagai sarana untuk mencegah fungsi karantina dari dieksploitasi oleh penyerang potensial dan sebagai sarana mencegah eksekusi potensi file yang disimpan dalam karantina. `quarantine_key` harus diperlakukan dengan cara yang sama seperti kata sandi Anda: Semakin lama semakin baik, dan menjaganya diproteksi erat. Bagi efek terbaik, gunakan dalam hubungannya dengan `delete_on_sight`.

##### "quarantine_max_filesize" `[string]`
- Ukuran file maksimum yang diijinkan dari file yang akan dikarantina. File yang lebih besar dari nilai yang ditentukan di bawah ini TIDAK akan dikarantina. Direktif ini penting sebagai sarana untuk membuat lebih sulit bagi setiap penyerang potensial untuk banjir karantina Anda dengan file yang tidak diinginkan berpotensi menyebabkan penggunaan file kelebihan pada layanan hosting Anda. Default = 2MB.

##### "quarantine_max_usage" `[string]`
- Penggunaan memori maksimal yang diijinkan untuk karantina. Jika total penggunaan memori oleh karantina mencapai nilai ini, file yang dikarantina tertua akan dihapus sampai total penggunaan memori tidak lagi mencapai nilai ini. Direktif ini penting sebagai sarana untuk membuat lebih sulit bagi setiap penyerang potensial untuk banjir karantina Anda dengan file yang tidak diinginkan berpotensi menyebabkan penggunaan file kelebihan pada layanan hosting Anda. Default = 64MB.

##### "quarantine_max_files" `[int]`
- Jumlah maksimum file yang dapat ada di karantina. Ketika file baru ditambahkan ke karantina, jika nomor ini terlampaui, file lama akan dihapus hingga sisanya tidak lagi melebihi nomor ini. Default = 100.

#### "virustotal" (Kategori)
Konfigurasi untuk integrasi Virus Total.

##### "vt_public_api_key" `[string]`
- Secara fakultatif, phpMussel mampu memindai file menggunakan API Virus Total sebagai cara untuk memberikan tingkat sangat ditingkatkan perlindungan terhadap virus, trojan, malware dan ancaman lainnya. Secara default, file pemindaian menggunakan API Virus Total dinonaktifkan. Untuk mengaktifkannya, kunci API dari Virus Total diperlukan. Karena manfaat yang signifikan bahwa ini bisa memberikan kepada Anda, itu adalah sesuatu yang sangat direkomendasi mengaktifkan. Perlu diketahui, bagaimanapun, menggunakan API Virus Total, Anda __*HARUS*__ setuju untuk Terms of Service dan Anda __*HARUS*__ mematuhi semua pedoman terkait dijelaskan oleh Virus Total dokumentasi! Anda TIDAK diizinkan untuk menggunakan fungsi ini KECUALI KALAU: Anda membaca dan setuju untuk Terms of Service dari Virus Total dan API mereka. Anda membaca dan memahami, setidaknya, mukadimah dari Virus Total dokumentasi API (semuanya setelah "VirusTotal Public API v2.0" tetapi sebelum "Contents").

Lihat juga:
- [Terms of Service](https://www.virustotal.com/en/about/terms-of-service/)
- [Getting started](https://developers.virustotal.com/reference)

##### "vt_suspicion_level" `[int]`
- Secara default, phpMussel akan membatasi file dipindai menggunakan API Virus Total untuk file-file yang dianggap "mencurigakan". Anda dapat menyesuaikan pembatasan ini dengan mengubah nilai direktif `vt_suspicion_level`.

```
vt_suspicion_level
├─0 ("Pindai hanya file dengan bobot heuristik."): File akan dipindai hanya jika memiliki bobot heuristik. Bobot heuristik
│ dapat ditimbulkan dari tanda tangan yang dimaksudkan untuk menangkap sidik
│ jari umum yang terkait dengan infeksi potensial yang tidak selalu menjamin
│ infeksi. Pencarian, dalam kasus tersebut, dapat berfungsi untuk memberikan
│ pendapat kedua untuk hasil yang membenarkan kecurigaan tetapi tidak
│ memberikan kepastian apa pun.
├─1 ("Pindai file dengan bobot heuristik, file yang dapat dieksekusi, dan file yang berpotensi berisi data yang dapat dieksekusi."): Contoh file yang dapat dieksekusi, dan file yang berpotensi berisi data yang
│ dapat dieksekusi, termasuk file Windows PE, file Linux ELF, file Mach-O,
│ file DOCX, file ZIP, dsb.
└─2 (Pindai semua file.)
```

##### "vt_weighting" `[int]`
- Apakah Anda ingin phpMussel menerapkan hasil pemindaian menggunakan API Virus Total sebagai deteksi atau deteksi pembobotan? Direktif ini ada, karena, meskipun memindai file menggunakan mesin-mesin kelipatan (sebagai Virus Total melakukannya) harus menghasilkan tingkat deteksi meningkat (dan demikian lebih banyak file berbahaya tertangkap), juga dapat menghasilkan jumlah yang lebih banyak dari positif palsu, dan demikian, dalam kondisi beberapa, hasil pemindaian dapat digunakan lebih efektif sebagai nilai keyakinan daripada daripada sebagai kesimpulan definitif. Jika nilai 0 digunakan, hasil pemindaian menggunakan API Virus Total akan diaplikasikan sebagai pendeteksian, dan demikian, jika mesin-mesin digunakan oleh Virus Total menandai file dipindai sebagai berbahaya, phpMussel akan menganggap file yang berbahaya. Jika nilai lain yang digunakan, hasil pemindaian menggunakan API Virus Total akan diaplikasikan sebagai deteksi pembobotan, dan demikian, jumlah mesin digunakan oleh Virus Total menandai file dipindai sebagai berbahaya akan berfungsi sebagai nilai keyakinan (atau deteksi pembobotan) untuk jika file dipindai harus dianggap berbahaya oleh phpMussel (nilai digunakan akan mewakili nilai keyakinan minimum atau pembobotan minimum diperlukan untuk dianggap berbahaya). Nilai 0 digunakan secara default.

##### "vt_quota_rate" `[int]`
- Menurut Virus Total dokumentasi API, itu terbatas untuk paling 4 permintaan dalam bentuk apa pun dalam jangka waktu 1 menit diberikan. Jika Anda menjalankan sebuah honeyclient, honeypot atau otomatisasi lainnya yang akan menyediakan file untuk VirusTotal dan tidak hanya mengambil laporan Anda berhak untuk kuota permintaan lebih tinggi. Secara default, phpMussel ketat akan mematuhi keterbatasan ini, tetapi karena kemungkinan kuota ini sedang meningkat, dua direktif ini yang disediakan sebagai sarana bagi Anda untuk menginstruksikan phpMussel tentang apa batas harus dipatuhi. Kecuali Anda telah diperintahkan untuk melakukannya, itu tidak direkomendasikan bagi Anda untuk meningkat nilai-nilai ini, tetapi jika Anda mengalami masalah berkaitan dengan mencapai kuota Anda, penurunan nilai-nilai ini kadang __*DAPAT*__ membantu Anda bagi berurusan dengan masalah-masalah ini. Batas Anda ditentukan sebagai `vt_quota_rate` permintaan dalam bentuk apa pun dalam jangka waktu `vt_quota_time` menit.

##### "vt_quota_time" `[int]`
- (Lihat uraian di atas).

#### "urlscanner" (Kategori)
Konfigurasi untuk pemindai URL.

##### "google_api_key" `[string]`
- Memungkinkan pemeriksaan API ke Google Safe Browsing API ketika kunci API diperlukan didefinisikan.

Lihat juga:
- [Google API Console](https://console.developers.google.com/)

##### "maximum_api_lookups" `[int]`
- Jumlah maksimum pemeriksaan API melakukan per iterasi memindai individual. Karena setiap API pemeriksaan akan menambah tambahan waktu total dibutuhkan untuk menyelesaikan setiap iterasi pemindaian, Anda mungkin ingin menetapkan batasan untuk mempercepat proses pemindaian secara keseluruhan. Bila diset untuk 0, sejumlah maksimum tidak akan diterapkan. Diset untuk 10 secara default.

##### "maximum_api_lookups_response" `[bool]`
- Apa yang harus dilakukan jika jumlah maksimal pemeriksaan API dilampaui? False = Jangan melakukan apa-apa (melanjutkan pemrosesan) [Default]; True = Menandai/Memblokir file.

##### "cache_time" `[int]`
- Berapa lama (dalam detik) harus hasil API untuk disimpan dalam cache? Default adalah 3600 detik (1 jam).

#### "legal" (Kategori)
Konfigurasi untuk persyaratan hukum.

##### "pseudonymise_ip_addresses" `[bool]`
- Pseudonimisasikan alamat IP saat menulis file log? True = Ya [Default]; False = Tidak.

##### "privacy_policy" `[string]`
- Alamat dari kebijakan privasi yang relevan untuk ditampilkan di footer dari setiap halaman yang dihasilkan. Spesifikasikan URL, atau biarkan kosong untuk menonaktifkan.

#### "supplementary_cache_options" (Kategori)
Opsi cache tambahan. Catat: Mengubah nilai ini berpotensi membuat Anda keluar.

##### "prefix" `[string]`
- Nilai yang ditentukan di sini akan ditambahkan ke awal kunci untuk semua entri di cache. Default = "phpMussel_". Ketika beberapa instalasi ada di server, ini dapat berguna untuk menjaga cache mereka terpisah.

##### "enable_apcu" `[bool]`
- Menentukan apakah akan mencoba menggunakan APCu untuk cache. Default = True.

##### "enable_memcached" `[bool]`
- Menentukan apakah akan mencoba menggunakan Memcached untuk cache. Default = False.

##### "enable_redis" `[bool]`
- Menentukan apakah akan mencoba menggunakan Redis untuk cache. Default = False.

##### "enable_pdo" `[bool]`
- Menentukan apakah akan mencoba menggunakan PDO untuk cache. Default = False.

##### "memcached_host" `[string]`
- Nilai host Memcached. Default = localhost.

##### "memcached_port" `[int]`
- Nilai port Memcached. Default = "11211".

##### "redis_host" `[string]`
- Nilai host Redis. Default = localhost.

##### "redis_port" `[int]`
- Nilai port Redis. Default = "6379".

##### "redis_timeout" `[float]`
- Nilai batas waktu Redis. Default = "2.5".

##### "redis_database_number" `[int]`
- Nomor basis data Redis. Default = 0. Catat: Tidak dapat menggunakan nilai selain 0 dengan Redis Cluster.

##### "pdo_dsn" `[string]`
- Nilai DSN PDO. Default = "mysql:dbname=phpmussel;host=localhost;port=3306".

__FAQ.__ *<a href="https://github.com/phpMussel/Docs/blob/master/readme.id.md#user-content-HOW_TO_USE_PDO" hreflang="id-ID">Apa itu "PDO DSN"? Bagaimana saya bisa menggunakan PDO dengan phpMussel?</a>*

##### "pdo_username" `[string]`
- Nama pengguna PDO.

##### "pdo_password" `[string]`
- Kata sandi PDO.

#### "frontend" (Kategori)
Konfigurasi untuk front-end.

##### "frontend_log" `[string]`
- File untuk mencatat upaya masuk front-end. Spesifikasikan nama file, atau biarkan kosong untuk menonaktifkan.

Kiat yang berguna: Anda dapat melampirkan informasi tanggal/waktu ke nama file log dengan menggunakan placeholder format waktu. Placeholder format waktu yang tersedia ditampilkan di <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "max_login_attempts" `[int]`
- Jumlah maksimum upaya login ke front-end. Default = 5.

##### "numbers" `[string]`
- Bagaimana Anda ingin nomor ditampilkan? Pilih contoh yang paling sesuai untuk Anda.

```
numbers
├─Arabic-1 ("١٢٣٤٥٦٧٫٨٩")
├─Arabic-2 ("١٬٢٣٤٬٥٦٧٫٨٩")
├─Arabic-3 ("۱٬۲۳۴٬۵۶۷٫۸۹")
├─Arabic-4 ("۱۲٬۳۴٬۵۶۷٫۸۹")
├─Armenian ("Ճ̅Ի̅Գ̅ՏՇԿԷ")
├─Base-12 ("4b6547.a8")
├─Base-16 ("12d687.e3")
├─Bengali-1 ("১২,৩৪,৫৬৭.৮৯")
├─Burmese-1 ("၁၂၃၄၅၆၇.၈၉")
├─China-1 ("123,4567.89")
├─Chinese-Simplified ("一百二十三万四千五百六十七点八九")
├─Chinese-Simplified-Financial ("壹佰贰拾叁萬肆仟伍佰陆拾柒点捌玖")
├─Chinese-Traditional ("一百二十三萬四千五百六十七點八九")
├─Chinese-Traditional-Financial ("壹佰貳拾叄萬肆仟伍佰陸拾柒點捌玖")
├─Fullwidth ("１２３４５６７.８９")
├─Geez ("፻፳፫፼፵፭፻፷፯")
├─Hebrew ("א׳׳ב׳קג׳יד׳ךסז")
├─India-1 ("12,34,567.89")
├─India-2 ("१२,३४,५६७.८९")
├─India-3 ("૧૨,૩૪,૫૬૭.૮૯")
├─India-4 ("੧੨,੩੪,੫੬੭.੮੯")
├─India-5 ("೧೨,೩೪,೫೬೭.೮೯")
├─India-6 ("౧౨,౩౪,౫౬౭.౮౯")
├─Japanese ("百万二十万三万四千五百六十七・八九分")
├─Javanese ("꧑꧒꧓꧔꧕꧖꧗.꧘꧙")
├─Khmer-1 ("១.២៣៤.៥៦៧,៨៩")
├─Lao-1 ("໑໒໓໔໕໖໗.໘໙")
├─Latin-1 ("1,234,567.89")
├─Latin-2 ("1 234 567.89")
├─Latin-3 ("1.234.567,89")
├─Latin-4 ("1 234 567,89")
├─Latin-5 ("1,234,567·89")
├─Mayan ("𝋧𝋮𝋦𝋨𝋧.𝋱𝋰")
├─Mongolian ("᠑᠒᠓᠔᠕᠖᠗.᠘᠙")
├─NoSep-1 ("1234567.89")
├─NoSep-2 ("1234567,89")
├─Odia ("୧୨୩୪୫୬୭.୮୯")
├─Roman ("M̅C̅C̅X̅X̅X̅I̅V̅DLXVII")
├─SDN-Dwiggins ("4E6,547;X8")
├─SDN-Pitman ("4↋6,547;↊8")
├─Tamil ("௲௲௨௱௲௩௰௲௪௲௫௱௬௰௭")
├─Thai-1 ("๑,๒๓๔,๕๖๗.๘๙")
├─Thai-2 ("๑๒๓๔๕๖๗.๘๙")
└─Tibetan ("༡༢༣༤༥༦༧.༨༩")
```

##### "default_algo" `[string]`
- Mendefinisikan algoritma mana yang akan digunakan untuk semua kata sandi dan sesi di masa depan.

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### "theme" `[string]`
- Tema yang akan digunakan untuk front-end.

```
theme
├─default ("Default")
├─bluemetal ("Blue Metal")
├─fullmoon ("Full Moon")
├─moss ("Moss")
├─primer ("Primer")
├─primerdark ("Primer Dark")
├─rbi ("Red-Blue Inverted")
├─slate ("Slate")
└─…Lain
```

##### "theme_mode" `[string]`
- Mode untuk tema yang akan digunakan untuk front-end.

```
theme_mode
├─normal ("Normal")
└─inverted ("Terbalik")
```

##### "magnification" `[float]`
- Perbesaran font. Default = 1.

##### "custom_header" `[string]`
- Disisipkan sebagai HTML di awal semua halaman front-end. Ini dapat berguna jika Anda ingin menyertakan logo situs web, header yang dipersonalisasi, skrip, atau sejenisnya di semua halaman tersebut.

##### "custom_footer" `[string]`
- Disisipkan sebagai HTML di akhir semua halaman front-end. Ini dapat berguna jika Anda ingin menyertakan pemberitahuan hukum, tautan kontak, informasi bisnis, atau sejenisnya di semua halaman tersebut.

#### "web" (Kategori)
Konfigurasi untuk penangan upload.

##### "uploads_log" `[string]`
- Di mana semua upload yang diblokir harus dicatat. Spesifikan nama atau biarkan kosong untuk menonaktifkan.

Kiat yang berguna: Anda dapat melampirkan informasi tanggal/waktu ke nama file log dengan menggunakan placeholder format waktu. Placeholder format waktu yang tersedia ditampilkan di <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "forbid_on_block" `[bool]`
- Seharusnya phpMussel mengirimkan 403 headers dengan pesan upload file yang terblok, atau cocok dengan 200 OK? False = Tidak (200); True = Ya (403) [Default].

##### "unsupported_media_type_header" `[bool]`
- Seharusnya phpMussel mengirimkan 415 headers saat upload diblokir karena jenis filenya ada di daftar hitam? Jika true, pengaturan ini menggantikan `forbid_on_block`. False = Tidak [Default]; True = Ya.

##### "max_uploads" `[int]`
- Maksimum jumla file-file yang diizinkan untuk dipindai selama pemindaian upload file sebelum menghentikan pemindaian dan menginformasikan pengguna bahwa mereka mengupload terlalu banyak! Menyediakan perlindungan pada serangan teoritis di mana penyerang mencoba DDoS pada sistem atau CMS Anda melalui membebani phpMussel supaya berjalan lambat. Proses PHP ke penghentian keras. Recommendasi: 10. Anda dapat menaikkan atau menurunkan angka ini bergantung dari kecepatan hardware Anda. Catat itu nomor ini tidak mengakuntabilitas atau mengikutkan konten dari file terkompres.

##### "ignore_upload_errors" `[bool]`
- Direktif ini umumnya harus DINONAKTIFKAN kecuali diharuskan untuk fungsi yang benar dari phpMussel pada sistem tertentu. Biasanya, ketika DINONAKTIFKAN, ketika phpMussel mendeteksi adanya elemen dalam `$_FILES` array(), itu akan mencoba untuk memulai scan file yang mewakili elemen, dan, jika elemen tersebut adalah kosong, phpMussel akan mengembalikan pesan kesalahan. Ini adalah perilaku yang tepat untuk phpMussel. Namun, untuk beberapa CMS, elemen kosong di `$_FILES` dapat terjadi sebagai akibat dari perilaku alami jadi CMS tersebut, atau kesalahan dapat dilaporkan bila tidak ada, dan dalam kasus seperti itu, perilaku normal untuk phpMussel akan mengganggu untuk perilaku normal itu CMS. Jika situasi seperti itu terjadi untuk Anda, MENGAKTIFKAN direktif ini akan menginstruksikan phpMussel untuk tidak mencoba untuk memulai scan untuk elemen kosong, mengabaikan saat ditemui dan untuk tidak kembali terkait pesan kesalahan, sehingga memungkinkan kelanjutan dari halaman permintaan. False = DINONAKTIFKAN; True = DIAKTIFKAN.

##### "theme" `[string]`
- Tema yang akan digunakan untuk acara blokir.

```
theme
├─default ("Default")
├─bluemetal ("Blue Metal")
├─fullmoon ("Full Moon")
├─moss ("Moss")
├─primer ("Primer")
├─primerdark ("Primer Dark")
├─rbi ("Red-Blue Inverted")
├─slate ("Slate")
└─…Lain
```

##### "theme_mode" `[string]`
- Mode untuk tema yang akan digunakan untuk acara blokir.

```
theme_mode
├─normal ("Normal")
└─inverted ("Terbalik")
```

##### "magnification" `[float]`
- Perbesaran font. Default = 1.

##### "custom_header" `[string]`
- Disisipkan sebagai HTML di awal semua halaman "upload ditolak". Ini dapat berguna jika Anda ingin menyertakan logo situs web, header yang dipersonalisasi, skrip, atau sejenisnya di semua halaman tersebut.

##### "custom_footer" `[string]`
- Disisipkan sebagai HTML di akhir semua halaman "upload ditolak". Ini dapat berguna jika Anda ingin menyertakan pemberitahuan hukum, tautan kontak, informasi bisnis, atau sejenisnya di semua halaman tersebut.

#### "phpmailer" (Kategori)
Konfigurasi untuk PHPMailer (digunakan untuk autentikasi dua-faktor dan untuk pemberitahuan email).

##### "event_log" `[string]`
- File untuk mencatat semua kejadian yang terkait dengan PHPMailer. Spesifikasikan nama file, atau biarkan kosong untuk menonaktifkan.

Kiat yang berguna: Anda dapat melampirkan informasi tanggal/waktu ke nama file log dengan menggunakan placeholder format waktu. Placeholder format waktu yang tersedia ditampilkan di <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "enable_two_factor" `[bool]`
- Direktif ini menentukan apakah akan menggunakan 2FA untuk akun front-end.

##### "enable_notifications" `[string]`
- Jika Anda ingin diberi tahu melalui email saat upload diblokir, tentukan alamat email penerima di sini.

##### "skip_auth_process" `[bool]`
- Pengaturan direktif ini ke `true` menginstruksikan PHPMailer untuk melewati proses autentikasi yang biasanya terjadi ketika mengirim email melalui SMTP. Ini harus dihindari, karena melewatkan proses ini dapat mengekspos email keluar ke serangan MITM, tetapi mungkin diperlukan dalam kasus di mana proses ini mencegah PHPMailer menghubungkan ke server SMTP.

##### "host" `[string]`
- Host SMTP yang digunakan untuk email keluar.

##### "port" `[int]`
- Nomor port yang digunakan untuk email keluar. Default = 587.

##### "smtp_secure" `[string]`
- Protokol yang digunakan saat mengirim email melalui SMTP (TLS atau SSL).

```
smtp_secure
├─default ("-")
├─tls ("TLS")
└─ssl ("SSL")
```

##### "smtp_auth" `[bool]`
- Direktif ini menentukan apakah akan mengautentikasi sesi SMTP (biasanya harus dibiarkan sendiri).

##### "username" `[string]`
- Nama pengguna yang digunakan saat mengirim email melalui SMTP.

##### "password" `[string]`
- Kata sandi yang digunakan saat mengirim email melalui SMTP.

##### "set_from_address" `[string]`
- Alamat pengirim yang dikutip saat mengirim email melalui SMTP.

##### "set_from_name" `[string]`
- Nama pengirim yang dikutip saat mengirim email melalui SMTP.

##### "add_reply_to_address" `[string]`
- Alamat balasan yang dikutip saat mengirim email melalui SMTP.

##### "add_reply_to_name" `[string]`
- Nama balasan yang dikutip saat mengirim email melalui SMTP.

---


### 6. <a name="SECTION6"></a>FORMAT TANDA TANGAN

9 byte pertama `[x0-x8]` dari file tanda tangan phpMussel adalah `phpMussel`, dan berfungsi sebagai "nomor ajaib" (magic number) untuk mengidentifikasi file tersebut sebagai file tanda tangan (ini membantu mencegah phpMussel secara tidak sengaja mencoba menggunakan file yang bukan file tanda tangan). Byte berikutnya `[x9]` mengidentifikasi jenis file tanda tangan, yang harus diketahui oleh phpMussel agar dapat menafsirkan file tanda tangan dengan benar. Jenis file tanda tangan berikut dikenali:

Tipe | Byte | Deskripsi
---|---|---
`General_Command_Detections` | `0?` | Untuk file tanda tangan CSV (comma separated values). Nilai (tanda tangan) adalah string yang dikodekan heksadesimal untuk dicari dalam file. Tanda tangan di sini tidak memiliki nama atau rincian lainnya (hanya string yang bisa dideteksi).
`Filename` | `1?` | Untuk tanda tangan nama file.
`Hash` | `2?` | Untuk tanda tangan hash.
`Standard` | `3?` | Untuk file tanda tangan yang bekerja langsung dengan isi file.
`Standard_RegEx` | `4?` | Untuk file tanda tangan yang bekerja langsung dengan isi file. Tanda tangan dapat berisi ekspresi reguler.
`Normalised` | `5?` | Untuk file tanda tangan yang bekerja dengan isi file yang dinormalisasi ANSI.
`Normalised_RegEx` | `6?` | Untuk file tanda tangan yang bekerja dengan isi file yang dinormalisasi ANSI. Tanda tangan dapat berisi ekspresi reguler.
`HTML` | `7?` | Untuk file tanda tangan yang bekerja dengan isi file yang dinormalisasi HTML.
`HTML_RegEx` | `8?` | Untuk file tanda tangan yang bekerja dengan isi file yang dinormalisasi HTML. Tanda tangan dapat berisi ekspresi reguler.
`PE_Extended` | `9?` | Untuk file tanda tangan yang bekerja dengan metadata PE (selain metadata seksi PE).
`PE_Sectional` | `A?` | Untuk file tanda tangan yang bekerja dengan metadata seksi PE.
`Complex_Extended` | `B?` | Untuk file tanda tangan yang bekerja dengan berbagai aturan berdasarkan metadata yang diperluas yang dihasilkan oleh phpMussel.
`URL_Scanner` | `C?` | Untuk file tanda tangan yang bekerja dengan URL.

Byte berikutnya `[x10]` adalah baris baru `[0A]`, dan menutup header file tanda tangan phpMussel.

Setiap baris yang tidak kosong setelahnya adalah tanda tangan atau aturan. Setiap tanda tangan atau aturan menempati satu baris. Format tanda tangan yang didukung dijelaskan di bawah ini.

#### *TANDA TANGAN NAMA FILE*
Semua tanda tangan nama file mengikuti format ini:

`NAMA:FNRX`

Di mana NAMA adalah nama untuk mengutip tanda tangan tersebut dan FNRX adalah pola regex untuk mencocokkan nama file (tidak di-encode).

#### *TANDA TANGAN HASH*
Semua tanda tangan HASH mengikuti format ini:

`HASH:UKURAN:NAMA`

Di mana HASH adalah hash (biasanya MD5, SHA1, atau SHA256) dari keseluruhan file, UKURAN adalah total ukuran file, dan NAMA adalah nama untuk mengutip tanda tangan tersebut.

#### *TANDA TANGAN SEKSIONAL PE*
Semua tanda tangan seksional PE mengikuti format ini:

`UKURAN:HASH:NAMA`

Di mana HASH adalah MD5 dari seksi PE, UKURAN adalah total ukuran seksi PE, dan NAMA adalah nama untuk mengutip tanda tangan tersebut.

#### *TANDA TANGAN DIPERPANJANG PE*
Semua tanda tangan PE yang diperluas mengikuti format ini:

`$VAR:HASH:UKURAN:NAMA`

Di mana $VAR adalah nama variabel PE untuk dicocokkan, HASH adalah MD5 dari variabel tersebut, UKURAN adalah ukuran total variabel tersebut, dan NAMA adalah nama untuk mengutip tanda tangan tersebut.

#### *TANDA TANGAN DIPERPANJANG KOMPLEKS*
Tanda tangan kompleks yang diperluas cukup berbeda dari jenis tanda tangan lain yang dimungkinkan dengan phpMussel, karena apa yang dicocokkannya ditentukan oleh tanda tangan itu sendiri, dan tanda tangan tersebut dapat dicocokkan dengan beberapa kriteria. Kriteria pencocokan dipisahkan oleh ";", dan jenis pencocokan serta data pencocokan untuk setiap kriteria dipisahkan oleh ":", sehingga format tanda tangan ini cenderung terlihat seperti:

`$variabel1:DATA;$variabel:DATA;NamaTandaTangan`

"Jenis pencocokan" yang tersedia didasarkan pada variabel yang diekspos ke pemindai pada saat tanda tangan tersebut diproses.

#### *YANG LAIN*
Semua tanda tangan yang lain mengikuti format ini:

`NAMA:HEX:FROM:TO`

Di mana `NAMA` adalah nama untuk mengutip tanda tangan ini dan `HEX` adalah segmen yang dikodekan heksadesimal dari data yang dimaksudkan untuk dicocokkan dengan tanda tangan yang diberikan. `FROM` dan `TO` adalah parameter opsional yang menunjukkan posisi awal dan akhir dalam sumber data yang akan diperiksa. Jika dihilangkan (atau jika berupa `*`), tidak ada batasan yang berlaku, dan tanda tangan diperiksa terhadap seluruh data sumber. Untuk tanda tangan yang tidak berisi ekspresi reguler, `HEX` dapat dipisah menjadi beberapa bagian dengan menggunakan `>` sebagai pemisah. Dalam hal ini, setiap bagian harus ditemukan satu demi satu dan dalam urutan yang sama.

Offset dihitung dalam byte dari data yang digunakan oleh file tanda tangan (sesuai jenis yang tercantum di atas, baik itu konten file, konten file yang dinormalisasi ANSI, atau konten file yang dinormalisasi HTML). Nilai berikut diterima untuk FROM dan TO:

Nilai | Berlaku untuk | Deskripsi
---|---|---
`*` | FROM, TO | Tanpa batasan.
`N` (bilangan bulat) | FROM | Lewati N byte pertama.
`N` (bilangan bulat) | TO | Periksa hanya N byte, mulai dari posisi awal yang ditetapkan oleh FROM (jadi TO adalah jumlah byte yang diperiksa setelah FROM, bukan posisi yang dihitung dari awal data).
`A` | FROM | Tanda tangan harus cocok pada awal data.
`Z` | TO | Tanda tangan harus cocok pada akhir data (`A` dan `Z` dapat digabungkan).
`SEn` | FROM | Periksa hanya bagian bernomor n (dihitung dari 0) dari file, dengan mengabaikan TO.
`Sn` | FROM | Mulai dari awal bagian bernomor n (dihitung dari 0).
`Sn+N` | FROM | Mulai N byte setelah awal bagian bernomor n.
`SL` | FROM | Mulai dari awal bagian terakhir.
`SL+N` | FROM | Mulai N byte setelah awal bagian terakhir.

Catatan:

- Bagian hanya ada untuk file Portable Executable (PE). Ketika file tidak memiliki bagian yang dirujuk oleh tanda tangan, tanda tangan diperiksa terhadap semua data.
- Ketika nilai `+N` diikuti oleh sesuatu selain angka (misalnya, `SL+0,4000`, di mana pemindai lain akan menggunakan angka kedua sebagai "pergeseran maksimum"), hanya angka pertama yang digunakan, dan sisanya diabaikan (tanda tangan diperiksa dari posisi awal itu dan seterusnya, tanpa pergeseran maksimum).
- Nilai bagian merujuk ke file sebagaimana adanya di disk, jadi nilai tersebut terutama bermakna pada file tanda tangan yang bekerja langsung dengan konten file.
- Apa pun yang tidak dapat dibaca sebagai angka dianggap nol.
- Untuk tanda tangan yang berisi ekspresi reguler, `A` dan `Z` diterapkan sebagai jangkar awal data (`\A`) dan akhir data (`$`).

#### *REGEX (REGULAR EXPRESSIONS)*
Setiap bentuk regex yang dipahami dan diproses dengan benar oleh PHP juga harus dipahami dan diproses dengan benar oleh phpMussel dan tanda tangannya. Namun, saya menyarankan kehati-hatian ekstra saat menulis tanda tangan berbasis regex baru, karena jika Anda tidak sepenuhnya yakin dengan apa yang Anda lakukan, hasilnya bisa tidak terduga. Lihat kode sumber phpMussel jika Anda tidak yakin tentang konteks bagaimana ekspresi reguler diurai. Ingat juga bahwa semua pola (kecuali pola nama file, metadata arsip, dan MD5) harus dikodekan dalam heksadesimal (tentu saja tidak termasuk sintaksis polanya)!

Karena pola dikodekan dalam heksadesimal, deretan panjang "byte apa saja" ditulis sebagai pasangan karakter apa saja, misalnya, `(?:..){11060,}` untuk "setidaknya 11060 byte". PCRE (mesin ekspresi reguler yang digunakan oleh PHP) mengompilasi setiap pengulangan grup secara terpisah dan membatasi ukuran hasil kompilasi suatu pola, sehingga pola yang mengulangi grup ribuan kali dapat gagal dikompilasi ("regular expression is too large"). Tanda tangan yang tidak dapat dikompilasi tidak akan pernah cocok dengan apa pun, dan hal ini terjadi tanpa pesan.

Untuk menghindarinya, phpMussel secara otomatis menulis ulang pengulangan semacam itu saat memuat tanda tangan ekspresi reguler untuk konten file, data normalisasi, dan data normalisasi HTML. Pengulangan yang ditulis persis sebagai `(?:..){N}`, `(?:..){N,}` atau `(?:..){N,M}` ditulis ulang menjadi bentuk setara yang dikompilasi menjadi ukuran yang jauh lebih kecil (misalnya, `(?:..){11060,}` menjadi `.{22120}(?:..)*`, dan `(?:..){400,500}` menjadi `.{800}(?:..){0,100}`), setiap kali N adalah 256 atau lebih. Beberapa batasan berlaku:

- Hanya pengulangan dari persis `(?:..)` yang ditulis ulang, dan hanya ketika 2N tidak melebihi 65535 (jika tidak, pola dibiarkan apa adanya, dan mungkin masih gagal dikompilasi).
- Hanya bagian wajib dari pengulangan (N) yang dibuat lebih kecil. Bagian opsional dari rentang (M dikurangi N) tidak, jadi rentang yang memungkinkan beberapa ribu byte opsional masih dapat gagal dikompilasi.
- Tanda tangan nama file, dan ekspresi reguler lainnya, tidak ditulis ulang.
- Saat menulis tanda tangan baru, gunakan `.{2N}` (bukan `(?:..){N}`) untuk mencocokkan deretan N byte, dan `(?:..)*` untuk deretan dengan panjang berapa pun.
- Perilaku ini hanya telah diuji pada PHP 7.3 dan di atasnya (PHP 7.2 menggunakan versi PCRE yang lebih lama).

---


### 7. <a name="SECTION7"></a>MASALAH KOMPATIBILITAS DIKETAHUI

#### KOMPATIBILITAS PERANGKAT LUNAK ANTI-VIRUS

Masalah kompatibilitas antara phpMussel dan beberapa vendor anti-virus pernah terjadi di masa lalu. Jika memungkinkan, saya akan memeriksa versi basis kode phpMussel terbaru melalui VirusTotal, dan jika ada masalah yang dilaporkan, saya akan mencatatnya di sini.

Ketika saya terakhir memeriksa (2026.12.26), tidak ada masalah yang dilaporkan.

Saya tidak memeriksa file tanda tangan, dokumentasi, atau konten periferal lainnya. File tanda tangan selalu menyebabkan beberapa positif palsu saat dideteksi oleh solusi anti-virus lain. Karena itu, saya sangat menyarankan agar Anda mendaftarkan file tanda tangan phpMussel ke daftar putih Anda jika Anda berencana menginstal phpMussel di mesin yang sudah memiliki solusi anti-virus lain.

*Lihat juga: [Bagan Kompatibilitas](https://maikuolan.github.io/Compatibility-Charts/).*

---


### 8. <a name="SECTION8"></a>PERTANYAAN YANG SERING DIAJUKAN (FAQ)

- [Seberapa sering tanda tangan diperbarui?](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [Saya mengalami masalah saat menggunakan phpMussel dan saya tidak tahu apa yang harus saya lakukan! Tolong bantu!](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [Saya ingin menggunakan phpMussel v3 dengan versi PHP yang lebih lama dari 7.2.0. Dapatkah Anda membantu?](#user-content-MINIMUM_PHP_VERSION_V3)
- [Dapatkah saya menggunakan satu instalasi phpMussel untuk melindungi beberapa domain?](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [Saya tidak ingin menginstal ini dan membuatnya bekerja dengan situs web saya sendiri. Bisakah saya membayar Anda untuk melakukannya untuk saya?](#user-content-PAY_YOU_TO_DO_IT)
- [Dapatkah saya mempekerjakan Anda atau pengembang proyek ini untuk pekerjaan pribadi?](#user-content-HIRE_FOR_PRIVATE_WORK)
- [Saya perlu modifikasi khusus, kustomisasi, dan lain-lain. Dapatkah Anda membantu?](#user-content-SPECIALIST_MODIFICATIONS)
- [Saya seorang pengembang, perancang situs web, atau programmer. Dapatkah saya menerima atau menawarkan pekerjaan yang berkaitan dengan proyek ini?](#user-content-ACCEPT_OR_OFFER_WORK)
- [Saya ingin berkontribusi pada proyek ini. Dapatkah saya melakukannya?](#user-content-WANT_TO_CONTRIBUTE)
- [Bagaimana cara mengakses rincian spesifik tentang file saat dipindai?](#user-content-SCAN_DEBUGGING)
- [Daftar hitam – Daftar putih – Daftar abu-abu – Apa itu mereka, dan bagaimana cara menggunakannya?](#user-content-BLACK_WHITE_GREY)
- [Apa itu "PDO DSN"? Bagaimana saya bisa menggunakan PDO dengan phpMussel?](#user-content-HOW_TO_USE_PDO)
- [Fasilitas unggah saya asinkron (misalnya, menggunakan ajax, ajaj, json, dan lain-lain). Saya tidak melihat pesan atau peringatan khusus saat unggahan diblokir. Apa yang sedang terjadi?](#user-content-AJAX_AJAJ_JSON)
- [Bisakah phpMussel mendeteksi EICAR?](#user-content-DETECT_EICAR)
- [Bagaimana phpMussel melindungi diri saat memindai arsip dan file terkompresi?](#user-content-ARCHIVE_SAFEGUARDS)
- [Apa yang dipindai phpMussel di dalam dokumen PDF dan dokumen Microsoft Office?](#user-content-PDF_OLE_SCANNING)

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>Seberapa sering tanda tangan diperbarui?

Frekuensi pembaruan bervariasi tergantung pada file tanda tangan yang bersangkutan. Semua pengelola file tanda tangan phpMussel umumnya berusaha menjaga tanda tangan mereka tetap mutakhir, tetapi karena kami semua memiliki komitmen lain dan kehidupan di luar proyek, dan karena tidak ada dari kami yang mendapat kompensasi finansial (yaitu, dibayar) atas upaya kami pada proyek, jadwal pembaruan yang tepat tidak dapat dijamin. Umumnya, tanda tangan diperbarui setiap kali ada cukup waktu untuk memperbaruinya. Bantuan selalu dihargai jika Anda bersedia memberikannya.

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>Saya mengalami masalah ketika menggunakan phpMussel dan saya tidak tahu apa saya harus lakukan! Tolong bantu!

- Apakah Anda menggunakan versi terbaru dari perangkat lunak? Apakah Anda menggunakan versi terbaru dari file tanda tangan Anda? Jika jawaban untuk salah satu dari dua pertanyaan ini adalah tidak, coba perbarui semuanya terlebih dahulu, dan periksa apakah masalah terus berlanjut. Jika terus berlanjut, lanjutkan membaca.
- Apakah Anda memeriksa semua dokumentasi? Jika tidak, silakan melakukannya. Jika masalah tidak dapat diselesaikan dengan menggunakan dokumentasi, lanjutkan membaca.
- Apakah Anda sudah memeriksa **[halaman issues](https://github.com/phpMussel/phpMussel/issues)** untuk melihat apakah masalah ini telah disebutkan sebelumnya? Jika sudah disebutkan sebelumnya, periksa apakah ada saran, ide, dan/atau solusi yang tersedia, dan ikuti saran tersebut seperlunya untuk mencoba menyelesaikan masalah.
- Jika masalah masih berlanjut, silakan minta bantuan dengan membuat issue baru di halaman issues.

#### <a name="MINIMUM_PHP_VERSION_V3"></a>Saya ingin menggunakan phpMussel v3 dengan versi PHP yang lebih lama dari 7.2.0. Dapatkah Anda membantu?

Tidak. PHP≥7.2 adalah persyaratan minimum untuk phpMussel v3.

*Lihat juga: [Bagan Kompatibilitas](https://maikuolan.github.io/Compatibility-Charts/).*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>Dapatkah saya menggunakan satu instalasi phpMussel untuk melindungi beberapa domain?

Ya.

#### <a name="PAY_YOU_TO_DO_IT"></a>Saya tidak ingin menginstal ini dan membuatnya bekerja dengan situs web saya sendiri. Bisakah saya membayar Anda untuk melakukannya untuk saya?

Mungkin. Ini dipertimbangkan berdasarkan kasus per kasus. Beri tahu kami apa yang Anda butuhkan dan apa yang Anda tawarkan, dan kami akan memberi tahu Anda apakah kami dapat membantu.

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>Dapatkah saya mempekerjakan Anda atau pengembang proyek ini untuk pekerjaan pribadi?

*Lihat di atas.*

#### <a name="SPECIALIST_MODIFICATIONS"></a>Saya perlu modifikasi khusus, kustomisasi, dan lain-lain. Dapatkah Anda membantu?

*Lihat di atas.*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>Saya seorang pengembang, perancang situs web, atau programmer. Dapatkah saya menerima atau menawarkan pekerjaan yang berkaitan dengan proyek ini?

Ya. Lisensi kami tidak melarang hal ini.

#### <a name="WANT_TO_CONTRIBUTE"></a>Saya ingin berkontribusi pada proyek ini. Dapatkah saya melakukannya?

Ya. Kontribusi untuk proyek ini sangat disambut baik. Silakan lihat "CONTRIBUTING.md" untuk informasi lebih lanjut.

#### <a name="SCAN_DEBUGGING"></a>Bagaimana cara mengakses rincian spesifik tentang file saat dipindai?

Anda dapat mengakses rincian spesifik tentang file saat dipindai dengan menetapkan array untuk tujuan ini sebelum meminta phpMussel memindainya.

Pada contoh di bawah ini, `$Foo` ditetapkan untuk tujuan ini. Setelah memindai `/jalur/file/...`, informasi rinci tentang file yang ada di dalam `/jalur/file/...` akan disimpan dalam `$Foo`.

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);

$Scanner->setScanDebugArray($Foo);

$Results = $Scanner->scan('/jalur/file/...');

var_dump($Foo);
```

Array tersebut adalah array multidimensi yang terdiri dari elemen yang mewakili setiap file yang dipindai dan sub-elemen yang mewakili rincian tentang file-file tersebut. Sub-elemen ini adalah sebagai berikut:

- Filename (`string`)
- FromCache (`bool`)
- Depth (`int`)
- Size (`int`)
- MD5 (`string`)
- SHA1 (`string`)
- SHA256 (`string`)
- CRC32B (`string`)
- 2CC (`string`)
- 4CC (`string`)
- ScanPhase (`string`)
- Container (`string`)
- † FileSwitch (`string`)
- † Is_ELF (`bool`)
- † Is_Graphics (`bool`)
- † Is_HTML (`bool`)
- † Is_Email (`bool`)
- † Is_MachO (`bool`)
- † Is_PDF (`bool`)
- † Is_SWF (`bool`)
- † Is_PE (`bool`)
- † Is_Not_HTML (`bool`)
- † Is_Not_PHP (`bool`)
- ‡ NumOfSections (`int`)
- ‡ PEFileDescription (`string`)
- ‡ PEFileVersion (`string`)
- ‡ PEProductName (`string`)
- ‡ PEProductVersion (`string`)
- ‡ PECopyright (`string`)
- ‡ PEOriginalFilename (`string`)
- ‡ PECompanyName (`string`)
- Results (`int`)
- Output (`string`)

*† - Tidak disediakan untuk hasil yang di-cache (hanya disediakan untuk hasil pemindaian baru).*

*‡ - Hanya disediakan saat memindai file PE.*

Secara opsional, array ini dapat dihapus dengan menggunakan yang berikut:

```PHP
$Scanner->destroyScanDebugArray($Foo);
```

#### <a name="BLACK_WHITE_GREY"></a>Daftar hitam – Daftar putih – Daftar abu-abu – Apa itu mereka, dan bagaimana cara menggunakannya?

Istilah-istilah ini menyampaikan makna yang berbeda dalam konteks yang berbeda. Di phpMussel, ada tiga konteks di mana istilah-istilah ini digunakan: Respons ukuran file, respons jenis file, dan daftar abu-abu tanda tangan.

Untuk mencapai hasil yang diinginkan dengan biaya pemrosesan minimal, ada beberapa hal sederhana yang dapat diperiksa oleh phpMussel sebelum benar-benar memindai file, seperti ukuran file, nama, dan ekstensi. Sebagai contoh, jika file terlalu besar, atau jika ekstensinya menunjukkan jenis file yang tidak ingin kami izinkan ke situs web kami, kami dapat segera menandai file tersebut tanpa perlu memindainya.

Respons ukuran file adalah cara phpMussel merespons ketika file melebihi batas yang ditentukan. Meskipun tidak ada daftar yang terlibat, sebuah file dapat dianggap masuk daftar hitam, daftar putih, atau daftar abu-abu berdasarkan ukurannya. Ada dua direktif konfigurasi opsional terpisah untuk menentukan batas dan respons yang diinginkan.

Respons jenis file adalah cara phpMussel merespons ekstensi file. Ada tiga direktif konfigurasi opsional terpisah untuk secara eksplisit menentukan ekstensi mana yang masuk daftar hitam, daftar putih, atau daftar abu-abu. Sebuah file dapat dianggap masuk daftar hitam, daftar putih, atau daftar abu-abu jika ekstensinya cocok dengan salah satu ekstensi yang ditentukan.

Dalam dua konteks ini, masuk daftar putih berarti file tidak boleh dipindai atau ditandai; masuk daftar hitam berarti file harus ditandai (dan karena itu tidak perlu dipindai); sedangkan masuk daftar abu-abu berarti diperlukan analisis lebih lanjut untuk menentukan apakah file harus ditandai (yaitu, file tersebut harus dipindai).

Daftar abu-abu tanda tangan adalah daftar tanda tangan yang pada dasarnya harus diabaikan (ini disebutkan secara singkat sebelumnya dalam dokumentasi). Ketika tanda tangan dalam daftar abu-abu tanda tangan dipicu, phpMussel terus memproses tanda tangannya dan tidak mengambil tindakan khusus terkait tanda tangan tersebut. Tidak ada daftar hitam tanda tangan, karena perilaku yang tersirat adalah perilaku normal untuk tanda tangan yang dipicu, dan tidak ada daftar putih tanda tangan, karena perilaku yang tersirat tidak akan masuk akal mengingat cara kerja normal phpMussel dan kemampuan yang sudah dimilikinya.

Daftar abu-abu tanda tangan berguna jika Anda perlu menyelesaikan masalah yang disebabkan oleh tanda tangan tertentu tanpa menonaktifkan atau menghapus seluruh file tanda tangan.

#### <a name="HOW_TO_USE_PDO"></a>Apa itu "PDO DSN"? Bagaimana saya bisa menggunakan PDO dengan phpMussel?

"PDO" adalah akronim dari "[PHP Data Objects](https://www.php.net/manual/en/intro.pdo.php)". Ini menyediakan antarmuka bagi PHP untuk dapat terhubung ke beberapa sistem basis data yang umum digunakan oleh berbagai aplikasi PHP.

"DSN" adalah akronim dari "[data source name](https://en.wikipedia.org/wiki/Data_source_name)" (nama sumber data). "PDO DSN" menjelaskan kepada PDO bagaimana cara terhubung ke basis data.

phpMussel menyediakan opsi untuk menggunakan PDO sebagai cache. Agar ini berfungsi dengan benar, Anda harus mengonfigurasi phpMussel dengan sesuai (mengaktifkan PDO), membuat basis data baru untuk digunakan phpMussel (jika Anda belum memilikinya), dan membuat tabel baru di basis data Anda sesuai dengan struktur yang dijelaskan di bawah.

Ketika koneksi basis data berhasil, tetapi tabel yang diperlukan tidak ada, phpMussel akan mencoba membuatnya secara otomatis. Namun, perilaku ini belum diuji secara ekstensif dan keberhasilannya tidak dapat dijamin.

Ini, tentu saja, hanya berlaku jika Anda memang ingin phpMussel menggunakan PDO. Jika Anda puas dengan phpMussel yang menggunakan cache flatfile (bawaannya), atau salah satu opsi cache lain yang disediakan, Anda tidak perlu mengatur basis data, tabel, dan sebagainya.

Struktur yang dijelaskan di bawah menggunakan "phpmussel" sebagai nama basis datanya, tetapi Anda dapat menggunakan nama apa pun untuk basis data Anda, asalkan nama yang sama digunakan juga dalam konfigurasi DSN Anda.

```
╔══════════════════════════════════════════════╗
║ DATABASE "phpmussel"                         ║
║ │╔═══════════════════════════════════════════╩═════╗
║ └╫─TABLE "Cache" (UTF-8)                           ║
║  ╠═╪═FIELD══CHARSET═DATATYPE═════KEY══NULL═DEFAULT═╣
║  ║ ├─"Key"──UTF-8───VARCHAR(128)─PRI──×────×       ║
║  ║ ├─"Data"─UTF-8───TEXT─────────×────×────×       ║
╚══╣ └─"Time"─×───────INT(>=10)────×────×────×       ║
   ╚═════════════════════════════════════════════════╝
```

Direktif konfigurasi `pdo_dsn` phpMussel harus dikonfigurasi seperti dijelaskan di bawah.

```
Tergantung pada driver basis data yang digunakan...
├─4d (Peringatan: Eksperimental, belum diuji, tidak direkomendasikan!)
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └Host untuk terhubung dengan untuk menemukan database.
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └Nama basis data yang akan
│                │              │             digunakan.
│                │              │
│                │              └Nomor port yang akan dihubungkan dengan host.
│                │
│                └Host untuk terhubung dengan untuk menemukan database.
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └Nama basis data yang akan digunakan.
│    │          │
│    │          └Host untuk terhubung dengan untuk menemukan database.
│    │
│    └Nilai yang mungkin: "mssql", "sybase", "dblib".
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├Dapat menjadi jalur ke file database lokal.
│                    │
│                    ├Dapat terhubung dengan nomor host dan port.
│                    │
│                    └Anda harus merujuk pada dokumentasi Firebird jika Anda
│                     ingin menggunakan ini.
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └Database yang di katalog untuk dihubungkan.
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └Database yang di katalog untuk dihubungkan.
├─mysql (Paling direkomendasikan!)
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └Nomor port yang akan dihubungkan
│                 │            │               dengan host.
│                 │            │
│                 │            └Host untuk terhubung dengan untuk menemukan
│                 │             database.
│                 │
│                 └Nama basis data yang akan digunakan.
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├Dapat merujuk ke database terkatalog spesifik.
│               │
│               ├Dapat terhubung dengan nomor host dan port.
│               │
│               └Anda harus merujuk pada dokumentasi Oracle jika Anda ingin
│                menggunakan ini.
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├Dapat merujuk ke database terkatalog spesifik.
│         │
│         ├Dapat terhubung dengan nomor host dan port.
│         │
│         └Anda harus merujuk pada dokumentasi ODBC/DB2 jika Anda ingin
│          menggunakan ini.
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └Nama basis data yang akan
│               │              │            digunakan.
│               │              │
│               │              └Nomor port yang akan dihubungkan dengan host.
│               │
│               └Host untuk terhubung dengan untuk menemukan database.
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └Jalur ke file database lokal untuk digunakan.
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └Nama basis data yang akan digunakan.
                   │         │
                   │         └Nomor port yang akan dihubungkan dengan host.
                   │
                   └Host untuk terhubung dengan untuk menemukan database.
```

Jika Anda tidak yakin apa yang harus digunakan untuk bagian tertentu dari DSN Anda, coba gunakan apa adanya terlebih dahulu tanpa mengubah apa pun, dan periksa apakah itu berfungsi.

Perhatikan bahwa `pdo_username` dan `pdo_password` harus sama dengan nama pengguna dan kata sandi yang Anda pilih untuk basis data Anda.

#### <a name="AJAX_AJAJ_JSON"></a>Fasilitas unggah saya asinkron (misalnya, menggunakan ajax, ajaj, json, dan lain-lain). Saya tidak melihat pesan atau peringatan khusus saat unggahan diblokir. Apa yang sedang terjadi?

Ini normal. Halaman "Upload Ditolak" standar phpMussel disajikan sebagai HTML, yang seharusnya cukup untuk permintaan sinkron biasa, tetapi mungkin tidak cukup jika fasilitas unggah Anda mengharapkan sesuatu yang lain. Jika fasilitas unggah Anda asinkron, atau mengharapkan status unggahan disajikan secara asinkron, ada beberapa hal yang dapat Anda coba agar phpMussel dapat memenuhi kebutuhan fasilitas unggah Anda.

1. Membuat templat keluaran khusus untuk menyajikan sesuatu selain HTML.
2. Membuat plugin khusus untuk melewati halaman "Upload Ditolak" standar sepenuhnya dan membuat penangan unggahan melakukan hal lain saat unggahan diblokir (penangan unggahan menyediakan beberapa kait plugin yang dapat membantu untuk ini).
3. Menonaktifkan penangan unggahan sepenuhnya dan sebagai gantinya hanya memanggil API phpMussel dari dalam fasilitas unggah Anda.

#### <a name="DETECT_EICAR"></a>Bisakah phpMussel mendeteksi EICAR?

Ya. Tanda tangan untuk mendeteksi EICAR disertakan dalam "file tanda tangan ekspresi reguler standar phpMussel" (`phpmussel_regex.db`). Selama file tanda tangan tersebut diinstal dan diaktifkan, phpMussel seharusnya dapat mendeteksi EICAR. Karena basis data ClamAV juga menyertakan banyak tanda tangan khusus untuk mendeteksi EICAR, ClamAV dapat dengan mudah mendeteksi EICAR, tetapi karena phpMussel hanya menggunakan sebagian kecil dari total tanda tangan yang disediakan oleh ClamAV, tanda tangan tersebut mungkin saja tidak cukup untuk membuat phpMussel dapat mendeteksi EICAR. Kemampuan untuk mendeteksinya juga mungkin bergantung pada konfigurasi Anda.

#### <a name="ARCHIVE_SAFEGUARDS"></a>Bagaimana phpMussel melindungi diri saat memindai arsip dan file terkompresi?

Arsip dan file terkompresi dapat digunakan untuk menyembunyikan konten berbahaya, dan juga dapat digunakan untuk menyerang pemindai itu sendiri (misalnya, file yang sangat kecil yang mengembang menjadi jumlah data yang sangat besar, arsip yang bersarang di dalam arsip hingga kedalaman yang berlebihan, atau arsip yang berisi salinan dirinya sendiri). phpMussel menerapkan beberapa pengaman terhadap hal tersebut:

- **Kedalaman rekursi:** Arsip di dalam arsip hanya dipindai hingga kedalaman yang ditentukan oleh `max_recursion` (bawaannya adalah 3). Apa pun yang bersarang lebih dalam terdeteksi sebagai "Recursion depth limit exceeded".
- **Quine:** Dalam konteks arsip, "quine" adalah arsip atau file terkompresi yang berisi salinan persis dirinya sendiri (atau dari arsip lain yang memuatnya), yang akan membuat pemindai yang membongkar arsip secara rekursif terus berjalan sampai kehabisan sumber daya. Quine terdeteksi sebagai "Quine", dan tidak dibongkar lebih lanjut.
- **Batas ukuran:** Direktif `max_decompressed_entry_size` dan `max_decompressed_total_size` membatasi seberapa besar konten yang dibongkar. Konten di luar batas dipotong (apa yang ada dalam batas tetap dipindai), dan pemindaian ditandai sebagai parsial (lihat [API pemindai](#user-content-SECTION3)). Batas tersebut dikurangi secara otomatis saat PHP memiliki memori yang sedikit tersedia.
- **Jumlah file:** Direktif `max_files_in_archives` membatasi jumlah file yang akan dipindai dari dalam satu arsip (bawaannya tanpa batas).
- **Lapisan dan waktu:** Data terkompresi di dalam data terkompresi (misalnya, file GZ yang berisi file BZ yang berisi...) dibongkar hingga maksimum 16 lapisan, dan pembongkaran file terkompresi tunduk pada anggaran waktu (sepertiga dari `max_execution_time` PHP jika PHP membatasi waktu eksekusi, jika tidak 30 detik).
- **Enkripsi:** Karena isi arsip terenkripsi (dan kontainer terenkripsi lainnya, seperti dokumen PDF dan dokumen Microsoft Office yang dilindungi kata sandi) tidak dapat dipindai, direktif `block_encrypted_archives` dapat digunakan untuk memblokirnya.

Sebagian besar format dibongkar oleh kode phpMussel sendiri, tetapi beberapa bergantung pada ekstensi PHP (ZIP pada `zip`, RAR pada `rar`, LZF pada `lzf` dan BZ pada `bz2`; beberapa format menggunakan `zlib` untuk konten terkompresi deflate). Ketika ekstensi hilang, apa pun yang bergantung padanya tidak dapat dibongkar.

#### <a name="PDF_OLE_SCANNING"></a>Apa yang dipindai phpMussel di dalam dokumen PDF dan dokumen Microsoft Office?

Setiap file pertama-tama dipindai secara keseluruhan. Itu cukup untuk konten yang disimpan apa adanya, tetapi tidak untuk konten yang disimpan dalam bentuk yang diubah (misalnya dikompresi), yang tidak dapat dilihat oleh tanda tangan tanpa didekodekan terlebih dahulu. Untuk dokumen PDF dan file gabungan OLE (format biner yang digunakan oleh dokumen Microsoft Office lama seperti DOC, XLS, dan PPT, serta oleh bagian makro `vbaProject.bin` di dalam dokumen Office modern), phpMussel karena itu mendekodekan konten tersebut dan memindainya juga, dengan memperlakukannya hampir sama seperti isi arsip:

- **Dokumen PDF:**
  - File yang disematkan (dipindai dengan nama aslinya, dan, jika merupakan arsip atau dokumen itu sendiri, dipindai secara bergiliran).
  - JavaScript.
  - Konten yang didekodekan dari aliran objek, karena kompresi, jika tidak, dapat menyembunyikan hal-hal seperti tindakan peluncuran dan pembukaan dari tanda tangan.
  - Data referensi silang dokumen tidak diandalkan (sering rusak atau dipalsukan dalam file berbahaya). Sebagai gantinya, setiap objek yang ditemukan di file diperiksa, termasuk revisi yang digantikan yang ditinggalkan oleh pembaruan inkremental.
- **File gabungan OLE:**
  - Kode sumber makro VBA (yang disimpan terkompresi, dan didekompresi untuk pemindaian).
  - Objek yang disematkan dalam dokumen (misalnya, file yang disematkan dalam dokumen Word atau Excel, dan objek yang disematkan dari presentasi PowerPoint), yang selanjutnya dipindai, termasuk makro apa pun di dalamnya.
  - Dokumen Office modern (DOCX, XLSX, PPTX dan sebagainya) dan file OpenDocument adalah arsip ZIP, dan dipindai sebagai arsip, termasuk bagian makro apa pun di dalamnya.

Batas yang sama berlaku seperti untuk arsip: direktif `max_decompressed_entry_size` dan `max_decompressed_total_size` membatasi berapa banyak konten yang didekodekan (konten di luar batas dipotong, dan pemindaian ditandai sebagai parsial), jumlah entri yang diekspos dari satu dokumen PDF dibatasi, dan dokumen PDF serta dokumen Office yang terenkripsi diblokir saat `block_encrypted_archives` diaktifkan (jika tidak, pemindaian ditandai sebagai parsial, karena konten terenkripsi tidak dapat dipindai). Lihat [API pemindai](#user-content-SECTION3) untuk cara pemindaian parsial dilaporkan.

---


### 9. <a name="SECTION9"></a>INFORMASI HUKUM

#### 9.0 PENGANTAR BAGIAN

Bagian dokumentasi ini dimaksudkan untuk menjelaskan kemungkinan pertimbangan hukum mengenai penggunaan dan implementasi paket, dan untuk memberikan beberapa informasi dasar terkait. Ini mungkin penting bagi beberapa pengguna sebagai sarana untuk memastikan kepatuhan dengan persyaratan hukum yang mungkin ada di negara tempat mereka beroperasi, dan beberapa pengguna mungkin perlu menyesuaikan kebijakan situs web mereka sesuai dengan informasi ini.

Harap perhatikan bahwa saya (penulis paket) bukan seorang pengacara, maupun profesional hukum yang berkualifikasi dalam bentuk apa pun. Oleh karena itu, saya tidak memenuhi syarat secara hukum untuk memberikan nasihat hukum. Juga, dalam beberapa kasus, persyaratan hukum yang tepat dapat berbeda antara negara dan yurisdiksi yang berbeda, dan persyaratan hukum yang berbeda ini terkadang dapat saling bertentangan (seperti, misalnya, dalam kasus negara yang mendukung [hak atas privasi](https://id.wikipedia.org/wiki/Hak_atas_privasi) dan [hak untuk dilupakan](https://id.wikipedia.org/wiki/Hak_untuk_dilupakan), versus negara yang mendukung [retensi data](https://en.wikipedia.org/wiki/Data_retention) yang diperpanjang). Pertimbangkan juga bahwa akses ke paket tidak terbatas pada negara atau yurisdiksi tertentu, dan oleh karena itu, basis pengguna paket kemungkinan besar beragam secara geografis. Dengan mempertimbangkan hal-hal ini, saya tidak dalam posisi untuk menyatakan apa artinya "mematuhi hukum" untuk semua pengguna, dalam semua hal. Namun, saya berharap informasi di sini akan membantu Anda mengambil keputusan sendiri mengenai apa yang harus Anda lakukan agar tetap mematuhi hukum dalam konteks paket. Jika Anda memiliki keraguan atau kekhawatiran mengenai informasi di sini, atau jika Anda membutuhkan bantuan dan saran tambahan dari perspektif hukum, saya menyarankan untuk berkonsultasi dengan profesional hukum yang berkualifikasi.

#### 9.1 TANGGUNG JAWAB DAN KEWAJIBAN HUKUM

Seperti yang telah dinyatakan oleh lisensi paket, paket ini disediakan tanpa jaminan apa pun. Ini termasuk (tetapi tidak terbatas pada) seluruh lingkup tanggung jawab. Paket ini diberikan kepada Anda untuk kenyamanan Anda, dengan harapan paket ini berguna dan memberikan manfaat bagi Anda. Namun, apakah Anda menggunakan atau mengimplementasikan paket ini adalah pilihan Anda sendiri. Anda tidak diwajibkan untuk menggunakan atau mengimplementasikan paket ini, tetapi jika Anda melakukannya, Anda bertanggung jawab atas keputusan tersebut. Baik saya maupun kontributor lain paket ini tidak bertanggung jawab secara hukum atas konsekuensi keputusan yang Anda buat, baik langsung, tidak langsung, tersirat, maupun sebaliknya.

#### 9.2 PIHAK KETIGA

Tergantung pada konfigurasi dan implementasi tepatnya, paket dapat berkomunikasi dan berbagi informasi dengan pihak ketiga dalam beberapa kasus. Informasi ini dapat didefinisikan sebagai "[informasi pribadi yang dapat diidentifikasi](https://id.wikipedia.org/wiki/Data_pribadi)" (PII) dalam beberapa konteks, oleh beberapa yurisdiksi.

Cara informasi ini dapat digunakan oleh pihak ketiga tunduk pada berbagai kebijakan yang ditetapkan oleh pihak ketiga tersebut, dan berada di luar ruang lingkup dokumentasi ini. Namun, dalam semua kasus tersebut, berbagi informasi dengan pihak ketiga ini dapat dinonaktifkan. Dalam semua kasus tersebut, jika Anda memilih untuk mengaktifkannya, menjadi tanggung jawab Anda untuk memeriksa kekhawatiran apa pun yang mungkin Anda miliki mengenai privasi, keamanan, dan penggunaan PII oleh pihak ketiga ini. Jika ada keraguan, atau jika Anda tidak puas dengan perilaku pihak ketiga ini terkait PII, mungkin yang terbaik adalah menonaktifkan semua pembagian informasi dengan pihak ketiga ini.

Untuk tujuan transparansi, jenis informasi yang dibagikan, dan dengan siapa, dijelaskan di bawah ini.

##### 9.2.1 PEMINDAI URL

URL yang ditemukan dalam unggahan file dapat dibagikan dengan API Google Safe Browsing, tergantung bagaimana paket dikonfigurasi. API Google Safe Browsing memerlukan kunci API agar berfungsi dengan benar, dan karena itu dinonaktifkan secara default.

*Direktif konfigurasi yang relevan:*
- `urlscanner` -> `google_api_key`

##### 9.2.2 VIRUS TOTAL

Ketika phpMussel memindai unggahan file, hash dari file-file tersebut dapat dibagikan dengan API Virus Total, tergantung bagaimana paket dikonfigurasi. Ada rencana untuk juga dapat membagikan seluruh file di masa depan, tetapi fitur ini tidak didukung oleh paket saat ini. API Virus Total memerlukan kunci API agar berfungsi dengan benar, dan karena itu dinonaktifkan secara default.

Informasi (termasuk file dan metadata file terkait) yang dibagikan dengan Virus Total juga dapat dibagikan dengan mitra mereka, afiliasi mereka, dan berbagai pihak lain untuk tujuan penelitian. Ini dijelaskan lebih rinci oleh kebijakan privasi mereka.

*Lihat: [Privacy Policy &ndash; VirusTotal](https://support.virustotal.com/hc/en-us/articles/115002168385-Privacy-Policy).*

*Direktif konfigurasi yang relevan:*
- `virustotal` -> `vt_public_api_key`

#### 9.3 PENCATATAN

Pencatatan adalah bagian penting dari phpMussel karena berbagai alasan. Tanpa pencatatan, mungkin sulit untuk mendiagnosis positif palsu, untuk memastikan secara akurat seberapa efektif phpMussel dalam konteks tertentu, dan untuk menentukan di mana kekurangannya, serta perubahan apa yang mungkin diperlukan pada konfigurasi atau tanda tangan agar phpMussel terus berfungsi sebagaimana dimaksud. Namun, pencatatan mungkin tidak diinginkan bagi semua pengguna, dan tetap sepenuhnya opsional. Di phpMussel, pencatatan dinonaktifkan secara default. Untuk mengaktifkannya, phpMussel harus dikonfigurasi dengan sesuai.

Selain itu, apakah pencatatan diizinkan secara hukum, dan sejauh mana (misalnya, jenis informasi yang boleh dicatat, untuk berapa lama, dan dalam keadaan apa), dapat bervariasi tergantung pada yurisdiksi dan konteks di mana phpMussel diimplementasikan (misalnya, apakah Anda beroperasi sebagai individu, sebagai entitas korporat, dan apakah secara komersial atau non-komersial). Karena itu, mungkin berguna bagi Anda untuk membaca bagian ini dengan saksama.

Ada beberapa jenis pencatatan yang dapat dilakukan oleh phpMussel. Berbagai jenis pencatatan melibatkan berbagai jenis informasi, untuk berbagai alasan.

##### 9.3.0 LOG PEMINDAIAN

Ketika diaktifkan dalam konfigurasi paket, phpMussel menyimpan log file yang dipindainya. Jenis pencatatan ini tersedia dalam dua format berbeda:
- File log yang dapat dibaca oleh manusia.
- File log dalam format serial.

Entri ke log yang dapat dibaca oleh manusia biasanya terlihat seperti ini (sebagai contoh):

```
Sun, 19 Jul 2020 13:33:31 +0800 Dimulai.
→ Memeriksa "ascii_standard_testfile.txt".
─→ Terdeteksi phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)!
Sun, 19 Jul 2020 13:33:31 +0800 Selesai.
```

Entri log pemindaian biasanya mencakup informasi berikut:
- Tanggal dan waktu file dipindai.
- Nama file yang dipindai.
- Apa yang terdeteksi dalam file (jika ada yang terdeteksi).

*Direktif konfigurasi yang relevan:*
- `general` -> `scan_log`
- `general` -> `scan_log_serialized`

Ketika direktif ini dibiarkan kosong, jenis pencatatan ini akan tetap dinonaktifkan.

##### 9.3.1 LOG UNGGAHAN

Ketika diaktifkan dalam konfigurasi paket, phpMussel menyimpan log unggahan yang telah diblokir.

*Contoh entri log ini:*

```
Tanggal: Sun, 19 Jul 2020 13:33:31 +0800
Alamat IP: 127.0.0.x
== Hasil pindai (mengapa ditandai) ==
Terdeteksi phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)!
== Rekonstruksi tanda tangan hash ==
dcacac499064454218823fbabff7e09b5b011c0c877ee6f215f35bffb195b6e9:654:ascii_standard_testfile.txt
Dikarantina sebagai "1595142388-2e017ea9ac1478e45dc15794a1fc18c0.qfu".
```

Entri log ini biasanya mencakup informasi berikut:
- Tanggal dan waktu saat unggahan diblokir.
- Alamat IP asal unggahan.
- Alasan file diblokir (apa yang terdeteksi).
- Nama file yang diblokir.
- Checksum dan ukuran file yang diblokir.
- Apakah file dikarantina, dan dengan nama internal apa.

*Direktif konfigurasi yang relevan:*
- `web` -> `uploads_log`

##### 9.3.2 LOG FRONT-END

Jenis pencatatan ini berkaitan dengan upaya masuk front-end, dan hanya terjadi ketika pengguna mencoba masuk ke front-end (dengan asumsi akses front-end diaktifkan).

Entri log front-end berisi alamat IP pengguna yang mencoba masuk, tanggal dan waktu upaya tersebut, dan hasil upaya tersebut (berhasil masuk, atau gagal masuk). Entri log front-end biasanya terlihat seperti ini (sebagai contoh):

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - Dimasuk.
```

*Direktif konfigurasi yang relevan:*
- `general` -> `frontend_log`

##### 9.3.3 ROTASI LOG

Anda mungkin ingin membersihkan log setelah jangka waktu tertentu, atau mungkin diwajibkan oleh hukum untuk melakukannya (yaitu, lama waktu yang diizinkan secara hukum bagi Anda untuk menyimpan log mungkin dibatasi oleh hukum). Anda dapat melakukannya dengan menyertakan penanda tanggal/waktu dalam nama file log Anda sebagaimana ditentukan oleh konfigurasi paket Anda (misalnya, `{yyyy}-{mm}-{dd}.log`), lalu mengaktifkan rotasi log (rotasi log memungkinkan Anda melakukan tindakan tertentu pada file log ketika batas yang ditentukan terlampaui).

Sebagai contoh: Jika saya diwajibkan secara hukum untuk menghapus log setelah 30 hari, saya dapat menentukan `{dd}.log` dalam nama file log saya (`{dd}` mewakili hari), mengatur nilai `log_rotation_limit` ke 30, dan mengatur nilai `log_rotation_action` ke `Delete`.

Sebaliknya, jika Anda diharuskan menyimpan log untuk jangka waktu yang panjang, Anda dapat memilih untuk tidak menggunakan rotasi log sama sekali, atau mengatur nilai `log_rotation_action` ke `Archive` untuk mengompres file log, sehingga mengurangi jumlah total ruang disk yang ditempati.

*Direktif konfigurasi yang relevan:*
- `general` -> `log_rotation_limit`
- `general` -> `log_rotation_action`

##### 9.3.4 PEMOTONGAN LOG

Anda juga dapat memotong file log individual ketika melebihi ukuran tertentu, jika ini adalah sesuatu yang Anda perlukan atau ingin lakukan.

*Direktif konfigurasi yang relevan:*
- `general` -> `truncate`

##### 9.3.5 PSEUDONIMISASI ALAMAT IP

Pertama, jika Anda belum familiar dengan istilah ini, "pseudonimisasi" mengacu pada pemrosesan data pribadi sedemikian rupa sehingga data tersebut tidak dapat lagi dikaitkan dengan subjek data tertentu tanpa informasi tambahan, dan dengan ketentuan bahwa informasi tambahan tersebut disimpan secara terpisah dan tunduk pada tindakan teknis dan organisasi untuk memastikan bahwa data pribadi tidak dapat dikaitkan dengan orang alami mana pun.

Sumber berikut dapat membantu menjelaskan hal ini lebih rinci:
- [[trust-hub.com] What is pseudonymisation?](https://www.trust-hub.com/news/what-is-pseudonymisation/)
- [[dataprotection.ie] Anonymisation and pseudonymisation](https://www.dataprotection.ie/docs/Anonymisation-and-pseudonymisation/1594.htm)
- [[Wikipedia] Pseudonim](https://id.wikipedia.org/wiki/Pseudonim)

Dalam beberapa keadaan, Anda mungkin diwajibkan secara hukum untuk menganonimkan atau mempseudonimkan setiap PII yang dikumpulkan, diproses, atau disimpan. Meskipun konsep ini sudah ada sejak beberapa waktu, GDPR/DSGVO secara khusus menyebutkan, dan secara spesifik mendorong "pseudonimisasi".

phpMussel dapat mempseudonimkan alamat IP saat melakukan pencatatan, jika ini adalah sesuatu yang Anda perlukan atau ingin lakukan. Ketika phpMussel mempseudonimkan alamat IP yang dicatat, oktet terakhir alamat IPv4, dan semua yang ada setelah bagian kedua alamat IPv6, diwakili oleh "x" (secara efektif membulatkan alamat IPv4 ke alamat awal subnet ke-24 tempat alamat tersebut berada, dan alamat IPv6 ke alamat awal subnet ke-32 tempat alamat tersebut berada).

*Direktif konfigurasi yang relevan:*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 STATISTIK

phpMussel secara opsional dapat melacak statistik seperti jumlah total file yang dipindai dan diblokir sejak titik waktu tertentu. Fitur ini dinonaktifkan secara default, tetapi dapat diaktifkan melalui konfigurasi paket. Jenis informasi yang dilacak tidak boleh dianggap sebagai PII.

*Direktif konfigurasi yang relevan:*
- `general` -> `statistics`

##### 9.3.7 ENKRIPSI

phpMussel tidak mengenkripsi cache atau informasi log apa pun. [Enkripsi](https://id.wikipedia.org/wiki/Enkripsi) cache dan log dapat diperkenalkan di masa depan, tetapi tidak ada rencana khusus untuk itu saat ini. Jika Anda khawatir tentang pihak ketiga yang tidak berwenang mendapatkan akses ke bagian phpMussel yang mungkin berisi PII atau informasi sensitif seperti cache atau log-nya, saya menyarankan agar phpMussel tidak diinstal di lokasi yang dapat diakses publik (misalnya, instal phpMussel di luar direktori `public_html` standar atau yang setara yang tersedia di sebagian besar server web standar) dan agar izin yang cukup ketat diterapkan untuk direktori tempat phpMussel berada. Jika itu tidak cukup untuk mengatasi kekhawatiran Anda, konfigurasikan phpMussel sedemikian rupa sehingga jenis informasi yang menyebabkan kekhawatiran Anda tidak dikumpulkan atau dicatat sejak awal (misalnya, dengan menonaktifkan pencatatan).

#### 9.4 COOKIE

Ketika pengguna berhasil masuk ke front-end, phpMussel menetapkan [cookie](https://id.wikipedia.org/wiki/Kuki_HTTP) agar dapat mengingat pengguna untuk permintaan berikutnya (yaitu, cookie digunakan untuk mengautentikasi pengguna ke sesi masuk). Di halaman masuk, peringatan cookie ditampilkan secara mencolok, memperingatkan pengguna bahwa cookie akan ditetapkan jika mereka melakukan tindakan yang relevan. Cookie tidak ditetapkan di titik lain dalam basis kode.

#### 9.5 PEMASARAN DAN PERIKLANAN

phpMussel tidak mengumpulkan atau memproses informasi apa pun untuk tujuan pemasaran atau periklanan, dan tidak menjual atau memperoleh keuntungan dari informasi yang dikumpulkan atau dicatat. phpMussel bukan perusahaan komersial dan tidak terkait dengan kepentingan komersial apa pun, sehingga melakukan hal-hal ini tidak akan masuk akal. Hal ini telah berlaku sejak awal proyek, dan tetap berlaku hingga hari ini. Selain itu, melakukan hal-hal ini akan bertentangan dengan semangat dan tujuan proyek secara keseluruhan, dan selama saya terus memelihara proyek ini, hal tersebut tidak akan pernah terjadi.

#### 9.6 KEBIJAKAN PRIVASI

Dalam beberapa keadaan, Anda mungkin diwajibkan secara hukum untuk menampilkan tautan ke kebijakan privasi Anda dengan jelas di semua halaman dan bagian situs web Anda. Ini mungkin penting sebagai sarana untuk memastikan bahwa pengguna mendapat informasi yang jelas tentang praktik privasi Anda, jenis PII yang Anda kumpulkan, dan bagaimana Anda bermaksud menggunakannya. Agar dapat menyertakan tautan tersebut di halaman "Upload Ditolak" phpMussel, disediakan direktif konfigurasi untuk menentukan URL kebijakan privasi Anda.

*Direktif konfigurasi yang relevan:*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO

Peraturan Perlindungan Data Umum (General Data Protection Regulation, GDPR) adalah peraturan dari Uni Eropa yang mulai berlaku pada 25 Mei 2018. Tujuan utama peraturan ini adalah memberikan kendali kepada warga dan penduduk Uni Eropa atas data pribadi mereka sendiri, dan menyatukan peraturan di Uni Eropa mengenai privasi dan data pribadi.

Peraturan ini berisi ketentuan khusus yang berkaitan dengan pemrosesan "[informasi pribadi yang dapat diidentifikasi](https://id.wikipedia.org/wiki/Data_pribadi)" (PII) dari setiap "subjek data" (orang alami mana pun yang teridentifikasi atau dapat diidentifikasi) yang berasal dari atau berada di dalam Uni Eropa. Untuk mematuhi peraturan ini, "perusahaan" (sebagaimana didefinisikan oleh peraturan), serta sistem dan proses yang relevan, harus menerapkan "[privasi sejak desain](https://en.wikipedia.org/wiki/Privacy_by_design)" secara default, harus menggunakan pengaturan privasi setinggi mungkin, harus menerapkan pengamanan yang diperlukan untuk setiap informasi yang disimpan atau diproses (termasuk, tetapi tidak terbatas pada, penerapan pseudonimisasi atau anonimisasi penuh atas data), serta harus menyatakan secara jelas dan tidak ambigu jenis data yang mereka kumpulkan, bagaimana mereka memprosesnya, untuk alasan apa, berapa lama mereka menyimpannya, dan apakah mereka membagikan data ini kepada pihak ketiga, jenis data yang dibagikan kepada pihak ketiga, bagaimana, mengapa, dan sebagainya.

Data tidak boleh diproses kecuali ada dasar hukum untuk melakukannya, sebagaimana didefinisikan oleh peraturan. Umumnya, ini berarti bahwa untuk memproses data subjek data atas dasar hukum, pemrosesan tersebut harus dilakukan sesuai dengan kewajiban hukum, atau hanya dilakukan setelah persetujuan yang eksplisit, terinformasi dengan baik, dan tidak ambigu diperoleh dari subjek data.

Karena aspek peraturan dapat berkembang dari waktu ke waktu, untuk menghindari penyebaran informasi yang ketinggalan zaman, mungkin lebih baik untuk mempelajari peraturan dari sumber yang berwenang, daripada hanya menyertakan informasi yang relevan di sini dalam dokumentasi paket (yang pada akhirnya bisa menjadi usang seiring berkembangnya peraturan).

[EUR-Lex](https://eur-lex.europa.eu/) (bagian dari situs resmi Uni Eropa yang menyediakan informasi tentang hukum UE) menyediakan informasi ekstensif tentang GDPR/DSGVO, tersedia dalam 24 bahasa berbeda (pada saat penulisan), dan tersedia untuk diunduh dalam format PDF. Saya menyarankan membaca informasi yang mereka sediakan untuk mempelajari lebih lanjut tentang GDPR/DSGVO:
- [PERATURAN (UE) 2016/679 PARLEMEN EROPA DAN DEWAN](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex:32016R0679)

[Intersoft Consulting](https://www.intersoft-consulting.de/) juga menyediakan informasi ekstensif tentang GDPR/DSGVO, tersedia dalam bahasa Jerman dan Inggris, yang dapat berguna untuk mempelajari lebih lanjut tentang GDPR/DSGVO:
- [General Data Protection Regulation (GDPR) – Final text neatly arranged](https://gdpr-info.eu/)

Atau, ada ikhtisar singkat (non-otoritatif) tentang GDPR/DSGVO yang tersedia di Wikipedia:
- [Regulasi Perlindungan Data](https://id.wikipedia.org/wiki/Regulasi_Perlindungan_Data)

---


Terakhir Diperbarui: 2 Januari 2027 (2027.01.02).
