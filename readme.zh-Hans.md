## phpMussel v3 中文（简体）文档。

### 内容
- 1. [前言](#user-content-SECTION1)
- 2. [如何安装](#user-content-SECTION2)
- 3. [如何使用](#user-content-SECTION3)
- 4. [扩展PHPMUSSEL](#user-content-SECTION4)
- 5. [配置选项](#user-content-SECTION5)
- 6. [特征码格式](#user-content-SECTION6)
- 7. [已知的兼容问题](#user-content-SECTION7)
- 8. [常见问题（FAQ）](#user-content-SECTION8)
- 9. [法律信息](#user-content-SECTION9)

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project change, it doesn't make sense for me to spend money on translations. Because I'm the sole author/developer/maintainer for the project and I'm not a polyglot, any translations I produce are very likely to contain errors. Unfortunately, that isn't likely to change. If you find any such errors, your help in correcting them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too difficult to work with, please refer to the original English source. If a translation is incomprehensible beyond repair, let me know which, and I can delete it. If you're not sure how to create a pull request, please ask; I can help.*

---


### 1. <a name="SECTION1"></a>前言

感谢使用phpMussel，这是一个根据ClamAV 的特征码和其他特征码在上传完成后来自动检测木马/病毒/恶意软件和其他可能威胁到您系统安全的文件的 PHP脚本。

[PHPMUSSEL](https://phpmussel.github.io/) 版权所有 2013 年及以后，GNU/GPLv2，作者： [Caleb M (Maikuolan)](https://github.com/Maikuolan)。

本脚本是自由软件；您可以根据自由软件基金会发布的 GNU 通用公共许可证（第 2 版或您选择的任何更高版本）的条款重新发布和/或修改它。 分发本脚本是希望其有用，但不提供任何担保，甚至不提供适销性或特定用途适用性的暗示担保。 有关更多详情，请参阅 GNU 通用公共许可证，该许可证位于 `LICENSE.txt` 文件中，也可从以下地址获取：
- <https://www.gnu.org/licenses/>。
- <https://opensource.org/licenses/>。

谢谢 [ClamAV](https://www.clamav.net/) 为本脚本提供文件特征码库访问许可。 没有它，这个脚本很可能不会存在，或者其价值有限。

谢谢 GitHub 和 Bitbucket 为项目托管，还有谢谢这些组织为提供一些特征码：[PhishTank](https://www.phishtank.com/)、[NLNetLabs](https://nlnetlabs.nl/)、[Malware.Expert](https://malware.expert/) 等人。

---


### 2. <a name="SECTION2"></a>如何安装

#### 2.0 使用 COMPOSER 安装

推荐的安装 phpMussel v3 的方法是通过 Composer。

为了方便起见，您可以通过旧的主要 phpMussel 存储库安装最常用的 phpMussel 依赖项：

`composer require phpmussel/phpmussel`

作为备选，您可以单独选择所需的依赖项。您很可能只需要特定的依赖项，而不需要所有。

为了使用 phpMussel 做任何事情，您需要 phpMussel 核心代码库：

`composer require phpmussel/core`

提供 phpMussel 的前端管理工具：

`composer require phpmussel/frontend`

为您的网站提供自动文件上传扫描：

`composer require phpmussel/web`

提供了将 phpMussel 用作交互式CLI模式应用：

`composer require phpmussel/cli`

在 phpMussel 和 PHPMailer 之间建立桥梁，使 phpMussel 可以利用 PHPMailer 进行双因素认证，有关阻止的文件上传的电子邮件通知等：

`composer require phpmussel/phpmailer`

为了使 phpMussel 能够检测到任何东西，您需要安装特征码。没有特定的程序包。要安装特征码，请参阅本文档的下一部分。

作为备选，如果您不想使用 Composer，则可以从此处下载预打包的 ZIP：

https://github.com/phpMussel/Examples

预先打包的ZIP包含所有上述依赖关系，以及所有标准 phpMussel 特征码文件，以及一些示例，这些示例说明了如何在实现中使用 phpMussel。

#### <a name="INSTALLING_SIGNATURES"></a>2.1 安装特征码

phpMussel需要特征码来检测特定的威胁。 安装特征码有二种主要方法：

1. 使用“SigTool”生成特征码并手动安装。
2. 从“phpMussel/Signatures”或“phpMussel/Examples”下载特征码并手动安装。

##### 2.1.0 使用“SigTool”生成特征码并手动安装。

*看到：[SigTool 文档](https://github.com/phpMussel/SigTool#documentation).*

*另请注意：SigTool 仅处理来自 ClamAV 的特征码。为了获得其他来源的特征码（例如，专门为 phpMussel 编写的特征码，其中包括检测 phpMussel 的测试样本所必需的特征码），此方法将需要通过此处提到的其他方法之一进行补充。*

##### 2.1.1 从“phpMussel/Signatures”或“phpMussel/Examples”下载特征码并手动安装。

首先，去 [phpMussel/Signatures](https://github.com/phpMussel/Signatures)。 存储库包含各种 GZ 压缩的特征码文件。 下载所需的文件，解压缩文件，并将它们复制到安装的特征码目录。

作为备选，从 [phpMussel/Examples](https://github.com/phpMussel/Examples) 下载最新的 ZIP。然后，您可以将特征码从该存档复制/粘贴到您的安装中。

---


### 3. <a name="SECTION3"></a>如何使用

#### 3.0 配置 PHPMUSSEL

安装 phpMussel 之后，您将需要一个配置文件，以便对其进行配置。 phpMussel 配置文件可以格式化为 INI 或 YML 文件。 如果您使用示例 ZIP 之一，则已经有两个示例配置文件可用，`phpmussel.ini` 和 `phpmussel.yml`。 您可以根据需要选择其中一种，如果您想。 如果您不是使用示例 ZIP 之一，则需要创建一个新文件。

如果您对phpMussel 的标准配置感到满意，并且不想更改任何内容，则可以使用一个空文件作为您的配置文件。 只需设置要更改的值即可。 其他所有内容都将使用默认值。

您可以从前端配置页面配置所有内容，如果您想。 但是，从 v3 开始，前端登录信息将存储在您的配置文件中。 因此，要登录到前端，您需要设置一个帐户。 然后，您可以使用它登录并配置其他所有内容。

以下摘录将使用用户名“admin”和密码“password”向前端添加一个新帐户。

对于 INI 文件：

```INI
[user.admin]
password='$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK'
permissions='1'
```

对于 YML 文件：

```YAML
user.admin:
 password: "$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK"
 permissions: 1
```

您可以根据需要命名配置即可（只要保留其扩展名，以便phpMussel知道其使用的格式）。 您可以将其存储在任何位置中。 您可以在实例化加载程序时通过提供其路径来告诉phpMussel在哪里找到您的配置文件。 如果没有提供路径，phpMussel将尝试在vendor目录的父目录中找到它。

在某些环境（例如Apache）中，甚至可以在配置的前面放置一个点以隐藏它并阻止公共访问。

有关可用于phpMussel 的各种配置指令的更多信息，请参阅本文档的配置部分。

#### 3.1 PHPMUSSEL CORE

无论您如何使用phpMussel，几乎每个实施都至少包含以下内容：

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
```

正如这些类的名称所暗示的，加载程序【Loader】负责准备使用phpMussel 的基本必需品，扫描程序【Scanner】负责所有核心扫描功能。

加载程序的构造函数接受五个参数，均为可选参数。

```PHP
public function __construct(
    string $ConfigurationPath = '',
    string $CachePath = '',
    string $QuarantinePath = '',
    string $SignaturesPath = '',
    string $VendorPath = ''
)
```

第一个参数是配置文件的完整路径。 当省略时，phpMussel将在vendor目录的父目录中查找名为`phpmussel.ini`或`phpmussel.yml`的配置文件。

第二个参数是您允许phpMussel用于缓存和临时文件存储的目录的路径。 当省略时，phpMussel将在vendor目录的父目录中尝试创建一个要使用的新目录，名为`phpmussel-cache`。 如果要自己指定此路径，则最好选择一个空目录，以避免不必要地丢失指定目录中的其他数据。

第三个参数是 phpMussel 可以用来隔离的目录的路径。 当省略时，phpMussel将在vendor目录的父目录中尝试创建一个要使用的新目录，名为`phpmussel-quarantine`。 如果要自己指定此路径，则最好选择一个空目录，以避免不必要地丢失指定目录中的其他数据。 强烈建议您禁止公共访问用于隔离的目录。

第四个参数是包含phpMussel特征码文件的目录的路径。 当省略时，phpMussel将在vendor目录的父目录中尝试在名为`phpmussel-signatures`的目录中查找特征码文件。

第五个参数是 vendor目录的路径。 它永远不要指向其他任何东西。 当省略时，phpMussel将尝试自行找到此目录。 提供此参数是为了便于与不一定具有与典型Composer项目相同结构的实施进行集成。

扫描程序的构造函数仅接受一个参数，这是必需的：实例化的加载程序对象。 由于它是通过引用传递的，因此加载程序必须实例化为变量（加载程序实例化实例化到扫描程序的参数中不是使用phpMussel 的正确方法）。

```PHP
public function __construct(\phpMussel\Core\Loader &$Loader)
```

#### 3.2 自动文件上传扫描

实例化上传处理程序：

```PHP
$Web = new \phpMussel\Web\Web($Loader, $Scanner);
```

要扫描文件上传：

```PHP
$Web->scan();
```

可选地，phpMussel 可以尝试修复上传的名称，以防万一出了问题，如果您想：

```PHP
$Web->demojibakefier();
```

一个更完整的示例：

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

*尝试上传文件`ascii_standard_testfile.txt`，仅出于测试phpMussel 的目的而提供的良性样本：*

![屏幕截图](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/web-v3.0.0-alpha2.png)

#### 3.3 CLI模式

要实例化CLI处理程序：

```PHP
$CLI = new \phpMussel\CLI\CLI($Loader, $Scanner);
```

一个更完整的示例：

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

*屏幕截图：*

![屏幕截图](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/cli-v3.5.0.png)

#### 3.4 前端

实例化前端：

```PHP
$FrontEnd = new \phpMussel\FrontEnd\FrontEnd($Loader, $Scanner);
```

一个更完整的示例：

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

*屏幕截图：*

![屏幕截图](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/frontend-v3.4.0.png)

#### 3.5 扫描程序API

如果您想，还可以在其他程序和脚本中利用phpMussel扫描程序API。

一个更完整的示例：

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

该示例要注意的重要部分是`scan()`方法。 `scan()`方法接受两个参数：

```PHP
public function scan(mixed $Files, int $Format = 0): mixed
```

第一个参数可以是字符串或数组，并告诉扫描程序应扫描的内容。 它可以是指示特定文件或目录的字符串，也可以是此类字符串的数组以指定多个文件/目录。

当为字符串时，它应指向可以在何处找到数据。 当作为阵列时，阵列键应指示要扫描的项目的原始名称，并且值应指向可以找到数据的位置。

第二个参数是整数，它告诉扫描程序应如何返回其扫描结果。

指定“1”以将扫描结果作为数组返回，每个元素将扫描项表示为整数。

这些整数具有以下含义：

结果 | 说明
--:|:--
-5 | 表明由于其他原因，扫描无法完成。
-4 | 表明由于加密而无法扫描数据。
-3 | 表明问题是遇到关于phpMussel特征码文件。
-2 | 表明损坏数据是检测中扫描和因此扫描失败完成。
-1 | 表明扩展或插件需要通过PHP以经营扫描是失踪和因此扫描失败完成。
0 | 表明扫描目标不存在和因此没有任何事为扫描。
1 | 表明扫描目标是成功扫描和没有任何问题检测。
2 | 表明扫描目标是成功扫描和至少一些问题是检测。

指定2以将扫描结果作为布尔值返回。

结果 | 说明
:-:|:--
`true` | 检测到问题（扫描目标很危险）。
`false` | 未检测到问题（扫描目标可能是安全的）。

指定3以数组形式返回扫描结果，每个扫描项目的每个元素均包含人类可读的文本。

*示例输出：*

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

指定4以将扫描结果作为人类可读文本字符串返回（像3，但内爆了）。

*示例输出：*

```
Detected phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)! Detected phpMussel-Testfile.CoEx (coex_testfile.rtf)! Detected encrypted archive or container; Encrypted archives and containers not permitted (encrypted.zip)!
```

指定其他任何值以返回格式化的文本（即，使用CLI时看到的扫描结果）。

*示例输出：*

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

##### 部分扫描

有时，phpMussel 无法扫描目标中包含的全部内容。 这可能发生在以下情况：目标大于 `scannable_threshold`；压缩文件或压缩包的内容在解包时因达到某项限制而被截断（例如 `max_decompressed_entry_size` 和 `max_decompressed_total_size`）；或者压缩包已加密，而 `block_encrypted_archives` 被禁用。 在这类情况下，目标不会被阻止，能够扫描的内容会被报告为没有问题。 为了区分“未发现问题”和“未发现问题，但无法检查全部内容”，扫描程序会跟踪这些目标：

- 当最近一次扫描中有目标只能被部分扫描时，`$Scanner->wasPartial()` 返回 `true`。
- `$Loader->ScanResultsPartial` 是一个由仅被部分扫描的目标组成的数组。 其键是目标的名称（与扫描结果中使用的名称相同），其值是原因数组：`scannable_threshold`（可扫描数据的大小限制）、`decompression_limit`（解压被截断）、`archive_limit`（压缩包的内容被截断）或 `encrypted`（内容已被加密）。
- 对于没有问题的目标，返回的格式化文本（例如，使用CLI时看到的输出）会显示“未发现问题，但仅进行了部分扫描。”，而不是“未发现问题。”

其他返回格式（整数、布尔值和不带格式的文本）不受影响。

*也可以看看： [扫描时如何访问文件的具体细节？](#user-content-SCAN_DEBUGGING)*

#### 3.6 2FA（双因素认证）

启用双因素认证可以使前端更加安全。 当登录启用了 2FA 的账户时，会向与该账户关联的电子邮件地址发送一封电子邮件。 此电子邮件包含“2FA 代码”，用户必须输入该代码（以及用户名和密码）才能登录该账户。 这意味着，仅凭账户密码并不足以让攻击者登录该账户，因为攻击者还需要访问该账户的电子邮件地址，才能接收并使用本次会话的 2FA 代码（从而使前端更加安全）。

安装 PHPMailer 后，您需要通过 phpMussel 配置页面或配置文件填写 PHPMailer 的配置指令。 有关这些配置指令的更多信息包含在本文档的配置部分中。 填写 PHPMailer 配置指令后，将 `enable_two_factor` 设置为 `true`。 此时双因素认证即已启用。

接下来，您需要为账户关联一个电子邮件地址，以便 phpMussel 知道使用该账户登录时应将 2FA 代码发送到何处。 为此，请使用电子邮件地址作为该账户的用户名（例如，`foo@bar.tld`），或者像通常的电子邮件地址那样，将电子邮件地址作为用户名的一部分包含在内（例如，`Foo Bar <foo@bar.tld>`）。

---


### 4. <a name="SECTION4"></a>扩展PHPMUSSEL

phpMussel在设计时考虑了可扩展性。 向phpMussel组织中的任何存储库拉请求和[贡献](https://github.com/phpMussel/.github/blob/master/CONTRIBUTING.md)总是欢迎的。 如果需要，您也可以修改或扩展phpMussel以适合自己的需求（例如，用于特定于您的特定实现的修改或扩展，用于需要phpMussel 的新插件和新Composer软件包等）。

从v3开始，所有phpMussel功能都作为类存在。 这意味着在某些情况下，PHP提供的[对象继承](https://www.php.net/manual/zh/language.oop5.inheritance.php)机制可能是扩展phpMussel 的简便且适当的方法。

phpMussel还提供了自己的扩展机制。 在v3之前，首选的机制是 phpMussel 的集成插件系统。 从v3开始，首选的机制是事件编排程序。

用于扩展phpMussel和编写新插件的样板代码可在[样板库](https://github.com/phpMussel/plugin-boilerplates)中公开获得。 还包括[所有当前支持的事件](https://github.com/phpMussel/plugin-boilerplates/tree/master/boilerplate-v3#currently-supported-events)的列表，以及有关如何使用样板代码的更详细的说明。

v3样板代码的结构与phpMussel组织中各种phpMussel v3存储库的结构相同。 这不是巧合。 只要有可能，我建议您将v3样板代码用于可扩展性，并使用与phpMussel v3本身相似的设计原理。 如果您选择公开您的新扩展程序或插件，您可以集成Composer支持，理论上其他人应该有可能以与phpMussel v3完全相同的方式来利用您的扩展程序或插件，只需将其与其他Composer依赖项一起使用，并在实现时应用任何必要的事件处理程序即可（当然，不要忘了在出版物中包含说明，以便其他人知道可能存在的任何必要事件处理程序，以及正确安装和使用出版物所必需的任何其他信息）。

---


### 5. <a name="SECTION5"></a>配置选项

以下是 phpMussel 接受的配置指令的列表，以及一个说明的他们的目的和功能。

```
配置 (v3)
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

#### “core” （类别）
常规配置（任何不属于其他类别的核心配置）。

##### “scan_log” `[string]`
- 用于记录所有扫描结果的文件名。 请指定一个文件名，或留空以禁用。

有用提示：您可以使用时间格式占位符，将日期/时间信息附加到日志文件名中。 可用的时间格式占位符显示在<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>处。

##### “scan_log_serialized” `[string]`
- 用于记录所有扫描结果的文件名（使用序列化格式）。 请指定一个文件名，或留空以禁用。

有用提示：您可以使用时间格式占位符，将日期/时间信息附加到日志文件名中。 可用的时间格式占位符显示在<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>处。

##### “error_log” `[string]`
- 用于记录检测到的任何非致命错误的文件。 请指定一个文件名，或留空以禁用。

有用提示：您可以使用时间格式占位符，将日期/时间信息附加到日志文件名中。 可用的时间格式占位符显示在<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>处。

##### “outbound_request_log” `[string]`
- 用于记录任何出站请求结果的文件。 请指定一个文件名，或留空以禁用。

有用提示：您可以使用时间格式占位符，将日期/时间信息附加到日志文件名中。 可用的时间格式占位符显示在<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>处。

##### “truncate” `[string]`
- 当日志文件达到一定大小时是否截断？ 该值为日志文件在被截断前允许增长到的最大大小，单位为 B/KB/MB/GB/TB。 默认值 0KB 会禁用截断（日志文件可以无限增长）。 注意：适用于单个日志文件！ 日志文件的大小不合并计算。

##### “log_rotation_limit” `[int]`
- 日志轮转限制了任意时刻允许存在的日志文件数量。 当创建新的日志文件时，如果日志文件总数超过指定的限制，将执行指定的操作。 您可以在此处指定所需的限制。 值为 0 将禁用日志轮转。

##### “log_rotation_action” `[string]`
- 日志轮转限制了任意时刻允许存在的日志文件数量。 当创建新的日志文件时，如果日志文件总数超过指定的限制，将执行指定的操作。 您可以在此处指定所需的操作。

```
log_rotation_action
├─Delete ("删除最旧的日志文件，直到不再超出限制。")
└─Archive ("先归档，然后删除最旧的日志文件，直到不再超出限制。")
```

##### “timezone” `[string]`
- 用于指定要使用的时区（例如，Africa/Cairo、America/New_York、Asia/Tokyo、Australia/Perth、Europe/Berlin、Pacific/Guam 等）。 指定“SYSTEM”可让 PHP 自动为您处理。

```
timezone
├─SYSTEM ("使用系统默认时区。")
├─UTC ("UTC")
└─…其他
```

##### “time_offset” `[int]`
- 时区偏移量，以分钟为单位。

##### “time_format” `[string]`
- phpMussel 使用的日期/时间表示格式。 可根据请求添加其他选项。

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

__*占位符 – 解释 – 基于 2024-04-30T18:27:49+08:00 的示例。*__<br />
`{yyyy}` – 年份 – 例如，2024。<br />
`{yy}` – 缩写年份 – 例如，24。<br />
`{Mon}` – 月份的缩写名称（英文） – 例如，Apr。<br />
`{mm}` – 带前导零的月份 – 例如，04。<br />
`{m}` – 月份数 – 例如，4。<br />
`{Day}` – 星期几的缩写名称（英文） – 例如，Tue。<br />
`{dd}` – 带前导零的日 – 例如，30。<br />
`{d}` – 日 – 例如，30。<br />
`{hh}` – 带前导零的小时（使用24小时制） – 例如，18。<br />
`{h}` – 小时（使用24小时制） – 例如，18。<br />
`{ii}` – 带前导零的分钟 – 例如，27。<br />
`{i}` – 分钟 – 例如，27。<br />
`{ss}` – 带前导零的秒 – 例如，49。<br />
`{s}` – 秒 – 例如，49。<br />
`{tz}` – 时区（不带冒号） – 例如，+0800。<br />
`{t:z}` – 时区（带冒号） – 例如，+08:00。

##### “ipaddr” `[string]`
- 应从哪里获取连接请求的 IP 地址？对 Cloudflare 等服务有用。 默认值 = REMOTE_ADDR。 警告：除非您了解这样做的后果，否则请勿更改此项！

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (默认)")
└─…其他
```

另请参阅：
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid forwarded_for configuration directive](https://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### “delete_on_sight” `[bool]`
- 启用此指令将指示脚本立即尝试删除任何被扫描到的、符合任何检测标准（无论是否通过特征码或其他方式）的上传文件。 被判定为“干净”的文件不会被处理。 对于压缩包，整个压缩包将被删除，无论违规文件是否只是压缩包内多个文件中的一个。 对于文件上传扫描，通常无需启用此指令，因为通常情况下，PHP 在执行结束后会自动清除其缓存内容，这意味着除非文件已被移动、复制或删除，否则通过 PHP 上传到服务器的文件通常会被删除。 此处添加此指令，是为了给那些 PHP 副本可能不总是按预期方式运行的用户提供额外的安全措施。 False（假） = 扫描后保留文件【默认】； True（真） = 扫描后，若文件不干净则立即删除。

##### “lang” `[string]`
- 指定 phpMussel 的默认语言。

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
- 尽可能根据 HTTP_ACCEPT_LANGUAGE 进行本地化？ True（真） = 是【默认】； False（假） = 否。

##### “scan_cache_expiry” `[int]`
- phpMussel 应缓存扫描结果多长时间？ 该值为缓存扫描结果的秒数。 默认为 21600 秒（6 小时）；值为 0 将禁用扫描结果缓存。

##### “maintenance_mode” `[bool]`
- 启用维护模式？ True（真） = 是； False（假） = 否【默认】。 除前端外，停用所有功能。 有时在更新 CMS、框架等时会很有用。

##### “statistics” `[bool]`
- 跟踪 phpMussel 使用情况统计？ True（真） = 是； False（假） = 否【默认】。

##### “hide_version” `[bool]`
- 从日志和页面输出中隐藏版本信息吗？ True（真） = 是； False（假） = 否【默认】。

##### “disabled_channels” `[string]`
- 此选项可用于阻止 phpMussel 在发送请求时使用特定通道。

```
disabled_channels
├─GitHub ("GitHub")
├─BitBucket ("BitBucket")
├─VirusTotal_HTTPS ("VirusTotal (HTTPS)")
└─VirusTotal_HTTP ("VirusTotal (HTTP)")
```

##### “request_proxy” `[string]`
- 如果您希望通过代理发送出站请求，请在此处指定该代理。 否则，请留空。

##### “request_proxyauth” `[string]`
- 如果通过代理发送出站请求，且该代理需要用户名和密码，请在此处指定该用户名和密码（例如，`user:pass`）。 否则，请留空。

##### “default_timeout” `[int]`
- 用于外部请求的默认超时？ 默认 = 12 秒。

#### “signatures” （类别）
特征码、特征码文件等的配置。

##### “active” `[string]`
- 活动特征码文件的列表，以逗号分隔。 注意：必须先安装特征码文件，然后才能启用它们。 为使测试文件正常工作，必须安装并启用特征码文件。

##### “fail_silently” `[bool]`
- phpMussel 是否应在特征码文件缺失或损坏时报告？ 如果禁用 `fail_silently`，缺失和损坏的文件将在扫描时报告；如果启用 `fail_silently`，缺失和损坏的文件将被忽略，扫描会将这些文件报告为没有问题。 通常应保持此项不变，除非您遇到崩溃或类似问题。 False（假） = 禁用； True（真） = 启用【默认】。

##### “fail_extensions_silently” `[bool]`
- phpMussel 是否应在扩展缺失时报告？ 如果禁用 `fail_extensions_silently`，缺失的扩展将在扫描时报告；如果启用 `fail_extensions_silently`，缺失的扩展将被忽略，扫描会将这些文件报告为没有问题。 禁用此指令可能会提高安全性，但也可能导致误报增加。 False（假） = 禁用； True（真） = 启用【默认】。

##### “detect_adware” `[bool]`
- phpMussel 是否应解析特征码来检测广告软件？ False（假） = 否； True（真） = 是【默认】。

##### “detect_joke_hoax” `[bool]`
- phpMussel 是否应解析特征码来检测玩笑/恶作剧类恶意软件/病毒？ False（假） = 否； True（真） = 是【默认】。

##### “detect_pua_pup” `[bool]`
- phpMussel 是否应解析特征码来检测 PUA/PUP？ False（假） = 否； True（真） = 是【默认】。

##### “detect_packer_packed” `[bool]`
- phpMussel 是否应解析特征码来检测加壳程序和已加壳数据？ False（假） = 否； True（真） = 是【默认】。

##### “detect_shell” `[bool]`
- phpMussel 是否应解析特征码来检测 shell 脚本？ False（假） = 否； True（真） = 是【默认】。

##### “detect_deface” `[bool]`
- phpMussel 是否应解析特征码来检测网页篡改和篡改者？ False（假） = 否； True（真） = 是【默认】。

##### “detect_encryption” `[bool]`
- phpMussel 是否应检测并阻止加密文件？ False（假） = 否； True（真） = 是【默认】。

##### “heuristic_threshold” `[int]`
- 有些 phpMussel 特征码旨在识别文件中可疑且可能恶意的指标，其本身并不直接将这些文件判定为恶意。 这个“阈值”值告诉 phpMussel 在将这些文件标记为恶意之前所允许的最大权重。 在此上下文中，权重的定义是所识别出的可疑且可能恶意指标的总数。 默认情况下，此值将设为 3。 较低的值通常会导致误报出现得更频繁，但能标记出更多恶意文件；较高的值通常会使误报更少，但标记出的恶意文件也更少。 通常最好将此值保持为默认值，除非您遇到与之相关的问题。

#### “files” （类别）
扫描时如何处理文件的具体细节。

##### “filesize_limit” `[string]`
- 文件大小限制，单位为 KB。 65536 = 64MB【默认】；0 = 无限制（始终列入灰名单）。 可接受任何（正）数值。 当您的 PHP 配置限制了一个进程可占用的内存量，或您的 PHP 配置限制了上传文件的大小时，此设置可能会很有用。

##### “filesize_response” `[bool]`
- 如何处理超过文件大小限制的文件（如果存在限制）。 False（假） = 白名单； True（真） = 黑名单【默认】。

##### “filetype_whitelist” `[string]`
- 白名单：

__运作方式。__ 如果您的系统只允许上传特定类型的文件，或者明确拒绝某些类型的文件，那么在白名单、黑名单和灰名单中指定这些文件类型，可以让脚本跳过某些文件类型，从而提高扫描速度。 格式为 CSV（逗号分隔值）。<br /><br />__处理逻辑顺序。__ 如果文件类型在白名单中，则不扫描也不阻止该文件，并且不将该文件与黑名单或灰名单进行比对。 如果文件类型在黑名单中，则不扫描该文件，但仍然阻止它，并且不将该文件与灰名单进行比对。 如果灰名单为空，或者灰名单不为空且该文件类型在灰名单中，则照常扫描该文件，并根据扫描结果决定是否阻止它；但如果灰名单不为空且该文件类型不在灰名单中，则将该文件视为在黑名单中，因此不扫描它，但仍然阻止它。

##### “filetype_blacklist” `[string]`
- 黑名单：

__运作方式。__ 如果您的系统只允许上传特定类型的文件，或者明确拒绝某些类型的文件，那么在白名单、黑名单和灰名单中指定这些文件类型，可以让脚本跳过某些文件类型，从而提高扫描速度。 格式为 CSV（逗号分隔值）。<br /><br />__处理逻辑顺序。__ 如果文件类型在白名单中，则不扫描也不阻止该文件，并且不将该文件与黑名单或灰名单进行比对。 如果文件类型在黑名单中，则不扫描该文件，但仍然阻止它，并且不将该文件与灰名单进行比对。 如果灰名单为空，或者灰名单不为空且该文件类型在灰名单中，则照常扫描该文件，并根据扫描结果决定是否阻止它；但如果灰名单不为空且该文件类型不在灰名单中，则将该文件视为在黑名单中，因此不扫描它，但仍然阻止它。

##### “filetype_greylist” `[string]`
- 灰名单：

__运作方式。__ 如果您的系统只允许上传特定类型的文件，或者明确拒绝某些类型的文件，那么在白名单、黑名单和灰名单中指定这些文件类型，可以让脚本跳过某些文件类型，从而提高扫描速度。 格式为 CSV（逗号分隔值）。<br /><br />__处理逻辑顺序。__ 如果文件类型在白名单中，则不扫描也不阻止该文件，并且不将该文件与黑名单或灰名单进行比对。 如果文件类型在黑名单中，则不扫描该文件，但仍然阻止它，并且不将该文件与灰名单进行比对。 如果灰名单为空，或者灰名单不为空且该文件类型在灰名单中，则照常扫描该文件，并根据扫描结果决定是否阻止它；但如果灰名单不为空且该文件类型不在灰名单中，则将该文件视为在黑名单中，因此不扫描它，但仍然阻止它。

##### “check_archives” `[bool]`
- 尝试检查压缩包的内容吗？ False（假） = 不检查； True（真） = 检查【默认】。 支持：7Z/7ZIP、AAR、APK、AR/DEB、BZ/BZIP2、CAB、EAR、GZ/GZIP、ISO、JAR、LHA/LZH、LZF、LZMA、PHAR、RAR、TAR、TBZ、TGZ、TXZ、TZST、WAR、XZ、Z、ZIP、ZSTD。

##### “filesize_archives” `[bool]`
- 将文件大小黑名单/白名单沿用到压缩包内容吗？ False（假） = 否（仅将所有内容列入灰名单）； True（真） = 是【默认】。

##### “filetype_archives” `[bool]`
- 将文件类型黑名单/白名单沿用到压缩包内容吗？ False（假） = 否（仅将所有内容列入灰名单）【默认】； True（真） = 是。

##### “max_recursion” `[int]`
- 压缩包的最大递归深度限制。 默认 = 3。

##### “block_encrypted_archives” `[bool]`
- 检测并拦截加密归档文件及其他加密容器（例如受密码保护的 PDF 文档和 Microsoft Office 文档）？ 由于 phpMussel 无法扫描加密压缩包或容器的内容，攻击者可能会利用加密来尝试绕过 phpMussel、防病毒扫描程序及其他此类防护措施。 阻止这些或许有助于降低此类风险。 若未被拦截，扫描结果会显示为仅部分完成。 False（假） = 否； True（真） = 是【默认】。

##### “max_files_in_archives” `[int]`
- 在中断扫描之前，从压缩包内扫描的最大文件数。 默认 = 0（无上限）。

##### “max_decompressed_entry_size” `[string]`
- 当 phpMussel 扫描压缩文件（例如 GZ、BZ、XZ、Zstandard、LZMA、Z 和 LZF）、归档文件（如 ZIP、RAR、7Z、CAB、ISO、LHA、PHAR 和 AR）中的文件以及 PDF 文档或 OLE 复合文件（例如旧版 Microsoft Office 文档）的内容时，其中任何单个内容项在解压或解码后所允许达到的最大尺寸。 TAR 归档文件不受影响，因为其中的内容并未经过压缩。 超出此尺寸的内容会被截断。 默认值 = 32MB。 设置为零或更小的值将恢复为默认值（之所以刻意不提供“无限制”的选项，是因为那样会使 phpMussel 容易受到“解压缩炸弹”攻击）。 扫描过程所需的内存约为待扫描数据量的数倍；因此，与 scannable_threshold 指令类似，该值不应超过分配给 PHP 的内存总量的五分之一左右（若 PHP 可用内存较少，phpMussel 会自动调低此限制）。 此数值不应超过总大小限制。

##### “max_decompressed_total_size” `[string]`
- 当 phpMussel 扫描单个归档文件（例如 ZIP、RAR、7Z、CAB、ISO、LHA、PHAR 或 AR）、PDF 文档或 OLE 复合文件（例如旧版 Microsoft Office 文档）时，从该文件中提取出的所有内容在解压或解码后，其总大小所允许达到的最大值。 达到此大小后，后续内容将不再被提取。 默认值 = 128MB。 值为零或更小将恢复为默认值。 此指令旨在防止小型文件在解码时占用过多内存。 与条目大小限制类似，当 PHP 可用内存不足时，该限制会自动降低。

##### “chameleon_from_php” `[bool]`
- 在既不是 PHP 文件也不是可识别压缩包的文件中搜索 PHP 头。 False（假） = 关闭； True（真） = 开启。

##### “can_contain_php_file_extensions” `[string]`
- 允许包含 PHP 代码的文件扩展名列表，以逗号分隔。 如果启用了 PHP 变色龙攻击检测，则包含 PHP 代码但其扩展名不在此列表中的文件，将被检测为 PHP 变色龙攻击。

##### “chameleon_from_exe” `[bool]`
- 在既不是可执行文件也不是可识别压缩包的文件中搜索可执行文件头，并搜索文件头不正确的可执行文件。 False（假） = 关闭； True（真） = 开启。

##### “chameleon_to_archive” `[bool]`
- 检测压缩包和压缩文件中不正确的文件头。 支持：7Z/7ZIP、AAR、APK、AR/DEB、BZ/BZIP2、CAB、EAR、GZ/GZIP、JAR、LHA/LZH、LZ4、LZIP、RAR、TBZ、TGZ、TXZ、TZST、WAR、XZ、ZIP、ZSTD。 False（假） = 关闭； True（真） = 开启。

##### “chameleon_to_doc” `[bool]`
- 搜索文件头不正确的办公文档。 支持：DOC、DOCM、DOCX、DOT、DOTM、DOTX、ODF、ODG、ODP、ODS、ODT、OTG、OTP、OTS、OTT、POT、POTM、POTX、PPA、PPAM、PPS、PPSM、PPSX、PPT、PPTM、PPTX、SLDM、SLDX、WIZ、XLA、XLAM、XLM、XLS、XLSB、XLSM、XLSX、XLT、XLTM、XLTX、XLW。 False（假） = 关闭； True（真） = 开启。

##### “chameleon_to_img” `[bool]`
- 搜索文件头不正确的图像。 支持：BMP、DIB、PNG、GIF、JPEG、JPG、XCF、PSD、PDD、WEBP。 False（假） = 关闭； True（真） = 开启。

##### “chameleon_to_pdf” `[bool]`
- 搜索文件头不正确的 PDF 文件。 False（假） = 关闭； True（真） = 开启。

##### “archive_file_extensions” `[string]`
- 可识别的压缩包文件扩展名（格式为 CSV；仅应在出现问题时才增删；不必要的删除可能导致压缩包文件出现误报，而不必要的添加则实质上会把您所添加的扩展名从针对攻击的检测中列入白名单；修改时请务必谨慎；另请注意，这不会影响哪些压缩包可以在内容层面进行分析）。 默认列表列出了大多数系统和 CMS 中最常用的格式，但有意不追求全面。

##### “block_control_characters” `[bool]`
- 阻止任何包含控制字符（换行符除外）的文件吗？ 如果您__*仅*__上传纯文本，则可启用此选项，为系统提供额外保护。 但是，如果您上传的是纯文本以外的任何内容，启用此选项可能会导致误报。 False（假） = 不阻止【默认】； True（真） = 阻止。

##### “corrupted_exe” `[bool]`
- 损坏的文件和解析错误。 False（假） = 忽略； True（真） = 阻止【默认】。 检测并阻止可能已损坏的 PE（可移植可执行文件）吗？ 通常（但并非总是），当 PE 文件的某些部分损坏或无法正确解析时，这可能表明存在病毒感染。 大多数防病毒程序用于检测 PE 文件中病毒的处理过程需要以特定方式解析这些文件，如果病毒作者意识到这一点，就会特意设法阻止，以便让他们的病毒保持不被检测到。

##### “decode_threshold” `[string]`
- 检测解码命令所依据的原始数据长度阈值（以防扫描时出现任何明显的性能问题）。 默认 = 512KB。 值为零或空将禁用该阈值（移除基于文件大小的此类限制）。

##### “scannable_threshold” `[string]`
- phpMussel 被允许读取和扫描的原始数据长度阈值（以防扫描时出现任何明显的性能问题）。 默认 = 32MB。 值为零或空将禁用该阈值。 通常，此值不应小于您希望并预期服务器或网站接收的上传文件的平均大小，不应大于 `filesize_limit` 指令，也不应大于通过“php.ini”配置文件授予 PHP 的总可用内存分配的大约五分之一。 此指令旨在防止 phpMussel 占用过多内存（否则会导致其无法成功扫描超过某一大小的文件）。

##### “allow_leading_trailing_dots” `[bool]`
- 允许文件名中使用前导点和尾随点吗？ 这有时可用于隐藏文件，或诱使某些系统允许目录遍历。 False（假） = 不允许【默认】； True（真） = 允许。

##### “block_macros” `[bool]`
- 尝试阻止任何包含宏的文件吗？ 某些类型的文档和电子表格可能包含可执行宏，从而构成危险的潜在恶意软件向量。 False（假） = 不阻止【默认】； True（真） = 阻止。

##### “only_allow_images” `[bool]`
- 设为 true 时，扫描程序遇到的任何非图像文件都将被立即标记，而不会被扫描。 在某些情况下，这有助于缩短完成扫描所需的时间。 默认设置为 false。

##### “entropy_limit” `[float]`
- 使用规范化数据的特征码的熵限制（默认为 7.7）。 在此上下文中，熵定义为被扫描文件内容的香农熵。 当熵限制和熵文件大小限制均被超出时，为降低误报风险，部分使用规范化数据的特征码将被忽略。

##### “entropy_filesize_limit” `[string]`
- 使用规范化数据的特征码的熵文件大小限制（默认为 256KB）。 当熵限制和熵文件大小限制均被超出时，为降低误报风险，部分使用规范化数据的特征码将被忽略。

#### “quarantine” （类别）
隔离区的配置。

##### “quarantine_key” `[string]`
- 如果您希望phpMussel 隔离被阻止的文件上传，它是可以做到的。 只是希望保护自己的网站或主机环境、对深入分析被标记的可疑上传文件并不感兴趣的普通用户，应保持此功能处于禁用状态；而任何希望进一步分析被标记的可疑上传文件（用于恶意软件研究或类似目的）的用户，则应启用此功能。 对被标记的可疑上传文件进行隔离，有时还能帮助调试误报——如果误报对您来说经常发生的话。 要禁用隔离功能，只需将 `quarantine_key` 指令留空，或在其内容尚不为空时清除其内容即可。 要启用隔离功能，请在该指令中输入某个值。 `quarantine_key` 是隔离功能的一项重要安全特性，其作用是防止隔离功能被潜在攻击者利用，并防止隔离区中存储的数据被意外执行。 `quarantine_key` 应像对待密码一样对待：越长越好，并严加保管。 为获得最佳效果，请与 `delete_on_sight` 配合使用。

##### “quarantine_max_filesize” `[string]`
- 允许隔离的文件的最大大小。 大于所指定值的文件将不会被隔离。 此指令很重要，因为它可以加大潜在攻击者向您的隔离区灌入不需要的数据的难度，而这类灌入可能会在您的托管服务上造成数据用量失控。 默认值 = 2MB。

##### “quarantine_max_usage” `[string]`
- 允许隔离区使用的最大内存量。 如果隔离区使用的总内存达到此值，将删除最旧的隔离文件，直到已用总内存不再达到此值。 此指令很重要，因为它可以加大潜在攻击者向您的隔离区灌入不需要的数据的难度，而这类灌入可能会在您的托管服务上造成数据用量失控。 默认值 = 64MB。

##### “quarantine_max_files” `[int]`
- 隔离区中允许存在的最大文件数。 当向隔离区添加新文件时，如果超过此数量，旧文件将被删除，直到剩余文件数不再超过此数量。 默认值 = 100。

#### “virustotal” （类别）
VirusTotal 整合的配置。

##### “vt_public_api_key” `[string]`
- 可选地，phpMussel 可以使用 VirusTotal API 扫描文件，以此大幅提高针对病毒、木马、恶意软件及其他威胁的防护水平。 默认情况下，使用 VirusTotal API 扫描文件的功能处于禁用状态。 要启用它，需要来自 VirusTotal 的 API 密钥。 鉴于这可以为您带来显著的好处，我强烈建议您启用它。 但请注意，要使用 VirusTotal API，您__*必须*__同意其服务条款，并且__*必须*__遵守 VirusTotal 文档所述的所有准则！ 您__*不得*__使用此集成功能，除非：您已阅读并同意 VirusTotal 及其 API 的服务条款。 您已阅读并至少理解 VirusTotal 公开 API 文档的前言（即“VirusTotal Public API v2.0”之后、“Contents”之前的所有内容）。

另请参阅：
- [Terms of Service](https://www.virustotal.com/en/about/terms-of-service/)
- [Getting started](https://developers.virustotal.com/reference)

##### “vt_suspicion_level” `[int]`
- 默认情况下，phpMussel 会将使用 VirusTotal API 扫描的文件限制为它认为“可疑”的文件。 您可以通过更改 `vt_suspicion_level` 指令的值，选择性地调整这一限制。

```
vt_suspicion_level
├─0 ("仅扫描具有启发式权重的文件。"): 只有当文件产生启发式权重时才会被扫描。
│ 启发式权重可能来自旨在捕获与潜在感染相关的常见指纹的特征码——尽管这些指纹并不一定意味着感染。
│ 在这种情况下，查询可以为值得怀疑但无法提供任何确定性的结果提供第二意见。
├─1 ("扫描具有启发式权重的文件、可执行文件，以及可能包含可执行数据的文件。"): 可执行文件以及可能包含可执行数据的文件的示例包括
│ Windows PE 文件、Linux ELF 文件、Mach-O 文件、DOCX 文件、ZIP
│ 文件等。
└─2 (扫描所有文件。)
```

##### “vt_weighting” `[int]`
- phpMussel 应将使用 VirusTotal API 得到的扫描结果作为检测结果还是作为检测权重来应用？ 存在此指令的原因是：尽管使用多个引擎（如 VirusTotal 所做的那样）扫描文件应能提高检测率（从而捕获更多恶意文件），但同时也可能导致更多误报；因此，在某些情况下，将扫描结果用作置信度分数、而非用作确定性结论，可能更好。 如果使用值 0，则使用 VirusTotal API 得到的扫描结果将作为检测结果来应用，因此，如果 VirusTotal 使用的任何引擎将正在扫描的文件标记为恶意，phpMussel 就会将该文件视为恶意。 如果使用任何其他值，则使用 VirusTotal API 得到的扫描结果将作为检测权重来应用，因此，VirusTotal 使用的引擎中，将正在扫描的文件标记为恶意的引擎数量，将作为 phpMussel 是否应将正在扫描的文件视为恶意的置信度分数（或检测权重）（所使用的值将代表被视为恶意所需的最低置信度分数或权重）。 默认使用值 0。

##### “vt_quota_rate” `[int]`
- 根据 VirusTotal API 文档所述，“在任何给定的 1 分钟时间范围内，它最多只能发起任意性质的 4 次请求。 如果您运行 honeyclient、蜜罐或任何其他自动化程序，向 VirusTotal 提供资源而不仅仅是获取报告，则您有权获得更高的请求速率配额”。 默认情况下，phpMussel 会严格遵守这些限制；但由于这些速率配额可能会被提高，因此提供了这两条指令，供您指示 phpMussel 应遵守何种限制。 除非您已收到相关指示，否则不建议您提高这些值；但是，如果您遇到与达到速率配额相关的问题，降低这些值__*可能*__有时会有助于您处理这些问题。 您的速率限制按`vt_quota_rate` 次任意性质的请求（在任何给定的 `vt_quota_time` 分钟时间范围内）来确定。

##### “vt_quota_time” `[int]`
- （参见上方的说明）。

#### “urlscanner” （类别）
URL 扫描器的配置。

##### “google_api_key” `[string]`
- 当定义了必要的 API 密钥时，启用对 Google Safe Browsing API 的查询。

另请参阅：
- [Google API Console](https://console.developers.google.com/)

##### “maximum_api_lookups” `[int]`
- 每次单独扫描迭代中所允许执行的最大 API 查询数。 由于每次额外的 API 查询都会增加完成每次扫描迭代所需的总时间，您可能希望设置一个限制以加快整体扫描过程。 当设为 0 时，将不应用此类最大允许数量。 默认设为 10。

##### “maximum_api_lookups_response” `[bool]`
- 如果超出所允许的最大 API 查询数，该怎么办？ False（假） = 不做任何事（继续处理）【默认】； True（真） = 标记/阻止该文件。

##### “cache_time” `[int]`
- API 查询的结果应缓存多长时间（以秒为单位）？ 默认值为 3600 秒（1 小时）。

#### “legal” （类别）
法律要求的配置。

##### “pseudonymise_ip_addresses” `[bool]`
- 记录日志时是否对 IP 地址进行假名化处理？True（真） = 是【默认】； False（假） = 否。

##### “privacy_policy” `[string]`
- 要在任何生成的页面的页脚中显示的相关隐私政策的地址。请指定一个 URL，或留空以禁用。

#### “supplementary_cache_options” （类别）
补充缓存选项。 注意：更改这些值可能会使您登出。

##### “prefix” `[string]`
- 此处指定的值将被前置到所有缓存条目的键上。 默认值 = “phpMussel_”。 当同一台服务器上存在多个安装时，这对于使它们的缓存彼此隔离会很有用。

##### “enable_apcu” `[bool]`
- 指定是否尝试使用 APCu 进行缓存。 默认值 = True。

##### “enable_memcached” `[bool]`
- 指定是否尝试使用 Memcached 进行缓存。 默认值 = False。

##### “enable_redis” `[bool]`
- 指定是否尝试使用 Redis 进行缓存。 默认值 = False。

##### “enable_pdo” `[bool]`
- 指定是否尝试使用 PDO 进行缓存。 默认值 = False。

##### “memcached_host” `[string]`
- Memcached 主机值。 默认值 = localhost。

##### “memcached_port” `[int]`
- Memcached 端口值。 默认值 = “11211”。

##### “redis_host” `[string]`
- Redis 主机值。 默认值 = localhost。

##### “redis_port” `[int]`
- Redis 端口值。 默认值 = “6379”。

##### “redis_timeout” `[float]`
- Redis 超时值。 默认值 = “2.5”。

##### “redis_database_number” `[int]`
- Redis 数据库编号。 默认值 = 0。 注意：在 Redis Cluster 中不能使用 0 以外的值。

##### “pdo_dsn” `[string]`
- PDO DSN 值。 默认值 = “mysql:dbname=phpmussel;host=localhost;port=3306”。

__常见问题。__ *<a href="https://github.com/phpMussel/Docs/blob/master/readme.zh-Hans.md#user-content-HOW_TO_USE_PDO" hreflang="zh-Hans">“PDO DSN”是什么？如何将 PDO 与 phpMussel 一起使用？</a>*

##### “pdo_username” `[string]`
- PDO 用户名。

##### “pdo_password” `[string]`
- PDO 密码。

#### “frontend” （类别）
前端配置。

##### “frontend_log” `[string]`
- 用于记录前端登录尝试的文件。请指定一个文件名，或留空以禁用。

有用提示：您可以使用时间格式占位符，将日期/时间信息附加到日志文件名中。 可用的时间格式占位符显示在<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>处。

##### “max_login_attempts” `[int]`
- 前端登录尝试的最大次数。默认值 = 5。

##### “numbers” `[string]`
- 您希望如何显示数字？请选择在您看来最正确的示例。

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
- 定义今后所有密码和会话要使用的算法。

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### “theme” `[string]`
- 用于前端的主题。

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

##### “theme_mode” `[string]`
- 用于前端主题的模式。

```
theme_mode
├─normal ("正常")
└─inverted ("反向")
```

##### “magnification” `[float]`
- 字体放大。默认值 = 1。

##### “custom_header” `[string]`
- 在所有前端页面的最开头以 HTML 形式插入。 如果您想在所有此类页面中包含网站徽标、个性化页头、脚本或类似内容，这会很有用。

##### “custom_footer” `[string]`
- 在所有前端页面的最底部以 HTML 形式插入。 如果您想在所有此类页面中包含法律声明、联系链接、业务信息或类似内容，这会很有用。

#### “web” （类别）
上传处理程序的配置。

##### “uploads_log” `[string]`
- 所有被阻止的上传应记录到的位置。请指定一个文件名，或留空以禁用此功能。

有用提示：您可以使用时间格式占位符，将日期/时间信息附加到日志文件名中。 可用的时间格式占位符显示在<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>处。

##### “forbid_on_block” `[bool]`
- phpMussel 是否应发送带有文件上传被阻止消息的 `403` 标头，还是沿用通常的 `200 OK`？False（假） = 否（`200`）； True（真） = 是（`403`）【默认】。

##### “unsupported_media_type_header” `[bool]`
- 当上传因文件类型被列入黑名单而被阻止时，phpMussel 是否应发送 `415` 标头？当设为 true（真）时，此设置将取代 `forbid_on_block`。False（假） = 否【默认】； True（真） = 是。

##### “max_uploads” `[int]`
- 在扫描上传内容时，phpMussel 在中断扫描并告知用户其一次上传了过多文件之前，所允许扫描的最大文件数量！此设置可针对一种理论上的攻击提供防护：攻击者试图通过使 phpMussel 超载、进而让 PHP 进程减速直至几乎停滞，来对您的系统或 CMS 实施 DDoS。推荐值：10。您或许希望根据硬件的速度调高或调低此数值。请注意，此数值并不考虑也不包含压缩包的内容。

##### “ignore_upload_errors” `[bool]`
- 通常应禁用此指令，除非在您的特定系统上，phpMussel 的正常功能需要它。正常情况下，当此指令处于禁用状态时，如果 phpMussel 检测到 `$_FILES` 数组() 中存在元素，它会尝试对相应元素所代表的文件启动扫描；如果这些元素为空或空白，phpMussel 将返回一条错误消息。这是 phpMussel 的正确行为。然而，对某些 CMS 而言，`$_FILES` 中的空元素可能是这些 CMS 自身正常行为的结果，或者在没有错误时也可能报告错误，在这种情况下，phpMussel 的正常行为会干扰这些 CMS 的正常行为。如果您遇到这种情况，启用此选项将指示 phpMussel 不尝试对这类空元素启动扫描、发现时忽略它们，并且不返回任何相关错误消息，从而允许页面请求继续进行。False（假） = 关闭； True（真） = 开启。

##### “theme” `[string]`
- 用于阻止事件的主题。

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

##### “theme_mode” `[string]`
- 用于阻止事件的主题模式。

```
theme_mode
├─normal ("正常")
└─inverted ("反向")
```

##### “magnification” `[float]`
- 字体放大。默认值 = 1。

##### “custom_header” `[string]`
- 在所有“上传被拒绝”页面的最开头以 HTML 形式插入。如果您想在所有此类页面上加入网站徽标、个性化页头、脚本或类似内容，这会很有用。

##### “custom_footer” `[string]`
- 在所有“上传被拒绝”页面的最底部以 HTML 形式插入。如果您想在所有此类页面上加入法律声明、联系链接、业务信息或类似内容，这会很有用。

#### “phpmailer” （类别）
PHPMailer 配置（用于双因素认证和电子邮件通知）。

##### “event_log” `[string]`
- 用于记录与 PHPMailer 相关的所有事件的文件。请指定一个文件名，或留空以禁用。

有用提示：您可以使用时间格式占位符，将日期/时间信息附加到日志文件名中。 可用的时间格式占位符显示在<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>处。

##### “enable_two_factor” `[bool]`
- 此指令决定是否对前端帐户使用 2FA。

##### “enable_notifications” `[string]`
- 如果要在上传被阻止时通过电子邮件收到通知，请在此处指定收件人的电子邮件地址。

##### “skip_auth_process” `[bool]`
- 将此指令设为 `true` 会指示 PHPMailer 跳过通过 SMTP 发送电子邮件时通常会发生的正常认证过程。 应当避免这样做，因为跳过此过程可能会使外发电子邮件暴露在 MITM 攻击之下；但在此过程导致 PHPMailer 无法连接到 SMTP 服务器的情况下，可能有必要这样做。

##### “host” `[string]`
- 用于外发电子邮件的 SMTP 主机。

##### “port” `[int]`
- 用于外发电子邮件的端口号。 默认 = 587。

##### “smtp_secure” `[string]`
- 通过 SMTP 发送电子邮件时使用的协议（TLS 或 SSL）。

```
smtp_secure
├─default ("-")
├─tls ("TLS")
└─ssl ("SSL")
```

##### “smtp_auth” `[bool]`
- 此指令决定是否对 SMTP 会话进行身份验证（通常无需更改）。

##### “username” `[string]`
- 通过 SMTP 发送电子邮件时使用的用户名。

##### “password” `[string]`
- 通过 SMTP 发送电子邮件时使用的密码。

##### “set_from_address” `[string]`
- 通过 SMTP 发送电子邮件时使用的发件人地址。

##### “set_from_name” `[string]`
- 通过 SMTP 发送电子邮件时使用的发件人名称。

##### “add_reply_to_address” `[string]`
- 通过 SMTP 发送电子邮件时使用的回复地址。

##### “add_reply_to_name” `[string]`
- 通过 SMTP 发送电子邮件时使用的回复名称。

---


### 6. <a name="SECTION6"></a>特征码格式

phpMussel特征码文件前9个字节（`[x0-x8]`）是`phpMussel`。 它作为一个“魔术数字”【magic number】，将其标识为特征码文件（这有助于防止phpMussel意外地尝试使用文件不是特征码文件）。 下一个字节`[x9]`标识特征码文件的类型。 这一点必须知道以便能够正确解释特征码文件。 以下类型的特征码文件被认可：

类型 | 字节 | 说明
---|---|---
`General_Command_Detections` | `0?` | 为CSV（逗号分隔值）特征码文件。 值（特征码）是在文件中查找的十六进制编码字符串。 这里的特征码没有任何名称或其他详细信息（只有要检测的字符串）。
`Filename` | `1?` | 为文件名特征码。
`Hash` | `2?` | 为哈希特征码。
`Standard` | `3?` | 为与文件内容直接工作的特征码文件。
`Standard_RegEx` | `4?` | 为与文件内容直接工作的特征码文件。 特征码可以包含正则表达式。
`Normalised` | `5?` | 为用于ANSI标准化文件内容的特征码文件。
`Normalised_RegEx` | `6?` | 为用于ANSI标准化文件内容的特征码文件。 特征码可以包含正则表达式。
`HTML` | `7?` | 为用于HTML标准化文件内容的特征码文件。
`HTML_RegEx` | `8?` | 为用于HTML标准化文件内容的特征码文件。 特征码可以包含正则表达式。
`PE_Extended` | `9?` | 为使用PE元数据的特征码文件（但不PE部分元数据）。
`PE_Sectional` | `A?` | 为使用PE部分元数据的特征码文件。
`Complex_Extended` | `B?` | 为使用各种规则的特征码文件，基于由phpMussel 生成的扩展元数据。
`URL_Scanner` | `C?` | 为使用URL 的特征码文件。

下一个字节`[x10]` 是一个换行符`[0A]`，并结束phpMussel特征码文件头。

之后的每个非空行都是特征码或规则。 每个特征码或规则占用一行。 支持的特征码格式如下所述。

#### *文件名特征码*
所有文件名特征码跟随格式：

`NAME:FNRX`

`NAME` 是名援引为特征码和`FNRX` 是正则表达式匹配文件名（未编码）为。

#### *哈希特征码*
所有哈希特征码跟随格式：

`HASH:FILESIZE:NAME`

`HASH` 是全文件的哈希（通常是MD5、SHA1、或SHA256），`FILESIZE` 是总文件大小和`NAME` 是名援引为特征码。

#### *移植可执行【PE】部分特征码*
所有移植可执行【PE】部分特征码跟随格式：

`SIZE:HASH:NAME`

`HASH` 是一个MD5哈希的一个部分的一个移植可执行【PE】文件，`SIZE` 是总大小的该部分和`NAME` 是名援引为特征码。

#### *移植可执行【PE】扩展特征码*
所有移植可执行【PE】扩展特征码跟随格式：

`$VAR:HASH:SIZE:NAME`

`$VAR` 是移植可执行【PE】变量名匹配为，`HASH` 是一个MD5哈希的该变量，`SIZE` 是总大小的该变量和 `NAME` 是名援引为特征码。

#### *复杂扩展特征码*
复杂扩展特征码是宁不同从其他可能phpMussel特征码类型，在某种意义上说，什么他们匹配针对是指定通过这些特征码他们自己和他们可以匹配针对多重标准。 多重标准是分隔通过【;】和匹配类型和匹配数据的每多重标准是分隔通过【:】以确保格式为这些特征码往往看起来有点像：

`$变量1:某些数据;$变量2:某些数据;特征码等`

可用的“匹配类型”取决于在处理这些特征码时，扫描程序所能获取到的变量。

#### *一切其他*
所有其他特征码跟随格式：

`NAME:HEX:FROM:TO`

`NAME` 是名援引为特征码和 `HEX` 是一个十六进制编码分割的文件意味被匹配通过有关特征码。 `FROM` 和 `TO` 是可选参数，说明从哪里和向哪里在源数据匹配针对。 当省略 `FROM` 和 `TO`（或使用 `*`）时，不设任何限制，特征码会针对全部源数据进行检查。 对于不包含正则表达式的特征码，还可以选择使用 `>` 作为分隔符将 `HEX` 拆分为多个部分；在这种情况下，每个部分都必须按相同顺序依次出现。

偏移量按特征码文件所处理的数据的字节数计算（具体取决于上面列出的类型，即文件内容、ANSI 规范化后的文件内容或 HTML 规范化后的文件内容）。 `FROM` 和 `TO` 可接受以下值：

值 | 适用于 | 说明
---|---|---
`*` | FROM, TO | 无限制。
`N`（非负整数） | FROM | 跳过前 N 个字节。
`N`（非负整数） | TO | 仅检查 N 个字节，从 FROM 指定的起点开始（因此，TO 是 FROM 之后要检查的字节数，而不是从数据开头起算的位置）。
`A` | FROM | 特征码必须与数据的最开头处匹配。
`Z` | TO | 特征码必须与数据的最末尾处匹配（`A` 和 `Z` 可以组合使用）。
`SEn` | FROM | 仅检查文件中编号为 n 的节（从 0 开始计数），忽略 TO。
`Sn` | FROM | 从文件中编号为 n 的节（从 0 开始计数）的开头开始。
`Sn+N` | FROM | 从编号为 n 的节的开头起向后偏移 N 个字节处开始。
`SL` | FROM | 从最后一个节的开头开始。
`SL+N` | FROM | 从最后一个节的开头起向后偏移 N 个字节处开始。

备注：

- 节仅存在于可移植可执行（PE）文件中。 当文件中没有特征码所引用的节时，特征码会针对全部数据进行检查。
- 当 `+N` 值后面跟着的不是数字时（例如 `SL+0,4000`，其他扫描程序会把第二个数字用作“最大偏移量”），只使用第一个数字，其余部分会被忽略（特征码从该起始位置起向后检查，不设最大偏移量）。
- 节的值指的是文件在磁盘上的实际状态，因此它们主要对直接处理文件内容的特征码文件有意义。
- 任何其他无法按数字读取的内容都会被当作零处理。
- 对于包含正则表达式的特征码，`A` 和 `Z` 会分别作为数据开头（`\A`）和数据末尾（`$`）的锚点应用。

#### *正则表达式/REGEX*
任何形式的正则表达式了解和正确地处理通过 PHP 应还会正确地了解和处理通过 phpMussel 和它的特征码。 然而，我将建议采取极端谨慎当写作新正则表达式为基础的特征码，因为，如果您不完全肯定什么您被做，可以有很不规则和/或意外结果。 看一眼的 phpMussel 源代码如果您不完全肯定的上下文其中正则表达式语句被处理。 还，记得，所有语句（除外为文件名，存档元数据和 MD5 语句）必须是十六进制编码（和除外为语句句法，还，当然）！

由于模式以十六进制编码，长串的“任意字节”会写成成对的任意字符，例如用 `(?:..){11060,}` 表示“至少 11060 个字节”。 PCRE（PHP 使用的正则表达式引擎）会分别编译组中的每一次重复，并限制模式的编译后大小，因此，重复一个组数千次的模式可能会编译失败（“regular expression is too large”）。 无法编译的特征码永远无法匹配任何内容，而 PHP 也不会告知您。

为避免这种情况，phpMussel 在加载用于文件内容、规范化数据和 HTML 规范化数据的正则表达式特征码时，会自动重写此类重复。 只要 N 为 256 或更大，完全按 `(?:..){N}`、`(?:..){N,}` 或 `(?:..){N,M}` 写出的重复就会被重写为编译后体积小得多的等效形式（例如，`(?:..){11060,}` 会变成 `.{22120}(?:..)*`，而 `(?:..){400,500}` 会变成 `.{800}(?:..){0,100}`）。 但有以下限制：

- 只有恰好为 `(?:..)` 的重复才会被重写，并且仅在 2N 不超过 65535 时才会重写（否则模式会保持原样，仍可能编译失败）。
- 只有重复的必需部分（N）会被缩小。 范围的可选部分（M 减 N）不会被缩小，因此，允许数千个可选字节的范围仍可能编译失败。
- 文件名特征码以及任何其他正则表达式不会被重写。
- 编写新特征码时，若要匹配 N 个字节的连续数据，请使用 `.{2N}`（而不是 `(?:..){N}`）；若要匹配任意长度的连续数据，请使用 `(?:..)*`。
- 此行为仅已在 PHP 7.3 及以上版本中测试过（PHP 7.2 使用的是较旧版本的 PCRE）。

---


### 7. <a name="SECTION7"></a>已知的兼容问题

#### 杀毒软件兼容性

过去，phpMussel 与某些杀毒软件厂商之间偶尔会出现兼容性问题。 在有条件的情况下，我会将 phpMussel 代码库的最新可用版本提交至 VirusTotal 进行检测；若检测出任何问题，我便会在此处记录下来。

当我最近检查 （2026 年 12 月 26 日） 时，没有任何问题的报告。

我不检查特征码文件，文档或其他外围内容。 当其他防病毒解决方案检测到特征码文件时，它们总是会引起一些误报（假阳性）。 因此，我强烈建议，如果您打算在已经存在另一种防病毒解决方案的计算机上安装 phpMussel，将 phpMussel 特征码文件列入白名单。

*另请参阅：[兼容性图表](https://maikuolan.github.io/Compatibility-Charts/)。*

---


### 8. <a name="SECTION8"></a>常见问题（FAQ）

- [特征码多久更新一次？](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [我在使用phpMussel时遇到问题和我不知道该怎么办！请帮忙！](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [我想使用phpMussel v3与早于7.2.0的 PHP版本；您能帮我吗？](#user-content-MINIMUM_PHP_VERSION_V3)
- [我可以使用单个phpMussel安装来保护多个域吗？](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [我不想费心安装这个并让它与我的网站配合使用；我可以直接付钱请您全权代办吗？](#user-content-PAY_YOU_TO_DO_IT)
- [我可以聘请您或本项目的任何开发者从事私人工作吗？](#user-content-HIRE_FOR_PRIVATE_WORK)
- [我需要专家级的修改、定制等；您能帮我吗？](#user-content-SPECIALIST_MODIFICATIONS)
- [我是开发人员、网站设计师或程序员。 我可以接受或提供与本项目相关的工作吗？](#user-content-ACCEPT_OR_OFFER_WORK)
- [我想为这个项目做出贡献；我可以这样做吗？](#user-content-WANT_TO_CONTRIBUTE)
- [扫描时如何访问文件的具体细节？](#user-content-SCAN_DEBUGGING)
- [黑名单 – 白名单 – 灰名单 – 他们是什么，我如何使用它们？](#user-content-BLACK_WHITE_GREY)
- [“PDO DSN”是什么？如何将 PDO 与 phpMussel 一起使用？](#user-content-HOW_TO_USE_PDO)
- [我的上传工具是异步的（例如，使用ajax，ajaj，json等）。当上传阻止时，我看不到任何特殊消息或警告。发生了什么？](#user-content-AJAX_AJAJ_JSON)
- [phpMussel 可以检测EICAR吗？](#user-content-DETECT_EICAR)
- [phpMussel 在扫描压缩包和压缩文件时如何保护自身？](#user-content-ARCHIVE_SAFEGUARDS)
- [phpMussel 会扫描 PDF 文档和 Microsoft Office 文档中的哪些内容？](#user-content-PDF_OLE_SCANNING)

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>特征码多久更新一次？

更新频率根据相关的特征码文件而有所不同。 所有的 phpMussel特征码文件的维护者通常尽量保持他们的特征码为最新，但是因为我们所有人都有各种其他承诺，和因为我们的生活超越了项目，和因为我们不得到经济补偿/付款为我们的项目的努力，无法保证精确的更新时间表。 通常，特征码被更新每当有足够的时间。 帮助总是感谢，如果你愿意提供任何。

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>我在使用phpMussel时遇到问题和我不知道该怎么办！请帮忙！

- 您使用软件的最新版本吗？您使用特征码文件的最新版本吗？如果这两个问题的答案是不，尝试首先更新一切，然后检查问题是否仍然存在。 如果它仍然存在，继续阅读。
- 您检查过所有的文档吗？如果没有做，请这样做。 如果文档不能解决问题，继续阅读。
- 您检查过[issues页面](https://github.com/phpMussel/phpMussel/issues)吗？检查是否已经提到了问题。 如果已经提到了，请检查是否提供了任何建议，想法或解决方案。 按照需要尝试解决问题。
- 如果问题仍然存在，请通过在issues页面上创建新issue寻求帮助。

#### <a name="MINIMUM_PHP_VERSION_V3"></a>我想使用phpMussel v3与早于7.2.0的 PHP版本；您能帮我吗？

不能。PHP≥7.2 是 phpMussel v3的最低要求。

*另请参阅：[兼容性图表](https://maikuolan.github.io/Compatibility-Charts/)。*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>我可以使用单个phpMussel安装来保护多个域吗？

可以。

#### <a name="PAY_YOU_TO_DO_IT"></a>我不想费心安装这个并让它与我的网站配合使用；我可以直接付钱请您全权代办吗？

也许。 这是根据具体情况考虑的。 告诉我们您需要什么，您提供什么，和我们会告诉您是否可以帮忙。

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>我可以聘请您或本项目的任何开发者从事私人工作吗？

*参见上文。*

#### <a name="SPECIALIST_MODIFICATIONS"></a>我需要专家级的修改、定制等；您能帮我吗？

*参见上文。*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>我是开发人员、网站设计师或程序员。 我可以接受或提供与本项目相关的工作吗？

可以。 我们的许可证并不禁止这一点。

#### <a name="WANT_TO_CONTRIBUTE"></a>我想为这个项目做出贡献；我可以这样做吗？

可以。 对项目的贡献是欢迎。 有关详细信息，请参阅“CONTRIBUTING.md”。

#### <a name="SCAN_DEBUGGING"></a>扫描时如何访问文件的具体细节？

在启动扫描之前，请分配一个数组以用于此目的。

在下面的例子中，`$Foo` 是分配以用于此目的。 扫描 `/文件/路径/...` 后，关于 `/文件/路径/...` 所包含的文件的信息将包含在 `$Foo` 中。

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);

$Scanner->setScanDebugArray($Foo);

$Results = $Scanner->scan('/文件/路径/...');

var_dump($Foo);
```

数组是多维的。 元素表示扫描的每个文件。 子元素表示这些文件的详细信息。 子要素如下：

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

*† - 在缓存结果中没有提供 （仅在新的扫描结果中提供）。*

*‡ - 仅在扫描PE文件时提供。*

如果您想，可以通过使用以下命令来破坏此数组：

```PHP
$Scanner->destroyScanDebugArray($Foo);
```

#### <a name="BLACK_WHITE_GREY"></a>黑名单 – 白名单 – 灰名单 – 他们是什么，我如何使用它们？

这些术语在不同的上下文中表达不同的含义。 在 phpMussel 中，有三个使用这些术语的上下文：文件大小响应，文件类型响应，和特征码灰名单。

为了以最低的处理成本达到理想的效果，phpMussel在实际扫描文件之前可以检查一些简单的事情，如文件的大小，名称和扩展名。 例如；如果文件太大，或者其扩展名表示在我们的网站上我们不想要的文件类型，我们可以立即标记文件，并且不需要扫描它。

文件大小响应是 phpMussel在文件超出指定限制时响应的方式。 没有涉及实际列表，但根据文件的大小，文件可能会在黑名单，白名单或灰名单中被有效考虑了。 存在两种不同的可选配置指令来分别指定限制和期望的响应。

文件类型响应是 phpMussel在文件扩展名时响应的方式。 存在三种不同的可选配置指令，用于明确指定哪些扩展应在黑名单，白名单和灰名单中位于。 如果文件的扩展名分别与指定的扩展名匹配，则可以在黑名单，白名单或灰名单中该文件有效地考虑了。

在这两种上下文中，在白名单上意味着它不应该被扫描或标记；在黑名单上意味着它应该被标记（因此不需要扫描它）；和在灰名单上意味着需要进一步的分析来确定是否我们应该标记它（即，它应该被扫描）。

特征码灰名单是基本上应该忽略的特征码列表（这在文档中已经简要地提到了）。 当灰名单上的特征码被触发时，phpMussel继续通过其特征码工作，并且对于在灰名单上的特征码不要采取任何特殊行动。 没有特征码黑名单，因为隐含的行为无论和触发特征码的正常的行为是一样的，并且没有特征码白名单，因为考虑到phpMussel 的正常的工作方式以及它的已有的功能，隐含的行为不会有意义。

如果您需要解决由特定特征码造成的问题，并且不想禁用或卸载整个特征码文件，则特征码灰名单很有用。

#### <a name="HOW_TO_USE_PDO"></a>“PDO DSN”是什么？如何将 PDO 与 phpMussel 一起使用？

“PDO” 是 “[PHP Data Objects](https://www.php.net/manual/zh/intro.pdo.php)” 的首字母缩写（它的意思是“PHP数据对象”）。 它为PHP提供了一个接口，使其能够连接到各种PHP应用程序通常使用的某些数据库系统。

“DSN” 是 “[data source name](https://en.wikipedia.org/wiki/Data_source_name)” 的首字母缩写（它的意思是“数据源名称”）。 “PDO DSN”向PDO描述了它应如何连接到数据库。

phpMussel 可以选择使用 PDO 进行缓存。 要使其正常工作，您需要相应地配置 phpMussel（启用 PDO），为 phpMussel 创建一个要使用的新数据库（如果您尚未确定要供 phpMussel 使用的数据库），并按照下面描述的结构在数据库中创建一个新表。

当数据库连接成功，但必要的表不存在时，phpMussel 将尝试自动创建该表。 但是，此行为尚未经过广泛测试，因此无法保证成功。

当然，这仅在您确实希望 phpMussel 使用 PDO 时适用。 如果您对 phpMussel 使用平面文件缓存（按其默认配置）或所提供的任何其他缓存选项感到满意，就无需设置任何数据库或数据表。

下面描述的结构使用“phpmussel”作为其数据库名称，但您可以使用任何想要的数据库名称，只要在 DSN 配置中使用相同的名称即可。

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

phpMussel 的 `pdo_dsn` 应配置如下。

```
取决于所使用的数据库驱动程序……
├─4d （警告：实验性，未经测试，不建议！）
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └用于查找数据库的主机。
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └要使用的数据库名称。
│                │              │
│                │              └用于连接主机的端口号。
│                │
│                └用于查找数据库的主机。
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └要使用的数据库名称。
│    │          │
│    │          └用于查找数据库的主机。
│    │
│    └可能的值：“mssql”、“sybase”、“dblib”。
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├可以是本地数据库文件的路径。
│                    │
│                    ├也可以指定主机和端口号。
│                    │
│                    └如果要使用此功能，请参阅 Firebird 文档。
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └要连接的已编目数据库。
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └要连接的已编目数据库。
├─mysql （最推荐！）
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └用于连接主机的端口号。
│                 │            │
│                 │            └用于查找数据库的主机。
│                 │
│                 └要使用的数据库名称。
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├可以引用特定的已编目数据库。
│               │
│               ├也可以指定主机和端口号。
│               │
│               └如果要使用此功能，请参阅 Oracle 文档。
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├可以引用特定的已编目数据库。
│         │
│         ├也可以指定主机和端口号。
│         │
│         └如果要使用此功能，请参阅 ODBC/DB2 文档。
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └要使用的数据库名称。
│               │              │
│               │              └用于连接主机的端口号。
│               │
│               └用于查找数据库的主机。
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └要使用的本地数据库文件路径。
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └要使用的数据库名称。
                   │         │
                   │         └用于连接主机的端口号。
                   │
                   └用于查找数据库的主机。
```

如果不确定 DSN 的某个部分该填什么，请先检查它在不做任何更改的情况下是否能正常工作。

请注意， `pdo_username` 和 `pdo_password` 应与您为数据库选择的用户名和密码相同。

#### <a name="AJAX_AJAJ_JSON"></a>我的上传工具是异步的（例如，使用ajax，ajaj，json等）。当上传阻止时，我看不到任何特殊消息或警告。发生了什么？

这很正常。 phpMussel 的标准“上传被拒绝”页面作为HTML。 对于典型的同步请求应该足够了，但是如果您的上传工具需要一些不同的东西，可能还不够。 如果您的上传工具是异步的，或者希望异步提供上传状态，为了使phpMussel能够满足您的上传工具的需求，您可以尝试做一些事情。

1. 创建自定义输出模板以提供HTML以外的东西。
2. 创建自定义插件以完全绕过标准的“上传被拒绝”页面并在上传被阻止时让上传处理程序执行其他操作（上传处理程序提供了一些插件挂钩，可能有用）。
3. 完全禁用上传处理程序，而是只从您的上传工具中调用phpMussel API。

#### <a name="DETECT_EICAR"></a>phpMussel 可以检测EICAR吗？

可以。 用于检测EICAR的特征码包含在“phpMussel标准正则表达式特征码文件”中（`phpmussel_regex.db`）。 只要安装并激活了该特征码文件，phpMussel就应该能够检测到EICAR。 由于ClamAV数据库还包含许多专门用于检测EICAR的特征码，因此ClamAV 可以轻松检测EICAR，但是由于phpMussel仅利用了ClamAV提供的全部特征码中的一部分，因此它们本身可能不足以使phpMussel检测EICAR。 检测它的能力还可能取决于您的确切配置。

#### <a name="ARCHIVE_SAFEGUARDS"></a>phpMussel 在扫描压缩包和压缩文件时如何保护自身？

压缩包和压缩文件可用于隐藏恶意内容，也可用于攻击扫描程序本身（例如，一个非常小的文件膨胀成极其庞大的数据量，把压缩包层层嵌套至极其夸张的深度，或者压缩包中包含自身的副本）。 针对这些情况，phpMussel 采取了多项安全防护措施：

- **递归深度：** 压缩包内的压缩包只会扫描到 `max_recursion` 指定的深度（默认为 3）。 任何嵌套层级更深的内容都会被检测为“已超过递归深度限制”。
- **Quine：** 就压缩包而言，“Quine”是指包含自身精确副本（或包含它的任何压缩包的精确副本）的压缩包或压缩文件；这会让递归解包压缩包的扫描程序一直运行，直到资源耗尽。 这类文件会被检测为“Quine”，并且不会被继续解包。
- **大小限制：** `max_decompressed_entry_size` 和 `max_decompressed_total_size` 指令限制了已解包内容的大小上限。 超出限制的内容会被截断（限制范围内的内容仍会被扫描），并且该扫描会被标记为部分扫描（请参阅[扫描程序 API](#user-content-SECTION3)）。 当 PHP 可用内存不足时，这些限制会自动降低。
- **文件数量：** `max_files_in_archives` 指令限制从单个压缩包内扫描的文件数量（默认不设限制）。
- **层数与时间：** 压缩数据内部的压缩数据（例如，一个 GZ 文件包含一个 BZ 文件，而该 BZ 文件又包含……）最多只会解包 16 层，并且解包压缩文件受时间预算限制（当 PHP 限制执行时间时，为 PHP 的 `max_execution_time` 的三分之一；否则为 30 秒）。
- **加密：** 由于无法扫描加密压缩包（以及其他加密容器，例如受密码保护的 PDF 文档和 Microsoft Office 文档）的内容，可以使用 `block_encrypted_archives` 指令来阻止它们。

大多数格式由 phpMussel 自身的代码解包，但有些格式依赖 PHP 扩展（ZIP 依赖 `zip`，RAR 依赖 `rar`，LZF 依赖 `lzf`，BZ 依赖 `bz2`；有些格式使用 `zlib` 处理 deflate 压缩的内容）。 当某个扩展缺失时，依赖该扩展的格式就无法解包。

#### <a name="PDF_OLE_SCANNING"></a>phpMussel 会扫描 PDF 文档和 Microsoft Office 文档中的哪些内容？

每个文件首先都会作为一个整体被扫描。 对于按原样存储的内容，这已经足够；但对于以转换后的形式（例如压缩）存储的内容则不够，因为如果不先解码，特征码就无法看到这些内容。 因此，对于 PDF 文档和 OLE 复合文件（后者的二进制格式既用于 DOC、XLS 和 PPT 等旧版 Microsoft Office 文档，也用于现代 Office 文档中的 `vbaProject.bin` 宏部件），phpMussel 会解码此类内容并一并扫描，其处理方式与处理压缩包内容的方式大致相同：

- **PDF 文档：**
  - 嵌入的文件（按其真实名称扫描；如果它们本身是压缩包或文档，则还会被依次扫描）。
  - JavaScript。
  - 对象流的解码后内容，因为否则压缩会让特征码看不到诸如启动和打开操作之类的内容。
  - 不依赖文档的交叉引用数据（在恶意文件中，这些数据经常被损坏或伪造）。 相反，会检查文件中找到的每一个对象，包括增量更新遗留下来的已被取代的修订。
- **OLE 复合文件：**
  - VBA 宏源代码（以压缩形式存储，扫描时会被解压）。
  - 文档中嵌入的对象（例如，嵌入到 Word 或 Excel 文档中的文件，以及 PowerPoint 演示文稿的嵌入对象），这些对象也会被依次扫描，包括其中的任何宏。
  - 现代 Office 文档（DOCX、XLSX、PPTX 等）和 OpenDocument 文件是 ZIP 压缩包，因此会按压缩包扫描，包括其中的任何宏部件。

适用的限制与压缩包相同：`max_decompressed_entry_size` 和 `max_decompressed_total_size` 指令限制解码内容的总量（超出限制的内容会被截断，并且扫描会被标记为部分扫描）；从单个 PDF 文档所能获取的条目数量有限；当启用 `block_encrypted_archives` 时，加密的 PDF 文档和 Office 文档会被阻止（否则，由于无法扫描加密内容，扫描会被标记为部分扫描）。 有关部分扫描的报告方式，请参阅[扫描程序 API](#user-content-SECTION3)。

---


### 9. <a name="SECTION9"></a>法律信息

#### 9.0 章节前言

本文档章节描述了有关该软件包的使用和实施的可能法律考虑事项，并提供一些基本的相关信息。 这对于一些用户来说可能很重要，作为确保遵守其运营所在国家可能存在的任何法律要求的一种手段。 一些用户可能需要根据这些信息调整他们的网站政策。

首先，请认识到我（软件包作者）不是律师或合格的法律专业人员。 因此，我无法提供法律建议。 此外，在某些情况下，不同国家和地区的具体法律要求可能会有所不同。 这些不同的法律要求有时可能会相互矛盾（例如：支持[隐私权](https://zh.wikipedia.org/wiki/%E9%9A%90%E7%A7%81%E6%9D%83)和[被遗忘权](https://zh.wikipedia.org/wiki/%E8%A2%AB%E9%81%BA%E5%BF%98%E6%AC%8A)的国家，与倾向于广泛数据保留的国家相比）。 还要考虑到对软件包的访问不限于特定的国家或辖区，因此，软件包用户群很可能在地理上多样化。 考虑到这些因素，我无法就所有方面、对所有用户说明“法律合规”意味着什么。 不过，我希望这里的信息能够帮助您自行决定在软件包的上下文中保持法律合规所必须做什么。 如果您对此处的信息有任何疑问或担忧，或者您需要从法律角度提供更多帮助和建议，我会建议咨询合格的法律专业人员。

#### 9.1 责任与免责

正如软件包许可证已声明的那样，本软件包不提供任何担保。 这包括（但不限于）所有责任范围。 为了您的方便，该软件包已提供给您。 希望它会有用，它会为你带来一些好处。 但是，使用或实施该软件包是您自己的选择。 您不是被迫使用或实施该软件包，但是当您这样做时，您需要对该决定负责。 对于您所做决定的后果，我以及任何其他软件包贡献者均不承担法律责任，无论是直接的、间接的、暗示的还是其他方式的。

#### 9.2 第三方

取决于其确切的配置和实施，在某些情况下，该软件包可能与第三方进行通信和共享信息。 在某些情况下，某些辖区可能会将此信息定义为“[个人可识别信息](https://zh.wikipedia.org/wiki/%E5%80%8B%E4%BA%BA%E5%8F%AF%E8%AD%98%E5%88%A5%E8%B3%87%E8%A8%8A)”（PII）。

这些信息如何被这些第三方使用，是受这些第三方制定的各种政策的约束，并且超出了本文档的范围。 但是，在所有这些情况下，与这些第三方共享信息的功能可以禁用。 在所有这些情况下，如果您选择启用它，您有责任自行研究与此相关的任何疑虑（例如，您对这些第三方在隐私、安全以及 PII 使用方面的做法有所担心）。 如果存在任何疑问，或者您对PII方面的这些第三方的行为不满意，最好不要与这些第三方共享任何信息。

为透明起见，下面说明了所共享信息的类型以及与谁共享。

##### 9.2.1 URL扫描程序

上文件上传中找到的 URL 可能会与Google安全浏览API共享，取决于软件包的具体配置方式。 Google安全浏览API的使用需要API密钥，因此默认情况下是禁用。

*相关配置指令：*
- `urlscanner` -> `google_api_key`

##### 9.2.2 VIRUS TOTAL

当phpMussel扫描文件上传时，这些文件的哈希值可能会与Virus Total API共享，具体取决于软件包的配置方式。 有计划在未来的某个时候能够共享整个文件，但目前该软件包不支持该功能。 Virus Total API的使用需要API密钥，因此默认情况下是禁用。

与Virus Total共享的信息（包括文件和相关文件元数据）也可能与其合作伙伴，关联公司以及其他各方共享用于研究目的。 这在他们的隐私政策中有更详细的描述。

*看到： [Privacy Policy &ndash; VirusTotal](https://support.virustotal.com/hc/en-us/articles/115002168385-Privacy-Policy).*

*相关配置指令：*
- `virustotal` -> `vt_public_api_key`

#### 9.3 日志记录

由于多种原因，日志记录是 phpMussel 的重要组成部分。 当没有日志记录时，可能难以诊断和假阳性，可能很难确定phpMussel在某些情况下的表现如何，也难以确定其不足之处，以及可能需要相应地如何更改配置或特征码，以使其继续按预期运行。 无论如何，部分用户可能不希望记录日志，而且这完全是可选的。 在 phpMussel 中，默认情况下，日志记录处于禁用状态。 要启用它，必须相应地配置phpMussel。

另外，日志记录是否合法，以及合法允许的范围（例如，可记录的信息类型，多长时间，在什么情况下），可以变化，具体取决于管辖区域和phpMussel 的实施上下文（例如，您以个人身份还是公司实体身份运营、以商业还是非商业方式运营等）。 因此，仔细阅读本节可能对您有用。

phpMussel 可以执行多种类型的日志记录。 不同类型的日志记录涉及不同类型的信息，出于各种原因。

##### 9.3.0 扫描日志

当在程序包配置中启用时，phpMussel保存文件扫描日志。 此类日志记录有两种不同的格式：
- 人类可读的日志文件。
- 序列化日志文件。

人类可读日志文件的条目通常看起来像这样（作为示例）：

```
Sun, 19 Jul 2020 13:33:31 +0800 开始。
→ 正在检查“ascii_standard_testfile.txt”。
─→ 检测phpMussel-Testfile.ASCII.Standard（ascii_standard_testfile.txt）！
Sun, 19 Jul 2020 13:33:31 +0800 完了。
```

扫描日志条目通常包括以下信息：
- 扫描文件的日期和时间。
- 扫描的文件的名称。
- 文件中检测到的内容（如果检测到任何内容）。

*相关配置指令：*
- `general` -> `scan_log`
- `general` -> `scan_log_serialized`

当这些指令保留为空时，此类日志记录将保持禁用状态。

##### 9.3.1 上传日志

在程序包配置中启用时，phpMussel会保留已阻止的上传日志。

*日志条目示例：*

```
日期: Sun, 19 Jul 2020 13:33:31 +0800
IP 地址: 127.0.0.x
== 扫描结果（为什么标记） ==
检测phpMussel-Testfile.ASCII.Standard（ascii_standard_testfile.txt）！
== 哈希特征码重建 ==
dcacac499064454218823fbabff7e09b5b011c0c877ee6f215f35bffb195b6e9:654:ascii_standard_testfile.txt
隔离为“1595142388-2e017ea9ac1478e45dc15794a1fc18c0.qfu”。
```

这些日志条目通常包括以下信息：
- 上传被阻止的日期和时间。
- 上传源自的 IP 地址。
- 文件被阻止的原因（检测到的内容）。
- 被阻止文件的名称。
- 被阻止文件的大小和校验和。
- 是否文件被隔离，以及内部名称是什么。

*相关配置指令：*
- `web` -> `uploads_log`

##### 9.3.2 前端日志记录

此类日志记录涉及前端登录尝试，仅在用户尝试登录前端时才会发生（假设启用了前端访问）。

前端日志条目包含尝试登录的用户的 IP 地址，尝试发生的日期和时间以及尝试的结果（登录成功或失败）。 前端日志条目通常看起来像这样（作为示例）：

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - 已登录。
```

*相关配置指令：*
- `general` -> `frontend_log`

##### 9.3.3 日志轮转

您可能希望在一段时间后清除日志，或者可能被法律要求这样做（即，您合法保留日志的时间可能受法律限制）。 您可以通过在日志文件名中包含日期/时间标记（例如，`{yyyy}-{mm}-{dd}.log`），然后启用日志轮转来实现这一点（日志轮转允许您在超出指定限制时对日志文件执行某些操作）。

例如：如果法律要求我在 30 天后删除日志，我可以在我的日志文件的名称中指定 `{dd}.log` （`{dd}` 代表天），将 `log_rotation_limit` 的值设置为 30，并将 `log_rotation_action` 的值设置为 `Delete`。

相反，如果您需要长时间保留日志，您可以选择完全不使用日志轮转，或者将 `log_rotation_action` 的值设置为 `Archive`，以压缩日志文件，从而减少它们占用的磁盘空间总量。

*相关配置指令：*
- `general` -> `log_rotation_limit`
- `general` -> `log_rotation_action`

##### 9.3.4 日志截断

如有需要，您也可以在日志文件超过特定大小时对其进行截断。

*相关配置指令：*
- `general` -> `truncate`

##### 9.3.5 IP 地址假名化

首先，如果您不熟悉这个术语，“假名化”是指对个人数据进行处理，使其在没有补充信息的情况下无法再与任何特定的“数据主体”关联，并且此类补充信息被单独保存，同时采取技术和组织措施，确保个人数据不能被识别到任何自然人。

以下资源可以帮助更详细地解释它：
- [[trust-hub.com] What is pseudonymisation?](https://www.trust-hub.com/news/what-is-pseudonymisation/)
- [[Wikipedia] 假名化](https://zh.wikipedia.org/wiki/%E5%81%87%E5%90%8D%E5%8C%96)

您可能被法律要求对所收集、处理或存储的任何 PII 进行假名化或匿名化。 虽然这一概念已经存在多年，但 GDPR/DSGVO 明确提到并特别鼓励“假名化”。

如果您希望，phpMussel 可以在记录日志时对 IP 地址进行假名化。 此时，IPv4 地址的最后八位字节，以及 IPv6 地址的第二部分之后的所有内容，将由“x”表示（这实际上会将 IPv4 地址归并到其所属第 24 个子网的初始地址，并将 IPv6 地址归并到其所属第 32 个子网的初始地址）。

*相关配置指令：*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 统计

phpMussel 可选择跟踪统计信息，例如自特定时间以来扫描和阻止的文件总数。 默认情况下此功能为禁用状态，但可以可通过软件包配置启用此功能。 所跟踪的信息类型不应视为PII。

*相关配置指令：*
- `general` -> `statistics`

##### 9.3.7 加密

phpMussel 不[加密](https://zh.wikipedia.org/wiki/%E5%8A%A0%E5%AF%86)其缓存或任何日志信息。 将来可能会引入缓存和日志加密，但目前没有任何具体的计划。 如果您担心未经授权的第三方获取可能包含 PII 或敏感信息（如缓存或日志）的 phpMussel 部分的访问权限，我建议不要将 phpMussel 安装在可公开访问的位置（例如，在标准 `public_html` 或等效目录之外【可用于大多数标准网络服务器】安装 phpMussel），也我建议对安装目录强制执行适当的限制权限。 如果这还不足以解决您的疑虑，应该配置 phpMussel 为不会首先收集或记录引起您关注的信息类型（例如，通过禁用日志记录）。

#### 9.4 COOKIE

当用户成功登录前端时，phpMussel 设置 cookie 以便能够在后续请求中的记住用户（即，cookie 用于向登录会话验证用户身份）。 在登录页面上，cookie 警告显着显示，警告用户如果他们参与相关操作将设置 cookie。 Cookie 不会在代码库中的任何其他位置设置。

#### 9.5 市场营销和广告

phpMussel 不收集或处理任何信息用于营销或广告目的，既不销售也不从任何收集或记录的信息中获利。 phpMussel 不是商业企业，也不涉及任何商业利益，因此做这些事情没有任何意义。 自项目开始以来就一直如此，今天仍然如此。 此外，这样做将与整个项目的精神和预期目的相悖，并且只要我继续维护项目，永远不会发生。

#### 9.6 隐私政策

在某些情况下，您可能需要依法在您网站的所有页面和部分上清楚地显示您的隐私政策链接。 这对于确保用户充分了解您的隐私惯例、收集的个人可识别信息类型以及您打算如何使用它的是很重要。 为了能够在 phpMussel 的“上传被拒绝”页面上包含这样的链接，提供了配置指令来指定隐私策略的 URL。

*相关配置指令：*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO

“通用数据保护条例”（GDPR）是欧盟的一项法规，自 2018 年 5 月 25 日起生效。 该法规的主要目标是赋予欧盟公民和居民对其个人数据的控制权，并统一欧盟内有关隐私和个人数据的法规。

该法规包含有关处理任何欧盟“数据主体”（任何已识别或可识别的自然人）的“[个人可识别信息](https://zh.wikipedia.org/wiki/%E5%80%8B%E4%BA%BA%E5%8F%AF%E8%AD%98%E5%88%A5%E8%B3%87%E8%A8%8A)”（PII）的具体规定。 要符合该条例，“企业”（按照法规的定义）以及任何相关的系统和流程必须默认实现“隐私始于设计”，必须使用尽可能高的隐私设置，必须对任何存储或处理的信息实施必要的保护措施（包括但不限于对数据进行假名化或完全匿名化），必须清晰且无歧义地声明其收集的数据类型、处理方式、处理原因、保留时长，以及是否与任何第三方共享这些数据、与第三方共享的数据类型、共享方式、共享原因等。

只有在具备该条例所规定的合法依据时，才可以处理数据。 一般而言，这意味着要在合法基础上处理数据主体的数据，必须遵守法律义务，或仅在取得数据主体明确、充分知情且无歧义的同意之后才能进行。

由于该条例的各个方面可能会随时间演变，并为了避免过时信息的传播，从权威来源了解该条例可能更好，而不是简单地在软件包文档中包含相关信息（这些信息最终可能会过时）。

以下是一些推荐用于了解更多信息的资源：
- [史上最严的隐私条例出台，2018年开始执行](https://zhuanlan.zhihu.com/p/20865602)
- [《欧盟数据保护条例》对中国企业的影响 —- 以阿里巴巴集团为例](https://spiegeler.com/%E3%80%8A%E6%AC%A7%E7%9B%9F%E6%95%B0%E6%8D%AE%E4%BF%9D%E6%8A%A4%E6%9D%A1%E4%BE%8B%E3%80%8B%E5%AF%B9%E4%B8%AD%E5%9B%BD%E4%BC%81%E4%B8%9A%E7%9A%84%E5%BD%B1%E5%93%8D-%E4%BB%A5%E9%98%BF%E9%87%8C/)
- [一般資料保護規則](https://zh.wikipedia.org/wiki/%E4%B8%80%E8%88%AC%E8%B3%87%E6%96%99%E4%BF%9D%E8%AD%B7%E8%A6%8F%E5%89%87)
- [REGULATION (EU) 2016/679 OF THE EUROPEAN PARLIAMENT AND OF THE COUNCIL](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex:32016R0679)

---


最后更新：2026 年 12 月 28 日。
