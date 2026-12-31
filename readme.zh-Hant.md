## phpMussel v3 中文（傳統）文件。

### 內容
- 1. [前言](#user-content-SECTION1)
- 2. [如何安裝](#user-content-SECTION2)
- 3. [如何使用](#user-content-SECTION3)
- 4. [擴充 PHPMUSSEL](#user-content-SECTION4)
- 5. [設定選項](#user-content-SECTION5)
- 6. [特徵碼格式](#user-content-SECTION6)
- 7. [已知的相容問題](#user-content-SECTION7)
- 8. [常見問題（FAQ）](#user-content-SECTION8)
- 9. [法律資訊](#user-content-SECTION9)

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project change, it doesn't make sense for me to spend money on translations. Because I'm the sole author/developer/maintainer for the project and I'm not a polyglot, any translations I produce are very likely to contain errors. Unfortunately, that isn't likely to change. If you find any such errors, your help in correcting them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too difficult to work with, please refer to the original English source. If a translation is incomprehensible beyond repair, let me know which, and I can delete it. If you're not sure how to create a pull request, please ask; I can help.*

---


### 1. <a name="SECTION1"></a>前言

感謝您使用 phpMussel。phpMussel 是一個 PHP 指令碼，基於 ClamAV 及其他來源的特徵碼，旨在偵測上傳到您系統的檔案中的木馬、病毒、惡意軟體及其他威脅，無論該指令碼整合在何處。

[PHPMUSSEL](https://phpmussel.github.io/) 版權所有 2013 年及以後，GNU/GPLv2，作者：[Caleb M (Maikuolan)](https://github.com/Maikuolan)。

本指令碼是自由軟體；您可以根據自由軟體基金會發布的 GNU 通用公共授權（第 2 版或您選擇的任何更高版本）的條款重新發布和/或修改它。分發本指令碼是希望它會有用，但不提供任何擔保，甚至不提供適銷性或特定用途適用性的暗示擔保。有關更多詳情，請參閱 GNU 通用公共授權；授權文字位於 `LICENSE.txt` 檔案中，也可從以下地址取得：
- <https://www.gnu.org/licenses/>。
- <https://opensource.org/licenses/>。

特別感謝 [ClamAV](https://www.clamav.net/) 為本專案提供靈感，並為本指令碼提供所使用的特徵碼；沒有這些特徵碼，這個指令碼很可能不會存在，或者價值非常有限。

特別感謝 GitHub 和 Bitbucket 託管專案檔案；感謝 [PhishTank](https://www.phishtank.com/)、[NLNetLabs](https://nlnetlabs.nl/)、[Malware.Expert](https://malware.expert/) 等來源為本專案提供部分特徵碼；感謝所有支持本專案的人，感謝我可能遺漏提及的任何人，也感謝您使用本指令碼。

---


### 2. <a name="SECTION2"></a>如何安裝

#### 2.0 使用 COMPOSER 安裝

推薦的安裝 phpMussel v3 的方法是透過 Composer。

為了方便起見，您可以透過原有的主 phpMussel 儲存庫安裝最常用的 phpMussel 依賴項：

`composer require phpmussel/phpmussel`

或者，您可以根據自己的實作選擇所需的依賴項。您可能只需要某些特定的依賴項，而不需要全部。

無論要用 phpMussel 做什麼，都需要 phpMussel 核心程式碼庫：

`composer require phpmussel/core`

為 phpMussel 提供前端管理功能：

`composer require phpmussel/frontend`

為您的網站提供自動檔案上傳掃描：

`composer require phpmussel/web`

使 phpMussel 可用作互動式 CLI 模式應用：

`composer require phpmussel/cli`

在 phpMussel 與 PHPMailer 之間建立橋樑，使 phpMussel 能夠使用 PHPMailer 進行雙因素驗證、傳送關於被封鎖的檔案上傳的電子郵件通知等：

`composer require phpmussel/phpmailer`

phpMussel 要能夠偵測任何內容，都需要安裝特徵碼。沒有專門用於安裝特徵碼的套件。要安裝特徵碼，請參閱本文件的下一章節。

或者，如果您不想使用 Composer，可以從這裡下載預先打包的 ZIP：

https://github.com/phpMussel/Examples

預先打包的 ZIP 包含上述所有依賴項、所有標準 phpMussel 特徵碼檔案，以及說明如何在您的實作中使用 phpMussel 的範例。

#### <a name="INSTALLING_SIGNATURES"></a>2.1 安裝特徵碼

phpMussel 需要特徵碼才能偵測特定的威脅。安裝特徵碼有兩種主要方法：

1. 使用「SigTool」生成特徵碼並手動安裝。
2. 從「phpMussel/Signatures」或「phpMussel/Examples」下載特徵碼並手動安裝。

##### 2.1.0 使用「SigTool」生成特徵碼並手動安裝

*請參閱：[SigTool 文件](https://github.com/phpMussel/SigTool#documentation)。*

*另請注意：SigTool 僅處理來自 ClamAV 的特徵碼。如果需要來自其他來源的特徵碼（例如專門為 phpMussel 編寫的特徵碼，其中包括偵測 phpMussel 的測試樣本所必需的特徵碼），則還需要使用此處提到的其他方法之一來補充。*

##### 2.1.1 從「phpMussel/Signatures」或「phpMussel/Examples」下載特徵碼並手動安裝

首先，存取 [phpMussel/Signatures](https://github.com/phpMussel/Signatures)。該儲存庫包含各種經 GZ 壓縮的特徵碼檔案。下載所需的檔案，解壓縮，然後將它們複製到您安裝的特徵碼目錄中。

或者，從 [phpMussel/Examples](https://github.com/phpMussel/Examples) 下載最新的 ZIP。然後，您可以將該壓縮檔中的特徵碼複製/貼上到您的安裝中。

---


### 3. <a name="SECTION3"></a>如何使用

#### 3.0 設定 PHPMUSSEL

安裝 phpMussel 後，您需要建立一個設定檔才能對其進行設定。phpMussel 設定檔可採用 INI 或 YML 格式。如果您使用的是某個範例 ZIP，則其中已經有兩個範例設定檔：`phpmussel.ini` 和 `phpmussel.yml`；您可以任選其一作為基礎。如果您使用的不是範例 ZIP，則需要建立一個新檔案。

如果您對 phpMussel 的預設設定感到滿意，不想做任何變更，則可以使用空檔案作為設定檔。設定檔中未設定的內容都會使用預設值，因此，只有當某項設定需要不同於預設值時，才需要明確設定它（空設定檔會讓 phpMussel 使用其全部預設設定）。

如果您想使用 phpMussel 前端，可以透過前端設定頁面設定所有內容。不過，從 v3 開始，前端登入資訊儲存在設定檔中，因此，要登入前端，您至少需要先設定一個用於登入的帳戶；之後，您就可以登入並使用前端設定頁面設定其他所有內容了。

以下摘錄將使用使用者名稱「admin」和密碼「password」，向前端新增一個新帳戶。

對於 INI 檔案：

```INI
[user.admin]
password='$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK'
permissions='1'
```

對於 YML 檔案：

```YAML
user.admin:
 password: "$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK"
 permissions: 1
```

您可以隨意命名設定檔（只要保留其副檔名，以便 phpMussel 知道它使用的格式），並將其存放在任何位置。您可以在實例化載入器時提供設定檔路徑，告訴 phpMussel 在哪裡找到它。如果未提供路徑，phpMussel 會嘗試在 vendor 目錄的父目錄中尋找它。

在某些環境（例如 Apache）中，您還可以透過在檔案名稱的開頭加一個點來隱藏設定檔並阻止對它的公開存取。

有關 phpMussel 可用的各種設定指令的更多資訊，請參閱本文件的設定章節。

#### 3.1 PHPMUSSEL CORE

無論您打算如何使用 phpMussel，幾乎每個實作都至少包含類似以下內容：

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
```

正如這些類別的名稱所示，載入器（Loader）負責準備使用 phpMussel 所需的基本條件，掃描程式（Scanner）負責所有核心掃描功能。

載入器的建構函式接受五個參數，均為可選參數。

```PHP
public function __construct(
    string $ConfigurationPath = '',
    string $CachePath = '',
    string $QuarantinePath = '',
    string $SignaturesPath = '',
    string $VendorPath = ''
)
```

第一個參數是設定檔的完整路徑。省略時，phpMussel 會在 vendor 目錄的父目錄中尋找名為 `phpmussel.ini` 或 `phpmussel.yml` 的設定檔。

第二個參數是您允許 phpMussel 用於快取與暫存檔儲存的目錄路徑。省略時，phpMussel 會嘗試在 vendor 目錄的父目錄中建立並使用一個名為 `phpmussel-cache` 的新目錄。如果您要自行指定此路徑，最好選擇一個空目錄，以免指定目錄中的其他資料意外遺失。

第三個參數是您允許 phpMussel 用於隔離的目錄路徑。省略時，phpMussel 會嘗試在 vendor 目錄的父目錄中建立並使用一個名為 `phpmussel-quarantine` 的新目錄。如果您要自行指定此路徑，最好選擇一個空目錄，以免指定目錄中的其他資料意外遺失。強烈建議您禁止對用於隔離的目錄進行公開存取。

第四個參數是包含 phpMussel 特徵碼檔案的目錄路徑。省略時，phpMussel 會在 vendor 目錄的父目錄中尋找名為 `phpmussel-signatures` 的目錄中的特徵碼檔案。

第五個參數是您的 vendor 目錄路徑。它永遠不應指向其他任何位置。省略時，phpMussel 會嘗試自行定位此目錄。提供此參數是為了便於與結構可能不同於典型 Composer 專案的實作進行整合。

掃描程式的建構函式僅接受一個參數，而且該參數是必需的：已實例化的載入器物件。由於它是按參照傳遞的，因此必須先將載入器實例化為變數（直接將載入器實例化到掃描程式的參數中以按值傳遞，並不是使用 phpMussel 的正確方式）。

```PHP
public function __construct(\phpMussel\Core\Loader &$Loader)
```

#### 3.2 自動檔案上傳掃描

實例化上傳處理常式：

```PHP
$Web = new \phpMussel\Web\Web($Loader, $Scanner);
```

要掃描檔案上傳：

```PHP
$Web->scan();
```

如果需要，phpMussel 還可以嘗試修復有問題的上傳檔案名稱：

```PHP
$Web->demojibakefier();
```

完整示例如下：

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

*嘗試上傳檔案 `ascii_standard_testfile.txt`，這是一個僅用於測試 phpMussel 的良性樣本：*

![屏幕截圖](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/web-v3.0.0-alpha2.png)

#### 3.3 CLI 模式

要實例化 CLI 處理常式：

```PHP
$CLI = new \phpMussel\CLI\CLI($Loader, $Scanner);
```

完整示例如下：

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

*屏幕截圖：*

![屏幕截圖](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/cli-v3.5.0.png)

#### 3.4 前端

實例化前端：

```PHP
$FrontEnd = new \phpMussel\FrontEnd\FrontEnd($Loader, $Scanner);
```

完整示例如下：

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

*屏幕截圖：*

![屏幕截圖](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/frontend-v3.4.0.png)

#### 3.5 掃描程式 API

您也可以在其他程式和指令碼中使用 phpMussel 掃描程式 API。

完整示例如下：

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

該範例中需要注意的關鍵部分是 `scan()` 方法。`scan()` 方法接受兩個參數：

```PHP
public function scan(mixed $Files, int $Format = 0): mixed
```

第一個參數可以是字串或陣列，用於告訴掃描程式要掃描什麼。它可以是表示特定檔案或目錄的字串，也可以是由此類字串組成的陣列，用於指定多個檔案/目錄。

當其為字串時，它應指向資料所在的位置。當其為陣列時，陣列的鍵應表示要掃描的項目的原始名稱，而值應指向資料所在的位置。

第二個參數是整數，它告訴掃描程式應如何返回其掃描結果。

指定「1」以將掃描結果作為陣列返回，其中每個被掃描項目對應一個整數。

這些整數具有以下含義：

結果 | 說明
--:|:--
-5 | 表明掃描因其他原因未能完成。
-4 | 表明資料因加密而無法掃描。
-3 | 表明遇到 phpMussel 特徵碼檔案的問題。
-2 | 表明掃描期間偵測到損壞的資料，因此掃描未能完成。
-1 | 表明 PHP 執行掃描所需的擴充功能缺失，因此掃描未能完成。
0 | 表明掃描目標不存在，因此沒有可掃描的內容。
1 | 表明目標已成功掃描，未偵測到問題。
2 | 表明目標已成功掃描，並偵測到問題。

指定 2 以將掃描結果作為布爾值返回。

結果 | 說明
:-:|:--
`true` | 偵測到問題（掃描目標不良或危險）。
`false` | 未偵測到問題（掃描目標可能是安全的）。

指定「3」以將掃描結果作為陣列返回，其中每個被掃描項目對應一段人類可讀的文字。

*示例輸出：*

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

指定「4」以將掃描結果作為由人類可讀文字組成的單一字串返回（與 3 類似，但會合併為一個字串）。

*示例輸出：*

```
Detected phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)! Detected phpMussel-Testfile.CoEx (coex_testfile.rtf)! Detected encrypted archive or container; Encrypted archives and containers not permitted (encrypted.zip)!
```

指定任何其他值以返回格式化的文字（即使用 CLI 時看到的掃描結果）。

*示例輸出：*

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

##### 部分掃描

有時，phpMussel 無法掃描目標中包含的全部內容。這可能發生在以下情況：目標大於 `scannable_threshold`；壓縮檔案或壓縮檔的內容在解壓縮時因達到某項限制而被截斷（例如 `max_decompressed_entry_size` 和 `max_decompressed_total_size`）；或者壓縮檔已加密，而 `block_encrypted_archives` 被停用。在這類情況下，目標不會被阻止，能夠掃描的內容會被回報為沒有問題。為了區分「未發現問題」和「未發現問題，但無法檢查全部內容」，掃描程式會追蹤這些目標：

- 當最近一次掃描中有目標只能被部分掃描時，`$Scanner->wasPartial()` 返回 `true`。
- `$Loader->ScanResultsPartial` 是一個由僅被部分掃描的目標組成的陣列。其鍵是目標的名稱（與掃描結果中使用的名稱相同），其值是原因陣列：`scannable_threshold`（可掃描資料的大小限制）、`decompression_limit`（解壓縮被截斷）、`archive_limit`（壓縮檔的內容被截斷）或 `encrypted`（內容已被加密）。
- 對於沒有問題的目標，返回的格式化文字（例如，使用 CLI 時看到的輸出）會顯示「未發現問題，但僅進行了部分掃描。」，而不是「未發現問題。」

其他返回格式（整數、布爾值和不帶格式的文字）不受影響。

*另請參閱：[掃描時如何存取檔案的具體細節？](#user-content-SCAN_DEBUGGING)*

#### 3.6 2FA（雙因素驗證）

啟用雙因素驗證（「2FA」）可以使前端更加安全。當登入啟用了 2FA 的帳戶時，一封電子郵件會傳送到與該帳戶關聯的電子郵件地址。此電子郵件包含一個「2FA 代碼」，使用者除了輸入使用者名稱和密碼之外，還必須輸入該代碼，才能使用該帳戶登入。這意味著，僅僅取得帳戶密碼並不足以讓攻擊者登入該帳戶，因為攻擊者還需要能夠存取與該帳戶關聯的電子郵件地址，才能接收並使用與該工作階段關聯的 2FA 代碼。

安裝 PHPMailer 後，您需要透過 phpMussel 設定頁面或設定檔設定 PHPMailer 的設定指令。有關這些設定指令的更多資訊包含在本文件的設定章節中。設定 PHPMailer 設定指令後，將 `enable_two_factor` 設定為 `true`。此時雙因素驗證即已啟用。

接下來，您需要將電子郵件地址與帳戶關聯，以便 phpMussel 知道使用該帳戶登入時應將 2FA 代碼傳送到何處。為此，請使用電子郵件地址作為該帳戶的使用者名稱（例如 `foo@bar.tld`），或者像平時傳送電子郵件時那樣，將電子郵件地址作為使用者名稱的一部分（例如 `Foo Bar <foo@bar.tld>`）。

---


### 4. <a name="SECTION4"></a>擴充 PHPMUSSEL

phpMussel 的設計考量了可擴充性。歡迎向 phpMussel 組織的任何儲存庫提交拉取請求，也歡迎一般性的[貢獻](https://github.com/phpMussel/.github/blob/master/CONTRIBUTING.md)。不過，如果您需要以不適合回饋給這些特定儲存庫的方式修改或擴充 phpMussel，也是可以的（例如，僅適用於您特定實作的修改或擴充，因您所在組織的保密或隱私需求而無法公開，或者更適合在其自己的儲存庫中公開，例如需要 phpMussel 的外掛程式和新的 Composer 套件）。

從 v3 開始，所有 phpMussel 功能都以類別的形式存在。這意味著在某些情況下，PHP 提供的[物件繼承](https://www.php.net/manual/zh/language.oop5.inheritance.php)機制可能是擴充 phpMussel 的一種簡單而合適的方式。

phpMussel 還提供了自己的擴充機制。在 v3 之前，首選的機制是 phpMussel 的內建外掛程式系統。從 v3 開始，首選的機制是事件編排器。

用於擴充 phpMussel 和編寫新外掛程式的樣板程式碼可在[樣板程式碼儲存庫](https://github.com/phpMussel/plugin-boilerplates)中公開取得。其中還包括所有[目前支援的事件](https://github.com/phpMussel/plugin-boilerplates/tree/master/boilerplate-v3#currently-supported-events)的列表，以及有關如何使用樣板程式碼的更詳細說明。

您會注意到，v3 樣板程式碼的結構與 phpMussel 組織中各個 phpMussel v3 儲存庫的結構完全相同。這並非巧合。只要有可能，我建議使用 v3 樣板程式碼來實作擴充，並採用與 phpMussel v3 本身相似的設計原則。如果您選擇公開您的新擴充功能或外掛程式，可以為其整合 Composer 支援，那麼理論上其他人就可以像使用 phpMussel v3 本身一樣使用您的擴充功能或外掛程式：只需將其與其他 Composer 相依性一起引入，並在自己的實作中套用任何必要的事件處理常式即可。（當然，請不要忘記在發布時附上說明，讓其他人瞭解可能存在的任何必要事件處理常式，以及正確安裝和使用您的發布內容所需的其他資訊。）

---


### 5. <a name="SECTION5"></a>設定選項

以下列出 phpMussel 接受的設定指令，並說明其用途和功能。

```
設定 (v3)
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

#### 「core」（類別）
一般設定（任何不屬於其他類別的核心設定）。

##### 「scan_log」 `[string]`
- 用於記錄所有掃描結果的檔案名稱。請指定一個檔案名稱，或留空以停用。

有用提示：您可以使用時間格式佔位符，將日期/時間資訊附加到日誌檔案名稱中。可用的時間格式佔位符顯示在<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>處。

##### 「scan_log_serialized」 `[string]`
- 用於記錄所有掃描結果的檔案名稱（使用序列化格式）。請指定一個檔案名稱，或留空以停用。

有用提示：您可以使用時間格式佔位符，將日期/時間資訊附加到日誌檔案名稱中。可用的時間格式佔位符顯示在<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>處。

##### 「error_log」 `[string]`
- 用於記錄偵測到的任何非致命錯誤的檔案。請指定一個檔案名稱，或留空以停用。

有用提示：您可以使用時間格式佔位符，將日期/時間資訊附加到日誌檔案名稱中。可用的時間格式佔位符顯示在<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>處。

##### 「outbound_request_log」 `[string]`
- 用於記錄任何出站請求結果的檔案。請指定一個檔案名稱，或留空以停用。

有用提示：您可以使用時間格式佔位符，將日期/時間資訊附加到日誌檔案名稱中。可用的時間格式佔位符顯示在<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>處。

##### 「truncate」 `[string]`
- 當日誌檔案達到一定大小時是否截斷？該值為日誌檔案在被截斷前允許增長到的最大大小，單位為 B/KB/MB/GB/TB。預設值 0KB 會停用截斷（日誌檔案可以無限增長）。注意：適用於單個日誌檔案！日誌檔案的大小不合併計算。

##### 「log_rotation_limit」 `[int]`
- 日誌輪替限制了任意時刻允許存在的日誌檔案數量。當建立新的日誌檔案時，如果日誌檔案總數超過指定的限制，將執行指定的操作。您可以在此處指定所需的限制。值為 0 將停用日誌輪替。

##### 「log_rotation_action」 `[string]`
- 日誌輪替限制了任意時刻允許存在的日誌檔案數量。當建立新的日誌檔案時，如果日誌檔案總數超過指定的限制，將執行指定的操作。您可以在此處指定所需的操作。

```
log_rotation_action
├─Delete ("刪除最舊的日誌檔案，直到不再超出限制。")
└─Archive ("先封存，然後刪除最舊的日誌檔案，直到不再超出限制。")
```

##### 「timezone」 `[string]`
- 用於指定要使用的時區（例如，Africa/Cairo、America/New_York、Asia/Tokyo、Australia/Perth、Europe/Berlin、Pacific/Guam 等）。指定「SYSTEM」可讓 PHP 自動為您處理。

```
timezone
├─SYSTEM ("使用系統預設時區。")
├─UTC ("UTC")
└─…其他
```

##### 「time_offset」 `[int]`
- 時區偏移量，以分鐘為單位。

##### 「time_format」 `[string]`
- phpMussel 使用的日期/時間表示格式。可根據請求新增其他選項。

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
└─…其他
```

__*佔位符 – 解釋 – 基於 2024-04-30T18:27:49+08:00 的範例。*__<br />
`{yyyy}` – 年份 – 例如，2024。<br />
`{yy}` – 縮寫年份 – 例如，24。<br />
`{Mon}` – 月份的縮寫名稱（英文） – 例如，Apr。<br />
`{mm}` – 帶前導零的月份 – 例如，04。<br />
`{m}` – 月份數 – 例如，4。<br />
`{Day}` – 星期幾的縮寫名稱（英文） – 例如，Tue。<br />
`{dd}` – 帶前導零的日 – 例如，30。<br />
`{d}` – 日 – 例如，30。<br />
`{hh}` – 帶前導零的小時（使用 24 小時制） – 例如，18。<br />
`{h}` – 小時（使用 24 小時制） – 例如，18。<br />
`{ii}` – 帶前導零的分鐘 – 例如，27。<br />
`{i}` – 分鐘 – 例如，27。<br />
`{ss}` – 帶前導零的秒 – 例如，49。<br />
`{s}` – 秒 – 例如，49。<br />
`{tz}` – 時區（不含冒號） – 例如，+0800。<br />
`{t:z}` – 時區（附冒號） – 例如，+08:00。

##### 「ipaddr」 `[string]`
- 應從哪裡取得連線請求的 IP 位址？對 Cloudflare 等服務有用。預設值 = REMOTE_ADDR。警告：除非您了解這樣做的後果，否則請勿變更此項！

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (預設)")
└─…其他
```

另請參閱：
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid forwarded_for configuration directive](https://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### 「delete_on_sight」 `[bool]`
- 啟用此指令將指示指令碼立即嘗試刪除任何被掃描到的、符合任何偵測標準（無論是否透過特徵碼或其他方式）的上傳檔案。被判定為「乾淨」的檔案不會被處理。對於壓縮檔，整個壓縮檔將被刪除，無論違規檔案是否只是壓縮檔內多個檔案中的一個。對於檔案上傳掃描，通常無需啟用此指令，因為通常情況下，PHP 在執行結束後會自動清除其快取內容，這意味著除非檔案已被移動、複製或刪除，否則透過 PHP 上傳到伺服器的檔案通常會被刪除。此處新增此指令，是為了給那些 PHP 副本可能不總是按預期方式運作的使用者提供額外的安全措施。False（假） = 掃描後保留檔案【預設】；True（真） = 掃描後，若檔案不乾淨則立即刪除。

##### 「lang」 `[string]`
- 指定 phpMussel 的預設語言。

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

##### 「lang_override」 `[bool]`
- 盡可能根據 HTTP_ACCEPT_LANGUAGE 進行在地化？True（真） = 是【預設】；False（假） = 否。

##### 「scan_cache_expiry」 `[int]`
- phpMussel 應快取掃描結果多長時間？該值為快取掃描結果的秒數。預設為 21600 秒（6 小時）；值為 0 將停用掃描結果快取。

##### 「maintenance_mode」 `[bool]`
- 啟用維護模式？True（真） = 是；False（假） = 否【預設】。除前端外，停用所有功能。有時在更新 CMS、框架等時會很有用。

##### 「statistics」 `[bool]`
- 追蹤 phpMussel 使用情況統計？True（真） = 是；False（假） = 否【預設】。

##### 「hide_version」 `[bool]`
- 從日誌和頁面輸出中隱藏版本資訊嗎？True（真） = 是；False（假） = 否【預設】。

##### 「disabled_channels」 `[string]`
- 此選項可用於阻止 phpMussel 在傳送請求時使用特定通道。

```
disabled_channels
├─GitHub ("GitHub")
├─BitBucket ("BitBucket")
├─VirusTotal_HTTPS ("VirusTotal (HTTPS)")
└─VirusTotal_HTTP ("VirusTotal (HTTP)")
```

##### 「request_proxy」 `[string]`
- 如果您希望透過代理傳送出站請求，請在此處指定該代理。否則，請留空。

##### 「request_proxyauth」 `[string]`
- 如果透過代理傳送出站請求，且該代理需要使用者名稱和密碼，請在此處指定該使用者名稱和密碼（例如，`user:pass`）。否則，請留空。

##### 「default_timeout」 `[int]`
- 用於外部請求的預設逾時？預設 = 12 秒。

#### 「signatures」（類別）
特徵碼、特徵碼檔案等的設定。

##### 「active」 `[string]`
- 作用中特徵碼檔案的清單，以逗號分隔。注意：必須先安裝特徵碼檔案，才能啟用它們。為使測試檔案正常運作，必須安裝並啟用特徵碼檔案。

##### 「fail_silently」 `[bool]`
- phpMussel 是否應在特徵碼檔案缺失或損壞時回報？如果停用 `fail_silently`，缺失和損壞的檔案將在掃描時回報；如果啟用 `fail_silently`，缺失和損壞的檔案將被忽略，掃描會將這些檔案回報為沒有問題。通常應保持此項不變，除非您遇到當機或類似問題。False（假） = 停用；True（真） = 啟用【預設】。

##### 「fail_extensions_silently」 `[bool]`
- phpMussel 是否應在擴充功能缺失時回報？如果停用 `fail_extensions_silently`，缺失的擴充功能將在掃描時回報；如果啟用 `fail_extensions_silently`，缺失的擴充功能將被忽略，掃描會將這些檔案回報為沒有問題。停用此指令可能會提高安全性，但也可能導致誤報增加。False（假） = 停用；True（真） = 啟用【預設】。

##### 「detect_adware」 `[bool]`
- phpMussel 是否應解析特徵碼來偵測廣告軟體？False（假） = 否；True（真） = 是【預設】。

##### 「detect_joke_hoax」 `[bool]`
- phpMussel 是否應解析特徵碼來偵測玩笑/惡作劇類惡意軟體/病毒？False（假） = 否；True（真） = 是【預設】。

##### 「detect_pua_pup」 `[bool]`
- phpMussel 是否應解析特徵碼來偵測 PUA/PUP？False（假） = 否；True（真） = 是【預設】。

##### 「detect_packer_packed」 `[bool]`
- phpMussel 是否應解析特徵碼來偵測加殼程式和已加殼資料？False（假） = 否；True（真） = 是【預設】。

##### 「detect_shell」 `[bool]`
- phpMussel 是否應解析特徵碼來偵測 Shell 指令碼？False（假） = 否；True（真） = 是【預設】。

##### 「detect_deface」 `[bool]`
- phpMussel 是否應解析特徵碼來偵測網頁竄改和竄改者？False（假） = 否；True（真） = 是【預設】。

##### 「detect_encryption」 `[bool]`
- phpMussel 是否應偵測並阻止加密檔案？False（假） = 否；True（真） = 是【預設】。

##### 「heuristic_threshold」 `[int]`
- 有些 phpMussel 特徵碼旨在識別檔案中可疑且可能惡意的指標，其本身並不直接將這些檔案判定為惡意。這個「閾值」值告訴 phpMussel 在將這些檔案標記為惡意之前所允許的最大權重。在此上下文中，權重的定義是所識別出的可疑且可能惡意指標的總數。預設情況下，此值將設為 3。較低的值通常會導致誤報出現得更頻繁，但能標記出更多惡意檔案；較高的值通常會使誤報更少，但標記出的惡意檔案也更少。通常最好將此值保持為預設值，除非您遇到與之相關的問題。

#### 「files」（類別）
掃描時如何處理檔案的具體細節。

##### 「filesize_limit」 `[string]`
- 檔案大小限制，單位為 KB。65536 = 64MB【預設】；0 = 無限制（始終列入灰名單）。可接受任何（正）數值。當您的 PHP 設定限制了一個處理程序可佔用的記憶體量，或您的 PHP 設定限制了上傳檔案的大小時，此設定可能會很有用。

##### 「filesize_response」 `[bool]`
- 如何處理超過檔案大小限制的檔案（如果存在限制）。False（假） = 白名單；True（真） = 黑名單【預設】。

##### 「filetype_whitelist」 `[string]`
- 白名單：

__運作方式。__ 如果您的系統只允許上傳特定類型的檔案，或者明確拒絕某些類型的檔案，那麼在白名單、黑名單和灰名單中指定這些檔案類型，可以讓指令碼跳過某些檔案類型，從而提高掃描速度。格式為 CSV（逗號分隔值）。<br /><br />__處理邏輯順序。__ 如果檔案類型在白名單中，則不掃描也不阻止該檔案，並且不將該檔案與黑名單或灰名單進行比對。如果檔案類型在黑名單中，則不掃描該檔案，但仍然阻止它，並且不將該檔案與灰名單進行比對。如果灰名單為空，或者灰名單不為空且該檔案類型在灰名單中，則照常掃描該檔案，並根據掃描結果決定是否阻止它；但如果灰名單不為空且該檔案類型不在灰名單中，則將該檔案視為在黑名單中，因此不掃描它，但仍然阻止它。

##### 「filetype_blacklist」 `[string]`
- 黑名單：

__運作方式。__ 如果您的系統只允許上傳特定類型的檔案，或者明確拒絕某些類型的檔案，那麼在白名單、黑名單和灰名單中指定這些檔案類型，可以讓指令碼跳過某些檔案類型，從而提高掃描速度。格式為 CSV（逗號分隔值）。<br /><br />__處理邏輯順序。__ 如果檔案類型在白名單中，則不掃描也不阻止該檔案，並且不將該檔案與黑名單或灰名單進行比對。如果檔案類型在黑名單中，則不掃描該檔案，但仍然阻止它，並且不將該檔案與灰名單進行比對。如果灰名單為空，或者灰名單不為空且該檔案類型在灰名單中，則照常掃描該檔案，並根據掃描結果決定是否阻止它；但如果灰名單不為空且該檔案類型不在灰名單中，則將該檔案視為在黑名單中，因此不掃描它，但仍然阻止它。

##### 「filetype_greylist」 `[string]`
- 灰名單：

__運作方式。__ 如果您的系統只允許上傳特定類型的檔案，或者明確拒絕某些類型的檔案，那麼在白名單、黑名單和灰名單中指定這些檔案類型，可以讓指令碼跳過某些檔案類型，從而提高掃描速度。格式為 CSV（逗號分隔值）。<br /><br />__處理邏輯順序。__ 如果檔案類型在白名單中，則不掃描也不阻止該檔案，並且不將該檔案與黑名單或灰名單進行比對。如果檔案類型在黑名單中，則不掃描該檔案，但仍然阻止它，並且不將該檔案與灰名單進行比對。如果灰名單為空，或者灰名單不為空且該檔案類型在灰名單中，則照常掃描該檔案，並根據掃描結果決定是否阻止它；但如果灰名單不為空且該檔案類型不在灰名單中，則將該檔案視為在黑名單中，因此不掃描它，但仍然阻止它。

##### 「check_archives」 `[bool]`
- 嘗試檢查壓縮檔的內容嗎？False（假） = 不檢查；True（真） = 檢查【預設】。支援：7Z/7ZIP、AAR、APK、AR/DEB、BZ/BZIP2、CAB、EAR、GZ/GZIP、ISO、JAR、LHA/LZH、LZF、LZMA、PHAR、RAR、TAR、TBZ、TGZ、TXZ、TZST、WAR、XZ、Z、ZIP、ZSTD。

##### 「filesize_archives」 `[bool]`
- 將檔案大小黑名單/白名單沿用到壓縮檔內容嗎？False（假） = 否（僅將所有內容列入灰名單）；True（真） = 是【預設】。

##### 「filetype_archives」 `[bool]`
- 將檔案類型黑名單/白名單沿用到壓縮檔內容嗎？False（假） = 否（僅將所有內容列入灰名單）【預設】；True（真） = 是。

##### 「max_recursion」 `[int]`
- 壓縮檔的最大遞迴深度限制。預設 = 3。

##### 「block_encrypted_archives」 `[bool]`
- 偵測並封鎖加密封存檔及其他加密容器（例如受密碼保護的 PDF 文件與 Microsoft Office 文件）？由於 phpMussel 無法掃描加密壓縮檔或容器的內容，攻擊者可能會利用加密來嘗試繞過 phpMussel、防毒掃描程式及其他此類防護措施。封鎖這些項目可能有助於降低此類風險。若未遭到阻擋，掃描結果會顯示為僅部分完成。False（假） = 否；True（真） = 是【預設】。

##### 「max_files_in_archives」 `[int]`
- 在中斷掃描之前，從壓縮檔內掃描的最大檔案數。預設 = 0（無上限）。

##### 「max_decompressed_entry_size」 `[string]`
- 當 phpMussel 掃描壓縮檔案（例如 GZ、BZ、XZ、Zstandard、LZMA、Z 和 LZF）、壓縮檔（例如 ZIP、RAR、7Z、CAB、ISO、LHA、PHAR 和 AR）內的檔案以及 PDF 文件或 OLE 複合檔案（例如舊版 Microsoft Office 文件）時，單一內容項目經解壓縮或解碼後所能達到的最大大小。TAR 封存檔不受影響，因為其中的內容並未經過壓縮。超過此大小的內容將在此處被截斷。預設值 = 32MB。設定為 0 或更小的值將恢復為預設值（刻意不提供「無限制」選項，是因為這會讓 phpMussel 暴露於「解壓縮炸彈」攻擊之中）。由於掃描過程所需的記憶體量約為待掃描資料量的數倍，因此——如同 scannable_threshold 設定——此數值不應超過分配給 PHP 記憶體總量的五分之一左右（若 PHP 可用的記憶體不足，phpMussel 會自動調降此限制）。此數值不應超過總大小上限。

##### 「max_decompressed_total_size」 `[string]`
- 當 phpMussel 掃描單一壓縮檔（例如 ZIP、RAR、7Z、CAB、ISO、LHA、PHAR 或 AR）、PDF 文件或 OLE 複合檔案（例如舊版 Microsoft Office 文件）時，從該檔案中提取出的所有內容，在解壓縮或解碼後，其合計大小的上限。一旦達到此大小，後續內容將不再被擷取。預設值 = 128MB。數值為零或更小，將會還原為預設值。此指令旨在防止小型檔案在解碼時耗用過多記憶體。就像項目大小限制一樣，當 PHP 可用記憶體不足時，它會自動縮減。

##### 「chameleon_from_php」 `[bool]`
- 在既不是 PHP 檔案也不是可識別壓縮檔的檔案中搜尋 PHP 標頭。False（假） = 關閉；True（真） = 開啟。

##### 「can_contain_php_file_extensions」 `[string]`
- 允許包含 PHP 程式碼的副檔名清單，以逗號分隔。如果啟用了 PHP 變色龍攻擊偵測，則包含 PHP 程式碼但其副檔名不在此清單中的檔案，將被偵測為 PHP 變色龍攻擊。

##### 「chameleon_from_exe」 `[bool]`
- 在既不是可執行檔也不是可識別壓縮檔的檔案中搜尋可執行檔標頭，並搜尋標頭不正確的可執行檔。False（假） = 關閉；True（真） = 開啟。

##### 「chameleon_to_archive」 `[bool]`
- 偵測壓縮檔和壓縮檔案中不正確的標頭。支援：7Z/7ZIP、AAR、APK、AR/DEB、BZ/BZIP2、CAB、EAR、GZ/GZIP、JAR、LHA/LZH、LZ4、LZIP、RAR、TBZ、TGZ、TXZ、TZST、WAR、XZ、ZIP、ZSTD。False（假） = 關閉；True（真） = 開啟。

##### 「chameleon_to_doc」 `[bool]`
- 搜尋標頭不正確的辦公文件。支援：DOC、DOCM、DOCX、DOT、DOTM、DOTX、ODF、ODG、ODP、ODS、ODT、OTG、OTP、OTS、OTT、POT、POTM、POTX、PPA、PPAM、PPS、PPSM、PPSX、PPT、PPTM、PPTX、SLDM、SLDX、WIZ、XLA、XLAM、XLM、XLS、XLSB、XLSM、XLSX、XLT、XLTM、XLTX、XLW。False（假） = 關閉；True（真） = 開啟。

##### 「chameleon_to_img」 `[bool]`
- 搜尋標頭不正確的圖片。支援：BMP、DIB、PNG、GIF、JPEG、JPG、XCF、PSD、PDD、WEBP。False（假） = 關閉；True（真） = 開啟。

##### 「chameleon_to_pdf」 `[bool]`
- 搜尋標頭不正確的 PDF 檔案。False（假） = 關閉；True（真） = 開啟。

##### 「archive_file_extensions」 `[string]`
- 可識別的壓縮檔副檔名（格式為 CSV；僅應在出現問題時才增刪；不必要的刪除可能導致壓縮檔檔案出現誤報，而不必要的新增則實質上會把您所新增的副檔名從針對攻擊的偵測中列入白名單；修改時請務必謹慎；另請注意，這不會影響哪些壓縮檔可以在內容層面進行分析）。預設清單列出了大多數系統和 CMS 中最常用的格式，但有意不追求全面。

##### 「block_control_characters」 `[bool]`
- 阻止任何包含控制字元（換行符除外）的檔案嗎？如果您__*僅*__上傳純文字，則可啟用此選項，為系統提供額外保護。但是，如果您上傳的是純文字以外的任何內容，啟用此選項可能會導致誤報。False（假） = 不阻止【預設】；True（真） = 阻止。

##### 「corrupted_exe」 `[bool]`
- 損壞的檔案與剖析錯誤。False（假） = 忽略；True（真） = 阻止【預設】。偵測並阻止可能已損壞的 PE（可攜式執行檔）嗎？通常（但並非總是），當 PE 檔案的某些部分損壞或無法正確剖析時，這可能表示存在病毒感染。大多數防毒程式用於偵測 PE 檔案中病毒的處理程序需要以特定方式剖析這些檔案，如果病毒作者意識到這一點，就會特意設法阻止，以便讓他們的病毒保持不被偵測到。

##### 「decode_threshold」 `[string]`
- 偵測解碼命令時應檢查的原始資料長度閾值（以防掃描時出現任何明顯的效能問題）。預設 = 512KB。值為零或空將停用該閾值（移除基於檔案大小的此類限制）。

##### 「scannable_threshold」 `[string]`
- phpMussel 被允許讀取和掃描的原始資料長度閾值（以防掃描時出現任何明顯的效能問題）。預設 = 32MB。值為零或空將停用該閾值。通常，此值不應小於您希望並預期伺服器或網站接收的上傳檔案的平均大小，不應大於 `filesize_limit` 指令，也不應大於透過「php.ini」設定檔授予 PHP 的總可用記憶體分配的大約五分之一。此指令旨在防止 phpMussel 佔用過多記憶體（否則會導致其無法成功掃描超過某一大小的檔案）。

##### 「allow_leading_trailing_dots」 `[bool]`
- 允許檔案名稱中使用前導點和尾隨點嗎？這有時可用於隱藏檔案，或誘使某些系統允許目錄遍歷。False（假） = 不允許【預設】；True（真） = 允許。

##### 「block_macros」 `[bool]`
- 嘗試阻止任何包含巨集的檔案嗎？某些類型的文件與試算表可能包含可執行巨集，從而構成危險的潛在惡意軟體向量。False（假） = 不阻止【預設】；True（真） = 阻止。

##### 「only_allow_images」 `[bool]`
- 設為 true 時，掃描程式遇到的任何非圖片檔案都將被立即標記，而不會被掃描。在某些情況下，這有助於縮短完成掃描所需的時間。預設設為 false。

##### 「entropy_limit」 `[float]`
- 使用正規化資料的特徵碼的熵限制（預設為 7.7）。在此上下文中，熵定義為被掃描檔案內容的夏農熵。當熵限制和熵檔案大小限制均被超出時，為降低誤報風險，部分使用正規化資料的特徵碼將被忽略。

##### 「entropy_filesize_limit」 `[string]`
- 使用正規化資料的特徵碼的熵檔案大小限制（預設為 256KB）。當熵限制和熵檔案大小限制均被超出時，為降低誤報風險，部分使用正規化資料的特徵碼將被忽略。

#### 「quarantine」（類別）
隔離區的設定。

##### 「quarantine_key」 `[string]`
- 如果希望 phpMussel 隔離被阻止的檔案上傳，這是可以做到的。只是希望保護自己的網站或主機環境、對深入分析被標記的可疑上傳檔案並不感興趣的一般使用者，應保持此功能處於停用狀態；而任何希望進一步分析被標記的可疑上傳檔案（用於惡意軟體研究或類似目的）的使用者，則應啟用此功能。對被標記的可疑上傳檔案進行隔離，有時還能協助偵錯誤報——如果誤報對您來說經常發生的話。要停用隔離功能，只需將 `quarantine_key` 指令留空，或在其內容尚不為空時清除其內容即可。要啟用隔離功能，請在該指令中輸入某個值。`quarantine_key` 是隔離功能的一項重要安全特性，其作用是防止隔離功能被潛在攻擊者利用，並防止隔離區中儲存的資料被意外執行。`quarantine_key` 應像對待密碼一樣對待：越長越好，並嚴加保管。為獲得最佳效果，請與 `delete_on_sight` 配合使用。

##### 「quarantine_max_filesize」 `[string]`
- 允許隔離的檔案的最大大小。大於所指定值的檔案將不會被隔離。此指令很重要，因為它可以加大潛在攻擊者向您的隔離區灌入不需要的資料的難度，而這類灌入可能會在您的託管服務上造成資料用量失控。預設值 = 2MB。

##### 「quarantine_max_usage」 `[string]`
- 允許隔離區使用的最大記憶體量。如果隔離區使用的總記憶體達到此值，將刪除最舊的隔離檔案，直到已用總記憶體不再達到此值。此指令很重要，因為它可以加大潛在攻擊者向您的隔離區灌入不需要的資料的難度，而這類灌入可能會在您的託管服務上造成資料用量失控。預設值 = 64MB。

##### 「quarantine_max_files」 `[int]`
- 隔離區中允許存在的最大檔案數。當向隔離區新增檔案時，如果超過此數量，舊檔案將被刪除，直到剩餘檔案數不再超過此數量。預設值 = 100。

#### 「virustotal」（類別）
VirusTotal 整合的設定。

##### 「vt_public_api_key」 `[string]`
- 可選地，phpMussel 可以使用 VirusTotal API 掃描檔案，以此大幅提高針對病毒、木馬、惡意軟體及其他威脅的防護水準。預設情況下，使用 VirusTotal API 掃描檔案的功能處於停用狀態。要啟用它，需要來自 VirusTotal 的 API 金鑰。鑑於這可以為您帶來顯著的好處，我強烈建議您啟用它。但請注意，要使用 VirusTotal API，您__*必須*__同意其服務條款，並且__*必須*__遵守 VirusTotal 文件所述的所有準則！您__*不得*__使用此整合功能，除非：您已閱讀並同意 VirusTotal 及其 API 的服務條款。您已閱讀並至少理解 VirusTotal 公開 API 文件的前言（即「VirusTotal Public API v2.0」之後、「Contents」之前的所有內容）。

另請參閱：
- [Terms of Service](https://www.virustotal.com/en/about/terms-of-service/)
- [Getting started](https://developers.virustotal.com/reference)

##### 「vt_suspicion_level」 `[int]`
- 預設情況下，phpMussel 會將使用 VirusTotal API 掃描的檔案限制為它認為「可疑」的檔案。您可以透過變更 `vt_suspicion_level` 指令的值，選擇性地調整這項限制。

```
vt_suspicion_level
├─0 ("僅掃描具有啟發式權重的檔案。"):  只有當檔案產生啟發式權重時才會被掃描。啟發式權重可能來自旨在擷取與潛在感染相關的常見指紋的特徵碼——儘管這些指紋並不一定代表感染。在這種情況下，查詢可以為值得懷疑但無法提供任何確定性的結果提供第二意見。
├─1 ("掃描具有啟發式權重的檔案、可執行檔，以及可能包含可執行資料的檔案。"):  可執行檔以及可能包含可執行資料的檔案的範例包括
│ Windows PE 檔案、Linux ELF 檔案、Mach-O 檔案、DOCX 檔案、ZIP
│ 檔案等。
└─2 (掃描所有檔案。)
```

##### 「vt_weighting」 `[int]`
- phpMussel 應將使用 VirusTotal API 得到的掃描結果作為偵測結果還是作為偵測權重來套用？存在此指令的原因是：儘管使用多個引擎（如 VirusTotal 所做的那樣）掃描檔案應能提高偵測率（從而捕獲更多惡意檔案），但同時也可能導致更多誤報；因此，在某些情況下，將掃描結果用作信賴分數、而非用作確定性結論，可能更好。如果使用值 0，則使用 VirusTotal API 得到的掃描結果將作為偵測結果來套用，因此，如果 VirusTotal 使用的任何引擎將正在掃描的檔案標記為惡意，phpMussel 就會將該檔案視為惡意。如果使用任何其他值，則使用 VirusTotal API 得到的掃描結果將作為偵測權重來套用，因此，VirusTotal 使用的引擎中，將正在掃描的檔案標記為惡意的引擎數量，將作為 phpMussel 是否應將正在掃描的檔案視為惡意的信賴分數（或偵測權重）（所使用的值將代表被視為惡意所需的最低信賴分數或權重）。預設使用值 0。

##### 「vt_quota_rate」 `[int]`
- 根據 VirusTotal API 文件所述，「在任何給定的 1 分鐘時間範圍內，它最多只能發起任意性質的 4 次請求。如果您執行 honeyclient、蜜罐或任何其他自動化程式，向 VirusTotal 提供資源而不僅僅是取得報告，則您有權獲得更高的請求速率配額」。預設情況下，phpMussel 會嚴格遵守這些限制；但由於這些速率配額可能會被提高，因此提供了這兩條指令，供您指示 phpMussel 應遵守何種限制。除非您已收到相關指示，否則不建議您提高這些值；但是，如果您遇到與達到速率配額相關的問題，降低這些值__*可能*__有時會有助於您處理這些問題。您的速率限制按 `vt_quota_rate` 次任意性質的請求（在任何給定的 `vt_quota_time` 分鐘時間範圍內）來確定。

##### 「vt_quota_time」 `[int]`
- （參見上方的說明）。

#### 「urlscanner」（類別）
URL 掃描器的設定。

##### 「google_api_key」 `[string]`
- 當定義了必要的 API 金鑰時，啟用對 Google Safe Browsing API 的查詢。

另請參閱：
- [Google API Console](https://console.developers.google.com/)

##### 「maximum_api_lookups」 `[int]`
- 每次個別掃描迭代中所允許執行的最大 API 查詢數。由於每次額外的 API 查詢都會增加完成每次掃描迭代所需的總時間，您可能希望設定一個限制以加快整體掃描流程。當設為 0 時，將不套用此類最大允許數量。預設設為 10。

##### 「maximum_api_lookups_response」 `[bool]`
- 如果超出所允許的最大 API 查詢數，該怎麼辦？False（假） = 不做任何事（繼續處理）【預設】；True（真） = 標記/阻止該檔案。

##### 「cache_time」 `[int]`
- API 查詢的結果應快取多長時間（以秒為單位）？預設值為 3600 秒（1 小時）。

#### 「legal」（類別）
法律要求的設定。

##### 「pseudonymise_ip_addresses」 `[bool]`
- 記錄日誌時是否對 IP 位址進行假名化處理？True（真） = 是【預設】；False（假） = 否。

##### 「privacy_policy」 `[string]`
- 要在任何生成的頁面頁尾中顯示的相關隱私權政策的網址。請指定一個 URL，或留空以停用。

#### 「supplementary_cache_options」（類別）
補充快取選項。注意：變更這些值可能會使您登出。

##### 「prefix」 `[string]`
- 此處指定的值將被前置到所有快取項目的鍵上。預設值 = 「phpMussel_」。當同一台伺服器上存在多個安裝時，這對於使它們的快取彼此隔離會很有用。

##### 「enable_apcu」 `[bool]`
- 指定是否嘗試使用 APCu 進行快取。預設值 = True。

##### 「enable_memcached」 `[bool]`
- 指定是否嘗試使用 Memcached 進行快取。預設值 = False。

##### 「enable_redis」 `[bool]`
- 指定是否嘗試使用 Redis 進行快取。預設值 = False。

##### 「enable_pdo」 `[bool]`
- 指定是否嘗試使用 PDO 進行快取。預設值 = False。

##### 「memcached_host」 `[string]`
- Memcached 主機值。預設值 = localhost。

##### 「memcached_port」 `[int]`
- Memcached 連接埠值。預設值 = 「11211」。

##### 「redis_host」 `[string]`
- Redis 主機值。預設值 = localhost。

##### 「redis_port」 `[int]`
- Redis 連接埠值。預設值 = 「6379」。

##### 「redis_timeout」 `[float]`
- Redis 逾時值。預設值 = 「2.5」。

##### 「redis_database_number」 `[int]`
- Redis 資料庫編號。預設值 = 0。注意：在 Redis Cluster 中不能使用 0 以外的值。

##### 「pdo_dsn」 `[string]`
- PDO DSN 值。預設值 = 「mysql:dbname=phpmussel;host=localhost;port=3306」。

__常見問題。__ *<a href="https://github.com/phpMussel/Docs/blob/master/readme.zh-Hant.md#user-content-HOW_TO_USE_PDO" hreflang="zh-Hant">「PDO DSN」是什麼？如何將 PDO 與 phpMussel 一起使用？</a>*

##### 「pdo_username」 `[string]`
- PDO 使用者名稱。

##### 「pdo_password」 `[string]`
- PDO 密碼。

#### 「frontend」（類別）
前端設定。

##### 「frontend_log」 `[string]`
- 用於記錄前端登入嘗試的檔案。請指定一個檔案名稱，或留空以停用。

有用提示：您可以使用時間格式佔位符，將日期/時間資訊附加到日誌檔案名稱中。可用的時間格式佔位符顯示在<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>處。

##### 「max_login_attempts」 `[int]`
- 前端登入嘗試的最大次數。預設值 = 5。

##### 「numbers」 `[string]`
- 您希望如何顯示數字？請選擇在您看來最正確的範例。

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

##### 「default_algo」 `[string]`
- 定義今後所有密碼和會話要使用的演算法。

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### 「theme」 `[string]`
- 用於前端的主題。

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
└─…其他
```

##### 「theme_mode」 `[string]`
- 用於前端主題的模式。

```
theme_mode
├─normal ("正常")
└─inverted ("反向")
```

##### 「magnification」 `[float]`
- 字型放大。預設值 = 1。

##### 「custom_header」 `[string]`
- 在所有前端頁面的最開頭以 HTML 形式插入。如果您想在所有此類頁面中包含網站標誌、個人化頁首、指令碼或類似內容，這會很有用。

##### 「custom_footer」 `[string]`
- 在所有前端頁面的最底部以 HTML 形式插入。如果您想在所有此類頁面中包含法律聲明、聯絡連結、業務資訊或類似內容，這會很有用。

#### 「web」（類別）
上傳處理常式的設定。

##### 「uploads_log」 `[string]`
- 所有被阻止的上傳應記錄到的位置。請指定一個檔案名稱，或留空以停用此功能。

有用提示：您可以使用時間格式佔位符，將日期/時間資訊附加到日誌檔案名稱中。可用的時間格式佔位符顯示在<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>處。

##### 「forbid_on_block」 `[bool]`
- phpMussel 是否應傳送帶有檔案上傳被阻止訊息的 `403` 標頭，還是沿用通常的 `200 OK`？False（假） = 否（`200`）；True（真） = 是（`403`）【預設】。

##### 「unsupported_media_type_header」 `[bool]`
- 當上傳因檔案類型被列入黑名單而被阻止時，phpMussel 是否應傳送 `415` 標頭？當設為 true（真）時，此設定將取代 `forbid_on_block`。False（假） = 否【預設】；True（真） = 是。

##### 「max_uploads」 `[int]`
- 在掃描上傳內容時，phpMussel 在中斷掃描並告知使用者其一次上傳了過多檔案之前，所允許掃描的最大檔案數量！此設定可針對一種理論上的攻擊提供防護：攻擊者試圖透過使 phpMussel 超載、進而讓 PHP 行程減速直至幾乎停滯，來對您的系統或 CMS 實施 DDoS。建議值：10。您或許希望根據硬體的速度調高或調低此數值。請注意，此數值並不考慮也不包含壓縮檔的內容。

##### 「ignore_upload_errors」 `[bool]`
- 通常應停用此指令，除非在您的特定系統上，phpMussel 的正常功能需要它。正常情況下，當此指令處於停用狀態時，如果 phpMussel 偵測到 `$_FILES` 陣列() 中存在元素，它會嘗試對相應元素所代表的檔案啟動掃描；如果這些元素為空或空白，phpMussel 將傳回一則錯誤訊息。這是 phpMussel 的正確行為。然而，對某些 CMS 而言，`$_FILES` 中的空元素可能是這些 CMS 自身正常行為的結果，或者在沒有錯誤時也可能回報錯誤，在這種情況下，phpMussel 的正常行為會干擾這些 CMS 的正常行為。如果您遇到這種情況，啟用此選項將指示 phpMussel 不嘗試對這類空元素啟動掃描、發現時忽略它們，並且不傳回任何相關錯誤訊息，從而允許頁面請求繼續進行。False（假） = 關閉；True（真） = 開啟。

##### 「theme」 `[string]`
- 用於阻止事件的主題。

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
└─…其他
```

##### 「theme_mode」 `[string]`
- 用於阻止事件的主題模式。

```
theme_mode
├─normal ("正常")
└─inverted ("反向")
```

##### 「magnification」 `[float]`
- 字型放大。預設值 = 1。

##### 「custom_header」 `[string]`
- 在所有「上傳被拒絕」頁面的最開頭以 HTML 形式插入。如果您想在所有此類頁面上加入網站標誌、個人化頁首、指令碼或類似內容，這會很有用。

##### 「custom_footer」 `[string]`
- 在所有「上傳被拒絕」頁面的最底部以 HTML 形式插入。如果您想在所有此類頁面上加入法律聲明、聯絡連結、業務資訊或類似內容，這會很有用。

#### 「phpmailer」（類別）
PHPMailer 設定（用於雙因素驗證和電子郵件通知）。

##### 「event_log」 `[string]`
- 用於記錄與 PHPMailer 相關的所有事件的檔案。請指定一個檔案名稱，或留空以停用。

有用提示：您可以使用時間格式佔位符，將日期/時間資訊附加到日誌檔案名稱中。可用的時間格式佔位符顯示在<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>處。

##### 「enable_two_factor」 `[bool]`
- 此指令決定是否對前端帳戶使用 2FA。

##### 「enable_notifications」 `[string]`
- 如果要在上傳被阻止時透過電子郵件收到通知，請在此處指定收件人的電子郵件地址。

##### 「skip_auth_process」 `[bool]`
- 將此指令設為 `true` 會指示 PHPMailer 跳過透過 SMTP 傳送電子郵件時通常會發生的正常驗證過程。應當避免這樣做，因為跳過此過程可能會使外寄電子郵件暴露在 MITM 攻擊之下；但在此過程導致 PHPMailer 無法連接到 SMTP 伺服器的情況下，可能有必要這樣做。

##### 「host」 `[string]`
- 用於外寄電子郵件的 SMTP 主機。

##### 「port」 `[int]`
- 用於外寄電子郵件的連接埠號。預設 = 587。

##### 「smtp_secure」 `[string]`
- 透過 SMTP 傳送電子郵件時使用的通訊協定（TLS 或 SSL）。

```
smtp_secure
├─default ("-")
├─tls ("TLS")
└─ssl ("SSL")
```

##### 「smtp_auth」 `[bool]`
- 此指令決定是否對 SMTP 工作階段進行驗證（通常無需變更）。

##### 「username」 `[string]`
- 透過 SMTP 傳送電子郵件時使用的使用者名稱。

##### 「password」 `[string]`
- 透過 SMTP 傳送電子郵件時使用的密碼。

##### 「set_from_address」 `[string]`
- 透過 SMTP 傳送電子郵件時使用的寄件人地址。

##### 「set_from_name」 `[string]`
- 透過 SMTP 傳送電子郵件時使用的寄件人名稱。

##### 「add_reply_to_address」 `[string]`
- 透過 SMTP 傳送電子郵件時使用的回覆地址。

##### 「add_reply_to_name」 `[string]`
- 透過 SMTP 傳送電子郵件時使用的回覆名稱。

---


### 6. <a name="SECTION6"></a>特徵碼格式

phpMussel 特徵碼檔案的前 9 個位元組（`[x0-x8]`）是 `phpMussel`，它充當「魔術數字」，用於將這些檔案識別為特徵碼檔案（這有助於防止 phpMussel 誤將不是特徵碼檔案的檔案當作特徵碼檔案使用）。下一個位元組（`[x9]`）識別特徵碼檔案的類型；phpMussel 必須知道這一類型，才能正確解讀該特徵碼檔案。可識別以下類型的特徵碼檔案：

類型 | 位元組 | 說明
---|---|---
`General_Command_Detections` | `0?` | 用於 CSV（逗號分隔值）特徵碼檔案。值（特徵碼）是要在檔案中尋找的十六進位編碼字串。這裡的特徵碼沒有名稱或其他詳細資訊（只有要偵測的字串）。
`Filename` | `1?` | 用於檔案名特徵碼。
`Hash` | `2?` | 用於雜湊特徵碼。
`Standard` | `3?` | 用於直接處理檔案內容的特徵碼檔案。
`Standard_RegEx` | `4?` | 用於直接處理檔案內容的特徵碼檔案。特徵碼可以包含正規表示式。
`Normalised` | `5?` | 用於處理 ANSI 正規化檔案內容的特徵碼檔案。
`Normalised_RegEx` | `6?` | 用於處理 ANSI 正規化檔案內容的特徵碼檔案。特徵碼可以包含正規表示式。
`HTML` | `7?` | 用於處理 HTML 正規化檔案內容的特徵碼檔案。
`HTML_RegEx` | `8?` | 用於處理 HTML 正規化檔案內容的特徵碼檔案。特徵碼可以包含正規表示式。
`PE_Extended` | `9?` | 用於處理 PE 中繼資料（PE 節中繼資料除外）的特徵碼檔案。
`PE_Sectional` | `A?` | 用於處理 PE 節中繼資料的特徵碼檔案。
`Complex_Extended` | `B?` | 用於處理基於 phpMussel 產生的擴充中繼資料的各種規則的特徵碼檔案。
`URL_Scanner` | `C?` | 用於處理 URL 的特徵碼檔案。

下一個位元組 `[x10]` 是換行符 `[0A]`，標誌 phpMussel 特徵碼檔案標頭的結束。

此後每個非空行都是一條特徵碼或規則。每條特徵碼或規則佔一行。下文介紹受支援的特徵碼格式。

#### *檔案名特徵碼*
所有檔案名特徵碼都遵循以下格式：

`NAME:FNRX`

其中 `NAME` 是引用該特徵碼時使用的名稱，`FNRX` 是用於比對檔案名的正規表示式（未編碼）。

#### *雜湊特徵碼*
所有雜湊特徵碼都遵循以下格式：

`HASH:FILESIZE:NAME`

其中 `HASH` 是整個檔案的雜湊值（通常為 MD5、SHA1 或 SHA256），`FILESIZE` 是該檔案的大小總計，`NAME` 是引用該特徵碼時使用的名稱。

#### *PE 區段特徵碼*
所有 PE 區段特徵碼都遵循以下格式：

`SIZE:HASH:NAME`

其中 `HASH` 是 PE 檔案某個區段的 MD5 雜湊值，`SIZE` 是該區段的大小總計，`NAME` 是引用該特徵碼時使用的名稱。

#### *PE 擴充特徵碼*
所有 PE 擴充特徵碼都遵循以下格式：

`$VAR:HASH:SIZE:NAME`

其中 `$VAR` 是要比對的 PE 變數名稱，`HASH` 是該變數的 MD5 雜湊值，`SIZE` 是該變數的大小總計，`NAME` 是引用該特徵碼時使用的名稱。

#### *複雜擴充特徵碼*
複雜擴充特徵碼與其他 phpMussel 特徵碼類型差別很大：它們要比對的內容由特徵碼本身指定，並且可以同時比對多個條件。各比對條件之間以「;」分隔，每個比對條件的比對類型和比對資料之間以「:」分隔，因此這類特徵碼的格式通常類似於：

`$變數1:某些資料;$變數2:某些資料;特徵碼名稱`

可用的「比對類型」取決於處理這些特徵碼時向掃描程式公開的變數。

#### *其他所有特徵碼*
所有其他特徵碼都遵循以下格式：

`NAME:HEX:FROM:TO`

其中 `NAME` 是引用該特徵碼時使用的名稱，`HEX` 是檔案中要由該特徵碼比對的十六進位編碼片段。`FROM` 和 `TO` 是可選參數，分別表示在來源資料中要檢查的起始位置和結束位置。省略它們（或使用 `*`）時，不設任何限制，特徵碼會針對全部來源資料進行檢查。對於不包含正規表示式的特徵碼，還可以選擇使用 `>` 作為分隔符將 `HEX` 拆分為多個部分；在這種情況下，每個部分都必須按相同順序依次出現。

偏移量按特徵碼檔案所處理的資料的位元組數計算（具體取決於上面列出的類型，即檔案內容、ANSI 正規化後的檔案內容或 HTML 正規化後的檔案內容）。`FROM` 和 `TO` 可接受以下值：

值 | 適用於 | 說明
---|---|---
`*` | FROM, TO | 無限制。
`N`（非負整數） | FROM | 跳過前 N 個位元組。
`N`（非負整數） | TO | 僅檢查 N 個位元組，從 FROM 指定的起點開始（因此，TO 是 FROM 之後要檢查的位元組數，而不是從資料開頭起算的位置）。
`A` | FROM | 特徵碼必須與資料的最開頭處比對。
`Z` | TO | 特徵碼必須與資料的最末尾處比對（`A` 和 `Z` 可以組合使用）。
`SEn` | FROM | 僅檢查檔案中編號為 n 的節（從 0 開始計數），忽略 TO。
`Sn` | FROM | 從檔案中編號為 n 的節（從 0 開始計數）的開頭開始。
`Sn+N` | FROM | 從編號為 n 的節的開頭起向後偏移 N 個位元組處開始。
`SL` | FROM | 從最後一個節的開頭開始。
`SL+N` | FROM | 從最後一個節的開頭起向後偏移 N 個位元組處開始。

備註：

- 節僅存在於可移植可執行（PE）檔案中。當檔案中沒有特徵碼所引用的節時，特徵碼會針對全部資料進行檢查。
- 當 `+N` 值後面跟著的不是數字時（例如 `SL+0,4000`，其他掃描器會把第二個數字用作「最大偏移量」），只使用第一個數字，其餘部分會被忽略（特徵碼從該起始位置起向後檢查，不設最大偏移量）。
- 節的值指的是檔案在磁碟上的實際狀態，因此它們主要對直接處理檔案內容的特徵碼檔案有意義。
- 任何其他無法按數字讀取的內容都會被當作零處理。
- 對於包含正規表示式的特徵碼，`A` 和 `Z` 會分別作為資料開頭（`\A`）和資料末尾（`$`）的錨點套用。

#### *正規表示式/REGEX*
PHP 能夠理解和正確處理的正規表示式，phpMussel 及其特徵碼也應能正確理解和處理。不過，我建議在編寫基於正規表示式的新特徵碼時格外謹慎，因為如果您對所做的並不完全確定，結果可能出乎意料。如果您不確定正規表示式的解析環境，請參閱 phpMussel 原始碼。另外，請記住，所有模式（檔案名、壓縮檔中繼資料和 MD5 模式除外）都必須以十六進位編碼（當然，模式語法本身除外）！

由於模式以十六進位編碼，長串的「任意位元組」會寫成成對的任意字元，例如用 `(?:..){11060,}` 表示「至少 11060 個位元組」。PCRE（PHP 使用的正規表示式引擎）會分別編譯組中的每一次重複，並限制模式的編譯後大小，因此，重複一個組數千次的模式可能會編譯失敗（「regular expression is too large」）。無法編譯的特徵碼永遠無法比對任何內容，而且不會有任何提示。

為避免這種情況，phpMussel 在載入用於檔案內容、正規化資料和 HTML 正規化資料的正規表示式特徵碼時，會自動重寫這類重複。只要 N 為 256 或更大，完全按 `(?:..){N}`、`(?:..){N,}` 或 `(?:..){N,M}` 寫出的重複就會被重寫為編譯後體積小得多的等效形式（例如，`(?:..){11060,}` 會變成 `.{22120}(?:..)*`，而 `(?:..){400,500}` 會變成 `.{800}(?:..){0,100}`）。但有以下限制：

- 只有恰好為 `(?:..)` 的重複才會被重寫，並且僅在 2N 不超過 65535 時才會重寫（否則模式會保持原樣，仍可能編譯失敗）。
- 只有重複的必需部分（N）會被縮小。範圍的可選部分（M 減 N）不會被縮小，因此，允許數千個可選位元組的範圍仍可能編譯失敗。
- 檔案名特徵碼以及任何其他正規表示式不會被重寫。
- 編寫新特徵碼時，若要比對 N 個位元組的連續資料，請使用 `.{2N}`（而不是 `(?:..){N}`）；若要比對任意長度的連續資料，請使用 `(?:..)*`。
- 此行為僅已在 PHP 7.3 及以上版本中測試過（PHP 7.2 使用的是較舊版本的 PCRE）。

---


### 7. <a name="SECTION7"></a>已知的相容問題

#### 殺毒軟體相容性

過去，phpMussel 與某些防毒軟體廠商之間曾有過相容性問題。只要情況允許，我會用 VirusTotal 檢查最新可用的 phpMussel 程式碼庫版本，並在此記錄任何回報的問題。

我最近一次檢查（2026 年 12 月 26 日）時，沒有回報任何問題。

我不檢查特徵碼檔案、文件或其他周邊內容。其他防毒軟體在偵測特徵碼檔案時，總是會產生一些誤報。因此，如果您打算在已安裝另一套防毒軟體的電腦上安裝 phpMussel，我強烈建議將 phpMussel 的特徵碼檔案加入白名單。

*另請參閱：[相容性圖表](https://maikuolan.github.io/Compatibility-Charts/)。*

---


### 8. <a name="SECTION8"></a>常見問題（FAQ）

- [特徵碼多久更新一次？](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [我在使用 phpMussel 時遇到問題，不知道該怎麼辦！請幫忙！](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [我想將 phpMussel v3 用於早於 7.2.0 的 PHP 版本。您能幫我嗎？](#user-content-MINIMUM_PHP_VERSION_V3)
- [我可以使用單個 phpMussel 安裝來保護多個網域嗎？](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [我不想費心安裝這個並讓它與我的網站配合使用；我可以直接付錢請您全權代辦嗎？](#user-content-PAY_YOU_TO_DO_IT)
- [我可以聘請您或這個專案的任何開發者私人工作嗎？](#user-content-HIRE_FOR_PRIVATE_WORK)
- [我需要專家級的修改、自訂等；您能幫我嗎？](#user-content-SPECIALIST_MODIFICATIONS)
- [我是開發人員、網站設計師或程式設計師。我可以接受還是提供與這個專案有關的工作？](#user-content-ACCEPT_OR_OFFER_WORK)
- [我想為這個專案做出貢獻；我可以這樣做嗎？](#user-content-WANT_TO_CONTRIBUTE)
- [掃描時如何存取檔案的具體細節？](#user-content-SCAN_DEBUGGING)
- [黑名單、白名單、灰名單——它們是什麼，我該如何使用？](#user-content-BLACK_WHITE_GREY)
- [「PDO DSN」是什麼？如何能 PDO 與 phpMussel 一起使用？](#user-content-HOW_TO_USE_PDO)
- [我的上傳工具是異步的（例如使用 ajax、ajaj、json 等）。當上傳被阻止時，我看不到任何特殊訊息或警告。這是怎麼回事？](#user-content-AJAX_AJAJ_JSON)
- [phpMussel 可以檢測 EICAR 嗎？](#user-content-DETECT_EICAR)
- [phpMussel 在掃描壓縮檔和壓縮檔案時如何保護自身？](#user-content-ARCHIVE_SAFEGUARDS)
- [phpMussel 會掃描 PDF 文件和 Microsoft Office 文件中的哪些內容？](#user-content-PDF_OLE_SCANNING)

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>特徵碼多久更新一次？

更新頻率因具體特徵碼檔案而異。所有 phpMussel 特徵碼檔案的維護者通常都會盡量保持其最新，但由於我們都有其他事務和專案之外的生活，而且我們的付出沒有任何經濟補償（即報酬），因此無法保證確切的更新時間表。一般來說，只要時間允許，特徵碼就會更新。如果您願意提供協助，我們總是對此非常感謝。

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>我在使用 phpMussel 時遇到問題，不知道該怎麼辦！請幫忙！

- 您使用的是軟體的最新版本嗎？您使用的是特徵碼檔案的最新版本嗎？如果這兩個問題中任何一個的答案是否定的，請先嘗試更新所有內容，並檢查問題是否仍然存在。如果問題仍然存在，請繼續閱讀。
- 您是否已完整閱讀所有文件？如果沒有，請先閱讀。如果文件無法解決該問題，請繼續閱讀。
- 您是否查看過 **[issues 頁面](https://github.com/phpMussel/phpMussel/issues)**，看看該問題之前是否已被提及？如果已被提及，請檢查是否提供了任何建議、想法和/或解決方案，並視需要照做，以嘗試解決問題。
- 如果問題仍然存在，請在該 issues 頁面建立新 issue 尋求協助。

#### <a name="MINIMUM_PHP_VERSION_V3"></a>我想將 phpMussel v3 用於早於 7.2.0 的 PHP 版本。您能幫我嗎？

不能。PHP ≥ 7.2 是 phpMussel v3 的最低要求。

*另請參閱：[相容性圖表](https://maikuolan.github.io/Compatibility-Charts/)。*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>我可以使用單個 phpMussel 安裝來保護多個網域嗎？

可以。

#### <a name="PAY_YOU_TO_DO_IT"></a>我不想費心安裝這個並讓它與我的網站配合使用；我可以直接付錢請您全權代辦嗎？

也許。我們會根據具體情況考慮。請告訴我們您需要什麼以及您願意提供什麼，我們會告訴您是否能幫得上忙。

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>我可以聘請您或這個專案的任何開發者私人工作嗎？

*參見上文。*

#### <a name="SPECIALIST_MODIFICATIONS"></a>我需要專家級的修改、自訂等；您能幫我嗎？

*參見上文。*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>我是開發人員、網站設計師或程式設計師。我可以接受還是提供與這個專案有關的工作？

可以。我們的許可證並不禁止這一點。

#### <a name="WANT_TO_CONTRIBUTE"></a>我想為這個專案做出貢獻；我可以這樣做嗎？

可以。非常歡迎為本專案做出貢獻。有關詳細資訊，請參閱「CONTRIBUTING.md」。

#### <a name="SCAN_DEBUGGING"></a>掃描時如何存取檔案的具體細節？

您可以在讓 phpMussel 掃描檔案之前，先分配一個用於此目的的陣列，以便取得這些檔案被掃描時的具體細節。

在下面的範例中，`$Foo` 就是為此目的而分配的陣列。掃描 `/檔案/路徑/...` 後，`/檔案/路徑/...` 所包含檔案的詳細資訊將儲存在 `$Foo` 中。

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);

$Scanner->setScanDebugArray($Foo);

$Results = $Scanner->scan('/檔案/路徑/...');

var_dump($Foo);
```

該陣列是一個多維陣列，其中每個元素表示一個被掃描的檔案，子元素表示這些檔案的詳細資訊。子元素如下：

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

*† - 在快取結果中沒有提供 （僅在新的掃描結果中提供）。*

*‡ - 僅在掃描 PE 檔案時提供。*

如果需要，您可以使用以下命令銷毀該陣列：

```PHP
$Scanner->destroyScanDebugArray($Foo);
```

#### <a name="BLACK_WHITE_GREY"></a>黑名單、白名單、灰名單——它們是什麼，我該如何使用？

這些術語在不同情境下含義不同。在 phpMussel 中，這些術語用於三種情境：檔案大小回應、檔案類型回應和特徵碼灰名單。

為了以最低的處理成本達到預期效果，phpMussel 可以在實際掃描檔案之前檢查一些簡單的資訊，例如檔案的名稱、大小和副檔名。例如，如果檔案太大，或者其副檔名表明它是我們不希望允許上傳到網站的檔案類型，我們可以立即將其標記出來，而無需掃描。

檔案大小回應是 phpMussel 在檔案超過指定限制時作出回應的一種方式。雖然並不涉及實際的清單，但根據檔案的大小，檔案可能被視為已列入黑名單、白名單或灰名單。有兩個獨立的可選設定指令，分別用於指定限制和期望的回應。

檔案類型回應是 phpMussel 針對檔案副檔名作出回應的一種方式。有三個獨立的可選設定指令，分別用於明確指定哪些副檔名應列入黑名單、白名單或灰名單。如果檔案的副檔名與某個指定副檔名相比對，該檔案就可能被視為已列入相應的黑名單、白名單或灰名單。

在這兩種情境中，列入白名單意味著不應掃描或標記該檔案；列入黑名單意味著應標記該檔案（因此無需掃描）；列入灰名單意味著需要進一步分析以確定是否應標記它（即應當掃描它）。

特徵碼灰名單本質上是應當忽略的特徵碼清單（本文件前面已簡要提及）。當灰名單上的特徵碼被觸發時，phpMussel 會繼續處理其後的特徵碼，而不會對該特徵碼採取特別操作。沒有特徵碼黑名單，因為觸發特徵碼所隱含的行為本來就是正常行為；也沒有特徵碼白名單，因為考慮到 phpMussel 的通常工作方式及其已有功能，這種白名單所隱含的行為並沒有意義。

如果您需要解決由特定特徵碼引起的問題，而又不想停用或解除安裝整個特徵碼檔案，特徵碼灰名單會很有用。

#### <a name="HOW_TO_USE_PDO"></a>「PDO DSN」 是什麼？如何將 PDO 與 phpMussel 一起使用？

「PDO」是「[PHP Data Objects](https://www.php.net/manual/zh/intro.pdo.php)」的首字母縮寫（其含義為「PHP 資料物件」）。它為 PHP 提供了一個介面，使 PHP 能夠連接到各種 PHP 應用程式常用的某些資料庫系統。

「DSN」是「[data source name](https://en.wikipedia.org/wiki/Data_source_name)」的首字母縮寫（其含義為「資料來源名稱」）。「PDO DSN」告訴 PDO 應如何連接到資料庫。

phpMussel 可以選擇使用 PDO 進行快取。要使其正常運作，您需要相應地設定 phpMussel（啟用 PDO）、為 phpMussel 建立一個要使用的資料庫（如果您還沒有現成可用的資料庫），並按照以下描述的結構在資料庫中建立一個新資料表。

當資料庫連線成功但所需的資料表不存在時，phpMussel 會嘗試自動建立該資料表。不過，這種行為尚未經過充分測試，無法保證成功。

當然，這僅在您確實希望 phpMussel 使用 PDO 時適用。如果您對 phpMussel 使用平面檔案快取（預設）或所提供的任何其他快取選項感到滿意，就無需設定任何資料庫或資料表。

以下描述的結構使用「phpmussel」作為資料庫名稱，但您可以使用任意資料庫名稱，只需在 DSN 設定中使用相同的名稱即可。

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

phpMussel 的 `pdo_dsn` 設定指令應按以下方式設定。

```
取決於所使用的資料庫驅動程式……
├─4d （警告：實驗性，未經測試，不建議！）
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └用於查詢資料庫的主機。
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └要使用的資料庫名稱。
│                │              │
│                │              └用於連接主機的連接埠號。
│                │
│                └用於查詢資料庫的主機。
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └要使用的資料庫名稱。
│    │          │
│    │          └用於查詢資料庫的主機。
│    │
│    └可能的值：「mssql」、「sybase」、「dblib」。
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├可以是本地資料庫檔案的路徑。
│                    │
│                    ├也可以指定主機和連接埠號。
│                    │
│                    └如果要使用此功能，請參閱 Firebird 文件。
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └要連接的已編目資料庫。
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └要連接的已編目資料庫。
├─mysql （最推薦！）
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └用於連接主機的連接埠號。
│                 │            │
│                 │            └用於查詢資料庫的主機。
│                 │
│                 └要使用的資料庫名稱。
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├可以參考特定的已編目資料庫。
│               │
│               ├也可以指定主機和連接埠號。
│               │
│               └如果要使用此功能，請參閱 Oracle 文件。
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├可以參考特定的已編目資料庫。
│         │
│         ├也可以指定主機和連接埠號。
│         │
│         └如果要使用此功能，請參閱 ODBC/DB2 文件。
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └要使用的資料庫名稱。
│               │              │
│               │              └用於連接主機的連接埠號。
│               │
│               └用於查詢資料庫的主機。
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └要使用的本地資料庫檔案路徑。
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └要使用的資料庫名稱。
                   │         │
                   │         └用於連接主機的連接埠號。
                   │
                   └用於查詢資料庫的主機。
```

如果不確定 DSN 的某個部分該填什麼，請先保持原樣不做任何更改，嘗試一下，看看是否能正常運作。

請注意，`pdo_username` 和 `pdo_password` 應與您為資料庫選擇的使用者名稱和密碼相同。

#### <a name="AJAX_AJAJ_JSON"></a>我的上傳工具是異步的（例如使用 ajax、ajaj、json 等）。當上傳被阻止時，我看不到任何特殊訊息或警告。這是怎麼回事？

這很正常。phpMussel 的標準「上傳被拒絕」頁面以 HTML 形式提供，對於典型的同步請求來說應該足夠，但如果您的上傳工具期待的是其他內容，這可能就不夠用了。如果您的上傳工具是異步的，或者希望以異步方式提供上傳狀態，可以嘗試以下幾種做法，讓 phpMussel 滿足您的上傳工具的需求。

1. 建立自訂輸出範本，以提供 HTML 以外的內容。
2. 建立自訂外掛程式，完全繞過標準的「上傳被拒絕」頁面，並在上傳被阻止時讓上傳處理常式執行其他操作（上傳處理常式提供了一些可能對此有幫助的外掛程式掛鉤）。
3. 完全停用上傳處理常式，改為僅從您的上傳工具中呼叫 phpMussel API。

#### <a name="DETECT_EICAR"></a>phpMussel 可以檢測 EICAR 嗎？

可以。用於偵測 EICAR 的特徵碼包含在「phpMussel 標準正規表示式特徵碼檔案」（`phpmussel_regex.db`）中。只要該特徵碼檔案已安裝並啟用，phpMussel 應該就能偵測 EICAR。由於 ClamAV 資料庫也包含許多專門用於偵測 EICAR 的特徵碼，ClamAV 可以輕鬆偵測 EICAR；但 phpMussel 只使用 ClamAV 所提供全部特徵碼中的一小部分，因此這些特徵碼本身可能不足以讓 phpMussel 偵測 EICAR。偵測能力還可能取決於您的具體設定。

#### <a name="ARCHIVE_SAFEGUARDS"></a>phpMussel 在掃描壓縮檔和壓縮檔案時如何保護自身？

壓縮檔和壓縮檔案可用於隱藏惡意內容，也可用於攻擊掃描程式本身（例如，一個非常小的檔案膨脹成極其龐大的資料量，把壓縮檔層層巢狀至極其誇張的深度，或者壓縮檔中包含自身的副本）。針對這些情況，phpMussel 採取了多項安全防護措施：

- **遞迴深度：** 壓縮檔內的壓縮檔只會掃描到 `max_recursion` 指定的深度（預設為 3）。任何巢狀層級更深的內容都會被偵測為「已超過遞迴深度限制」。
- **Quine：** 就壓縮檔而言，「Quine」是指包含自身精確副本（或包含它的任何壓縮檔的精確副本）的壓縮檔或壓縮檔案；這會讓遞迴解壓縮壓縮檔的掃描程式一直執行，直到資源耗盡。這類檔案會被偵測為「Quine」，並且不會再被解壓縮。
- **大小限制：** `max_decompressed_entry_size` 和 `max_decompressed_total_size` 指令限制了已解壓縮內容的大小上限。超出限制的內容會被截斷（限制範圍內的內容仍會被掃描），並且該掃描會被標記為部分掃描（請參閱[掃描程式 API](#user-content-SECTION3)）。當 PHP 可用記憶體不足時，這些限制會自動降低。
- **檔案數量：** `max_files_in_archives` 指令限制從單一壓縮檔內掃描的檔案數量（預設不設限制）。
- **層數與時間：** 壓縮資料內部的壓縮資料（例如，一個 GZ 檔案包含一個 BZ 檔案，而該 BZ 檔案又包含……）最多只會解壓縮 16 層，並且解壓縮壓縮檔案受時間預算限制（當 PHP 限制執行時間時，為 PHP 的 `max_execution_time` 的三分之一；否則為 30 秒）。
- **加密：** 由於無法掃描加密壓縮檔（以及其他加密容器，例如受密碼保護的 PDF 文件與 Microsoft Office 文件）的內容，可以使用 `block_encrypted_archives` 指令來阻止它們。

大多數格式由 phpMussel 自身的程式碼解包，但有些格式依賴 PHP 擴充功能（ZIP 依賴 `zip`，RAR 依賴 `rar`，LZF 依賴 `lzf`，BZ 依賴 `bz2`；有些格式使用 `zlib` 處理 deflate 壓縮的內容）。當某個擴充功能缺失時，依賴該擴充功能的格式就無法解包。

#### <a name="PDF_OLE_SCANNING"></a>phpMussel 會掃描 PDF 文件和 Microsoft Office 文件中的哪些內容？

每個檔案首先都會作為一個整體被掃描。對於按原樣儲存的內容，這已經足夠；但對於以轉換後的形式（例如壓縮）儲存的內容則不夠，因為若不先解碼，特徵碼就無法看到這些內容。因此，對於 PDF 文件和 OLE 複合檔案（後者的二進位格式既用於 DOC、XLS 和 PPT 等舊版 Microsoft Office 文件，也用於現代 Office 文件中的 `vbaProject.bin` 巨集元件），phpMussel 會解碼此類內容並一併掃描，其處理方式與處理壓縮檔內容的方式大致相同：

- **PDF 文件：**
  - 內嵌的檔案（按其真實名稱掃描；如果它們本身是壓縮檔或文件，則還會被依序掃描）。
  - JavaScript。
  - 物件串流的解碼後內容，因為否則壓縮會讓特徵碼看不到諸如啟動與開啟動作之類的內容。
  - 不依賴文件的交叉參照資料（在惡意檔案中，這些資料經常被損壞或偽造）。相反，會檢查檔案中找到的每一個物件，包括增量更新遺留下來的已被取代的修訂版本。
- **OLE 複合檔案：**
  - VBA 巨集原始碼（以壓縮形式儲存，掃描時會被解壓縮）。
  - 文件中內嵌的物件（例如，嵌入 Word 或 Excel 文件中的檔案，以及 PowerPoint 簡報的內嵌物件），這些物件也會被依序掃描，包括其中的任何巨集。
  - 現代 Office 文件（DOCX、XLSX、PPTX 等）和 OpenDocument 檔案是 ZIP 壓縮檔，因此會按壓縮檔掃描，包括其中的任何巨集元件。

適用的限制與壓縮檔相同：`max_decompressed_entry_size` 和 `max_decompressed_total_size` 指令限制了解碼內容的總量（超出限制的內容會被截斷，並且掃描會被標記為部分掃描）；從單一 PDF 文件所能取得的條目數量有限；當啟用 `block_encrypted_archives` 時，加密的 PDF 文件和 Office 文件會被阻止（否則，由於無法掃描加密內容，掃描會被標記為部分掃描）。有關部分掃描的報告方式，請參閱[掃描程式 API](#user-content-SECTION3)。

---


### 9. <a name="SECTION9"></a>法律資訊

#### 9.0 章節前言

本節旨在描述有關本軟體包的使用和實作可能涉及的法律事項，並提供一些相關的基本資訊。這對於一些使用者來說可能很重要，可幫助他們確保遵守其營運所在國家可能存在的任何法律要求；一些使用者可能需要根據此資訊調整其網站政策。

請注意，我（軟體包作者）不是律師，也不是任何種類的合格法律專業人員。因此，我沒有資格提供法律建議。此外，在某些情況下，不同國家和司法管轄區所適用的具體法律要求可能有所不同，而這些不同的要求有時可能相互矛盾（例如，一些國家重視[隱私權](https://zh.wikipedia.org/wiki/%E9%9A%90%E7%A7%81%E6%9D%83)和[被遺忘權](https://zh.wikipedia.org/wiki/%E8%A2%AB%E9%81%BA%E5%BF%98%E6%AC%8A)，而另一些國家則重視廣泛的資料保留）。另請注意，本軟體包的存取並不限於特定國家或司法管轄區，因此使用者群體很可能在地理上較為多元。考量到以上各點，我無法說明對所有使用者、在所有方面「符合法律要求」意味著什麼。不過，我希望這裡的資訊有助於您自行判斷，在參與本專案時須採取哪些措施以保持合規。如果您對本文中的資訊有任何疑問或疑慮，或者需要額外的法律協助和建議，我建議您諮詢合格的法律專業人員。

#### 9.1 法律責任

正如軟體包授權所述，本軟體包不提供任何擔保。這包括（但不限於）所有責任範圍。本軟體包是為方便您而提供的，希望它有用並能為您帶來一些好處。但是，是否使用或實作本軟體包由您自行選擇。您並非必須使用或實作本軟體包，但一旦這樣做，您就要對該決定負責。對於您所做決定的後果，無論直接、間接、暗示還是其他方面，我和本軟體包的任何其他貢獻者均不承擔法律責任。

#### 9.2 第三方

取決於其確切的設定和實施，在某些情況下，該軟體包可能與第三方進行通信和共享資訊。在某些情況下，某些轄區可能會將此資訊定義為「[個人身份資訊](https://zh.wikipedia.org/wiki/%E5%80%8B%E4%BA%BA%E5%8F%AF%E8%AD%98%E5%88%A5%E8%B3%87%E8%A8%8A)」（PII）。

這些第三方如何使用這些資訊，受其各自制定的各項政策約束，且超出本文件的範圍。但是，在所有這些情況下，都可以停用與這些第三方分享資訊的功能。在所有這些情況下，如果您選擇啟用該功能，您有責任自行調查與之相關的任何疑慮（例如，這些第三方在隱私、安全以及 PII 使用方面的做法）。如果存在任何疑問，或者您對這些第三方在 PII 方面的行為不滿意，最好不要與這些第三方分享任何資訊。

為透明起見，以下說明所分享的資訊類型以及與誰分享。

##### 9.2.1 URL 掃描程式

在檔案上傳中找到的 URL 可能會與 Google 安全瀏覽 API 分享，具體取決於本軟體包的設定方式。Google 安全瀏覽 API 需要 API 金鑰才能正常運作，因此預設處於停用狀態。

*相關設定指令：*
- `urlscanner` -> `google_api_key`

##### 9.2.2 VIRUS TOTAL

當 phpMussel 掃描檔案上傳時，這些檔案的雜湊值可能會與 VirusTotal API 分享，具體取決於本軟體包的設定方式。計畫將來某個時候也能分享整個檔案，但本軟體包目前尚不支援該功能。VirusTotal API 需要 API 金鑰才能正常運作，因此預設處於停用狀態。

與 VirusTotal 分享的資訊（包括檔案及相關檔案中繼資料）也可能出於研究目的與其合作夥伴、附屬公司及其他各方分享。其隱私政策對此有更詳細的說明。

*請參閱：[Privacy Policy &ndash; VirusTotal](https://support.virustotal.com/hc/en-us/articles/115002168385-Privacy-Policy)。*

*相關設定指令：*
- `virustotal` -> `vt_public_api_key`

#### 9.3 日誌記錄

日誌記錄出於多種原因而對 phpMussel 很重要。沒有日誌記錄，可能難以診斷誤報，難以確定 phpMussel 在特定情況下的效果，也難以找出其不足之處，以及可能需要對設定或特徵碼作出哪些變更，以便其繼續按預期運作。不過，並非所有使用者都需要日誌記錄，它完全是可選的。在 phpMussel 中，日誌記錄預設處於停用狀態。要啟用它，必須對 phpMussel 進行相應設定。

此外，日誌記錄是否合法以及在多大程度上合法（例如可以記錄哪些類型的資訊、記錄多長時間、在什麼情況下記錄），可能因司法管轄區和 phpMussel 的實作環境而異（例如，您是以個人還是公司實體身分營運，以及是以商業還是非商業方式營運）。因此，仔細閱讀本節可能對您有所幫助。

phpMussel 可以執行多種類型的日誌記錄。不同類型的日誌記錄出於不同原因，涉及不同類型的資訊。

##### 9.3.0 掃描日誌

在軟體包設定中啟用後，phpMussel 會儲存其掃描檔案的日誌。此類日誌記錄有兩種格式：
- 人類可讀的日誌檔案。
- 序列化日誌檔案。

人類可讀日誌檔案中的條目通常如下所示（作為範例）：

```
Sun, 19 Jul 2020 13:33:31 +0800 開始。
→ 正在檢查「ascii_standard_testfile.txt」。
─→ 檢測phpMussel-Testfile.ASCII.Standard（ascii_standard_testfile.txt）！
Sun, 19 Jul 2020 13:33:31 +0800 完了。
```

掃描日誌條目通常包括以下資訊：
- 掃描檔案的日期和時間。
- 被掃描檔案的名稱。
- 檔案中檢測到的內容（如果檢測到任何內容）。

*相關設定指令：*
- `general` -> `scan_log`
- `general` -> `scan_log_serialized`

當這些指令保留為空時，此類日誌記錄將保持停用狀態。

##### 9.3.1 上傳日誌

在軟體包設定中啟用後，phpMussel 會記錄已被阻止的上傳。

*日誌條目示例：*

```
日期: Sun, 19 Jul 2020 13:33:31 +0800
IP 位址: 127.0.0.x
== 掃描結果（為什麼標記） ==
檢測phpMussel-Testfile.ASCII.Standard（ascii_standard_testfile.txt）！
== 雜湊特徵碼重建 ==
dcacac499064454218823fbabff7e09b5b011c0c877ee6f215f35bffb195b6e9:654:ascii_standard_testfile.txt
検疫為「1595142388-2e017ea9ac1478e45dc15794a1fc18c0.qfu」。
```

這些日誌條目通常包括以下資訊：
- 上傳被阻止的日期和時間。
- 上傳源自的 IP 位址。
- 檔案被阻止的原因（檢測到的內容）。
- 被阻止檔案的名稱。
- 被阻止檔案的大小和校驗和。
- 檔案是否被隔離，以及隔離時使用的內部名稱。

*相關設定指令：*
- `web` -> `uploads_log`

##### 9.3.2 前端日誌記錄

此類日誌記錄涉及前端登入嘗試，僅在使用者嘗試登入前端時才會發生（假設啟用了前端存取）。

前端日誌條目包含嘗試登入的使用者的 IP 位址、嘗試發生的日期和時間，以及嘗試的結果（成功登入或登入失敗）。前端日誌條目通常如下所示（作為範例）：

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - 已登入。
```

*相關設定指令：*
- `general` -> `frontend_log`

##### 9.3.3 日誌輪替

您可能希望在一段時間後清除日誌，或者法律可能要求您這樣做（即，法律可能限制您合法保留日誌的時間長度）。您可以在日誌檔案名稱中包含由軟體包設定指定的日期/時間標記（例如 `{yyyy}-{mm}-{dd}.log`），然後啟用日誌輪替來實現這一點（日誌輪替允許您在超出指定限制時對日誌檔案執行某種操作）。

例如，如果法律要求我在 30 天後刪除日誌，我可以在日誌檔案名稱中指定 `{dd}.log`（`{dd}` 代表天），將 `log_rotation_limit` 的值設為 30，並將 `log_rotation_action` 的值設為 `Delete`。

相反，如果您需要長期保留日誌，可以完全不用日誌輪替，或者將 `log_rotation_action` 的值設為 `Archive`，以壓縮日誌檔案，從而減少它們佔用的磁碟空間總量。

*相關設定指令：*
- `general` -> `log_rotation_limit`
- `general` -> `log_rotation_action`

##### 9.3.4 日誌截斷

如有需要，您也可以在日誌檔案超過特定大小時對單一日誌檔案進行截斷。

*相關設定指令：*
- `general` -> `truncate`

##### 9.3.5 IP 位址假名化

首先，如果您不熟悉這個術語，「假名化」是指對個人資料進行處理，使其在沒有補充資訊的情況下無法再與任何特定「資料主體」關聯，並且此類補充資訊被單獨保存，同時採取技術和組織措施，確保個人資料無法歸因於任何自然人。

以下資源可以幫助更詳細地解釋這個概念：
- [[trust-hub.com] What is pseudonymisation?](https://www.trust-hub.com/news/what-is-pseudonymisation/)
- [[Wikipedia] 假名化](https://zh.wikipedia.org/wiki/%E5%81%87%E5%90%8D%E5%8C%96)

在某些情況下，法律可能要求您對所收集、處理或儲存的任何 PII 進行匿名化或假名化。儘管這一概念已經存在多年，但 GDPR/DSGVO 專門提到並特別鼓勵「假名化」。

如果需要，phpMussel 可以在記錄日誌時對 IP 位址進行假名化。當 phpMussel 對記錄的 IP 位址進行假名化時，IPv4 位址的最後一個八位元組，以及 IPv6 位址第二部分之後的所有內容，都會用「x」表示（這實際上會將 IPv4 位址歸併到其所屬第 24 個子網的初始位址，並將 IPv6 位址歸併到其所屬第 32 個子網的初始位址）。

*相關設定指令：*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 統計

phpMussel 可以選擇追蹤統計資訊，例如自某一特定時間點以來掃描和阻止的檔案總數。此功能預設處於停用狀態，但可以透過軟體包設定啟用。所追蹤的資訊類型不應被視為 PII。

*相關設定指令：*
- `general` -> `statistics`

##### 9.3.7 加密

phpMussel 不會[加密](https://zh.wikipedia.org/wiki/%E5%8A%A0%E5%AF%86)其快取或任何日誌資訊。將來可能會引入快取和日誌加密，但目前沒有具體計畫。如果您擔心未經授權的第三方可能會存取 phpMussel 中包含 PII 或敏感資訊的部分（如快取或日誌），我建議不要將 phpMussel 安裝在可公開存取的位置（例如，將 phpMussel 安裝在標準 `public_html` 目錄或大多數標準 Web 伺服器上等效目錄之外），並且建議對安裝目錄實施適當的存取限制。如果這仍不足以消除您的疑慮，應設定 phpMussel，使其從一開始就不收集或記錄引起您擔憂的資訊類型（例如，透過停用日誌記錄）。

#### 9.4 COOKIE

當使用者成功登入前端時，phpMussel 會設定 cookie，以便在後續請求中記住該使用者（即 cookie 用於向登入工作階段驗證使用者身分）。在登入頁面上，會醒目地顯示 cookie 警告，提醒使用者如果其參與相關操作，將會設定 cookie。程式碼庫中的其他任何位置都不會設定 cookie。

#### 9.5 行銷和廣告

phpMussel 不收集或處理任何用於行銷或廣告目的的資訊，也不出售或利用任何收集或記錄的資訊獲利。phpMussel 不是商業企業，也不涉及任何商業利益，因此做這些事情毫無意義。自專案開始以來一直如此，今天也仍然如此。此外，這樣做將有悖於整個專案的精神和預期目的；只要我繼續維護本專案，這些事情就永遠不會發生。

#### 9.6 隱私政策

在某些情況下，法律可能要求您在網站的所有頁面和章節上清楚顯示您的隱私政策連結。這對於確保使用者充分了解您確切的隱私做法、您收集的 PII 類型以及您打算如何使用這些資訊很重要。為了能夠在 phpMussel 的「上傳被拒絕」頁面上包含這樣的連結，提供了一個用於指定隱私政策 URL 的設定指令。

*相關設定指令：*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO

「一般資料保護規則」（GDPR）是歐盟法規，自 2018 年 5 月 25 日起生效。該法規的主要目標是賦予歐盟公民和居民對其個人資料的控制權，並統一歐盟內有關隱私和個人資料的法規。

該法規包含有關處理任何歐盟「資料主體」（任何已識別或可識別的自然人）的「[個人身份資訊](https://zh.wikipedia.org/wiki/%E5%80%8B%E4%BA%BA%E5%8F%AF%E8%AD%98%E5%88%A5%E8%B3%87%E8%A8%8A)」（PII）的具體規定。要符合該規則，「企業」（按照法規的定義）以及任何相關的系統和流程必須預設實現「隱私始於設計」，必須使用盡可能高的隱私設定，必須對任何儲存或處理的資訊實施必要的保護措施（包括但不限於對資料進行假名化或完全匿名化），必須清晰且無歧義地聲明其蒐集的資料類型、處理方式、處理原因、保留時長，以及是否與任何第三方分享這些資料、與第三方分享的資料類型、分享方式、分享原因等。

只有在具備該規則所規定的合法依據時，才可以處理資料。一般而言，這意味著要在合法基礎上處理資料主體的資料，必須遵守法律義務，或僅在取得資料主體明確、充分知情且無歧義的同意之後才能進行。

由於該條例的某些方面可能會隨著時間推移而演變，為避免傳播過時資訊，最好從權威來源了解該條例，而不是僅在軟體包文件中收錄相關資訊（隨著條例演變，這些資訊最終可能會過時）。

以下是一些可用於了解更多資訊的推薦資源：
- [什麼是 GDPR 歐盟個人資料保護法？GDPR 會怎麼影響 Google Analytics 資料保留| SHOPLINE 電商教室](https://blog.shopline.hk/google-analytics-gdpr/)
- [REGULATION (EU) 2016/679 OF THE EUROPEAN PARLIAMENT AND OF THE COUNCIL](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex:32016R0679)

---


最後更新：2026 年 12 月 29 日。
