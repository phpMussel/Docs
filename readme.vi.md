## Tài liệu của phpMussel v3 (Tiếng Việt).

### Nội dung
- 1. [LỜI GIỚI THIỆU](#user-content-SECTION1)
- 2. [CÁCH CÀI ĐẶT](#user-content-SECTION2)
- 3. [CÁCH SỬ DỤNG](#user-content-SECTION3)
- 4. [MỞ RỘNG PHPMUSSEL](#user-content-SECTION4)
- 5. [TÙY CHỌN CHO CẤU HÌNH](#user-content-SECTION5)
- 6. [ĐỊNH DẠNG CỦA CHỮ KÝ](#user-content-SECTION6)
- 7. [NHỮNG VẤN ĐỀ TƯƠNG THÍCH](#user-content-SECTION7)
- 8. [NHỮNG CÂU HỎI THƯỜNG GẶP (FAQ)](#user-content-SECTION8)
- 9. [THÔNG TIN HỢP PHÁP](#user-content-SECTION9)

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project change, it doesn't make sense for me to spend money on translations. Because I'm the sole author/developer/maintainer for the project and I'm not a polyglot, any translations I produce are very likely to contain errors. Unfortunately, that isn't likely to change. If you find any such errors, your help in correcting them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too difficult to work with, please refer to the original English source. If a translation is incomprehensible beyond repair, let me know which, and I can delete it. If you're not sure how to create a pull request, please ask; I can help.*

---


### 1. <a name="SECTION1"></a>LỜI GIỚI THIỆU

Cảm ơn bạn đã sử dụng phpMussel, một tập lệnh PHP được thiết kế để phát hiện trojan, vi-rút, phần mềm độc hại và các mối đe dọa khác trong các tập tin được tải lên hệ thống của bạn ở bất cứ nơi nào tập lệnh được tích hợp, dựa trên chữ ký của ClamAV và những nguồn khác.

BẢN QUYỀN [PHPMUSSEL](https://phpmussel.github.io/) 2013 trở đi, GNU/GPLv2 bởi [Caleb M (Maikuolan)](https://github.com/Maikuolan).

Tập lệnh này là phần mềm miễn phí; bạn có thể phân phối lại và/hoặc sửa đổi nó theo các điều khoản của Giấy phép Công cộng GNU do Free Software Foundation xuất bản; phiên bản 2 của Giấy phép, hoặc (tùy theo lựa chọn của bạn) bất kỳ phiên bản nào sau này. Tập lệnh này được phân phối với hy vọng rằng nó sẽ hữu ích, nhưng KHÔNG CÓ BẢO HÀNH; kể cả các bảo đảm ngụ ý về KHẢ NĂNG BÁN HÀNG hoặc PHÙ HỢP VỚI MỤC ĐÍCH CỤ THỂ. Xem Giấy phép Công cộng GNU để biết thêm chi tiết, nằm trong tập tin `LICENSE.txt` và cũng có sẵn tại:
- <https://www.gnu.org/licenses/>.
- <https://opensource.org/licenses/>.

Xin chân thành cảm ơn [ClamAV](https://www.clamav.net/) vì đã truyền cảm hứng cho dự án và vì các chữ ký mà tập lệnh này sử dụng; nếu không có chúng, tập lệnh có lẽ đã không tồn tại, hoặc ít nhất là có giá trị rất hạn chế.

Xin chân thành cảm ơn GitHub và Bitbucket vì đã lưu trữ các tập tin của dự án, và cảm ơn các nguồn bổ sung cho một số chữ ký mà phpMussel sử dụng: [PhishTank](https://www.phishtank.com/), [NLNetLabs](https://nlnetlabs.nl/), [Malware.Expert](https://malware.expert/) và những nguồn khác, và xin chân thành cảm ơn tất cả những người đã hỗ trợ dự án, bất kỳ ai khác mà tôi có thể đã quên nhắc đến, và bạn, vì đã sử dụng tập lệnh.

---


### 2. <a name="SECTION2"></a>CÁCH CÀI ĐẶT

#### 2.0 CÀI ĐẶT VỚI COMPOSER

Cách được khuyến khích để cài đặt phpMussel v3 là thông qua Composer.

Để thuận tiện, bạn có thể cài đặt tất cả các phụ thuộc cần thiết cho phpMussel thông qua kho lưu trữ chính của phpMussel:

`composer require phpmussel/phpmussel`

Nếu không, bạn có thể chọn riêng các phụ thuộc mà bạn cần. Có thể bạn chỉ muốn một số phụ thuộc cụ thể và sẽ không cần mọi thứ.

Để sử dụng phpMussel cho bất kỳ việc gì, bạn sẽ cần mã lõi của phpMussel:

`composer require phpmussel/core`

Cung cấp giao diện quản trị cho phpMussel:

`composer require phpmussel/frontend`

Cung cấp tính năng quét tự động cho các tập tin tải lên trên trang web của bạn:

`composer require phpmussel/web`

Cung cấp khả năng sử dụng phpMussel như một ứng dụng CLI tương tác:

`composer require phpmussel/cli`

Cung cấp cầu nối giữa phpMussel và PHPMailer, cho phép phpMussel sử dụng PHPMailer cho xác thực hai yếu tố, thông báo qua email khi tập tin tải lên bị chặn, v.v.:

`composer require phpmussel/phpmailer`

Để phpMussel có thể phát hiện bất cứ thứ gì, bạn sẽ cần cài đặt chữ ký. Không có gói nào riêng cho việc đó. Để cài đặt chữ ký, hãy xem phần tiếp theo của tài liệu này.

Nếu không muốn sử dụng Composer, bạn có thể tải xuống các tập tin ZIP đóng gói sẵn từ đây:

https://github.com/phpMussel/Examples

Các ZIP đóng gói sẵn bao gồm tất cả các phụ thuộc nêu trên, cũng như tất cả các tập tin chữ ký phpMussel tiêu chuẩn, cùng với một số ví dụ về cách sử dụng phpMussel.

#### <a name="INSTALLING_SIGNATURES"></a>2.1 CÀI ĐẶT CHỮ KÝ

phpMussel cần chữ ký để phát hiện các mối đe dọa cụ thể. Có 2 phương pháp chính để cài đặt chữ ký:

1. Tạo chữ ký bằng cách sử dụng “SigTool” và cài đặt thủ công.
2. Tải xuống chữ ký từ “phpMussel/Signatures” hoặc “phpMussel/Examples” và cài đặt thủ công.

##### 2.1.0 Tạo chữ ký bằng cách sử dụng “SigTool” và cài đặt thủ công

*Xem: [Tài liệu SigTool](https://github.com/phpMussel/SigTool#documentation).*

*Cũng lưu ý: SigTool chỉ xử lý chữ ký từ ClamAV. Để nhận chữ ký từ các nguồn khác, chẳng hạn như chữ ký được viết riêng cho phpMussel, bao gồm cả chữ ký cần thiết để phát hiện các tập tin mẫu thử của phpMussel, phương pháp này cần được bổ sung bằng một trong các phương pháp khác được nêu ở đây.*

##### 2.1.1 Tải xuống chữ ký từ “phpMussel/Signatures” hoặc “phpMussel/Examples” và cài đặt thủ công

Trước tiên, hãy truy cập [phpMussel/Signatures](https://github.com/phpMussel/Signatures). Kho lưu trữ chứa nhiều tập tin chữ ký nén GZ khác nhau. Tải xuống các tập tin bạn cần, giải nén chúng, và sao chép chúng vào thư mục chữ ký của bản cài đặt của bạn.

Thay vào đó, bạn có thể tải xuống ZIP mới nhất từ [phpMussel/Examples](https://github.com/phpMussel/Examples). Sau đó, bạn có thể sao chép và dán chữ ký từ kho lưu trữ đó vào bản cài đặt của mình.

---


### 3. <a name="SECTION3"></a>CÁCH SỬ DỤNG

#### 3.0 ĐỂ CẤU HÌNH PHPMUSSEL

Sau khi cài đặt phpMussel, bạn sẽ cần một tập tin cấu hình để cấu hình nó. Các tập tin cấu hình của phpMussel có thể ở định dạng INI hoặc YML. Nếu bạn đang làm việc từ một trong các ZIP mẫu, bạn sẽ có sẵn hai tập tin cấu hình ví dụ, `phpmussel.ini` và `phpmussel.yml`; bạn có thể chọn một trong số đó để làm việc, nếu bạn muốn. Nếu bạn không làm việc từ một trong các ZIP mẫu, bạn sẽ cần tạo một tập tin mới.

Nếu bạn hài lòng với cấu hình mặc định của phpMussel và không muốn thay đổi bất cứ điều gì, bạn có thể sử dụng một tập tin trống làm tập tin cấu hình. Bất cứ điều gì không được cấu hình trong tập tin cấu hình sẽ dùng giá trị mặc định của nó, vì vậy bạn chỉ cần cấu hình rõ ràng một mục nào đó nếu bạn muốn nó khác với mặc định (nghĩa là, một tập tin cấu hình trống sẽ khiến phpMussel sử dụng tất cả cấu hình mặc định của nó).

Nếu bạn muốn sử dụng giao diện người dùng của phpMussel, bạn có thể cấu hình mọi thứ từ trang cấu hình của giao diện người dùng. Tuy nhiên, kể từ v3, thông tin đăng nhập giao diện người dùng được lưu trữ trong tập tin cấu hình của bạn, vì vậy để đăng nhập vào giao diện người dùng, ít nhất bạn cần cấu hình một tài khoản để đăng nhập, và sau đó, từ đó, bạn có thể đăng nhập và sử dụng trang cấu hình giao diện người dùng để cấu hình mọi thứ khác.

Các trích đoạn dưới đây sẽ thêm một tài khoản mới vào giao diện người dùng với tên người dùng “admin” và mật khẩu “password”.

Đối với các tập tin INI:

```INI
[user.admin]
password='$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK'
permissions='1'
```

Đối với các tập tin YML:

```YAML
user.admin:
 password: "$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK"
 permissions: 1
```

Bạn có thể đặt tên cho tập tin cấu hình của bạn bất cứ điều gì bạn muốn (miễn là bạn giữ lại phần mở rộng của nó, để phpMussel biết nó sử dụng định dạng nào), và bạn có thể lưu trữ nó bất cứ nơi nào bạn muốn. Bạn có thể cho phpMussel biết nơi tìm tập tin cấu hình của bạn bằng cách cung cấp đường dẫn của nó khi khởi tạo bộ nạp. Nếu không có đường dẫn nào được cung cấp, phpMussel sẽ cố gắng định vị nó trong thư mục cha của thư mục vendor.

Trong một số môi trường, chẳng hạn như Apache, thậm chí có thể đặt một dấu chấm ở đầu tên tập tin cấu hình để ẩn nó và ngăn truy cập công khai.

Tham khảo phần cấu hình của tài liệu này để biết thêm thông tin về các chỉ thị cấu hình khác nhau có sẵn cho phpMussel.

#### 3.1 PHPMUSSEL CORE

Dù bạn muốn sử dụng phpMussel theo cách nào, hầu như mọi triển khai sẽ chứa một đoạn như thế này, ở mức tối thiểu:

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
```

Như tên của các lớp này ngụ ý, bộ nạp chịu trách nhiệm chuẩn bị các nhu cầu cơ bản cho việc sử dụng phpMussel, và máy quét chịu trách nhiệm cho tất cả chức năng quét lõi.

Hàm tạo của bộ nạp chấp nhận năm tham số, tất cả đều tùy chọn.

```PHP
public function __construct(
    string $ConfigurationPath = '',
    string $CachePath = '',
    string $QuarantinePath = '',
    string $SignaturesPath = '',
    string $VendorPath = ''
)
```

Tham số đầu tiên là đường dẫn đầy đủ đến tập tin cấu hình của bạn. Khi bị bỏ qua, phpMussel sẽ tìm tập tin cấu hình có tên `phpmussel.ini` hoặc `phpmussel.yml` trong thư mục cha của thư mục vendor.

Tham số thứ hai là đường dẫn đến một thư mục mà bạn cho phép phpMussel sử dụng để lưu trữ tạm thời. Khi bị bỏ qua, phpMussel sẽ cố gắng tạo một thư mục mới để sử dụng, có tên là `phpmussel-cache`, trong thư mục cha của thư mục vendor. Nếu bạn muốn tự chỉ định đường dẫn này, tốt nhất nên chọn một thư mục trống, để tránh mất dữ liệu khác trong thư mục được chỉ định.

Tham số thứ ba là đường dẫn đến một thư mục mà bạn cho phép phpMussel sử dụng để kiểm dịch. Khi bị bỏ qua, phpMussel sẽ cố gắng tạo một thư mục mới để sử dụng, có tên là `phpmussel-quarantine`, trong thư mục cha của thư mục vendor. Nếu bạn muốn tự chỉ định đường dẫn này, tốt nhất nên chọn một thư mục trống, để tránh mất dữ liệu khác trong thư mục được chỉ định. Tôi thực sự khuyên bạn nên ngăn chặn truy cập công khai vào thư mục được sử dụng để kiểm dịch.

Tham số thứ tư là đường dẫn đến thư mục chứa các tập tin chữ ký cho phpMussel. Khi bị bỏ qua, phpMussel sẽ cố gắng tìm các tập tin chữ ký trong một thư mục có tên là `phpmussel-signatures` trong thư mục cha của thư mục vendor.

Tham số thứ năm là đường dẫn đến thư mục vendor của bạn. Nó không bao giờ được trỏ đến bất cứ nơi nào khác. Khi bị bỏ qua, phpMussel sẽ cố gắng tự xác định vị trí thư mục này. Tham số này được cung cấp để tạo điều kiện tích hợp dễ dàng hơn với các triển khai có thể không có cấu trúc giống như một dự án Composer thông thường.

Hàm tạo của máy quét chỉ chấp nhận một tham số, và tham số này là bắt buộc: đối tượng bộ nạp. Vì nó được truyền theo tham chiếu, bộ nạp phải được khởi tạo thành một biến (khởi tạo bộ nạp trực tiếp trong tham số của máy quét không phải là cách chính xác để sử dụng phpMussel).

```PHP
public function __construct(\phpMussel\Core\Loader &$Loader)
```

#### 3.2 QUÉT TẢI LÊN TẬP TIN TỰ ĐỘNG

Để khởi tạo trình xử lý tải lên:

```PHP
$Web = new \phpMussel\Web\Web($Loader, $Scanner);
```

Để quét các tập tin tải lên:

```PHP
$Web->scan();
```

Nếu muốn, phpMussel có thể cố gắng sửa tên của các tập tin tải lên trong trường hợp có gì đó không đúng:

```PHP
$Web->demojibakefier();
```

Một ví dụ đầy đủ:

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

*Đang thử tải lên tập tin `ascii_standard_testfile.txt`, một mẫu lành tính được cung cấp chỉ để thử nghiệm phpMussel:*

![Ảnh chụp màn hình](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/web-v3.0.0-alpha2.png)

#### 3.3 CHẾ ĐỘ CLI

Để khởi tạo trình xử lý CLI:

```PHP
$CLI = new \phpMussel\CLI\CLI($Loader, $Scanner);
```

Một ví dụ đầy đủ:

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

*Ảnh chụp màn hình:*

![Ảnh chụp màn hình](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/cli-v3.5.0.png)

#### 3.4 GIAO DIỆN NGƯỜI DÙNG (FRONT-END)

Để khởi tạo giao diện người dùng:

```PHP
$FrontEnd = new \phpMussel\FrontEnd\FrontEnd($Loader, $Scanner);
```

Một ví dụ đầy đủ:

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

*Ảnh chụp màn hình:*

![Ảnh chụp màn hình](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/frontend-v3.4.0.png)

#### 3.5 API MÁY QUÉT

Bạn cũng có thể triển khai API của máy quét phpMussel trong các chương trình và tập lệnh khác, nếu bạn muốn.

Một ví dụ đầy đủ:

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

Phần quan trọng cần lưu ý trong ví dụ đó là phương thức `scan()`. Phương thức `scan()` chấp nhận hai tham số:

```PHP
public function scan(mixed $Files, int $Format = 0): mixed
```

Tham số đầu tiên có thể là một chuỗi hoặc một mảng và cho máy quét biết những gì nó cần quét. Nó có thể là một chuỗi chỉ ra một tập tin hoặc thư mục cụ thể, hoặc một mảng các chuỗi như vậy để chỉ định nhiều tập tin và thư mục.

Khi là một chuỗi, nó trỏ đến nơi có thể tìm thấy dữ liệu. Khi là một mảng, các khóa của mảng chỉ ra tên gốc của các mục sẽ được quét và các giá trị trỏ đến nơi có thể tìm thấy dữ liệu.

Tham số thứ hai là một số nguyên và cho máy quét biết cách trả về kết quả quét.

Chỉ định 1 để trả về kết quả quét dưới dạng một mảng, với kết quả cho mỗi mục được quét dưới dạng số nguyên.

Các số nguyên này có ý nghĩa như sau:

Kết quả | Mô tả
--:|:--
-5 | Cho biết quá trình quét không hoàn tất vì một lý do khác.
-4 | Cho biết dữ liệu không thể được quét vì được mã hóa.
-3 | Cho biết đã xảy ra vấn đề với các tập tin chữ ký.
-2 | Cho biết phát hiện dữ liệu bị hỏng trong quá trình quét, vì vậy quá trình quét không hoàn tất.
-1 | Cho biết thiếu phần mở rộng PHP cần thiết để thực hiện quét, vì vậy quá trình quét không hoàn tất.
0 | Cho biết mục tiêu quét không tồn tại, vì vậy không có gì để quét.
1 | Cho biết các mục tiêu đã được quét thành công và không phát hiện vấn đề nào.
2 | Cho biết các mục tiêu đã được quét thành công và đã phát hiện vấn đề.

Chỉ định 2 để trả về kết quả quét dưới dạng boolean.

Kết quả | Mô tả
:-:|:--
`true` | Đã phát hiện vấn đề (mục tiêu quét là nguy hiểm).
`false` | Không phát hiện vấn đề (mục tiêu quét có thể an toàn).

Chỉ định 3 để trả về kết quả quét dưới dạng một mảng, với kết quả cho mỗi mục được quét dưới dạng văn bản dễ đọc.

*Ví dụ đầu ra:*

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

Chỉ định 4 để trả về kết quả quét dưới dạng một chuỗi văn bản dễ đọc (giống như 3, nhưng gộp lại).

*Ví dụ đầu ra:*

```
Detected phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)! Detected phpMussel-Testfile.CoEx (coex_testfile.rtf)! Detected encrypted archive or container; Encrypted archives and containers not permitted (encrypted.zip)!
```

Chỉ định *bất kỳ giá trị nào khác* để trả về văn bản có định dạng (giống như kết quả quét hiển thị khi sử dụng CLI).

*Ví dụ đầu ra:*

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

##### Quét một phần

Đôi khi, phpMussel không thể quét mọi thứ mà một mục tiêu chứa. Điều này có thể xảy ra khi mục tiêu lớn hơn `scannable_threshold`, khi nội dung của một tập tin nén hoặc tập tin lưu trữ bị cắt tại một trong các giới hạn được áp dụng khi giải nén (như `max_decompressed_entry_size` và `max_decompressed_total_size`), hoặc khi một tập tin lưu trữ hoặc tài liệu được mã hóa và `block_encrypted_archives` bị tắt. Trong những trường hợp như vậy, mục tiêu không bị chặn, và những gì có thể quét được sẽ được báo cáo là không có vấn đề. Để phân biệt giữa “không tìm thấy vấn đề” và “không tìm thấy vấn đề, nhưng không thể kiểm tra mọi thứ”, máy quét theo dõi các mục tiêu như vậy:

- `$Scanner->wasPartial()` trả về `true` khi bất kỳ mục tiêu nào trong lần quét gần nhất chỉ có thể được quét một phần.
- `$Loader->ScanResultsPartial` là một mảng các mục tiêu chỉ được quét một phần. Khóa của nó là tên của các mục tiêu (như được sử dụng trong kết quả quét), và giá trị của nó là một mảng các lý do: `scannable_threshold` (giới hạn kích thước cho dữ liệu có thể quét), `decompression_limit` (quá trình giải nén bị cắt), `archive_limit` (nội dung của một tập tin lưu trữ bị cắt) hoặc `encrypted` (nội dung được mã hóa).
- Văn bản đã định dạng được trả về cho các mục tiêu không có vấn đề (ví dụ, đầu ra khi sử dụng chế độ CLI) ghi “No problems found, but the scan was only partial.” thay vì “No problems found.”

Các định dạng trả về khác (số nguyên, boolean và văn bản không định dạng) không bị ảnh hưởng.

*Xem thêm: [Làm thế nào để truy cập chi tiết cụ thể về các tập tin khi chúng được quét?](#user-content-SCAN_DEBUGGING)*

#### 3.6 2FA (XÁC THỰC HAI YẾU TỐ)

Việc bật xác thực hai yếu tố (“2FA”) có thể làm cho front-end an toàn hơn. Khi đăng nhập vào một tài khoản có hỗ trợ 2FA, một email sẽ được gửi đến địa chỉ email được liên kết với tài khoản đó. Email này chứa “mã 2FA”, là mã mà sau đó người dùng phải nhập, ngoài tên người dùng và mật khẩu, để đăng nhập vào tài khoản đó. Điều này có nghĩa là việc lấy được mật khẩu tài khoản sẽ không đủ cho bất kỳ tin tặc hoặc kẻ tấn công tiềm năng nào để đăng nhập vào tài khoản đó, bởi vì họ cũng cần quyền truy cập vào địa chỉ email được liên kết với tài khoản đó để nhận và sử dụng mã 2FA gắn với phiên, do đó làm cho front-end an toàn hơn.

Sau khi bạn đã cài đặt PHPMailer, bạn cần điền các chỉ thị cấu hình cho PHPMailer thông qua trang cấu hình của phpMussel hoặc tập tin cấu hình. Thông tin thêm về các chỉ thị cấu hình này có trong phần cấu hình của tài liệu này. Sau khi bạn đã điền các chỉ thị cấu hình PHPMailer, hãy đặt `enable_two_factor` thành `true`. Xác thực hai yếu tố sẽ được bật.

Tiếp theo, bạn cần liên kết một địa chỉ email với tài khoản, để phpMussel có thể biết nơi gửi mã 2FA khi đăng nhập vào tài khoản đó. Để làm điều này, hãy sử dụng địa chỉ email làm tên người dùng cho tài khoản (như `foo@bar.tld`), hoặc bao gồm địa chỉ email như một phần của tên người dùng giống như khi gửi email thông thường (như `Foo Bar <foo@bar.tld>`).

---


### 4. <a name="SECTION4"></a>MỞ RỘNG PHPMUSSEL

phpMussel được thiết kế với khả năng mở rộng. Các yêu cầu kéo (pull request) đến bất kỳ kho lưu trữ nào tại tổ chức phpMussel, và các [đóng góp](https://github.com/phpMussel/.github/blob/master/CONTRIBUTING.md) nói chung, luôn được chào đón. Tuy nhiên, nếu bạn cần sửa đổi hoặc mở rộng phpMussel theo những cách không phù hợp để đóng góp lại cho các kho lưu trữ cụ thể đó, điều đó vẫn có thể thực hiện được (ví dụ, các sửa đổi hoặc phần mở rộng dành riêng cho triển khai cụ thể của bạn, không thể công bố vì yêu cầu bảo mật hoặc riêng tư tại tổ chức của bạn, hoặc có thể tốt hơn là công bố tại kho lưu trữ riêng của chúng, chẳng hạn như cho plugin và gói Composer mới cần phpMussel).

Kể từ v3, tất cả các chức năng của phpMussel đều tồn tại dưới dạng các lớp, nghĩa là trong một số trường hợp, các cơ chế [kế thừa đối tượng](https://www.php.net/manual/en/language.oop5.inheritance.php) do PHP cung cấp có thể là một cách dễ dàng và phù hợp để mở rộng phpMussel.

phpMussel cũng cung cấp các cơ chế mở rộng của riêng nó. Trước v3, cơ chế được ưu tiên là hệ thống plugin tích hợp của phpMussel. Kể từ v3, cơ chế được ưu tiên là trình điều phối sự kiện.

Mã boilerplate để mở rộng phpMussel và để viết plugin mới có sẵn công khai tại [kho lưu trữ boilerplate](https://github.com/phpMussel/plugin-boilerplates). Ở đó cũng có danh sách [tất cả các sự kiện hiện được hỗ trợ](https://github.com/phpMussel/plugin-boilerplates/tree/master/boilerplate-v3#currently-supported-events) và hướng dẫn chi tiết hơn về cách sử dụng mã boilerplate.

Bạn sẽ thấy rằng cấu trúc của mã boilerplate v3 giống với cấu trúc của các kho lưu trữ phpMussel v3 khác nhau. Đó không phải là sự ngẫu nhiên. Bất cứ khi nào có thể, tôi khuyên bạn nên sử dụng mã boilerplate v3 cho mục đích mở rộng và sử dụng các nguyên tắc thiết kế tương tự như của chính phpMussel v3. Nếu bạn chọn công bố phần mở rộng hoặc plugin mới của mình, bạn có thể tích hợp hỗ trợ Composer cho nó, và về mặt lý thuyết, những người khác có thể sử dụng phần mở rộng hoặc plugin của bạn theo cách giống hệt như chính phpMussel v3, chỉ cần yêu cầu nó cùng với các phụ thuộc Composer khác của họ và áp dụng mọi trình xử lý sự kiện cần thiết trong phần triển khai của họ. (Tất nhiên, đừng quên kèm theo hướng dẫn trong những gì bạn công bố, để những người khác biết về mọi trình xử lý sự kiện cần thiết có thể tồn tại và mọi thông tin khác có thể cần thiết để cài đặt và sử dụng đúng cách sản phẩm của bạn.)

---


### 5. <a name="SECTION5"></a>TÙY CHỌN CHO CẤU HÌNH

Sau đây là danh sách các chỉ thị cấu hình mà phpMussel chấp nhận, cùng với một mô tả về mục đích và chức năng của chúng.

```
Cấu hình (v3)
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

#### “core” (Thể loại)
Cấu hình chung (bất kỳ tùy chọn cấu hình lõi nào không thuộc về các loại khác).

##### “scan_log” `[string]`
- Tên tập tin để ghi lại tất cả kết quả quét. Chỉ định tên tập tin, hoặc để trống để vô hiệu hóa.

Lời khuyên hữu ích: Bạn có thể đính kèm thông tin ngày/giờ vào tên tập tin nhật ký bằng cách sử dụng dấu giữ chỗ định dạng thời gian. Các dấu giữ chỗ định dạng thời gian có sẵn được hiển thị tại <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### “scan_log_serialized” `[string]`
- Tên tập tin để ghi lại tất cả kết quả quét (sử dụng định dạng tuần tự hóa). Chỉ định tên tập tin, hoặc để trống để vô hiệu hóa.

Lời khuyên hữu ích: Bạn có thể đính kèm thông tin ngày/giờ vào tên tập tin nhật ký bằng cách sử dụng dấu giữ chỗ định dạng thời gian. Các dấu giữ chỗ định dạng thời gian có sẵn được hiển thị tại <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### “error_log” `[string]`
- Tập tin để ghi bất kỳ lỗi không nghiêm trọng nào được phát hiện. Chỉ định tên tập tin, hoặc để trống để vô hiệu hóa.

Lời khuyên hữu ích: Bạn có thể đính kèm thông tin ngày/giờ vào tên tập tin nhật ký bằng cách sử dụng dấu giữ chỗ định dạng thời gian. Các dấu giữ chỗ định dạng thời gian có sẵn được hiển thị tại <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### “outbound_request_log” `[string]`
- Tập tin để ghi nhật ký kết quả của bất kỳ yêu cầu gửi đi nào. Chỉ định tên tập tin, hoặc để trống để vô hiệu hóa.

Lời khuyên hữu ích: Bạn có thể đính kèm thông tin ngày/giờ vào tên tập tin nhật ký bằng cách sử dụng dấu giữ chỗ định dạng thời gian. Các dấu giữ chỗ định dạng thời gian có sẵn được hiển thị tại <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### “truncate” `[string]`
- Dọn dẹp nhật ký khi chúng đạt đến kích thước nhất định? Giá trị là kích thước tối đa bằng B/KB/MB/GB/TB mà một tập tin nhật ký có thể tăng lên trước khi bị dọn dẹp. Giá trị mặc định 0KB sẽ vô hiệu hóa dọn dẹp (nhật ký có thể tăng lên vô hạn). Lưu ý: Áp dụng cho từng tập tin riêng biệt! Kích thước tập tin nhật ký không được tính gộp.

##### “log_rotation_limit” `[int]`
- Xoay vòng nhật ký giới hạn số lượng tập tin nhật ký tồn tại cùng một lúc. Khi tạo tập tin nhật ký mới, nếu tổng số tập tin nhật ký vượt quá giới hạn được chỉ định, hành động được chỉ định sẽ được thực hiện. Bạn có thể chỉ định giới hạn mong muốn tại đây. Giá trị 0 sẽ vô hiệu hóa xoay vòng nhật ký.

##### “log_rotation_action” `[string]`
- Xoay vòng nhật ký giới hạn số lượng tập tin nhật ký tồn tại cùng một lúc. Khi tạo tập tin nhật ký mới, nếu tổng số tập tin nhật ký vượt quá giới hạn được chỉ định, hành động được chỉ định sẽ được thực hiện. Bạn có thể chỉ định hành động mong muốn tại đây.

```
log_rotation_action
├─Delete ("Xóa các tập tin nhật ký cũ nhất, cho đến khi giới hạn không còn vượt quá.")
└─Archive ("Trước tiên lưu trữ, và sau đó xóa các tập tin nhật ký cũ nhất, cho đến khi giới hạn không còn vượt quá.")
```

##### “timezone” `[string]`
- Dùng để chỉ định múi giờ sử dụng (ví dụ, Africa/Cairo, America/New_York, Asia/Tokyo, Australia/Perth, Europe/Berlin, Pacific/Guam, v.v.). Chỉ định “SYSTEM” để cho phép PHP tự động xử lý việc này cho bạn.

```
timezone
├─SYSTEM ("Sử dụng múi giờ mặc định của hệ thống.")
├─UTC ("UTC")
└─…Khác
```

##### “time_offset” `[int]`
- Độ lệch múi giờ, tính bằng phút.

##### “time_format” `[string]`
- Định dạng ngày/giờ mà phpMussel sử dụng. Có thể thêm tùy chọn bổ sung theo yêu cầu.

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
└─…Khác
```

__*Phần giữ chỗ – Giải trình – Ví dụ dựa trên 2024-04-30T18:27:49+08:00.*__<br />
`{yyyy}` – Năm – Ví dụ, 2024.<br />
`{yy}` – Năm viết tắt – Ví dụ, 24.<br />
`{Mon}` – Tên viết tắt của tháng (bằng tiếng Anh) – Ví dụ, Apr.<br />
`{mm}` – Tháng với số 0 đứng đầu – Ví dụ, 04.<br />
`{m}` – Tháng – Ví dụ, 4.<br />
`{Day}` – Tên viết tắt của ngày (bằng tiếng Anh) – Ví dụ, Tue.<br />
`{dd}` – Ngày với số 0 đứng đầu – Ví dụ, 30.<br />
`{d}` – Ngày – Ví dụ, 30.<br />
`{hh}` – Giờ với số 0 đứng đầu (sử dụng thời gian 24 giờ) – Ví dụ, 18.<br />
`{h}` – Giờ (sử dụng thời gian 24 giờ) – Ví dụ, 18.<br />
`{ii}` – Phút với số 0 đứng đầu – Ví dụ, 27.<br />
`{i}` – Phút – Ví dụ, 27.<br />
`{ss}` – Giây với số 0 đứng đầu – Ví dụ, 49.<br />
`{s}` – Giây – Ví dụ, 49.<br />
`{tz}` – Múi giờ (không có dấu hai chấm) – Ví dụ, +0800.<br />
`{t:z}` – Múi giờ (có dấu hai chấm) – Ví dụ, +08:00.

##### “ipaddr” `[string]`
- Nơi tìm địa chỉ IP của các yêu cầu kết nối? Hữu ích cho các dịch vụ như Cloudflare. Mặc định = REMOTE_ADDR. CẢNH BÁO: Không thay đổi mục này trừ khi bạn hiểu hậu quả.

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (Mặc định)")
└─…Khác
```

Xem thêm:
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid forwarded_for configuration directive](https://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### “delete_on_sight” `[bool]`
- Bật tùy chọn này sẽ hướng dẫn tập lệnh cố gắng xóa ngay lập tức bất kỳ tập tin tải lên nào khớp với bất kỳ tiêu chí phát hiện nào, qua chữ ký hay cách khác. Tập tin được xác định là “sạch” sẽ không bị chạm vào. Trong trường hợp tập tin lưu trữ, toàn bộ tập tin lưu trữ sẽ bị xóa, bất kể tập tin vi phạm chỉ là một trong nhiều tập tin chứa trong tập tin lưu trữ. Trong trường hợp quét tập tin tải lên, thông thường không cần kích hoạt tùy chọn này, bởi vì thông thường PHP sẽ tự động dọn dẹp nội dung bộ nhớ cache của nó khi thực hiện xong, nghĩa là nó thường sẽ xóa bất kỳ tập tin tải lên nào đi qua nó đến máy chủ, trừ khi chúng đã được chuyển, sao chép hoặc xóa rồi. Tùy chọn này được thêm vào đây như một biện pháp bảo mật bổ sung cho những người có phiên bản PHP có thể không luôn hoạt động theo cách mong đợi. False = Sau khi quét, không làm gì với tập tin [Mặc định]; True = Sau khi quét, nếu không sạch, xóa ngay lập tức.

##### “lang” `[string]`
- Xác định ngôn ngữ mặc định cho phpMussel.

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

##### “lang_override” `[bool]`
- Bản địa hóa theo HTTP_ACCEPT_LANGUAGE bất cứ khi nào có thể? True = Có [Mặc định]; False = Không.

##### “scan_cache_expiry” `[int]`
- phpMussel nên lưu kết quả quét trong bộ nhớ cache bao lâu? Giá trị là số giây lưu kết quả quét trong bộ nhớ cache. Mặc định là 21600 giây (6 giờ); Giá trị 0 sẽ vô hiệu hóa bộ nhớ cache kết quả quét.

##### “maintenance_mode” `[bool]`
- Bật chế độ bảo trì? True = Có; False = Không [Mặc định]. Vô hiệu hóa mọi thứ khác ngoài front-end. Đôi khi hữu ích khi bạn cập nhật CMS, framework, v.v.

##### “statistics” `[bool]`
- Theo dõi thống kê sử dụng phpMussel? True = Có; False = Không [Mặc định].

##### “hide_version” `[bool]`
- Ẩn thông tin phiên bản khỏi nhật ký và đầu ra của trang? True = Có; False = Không [Mặc định].

##### “disabled_channels” `[string]`
- Có thể dùng tùy chọn này để ngăn phpMussel sử dụng các kênh cụ thể khi gửi yêu cầu.

```
disabled_channels
├─GitHub ("GitHub")
├─BitBucket ("BitBucket")
├─VirusTotal_HTTPS ("VirusTotal (HTTPS)")
└─VirusTotal_HTTP ("VirusTotal (HTTP)")
```

##### “request_proxy” `[string]`
- Nếu bạn muốn gửi yêu cầu qua proxy, hãy chỉ định proxy đó tại đây. Nếu không, hãy để trống mục này.

##### “request_proxyauth” `[string]`
- Nếu gửi yêu cầu qua proxy và proxy đó yêu cầu tên người dùng và mật khẩu, hãy chỉ định tên người dùng và mật khẩu đó tại đây (ví dụ, `user:pass`). Nếu không, hãy để trống mục này.

##### “default_timeout” `[int]`
- Thời gian chờ mặc định cho các yêu cầu bên ngoài? Mặc định = 12 giây.

#### “signatures” (Thể loại)
Cấu hình cho chữ ký, tập tin chữ ký, v.v.

##### “active” `[string]`
- Danh sách các tập tin chữ ký được kích hoạt, phân tách bằng dấu phẩy. Lưu ý: Tập tin chữ ký phải được cài đặt trước khi bạn có thể kích hoạt nó. Để các tập tin mẫu thử hoạt động đúng, các tập tin chữ ký phải được cài đặt và kích hoạt.

##### “fail_silently” `[bool]`
- phpMussel nên báo cáo khi thiếu hoặc hỏng tập tin chữ ký? Nếu `fail_silently` bị vô hiệu hóa, tập tin bị thiếu hoặc bị hỏng sẽ được báo cáo khi quét, và nếu `fail_silently` được kích hoạt, tập tin bị thiếu hoặc bị hỏng sẽ bị bỏ qua, với báo cáo quét cho các tập tin không có vấn đề nào. Thông thường nên để ở trạng thái này, trừ khi bạn gặp sự cố hoặc vấn đề tương tự. False = Không cho phép; True = Cho phép [Mặc định].

##### “fail_extensions_silently” `[bool]`
- phpMussel nên báo cáo khi thiếu phần mở rộng? Nếu `fail_extensions_silently` bị vô hiệu hóa, phần mở rộng bị thiếu sẽ được báo cáo khi quét, và nếu `fail_extensions_silently` được kích hoạt, phần mở rộng bị thiếu hoặc bị hỏng sẽ bị bỏ qua, với báo cáo quét cho các tập tin không có vấn đề nào. Vô hiệu hóa tùy chọn này có thể làm tăng bảo mật của bạn, nhưng cũng có thể dẫn đến nhiều dương tính giả hơn. False = Không cho phép; True = Cho phép [Mặc định].

##### “detect_adware” `[bool]`
- phpMussel nên sử dụng chữ ký để phát hiện adware? False = Không; True = Có [Mặc định].

##### “detect_joke_hoax” `[bool]`
- phpMussel nên sử dụng chữ ký để phát hiện phần mềm độc hại dạng đùa và lừa đảo? False = Không; True = Có [Mặc định].

##### “detect_pua_pup” `[bool]`
- phpMussel nên sử dụng chữ ký để phát hiện PUA/PUP? False = Không; True = Có [Mặc định].

##### “detect_packer_packed” `[bool]`
- phpMussel nên sử dụng chữ ký để phát hiện trình đóng gói và dữ liệu đã được đóng gói? False = Không; True = Có [Mặc định].

##### “detect_shell” `[bool]`
- phpMussel nên sử dụng chữ ký để phát hiện shell script? False = Không; True = Có [Mặc định].

##### “detect_deface” `[bool]`
- phpMussel nên sử dụng chữ ký để phát hiện hành vi phá hoại giao diện trang web và công cụ phá hoại? False = Không; True = Có [Mặc định].

##### “detect_encryption” `[bool]`
- phpMussel nên phát hiện và chặn các tập tin được mã hóa? False = Không; True = Có [Mặc định].

##### “heuristic_threshold” `[int]`
- Có một số chữ ký của phpMussel được dự định để xác định mức đáng ngờ và các đặc điểm cho thấy tập tin có khả năng độc hại từ các tập tin đang được tải lên, mà không tự xác định chính các tập tin tải lên đó là độc hại. Giá trị “ngưỡng” này cho phpMussel biết tổng trọng số tối đa của các mức đáng ngờ và đặc điểm cho thấy tập tin có khả năng độc hại đang được tải lên được phép trước khi các tập tin đó bị gắn cờ là độc hại. Trong ngữ cảnh này, trọng số được định nghĩa là tổng các mức đáng ngờ và đặc điểm tiềm ẩn độc hại được xác định. Theo mặc định, giá trị này được đặt thành 3. Giá trị thấp hơn thường dẫn đến nhiều dương tính giả hơn nhưng nhiều tập tin độc hại hơn được gắn cờ, trong khi giá trị cao hơn thường dẫn đến ít dương tính giả hơn nhưng ít tập tin độc hại hơn được gắn cờ. Nói chung, tốt nhất nên giữ giá trị này ở mặc định trừ khi bạn gặp vấn đề liên quan đến nó.

#### “files” (Thể loại)
Các chi tiết cụ thể về cách xử lý tập tin khi quét.

##### “filesize_limit” `[string]`
- Giới hạn kích thước tập tin, tính bằng KB. 65536 = 64MB [Mặc định]; 0 = Không giới hạn (luôn nằm trong danh sách xám); mọi giá trị số dương đều được chấp nhận. Điều này có thể hữu ích khi cấu hình PHP của bạn giới hạn lượng bộ nhớ mà một tiến trình có thể giữ, hoặc nếu PHP của bạn giới hạn kích thước tải lên.

##### “filesize_response” `[bool]`
- Làm gì với tập tin vượt quá giới hạn kích thước tải lên (nếu có). False = Danh sách trắng; True = Danh sách đen [Mặc định].

##### “filetype_whitelist” `[string]`
- Danh sách trắng:

__Làm thế nào điều này hoạt động.__ Nếu hệ thống của bạn chỉ cho phép các loại tập tin cụ thể được tải lên, hoặc nếu hệ thống của bạn từ chối rõ ràng các loại tập tin cụ thể, việc chỉ định các loại tập tin trong danh sách trắng, danh sách đen và danh sách xám có thể tăng tốc độ quét bằng cách cho phép tập lệnh bỏ qua một số loại tập tin nhất định. Định dạng là CSV (giá trị phân tách bằng dấu phẩy).

__Thứ tự hợp lý của chế biến.__ Nếu loại tập tin nằm trong danh sách trắng, tập tin sẽ không được quét và không bị chặn, và cũng không được kiểm tra với danh sách đen hay danh sách xám. Nếu loại tập tin nằm trong danh sách đen, tập tin sẽ không được quét nhưng vẫn bị chặn, và cũng không được kiểm tra với danh sách xám. Nếu danh sách xám trống, hoặc nếu danh sách xám không trống và loại tập tin nằm trong danh sách xám, tập tin được quét như bình thường và việc chặn nó được quyết định dựa trên kết quả quét; nhưng nếu danh sách xám không trống và loại tập tin không nằm trong danh sách xám, tập tin được xử lý như thể nó nằm trong danh sách đen, do đó nó không được quét nhưng vẫn bị chặn.

##### “filetype_blacklist” `[string]`
- Danh sách đen:

__Làm thế nào điều này hoạt động.__ Nếu hệ thống của bạn chỉ cho phép các loại tập tin cụ thể được tải lên, hoặc nếu hệ thống của bạn từ chối rõ ràng các loại tập tin cụ thể, việc chỉ định các loại tập tin trong danh sách trắng, danh sách đen và danh sách xám có thể tăng tốc độ quét bằng cách cho phép tập lệnh bỏ qua một số loại tập tin nhất định. Định dạng là CSV (giá trị phân tách bằng dấu phẩy).

__Thứ tự hợp lý của chế biến.__ Nếu loại tập tin nằm trong danh sách trắng, tập tin sẽ không được quét và không bị chặn, và cũng không được kiểm tra với danh sách đen hay danh sách xám. Nếu loại tập tin nằm trong danh sách đen, tập tin sẽ không được quét nhưng vẫn bị chặn, và cũng không được kiểm tra với danh sách xám. Nếu danh sách xám trống, hoặc nếu danh sách xám không trống và loại tập tin nằm trong danh sách xám, tập tin được quét như bình thường và việc chặn nó được quyết định dựa trên kết quả quét; nhưng nếu danh sách xám không trống và loại tập tin không nằm trong danh sách xám, tập tin được xử lý như thể nó nằm trong danh sách đen, do đó nó không được quét nhưng vẫn bị chặn.

##### “filetype_greylist” `[string]`
- Danh sách xám:

__Làm thế nào điều này hoạt động.__ Nếu hệ thống của bạn chỉ cho phép các loại tập tin cụ thể được tải lên, hoặc nếu hệ thống của bạn từ chối rõ ràng các loại tập tin cụ thể, việc chỉ định các loại tập tin trong danh sách trắng, danh sách đen và danh sách xám có thể tăng tốc độ quét bằng cách cho phép tập lệnh bỏ qua một số loại tập tin nhất định. Định dạng là CSV (giá trị phân tách bằng dấu phẩy).

__Thứ tự hợp lý của chế biến.__ Nếu loại tập tin nằm trong danh sách trắng, tập tin sẽ không được quét và không bị chặn, và cũng không được kiểm tra với danh sách đen hay danh sách xám. Nếu loại tập tin nằm trong danh sách đen, tập tin sẽ không được quét nhưng vẫn bị chặn, và cũng không được kiểm tra với danh sách xám. Nếu danh sách xám trống, hoặc nếu danh sách xám không trống và loại tập tin nằm trong danh sách xám, tập tin được quét như bình thường và việc chặn nó được quyết định dựa trên kết quả quét; nhưng nếu danh sách xám không trống và loại tập tin không nằm trong danh sách xám, tập tin được xử lý như thể nó nằm trong danh sách đen, do đó nó không được quét nhưng vẫn bị chặn.

##### “check_archives” `[bool]`
- Cố gắng kiểm tra nội dung của tập tin lưu trữ? False = Không kiểm tra; True = Kiểm tra [Mặc định]. Được hỗ trợ: 7Z/7ZIP, AAR, APK, AR/DEB, BZ/BZIP2, CAB, EAR, GZ/GZIP, ISO, JAR, LHA/LZH, LZF, LZMA, PHAR, RAR, TAR, TBZ, TGZ, TXZ, TZST, WAR, XZ, Z, ZIP, ZSTD.

##### “filesize_archives” `[bool]`
- Kế thừa danh sách đen/trắng cho kích thước của tập tin trong tập tin lưu trữ? False = Không (áp dụng danh sách xám cho mọi thứ); True = Có [Mặc định].

##### “filetype_archives” `[bool]`
- Kế thừa danh sách đen/trắng cho loại tập tin trong tập tin lưu trữ? False = Không (chỉ áp dụng danh sách xám cho mọi thứ) [Mặc định]; True = Có.

##### “max_recursion” `[int]`
- Độ sâu đệ quy tối đa cho tập tin lưu trữ. Mặc định = 3.

##### “block_encrypted_archives” `[bool]`
- Phát hiện và chặn tập tin lưu trữ được mã hóa và các vùng chứa dữ liệu được mã hóa khác (chẳng hạn như tài liệu PDF và tài liệu Microsoft Office có mật khẩu)? Vì phpMussel không thể quét nội dung của tập tin lưu trữ và vùng chứa được mã hóa, kẻ tấn công có thể dùng mã hóa như một cách để cố gắng vượt qua phpMussel, phần mềm chống vi-rút và các biện pháp bảo vệ khác. Chặn các mục này có thể giúp giảm rủi ro đó. Khi chúng không bị chặn, quá trình quét được báo cáo là chỉ hoàn tất một phần. False = Không; True = Có [Mặc định].

##### “max_files_in_archives” `[int]`
- Số lượng tập tin tối đa cần quét từ bên trong một tập tin lưu trữ trước khi hủy quét. Mặc định = 0 (không giới hạn).

##### “max_decompressed_entry_size” `[string]`
- Kích thước tối đa mà một thành phần nội dung bất kỳ có thể đạt tới sau khi được giải nén hoặc giải mã trong quá trình phpMussel quét các tập tin nén (chẳng hạn như GZ, BZ, XZ, Zstandard, LZMA, Z và LZF), tập tin nằm trong tập tin lưu trữ (như ZIP, RAR, 7Z, CAB, ISO, LHA, PHAR và AR), cũng như nội dung của tài liệu PDF và tập tin hợp nhất OLE (chẳng hạn như tài liệu Microsoft Office phiên bản cũ). Tập tin lưu trữ TAR không bị ảnh hưởng, vì nội dung bên trong chúng không được nén. Nội dung vượt quá kích thước này sẽ bị cắt tại giới hạn đó. Mặc định = 32MB. Giá trị bằng hoặc nhỏ hơn 0 sẽ khôi phục mặc định (cố ý không có tùy chọn “không giới hạn”, vì điều đó sẽ khiến phpMussel dễ bị tấn công bằng các tập tin nén độc hại, hay còn gọi là “bom giải nén”). Quá trình quét đòi hỏi lượng bộ nhớ lớn gấp nhiều lần so với dữ liệu đang được quét, do đó, tương tự như chỉ thị scannable_threshold, giá trị này không nên vượt quá khoảng một phần năm tổng bộ nhớ được cấp cho PHP (phpMussel sẽ tự động giảm giới hạn này nếu PHP không còn nhiều bộ nhớ khả dụng). Giá trị này không được vượt quá giới hạn tổng kích thước.

##### “max_decompressed_total_size” `[string]`
- Tổng kích thước tối đa mà toàn bộ nội dung được trích xuất từ một tập tin lưu trữ (chẳng hạn như ZIP, RAR, 7Z, CAB, ISO, LHA, PHAR hoặc AR), tập tin PDF hoặc tập tin hợp nhất OLE (chẳng hạn như tập tin Microsoft Office phiên bản cũ) có thể đạt tới sau khi được giải nén hoặc giải mã trong quá trình phpMussel quét nội dung của tập tin đó. Khi đạt đến kích thước này, mọi nội dung tiếp theo sẽ không được trích xuất. Mặc định = 128MB. Giá trị bằng hoặc nhỏ hơn 0 sẽ khôi phục cài đặt mặc định. Chỉ thị này tồn tại để ngăn một tập tin nhỏ tiêu tốn quá nhiều bộ nhớ khi được giải mã. Giống như giới hạn kích thước mục nhập, giá trị này sẽ tự động giảm xuống khi PHP còn ít bộ nhớ khả dụng.

##### “chameleon_from_php” `[bool]`
- Tìm kiếm định danh PHP trong các tập tin không phải PHP và không phải tập tin lưu trữ được công nhận. False = Tắt; True = Bật.

##### “can_contain_php_file_extensions” `[string]`
- Danh sách các phần mở rộng tập tin được phép chứa mã PHP, phân tách bằng dấu phẩy. Nếu phát hiện tắc kè hoa PHP được kích hoạt, các tập tin chứa mã PHP có phần mở rộng không nằm trong danh sách này sẽ bị phát hiện là tắc kè hoa PHP.

##### “chameleon_from_exe” `[bool]`
- Tìm kiếm định danh tập tin thực thi trong các tập tin không phải tập tin thực thi và không phải tập tin lưu trữ được công nhận, và tìm tập tin thực thi có định danh sai. False = Tắt; True = Bật.

##### “chameleon_to_archive” `[bool]`
- Phát hiện tiêu đề không chính xác trong tập tin lưu trữ và tập tin nén. Được hỗ trợ: 7Z/7ZIP, AAR, APK, AR/DEB, BZ/BZIP2, CAB, EAR, GZ/GZIP, JAR, LHA/LZH, LZ4, LZIP, RAR, TBZ, TGZ, TXZ, TZST, WAR, XZ, ZIP, ZSTD. False = Tắt; True = Bật.

##### “chameleon_to_doc” `[bool]`
- Tìm kiếm tài liệu văn phòng có định danh sai. Được hỗ trợ: DOC, DOCM, DOCX, DOT, DOTM, DOTX, ODF, ODG, ODP, ODS, ODT, OTG, OTP, OTS, OTT, POT, POTM, POTX, PPA, PPAM, PPS, PPSM, PPSX, PPT, PPTM, PPTX, SLDM, SLDX, WIZ, XLA, XLAM, XLM, XLS, XLSB, XLSM, XLSX, XLT, XLTM, XLTX, XLW. False = Tắt; True = Bật.

##### “chameleon_to_img” `[bool]`
- Tìm kiếm hình ảnh có định danh sai. Được hỗ trợ: BMP, DIB, PNG, GIF, JPEG, JPG, XCF, PSD, PDD, WEBP. False = Tắt; True = Bật.

##### “chameleon_to_pdf” `[bool]`
- Tìm kiếm tập tin PDF có định danh sai. False = Tắt; True = Bật.

##### “archive_file_extensions” `[string]`
- Các phần mở rộng được công nhận cho tập tin lưu trữ (định dạng là CSV; chỉ nên thêm hoặc bỏ khi có vấn đề xảy ra; bỏ không cần thiết có thể khiến tập tin lưu trữ bị báo dương tính giả, trong khi thêm không cần thiết về bản chất sẽ đưa những gì bạn thêm vào danh sách trắng khỏi việc phát hiện các vectơ tấn công, chẳng hạn; hãy sửa đổi cẩn thận; cũng lưu ý rằng điều này không ảnh hưởng đến những gì tập tin lưu trữ có thể và không thể phân tích ở cấp độ nội dung). Danh sách này, theo mặc định, liệt kê các định dạng phổ biến nhất trên hầu hết các hệ thống và CMS, nhưng cố ý không nhất thiết phải toàn diện.

##### “block_control_characters” `[bool]`
- Chặn bất kỳ tập tin chứa ký tự điều khiển nào (khác với xuống dòng)? Nếu bạn __*CHỈ*__ tải lên văn bản thuần, bạn có thể bật tùy chọn này để có thêm một số biện pháp bảo vệ cho hệ thống của bạn. Tuy nhiên, nếu bạn tải lên bất cứ thứ gì khác ngoài văn bản thuần, cho phép mục này có thể dẫn đến dương tính giả. False = Không chặn [Mặc định]; True = Chặn.

##### “corrupted_exe” `[bool]`
- Phát hiện và chặn tập tin PE (portable executable / thực thi di động) bị hỏng? False = Bỏ qua; True = Chặn [Mặc định]. Thường (nhưng không phải lúc nào), khi một khía cạnh cụ thể của tập tin PE bị hỏng hoặc không thể phân tích chính xác, điều đó có thể cho thấy nhiễm vi-rút. Các quy trình mà hầu hết chương trình chống vi-rút dùng để phát hiện vi-rút trong tập tin PE đòi hỏi phân tích các tập tin đó theo cách mà, nếu lập trình viên của vi-rút biết đến, họ sẽ cố gắng ngăn chặn một cách cụ thể, để vi-rút của họ không bị phát hiện.

##### “decode_threshold” `[string]`
- Ngưỡng cho độ dài dữ liệu thô mà tại đó nên phát hiện các lệnh giải mã (trong trường hợp có vấn đề hiệu suất đáng chú ý khi quét). Mặc định = 512KB. Số không hoặc null sẽ vô hiệu hóa ngưỡng (loại bỏ mọi giới hạn dựa trên kích thước tập tin).

##### “scannable_threshold” `[string]`
- Ngưỡng cho độ dài dữ liệu mà phpMussel được phép đọc và quét (trong trường hợp có vấn đề hiệu suất đáng chú ý khi quét). Mặc định = 32MB. Số không hoặc null sẽ vô hiệu hóa ngưỡng. Nói chung, giá trị này không nên nhỏ hơn kích thước trung bình của tập tin tải lên mà bạn muốn và mong đợi nhận được trên máy chủ hay trang web của bạn, không nên nhỏ hơn tùy chọn filesize_limit, và không nên nhỏ hơn khoảng một phần năm tổng bộ nhớ được cấp cho PHP thông qua tập tin cấu hình “php.ini”. Tùy chọn này tồn tại để cố gắng ngăn phpMussel sử dụng quá nhiều bộ nhớ (điều đó sẽ ngăn nó quét thành công các tập tin vượt quá một kích thước nhất định).

##### “allow_leading_trailing_dots” `[bool]`
- Cho phép dấu chấm ở đầu và cuối tên tập tin? Điều này đôi khi có thể được dùng để ẩn tập tin hoặc lừa một số hệ thống cho phép duyệt thư mục. False = Không cho phép [Mặc định]; True = Cho phép.

##### “block_macros” `[bool]`
- Thử chặn bất kỳ tập tin nào chứa macro? Một số loại tài liệu và bảng tính có thể chứa macro thực thi, do đó tạo ra một vectơ phần mềm độc hại tiềm ẩn nguy hiểm. False = Không chặn [Mặc định]; True = Chặn.

##### “only_allow_images” `[bool]`
- Khi được đặt thành true, bất kỳ tập tin không phải hình ảnh nào mà máy quét gặp phải sẽ bị gắn cờ ngay lập tức mà không được quét. Điều này có thể giúp giảm thời gian cần thiết để hoàn tất quét trong một số trường hợp. Đặt thành false theo mặc định.

##### “entropy_limit” `[float]`
- Giới hạn entropy cho các chữ ký sử dụng dữ liệu được chuẩn hóa (mặc định là 7.7). Trong ngữ cảnh này, entropy được định nghĩa là entropy Shannon của nội dung tập tin đang được quét. Khi cả giới hạn entropy và giới hạn kích thước tập tin entropy đều bị vượt quá, một số chữ ký sử dụng dữ liệu chuẩn hóa sẽ bị bỏ qua để giảm nguy cơ dương tính giả.

##### “entropy_filesize_limit” `[string]`
- Giới hạn kích thước tập tin entropy cho các chữ ký sử dụng dữ liệu được chuẩn hóa (mặc định là 256KB). Khi cả giới hạn entropy và giới hạn kích thước tập tin entropy đều bị vượt quá, một số chữ ký sử dụng dữ liệu chuẩn hóa sẽ bị bỏ qua để giảm nguy cơ dương tính giả.

#### “quarantine” (Thể loại)
Cấu hình cho kiểm dịch.

##### “quarantine_key” `[string]`
- phpMussel có thể kiểm dịch các tập tin tải lên bị chặn, nếu đó là điều bạn muốn nó làm. Người dùng thông thường của phpMussel, những người chỉ đơn giản muốn bảo vệ dịch vụ lưu trữ hoặc trang web của họ và không quan tâm đến việc phân tích sâu bất kỳ tập tin tải lên nào đã bị gắn cờ, nên để chức năng này bị vô hiệu hóa, nhưng bất kỳ người dùng nào quan tâm đến phân tích sâu hơn các tập tin tải lên đã bị gắn cờ để nghiên cứu phần mềm độc hại hoặc mục đích tương tự nên kích hoạt chức năng này. Kiểm dịch các tập tin tải lên đã bị gắn cờ đôi khi cũng có thể hỗ trợ gỡ lỗi dương tính giả, nếu điều đó thường xuyên xảy ra với bạn. Để vô hiệu hóa chức năng kiểm dịch, chỉ cần để trống tùy chọn `quarantine_key`, hoặc xóa nội dung của nó nếu nó không trống. Để kích hoạt chức năng kiểm dịch, hãy nhập một giá trị vào tùy chọn này. `quarantine_key` là một tính năng bảo mật quan trọng của chức năng kiểm dịch, cần thiết như một phương tiện để ngăn chức năng kiểm dịch bị kẻ tấn công tiềm năng khai thác và như một phương tiện để ngăn việc thực thi tiềm năng của tập tin lưu trữ trong kiểm dịch. Nên đối xử với `quarantine_key` giống như mật khẩu của bạn: càng dài càng tốt, và hãy giữ nó thật chặt. Để đạt hiệu quả tốt nhất, hãy sử dụng kết hợp với `delete_on_sight`.

##### “quarantine_max_filesize” `[string]`
- Kích thước tối đa cho phép của một tập tin để được kiểm dịch. Tập tin lớn hơn giá trị được chỉ định sẽ KHÔNG được kiểm dịch. Tùy chọn này rất quan trọng như một phương tiện để khiến kẻ tấn công tiềm năng khó làm tràn kiểm dịch của bạn bằng dữ liệu không mong muốn hơn, điều có thể gây ra việc sử dụng quá mức dữ liệu trên dịch vụ lưu trữ của bạn. Mặc định = 2MB.

##### “quarantine_max_usage” `[string]`
- Mức sử dụng bộ nhớ tối đa cho phép đối với kiểm dịch. Nếu tổng mức sử dụng bộ nhớ của kiểm dịch đạt giá trị này, các tập tin tồn tại lâu nhất trong kiểm dịch sẽ bị xóa cho đến khi tổng mức sử dụng bộ nhớ không còn đạt giá trị này. Tùy chọn này rất quan trọng như một phương tiện để khiến kẻ tấn công tiềm năng khó làm tràn kiểm dịch của bạn bằng dữ liệu không mong muốn hơn, điều có thể gây ra việc sử dụng quá mức dữ liệu trên dịch vụ lưu trữ của bạn. Mặc định = 64MB.

##### “quarantine_max_files” `[int]`
- Số lượng tập tin tối đa có thể tồn tại trong kiểm dịch. Khi thêm tập tin mới vào kiểm dịch, nếu số này vượt quá giới hạn, các tập tin cũ nhất sẽ bị xóa cho đến khi số còn lại không còn vượt quá giới hạn. Mặc định = 100.

#### “virustotal” (Thể loại)
Cấu hình cho tích hợp VirusTotal.

##### “vt_public_api_key” `[string]`
- Nếu bạn muốn, phpMussel có thể quét tập tin bằng API VirusTotal như một cách để cung cấp khả năng bảo vệ tăng cường đáng kể chống lại vi-rút, trojan, phần mềm độc hại và các mối đe dọa khác. Theo mặc định, việc quét tập tin bằng API VirusTotal bị vô hiệu hóa. Để kích hoạt, cần có khóa API từ VirusTotal. Vì những lợi ích đáng kể mà tính năng này có thể mang lại cho bạn, tôi rất khuyên bạn nên cho phép nó. Tuy nhiên, xin lưu ý rằng để sử dụng API VirusTotal, bạn __*PHẢI*__ đồng ý với điều khoản dịch vụ của họ và bạn __*PHẢI*__ tuân theo tất cả hướng dẫn được mô tả trong tài liệu của VirusTotal! Bạn KHÔNG được phép sử dụng tích hợp này TRỪ KHI: bạn đã đọc và đồng ý với Điều khoản và Điều kiện của VirusTotal và API của nó. Bạn đã đọc và hiểu, ở mức tối thiểu, phần mở đầu trong tài liệu API công khai của VirusTotal (mọi nội dung sau “VirusTotal Public API v2.0” nhưng trước “Contents”).

Xem thêm:
- [Terms of Service](https://www.virustotal.com/en/about/terms-of-service/)
- [Getting started](https://developers.virustotal.com/reference)

##### “vt_suspicion_level” `[int]`
- Theo mặc định, phpMussel sẽ hạn chế các tập tin được quét bằng API VirusTotal ở những tập tin mà nó coi là “đáng ngờ”. Bạn có thể tùy chọn điều chỉnh hạn chế này bằng cách thay đổi giá trị của tùy chọn `vt_suspicion_level`.

```
vt_suspicion_level
├─0 ("Chỉ quét các tập tin có trọng số heuristic."): Các tập tin sẽ chỉ được quét nếu chúng chịu một số
│ trọng số heuristic. Trọng số heuristic có thể phát sinh từ
│ các chữ ký nhằm bắt dấu vân tay phổ biến gợi ý lây
│ nhiễm nhưng không đảm bảo lây nhiễm. Đối với các kết
│ quả chứng minh sự nghi ngờ nhưng không cung cấp bất kỳ sự
│ chắc chắn nào, việc tra cứu có thể phục vụ để đưa ra ý
│ kiến thứ hai.
├─1 ("Quét các tập tin có trọng số heuristic, tập tin thực thi, và tập tin có khả năng chứa dữ liệu thực thi."): Ví dụ về tập tin thực thi, và tập tin có khả năng chứa
│ dữ liệu thực thi, bao gồm tập tin Windows PE, tập tin Linux ELF,
│ tập tin Mach-O, tập tin DOCX, tập tin ZIP, vv.
└─2 (Quét tất cả các tập tin.)
```

##### “vt_weighting” `[int]`
- phpMussel nên áp dụng kết quả quét từ API VirusTotal như các phát hiện hay như trọng số phát hiện? Tùy chọn này tồn tại bởi vì, mặc dù việc quét một tập tin bằng nhiều công cụ (như VirusTotal làm) thường dẫn đến tỷ lệ phát hiện cao hơn (và do đó nhiều tập tin độc hại bị bắt hơn), nó cũng có thể dẫn đến nhiều dương tính giả hơn, và vì thế, trong một số trường hợp, kết quả quét có thể tốt hơn nếu được dùng như một điểm tin cậy chứ không phải kết luận dứt khoát. Nếu giá trị 0 được sử dụng, kết quả quét từ API VirusTotal sẽ được áp dụng như các phát hiện, và do đó, nếu bất kỳ công cụ nào được VirusTotal sử dụng đánh dấu tập tin được quét là độc hại, phpMussel sẽ coi tập tin đó là độc hại. Nếu bất kỳ giá trị nào khác được sử dụng, kết quả quét từ API VirusTotal sẽ được áp dụng như trọng số phát hiện, và do đó, số lượng công cụ được VirusTotal sử dụng đánh dấu tập tin được quét là độc hại sẽ đóng vai trò như một điểm tin cậy (hay trọng số phát hiện) cho việc liệu tập tin được quét có nên bị phpMussel coi là độc hại hay không (giá trị được sử dụng sẽ đại diện cho số điểm tin cậy hay trọng số tối thiểu cần thiết để có thể bị coi là độc hại). Giá trị 0 được sử dụng theo mặc định.

##### “vt_quota_rate” `[int]`
- Theo tài liệu API VirusTotal, giới hạn là tối đa 4 yêu cầu cho bất kỳ tài nguyên nào trong bất kỳ khung thời gian 1 phút nào. Nếu bạn chạy honeyclient, honeypot hoặc bất kỳ tự động hóa nào khác cung cấp tài nguyên cho VirusTotal, bạn có thể không chỉ được lấy báo cáo mà còn được hạn ngạch yêu cầu cao hơn. Theo mặc định, phpMussel sẽ tuân thủ nghiêm ngặt các giới hạn này, nhưng vì hạn ngạch yêu cầu có thể được tăng lên, hai tùy chọn này được cung cấp như một phương tiện để bạn hướng dẫn phpMussel biết giới hạn nào nó phải tuân thủ. Trừ khi bạn được hướng dẫn làm như vậy, không nên tăng các giá trị này, nhưng nếu bạn đã gặp vấn đề liên quan đến hạn ngạch của mình, việc giảm các giá trị __*CÓ THỂ*__ đôi khi giúp bạn đối phó với những vấn đề này. Hạn ngạch yêu cầu của bạn được xác định là `vt_quota_rate` yêu cầu cho bất kỳ tài nguyên nào trong bất kỳ khung thời gian `vt_quota_time` phút nào.

##### “vt_quota_time” `[int]`
- (Xem mô tả ở trên).

#### “urlscanner” (Thể loại)
Cấu hình cho máy quét URL.

##### “google_api_key” `[string]`
- Cho phép tra cứu đến API Google Safe Browsing khi khóa API cần thiết được xác định.

Xem thêm:
- [Google API Console](https://console.developers.google.com/)

##### “maximum_api_lookups” `[int]`
- Số lần tra cứu API tối đa được phép thực hiện cho mỗi lần quét lặp riêng lẻ. Vì mỗi lần tra cứu API bổ sung sẽ làm tăng tổng thời gian cần thiết để hoàn tất mỗi lần quét lặp, bạn có thể muốn đặt giới hạn để tăng tốc các quy trình quét tổng thể. Khi đặt thành 0, không có giới hạn số lần tra cứu API tối đa nào được áp dụng. Mặc định là 10.

##### “maximum_api_lookups_response” `[bool]`
- Phải làm gì nếu vượt quá số lần tra cứu API tối đa được phép? False = Không làm gì (tiếp tục xử lý) [Mặc định]; True = Gắn cờ/chặn tập tin.

##### “cache_time” `[int]`
- Kết quả tra cứu API nên được lưu trong bộ nhớ cache trong bao lâu (tính bằng giây)? Mặc định là 3600 giây (1 giờ).

#### “legal” (Thể loại)
Cấu hình cho các yêu cầu pháp lý.

##### “pseudonymise_ip_addresses” `[bool]`
- Giả danh hóa địa chỉ IP khi ghi vào tập tin nhật ký? True = Có [Mặc định]; False = Không.

##### “privacy_policy” `[string]`
- Địa chỉ của chính sách bảo mật liên quan được hiển thị ở chân trang của bất kỳ trang nào được tạo. Chỉ định URL, hoặc để trống để vô hiệu hóa.

#### “supplementary_cache_options” (Thể loại)
Tùy chọn bộ nhớ cache bổ sung. Lưu ý: Việc thay đổi các giá trị này có thể khiến bạn bị đăng xuất.

##### “prefix” `[string]`
- Giá trị được chỉ định ở đây sẽ được thêm vào trước tất cả các khóa mục nhập bộ nhớ cache. Mặc định = “phpMussel_”. Khi có nhiều bản cài đặt trên cùng một máy chủ, điều này có thể hữu ích để giữ bộ nhớ cache của chúng tách biệt.

##### “enable_apcu” `[bool]`
- Xác định có nên thử sử dụng APCu để lưu trữ hay không. Mặc định = True.

##### “enable_memcached” `[bool]`
- Xác định có nên thử sử dụng Memcached để lưu trữ hay không. Mặc định = False.

##### “enable_redis” `[bool]`
- Xác định có nên thử sử dụng Redis để lưu trữ hay không. Mặc định = False.

##### “enable_pdo” `[bool]`
- Xác định có nên thử sử dụng PDO để lưu trữ hay không. Mặc định = False.

##### “memcached_host” `[string]`
- Giá trị máy chủ Memcached. Mặc định = localhost.

##### “memcached_port” `[int]`
- Giá trị cổng Memcached. Mặc định = “11211”.

##### “redis_host” `[string]`
- Giá trị máy chủ Redis. Mặc định = localhost.

##### “redis_port” `[int]`
- Giá trị cổng Redis. Mặc định = “6379”.

##### “redis_timeout” `[float]`
- Giá trị thời gian chờ Redis. Mặc định = “2.5”.

##### “redis_database_number” `[int]`
- Số cơ sở dữ liệu Redis. Mặc định = 0. Lưu ý: Không thể sử dụng các giá trị khác 0 với Redis Cluster.

##### “pdo_dsn” `[string]`
- Giá trị DSN PDO. Mặc định = “mysql:dbname=phpmussel;host=localhost;port=3306”.

__Câu hỏi thường gặp.__ *<a href="https://github.com/phpMussel/Docs/blob/master/readme.vi.md#user-content-HOW_TO_USE_PDO" hreflang="vi-VN">“PDO DSN” là gì? Làm cách nào tôi có thể sử dụng PDO với phpMussel?</a>*

##### “pdo_username” `[string]`
- Tên người dùng PDO.

##### “pdo_password” `[string]`
- Mật khẩu PDO.

#### “frontend” (Thể loại)
Cấu hình cho front-end.

##### “frontend_log” `[string]`
- Tập tin để ghi các lần thử đăng nhập front-end. Chỉ định tên tập tin, hoặc để trống để vô hiệu hóa.

Lời khuyên hữu ích: Bạn có thể đính kèm thông tin ngày/giờ vào tên tập tin nhật ký bằng cách sử dụng dấu giữ chỗ định dạng thời gian. Các dấu giữ chỗ định dạng thời gian có sẵn được hiển thị tại <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### “max_login_attempts” `[int]`
- Số lần thử đăng nhập front-end tối đa. Mặc định = 5.

##### “numbers” `[string]`
- Bạn muốn số được hiển thị như thế nào? Hãy chọn ví dụ có vẻ phù hợp nhất với bạn.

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

##### “default_algo” `[string]`
- Xác định thuật toán sẽ sử dụng cho tất cả mật khẩu và phiên trong tương lai.

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### “theme” `[string]`
- Chủ đề sẽ được sử dụng cho front-end.

```
theme
├─default ("Mặc định")
├─bluemetal ("Blue Metal")
├─fullmoon ("Full Moon")
├─moss ("Moss")
├─primer ("Primer")
├─primerdark ("Primer Dark")
├─rbi ("Red-Blue Inverted")
├─slate ("Slate")
└─…Khác
```

##### “theme_mode” `[string]`
- Chế độ cho chủ đề sẽ được sử dụng cho front-end.

```
theme_mode
├─normal ("Bình thường")
└─inverted ("Nghịch đảo")
```

##### “magnification” `[float]`
- Phóng to phông chữ. Mặc định = 1.

##### “custom_header” `[string]`
- Được chèn dưới dạng HTML ở đầu tất cả các trang front-end. Điều này có thể hữu ích nếu bạn muốn bao gồm biểu trưng trang web, tiêu đề tùy chỉnh, tập lệnh hoặc nội dung tương tự trên tất cả các trang như vậy.

##### “custom_footer” `[string]`
- Được chèn dưới dạng HTML ở cuối tất cả các trang front-end. Điều này có thể hữu ích nếu bạn muốn bao gồm thông báo pháp lý, liên kết liên hệ, thông tin doanh nghiệp hoặc nội dung tương tự trên tất cả các trang như vậy.

#### “web” (Thể loại)
Cấu hình cho trình xử lý tải lên.

##### “uploads_log” `[string]`
- Tập tin ghi lại tất cả các tải lên bị chặn. Chỉ định tên tập tin, hoặc để trống để vô hiệu hóa.

Lời khuyên hữu ích: Bạn có thể đính kèm thông tin ngày/giờ vào tên tập tin nhật ký bằng cách sử dụng dấu giữ chỗ định dạng thời gian. Các dấu giữ chỗ định dạng thời gian có sẵn được hiển thị tại <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### “forbid_on_block” `[bool]`
- phpMussel nên gửi 403 Forbidden cùng với thông báo tập tin tải lên bị chặn, hay chỉ sử dụng 200 OK? False = Không (200); True = Có (403) [Mặc định].

##### “unsupported_media_type_header” `[bool]`
- phpMussel có nên gửi tiêu đề 415 khi tải lên bị chặn do loại tập tin nằm trong danh sách đen không? Khi được đặt thành true, cài đặt này thay thế `forbid_on_block`. False = Không [Mặc định]; True = Có.

##### “max_uploads” `[int]`
- Số lượng tập tin tối đa được phép quét trong khi quét tập tin tải lên, trước khi hủy quá trình quét và thông báo cho người dùng rằng họ đang tải lên quá nhiều tập tin cùng lúc! Về lý thuyết, điều này cung cấp biện pháp bảo vệ chống lại cuộc tấn công trong đó kẻ tấn công cố gắng DDoS hệ thống hoặc CMS của bạn bằng cách làm quá tải phpMussel để làm chậm quá trình PHP cho đến khi nó dừng lại. Đề xuất: 10. Bạn có thể muốn tăng hoặc giảm số này tùy thuộc vào tốc độ phần cứng của bạn. Lưu ý rằng con số này không tính hoặc bao gồm nội dung của tập tin lưu trữ.

##### “ignore_upload_errors” `[bool]`
- Nói chung, tùy chọn này nên bị vô hiệu hóa, trừ khi nó cần thiết để phpMussel hoạt động đúng trên hệ thống cụ thể của bạn. Thông thường, khi bị vô hiệu hóa, khi phpMussel phát hiện sự hiện diện của các phần tử trong mảng `$_FILES`, nó sẽ cố gắng bắt đầu quét các tập tin mà những phần tử này đại diện, và nếu những phần tử này trống, phpMussel sẽ trả về thông báo lỗi. Đây là hành vi thích hợp cho phpMussel. Tuy nhiên, đối với một số CMS, các phần tử trống trong `$_FILES` có thể xuất hiện do hành vi tự nhiên của CMS đó, hoặc lỗi có thể được báo cáo khi không có lỗi nào, và trong trường hợp này, hành vi tự nhiên của phpMussel sẽ gây cản trở hoạt động bình thường của các CMS đó. Nếu tình huống như vậy xảy ra với bạn, việc bật tùy chọn này sẽ hướng dẫn phpMussel không cố gắng bắt đầu quét các phần tử trống, bỏ qua chúng khi tìm thấy và không trả về thông báo lỗi liên quan, do đó cho phép yêu cầu trang tiếp tục. False = TẮT; True = BẬT.

##### “theme” `[string]`
- Chủ đề sẽ được sử dụng cho các sự kiện chặn.

```
theme
├─default ("Mặc định")
├─bluemetal ("Blue Metal")
├─fullmoon ("Full Moon")
├─moss ("Moss")
├─primer ("Primer")
├─primerdark ("Primer Dark")
├─rbi ("Red-Blue Inverted")
├─slate ("Slate")
└─…Khác
```

##### “theme_mode” `[string]`
- Chế độ cho chủ đề sẽ được sử dụng cho các sự kiện chặn.

```
theme_mode
├─normal ("Bình thường")
└─inverted ("Nghịch đảo")
```

##### “magnification” `[float]`
- Phóng to phông chữ. Mặc định = 1.

##### “custom_header” `[string]`
- Được chèn dưới dạng HTML ở đầu tất cả các trang “Tải lên bị từ chối”. Điều này có thể hữu ích nếu bạn muốn bao gồm biểu trưng trang web, tiêu đề tùy chỉnh, tập lệnh hoặc nội dung tương tự trên tất cả các trang như vậy.

##### “custom_footer” `[string]`
- Được chèn dưới dạng HTML ở cuối tất cả các trang “Tải lên bị từ chối”. Điều này có thể hữu ích nếu bạn muốn bao gồm thông báo pháp lý, liên kết liên hệ, thông tin doanh nghiệp hoặc nội dung tương tự trên tất cả các trang như vậy.

#### “phpmailer” (Thể loại)
Cấu hình cho PHPMailer (được sử dụng để xác thực hai yếu tố và thông báo qua email).

##### “event_log” `[string]`
- Tập tin để ghi nhật ký tất cả sự kiện liên quan đến PHPMailer. Chỉ định tên tập tin, hoặc để trống để vô hiệu hóa.

Lời khuyên hữu ích: Bạn có thể đính kèm thông tin ngày/giờ vào tên tập tin nhật ký bằng cách sử dụng dấu giữ chỗ định dạng thời gian. Các dấu giữ chỗ định dạng thời gian có sẵn được hiển thị tại <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### “enable_two_factor” `[bool]`
- Chỉ thị này xác định có nên sử dụng 2FA cho tài khoản front-end hay không.

##### “enable_notifications” `[string]`
- Nếu bạn muốn được thông báo qua email khi tải lên bị chặn, hãy chỉ định địa chỉ email người nhận tại đây.

##### “skip_auth_process” `[bool]`
- Đặt chỉ thị này thành `true` sẽ hướng dẫn PHPMailer bỏ qua quy trình xác thực thông thường diễn ra khi gửi email qua SMTP. Nên tránh điều này, vì bỏ qua quy trình có thể làm lộ email gửi đi trước các cuộc tấn công MITM, nhưng nó có thể cần thiết nếu quy trình này ngăn PHPMailer kết nối với máy chủ SMTP.

##### “host” `[string]`
- Máy chủ SMTP để sử dụng cho email gửi đi.

##### “port” `[int]`
- Số cổng để sử dụng cho email gửi đi. Mặc định = 587.

##### “smtp_secure” `[string]`
- Giao thức sử dụng khi gửi email qua SMTP (TLS hoặc SSL).

```
smtp_secure
├─default ("-")
├─tls ("TLS")
└─ssl ("SSL")
```

##### “smtp_auth” `[bool]`
- Chỉ thị này xác định có nên xác thực các phiên SMTP hay không (thường nên để nguyên).

##### “username” `[string]`
- Tên người dùng để sử dụng khi gửi email qua SMTP.

##### “password” `[string]`
- Mật khẩu để sử dụng khi gửi email qua SMTP.

##### “set_from_address” `[string]`
- Địa chỉ người gửi cần đặt khi gửi email qua SMTP.

##### “set_from_name” `[string]`
- Tên người gửi cần đặt khi gửi email qua SMTP.

##### “add_reply_to_address” `[string]`
- Địa chỉ trả lời cần thêm khi gửi email qua SMTP.

##### “add_reply_to_name” `[string]`
- Tên trả lời cần thêm khi gửi email qua SMTP.

---


### 6. <a name="SECTION6"></a>ĐỊNH DẠNG CỦA CHỮ KÝ

9 byte đầu tiên `[x0-x8]` của một tập tin chữ ký phpMussel là `phpMussel`, và hoạt động như một “số ma thuật” (magic number) để nhận dạng chúng là tập tin chữ ký (điều này giúp ngăn phpMussel vô tình cố gắng sử dụng các tập tin không phải là tập tin chữ ký). Byte tiếp theo `[x9]` xác định loại tập tin chữ ký, mà phpMussel phải biết để có thể giải thích đúng các tập tin chữ ký. Các loại tập tin chữ ký sau được nhận dạng:

Loại | Byte | Mô tả
---|---|---
`General_Command_Detections` | `0?` | Dành cho các tập tin chữ ký CSV (giá trị phân tách bằng dấu phẩy). Các giá trị (chữ ký) là các chuỗi được mã hóa thập lục phân để tìm kiếm trong các tập tin. Chữ ký ở đây không có tên hoặc chi tiết nào khác (chỉ có các chuỗi để phát hiện).
`Filename` | `1?` | Dành cho chữ ký tên tập tin.
`Hash` | `2?` | Dành cho chữ ký băm.
`Standard` | `3?` | Dành cho các tập tin chữ ký làm việc trực tiếp với nội dung tập tin.
`Standard_RegEx` | `4?` | Dành cho các tập tin chữ ký làm việc trực tiếp với nội dung tập tin. Chữ ký có thể chứa biểu thức chính quy.
`Normalised` | `5?` | Dành cho các tập tin chữ ký làm việc với nội dung tập tin đã chuẩn hóa ANSI.
`Normalised_RegEx` | `6?` | Dành cho các tập tin chữ ký làm việc với nội dung tập tin đã chuẩn hóa ANSI. Chữ ký có thể chứa biểu thức chính quy.
`HTML` | `7?` | Dành cho các tập tin chữ ký làm việc với nội dung tập tin đã chuẩn hóa HTML.
`HTML_RegEx` | `8?` | Dành cho các tập tin chữ ký làm việc với nội dung tập tin đã chuẩn hóa HTML. Chữ ký có thể chứa biểu thức chính quy.
`PE_Extended` | `9?` | Dành cho các tập tin chữ ký làm việc với siêu dữ liệu PE (nhưng không phải siêu dữ liệu phần PE).
`PE_Sectional` | `A?` | Dành cho các tập tin chữ ký làm việc với siêu dữ liệu phần PE.
`Complex_Extended` | `B?` | Dành cho các tập tin chữ ký làm việc với các quy tắc khác nhau dựa trên siêu dữ liệu mở rộng do phpMussel tạo ra.
`URL_Scanner` | `C?` | Dành cho các tập tin chữ ký làm việc với URL.

Byte tiếp theo `[x10]` là một dòng mới `[0A]`, và kết thúc phần đầu của tập tin chữ ký phpMussel.

Mỗi dòng không rỗng sau đó là một chữ ký hoặc quy tắc. Mỗi chữ ký hoặc quy tắc chiếm một dòng. Các định dạng chữ ký được hỗ trợ được mô tả dưới đây.

#### *CHỮ KÝ CHO TÊN TẬP TIN*
Tất cả các chữ ký cho tên tập tin tuân theo định dạng sau:

`NAME:FNRX`

NAME là tên của chữ ký và FNRX là mẫu biểu thức chính quy để kiểm tra tên tập tin (không mã hóa).

#### *CHỮ KÝ BĂM*
Tất cả các chữ ký băm tuân theo định dạng sau:

`HASH:FILESIZE:NAME`

HASH là mã băm (thường là MD5, SHA1 hoặc SHA256) của toàn bộ tập tin, FILESIZE là tổng kích thước tập tin và NAME là tên của chữ ký.

#### *CHỮ KÝ PHẦN PE*
Tất cả các chữ ký phần PE tuân theo định dạng sau:

`SIZE:HASH:NAME`

HASH là mã băm MD5 của một phần của tập tin PE, SIZE là tổng kích thước của phần đó và NAME là tên của chữ ký.

#### *CHỮ KÝ KÉO DÀI PE*
Tất cả các chữ ký PE mở rộng tuân theo định dạng sau:

`$VAR:HASH:SIZE:NAME`

$VAR là tên của biến PE cần kiểm tra, HASH là mã băm MD5 của biến đó, SIZE là tổng kích thước của biến và NAME là tên của chữ ký.

#### *CHỮ KÝ KÉO DÀI PHỨC TẠP*
Chữ ký mở rộng phức tạp khá khác so với các loại chữ ký khác mà phpMussel hỗ trợ, ở chỗ những gì chúng kiểm tra được quy định bởi chính chữ ký và chúng có thể kiểm tra nhiều tiêu chí. Các tiêu chí được phân tách bằng “;”, và loại kiểm tra và dữ liệu kiểm tra cho từng tiêu chí được phân tách bằng “:”, do đó định dạng của các chữ ký này trông giống như sau:

`$biến1:SOMEDATA;$biến2:SOMEDATA;TênChữKý`

Các “loại kiểm tra” khả dụng phụ thuộc vào các biến được cung cấp cho máy quét tại thời điểm các chữ ký này được xử lý.

#### *MỌI THỨ KHÁC*
Tất cả các chữ ký khác tuân theo định dạng sau:

`NAME:HEX:FROM:TO`

`NAME` là tên của chữ ký và `HEX` là một đoạn mã thập lục phân của dữ liệu mà chữ ký dự kiến sẽ xuất hiện. `FROM` và `TO` là các tham số tùy chọn, cho biết vị trí bắt đầu và kết thúc trong nguồn dữ liệu để kiểm tra. Khi bị lược bỏ (hoặc khi là `*`), không có giới hạn nào được áp dụng và chữ ký sẽ được kiểm tra trên toàn bộ dữ liệu nguồn. Đối với các chữ ký không chứa biểu thức chính quy, `HEX` có thể được chia tùy chọn thành nhiều phần bằng cách sử dụng ký tự `>` làm dấu phân cách. Trong trường hợp này, mỗi phần phải được tìm thấy lần lượt theo đúng thứ tự đó.

Độ lệch được đếm bằng byte của dữ liệu mà tập tin chữ ký làm việc (theo các loại được liệt kê ở trên, dù đó là nội dung tập tin, nội dung tập tin đã chuẩn hóa ANSI, hay nội dung tập tin đã chuẩn hóa HTML). Các giá trị sau được chấp nhận cho FROM và TO:

Giá trị | Hợp lệ cho | Mô tả
---|---|---
`*` | FROM, TO | Không giới hạn.
`N` (số nguyên) | FROM | Bỏ qua N byte đầu tiên.
`N` (số nguyên) | TO | Chỉ kiểm tra N byte, bắt đầu từ nơi FROM đặt điểm bắt đầu (vì vậy TO là số byte cần kiểm tra sau FROM, không phải vị trí được đếm từ đầu dữ liệu).
`A` | FROM | Chữ ký phải khớp ngay đầu dữ liệu.
`Z` | TO | Chữ ký phải khớp ngay cuối dữ liệu (`A` và `Z` có thể được kết hợp).
`SEn` | FROM | Chỉ kiểm tra phần có số n (đếm từ 0) của tập tin, bỏ qua TO.
`Sn` | FROM | Bắt đầu từ đầu phần có số n (đếm từ 0).
`Sn+N` | FROM | Bắt đầu N byte sau đầu phần có số n.
`SL` | FROM | Bắt đầu từ đầu phần cuối cùng.
`SL+N` | FROM | Bắt đầu N byte sau đầu phần cuối cùng.

Ghi chú:

- Các phần chỉ tồn tại đối với tập tin Portable Executable (PE). Khi tập tin không có phần mà chữ ký đề cập đến, chữ ký được kiểm tra trên toàn bộ dữ liệu.
- Khi một giá trị `+N` được theo sau bởi thứ gì đó không phải là số (ví dụ, `SL+0,4000`, nơi các máy quét khác sẽ dùng số thứ hai làm “độ dịch chuyển tối đa”), chỉ số đầu tiên được sử dụng, và phần còn lại bị bỏ qua (chữ ký được kiểm tra từ vị trí bắt đầu đó trở đi, không có độ dịch chuyển tối đa).
- Các giá trị phần đề cập đến tập tin như nó có trên đĩa, vì vậy chúng chủ yếu có ý nghĩa trong các tập tin chữ ký làm việc trực tiếp với nội dung tập tin.
- Bất kỳ giá trị nào khác không đọc được như một số được coi là 0.
- Đối với các chữ ký chứa biểu thức chính quy, `A` và `Z` được áp dụng như neo đầu dữ liệu (`\A`) và cuối dữ liệu (`$`).

#### *BIỂU THỨC CHÍNH QUY*
Mọi cách mà biểu thức chính quy được hiểu và xử lý đúng bởi PHP cũng nên được hiểu và xử lý đúng bởi phpMussel và các chữ ký của nó. Tuy nhiên, tôi muốn khuyên bạn hết sức thận trọng khi viết chữ ký biểu thức chính quy mới, bởi vì nếu bạn không hoàn toàn chắc chắn mình đang làm gì, kết quả có thể rất bất thường hoặc bất ngờ. Hãy xem mã nguồn nếu bạn không hoàn toàn chắc chắn về cách chúng phân tích cú pháp. Ngoài ra, hãy nhớ rằng mọi thứ (ngoại trừ tên tập tin, cú pháp, siêu dữ liệu tập tin lưu trữ và mẫu MD5) phải được mã hóa thập lục phân!

Vì các mẫu được mã hóa thập lục phân, các chuỗi dài “bất kỳ byte nào” được viết dưới dạng các cặp ký tự bất kỳ, ví dụ, `(?:..){11060,}` cho “ít nhất 11060 byte”. PCRE (công cụ biểu thức chính quy mà PHP sử dụng) biên dịch từng lần lặp của một nhóm riêng biệt và có giới hạn kích thước biên dịch của một mẫu, vì vậy một mẫu lặp lại một nhóm hàng nghìn lần có thể không biên dịch được (“regular expression is too large”). Một chữ ký không biên dịch được sẽ không bao giờ khớp với bất cứ thứ gì, và PHP sẽ không cho bạn biết.

Để tránh điều này, phpMussel tự động viết lại các lần lặp như vậy khi tải các chữ ký biểu thức chính quy cho nội dung tập tin, dữ liệu đã chuẩn hóa và dữ liệu đã chuẩn hóa HTML. Các lần lặp có dạng chính xác `(?:..){N}`, `(?:..){N,}` hoặc `(?:..){N,M}` được viết lại thành các dạng tương đương biên dịch ra kích thước nhỏ hơn nhiều (ví dụ, `(?:..){11060,}` trở thành `.{22120}(?:..)*`, và `(?:..){400,500}` trở thành `.{800}(?:..){0,100}`), bất cứ khi nào N là 256 hoặc lớn hơn. Một số giới hạn được áp dụng:

- Chỉ các lần lặp của chính xác `(?:..)` được viết lại, và chỉ khi 2N không vượt quá 65535 (nếu không, mẫu được giữ nguyên, và có thể vẫn không biên dịch được).
- Chỉ phần bắt buộc của một lần lặp (N) được làm nhỏ hơn. Phần tùy chọn của một phạm vi (M trừ N) thì không, vì vậy một phạm vi cho phép vài nghìn byte tùy chọn vẫn có thể không biên dịch được.
- Chữ ký tên tập tin, và bất kỳ biểu thức chính quy nào khác, không được viết lại.
- Khi viết chữ ký mới, hãy dùng `.{2N}` (thay vì `(?:..){N}`) để khớp một chuỗi N byte, và `(?:..)*` cho một chuỗi có độ dài bất kỳ.
- Hành vi này mới chỉ được thử nghiệm trên PHP 7.3 trở lên (PHP 7.2 sử dụng phiên bản PCRE cũ hơn).

---


### 7. <a name="SECTION7"></a>NHỮNG VẤN ĐỀ TƯƠNG THÍCH

#### KHẢ NĂNG TƯƠNG THÍCH VỚI PHẦN MỀM CHỐNG VI-RÚT

Các vấn đề tương thích giữa phpMussel và một số nhà cung cấp phần mềm chống vi-rút đôi khi đã được biết đến trong quá khứ. Khi có thể, tôi sẽ kiểm tra phiên bản mới nhất hiện có của mã nguồn phpMussel trên VirusTotal, và nếu phát hiện vấn đề gì, tôi sẽ ghi chú lại tại đây.

Khi tôi kiểm tra gần đây nhất (2026.12.26), không có vấn đề nào được báo cáo.

Tôi không kiểm tra các tập tin chữ ký, tài liệu hoặc nội dung ngoại vi khác. Các tập tin chữ ký luôn gây ra một số dương tính giả khi các giải pháp chống vi-rút khác phát hiện ra chúng. Do đó, nếu bạn có kế hoạch cài đặt phpMussel trên một máy đã có giải pháp chống vi-rút khác, tôi rất khuyên bạn nên đặt các tập tin chữ ký của phpMussel vào danh sách trắng của mình.

*Xem thêm: [Biểu đồ tương thích](https://maikuolan.github.io/Compatibility-Charts/).*

---


### 8. <a name="SECTION8"></a>NHỮNG CÂU HỎI THƯỜNG GẶP (FAQ)

- [Tần suất cập nhật chữ ký là bao nhiêu?](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [Tôi đã gặp một vấn đề trong khi sử dụng phpMussel và tôi không biết phải làm gì về nó! Hãy giúp tôi!](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [Tôi muốn sử dụng phpMussel v3 với phiên bản PHP cũ hơn 7.2.0; bạn có thể giúp không?](#user-content-MINIMUM_PHP_VERSION_V3)
- [Tôi có thể sử dụng một cài đặt phpMussel để bảo vệ nhiều tên miền?](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [Tôi không muốn mất thời gian cài đặt nó và đảm bảo rằng nó hoạt động với trang web của tôi; tôi có thể trả tiền cho bạn để làm việc đó cho tôi không?](#user-content-PAY_YOU_TO_DO_IT)
- [Tôi có thể thuê bạn hay bất kỳ nhà phát triển nào của dự án này cho công việc riêng tư?](#user-content-HIRE_FOR_PRIVATE_WORK)
- [Tôi cần sửa đổi chuyên biệt, tùy chỉnh, v.v.; bạn có thể giúp không?](#user-content-SPECIALIST_MODIFICATIONS)
- [Tôi là nhà phát triển, nhà thiết kế trang web hoặc lập trình viên. Tôi có thể nhận hoặc cung cấp công việc liên quan đến dự án này không?](#user-content-ACCEPT_OR_OFFER_WORK)
- [Tôi muốn đóng góp cho dự án; tôi có thể làm điều này không?](#user-content-WANT_TO_CONTRIBUTE)
- [Làm thế nào để truy cập chi tiết cụ thể về các tập tin khi chúng được quét?](#user-content-SCAN_DEBUGGING)
- [Danh sách đen – Danh sách trắng – Danh sách xám – Chúng là gì, và làm cách nào để sử dụng chúng?](#user-content-BLACK_WHITE_GREY)
- [“PDO DSN” là gì? Làm cách nào tôi có thể sử dụng PDO với phpMussel?](#user-content-HOW_TO_USE_PDO)
- [Chức năng tải lên của tôi không đồng bộ (ví dụ, sử dụng ajax, ajaj, json, v.v.). Tôi không thấy thông báo hoặc cảnh báo đặc biệt nào khi tải lên bị chặn. Chuyện gì đang xảy ra vậy?](#user-content-AJAX_AJAJ_JSON)
- [phpMussel có thể phát hiện EICAR không?](#user-content-DETECT_EICAR)
- [phpMussel tự bảo vệ như thế nào khi quét tập tin lưu trữ và tập tin nén?](#user-content-ARCHIVE_SAFEGUARDS)
- [phpMussel quét những gì bên trong tài liệu PDF và tài liệu Microsoft Office?](#user-content-PDF_OLE_SCANNING)

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>Tần suất cập nhật chữ ký là bao nhiêu?

Tần suất cập nhật thay đổi tùy thuộc vào các tập tin chữ ký đang được xét. Nói chung, tất cả những người bảo trì của tất cả các tập tin chữ ký cố gắng đảm bảo rằng chữ ký của họ được cập nhật thường xuyên nhất có thể, nhưng vì tất cả chúng ta đều có cam kết khác trong cuộc sống bên ngoài dự án, và vì không ai trong chúng ta được trả tiền cho các nỗ lực dự án của mình, không thể đảm bảo một lịch trình cập nhật chính xác. Nói chung, chữ ký được cập nhật bất cứ khi nào có đủ thời gian để cập nhật chúng. Sự trợ giúp luôn được đánh giá cao nếu bạn sẵn sàng cung cấp.

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>Tôi đã gặp một vấn đề trong khi sử dụng phpMussel và tôi không biết phải làm gì về nó! Hãy giúp tôi!

- Bạn đang sử dụng phiên bản mới nhất của phần mềm? Bạn đang sử dụng phiên bản mới nhất của các tập tin chữ ký? Nếu câu trả lời cho một trong hai câu hỏi này là không, trước tiên hãy cố gắng cập nhật mọi thứ, và kiểm tra xem vấn đề có còn không. Nếu vấn đề vẫn còn, hãy tiếp tục đọc.
- Bạn đã kiểm tra tất cả tài liệu chưa? Nếu chưa, xin hãy làm như vậy. Nếu vấn đề không thể giải quyết bằng tài liệu, hãy tiếp tục đọc.
- Bạn đã kiểm tra **[trang issues](https://github.com/phpMussel/phpMussel/issues)** chưa, để xem vấn đề đã được đề cập trước đó hay chưa? Nếu đã được đề cập trước đó, hãy kiểm tra xem có đề xuất, ý tưởng hoặc giải pháp nào được đưa ra không, và làm theo nếu cần để cố gắng giải quyết vấn đề.
- Nếu vấn đề vẫn còn, vui lòng tìm sự giúp đỡ bằng cách tạo một issue mới trên trang issues.

#### <a name="MINIMUM_PHP_VERSION_V3"></a>Tôi muốn sử dụng phpMussel v3 với phiên bản PHP cũ hơn 7.2.0; bạn có thể giúp không?

Không. PHP≥7.2 là yêu cầu tối thiểu đối với phpMussel v3.

*Xem thêm: [Biểu đồ tương thích](https://maikuolan.github.io/Compatibility-Charts/).*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>Tôi có thể sử dụng một cài đặt phpMussel để bảo vệ nhiều tên miền?

Có.

#### <a name="PAY_YOU_TO_DO_IT"></a>Tôi không muốn mất thời gian cài đặt nó và đảm bảo rằng nó hoạt động với trang web của tôi; tôi có thể trả tiền cho bạn để làm việc đó cho tôi không?

Có lẽ. Điều này được xem xét theo từng trường hợp cụ thể. Hãy cho chúng tôi biết bạn cần gì, bạn đề nghị gì, và chúng tôi sẽ cho bạn biết liệu chúng tôi có thể giúp hay không.

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>Tôi có thể thuê bạn hay bất kỳ nhà phát triển nào của dự án này cho công việc riêng tư?

*Xem ở trên.*

#### <a name="SPECIALIST_MODIFICATIONS"></a>Tôi cần sửa đổi chuyên biệt, tùy chỉnh, v.v.; bạn có thể giúp không?

*Xem ở trên.*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>Tôi là nhà phát triển, nhà thiết kế trang web hoặc lập trình viên. Tôi có thể nhận hoặc cung cấp công việc liên quan đến dự án này không?

Có. Giấy phép của chúng tôi không cấm điều này.

#### <a name="WANT_TO_CONTRIBUTE"></a>Tôi muốn đóng góp cho dự án; tôi có thể làm điều này không?

Có. Đóng góp cho dự án rất được hoan nghênh. Vui lòng xem “CONTRIBUTING.md” để biết thêm thông tin.

#### <a name="SCAN_DEBUGGING"></a>Làm thế nào để truy cập chi tiết cụ thể về các tập tin khi chúng được quét?

Bạn có thể truy cập chi tiết cụ thể về các tập tin khi chúng được quét bằng cách gán một mảng để sử dụng cho mục đích này trước khi yêu cầu phpMussel quét chúng.

Trong ví dụ dưới đây, `$Foo` được gán cho mục đích này. Sau khi quét `/đường/dẫn/tập/tin/...`, thông tin chi tiết về các tập tin chứa trong `/đường/dẫn/tập/tin/...` sẽ được chứa trong `$Foo`.

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);

$Scanner->setScanDebugArray($Foo);

$Results = $Scanner->scan('/đường/dẫn/tập/tin/...');

var_dump($Foo);
```

Mảng này là đa chiều. Các phần tử đại diện cho các tập tin được quét và các phần tử con đại diện cho chi tiết về các tập tin này. Các phần tử con này như sau:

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

*† - Không được cung cấp cho kết quả được lưu trong bộ nhớ đệm (chỉ cung cấp cho kết quả quét mới).*

*‡ - Chỉ được cung cấp khi quét tập tin PE.*

Nếu bạn muốn, bạn có thể hủy mảng này bằng cách sử dụng:

```PHP
$Scanner->destroyScanDebugArray($Foo);
```

#### <a name="BLACK_WHITE_GREY"></a>Danh sách đen – Danh sách trắng – Danh sách xám – Chúng là gì, và làm cách nào để sử dụng chúng?

Các thuật ngữ này mang ý nghĩa khác nhau trong các ngữ cảnh khác nhau. Trong phpMussel, có ba ngữ cảnh mà các thuật ngữ này được sử dụng: phản hồi kích thước tập tin, phản hồi loại tập tin, và danh sách xám chữ ký.

Để đạt được kết quả mong muốn với chi phí xử lý tối thiểu, có một số điều đơn giản mà phpMussel có thể kiểm tra trước khi thực sự quét các tập tin, chẳng hạn như kích thước, tên và phần mở rộng của tập tin. Ví dụ, nếu một tập tin quá lớn, hoặc nếu phần mở rộng của tập tin cho biết loại tập tin mà chúng tôi không muốn cho phép trên các trang web của mình, chúng tôi có thể gắn cờ tập tin ngay lập tức mà không cần quét nó.

Phản hồi kích thước tập tin là cách phpMussel phản hồi khi tập tin vượt quá giới hạn được chỉ định. Mặc dù không có danh sách thực tế, một tập tin có thể được xem là có hiệu lực nằm trong danh sách đen, danh sách trắng hoặc danh sách xám, dựa trên kích thước của tập tin. Có hai chỉ thị cấu hình khác nhau để chỉ định giới hạn và phản hồi mong muốn tương ứng.

Phản hồi loại tập tin là cách phpMussel phản hồi với phần mở rộng của tập tin. Có ba chỉ thị cấu hình khác nhau để chỉ định các phần mở rộng nào thuộc danh sách đen, danh sách trắng hoặc danh sách xám. Một tập tin có thể được xem xét tương ứng với danh sách đen, danh sách trắng hoặc danh sách xám nếu phần mở rộng của nó khớp với bất kỳ phần mở rộng được chỉ định tương ứng.

Trong hai ngữ cảnh này, nằm trong danh sách trắng có nghĩa là không được quét hoặc gắn cờ; nằm trong danh sách đen có nghĩa là nó phải được gắn cờ (và do đó không cần quét); và nằm trong danh sách xám có nghĩa là cần phân tích thêm để xác định xem chúng ta có nên gắn cờ nó hay không (và do đó, nó nên được quét).

Danh sách xám chữ ký là một danh sách các chữ ký về cơ bản sẽ được bỏ qua (điều này đã được đề cập trước đó trong tài liệu). Khi một chữ ký trong danh sách xám được kích hoạt, phpMussel tiếp tục xử lý các chữ ký của nó và không thực hiện hành động cụ thể nào liên quan đến chữ ký trong danh sách xám. Không có danh sách đen chữ ký, bởi vì hành vi ngụ ý là hành vi bình thường đối với chữ ký được kích hoạt, và không có danh sách trắng chữ ký, bởi vì hành vi ngụ ý sẽ không thực sự có ý nghĩa khi xem xét cách phpMussel hoạt động bình thường và những gì nó đã có thể làm.

Danh sách xám chữ ký rất hữu ích nếu bạn cần giải quyết các vấn đề gây ra bởi một chữ ký cụ thể mà không cần vô hiệu hóa hoặc gỡ cài đặt toàn bộ tập tin chữ ký.

#### <a name="HOW_TO_USE_PDO"></a>“PDO DSN” là gì? Làm cách nào tôi có thể sử dụng PDO với phpMussel?

“PDO” là từ viết tắt của “[PHP Data Objects](https://www.php.net/manual/en/intro.pdo.php)” (đối tượng dữ liệu PHP). Nó cung cấp một giao diện cho PHP để kết nối với một số hệ thống cơ sở dữ liệu thường được sử dụng bởi các ứng dụng PHP khác nhau.

“DSN” là từ viết tắt của “[data source name](https://en.wikipedia.org/wiki/Data_source_name)” (tên nguồn dữ liệu). “PDO DSN” cho PDO biết cách kết nối với cơ sở dữ liệu.

phpMussel cung cấp tùy chọn sử dụng PDO cho bộ nhớ cache. Để tính năng này hoạt động đúng, bạn cần cấu hình phpMussel cho phù hợp, do đó cho phép PDO, tạo một cơ sở dữ liệu mới cho phpMussel sử dụng (nếu bạn chưa có cơ sở dữ liệu cho phpMussel sử dụng), và tạo một bảng mới trong cơ sở dữ liệu của bạn theo cấu trúc được mô tả dưới đây.

Khi kết nối cơ sở dữ liệu thành công nhưng bảng cần thiết không tồn tại, nó sẽ cố gắng tự động tạo bảng đó. Tuy nhiên, hành vi này chưa được thử nghiệm rộng rãi và không thể đảm bảo thành công.

Tất nhiên, điều này chỉ áp dụng nếu bạn thực sự muốn phpMussel sử dụng PDO. Nếu bạn hài lòng để phpMussel sử dụng bộ nhớ cache dạng tệp phẳng (theo cấu hình mặc định) hoặc bất kỳ tùy chọn bộ nhớ cache nào khác được cung cấp, bạn không cần lo lắng về việc thiết lập cơ sở dữ liệu, bảng, v.v.

Cấu trúc được mô tả dưới đây sử dụng “phpmussel” làm tên cơ sở dữ liệu, nhưng bạn có thể sử dụng bất kỳ tên nào bạn muốn cho cơ sở dữ liệu của mình, miễn là tên đó được sao chép trong cấu hình DSN của bạn.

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

Chỉ thị cấu hình `pdo_dsn` của phpMussel nên được cấu hình như mô tả bên dưới.

```
Tùy thuộc vào trình điều khiển cơ sở dữ liệu nào được sử dụng...
├─4d (Cảnh báo: Thử nghiệm, chưa được kiểm tra, không được khuyến khích!)
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └Máy chủ để kết nối với để tìm cơ sở dữ liệu.
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └Tên của cơ sở dữ liệu để sử dụng.
│                │              │
│                │              └Số cổng để kết nối với máy chủ.
│                │
│                └Máy chủ để kết nối với để tìm cơ sở dữ liệu.
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └Tên của cơ sở dữ liệu để sử dụng.
│    │          │
│    │          └Máy chủ để kết nối với để tìm cơ sở dữ liệu.
│    │
│    └Những giá trị khả thi: "mssql", "sybase", "dblib".
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├Có thể là một đường dẫn đến một tập tin cơ sở dữ liệu
│                    │cục bộ.
│                    │
│                    ├Có thể kết nối với một máy chủ và số cổng.
│                    │
│                    └Bạn nên tham khảo tài liệu Firebird nếu bạn muốn sử dụng
│                     trình điều khiển này.
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └Các cơ sở dữ liệu được phân loại để kết nối với.
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └Các cơ sở dữ liệu được phân loại để kết nối với.
├─mysql (Được khuyến nghị nhất!)
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └Số cổng để kết nối với máy chủ.
│                 │            │
│                 │            └Máy chủ để kết nối với để tìm cơ sở dữ liệu.
│                 │
│                 └Tên của cơ sở dữ liệu để sử dụng.
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├Có thể tham chiếu đến cơ sở dữ liệu danh mục cụ thể.
│               │
│               ├Có thể kết nối với một máy chủ và số cổng.
│               │
│               └Bạn nên tham khảo tài liệu Oracle nếu bạn muốn sử dụng
│                trình điều khiển này.
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├Có thể tham khảo cơ sở dữ liệu danh mục cụ thể.
│         │
│         ├Có thể kết nối với một máy chủ và số cổng.
│         │
│         └Bạn nên tham khảo tài liệu ODBC/DB2 nếu bạn muốn sử dụng
│          trình điều khiển này.
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └Tên của cơ sở dữ liệu để sử dụng.
│               │              │
│               │              └Số cổng để kết nối với máy chủ.
│               │
│               └Máy chủ để kết nối với để tìm cơ sở dữ liệu.
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └Đường dẫn đến tập tin cơ sở dữ liệu cục bộ để sử dụng.
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └Tên của cơ sở dữ liệu để sử dụng.
                   │         │
                   │         └Số cổng để kết nối với máy chủ.
                   │
                   └Máy chủ để kết nối với để tìm cơ sở dữ liệu.
```

Nếu bạn không chắc nên dùng gì cho một phần cụ thể trong DSN của mình, trước tiên hãy thử giữ nguyên không thay đổi gì và xem nó có hoạt động không.

Lưu ý rằng `pdo_username` và `pdo_password` phải giống với tên người dùng và mật khẩu bạn đã chọn cho cơ sở dữ liệu của mình.

#### <a name="AJAX_AJAJ_JSON"></a>Chức năng tải lên của tôi không đồng bộ (ví dụ, sử dụng ajax, ajaj, json, v.v.). Tôi không thấy thông báo hoặc cảnh báo đặc biệt nào khi tải lên bị chặn. Chuyện gì đang xảy ra vậy?

Điều này là bình thường. Trang “Tải lên bị từ chối” tiêu chuẩn của phpMussel được phục vụ dưới dạng HTML, đủ cho các yêu cầu đồng bộ điển hình, nhưng có lẽ sẽ không đủ nếu chức năng tải lên của bạn mong đợi điều gì khác. Nếu chức năng tải lên của bạn không đồng bộ, hoặc mong đợi trạng thái tải lên được cung cấp không đồng bộ, có một số điều bạn có thể thử để phpMussel đáp ứng nhu cầu của chức năng tải lên.

1. Tạo một mẫu đầu ra tùy chỉnh để phục vụ một cái gì đó khác với HTML.
2. Tạo một plugin tùy chỉnh để bỏ qua hoàn toàn trang “Tải lên bị từ chối” tiêu chuẩn và khiến trình xử lý tải lên làm việc khác khi tải lên bị chặn (trình xử lý tải lên cung cấp một số hook plugin có thể hữu ích cho việc này).
3. Vô hiệu hóa hoàn toàn trình xử lý tải lên và thay vào đó chỉ gọi API phpMussel từ bên trong chức năng tải lên của bạn.

#### <a name="DETECT_EICAR"></a>phpMussel có thể phát hiện EICAR không?

Có. Chữ ký để phát hiện EICAR được bao gồm trong “tập tin chữ ký biểu thức chính quy chuẩn của phpMussel” (`phpmussel_regex.db`). Miễn là tập tin chữ ký đó được cài đặt và kích hoạt, phpMussel sẽ có thể phát hiện EICAR. Vì cơ sở dữ liệu ClamAV cũng bao gồm nhiều chữ ký đặc biệt để phát hiện EICAR, ClamAV có thể dễ dàng phát hiện EICAR, nhưng vì phpMussel chỉ sử dụng một tập hợp con nhỏ hơn trong tổng số chữ ký do ClamAV cung cấp, bản thân chúng có thể không đủ để phpMussel phát hiện EICAR. Khả năng phát hiện EICAR cũng có thể phụ thuộc vào cấu hình chính xác của bạn.

#### <a name="ARCHIVE_SAFEGUARDS"></a>phpMussel tự bảo vệ như thế nào khi quét tập tin lưu trữ và tập tin nén?

Tập tin lưu trữ và tập tin nén có thể được dùng để che giấu nội dung độc hại, và cũng có thể được dùng để tấn công chính máy quét (ví dụ, bằng một tập tin rất nhỏ phình ra thành một lượng dữ liệu khổng lồ, bằng các tập tin lưu trữ lồng trong tập tin lưu trữ đến độ sâu quá mức, hoặc bằng một tập tin lưu trữ chứa bản sao của chính nó). phpMussel áp dụng một số biện pháp bảo vệ chống lại điều này:

- **Độ sâu đệ quy:** Tập tin lưu trữ nằm trong tập tin lưu trữ chỉ được quét đến độ sâu được chỉ định bởi `max_recursion` (mặc định là 3). Bất cứ thứ gì lồng sâu hơn được phát hiện là “Recursion depth limit exceeded”.
- **Quine:** Trong ngữ cảnh tập tin lưu trữ, “quine” là một tập tin lưu trữ hoặc tập tin nén chứa bản sao chính xác của chính nó (hoặc của bất kỳ tập tin lưu trữ nào chứa nó), điều này sẽ khiến một máy quét giải nén các tập tin lưu trữ một cách đệ quy chạy cho đến khi cạn kiệt tài nguyên. Những thứ này được phát hiện là “Quine”, và không được giải nén thêm.
- **Giới hạn kích thước:** Các chỉ thị `max_decompressed_entry_size` và `max_decompressed_total_size` giới hạn mức độ lớn mà nội dung đã giải nén có thể đạt tới. Nội dung vượt quá giới hạn bị cắt (những gì trong giới hạn vẫn được quét), và lần quét được đánh dấu là một phần (xem [API của máy quét](#user-content-SECTION3)). Các giới hạn được giảm tự động khi PHP có ít bộ nhớ khả dụng.
- **Số lượng tập tin:** Chỉ thị `max_files_in_archives` giới hạn số lượng tập tin sẽ được quét từ bên trong một tập tin lưu trữ (mặc định là không giới hạn).
- **Lớp và thời gian:** Dữ liệu nén bên trong dữ liệu nén (ví dụ, một tập tin GZ chứa một tập tin BZ chứa...) được giải nén đến tối đa 16 lớp, và việc giải nén tập tin nén phải tuân theo ngân sách thời gian (một phần ba `max_execution_time` của PHP khi PHP giới hạn thời gian thực thi, nếu không thì 30 giây).
- **Mã hóa:** Vì nội dung của tập tin lưu trữ được mã hóa (và của các vùng chứa được mã hóa khác, như tài liệu PDF và tài liệu Microsoft Office được bảo vệ bằng mật khẩu) không thể được quét, chỉ thị `block_encrypted_archives` có thể được dùng để chặn chúng.

Hầu hết các định dạng được giải nén bởi mã riêng của phpMussel, nhưng một số phụ thuộc vào phần mở rộng của PHP (ZIP phụ thuộc `zip`, RAR phụ thuộc `rar`, LZF phụ thuộc `lzf` và BZ phụ thuộc `bz2`; một số định dạng dùng `zlib` cho nội dung nén deflate). Khi thiếu phần mở rộng, bất cứ thứ gì phụ thuộc vào nó không thể được giải nén.

#### <a name="PDF_OLE_SCANNING"></a>phpMussel quét những gì bên trong tài liệu PDF và tài liệu Microsoft Office?

Mỗi tập tin trước tiên được quét toàn bộ. Điều đó đủ cho nội dung được lưu trữ nguyên trạng, nhưng không đủ cho nội dung được lưu trữ ở dạng đã biến đổi (chẳng hạn như đã nén), mà các chữ ký không thể thấy nếu không giải mã trước. Đối với tài liệu PDF và tập tin hợp nhất OLE (định dạng nhị phân được các tài liệu Microsoft Office cũ như DOC, XLS và PPT sử dụng, và được các phần macro `vbaProject.bin` bên trong tài liệu Office hiện đại sử dụng), phpMussel do đó giải mã nội dung đó và cũng quét nó, xử lý nó gần giống như cách nó xử lý nội dung của một tập tin lưu trữ:

- **Tài liệu PDF:**
  - Tập tin nhúng (được quét dưới tên thật của chúng, và nếu bản thân chúng là tập tin lưu trữ hoặc tài liệu, được quét tiếp theo lượt).
  - JavaScript.
  - Nội dung đã giải mã của các luồng đối tượng, vì nếu không, nén sẽ che giấu những thứ như hành động khởi chạy và mở khỏi các chữ ký.
  - Dữ liệu tham chiếu chéo của tài liệu không được tin cậy (nó thường bị hỏng hoặc bị làm giả trong các tập tin độc hại). Thay vào đó, mọi đối tượng được tìm thấy trong tập tin đều được xem xét, bao gồm cả các bản sửa đổi bị thay thế còn sót lại từ các cập nhật tăng dần.
- **Tập tin hợp nhất OLE:**
  - Mã nguồn macro VBA (được lưu trữ ở dạng nén, và được giải nén để quét).
  - Các đối tượng được nhúng trong tài liệu (ví dụ, tập tin được nhúng trong tài liệu Word hoặc Excel, và các đối tượng được nhúng của bài trình bày PowerPoint), lần lượt được quét, bao gồm cả bất kỳ macro nào bên trong chúng.
  - Tài liệu Office hiện đại (DOCX, XLSX, PPTX và v.v.) và tập tin OpenDocument là tập tin lưu trữ ZIP, và được quét như vậy, bao gồm cả bất kỳ phần macro nào bên trong chúng.

Các giới hạn tương tự được áp dụng như đối với tập tin lưu trữ: các chỉ thị `max_decompressed_entry_size` và `max_decompressed_total_size` giới hạn lượng nội dung được giải mã (nội dung vượt quá giới hạn bị cắt, và lần quét được đánh dấu là một phần), số lượng mục được đưa ra từ một tài liệu PDF bị giới hạn, và tài liệu PDF và tài liệu Office được mã hóa bị chặn khi `block_encrypted_archives` được bật (nếu không, lần quét được đánh dấu là một phần, vì nội dung được mã hóa không thể được quét). Xem [API của máy quét](#user-content-SECTION3) để biết cách quét một phần được báo cáo.

---


### 9. <a name="SECTION9"></a>THÔNG TIN HỢP PHÁP

#### 9.0 PHẦN MỞ ĐẦU

Phần tài liệu này nhằm mô tả các cân nhắc pháp lý có thể có về việc sử dụng và triển khai gói, và cung cấp một số thông tin liên quan cơ bản. Điều này có thể quan trọng đối với một số người dùng như một phương tiện để đảm bảo tuân thủ mọi yêu cầu pháp lý có thể tồn tại ở các quốc gia mà họ hoạt động, và một số người dùng có thể cần điều chỉnh chính sách trang web của họ theo thông tin này.

Đầu tiên và quan trọng nhất, xin lưu ý rằng tôi (tác giả gói) không phải là luật sư, cũng không phải là chuyên gia pháp lý đủ điều kiện. Do đó, tôi không đủ tư cách pháp lý để cung cấp tư vấn pháp lý. Ngoài ra, trong một số trường hợp, yêu cầu pháp lý chính xác có thể khác nhau giữa các quốc gia và khu vực pháp lý khác nhau, và các yêu cầu pháp lý khác nhau này đôi khi có thể xung đột (chẳng hạn như, ví dụ, trường hợp các quốc gia ủng hộ [quyền riêng tư](https://vi.wikipedia.org/wiki/Quy%E1%BB%81n_%C4%91%C6%B0%E1%BB%A3c_b%E1%BA%A3o_v%E1%BB%87_%C4%91%E1%BB%9Di_t%C6%B0) và [quyền được lãng quên](https://en.wikipedia.org/wiki/Right_to_be_forgotten), so với các quốc gia ủng hộ [lưu giữ dữ liệu](https://en.wikipedia.org/wiki/Data_retention) kéo dài). Cũng hãy xem xét rằng quyền truy cập vào gói không bị giới hạn ở các quốc gia hoặc khu vực pháp lý cụ thể, và do đó, cơ sở người dùng của gói có khả năng đa dạng về mặt địa lý. Sau khi xem xét những điểm này, tôi không ở vị trí có thể tuyên bố “tuân thủ pháp luật” nghĩa là gì cho tất cả người dùng, trong mọi khía cạnh. Tuy nhiên, tôi hy vọng rằng thông tin trong tài liệu này sẽ giúp bạn tự quyết định những gì bạn phải làm để duy trì tuân thủ pháp luật trong bối cảnh của gói. Nếu bạn có bất kỳ nghi ngờ hoặc lo ngại nào về thông tin ở đây, hoặc nếu bạn cần thêm trợ giúp và tư vấn từ góc độ pháp lý, tôi khuyên bạn nên tham khảo ý kiến chuyên gia pháp lý đủ điều kiện.

#### 9.1 TRÁCH NHIỆM PHÁP LÝ

Theo như đã nêu trong giấy phép của gói, gói được cung cấp không kèm bất kỳ bảo hành nào. Điều này bao gồm (nhưng không giới hạn) mọi phạm vi trách nhiệm pháp lý. Gói được cung cấp cho bạn để thuận tiện, với hy vọng rằng nó sẽ hữu ích và mang lại một số lợi ích cho bạn. Tuy nhiên, việc bạn sử dụng hoặc triển khai gói là lựa chọn của riêng bạn. Bạn không bắt buộc phải sử dụng hoặc triển khai gói, nhưng khi bạn làm vậy, bạn chịu trách nhiệm về quyết định đó. Tôi và những người đóng góp khác cho gói không chịu trách nhiệm pháp lý về hậu quả của các quyết định mà bạn đưa ra, bất kể là trực tiếp, gián tiếp, ngụ ý hay cách khác.

#### 9.2 BÊN THỨ BA

Tùy thuộc vào cấu hình và cách triển khai chính xác, gói có thể giao tiếp và chia sẻ thông tin với bên thứ ba trong một số trường hợp. Thông tin này có thể được định nghĩa là “[thông tin nhận dạng cá nhân](https://en.wikipedia.org/wiki/Personal_data)” (PII) trong một số ngữ cảnh, bởi một số khu vực pháp lý.

Thông tin này có thể được các bên thứ ba sử dụng như thế nào tùy thuộc vào các chính sách do các bên thứ ba đó đặt ra, và nằm ngoài phạm vi của tài liệu này. Tuy nhiên, trong tất cả các trường hợp như vậy, việc chia sẻ thông tin với các bên thứ ba này có thể bị vô hiệu hóa. Trong tất cả các trường hợp như vậy, nếu bạn chọn kích hoạt, bạn có trách nhiệm nghiên cứu mọi mối lo ngại của mình về quyền riêng tư, bảo mật và việc sử dụng PII của các bên thứ ba này. Nếu có bất kỳ nghi ngờ nào, hoặc nếu bạn không hài lòng với hành vi của các bên thứ ba về PII, tốt nhất nên vô hiệu hóa toàn bộ việc chia sẻ thông tin với các bên thứ ba này.

Vì mục đích minh bạch, loại thông tin được chia sẻ và được chia sẻ với ai được mô tả dưới đây.

##### 9.2.1 MÁY QUÉT URL

Các URL được tìm thấy trong các tập tin tải lên có thể được chia sẻ với API Duyệt web an toàn của Google, tùy thuộc vào cách gói được cấu hình. API Duyệt web an toàn của Google yêu cầu khóa API để hoạt động đúng, và do đó bị vô hiệu hóa theo mặc định.

*Chỉ thị cấu hình có liên quan:*
- `urlscanner` -> `google_api_key`

##### 9.2.2 VIRUS TOTAL

Khi phpMussel quét một tập tin tải lên, mã băm của các tập tin đó có thể được chia sẻ với API Virus Total, tùy thuộc vào cách gói được cấu hình. Có kế hoạch cho phép chia sẻ toàn bộ tập tin tại một thời điểm nào đó trong tương lai, nhưng tính năng này chưa được gói hỗ trợ tại thời điểm này. API Virus Total yêu cầu khóa API để hoạt động đúng, và do đó bị vô hiệu hóa theo mặc định.

Thông tin (bao gồm các tập tin và siêu dữ liệu tập tin liên quan) được chia sẻ với Virus Total cũng có thể được chia sẻ với các đối tác, chi nhánh và nhiều đơn vị khác cho mục đích nghiên cứu. Điều này được mô tả chi tiết hơn trong chính sách bảo mật của họ.

*Xem: [Privacy Policy &ndash; VirusTotal](https://support.virustotal.com/hc/en-us/articles/115002168385-Privacy-Policy).*

*Chỉ thị cấu hình có liên quan:*
- `virustotal` -> `vt_public_api_key`

#### 9.3 NHẬT KÝ

Nhật ký là một phần quan trọng của phpMussel vì một số lý do. Nếu không có nhật ký, có thể khó chẩn đoán dương tính giả, xác định chính xác phpMussel hoạt động hiệu quả như thế nào trong bất kỳ ngữ cảnh cụ thể nào, và xác định những thiếu sót của nó, cũng như những thay đổi nào có thể cần thiết đối với cấu hình hoặc chữ ký của nó để nó có thể tiếp tục hoạt động như dự định. Tuy nhiên, nhật ký có thể không được mong muốn cho tất cả người dùng, và vẫn hoàn toàn tùy chọn. Trong phpMussel, ghi nhật ký bị vô hiệu hóa theo mặc định. Để kích hoạt, phpMussel phải được cấu hình cho phù hợp.

Ngoài ra, việc ghi nhật ký có được phép hợp pháp hay không, và trong phạm vi được phép hợp pháp (ví dụ, các loại thông tin có thể được ghi nhật ký, trong bao lâu, và trong hoàn cảnh nào), có thể thay đổi tùy thuộc vào thẩm quyền pháp lý và bối cảnh triển khai phpMussel (ví dụ, bạn đang hoạt động với tư cách cá nhân hay pháp nhân công ty, và trên cơ sở thương mại hay phi thương mại). Do đó, việc đọc kỹ phần này có thể hữu ích cho bạn.

Có nhiều kiểu ghi nhật ký mà phpMussel có thể thực hiện. Các loại ghi nhật ký khác nhau liên quan đến các loại thông tin khác nhau, vì các lý do khác nhau.

##### 9.3.0 NHẬT KÝ QUÉT

Khi được kích hoạt trong cấu hình gói, phpMussel lưu nhật ký của các tập tin mà nó quét. Loại ghi nhật ký này có sẵn ở hai định dạng khác nhau:
- Tập tin nhật ký dễ đọc cho con người.
- Tập tin nhật ký được tuần tự hóa.

Một mục trong tập tin nhật ký dễ đọc cho con người thường trông giống như sau (ví dụ):

```
Sun, 19 Jul 2020 13:33:31 +0800 Đã bắt đầu.
→ Đang kiểm tra "ascii_standard_testfile.txt".
─→ Đã phát hiện phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)!
Sun, 19 Jul 2020 13:33:31 +0800 Hoàn thành.
```

Mục nhật ký quét thường bao gồm các thông tin sau:
- Ngày và giờ tập tin được quét.
- Tên của tập tin được quét.
- Những gì đã được phát hiện trong tập tin (nếu bất cứ điều gì đã được phát hiện).

*Chỉ thị cấu hình có liên quan:*
- `general` -> `scan_log`
- `general` -> `scan_log_serialized`

Khi các chỉ thị này được để trống, loại ghi nhật ký này sẽ vẫn bị vô hiệu hóa.

##### 9.3.1 TẢI LÊN BỊ CHẶN

Khi được kích hoạt trong cấu hình gói, phpMussel lưu nhật ký của các tải lên đã bị chặn.

*Một mục nhật ký ví dụ:*

```
Ngày: Sun, 19 Jul 2020 13:33:31 +0800
Địa chỉ IP: 127.0.0.x
== Kết quả quét (tại sao được gắn cờ) ==
Đã phát hiện phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)!
== Tái thiết chữ ký băm ==
dcacac499064454218823fbabff7e09b5b011c0c877ee6f215f35bffb195b6e9:654:ascii_standard_testfile.txt
Đã được đưa vào kiểm dịch với tên "1595142388-2e017ea9ac1478e45dc15794a1fc18c0.qfu".
```

Các mục nhật ký này thường bao gồm các thông tin sau:
- Ngày và giờ tải lên bị chặn.
- Địa chỉ IP nơi tải lên bắt nguồn từ đó.
- Lý do tập tin bị chặn (những gì đã được phát hiện).
- Tên của tập tin bị chặn.
- Mã kiểm tra và kích thước của tập tin bị chặn.
- Liệu tập tin có được đưa vào kiểm dịch hay không và dưới tên nội bộ nào.

*Chỉ thị cấu hình có liên quan:*
- `web` -> `uploads_log`

##### 9.3.2 NHẬT KÝ FRONT-END

Loại nhật ký này liên quan đến các lần thử đăng nhập vào front-end, và chỉ xảy ra khi người dùng cố gắng đăng nhập vào front-end (giả sử quyền truy cập front-end được kích hoạt).

Mục nhập nhật ký front-end chứa địa chỉ IP của người dùng đang cố gắng đăng nhập, ngày và giờ xảy ra lần thử đó, và kết quả của lần thử (đăng nhập thành công hoặc đăng nhập không thành công). Một mục nhật ký front-end thường trông giống như sau (ví dụ):

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - Đã đăng nhập.
```

*Các chỉ thị cấu hình liên quan đến nhật ký front-end:*
- `general` -> `frontend_log`

##### 9.3.3 XOAY VÒNG NHẬT KÝ

Bạn có thể muốn xóa bớt nhật ký sau một khoảng thời gian, hoặc có thể được yêu cầu làm như vậy theo luật (khoảng thời gian bạn được phép lưu giữ nhật ký hợp pháp có thể bị luật giới hạn). Bạn có thể đạt được điều này bằng cách đưa các dấu ngày/giờ vào tên tập tin nhật ký của bạn theo quy định trong cấu hình gói của bạn (ví dụ, `{yyyy}-{mm}-{dd}.log`), và sau đó kích hoạt xoay vòng nhật ký (xoay vòng nhật ký cho phép bạn thực hiện một số hành động trên các tập tin nhật ký khi vượt quá giới hạn được chỉ định).

Ví dụ: nếu tôi được yêu cầu xóa nhật ký sau 30 ngày theo pháp luật, tôi có thể chỉ định `{dd}.log` trong tên các tập tin nhật ký của mình (`{dd}` đại diện cho ngày), đặt giá trị của `log_rotation_limit` thành 30, và đặt giá trị của `log_rotation_action` thành `Delete`.

Ngược lại, nếu bạn được yêu cầu giữ lại nhật ký trong một khoảng thời gian dài, bạn có thể không sử dụng xoay vòng nhật ký, hoặc bạn có thể đặt giá trị của `log_rotation_action` thành `Archive` để nén các tập tin nhật ký, qua đó giảm tổng dung lượng đĩa mà chúng chiếm.

*Chỉ thị cấu hình có liên quan:*
- `general` -> `log_rotation_limit`
- `general` -> `log_rotation_action`

##### 9.3.4 CẮT NGẮN NHẬT KÝ

Cũng có thể cắt ngắn từng tập tin nhật ký riêng lẻ khi chúng vượt quá một kích thước nhất định, nếu bạn cần hoặc muốn làm điều này.

*Chỉ thị cấu hình có liên quan:*
- `general` -> `truncate`

##### 9.3.5 PSEUDONYMISATION ĐỊA CHỈ IP

Thứ nhất, nếu bạn chưa quen với thuật ngữ này, “pseudonymisation” đề cập đến việc xử lý dữ liệu cá nhân sao cho dữ liệu đó không thể còn được gán cho bất kỳ chủ thể dữ liệu cụ thể nào nếu không có thông tin bổ sung, và với điều kiện thông tin bổ sung đó được duy trì riêng biệt và chịu các biện pháp kỹ thuật và tổ chức để đảm bảo dữ liệu cá nhân không thể được gán cho bất kỳ người tự nhiên nào.

Các tài nguyên sau có thể giúp giải thích chi tiết hơn:
- [[trust-hub.com] Pseudonymisation là gì?](https://www.trust-hub.com/news/what-is-pseudonymisation/)
- [[dataprotection.ie] Ẩn danh hóa và giả danh hóa](https://www.dataprotection.ie/docs/Anonymisation-and-pseudonymisation/1594.htm)
- [[Wikipedia] Pseudonymization](https://en.wikipedia.org/wiki/Pseudonymization)

Trong một số trường hợp, bạn có thể được yêu cầu về mặt pháp lý phải ẩn danh hóa hoặc giả danh hóa bất kỳ PII nào được thu thập, xử lý hoặc lưu trữ. Mặc dù khái niệm này đã tồn tại khá lâu, GDPR/DSGVO đáng chú ý có đề cập và đặc biệt khuyến khích “pseudonymisation”.

phpMussel có thể giả danh hóa địa chỉ IP khi ghi nhật ký chúng, nếu bạn cần hoặc muốn làm điều này. Khi phpMussel giả danh hóa địa chỉ IP, khi được ghi nhật ký, octet cuối cùng của địa chỉ IPv4, và mọi thứ sau phần thứ hai của địa chỉ IPv6 được biểu diễn bằng “x” (thực chất là làm tròn địa chỉ IPv4 về địa chỉ đầu tiên của mạng con thứ 24 mà nó thuộc về, và địa chỉ IPv6 về địa chỉ đầu tiên của mạng con thứ 32 mà nó thuộc về).

*Chỉ thị cấu hình có liên quan:*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 SỐ LIỆU THỐNG KÊ

phpMussel có thể tùy chọn theo dõi số liệu thống kê như tổng số tập tin được quét và bị chặn kể từ một thời điểm cụ thể. Tính năng này bị vô hiệu hóa theo mặc định, nhưng có thể được kích hoạt thông qua cấu hình gói. Loại thông tin được theo dõi không nên được coi là PII.

*Chỉ thị cấu hình có liên quan:*
- `general` -> `statistics`

##### 9.3.7 MÃ HÓA

phpMussel không mã hóa bộ nhớ cache của nó hoặc bất kỳ thông tin nhật ký nào. [Mã hóa](https://vi.wikipedia.org/wiki/M%C3%A3_h%C3%B3a) bộ nhớ cache và nhật ký có thể được giới thiệu trong tương lai, nhưng hiện tại không có kế hoạch cụ thể nào. Nếu bạn lo lắng về việc các bên thứ ba không được phép truy cập vào các phần của phpMussel có thể chứa PII hoặc thông tin nhạy cảm như bộ nhớ cache hoặc nhật ký của nó, tôi khuyên bạn không nên cài đặt phpMussel tại vị trí có thể truy cập công khai (ví dụ, cài đặt phpMussel bên ngoài thư mục `public_html` tiêu chuẩn hoặc tương đương thường có trên hầu hết các máy chủ web tiêu chuẩn) và nên áp dụng các quyền hạn chế phù hợp cho thư mục nơi nó nằm. Nếu điều đó không đủ để giải quyết mối quan ngại của bạn, hãy cấu hình phpMussel để các loại thông tin gây lo ngại không được thu thập hoặc ghi nhật ký ngay từ đầu (ví dụ, bằng cách tắt ghi nhật ký).

#### 9.4 COOKIES

Khi người dùng đăng nhập thành công vào front-end, phpMussel đặt một [cookie](https://vi.wikipedia.org/wiki/Cookie_(tin_h%E1%BB%8Dc)) để có thể ghi nhớ người dùng cho các yêu cầu tiếp theo (nghĩa là cookie được sử dụng để xác thực người dùng cho phiên đăng nhập). Trên trang đăng nhập, cảnh báo cookie được hiển thị nổi bật, cảnh báo người dùng rằng cookie sẽ được đặt nếu họ thực hiện hành động liên quan. Cookie không được đặt ở bất kỳ điểm nào khác trong cơ sở mã.

#### 9.5 TIẾP THỊ VÀ QUẢNG CÁO

phpMussel không thu thập hoặc xử lý bất kỳ thông tin nào cho mục đích tiếp thị hoặc quảng cáo, và không bán hoặc thu lợi nhuận từ bất kỳ thông tin nào được thu thập hoặc ghi nhật ký. phpMussel không phải là doanh nghiệp thương mại, cũng không liên quan đến bất kỳ lợi ích thương mại nào, nên làm những việc này sẽ không có ý nghĩa gì. Điều này đúng kể từ khi dự án bắt đầu, và vẫn đúng cho đến hôm nay. Ngoài ra, làm những việc này sẽ đi ngược lại tinh thần và mục đích dự định của toàn bộ dự án, và chừng nào tôi còn duy trì dự án, điều đó sẽ không bao giờ xảy ra.

#### 9.6 CHÍNH SÁCH BẢO MẬT

Trong một số trường hợp, bạn có thể được yêu cầu về mặt pháp lý phải hiển thị rõ ràng liên kết đến chính sách bảo mật của bạn trên tất cả các trang và phần trong trang web của bạn. Điều này có thể quan trọng như một phương tiện để đảm bảo rằng người dùng được thông báo đầy đủ về các thực tiễn bảo mật chính xác của bạn, loại PII bạn thu thập và cách bạn định sử dụng nó. Để có thể bao gồm một liên kết như vậy trên trang “Tải lên bị từ chối” của phpMussel, một chỉ thị cấu hình được cung cấp để chỉ định URL cho chính sách bảo mật của bạn.

*Chỉ thị cấu hình có liên quan:*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO

Quy định Bảo vệ Dữ liệu Chung (GDPR) là một quy định của Liên minh châu Âu, có hiệu lực từ ngày 25 tháng 5 năm 2018. Mục tiêu chính của quy định là trao quyền kiểm soát cho công dân và cư dân EU đối với dữ liệu cá nhân của chính họ, và thống nhất quy định trong EU về quyền riêng tư và dữ liệu cá nhân.

Quy định bao gồm các điều khoản cụ thể liên quan đến việc xử lý “[thông tin nhận dạng cá nhân](https://en.wikipedia.org/wiki/Personal_data)” (PII) của bất kỳ “chủ thể dữ liệu” nào (bất kỳ người tự nhiên được xác định hoặc có thể nhận dạng được) từ hoặc trong EU. Để tuân thủ quy định, “doanh nghiệp” (theo định nghĩa của quy định), và bất kỳ hệ thống và quy trình liên quan nào, phải thực hiện “[quyền riêng tư ngay từ thiết kế](https://en.wikipedia.org/wiki/Privacy_by_design)” theo mặc định, phải sử dụng cài đặt bảo mật cao nhất có thể, phải thực hiện các biện pháp bảo vệ cần thiết cho bất kỳ thông tin nào được lưu trữ hoặc xử lý (bao gồm nhưng không giới hạn ở việc thực hiện giả danh hóa hoặc ẩn danh hóa hoàn toàn dữ liệu), phải khai báo rõ ràng và không mơ hồ các loại dữ liệu mà họ thu thập, cách họ xử lý dữ liệu đó, vì lý do gì, trong bao lâu họ lưu giữ nó, và liệu họ có chia sẻ dữ liệu này với bất kỳ bên thứ ba nào hay không, các loại dữ liệu được chia sẻ với bên thứ ba, cách thức, lý do, v.v.

Dữ liệu không được xử lý trừ khi có cơ sở hợp pháp để làm như vậy, theo định nghĩa của quy định. Nói chung, điều này có nghĩa là để xử lý dữ liệu của một chủ thể dữ liệu trên cơ sở hợp pháp, việc đó phải được thực hiện theo các nghĩa vụ pháp lý, hoặc chỉ được thực hiện sau khi đã có sự đồng ý rõ ràng, đầy đủ thông tin và không mơ hồ từ chủ thể dữ liệu.

Vì các khía cạnh của quy định có thể phát triển theo thời gian, để tránh truyền bá thông tin lỗi thời, có thể tốt hơn nếu tìm hiểu về quy định từ một nguồn có thẩm quyền, thay vì chỉ bao gồm thông tin liên quan ở đây trong tài liệu gói (có thể cuối cùng trở nên lỗi thời khi quy định phát triển).

[EUR-Lex](https://eur-lex.europa.eu/) (một phần của trang web chính thức của Liên minh châu Âu cung cấp thông tin về luật EU) cung cấp thông tin phong phú về GDPR/DSGVO, có sẵn bằng 24 ngôn ngữ khác nhau (tại thời điểm viết), và có thể tải xuống ở định dạng PDF. Tôi khuyên bạn nên đọc thông tin họ cung cấp để tìm hiểu thêm về GDPR/DSGVO:
- [QUY ĐỊNH (EU) 2016/679 CỦA NGHỊ VIỆN CHÂU ÂU VÀ HỘI ĐỒNG](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex:32016R0679)

[Intersoft Consulting](https://www.intersoft-consulting.de/) cũng cung cấp thông tin phong phú về GDPR/DSGVO, có sẵn bằng tiếng Đức và tiếng Anh, có thể hữu ích để tìm hiểu thêm về GDPR/DSGVO:
- [General Data Protection Regulation (GDPR) – Final text neatly arranged](https://gdpr-info.eu/)

Ngoài ra, có một tổng quan ngắn (không có thẩm quyền) về GDPR/DSGVO trên Wikipedia:
- [Quy định Bảo vệ Dữ liệu Chung](https://vi.wikipedia.org/wiki/Quy_%C4%91%E1%BB%8Bnh_b%E1%BA%A3o_v%E1%BB%87_d%E1%BB%AF_li%E1%BB%87u_chung)

---


Lần cuối cập nhật: 2027.01.02.
