## phpMussel v3のドキュメント（日本語）。

### 目次
- 1. [序文](#user-content-SECTION1)
- 2. [インストール方法](#user-content-SECTION2)
- 3. [使用方法](#user-content-SECTION3)
- 4. [PHPMUSSELの拡張](#user-content-SECTION4)
- 5. [コンフィギュレーション（設定オプション）](#user-content-SECTION5)
- 6. [シグネチャ形式](#user-content-SECTION6)
- 7. [既知の互換性問題](#user-content-SECTION7)
- 8. [よくある質問（FAQ）](#user-content-SECTION8)
- 9. [法的情報](#user-content-SECTION9)

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project change, it doesn't make sense for me to spend money on translations. Because I'm the sole author/developer/maintainer for the project and I'm not a polyglot, any translations I produce are very likely to contain errors. Unfortunately, that isn't likely to change. If you find any such errors, your help in correcting them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too difficult to work with, please refer to the original English source. If a translation is incomprehensible beyond repair, let me know which, and I can delete it. If you're not sure how to create a pull request, please ask; I can help.*

---


### 1. <a name="SECTION1"></a>序文

phpMussel（ピー・エイチ・ピー・マッスル）をご利用いただき、ありがとうございます。 phpMusselは、ClamAVをはじめとするさまざまなシグネチャを利用して、スクリプトを組み込んだシステムにアップロードされるファイルから、トロイの木馬、ウイルス、マルウェア、その他の脅威を検出するために設計されたPHPスクリプトです。

[PHPMUSSEL](https://phpmussel.github.io/) の著作権は2013年以降、[Caleb M (Maikuolan)](https://github.com/Maikuolan)に帰属し、GNU/GPLv2に基づいて提供されます。

本スクリプトはフリーソフトウェアです。フリーソフトウェア財団が発行するGNU一般公衆利用許諾書（バージョン2、またはそれ以降のバージョン）の条項に従い、本スクリプトを再配布および改変できます。本スクリプトは、役に立つことを願って配布されますが、商品性や特定の目的への適合性についての暗黙の保証を含め、いかなる保証も行いません。詳細については、`LICENSE.txt` に収録されているGNU一般公衆利用許諾書を参照してください。この契約書は、以下のURLからも閲覧できます：
- <https://www.gnu.org/licenses/>。
- <https://opensource.org/licenses/>。

プロジェクトの着想と、本スクリプトが利用するシグネチャの提供について、[ClamAV](https://www.clamav.net/)に感謝いたします。ClamAVがなければ、本スクリプトは存在しなかったか、あるいは極めて限られた価値しか持たなかったでしょう。

プロジェクトファイルのホスティングを提供するGitHubとBitbucket、phpMusselが利用するシグネチャの追加提供元である[PhishTank](https://www.phishtank.com/)、[NLNetLabs](https://nlnetlabs.nl/)、[Malware.Expert](https://malware.expert/) をはじめとする提供元、プロジェクトを支援してくださっているすべての方々、言及し忘れたかもしれないすべての方々、そして本スクリプトをご利用いただいたあなたに感謝いたします。

---


### 2. <a name="SECTION2"></a>インストール方法

#### 2.0 Composerを使用したインストール

phpMussel v3をインストールするには、Composerを使用することをお勧めします。

便宜上、最も一般的に必要とされるphpMusselの依存関係は、旧メインリポジトリからインストールできます。

`composer require phpmussel/phpmussel`

または、実装に必要な依存関係を個別に選択することもできます。特定の依存関係のみが必要で、すべては不要という場合もあるでしょう。

phpMusselで何かを行うには、phpMusselのコア・コードベースが必要です：

`composer require phpmussel/core`

phpMusselのフロントエンド管理機能を提供します：

`composer require phpmussel/frontend`

ウェブサイトのファイル・アップロードの自動スキャンを提供します：

`composer require phpmussel/web`

phpMusselをインタラクティブなCLIモード・アプリケーションとして利用する機能を提供します：

`composer require phpmussel/cli`

phpMusselとPHPMailerの間のブリッジを提供し、phpMusselがPHPMailerを使用して二要素認証や、ブロックされたファイルのアップロードに関するメール通知などを行えるようにします：

`composer require phpmussel/phpmailer`

phpMusselが何かを検出できるようにするには、シグネチャをインストールする必要があります。シグネチャ専用のパッケージはありません。シグネチャのインストール方法については、このドキュメントの次のセクションを参照してください。

または、Composerを使用したくない場合は、ここからパッケージ済みのZIPをダウンロードできます。

https://github.com/phpMussel/Examples

パッケージ済みのZIPには、前述の依存関係のすべてと、標準のphpMusselシグネチャ・ファイルがすべて含まれています。また、実装でphpMusselを使用する方法の例もいくつか含まれています。

#### <a name="INSTALLING_SIGNATURES"></a>2.1 シグネチャのインストール

phpMusselが特定の脅威を検出するには、シグネチャが必要です。シグネチャをインストールする主な方法は2つあります：

1. 「SigTool」を使用してシグネチャを生成し、手動でインストールします。
2. 「phpMussel/Signatures」または「phpMussel/Examples」からシグネチャをダウンロードし、手動でインストールします。

##### 2.1.0 「SigTool」を使用してシグネチャを生成し、手動でインストールする

*参照：[SigToolのドキュメント](https://github.com/phpMussel/SigTool#documentation)。*

*注意：SigToolはClamAV由来のシグネチャのみを処理します。phpMusselのテストサンプルの検出に必要なシグネチャや、phpMussel用に特別に記述されたシグネチャなど、他のソースからシグネチャを取得するには、ここで説明する他の方法のいずれかを併用する必要があります。*

##### 2.1.1 「phpMussel/Signatures」または「phpMussel/Examples」からシグネチャをダウンロードし、手動でインストールする

まず、[phpMussel/Signatures](https://github.com/phpMussel/Signatures)を参照してください。リポジトリには、さまざまなGZ圧縮シグネチャ・ファイルが含まれています。それらをインストールするには、必要なファイルをダウンロードして解凍し、インストール先のシグネチャ・ディレクトリにコピーします。

または、[phpMussel/Examples](https://github.com/phpMussel/Examples)から最新のZIPをダウンロードします。そのアーカイブからシグネチャをコピーし、インストール先に貼り付けることができます。

---


### 3. <a name="SECTION3"></a>使用方法

#### 3.0 PHPMUSSELの設定

phpMusselをインストールしたら、設定を行うためにコンフィギュレーション・ファイルが必要です。phpMusselのコンフィギュレーション・ファイルは、INI形式またはYML形式で作成できます。サンプルZIPを使用している場合は、2つのサンプル・コンフィギュレーション・ファイル（`phpmussel.ini` と `phpmussel.yml`）が既にあります。必要に応じて、どちらか一方を使用してください。サンプルZIPを使用していない場合は、新しいファイルを作成する必要があります。

phpMusselのデフォルト設定で満足しており、何も変更したくない場合は、空のファイルをコンフィギュレーション・ファイルとして使用できます。変更したい項目の値のみを設定してください。設定していない項目には、すべてデフォルト値が使用されます。

phpMusselのフロントエンドを使用する場合は、フロントエンドのコンフィギュレーション・ページからすべてを設定できます。ただし、v3以降、フロントエンドのログイン情報はコンフィギュレーション・ファイルに保存されます。そのため、フロントエンドにログインするには、少なくともログイン用のアカウントを設定する必要があります。その後、そのアカウントでログインし、フロントエンドのコンフィギュレーション・ページからその他すべてを設定できます。

以下の抜粋は、ユーザー名「admin」、パスワード「password」の新しいアカウントをフロントエンドに追加します。

INIファイルの場合：

```INI
[user.admin]
password='$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK'
permissions='1'
```

YMLファイルの場合：

```YAML
user.admin:
 password: "$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK"
 permissions: 1
```

コンフィギュレーション・ファイルには任意の名前を付けられます（phpMusselが形式を認識できるよう、拡張子は維持してください）。また、任意の場所に保存できます。ローダーをインスタンス化するときにパスを指定すると、コンフィギュレーション・ファイルの場所をphpMusselに伝えられます。パスを指定しない場合、phpMusselはvendorディレクトリの親ディレクトリでファイルを探します。

Apacheなどの環境では、ファイル名の先頭にドットを付けてコンフィギュレーション・ファイルを隠し、パブリック・アクセスを禁止することもできます。

phpMusselで使用できる各種コンフィギュレーション・ディレクティブの詳細については、このドキュメントのコンフィギュレーションのセクションを参照してください。

#### 3.1 PHPMUSSEL CORE

phpMusselをどのように使用する場合でも、ほとんどすべての実装には少なくとも次のようなコードが含まれます：

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
```

これらのクラスの名前が示すとおり、ローダー（Loader）はphpMusselを使用するための基本的な準備を担当し、スキャナー（Scanner）はすべてのコア・スキャン機能を担当します。

ローダーのコンストラクターは5つのパラメーターを受け入れます（すべて省略可能です）。

```PHP
public function __construct(
    string $ConfigurationPath = '',
    string $CachePath = '',
    string $QuarantinePath = '',
    string $SignaturesPath = '',
    string $VendorPath = ''
)
```

パラメーター1は、コンフィギュレーション・ファイルへの完全なパスです。省略した場合、phpMusselはvendorディレクトリの親ディレクトリで、`phpmussel.ini` または `phpmussel.yml` という名前のコンフィギュレーション・ファイルを探します。

パラメーター2は、phpMusselがキャッシュおよび一時ファイルの保存に使用することを許可するディレクトリへのパスです。省略した場合、phpMusselはvendorディレクトリの親ディレクトリに、使用する新しいディレクトリを `phpmussel-cache` という名前で作成しようとします。このパスを自分で指定する場合は、指定したディレクトリ内の他のデータが失われないよう、空のディレクトリを選択することをお勧めします。

パラメーター3は、phpMusselが検疫に使用することを許可するディレクトリへのパスです。省略した場合、phpMusselはvendorディレクトリの親ディレクトリに、使用する新しいディレクトリを `phpmussel-quarantine` という名前で作成しようとします。このパスを自分で指定する場合は、指定したディレクトリ内の他のデータが失われないよう、空のディレクトリを選択することをお勧めします。検疫に使用するディレクトリへのパブリック・アクセスを禁止することを強くお勧めします。

パラメーター4は、phpMusselのシグネチャ・ファイルを含むディレクトリへのパスです。省略した場合、phpMusselはvendorディレクトリの親ディレクトリにある `phpmussel-signatures` という名前のディレクトリでシグネチャ・ファイルを探します。

パラメーター5は、vendorディレクトリへのパスです。他の場所を指してはいけません。省略した場合、phpMusselはこのディレクトリを自動的に見つけようとします。このパラメーターは、通常のComposerプロジェクトと同じ構造ではない可能性がある実装との統合を容易にするために提供されています。

スキャナーのコンストラクターは1つのパラメーターのみを受け入れます（必須です）。インスタンス化されたローダー・オブジェクトです。参照渡しされるため、ローダーは変数にインスタンス化する必要があります（ローダーをスキャナーのパラメーターに直接インスタンス化することは、phpMusselの正しい使用方法ではありません）。

```PHP
public function __construct(\phpMussel\Core\Loader &$Loader)
```

#### 3.2 自動ファイル・アップロード・スキャン

アップロード・ハンドラをインスタンス化するには：

```PHP
$Web = new \phpMussel\Web\Web($Loader, $Scanner);
```

ファイルのアップロードをスキャンするには：

```PHP
$Web->scan();
```

オプションとして、アップロードの名前に何か問題がある場合、phpMusselはその修復を試みることができます：

```PHP
$Web->demojibakefier();
```

完全な例として：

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

*ファイル `ascii_standard_testfile.txt` をアップロードしようとしています（これはphpMusselのテストのみを目的として提供されている無害なサンプルです）：*

![スクリーンショット](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/web-v3.0.0-alpha2.png)

#### 3.3 CLIモード

CLIハンドラーをインスタンス化するには：

```PHP
$CLI = new \phpMussel\CLI\CLI($Loader, $Scanner);
```

完全な例として：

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

*スクリーンショット：*

![スクリーンショット](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/cli-v3.5.0.png)

#### 3.4 フロントエンド

フロントエンドをインスタンス化するには：

```PHP
$FrontEnd = new \phpMussel\FrontEnd\FrontEnd($Loader, $Scanner);
```

完全な例として：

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

*スクリーンショット：*

![スクリーンショット](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/frontend-v3.4.0.png)

#### 3.5 スキャナーAPI

phpMusselのスキャナーAPIを、他のプログラムやスクリプト内に実装することもできます。

完全な例として：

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

この例で重要なのは、`scan()` メソッドです。`scan()` メソッドは2つのパラメーターを受け入れます：

```PHP
public function scan(mixed $Files, int $Format = 0): mixed
```

1つ目のパラメーターは文字列または配列で、スキャナーに何をスキャンすべきかを指示します。特定のファイルまたはディレクトリを示す文字列、または複数のファイルやディレクトリを指定するための、そのような文字列の配列です。

文字列の場合は、データがある場所を指す必要があります。配列の場合は、配列キーがスキャンするアイテムの元の名前を示し、値がデータがある場所を指す必要があります。

2つ目のパラメーターは整数で、スキャナーにスキャン結果の返し方を指示します。

スキャンした各アイテムの結果を整数の配列として返すには、1を指定します。

これらの整数には次の意味があります：

結果 | 説明
--:|:--
-5 | 他の理由により、スキャンを完了できませんでした。
-4 | 暗号化のため、データをスキャンできませんでした。
-3 | phpMusselのシグネチャ・ファイルに問題が発生しました。
-2 | スキャン中に破損したデータが検出されたため、スキャンを完了できませんでした。
-1 | スキャンの実行に必要なPHPの拡張機能が不足しているため、スキャンを完了できませんでした。
0 | スキャン対象が存在しないため、スキャンするものがありませんでした。
1 | 対象のスキャンを完了し、問題は検出されませんでした。
2 | 対象のスキャンを完了し、問題が検出されました。

スキャン結果を真偽値として返すには、2を指定します。

結果 | 説明
:-:|:--
`true` | 問題が検出されました（スキャン対象は不良または危険です）。
`false` | 問題は検出されませんでした（スキャン対象はおそらく安全です）。

スキャンした各アイテムの結果を、判読可能なテキストの配列として返すには、3を指定します。

*出力例：*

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

スキャン結果を判読可能なテキストの文字列として返すには、4を指定します（3と同様ですが、1つの文字列にまとめられます）。

*出力例：*

```
Detected phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)! Detected phpMussel-Testfile.CoEx (coex_testfile.rtf)! Detected encrypted archive or container; Encrypted archives and containers not permitted (encrypted.zip)!
```

整形されたテキストを返すには、その他の値を指定します（例：CLIモード使用時に表示されるスキャン結果）。

*出力例：*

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

##### 部分的なスキャン

phpMussel は、ターゲットに含まれるすべてをスキャンできない場合があります。これは、ターゲットが `scannable_threshold` より大きい場合、圧縮ファイルまたはアーカイブの内容が展開時に適用される制限のいずれかで切り捨てられた場合（`max_decompressed_entry_size` や `max_decompressed_total_size` など）、またはアーカイブやドキュメントが暗号化されていて `block_encrypted_archives` が無効になっている場合に発生します。そのような場合、ターゲットはブロックされず、スキャンできた内容は問題なしとして報告されます。「問題なし」と「問題なしだがすべてを確認できなかった」を区別するため、スキャナーはそのようなターゲットを記録します：

- `$Scanner->wasPartial()` は、直近のスキャンでいずれかのターゲットが部分的にしかスキャンできなかった場合に `true` を返します。
- `$Loader->ScanResultsPartial` は、部分的にしかスキャンされなかったターゲットの配列です。キーはターゲットの名前（スキャン結果で使用されるもの）で、値は理由の配列です: `scannable_threshold`（スキャン可能なデータのサイズ制限）、`decompression_limit`（展開が切り捨てられた）、`archive_limit`（アーカイブの内容が切り捨てられた）、`encrypted`（内容が暗号化されていた）。
- 問題のないターゲットに対して返される整形テキスト（たとえば CLI モード使用時の出力）は、"No problems found." ではなく "No problems found, but the scan was only partial." と表示します。

他の戻り形式（整数、真偽値、および整形されていないテキスト）には影響しません。

*参照：[ファイルのスキャン時に特定の詳細情報にアクセスするにはどうすればよいですか？](#user-content-SCAN_DEBUGGING)*

#### 3.6 二要素認証（2FA）

二要素認証（「2FA」）を有効にすると、フロントエンドのセキュリティを強化できます。2FAを有効にしたアカウントでログインすると、そのアカウントに関連付けられたメールアドレスにメールが送信されます。このメールには「2FAコード」が含まれており、ユーザーはログインするために、ユーザー名とパスワードに加えてこの2FAコードを入力する必要があります。つまり、アカウントのパスワードを入手しただけでは、攻撃者はそのアカウントにログインできません。ログインには、セッションに関連付けられた2FAコードを受け取って使用するために、そのアカウントに関連付けられたメールアドレスへのアクセスも必要だからです。

PHPMailerをインストールしたら、phpMusselのコンフィギュレーション・ページまたはコンフィギュレーション・ファイルを使用して、PHPMailerのコンフィギュレーション・ディレクティブを設定する必要があります。これらのディレクティブの詳細については、このドキュメントのコンフィギュレーションのセクションに記載されています。PHPMailerのコンフィギュレーション・ディレクティブを設定したら、`enable_two_factor` を `true` に設定してください。これで二要素認証が有効になります。

次に、phpMusselがそのアカウントでのログイン時に2FAコードをどこへ送信すべきかを認識できるよう、メールアドレスをアカウントに関連付ける必要があります。これを行うには、メールアドレスをそのままアカウントのユーザー名として使用するか（例：`foo@bar.tld`）、通常のメール送信時と同じ形式でユーザー名の一部としてメールアドレスを含めます（例：`Foo Bar <foo@bar.tld>`）。

---


### 4. <a name="SECTION4"></a>PHPMUSSELの拡張

phpMusselは拡張性を考慮して設計されています。phpMusselの各リポジトリへのプルリクエストや、一般的な[貢献](https://github.com/phpMussel/.github/blob/master/CONTRIBUTING.md)は、いつでも歓迎します。ただし、これらのリポジトリに還元するには適さない形でphpMusselを変更または拡張する必要がある場合は、それも可能です（例えば、特定の実装に固有の変更や拡張、組織の機密保持やプライバシー上の理由で公開できないもの、プラグインやphpMusselを必要とする新しいComposerパッケージなど、独自のリポジトリで公開する方が適しているものなど）。

v3以降、phpMusselのすべての機能はクラスとして存在します。つまり、場合によっては、PHPが提供する[オブジェクト継承](https://www.php.net/manual/ja/language.oop5.inheritance.php)の仕組みが、phpMusselを拡張する簡単で適切な方法になり得ます。

phpMusselは、独自の拡張の仕組みも提供しています。v3より前は、phpMusselに統合されたプラグイン・システムが推奨されていました。v3以降は、イベント・オーケストレーターが推奨されています。

phpMusselの拡張と新しいプラグインの作成のためのボイラープレート・コードは、[ボイラープレート・リポジトリ](https://github.com/phpMussel/plugin-boilerplates)で公開されています。また、[現在サポートされているすべてのイベント](https://github.com/phpMussel/plugin-boilerplates/tree/master/boilerplate-v3#currently-supported-events)のリストと、ボイラープレート・コードの使用方法に関するより詳細な手順も含まれています。

v3ボイラープレート・コードの構造は、phpMusselの各v3リポジトリの構造と同一です。それは偶然ではありません。可能な限り、拡張にはv3ボイラープレート・コードを使用し、phpMussel v3自体と同様の設計原則に従うことをお勧めします。新しい拡張機能やプラグインを公開する場合は、Composerのサポートを組み込むことができます。そうすれば、他のユーザーは、phpMussel v3自体と同じ方法で拡張機能やプラグインを使用できるようになります。つまり、他のComposer依存関係と一緒にそれを要求し、実装に必要なイベント・ハンドラーを適用するだけです（もちろん、公開するものには手順書を同梱し、存在する可能性のある必要なイベント・ハンドラーや、正しいインストールと使用方法に必要なその他の情報を他のユーザーに知らせることを忘れないでください）。

---


### 5. <a name="SECTION5"></a>コンフィギュレーション（設定オプション）

以下は、phpMusselが受け入れるコンフィギュレーション・ディレクティブのリストと、それぞれの目的と機能の説明です。

```
コンフィギュレーション (v3)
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

#### "core" （カテゴリ）
全般的な設定（他のカテゴリに属さない設定）。

##### "scan_log" `[string]`
- 全スキャニング結果を記録するファイルのファイル名。 ファイル名を指定するか、無効にしたい場合は空白のままにして下さい。

役に立つヒント:時刻形式のプレースホルダーを使用して、ログ・ファイルの名前に日付/時刻情報を添付できます。 使用可能な時刻形式のプレースホルダーが<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>に表示されます。

##### "scan_log_serialized" `[string]`
- 全スキャニング結果を記録するファイルのファイル名（シリアル化形式を利用）。 ファイル名を指定するか、無効にしたい場合は空白のままにして下さい。

役に立つヒント:時刻形式のプレースホルダーを使用して、ログ・ファイルの名前に日付/時刻情報を添付できます。 使用可能な時刻形式のプレースホルダーが<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>に表示されます。

##### "error_log" `[string]`
- 検出された致命的でないエラーを記録するためのファイル。 ファイル名を指定するか、無効にしたい場合は空白のままにして下さい。

役に立つヒント:時刻形式のプレースホルダーを使用して、ログ・ファイルの名前に日付/時刻情報を添付できます。 使用可能な時刻形式のプレースホルダーが<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>に表示されます。

##### "outbound_request_log" `[string]`
- アウトバウンド・リクエストの結果を記録するためのファイル。 ファイル名を指定するか、無効にしたい場合は空白のままにして下さい。

役に立つヒント:時刻形式のプレースホルダーを使用して、ログ・ファイルの名前に日付/時刻情報を添付できます。 使用可能な時刻形式のプレースホルダーが<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>に表示されます。

##### "truncate" `[string]`
- ログ・ファイルが一定のサイズに達したら切り詰めますか？値は、ログ・ファイルが切り捨てられる前に大きくなる可能性があるＢ/ＫＢ/ＭＢ/ＧＢ/ＴＢ単位の最大サイズです。 デフォルト値の０ＫＢは切り捨てを無効にします （ログ・ファイルは無期限に拡張できます）。 注：個々のログ・ファイルに適用されます。 ログ・ファイルのサイズは一括して考慮されません。

##### "log_rotation_limit" `[int]`
- ログ・ローテーションは、一度に存在する必要があるログ・ファイルの数を制限します。 新しいログ・ファイルが作成されると、ログ・ファイルの総数が指定された制限を超えると、指定されたアクションが実行されます。 ここで希望の制限を指定することができます。 値「0」は、ログ・ローテーションを無効にします。

##### "log_rotation_action" `[string]`
- ログ・ローテーションは、一度に存在する必要があるログ・ファイルの数を制限します。 新しいログ・ファイルが作成されると、ログ・ファイルの総数が指定された制限を超えると、指定されたアクションが実行されます。 ここで希望のアクションを指定できます。

```
log_rotation_action
├─Delete ("最も古いログ・ファイルを削除、制限を超えないように。")
└─Archive ("最初にアーカイブしてから、最も古いログ・ファイルを削除、制限を超えないように。")
```

##### "timezone" `[string]`
- 使用するタイムゾーンを指定します（例えば、「Africa/Cairo」、「America/New_York」、「Asia/Tokyo」、「Australia/Perth」、「Europe/Berlin」、「Pacific/Guam」、等）。 「SYSTEM」を指定すると、ＰＨＰがこれを自動的に処理します。

```
timezone
├─SYSTEM ("システムのデフォルト・タイムゾーンを使用。")
├─UTC ("UTC")
└─…その他
```

##### "time_offset" `[int]`
- タイムゾーン・オフセット（分）。

##### "time_format" `[string]`
- phpMusselで使用される日付表記形式。 追加のオプションがリクエストに応じて追加される場合があります。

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
└─…その他
```

__*プレースホルダー – 説明 – 例は2024-04-30T18:27:49+08:00に基づいています。*__<br />
`{yyyy}` – 年 – 例えば、2024。<br />
`{yy}` – 短縮年 – 例えば、24。<br />
`{Mon}` – 月の略称（英語） – 例えば、Apr。<br />
`{mm}` – 先頭にゼロが付いた月 – 例えば、04。<br />
`{m}` – 月 – 例えば、4。<br />
`{Day}` – 曜日の略称（英語） – 例えば、Tue。<br />
`{dd}` – 先頭にゼロが付いた日 – 例えば、30。<br />
`{d}` – 日 – 例えば、30。<br />
`{hh}` – 先頭にゼロが付いた時間（24時間制を使用） – 例えば、18。<br />
`{h}` – 時間（24時間制を使用） – 例えば、18。<br />
`{ii}` – 先頭にゼロが付いた分 – 例えば、27。<br />
`{i}` – 分 – 例えば、27。<br />
`{ss}` – 先頭にゼロが付いた秒 – 例えば、49。<br />
`{s}` – 秒 – 例えば、49。<br />
`{tz}` – タイムゾーン（コロンなし） – 例えば、+0800。<br />
`{t:z}` – タイムゾーン（コロン付き） – 例えば、+08:00。

##### "ipaddr" `[string]`
- 接続リクエストのＩＰアドレスをどこで見つけるべきかについて（Cloudflareなどのサービスに役立ちます）。 Default/デフォルト = REMOTE_ADDR。 注意：結果を理解していない限り、これを変更しないでください。

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (デフォルト)")
└─…その他
```

参照してください：
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid forwarded_for configuration directive](https://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### "delete_on_sight" `[bool]`
- このディレクティブを有効にすると、検知基準（シグネチャでも何でも）にあったアップロードファイルは直ちに削除されます。 クリーンと判断されたファイルはそのままです。 アーカイブの場合、問題のファイルが一部であってもアーカイブ全てが削除の対象となります。 アップロードファイルのスキャンにおいては、本ディレクティブを有効にすることは必須ではありません。 なぜならＰＨＰはスクリプト実行後に自動的にキャッシュの内容を破棄するからです。 言い換えれば、ファイルが移動されたか、コピーされたか、削除されない限り、ＰＨＰはサーバーにアップロードしたファイルを残しておくことは通常ありません。 このディレクティブはセキュリティーに念を入れる目的で設置されています。 ＰＨＰは稀に予測外の振る舞いをすることがあるからです。 False（偽） = スキャニング後、ファイルはそのまま（デフォルト設定）。 True（真） = スキャニング後、クリーンでなければ直ちに削除。

##### "lang" `[string]`
- phpMusselのデフォルト言語を設定。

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
- 可能な限り「HTTP_ACCEPT_LANGUAGE」に従ってローカライズしますか？ True = はい（Default/デフォルト）。 False = いいえ。

##### "scan_cache_expiry" `[int]`
- phpMusselはスキャニング結果をどれくらいの期間キャッシュすべきか？​秒単位で、デフォルトは２１，６００秒（６時間）となっています。 ０にするとキャッシュ無効になります。

##### "maintenance_mode" `[bool]`
- メンテナンス・モードを有効にしますか？ True = はい。 False = いいえ（Default/デフォルト）。 フロントエンド以外のすべてを無効にします。 ＣＭＳ、フレームワークなどを更新するときに便利です。

##### "statistics" `[bool]`
- phpMussel使用統計を追跡しますか？ True = はい。 False = いいえ（Default/デフォルト）。

##### "hide_version" `[bool]`
- ログとページ出力からバージョン情報を隠すか？ True = はい。 False = いいえ（Default/デフォルト）。

##### "disabled_channels" `[string]`
- これは、リクエストを送信するときにphpMusselが特定のチャネルを使用しないようにするために使用できます。

```
disabled_channels
├─GitHub ("GitHub")
├─BitBucket ("BitBucket")
├─VirusTotal_HTTPS ("VirusTotal (HTTPS)")
└─VirusTotal_HTTP ("VirusTotal (HTTP)")
```

##### "request_proxy" `[string]`
- 送信リクエストをプロキシ経由で送信したい場合は、ここでそのプロキシを指定します。 そうでない場合は、空白のままにして下さい。

##### "request_proxyauth" `[string]`
- プロキシ経由で送信リクエストを送信する場合、そのプロキシでユーザー名とパスワードが必要な場合は、ここでユーザー名とパスワードを指定します（例えば、`user:pass`）。 そうでない場合は、空白のままにして下さい。

##### "default_timeout" `[int]`
- 外部リクエストに使用するデフォルトのタイムアウト？ Default/デフォルト = １２秒。

#### "signatures" （カテゴリ）
シグネチャ、シグネチャ・ファイル、などのコンフィギュレーション。

##### "active" `[string]`
- カンマで区切られたアクティブなシグネチャ・ファイルのリスト。 注意：シグネチャ・ファイルは、アクティブ化する前に、まず、インストールする必要があります。 テスト・ファイルを正しく機能するには、シグネチャ・ファイルを、まず、インストールしてアクティブ化する必要があります。

##### "fail_silently" `[bool]`
- シグネチャ・ファイルがない、あるいは破損している場合に、phpMusselがそれをリポートすべきか否か？ `fail_silently` が無効ならば、問題はリポートされ、有効であれば、問題は無視されたスキャニングレポートが作成されます。 クラッシュするというような害がなければ、デフォルト設定のままにしておくべきです。 False（偽） = Disabled/無効; True（真） = Enabled/有効 （Default/デフォルト）。

##### "fail_extensions_silently" `[bool]`
- 拡張子がない場合にphpMusselがそれをレポートすべきか否か？ `fail_extensions_silently` が無効の場合、拡張子なしはスキャニング時にレポートされ、有効の場合は無視され問題は報告されません。 このディレクティブを無効にすることは、セキュリティーを向上させるかもしれませんが、偽陽性も増加する恐れがあります。 False（偽） = Disabled/無効; True（真） = Enabled/有効（Default/デフォルト）。

##### "detect_adware" `[bool]`
- phpMusselはアドウェア検出のためにシグネチャを分析すべきか否か？​False（偽） = いいえ；​True（真） = はい（Default/デフォルト）。

##### "detect_joke_hoax" `[bool]`
- phpMusselは悪戯/偽造やマルウェア/ウィルス検出のためにシグネチャを分析すべきか否か？​False（偽） = いいえ；​True（真） = はい（Default/デフォルト）。

##### "detect_pua_pup" `[bool]`
- phpMusselはＰＵＡ/ＰＵＰ検出のためにシグネチャを分析すべきか否か？​False（偽） = いいえ；​True（真） = はい（Default/デフォルト）。

##### "detect_packer_packed" `[bool]`
- phpMusselはパッカーやパックデータ検出のためにシグネチャを分析すべきか否か？​False（偽） = いいえ；​True（真） = はい（Default/デフォルト）。

##### "detect_shell" `[bool]`
- phpMusselはshellスクリプト検出のためにシグネチャを分析すべきか否か？​False（偽） = いいえ；​True（真） = はい（Default/デフォルト）。

##### "detect_deface" `[bool]`
- phpMusselは改ざんやディフェーサー検出のためにシグネチャを分析すべきか否か？​False（偽） = いいえ；​True（真） = はい（Default/デフォルト）。

##### "detect_encryption" `[bool]`
- phpMusselは暗号化ファイルを検出してブロックする必要がありますか？​False（偽） = いいえ；​True（真） = はい（Default/デフォルト）。

##### "heuristic_threshold" `[int]`
- phpMusselには、このファイルは疑わしく危険性が高いと判断するシグネチャがあります。 しきい値は、アップロードされているファイルの危険性の最大値であり、これを超えるとマルウェアと判断されます。 ここにおける危険性の定義とは、疑わしいと特定されたものの総数です。 デフォルトでは３に設定されています。 これより低いと偽陽性の可能性が増え、大きすぎると、偽陽性は減るものの危険性のあるファイルが検出されない可能性が増加してしまいます。 特に問題がなければ、デフォルト値のままにしておくことお勧めします。

#### "files" （カテゴリ）
スキャン時にファイルを処理する方法の詳細。

##### "filesize_limit" `[string]`
- ファイルサイズ上限の単位はＫＢです。 ６５５３６＝６４ＭＢ（Default/デフォルト）；​0 = リミットしません（上限なし、常にグレイリスト化）、正の数値であれば何でも構いません。 ＰＨＰの設定でメモリーに制限があったり、アップロードファイルサイズの上限が設定されている場合に有効的です。

##### "filesize_response" `[bool]`
- 上限サイズを超えるファイルをどう処理するかについてです。 False（偽）=ホワイトリストして「Whitelist」。True（真）=ブラックリストして「Blacklist」（Default/デフォルト）。

##### "filetype_whitelist" `[string]`
- ファイルタイプ・ホワイトリスト:

__これがどのように機能する。__ システムが特定タイプのファイルのみアップロードを許可する、あるいは拒絶する場合は、ファイルタイプを適切にホワイトリスト、ブラックリスト、グレーリストにて分類しておくと、ファイルタイプによって弾かれるファイルはスキャンをスキップできるため、スピードアップに繋がります。 フォーマットはＣＳＶ（カンマ区切り）です。

__プロセスの論理的順序。__ ファイルタイプがホワイトリストに記載されていれば、スキャンせず、ブロックせず、ブラックリストおよびグレイリストに対してチェックを行いません。 ファイルタイプがブラックリストに記載されていれば、スキャンすることなく、直ちににブロックし、グレーリストに対してチェックを行いません。 グレーリストが空、あるいはグレーリストが空でなくかつそのファイルタイプがあれば、通常通りスキャンしブロックするか否かを判断。 グレーリストが空でなくかつそのファイルタイプが含まれていなければ、ブラックリストと同様の扱いをすることになり、スキャンなしにブロックします。

##### "filetype_blacklist" `[string]`
- ファイルタイプ・ブラックリスト:

__これがどのように機能する。__ システムが特定タイプのファイルのみアップロードを許可する、あるいは拒絶する場合は、ファイルタイプを適切にホワイトリスト、ブラックリスト、グレーリストにて分類しておくと、ファイルタイプによって弾かれるファイルはスキャンをスキップできるため、スピードアップに繋がります。 フォーマットはＣＳＶ（カンマ区切り）です。

__プロセスの論理的順序。__ ファイルタイプがホワイトリストに記載されていれば、スキャンせず、ブロックせず、ブラックリストおよびグレイリストに対してチェックを行いません。 ファイルタイプがブラックリストに記載されていれば、スキャンすることなく、直ちににブロックし、グレーリストに対してチェックを行いません。 グレーリストが空、あるいはグレーリストが空でなくかつそのファイルタイプがあれば、通常通りスキャンしブロックするか否かを判断。 グレーリストが空でなくかつそのファイルタイプが含まれていなければ、ブラックリストと同様の扱いをすることになり、スキャンなしにブロックします。

##### "filetype_greylist" `[string]`
- ファイルタイプ・グレーリスト:

__これがどのように機能する。__ システムが特定タイプのファイルのみアップロードを許可する、あるいは拒絶する場合は、ファイルタイプを適切にホワイトリスト、ブラックリスト、グレーリストにて分類しておくと、ファイルタイプによって弾かれるファイルはスキャンをスキップできるため、スピードアップに繋がります。 フォーマットはＣＳＶ（カンマ区切り）です。

__プロセスの論理的順序。__ ファイルタイプがホワイトリストに記載されていれば、スキャンせず、ブロックせず、ブラックリストおよびグレイリストに対してチェックを行いません。 ファイルタイプがブラックリストに記載されていれば、スキャンすることなく、直ちににブロックし、グレーリストに対してチェックを行いません。 グレーリストが空、あるいはグレーリストが空でなくかつそのファイルタイプがあれば、通常通りスキャンしブロックするか否かを判断。 グレーリストが空でなくかつそのファイルタイプが含まれていなければ、ブラックリストと同様の扱いをすることになり、スキャンなしにブロックします。

##### "check_archives" `[bool]`
- アーカイブのコンテンツに対してチェックを試みるか否かについてです。 False（偽） = チェックしない; True（真） = チェックする（Default/デフォルト）。 ７Ｚ／７ＺＩＰ、ＡＡＲ、ＡＰＫ、ＡＲ／ＤＥＢ、ＢＺ／ＢＺＩＰ２、ＣＡＢ、ＥＡＲ、ＧＺ／ＧＺＩＰ、ＩＳＯ、ＪＡＲ、ＬＨＡ／ＬＺＨ、ＬＺＦ、ＬＺＭＡ、ＰＨＡＲ、ＲＡＲ、ＴＡＲ、ＴＢＺ、ＴＧＺ、ＴＸＺ、ＴＺＳＴ、ＷＡＲ、ＸＺ、Ｚ、ＺＩＰ、ＺＳＴＤをサポートされています。

##### "filesize_archives" `[bool]`
- ファイルサイズのブラックリスト化/ホワイトリスト化をアーカイブのコンテンツに持ち込むか否か？​False = いいえ（ただグレーリストすべて）; True = はい 「Default/デフォルト設定」。

##### "filetype_archives" `[bool]`
- ファイルタイプのブラックリスト化/ホワイトリスト化をアーカイブのコンテンツに持ち込むか否か？​False = いいえ（ただグレーリストすべて） 「Default/デフォルト設定」; True = はい。

##### "max_recursion" `[int]`
- アーカイブに対する最大再帰深さです。 デフォルト＝３。

##### "block_encrypted_archives" `[bool]`
- 暗号化されたアーカイブやその他の暗号化コンテナ（パスワードで保護されたＰＤＦドキュメントやMicrosoft Officeドキュメントなど）を検出し、ブロックしますか？ phpMusselは暗号化されたアーカイブやコンテナの内部をスキャンできないため、攻撃者がphpMussel、アンチウィルス・スキャナー等を回避しようとして暗号化を利用する可能性があります。 これらをブロックすることは、こうしたリスクを低減する助けとなり得る。 ブロックされていない場合、スキャンは「部分的」であると報告されます。 False（偽） = いいえ；​True（真） = はい（Default/デフォルト）。

##### "max_files_in_archives" `[int]`
- スキャンを中止する前にアーカイブ内からスキャンするファイルの最大数。 デフォルト＝０（上限なし）。

##### "max_decompressed_entry_size" `[string]`
- phpMusselが圧縮ファイル（ＧＺ、ＢＺ、ＸＺ、Ｚｓｔａｎｄａｒｄ、ＬＺＭＡ、Ｚ、ＬＺＦなど）、アーカイブ（ＺＩＰ、ＲＡＲ、７Ｚ、ＣＡＢ、ＩＳＯ、ＬＨＡ、ＰＨＡＲ、ＡＲなど）内のファイル、ＰＤＦドキュメント、またはＯＬＥ複合ファイル（旧来のMicrosoft Officeドキュメントなど）をスキャンする際、個々のコンテンツを展開またはデコードしたときに許容される最大サイズ。 ＴＡＲアーカイブは、その中身が圧縮されていないため、影響を受けません。 このサイズを超えるコンテンツは、このサイズで切り取られます。 Default/デフォルト = 32MB。 「0」以下の値を指定するとデフォルト設定に戻ります（「制限なし」という設定は意図的に設けていません。そのような設定にすると、phpMusselが「展開爆弾」に対して無防備になってしまうためです）。 スキャン処理には、スキャン対象のデータ量の数倍ものメモリが必要となります。そのため、「scannable_threshold」ディレクティブの場合と同様に、この値はＰＨＰに割り当てられたメモリの概ね5分の1を超えないように設定すべきです（ＰＨＰが利用可能なメモリが少ない場合、phpMusselは自動的にこの制限を引き下げます）。 この値は、合計サイズ制限を超えてはなりません。

##### "max_decompressed_total_size" `[string]`
- phpMusselが単一のアーカイブ（ＺＩＰ、ＲＡＲ、７Ｚ、ＣＡＢ、ＩＳＯ、ＬＨＡ、ＰＨＡＲ、ＡＲなど）、ＰＤＦドキュメントやＯＬＥ複合ファイル（旧来のMicrosoft Officeドキュメントなど）の内容をスキャンする際、そのファイルから抽出された全コンテンツを展開またはデコードした結果として許容される、合計サイズの最大値。 このサイズに達すると、それ以降のコンテンツは抽出されません。 Default/デフォルト = 128MB。 「0」以下の値を指定すると、デフォルトに戻ります。 このディレクティブは、小さなファイルであっても、デコード時に過剰なメモリを消費してしまう事態を防ぐためのものです。 エントリ・ーサイズ制限と同様に、ＰＨＰの利用可能なメモリが少なくなると、自動的に縮小されます。

##### "chameleon_from_php" `[bool]`
- ファイルでもなくＰＨＰアーカイブとも認識できないファイル中のＰＨＰヘッダーを探します。 False（偽） = オフ。 True（真） = オン。

##### "can_contain_php_file_extensions" `[string]`
- カンマで区切られたＰＨＰコードを含むことができるファイル拡張子のリスト。 ＰＨＰカメレオン攻撃検出が有効になっている場合、このリストにない拡張子を持つＰＨＰコードを含むファイルは、ＰＨＰカメレオン攻撃として検出されます。

##### "chameleon_from_exe" `[bool]`
- 実行ファイルでもなく実行ファイルのアーカイブとも認識できないファイル中の実行ヘッダーや不正なヘッダーの実行ファイルを探します。 False（偽） = オフ。 True（真） = オン。

##### "chameleon_to_archive" `[bool]`
- ヘッダーが正しくないアーカイブを探します（７Ｚ／７ＺＩＰ、ＡＡＲ、ＡＰＫ、ＡＲ／ＤＥＢ、ＢＺ／ＢＺＩＰ２、ＣＡＢ、ＥＡＲ、ＧＺ／ＧＺＩＰ、ＪＡＲ、ＬＨＡ／ＬＺＨ、ＬＺ４、ＬＺＩＰ、ＲＡＲ、ＴＢＺ、ＴＧＺ、ＴＸＺ、ＴＺＳＴ、ＷＡＲ、ＸＺ、ＺＩＰ、ＺＳＴＤをサポートされています）。 False（偽） = オフ。 True（真） = オン。

##### "chameleon_to_doc" `[bool]`
- ヘッダーが正しくないオフィスドキュメントを探します（ＤＯＣ、ＤＯＣＭ、ＤＯＣＸ、ＤＯＴ、ＤＯＴＭ、ＤＯＴＸ、ＯＤＦ、ＯＤＧ、ＯＤＰ、ＯＤＳ、ＯＤＴ、ＯＴＧ、ＯＴＰ、ＯＴＳ、ＯＴＴ、ＰＯＴ、ＰＯＴＭ、ＰＯＴＸ、ＰＰＡ、ＰＰＡＭ、ＰＰＳ、ＰＰＳＭ、ＰＰＳＸ、ＰＰＴ、ＰＰＴＭ、ＰＰＴＸ、ＳＬＤＭ、ＳＬＤＸ、ＷＩＺ、ＸＬＡ、ＸＬＡＭ、ＸＬＭ、ＸＬＳ、ＸＬＳＢ、ＸＬＳＭ、ＸＬＳＸ、ＸＬＴ、ＸＬＴＭ、ＸＬＴＸ、ＸＬＷをサポートされています）。 False（偽） = オフ。 True（真） = オン。

##### "chameleon_to_img" `[bool]`
- ヘッダーが正しくない画像ファイルを探します（ＢＭＰ、ＤＩＢ、ＰＮＧ、ＧＩＦ、ＪＰＥＧ、ＪＰＧ、ＸＣＦ、ＰＳＤ、ＰＤＤ、ＷＥＢＰをサポートされています）。 False（偽） = オフ。 True（真） = オン。

##### "chameleon_to_pdf" `[bool]`
- ヘッダーが正しくないＰＤＦファイルを探します。 False（偽） = オフ。 True（真） = オン。

##### "archive_file_extensions" `[string]`
- 認識可能なアーカイブファイルエクステンションです（フォーマットはCSV；問題があった場合にのみ追加あるいは取り除くべきです。 不用意に取り除くと偽陽性の原因となる可能性があります。 反対に不用意に追加すると、アタックースペシフィック検出から追加したものをホワイトリスト化してしまいます。 充分に注意に上、変更して下さい。 なお、コンテントレベルにおいてアーカイブを分析することが出来るか否かには影響しません）。 デフォルトでは最も一般なフォーマットをリストしていますが、意図的に包括的にはしていません。

##### "block_control_characters" `[bool]`
- 制御文字を含んだファイルをブロックするか否か（改行以外）？​もし、テキストのみをアップロードするなら、このオプションを有効にして、さらにプロテクションを強化できます。 テキスト以外もアップロード対象であれば、有効にすると偽陽性の原因になりえます。 False（偽） = ブロックしない（Default/デフォルト）；​True（真） = ブロックする。

##### "corrupted_exe" `[bool]`
- 破損ファイルとエラー解析。 False（偽） = 無視する；​True（真） = ブロックする（Default/デフォルト）。 破損の可能性があるＰＥファイルをブロックし検出するか否か？​についてです。 ＰＥファイルの一部が破損し、正しく分析できないことは珍しくなく、ウィルス感染をみるバロメーターになります。 ＰＥファイル内のウィルスを検出するアンチウィルスプログラムは、ＰＥファイルの解析を行いますが、ウィルスを作る側では、ウィルスが検出されないようそれを避けようとするものだからです。

##### "decode_threshold" `[string]`
- デコード・コマンドが検出されるべき生データの長さの制限（スキャニング中に顕著な問題がある場合に必要に応じて設定）。 デフォルト＝５１２ＫＢ。 ゼロあるいは値なし（null）はしきい値を無効化します（ファイルサイズによる制限を取り除きます）。

##### "scannable_threshold" `[string]`
- phpMusselが読みスキャンしてよい生データの長さの制限（スキャニング中に顕著な問題がある場合に必要に応じて設定）。 デフォルト＝３２ＭＢ。 ゼロあるいは値なし（null）はしきい値を無効化します。 値は、サーバーやウェブサイトでアップロードされるファイルの平均ファイルサイズより大きく、filesize_limitディレクティブより小さく設定すべきです。 また"php.ini"設定によってPHPに割り当てられたメモリーのおおよそ5分の１を超えるべきではありません。 このディレクティブはphpMusselがメモリーを使い過ぎないようにするためのものです。 （一定のサイズ以上のファイルはスキャンできなくなることもあります）。

##### "allow_leading_trailing_dots" `[bool]`
- ファイル名に先頭と末尾のドットを使用できますか？​これは、ファイルを隠すためや、ディレクトリ・トラバーサルを許可するようにシステムを騙すために使用されることがあります。 False（偽）=許可しない（Default/デフォルト）。True（真）=許可。

##### "block_macros" `[bool]`
- マクロを含むファイルをブロックしようとしていますか？​ドキュメントやスプレッドシートには実行可能なマクロが含まれている可能性があります。 False（偽） = ブロックしない（Default/デフォルト）；​True（真） = ブロックする。

##### "only_allow_images" `[bool]`
- Trueに設定した場合、スキャナーで検出された非画像ファイルには、スキャンされずに、直ちにマークされます。 これは、場合によっては、スキャンの完了に必要な時間を短縮するのに役立ちます。 デフォルトではfalseに設定されています。

##### "entropy_limit" `[float]`
- 正規化されたデータを使用するシグネチャのエントロピー制限（デフォルトは、「7.7」です）。 この文脈では、エントロピーはスキャンされるファイルの内容のシャノン・エントロピーとして定義されます。 エントロピー制限とエントロピー・ファイル・サイズ制限の両方を超えた場合、誤検知のリスクを減らすために、正規化されたデータを使用する一部のシグネチャは無視されます。

##### "entropy_filesize_limit" `[string]`
- 正規化されたデータを使用するシグネチャのエントロピー・ファイル・サイズの制限（デフォルトは、「256KB」です）。 エントロピー制限とエントロピー・ファイル・サイズ制限の両方を超えた場合、誤検知のリスクを減らすために、正規化されたデータを使用する一部のシグネチャは無視されます。

#### "quarantine" （カテゴリ）
検疫のコンフィギュレーション。

##### "quarantine_key" `[string]`
- phpMusselは、必要とあれば、ブロックされたファイルのアップロードを検疫することができます。 一般的なphpMusselのユーザーは、ウェブサイトやホスティング環境の保護ができれば充分と考えており、フラグ付のようなものにさらなる分析を加えようまでの要求はないようですので、無効で構いません。 ですが詳細に分析してマルウェアに備えたいユーザーは有効にすると良いでしょう。 フラグ付ファイルのアップロードの検疫は偽陽性のデバッグに役立つことがあります。 検疫機能を無効にするには、`quarantine_key` ディレクティブを空にしておくか、空でない場合はディレクティブ内のコンテンツを消去して下さい。 有効にするには、デイレクティブに何らかの値を入れて下さい。 `quarantine_key` は検疫機能における重要なセキュリティー要素であり、検疫機能内に保存されたデータの執行を各種の攻撃から守っています。 `quarantine_key` はパスワードと同様に考えて下さい。 長い方がより安全と言えます。 最も効果的な使用法は `delete_on_sight` との併用です。

##### "quarantine_max_filesize" `[string]`
- 検疫されるファイルサイズの上限。 この値より大きなファイルは検疫されません。 クオランティンの容量を超える異常に大きなファイルサイズによる攻撃で、メモリーが無駄に消費されるのを防ぐ意味で重要です。 デフォルト設定は２ＭＢです。

##### "quarantine_max_usage" `[string]`
- 検疫のために利用する最大メモリー量。 全メモリー量が使用されると、この範囲内に収まるよう古いファイルが削除の対象となります。 クオランティンの容量を超える異常に大きなファイルサイズによる攻撃で、メモリーが無駄に消費されるのを防ぐ意味で重要です。 デフォルト設定は６４ＭＢです。

##### "quarantine_max_files" `[int]`
- 検疫に存在できるファイルの最大数。 検疫ファイルに新しいファイルが追加されると、この数を超えた場合、残りのファイルがこの数を超えなくなるまで古いファイルが削除されます。 デフォルト設定は１００です。

#### "virustotal" （カテゴリ）
Virus Total統合のコンフィギュレーション。

##### "vt_public_api_key" `[string]`
- オプションですが、phpMusselはVirus Total APIを使ってファイルをスキャンすることができます。 ウィルス、トロイの木馬、マルウェア、その他の攻撃に対して非常に効果的に機能します。 デフォルトではVirus Total APIを使ったスキャニングは無効になっています。 有効にするには、Virus TotalのAPIキーが必要です。 メリットが極めて大きいため、有効にすることを強く推奨します。 Virus Total APIの使用にあたっては、Virus Totalのドキュメンテーションにある通り、利用規定ならびにガイドラインを遵守しなくてはなりません。 この統合機能を使用するためには：​Virus TotalとAPIのサービス規定を読み同意すること。 最低でもVirus Total Public APIドキュメンテーションの前文を読み理解すること（VirusTotalPublic API v2.0以降Contents「コンテンツ」前まで）。

参照してください：
- [Terms of Service](https://www.virustotal.com/en/about/terms-of-service/)
- [Getting started](https://developers.virustotal.com/reference)

##### "vt_suspicion_level" `[int]`
- デフォルト設定では、phpMusselがVirus Total APIを使ってスキャンするファイル（疑がわしいもの）には制限があります。 `vt_suspicion_level` ディレクティブを編集することのより、この制限を変更することが可能です。

```
vt_suspicion_level
├─0 ("ヒューリスティックな重みを持つファイルのみをスキャン。"): ファイルは、ヒューリスティックな重みが発生する場合にのみスキャンされます。
│ ューリスティックな重みは、感染を示唆しているが感染を保証していない指紋をキャッチするためのシグネチャから発生する可能性があります。
│ 疑いを正当化するが確実性を提供しない結果については、ルックアップはセカンド・オピニオンを提供するのに役立ちます。
├─1 ("ヒューリスティックな重みを持つファイル、実行可能ファイル、および実行可能データを含む可能性のファイルをスキャン。"): 実行可能ファイル、および実行可能データを含む可能性のファイルの例には、Windows
│ PEファイル、Linux
│ ELFファイル、Mach-Oファイル、ＤＯＣＸファイル、ＺＩＰファイル、などが含まれます。
└─2 (すべてのファイルをスキャン。)
```

##### "vt_weighting" `[int]`
- phpMusselがVirus Total APIを使ったスキャニング結果を検出として扱うか、検出の重み付けとして扱うべきか？​複数のエンジン（Virus Totalのように）を使用したスキャニングは、検出率の向上（より多くのマルウェアが検出）をもたらす一方で偽陽性の増加も招くため、このディレクティブが存在します。 したがって、スキャニング結果は、決定的判断ではなく信頼スコアとして利用した方が適当なケースもあります。 値が０の場合、Virus Total APIを使ったスキャンは検出として扱われ、Virus Totalのエンジンがマルウェアとフラグを付けたファイルは、phpMusselもマルウェアと判断します。 その他の値の場合は結果は検出の重み付けとなり、スキャンされたファイルがマルウェアかどうかphpMusselが判断するための信頼スコア（あるいは検出の重み付け）となります（値はマルウェアと判断するための最小信頼スコア、あるいは重み）。 デフォルト値は０です。

##### "vt_quota_rate" `[int]`
- Virus Total APIのドキュメンテーションによると「１分間のタイムフレームの間にリクエストは最大４回」の上限があります。 ハニークライアントやハニーポット等のオートメーションを使用し、リポートを受け取るだけでなく、VirusTotal にリソースを提供していれば、上限は引き上げられます。 phpMussel のデフォルトでは最大４回を遵守していますが、前述の事情から、この２つのディレクトリを準備し、状況に合わせて変更できるようになっています。 制限に達してしまうといった不都合や問題がない限りデフォルト値を変更することは勧められませんが、値を小さくすることが適当なケースもあります。 上限はタイムフレーム `vt_quota_time`（ヴィティ・クォータ・タイム）「 分内に」`vt_quota_rate`（ヴィティ・クォータ・レート）で設定します。

##### "vt_quota_time" `[int]`
- （上記の説明を参照）。

#### "urlscanner" （カテゴリ）
ＵＲＬスキャナー・コンフィギュレーション。

##### "google_api_key" `[string]`
- 必要なＡＰＩ鍵が定義されれば、ＡＰＩのGoogle Safe Browsing APIルックアップが有効になります。

参照してください：
- [Google API Console](https://console.developers.google.com/)

##### "maximum_api_lookups" `[int]`
- スキャン反復におけるAPIルックアップの最大回数。 APIルックアップの度にスキャン反復の時間が積み重なってしまうので、スキャン処理の速度向上のため、制限を設けたいと考えるかもしれません。 ０は制限なしを意味します。 デフォルトは１０です。

##### "maximum_api_lookups_response" `[bool]`
- APIルックアップの回数制限を超えた時の対応です。 False（偽） = 何もしない/処理を継続する（Default/デフォルト）；​True（真） = ファイルにフラグを付ける/ブロックする。

##### "cache_time" `[int]`
- ＡＰＩルックアップの結果をどれくらいキャッシュするか（秒単位です）？​デフォルトは３６００秒（一時間）。

#### "legal" （カテゴリ）
法的要件のコンフィギュレーション。

##### "pseudonymise_ip_addresses" `[bool]`
- ログ・ファイルを書き込むときにＩＰアドレスを仮名化しますか？ True = はい（Default/デフォルト）。 False = いいえ。

##### "privacy_policy" `[string]`
- 生成されたページのフッターに表示される関連プライバシー・ポリシーのアドレス。 ＵＲＬを指定するか、無効にしたい場合は空白のままにして下さい。

#### "supplementary_cache_options" （カテゴリ）
補足キャッシュ・オプション。 注：これらの値を変更すると、ログアウトする可能性があります。

##### "prefix" `[string]`
- ここで指定された値は、すべてのキャッシュ・エントリ・キーの前に追加されます。 Default/デフォルト = 「phpMussel_」。 同じサーバーに複数のインストールが存在する場合、これはキャッシュを互いに分離しておくのに役立ちます。

##### "enable_apcu" `[bool]`
- キャッシュに「APCu」を使用するかどうかを指定します。 Default/デフォルト = True。

##### "enable_memcached" `[bool]`
- キャッシュに「Memcached」を使用するかどうかを指定します。 Default/デフォルト = False。

##### "enable_redis" `[bool]`
- キャッシュに「Redis」を使用するかどうかを指定します。 Default/デフォルト = False。

##### "enable_pdo" `[bool]`
- キャッシュに「PDO」を使用するかどうかを指定します。 Default/デフォルト = False。

##### "memcached_host" `[string]`
- Memcachedのホスト値。 Default/デフォルト = localhost。

##### "memcached_port" `[int]`
- Memcachedのポート値。 Default/デフォルト = 「11211」。

##### "redis_host" `[string]`
- Redisのホスト値。 Default/デフォルト = localhost。

##### "redis_port" `[int]`
- Redisのポート値。 Default/デフォルト = 「6379」。

##### "redis_timeout" `[float]`
- Redisのタイムアウト値。 Default/デフォルト = 「2.5」。

##### "redis_database_number" `[int]`
- Redisのデータベース番号。 Default/デフォルト = 0。 注：Redis Clusterでは、0 以外の値を使用できません。

##### "pdo_dsn" `[string]`
- PDOのDSN値。 Default/デフォルト = 「mysql:dbname=phpmussel;host=localhost;port=3306」。

__ＦＡＱ。__ *<a href="https://github.com/phpMussel/Docs/blob/master/readme.ja.md#user-content-HOW_TO_USE_PDO" hreflang="ja-JP">「PDO DSN」とは何ですか？​phpMusselでPDOを使用するにはどうすればよいですか？</a>*

##### "pdo_username" `[string]`
- PDOのユーザー名。

##### "pdo_password" `[string]`
- PDOのパスワード。

#### "frontend" （カテゴリ）
フロントエンド・コンフィギュレーション。

##### "frontend_log" `[string]`
- フロントエンド・ログインの試みを記録するためのファイル。 ファイル名を指定するか、無効にしたい場合は空白のままにして下さい。

役に立つヒント:時刻形式のプレースホルダーを使用して、ログ・ファイルの名前に日付/時刻情報を添付できます。 使用可能な時刻形式のプレースホルダーが<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>に表示されます。

##### "max_login_attempts" `[int]`
- ログイン試行の最大回数（フロントエンド）。 Default/デフォルト = ５。

##### "numbers" `[string]`
- どのように数字を表示するのが好きですか？あなたにとって一番正しい例を選択してください。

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
- 将来のすべてのパスワードとセッションに使用するアルゴリズムを定義します。

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### "theme" `[string]`
- フロントエンドに使用するテーマ。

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
└─…その他
```

##### "theme_mode" `[string]`
- フロントエンドに使用するテーマのモード。

```
theme_mode
├─normal ("普通")
└─inverted ("反転")
```

##### "magnification" `[float]`
- フォントの倍率。 Default/デフォルト = １。

##### "custom_header" `[string]`
- すべてのフロントエンド・ページの最初にＨＴＭＬとして挿入されます。 ウェブサイトのロゴ、パーソナライズされたヘッダー、スクリプト、などに役立ちます。

##### "custom_footer" `[string]`
- すべてのフロントエンド・ページの最下部にＨＴＭＬとして挿入されます。 法的通知、連絡先リンク、ビジネス情報、などに役立ちます。

#### "web" （カテゴリ）
アップロード・ハンドラの設定。

##### "uploads_log" `[string]`
- ブロックされたすべてのアップロードを記録する場所。 ファイル名を指定するか、無効にしたい場合は空白のままにして下さい。

役に立つヒント:時刻形式のプレースホルダーを使用して、ログ・ファイルの名前に日付/時刻情報を添付できます。 使用可能な時刻形式のプレースホルダーが<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>に表示されます。

##### "forbid_on_block" `[bool]`
- アップロードファイルがブロックされたメッセージと共に、phpMusselから４０３ヘッダーを送るべきか、通常の２００でよいかどうかについて。 False（偽）=いいえ（２００）；​True（真）=はい（４０３）「Default/デフォルト設定」。

##### "unsupported_media_type_header" `[bool]`
- ブラックリストに登録されているファイル・タイプが原因でアップロードがブロックされた場合、phpMusselは、４１５ヘッダーを送信する必要がありますか？​Trueの場合、この設定は`forbid_on_block`よりも優先されます。 False（偽）=いいえ「Default/デフォルト設定」；​True（真）=はい。

##### "max_uploads" `[int]`
- 一度にスキャンできるアップロードファイル数の上限で、これを超えるとスキャンを中断し、ユーザーにその旨を知らせ、論理攻撃からの保護として機能します。 システムやＣＭＳがＤＤｏＳ攻撃にあい、phpMusselがオーバーロードしてＰＨＰプロセスに支障をきたすことがないようにするためです。 推奨数は１０ですが、ハードウェアのスピードによっては、これ以上/以下がよいということもあるでしょう。 この数は、アーカイブのコンテンツは含まないことを覚えておいて下さい。

##### "ignore_upload_errors" `[bool]`
- システム上でphpMusselの機能に修正が必要でない限りはこのディレクティブは通常無効です。 無効に設定すると、`$_FILES` array()に要素の存在を検知したとき、その要素が表すファイルのスキャンが開始され、要素が空白か無であればphpMusselはエラーメッセージを返します。 これは本来phpMusselがあるべき姿です。 しかしＣＭＳにおいては、$_FILESの空要素は普通に発生するものであり、正常なphpMusselの挙動が正常なＣＭＳの挙動を阻害する恐れがあります。 このような場合は、本オプションを有効にして、phpMusselが空要素をスキャンしてエラーメッセージを返すのを避け、要求のあったページへスムーズに進むことができるようにします。 False（偽）=ＯＦＦ「オフ」です。`true`（真）=ＯＮ「オン」です。

##### "theme" `[string]`
- ブロック・イベントに使用するテーマ。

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
└─…その他
```

##### "theme_mode" `[string]`
- ブロック・イベントに使用するテーマのモード。

```
theme_mode
├─normal ("普通")
└─inverted ("反転")
```

##### "magnification" `[float]`
- フォントの倍率。 Default/デフォルト = １。

##### "custom_header" `[string]`
- すべての「アップロード拒否」ページの最初にＨＴＭＬとして挿入されます。 ウェブサイトのロゴ、パーソナライズされたヘッダー、スクリプト、などに役立ちます。

##### "custom_footer" `[string]`
- すべての「アップロード拒否」ページの最下部にＨＴＭＬとして挿入されます。 法的通知、連絡先リンク、ビジネス情報、などに役立ちます。

#### "phpmailer" （カテゴリ）
PHPMailerの設定（二要素認証とＥメール通知に使用されます）。

##### "event_log" `[string]`
- PHPMailerに関連してすべてのイベントを記録するためのファイル。 ファイル名を指定するか、無効にしたい場合は空白のままにして下さい。

役に立つヒント:時刻形式のプレースホルダーを使用して、ログ・ファイルの名前に日付/時刻情報を添付できます。 使用可能な時刻形式のプレースホルダーが<a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>に表示されます。

##### "enable_two_factor" `[bool]`
- このディレクティブは、フロントエンド・アカウントに２ＦＡを使用するかどうかを決定します。

##### "enable_notifications" `[string]`
- アップロードがブロックされたときにＥメールで通知を受け取りたい場合は、ここで受信者のＥメール・アドレスを指定します。

##### "skip_auth_process" `[bool]`
- このディレクティブを`true`に設定すると、PHPMailerはSMTP経由でＥメールを送信するときに通常発生する認証プロセスをスキップします。 このプロセスをスキップすると、送信ＥメールがＭＩＴＭ攻撃にさらされる可能性があるため、これは避けるべきです。 しかし、PHPMailerがSMTPサーバに接続できない場合、このプロセスが必要な場合があります。

##### "host" `[string]`
- 送信Ｅメールに使用するＳＭＴＰホスト。

##### "port" `[int]`
- 送信Ｅメールに使用するポート番号。 Default/デフォルト = 587。

##### "smtp_secure" `[string]`
- ＳＭＴＰ経由でＥメールを送信するときに使用するプロトコル（ＴＬＳまたはＳＳＬ）。

```
smtp_secure
├─default ("-")
├─tls ("TLS")
└─ssl ("SSL")
```

##### "smtp_auth" `[bool]`
- このディレクティブは、ＳＭＴＰセッションを認証するかどうかを決定します（通常はそれをそのまま残すべきです）。

##### "username" `[string]`
- ＳＭＴＰ経由でＥメールを送信するときに使用するユーザー名。

##### "password" `[string]`
- ＳＭＴＰ経由でＥメールを送信するときに使用するパスワード。

##### "set_from_address" `[string]`
- ＳＭＴＰ経由でＥメールを送信するときに引用する送信者アドレス。

##### "set_from_name" `[string]`
- ＳＭＴＰ経由でＥメールを送信するときに引用する送信者名。

##### "add_reply_to_address" `[string]`
- ＳＭＴＰ経由でＥメールを送信するときに引用する返信アドレス。

##### "add_reply_to_name" `[string]`
- ＳＭＴＰ経由でＥメールを送信するときに引用する返信名。

---


### 6. <a name="SECTION6"></a>シグネチャ形式

phpMusselシグネチャ・ファイルの最初の9バイト（`[x0-x8]`）は `phpMussel` で、シグネチャ・ファイルであることを識別する「マジック・ナンバー」として機能します（シグネチャ・ファイルではないファイルを誤って使用するのを防ぐのに役立ちます）。次のバイト（`[x9]`）はシグネチャ・ファイルのタイプを識別するもので、シグネチャ・ファイルを正しく解釈するためにphpMusselが知っている必要があります。次のタイプのシグネチャ・ファイルが認識されます：

タイプ | バイト | 説明
---|---|---
`General_Command_Detections` | `0?` | CSV（カンマ区切り値）のシグネチャ・ファイルです。シグネチャは16進数でエンコードされた、ファイル内から探す文字列です。ここのシグネチャには名前やその他の詳細はありません（検出する文字列のみです）。
`Filename` | `1?` | ファイル名のシグネチャです。
`Hash` | `2?` | ハッシュ・シグネチャです。
`Standard` | `3?` | ファイル内容を直接扱うシグネチャ・ファイルです。
`Standard_RegEx` | `4?` | ファイル内容を直接扱うシグネチャ・ファイルです。シグネチャに正規表現を含められます。
`Normalised` | `5?` | ANSI正規化されたファイル内容を扱うシグネチャ・ファイルです。
`Normalised_RegEx` | `6?` | ANSI正規化されたファイル内容を扱うシグネチャ・ファイルです。シグネチャに正規表現を含められます。
`HTML` | `7?` | HTML正規化されたファイル内容を扱うシグネチャ・ファイルです。
`HTML_RegEx` | `8?` | HTML正規化されたファイル内容を扱うシグネチャ・ファイルです。シグネチャに正規表現を含められます。
`PE_Extended` | `9?` | PEメタデータを扱うシグネチャ・ファイルです（PEのセクション・メタデータを除く）。
`PE_Sectional` | `A?` | PEのセクション・メタデータを扱うシグネチャ・ファイルです。
`Complex_Extended` | `B?` | phpMusselが生成する拡張メタデータに基づく各種ルールを扱うシグネチャ・ファイルです。
`URL_Scanner` | `C?` | URLを扱うシグネチャ・ファイルです。

次のバイト（`[x10]`）は改行（`[0A]`）で、phpMusselシグネチャ・ファイルのヘッダーを終了します。

その後の空でない各行は、シグネチャまたはルールです。各シグネチャまたはルールは1行を占めます。サポートされているシグネチャ形式は以下のとおりです。

#### *ファイル名シグネチャ*
ファイル名シグネチャは、すべて次の形式です：

`NAME:FNRX`

NAMEはそのシグネチャを指す名前、FNRXはファイル名（エンコードされていないもの）に一致する正規表現パターンです。

#### *ハッシュ・シグネチャ*
ハッシュ・シグネチャは、すべて次の形式です：

`HASH:FILESIZE:NAME`

HASHはファイル全体のハッシュ（通常はMD5、SHA1、またはSHA256）、FILESIZEはそのファイルの総サイズ、NAMEはそのシグネチャを指す名前です。

#### *PEセクショナル・シグネチャ*
PEセクショナル・シグネチャは、すべて次の形式です：

`SIZE:HASH:NAME`

HASHはPEファイルのセクションのMD5ハッシュ、SIZEはそのセクションの総サイズ、NAMEはそのシグネチャを指す名前です。

#### *PE拡張シグネチャ*
PE拡張シグネチャは、すべて次の形式です：

`$VAR:HASH:SIZE:NAME`

$VARは照合するPE変数の名前、HASHはその変数のMD5ハッシュ、SIZEはその変数の総サイズ、NAMEはそのシグネチャを指す名前です。

#### *複合拡張シグネチャ*
複合拡張シグネチャは他の種類のシグネチャとはかなり異なり、何に一致するかはシグネチャ自身で指定し、複数の条件に一致させることができます。一致条件は「;」で区切られ、各条件の一致タイプと一致データは「:」で区切られるため、この形式は通常次のようになります：

`$variable1:SOMEDATA;$variable2:SOMEDATA;SignatureName`

利用可能な「一致タイプ」は、これらのシグネチャが処理される時点でスキャナーに公開されている変数に基づいています。

#### *その他のシグネチャ*
その他のシグネチャは、すべて次の形式です：

`NAME:HEX:FROM:TO`

`NAME` はそのシグネチャを指す名前、`HEX` はそのシグネチャで照合するファイルのセグメントを16進数でエンコードしたものです。`FROM` と `TO` は省略可能なパラメーターで、ソースデータのどの位置からどの位置までを照合するかを示します。省略した場合（または `*` の場合）は制限なしで、すべてのソースデータに対して照合されます。正規表現を含まないシグネチャでは、`>` を区切り文字として `HEX` を複数の部分に分割できます。この場合、各部分が同じ順序で連続して見つかる必要があります。

オフセットは、シグネチャ・ファイルが扱うデータのバイト数で数えます（上記の種類に応じて、ファイルの内容、ANSI正規化されたファイルの内容、またはHTML正規化されたファイルの内容のいずれか）。FROMとTOには次の値を使用できます：

値 | 有効な対象 | 説明
---|---|---
`*` | FROM, TO | 制限なし。
`N`（整数） | FROM | 最初のNバイトをスキップします。
`N`（整数） | TO | FROMが開始位置とした場所からNバイトのみを確認します（つまり、TOはFROMの後に確認するバイト数で、データの先頭から数えた位置ではありません）。
`A` | FROM | シグネチャはデータの先頭に一致する必要があります。
`Z` | TO | シグネチャはデータの末尾に一致する必要があります（`A` と `Z` は組み合わせ可能です）。
`SEn` | FROM | ファイル内のセクション番号n（0から数える）のみを確認し、TOは無視します。
`Sn` | FROM | セクション番号n（0から数える）の先頭から開始します。
`Sn+N` | FROM | セクション番号nの先頭からNバイト後を開始位置にします。
`SL` | FROM | 最後のセクションの先頭から開始します。
`SL+N` | FROM | 最後のセクションの先頭からNバイト後を開始位置にします。

注：

- セクションはPortable Executable（PE）ファイルにのみ存在します。ファイルにシグネチャが参照するセクションがない場合、シグネチャはすべてのデータに対して照合されます。
- `+N` の値の後に数字以外のものが続く場合（たとえば `SL+0,4000`。他のスキャナーでは2番目の数字を「最大シフト」として使います）、最初の数字だけが使用され、残りは無視されます（シグネチャはその開始位置から先を確認し、最大シフトはありません）。
- セクションの値はディスク上にあるファイルを参照するため、主にファイルの内容を直接扱うシグネチャ・ファイルで意味を持ちます。
- 数字として読めないものはすべてゼロとして扱われます。
- 正規表現を含むシグネチャでは、`A` と `Z` はデータの先頭（`\A`）とデータの末尾（`$`）のアンカーとして適用されます。

#### *正規表現*
PHPが正規表現として正しく理解し処理する形式であれば、phpMusselとそのシグネチャも正しく処理するはずです。ただし、新しい正規表現ベースのシグネチャを作成するときは、細心の注意を払うことをお勧めします。十分に理解せずに書くと、予期しない結果になる可能性があるためです。正規表現が解析される文脈がわからない場合は、phpMusselのソースコードを参照してください。また、すべてのパターン（ファイル名、アーカイブ・メタデータ、MD5パターンは除く）は16進数でエンコードする必要がある点に注意してください（パターン構文自体を除く）。

パターンは 16 進法でエンコードされているため、「任意のバイト」の長い連続は任意の文字のペアとして書かれます（たとえば「少なくとも 11060 バイト」は `(?:..){11060,}`）。PCRE（PHP が使う正規表現エンジン）はグループの各繰り返しを個別にコンパイルし、パターンのコンパイル後のサイズを制限するため、グループを数千回繰り返すパターンはコンパイルに失敗することがあります（"regular expression is too large"）。コンパイルできないシグネチャは何にも一致することができず、PHP はそのことを知らせてくれません。

これを避けるため、phpMussel はファイルの内容、正規化されたデータ、HTML 正規化されたデータの正規表現シグネチャを読み込むときに、そのような繰り返しを自動的に書き換えます。`(?:..){N}`、`(?:..){N,}`、または `(?:..){N,M}` と正確に書かれた繰り返しは、ずっと小さいサイズにコンパイルされる等価な形に書き換えられます（たとえば `(?:..){11060,}` は `.{22120}(?:..)*` に、`(?:..){400,500}` は `.{800}(?:..){0,100}` になります）。これは N が 256 以上の場合に限ります。いくつかの制限があります:

- 書き換えられるのは正確に `(?:..)` の繰り返しだけで、また 2N が 65535 を超えない場合だけです（そうでなければパターンはそのまま残り、コンパイルに失敗する可能性があります）。
- 繰り返しの必須部分（N）だけが小さくなります。範囲の任意部分（M から N を引いたもの）は小さくならないため、数千の任意のバイトを許す範囲はコンパイルに失敗する可能性があります。
- ファイル名のシグネチャやその他の正規表現は書き換えられません。
- 新しいシグネチャを書くときは、N バイトの連続に一致させるには `.{2N}`（`(?:..){N}` ではなく）を使い、任意の長さの連続には `(?:..)*` を使ってください。
- この動作は PHP 7.3 以上でのみテストされています（PHP 7.2 は古いバージョンの PCRE を使います）。

---


### 7. <a name="SECTION7"></a>既知の互換性問題

#### アンチウイルス・ソフトウェアとの互換性

phpMusselといくつかのアンチウイルス・ベンダーの間で、互換性の問題が過去に発生したことがあります。可能なときに、phpMusselのコードベースの最新バージョンをVirusTotalで確認し、問題が報告されていればここに記載します。

最近確認したとき（2026年12月26日）、問題は報告されませんでした。

私はシグネチャ・ファイル、ドキュメント、その他の付随コンテンツは確認しません。シグネチャ・ファイルは、他のアンチウイルス・ソリューションが検出するとき、常にいくつかの誤検知を引き起こします。したがって、別のアンチウイルス・ソリューションが既に導入されているマシンにphpMusselをインストールする場合は、phpMusselのシグネチャ・ファイルをホワイトリストに登録することを強くお勧めします。

*参照：[互換性チャート](https://maikuolan.github.io/Compatibility-Charts/)。*

---


### 8. <a name="SECTION8"></a>よくある質問（FAQ）

- [シグネチャはどのくらいの頻度で更新されますか？](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [phpMusselの使用中に問題が発生しましたが、どうすればよいかわかりません！助けてください！](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [7.2.0より古いPHPバージョンでphpMussel v3を使用したいのですが、手伝ってもらえますか？](#user-content-MINIMUM_PHP_VERSION_V3)
- [複数のドメインを保護するために1つのphpMusselインストールを使用できますか？](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [自分でこれをインストールしてウェブサイトで動作させる手間をかけたくありません。費用を払って代わりにやってもらえますか？](#user-content-PAY_YOU_TO_DO_IT)
- [あなたやこのプロジェクトの開発者に、個別の作業を依頼できますか？](#user-content-HIRE_FOR_PRIVATE_WORK)
- [専門的な変更やカスタマイズなどが必要です。手伝ってもらえますか？](#user-content-SPECIALIST_MODIFICATIONS)
- [私は開発者、ウェブデザイナー、またはプログラマーです。このプロジェクトに関連する作業を引き受けることや、依頼することはできますか？](#user-content-ACCEPT_OR_OFFER_WORK)
- [プロジェクトに貢献したいのですが、できますか？](#user-content-WANT_TO_CONTRIBUTE)
- [ファイルのスキャン時に特定の詳細情報にアクセスするにはどうすればよいですか？](#user-content-SCAN_DEBUGGING)
- [ブラックリスト – ホワイトリスト – グレーリスト – これらは何ですか？どのように使用しますか？](#user-content-BLACK_WHITE_GREY)
- [「PDO DSN」とは何ですか？phpMusselでPDOを使用するにはどうすればよいですか？](#user-content-HOW_TO_USE_PDO)
- [アップロード機能が非同期です（ajax、ajaj、jsonなどを使用しています）。アップロードがブロックされても、特別なメッセージや警告が表示されません。なぜですか？](#user-content-AJAX_AJAJ_JSON)
- [phpMusselはEICARを検出できますか？](#user-content-DETECT_EICAR)
- [アーカイブや圧縮ファイルをスキャンするとき、phpMusselはどのように自分自身を保護しますか？](#user-content-ARCHIVE_SAFEGUARDS)
- [phpMusselはPDFドキュメントやMicrosoft Officeドキュメントの内部で何をスキャンしますか？](#user-content-PDF_OLE_SCANNING)

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>シグネチャはどのくらいの頻度で更新されますか？

更新頻度は、対象のシグネチャ・ファイルによって異なります。phpMusselのシグネチャ・ファイルのすべてのメンテナーは、一般に、シグネチャをできるだけ最新の状態に保とうとしています。しかし、私たちには他にもやるべきことやプロジェクト外の生活があり、また私たちは誰もプロジェクトの作業に対して金銭的な報酬を受け取っていないため、正確な更新スケジュールは保証できません。一般に、シグネチャは更新する十分な時間があるときに更新されます。協力していただける場合は、いつでも歓迎します。

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>phpMusselの使用中に問題が発生しましたが、どうすればよいかわかりません！助けてください！

- 最新バージョンのソフトウェアを使用していますか？シグネチャ・ファイルは最新バージョンですか？どちらかがそうでない場合は、まずすべてを更新し、問題が解決するかどうかを確認してください。問題が続く場合は、引き続き読んでください。
- ドキュメントに目を通しましたか？まだの場合は、目を通してください。ドキュメントを使用して問題を解決できない場合は、引き続き読んでください。
- **[イシューページ](https://github.com/phpMussel/phpMussel/issues)** を確認しましたか？問題が以前に言及されていないかを確認してください。言及されている場合は、提案やアイデア、解決策が示されているかを確認し、問題の解決に必要に応じてそれらに従ってください。
- それでも問題が解決しない場合は、イシューページで新しいイシューを作成して、助けを求めてください。

#### <a name="MINIMUM_PHP_VERSION_V3"></a>7.2.0より古いPHPバージョンでphpMussel v3を使用したいのですが、手伝ってもらえますか？

いいえ。phpMussel v3にはPHP 7.2以上が必要です。

*参照：[互換性チャート](https://maikuolan.github.io/Compatibility-Charts/)。*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>複数のドメインを保護するために1つのphpMusselインストールを使用できますか？

はい。

#### <a name="PAY_YOU_TO_DO_IT"></a>自分でこれをインストールしてウェブサイトで動作させる手間をかけたくありません。費用を払って代わりにやってもらえますか？

おそらく。これは個別の状況に応じて検討します。必要なことと提供できるものを教えてください。私たちが手伝えるかどうかをお知らせします。

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>あなたやこのプロジェクトの開発者に、個別の作業を依頼できますか？

*上記を参照してください。*

#### <a name="SPECIALIST_MODIFICATIONS"></a>専門的な変更やカスタマイズなどが必要です。手伝ってもらえますか？

*上記を参照してください。*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>私は開発者、ウェブデザイナー、またはプログラマーです。このプロジェクトに関連する作業を引き受けることや、依頼することはできますか？

はい。当プロジェクトのライセンスはこれを禁止していません。

#### <a name="WANT_TO_CONTRIBUTE"></a>プロジェクトに貢献したいのですが、できますか？

はい。プロジェクトへの貢献は大歓迎です。詳しくは「CONTRIBUTING.md」を参照してください。

#### <a name="SCAN_DEBUGGING"></a>ファイルのスキャン時に特定の詳細情報にアクセスするにはどうすればよいですか？

ファイルの詳細情報には、phpMusselにスキャンを指示する前に、その目的で使用する配列を割り当てることでアクセスできます。

以下の例では、その目的で `$Foo` が割り当てられています。`/file/path/...` をスキャンすると、`/file/path/...` に含まれるファイルの詳細情報が `$Foo` に格納されます。

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);

$Scanner->setScanDebugArray($Foo);

$Results = $Scanner->scan('/file/path/...');

var_dump($Foo);
```

この配列は多次元配列で、各要素がスキャンされるファイルを表し、サブ要素がそのファイルの詳細を表します。サブ要素は次のとおりです：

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

*† – キャッシュされた結果には含まれません（新しいスキャン結果にのみ含まれます）。*

*‡ – PEファイルをスキャンするときにのみ含まれます。*

必要に応じて、次のようにしてこの配列を破棄できます：

```PHP
$Scanner->destroyScanDebugArray($Foo);
```

#### <a name="BLACK_WHITE_GREY"></a>ブラックリスト – ホワイトリスト – グレーリスト – これらは何ですか？どのように使用しますか？

これらの用語は、文脈によって異なる意味を伝えます。phpMusselでは、これらの用語が使用される3つの文脈（ファイルサイズの応答、ファイルタイプの応答、シグネチャ・グレーリスト）があります。

処理コストを最小限に抑えて望む結果を得るために、phpMusselがファイルを実際にスキャンする前に確認できる簡単な項目がいくつかあります（例えば、ファイルのサイズ、名前、拡張子）。例えば、ファイルが大きすぎる場合や、その拡張子がウェブサイトに受け入れたくない種類のファイルを示している場合、スキャンせずに直ちにファイルをフラグ付けできます。

ファイルサイズの応答は、ファイルが指定された制限を超えたときのphpMusselの応答方法です。実際のリストはありませんが、ファイルはそのサイズに基づいて、実質的にブラックリスト、ホワイトリスト、またはグレーリストに分類されたものと見なせます。制限と望ましい応答をそれぞれ指定するための、省略可能な2つのコンフィギュレーション・ディレクティブがあります。

ファイルタイプの応答は、ファイルの拡張子に対するphpMusselの応答方法です。どの拡張子をブラックリスト、ホワイトリスト、またはグレーリストに含めるかを明示的に指定するための、省略可能な3つのコンフィギュレーション・ディレクティブがあります。ファイルの拡張子が指定された拡張子のいずれかに一致する場合、そのファイルは実質的にそれぞれブラックリスト、ホワイトリスト、またはグレーリストに分類されたものと見なせます。

これら2つの文脈では、ホワイトリストに分類されているとは、スキャンもフラグ付けもすべきではないという意味です。ブラックリストに分類されているとは、フラグ付けすべきという意味です（したがって、スキャンする必要はありません）。グレーリストに分類されているとは、フラグを付けるべきかどうかを判断するためにさらに分析が必要という意味です（したがって、スキャンする必要があります）。

シグネチャ・グレーリストは、実質的に無視すべきシグネチャのリストです（これについては、このドキュメントの前のほうで簡単に説明しています）。グレーリストにあるシグネチャがトリガーされても、phpMusselは処理を続行し、そのシグネチャに対して特別な処置を取りません。トリガーされたシグネチャの通常の動作が暗黙の動作であるため、シグネチャ・ブラックリストはありません。また、phpMusselの通常の動作と既存の機能を考慮すると意味をなさないため、シグネチャ・ホワイトリストもありません。

シグネチャ・ファイル全体を無効化またはアンインストールせずに、特定のシグネチャが原因の問題を解決する必要がある場合は、シグネチャ・グレーリストが役立ちます。

#### <a name="HOW_TO_USE_PDO"></a>「PDO DSN」とは何ですか？phpMusselでPDOを使用するにはどうすればよいですか？

「PDO」は「[PHP Data Objects](https://www.php.net/manual/ja/intro.pdo.php)」の略語です。様々なPHPアプリケーションで一般的に使用されるデータベース・システムにPHPが接続できるようにするためのインターフェースを提供します。

「DSN」は「[data source name](https://en.wikipedia.org/wiki/Data_source_name)」（データソース名）の略語です。「PDO DSN」は、PDOがデータベースに接続する方法を記述します。

phpMusselは、キャッシュにPDOを使用するオプションを提供しています。これが正しく機能するには、phpMusselを設定してPDOを有効にし、phpMusselが使用する新しいデータベースを作成し（使用するデータベースがまだ決まっていない場合）、以下で説明する構造に従ってデータベースに新しいテーブルを作成する必要があります。

データベース接続には成功したが、必要なテーブルが存在しない場合、phpMusselはテーブルを自動的に作成しようとします。ただし、この動作は十分にテストされていないため、成功は保証できません。

これはもちろん、実際にphpMusselでPDOを使用する場合にのみ適用されます。フラットファイル・キャッシュ（phpMusselのデフォルト）または提供されているその他のキャッシュ・オプションで満足している場合は、データベースやテーブルなどの設定は不要です。

以下で説明する構造では、データベース名として「phpmussel」を使用していますが、DSNの構成に同じ名前を使用する限り、データベースには任意の名前を使用できます。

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

phpMusselの `pdo_dsn` コンフィギュレーション・ディレクティブは、次のように設定する必要があります。

```
使用するデータベース・ドライバーに応じて...
├─4d （警告：実験的、未テスト、非推奨！）
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └データベースを見つけるために接続するホスト。
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └使用するデータベースの名前。
│                │              │
│                │              └ホストに接続するポート番号。
│                │
│                └データベースを見つけるために接続するホスト。
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └使用するデータベースの名前。
│    │          │
│    │          └データベースを見つけるために接続するホスト。
│    │
│    └可能な値：「mssql」、「sybase」、「dblib」。
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├ローカル・データベース・ファイルへのパスにすることができます。
│                    │
│                    ├ホストとポート番号で接続できます。
│                    │
│                    └これを使用する場合は、Firebirdのドキュメントを参照してください。
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └接続するカタログ登録されたデータベース。
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └接続するカタログ登録されたデータベース。
├─mysql （最も推奨されます！）
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └ホストに接続するポート番号。
│                 │            │
│                 │            └データベースを見つけるために接続するホスト。
│                 │
│                 └使用するデータベースの名前。
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├特定のカタログ登録されたデータベースを指定できます。
│               │
│               ├ホストとポート番号で接続できます。
│               │
│               └これを使用する場合は、Oracleのドキュメントを参照してください。
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├特定のカタログ登録されたデータベースを指定できます。
│         │
│         ├ホストとポート番号で接続できます。
│         │
│         └これを使用する場合は、ODBC/DB2のドキュメントを参照してください。
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └使用するデータベースの名前。
│               │              │
│               │              └ホストに接続するポート番号。
│               │
│               └データベースを見つけるために接続するホスト。
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └使用するローカル・データベース・ファイルへのパス。
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └使用するデータベースの名前。
                   │         │
                   │         └ホストに接続するポート番号。
                   │
                   └データベースを見つけるために接続するホスト。
```

DSNの特定の部分に何を指定すべきかわからない場合は、まず何も変更せずにそのまま試し、機能するかどうかを確認してください。

`pdo_username` と `pdo_password` には、データベース用に選択したユーザー名とパスワードを指定する必要があります。

#### <a name="AJAX_AJAJ_JSON"></a>アップロード機能が非同期です（ajax、ajaj、jsonなどを使用しています）。アップロードがブロックされても、特別なメッセージや警告が表示されません。なぜですか？

これは正常な動作です。phpMusselの標準の「アップロード拒否」ページはHTMLとして提供されます。通常の同期リクエストにはこれで十分ですが、アップロード機能が別の形式を期待している場合には十分でない可能性があります。アップロード機能が非同期の場合、またはアップロードの状態が非同期で返されることを想定している場合、phpMusselにそのニーズを満たさせるための方法がいくつかあります。

1. HTML以外のものを返すカスタム出力テンプレートを作成する。
2. カスタム・プラグインを作成して標準の「アップロード拒否」ページを完全に回避し、アップロードがブロックされたときにアップロード・ハンドラーに別の処理を行わせる（この目的に役立つプラグイン・フックがアップロード・ハンドラーに用意されています）。
3. アップロード・ハンドラーを完全に無効にし、代わりにアップロード機能の中からphpMusselのAPIを呼び出す。

#### <a name="DETECT_EICAR"></a>phpMusselはEICARを検出できますか？

はい。EICARを検出するシグネチャは、「phpMussel標準正規表現シグネチャ・ファイル」（`phpmussel_regex.db`）に含まれています。このシグネチャ・ファイルがインストールされ、有効になっていれば、phpMusselはEICARを検出できるはずです。ClamAVデータベースにもEICAR検出専用のシグネチャが多数含まれているため、ClamAVはEICARを容易に検出できます。しかし、phpMusselはClamAVが提供するシグネチャ全体のうち縮小された一部のみを使用するため、それだけではphpMusselがEICARを検出するのに十分でない場合があります。検出できるかどうかは、実際のコンフィギュレーションによっても異なります。

#### <a name="ARCHIVE_SAFEGUARDS"></a>アーカイブや圧縮ファイルをスキャンするとき、phpMusselはどのように自分自身を保護しますか？

アーカイブや圧縮ファイルは、悪意のある内容を隠すために使われることがあり、またスキャナー自体を攻撃するために使われることもあります（たとえば、非常に小さなファイルが膨大な量のデータに展開する、アーカイブがアーカイブの中に荒唐無稽な深さまで入れ子になっている、またはアーカイブが自分自身のコピーを含んでいる、など）。phpMusselはこれらに対して複数の保護措置を講じています：

- **再帰の深さ:** アーカイブ内のアーカイブは、`max_recursion` で指定された深さ（デフォルトは 3）までしかスキャンされません。それより深く入れ子になっているものは "Recursion depth limit exceeded" として検出されます。
- **Quine（クワイン）:** アーカイブの文脈では、「quine」とは自分自身（または自分を含む任意のアーカイブ）の完全なコピーを含むアーカイブまたは圧縮ファイルです。これがあると、アーカイブを再帰的に展開するスキャナーはリソースを使い果たすまで動き続けます。これらは "Quine" として検出され、それ以上展開されません。
- **サイズ制限:** `max_decompressed_entry_size` と `max_decompressed_total_size` ディレクティブは、展開された内容がどこまで大きくなれるかを制限します。制限を超えた内容は切り捨てられます（制限内のものは引き続きスキャンされます）。スキャンは部分的として記録されます（[スキャナー API](#user-content-SECTION3) を参照してください）。PHP で利用可能なメモリが少ない場合、制限は自動的に引き下げられます。
- **ファイル数:** `max_files_in_archives` ディレクティブは、1 つのアーカイブ内からスキャンされるファイル数を制限します（デフォルトでは制限なしです）。
- **階層と時間:** 圧縮データの中の圧縮データ（たとえば、GZ ファイルの中に BZ ファイルがあり、その中に…）は、最大 16 階層まで展開され、圧縮ファイルの展開には時間の予算が適用されます（PHP が実行時間を制限している場合は PHP の `max_execution_time` の 3 分の 1、それ以外は 30 秒）。
- **暗号化:** 暗号化されたアーカイブの内容（およびパスワードで保護された PDF ドキュメントや Microsoft Office ドキュメントなど、他の暗号化されたコンテナの内容）はスキャンできないため、`block_encrypted_archives` ディレクティブを使ってそれらをブロックできます。

ほとんどの形式は phpMussel 独自のコードで展開されますが、一部は PHP 拡張に依存します（ZIP は `zip`、RAR は `rar`、LZF は `lzf`、BZ は `bz2`。一部の形式は deflate 圧縮された内容に `zlib` を使います）。拡張が不足している場合、それに依存するものは展開できません。

#### <a name="PDF_OLE_SCANNING"></a>phpMusselはPDFドキュメントやMicrosoft Officeドキュメントの内部で何をスキャンしますか？

まず、すべてのファイルが全体としてスキャンされます。これはそのままの形で保存されている内容には十分ですが、変換された形で保存されている内容（たとえば圧縮されたもの）には十分ではありません。シグネチャは、それをまずデコードしないと見ることができません。そのため、PDF ドキュメントと OLE 複合ファイル（DOC、XLS、PPT など従来の Microsoft Office ドキュメントや、最近の Office ドキュメント内の `vbaProject.bin` マクロ部分が使うバイナリ形式）については、phpMussel はそのような内容をデコードしてスキャンも行い、アーカイブの内容とほぼ同じように扱います:

- **PDF ドキュメント:**
  - 埋め込みファイル（実際の名前でスキャンされ、それ自体がアーカイブやドキュメントならさらにスキャンされます）。
  - JavaScript。
  - オブジェクトストリームのデコードされた内容（圧縮のために、起動やオープンのアクションなどがシグネチャから見えなくなるのを防ぐため）。
  - ドキュメントの相互参照データには依存しません（悪意のあるファイルでは破損や偽造がよくあります）。代わりに、ファイル内で見つかったすべてのオブジェクトを調べます。増分更新で残された古いリビジョンも含みます。
- **OLE 複合ファイル:**
  - VBA マクロのソースコード（圧縮されて保存され、スキャンのために展開されます）。
  - ドキュメントに埋め込まれたオブジェクト（たとえば Word や Excel ドキュメントに埋め込まれたファイル、PowerPoint プレゼンテーションの埋め込みオブジェクト）。これらも順にスキャンされ、その中のマクロも含まれます。
  - 最近の Office ドキュメント（DOCX、XLSX、PPTX など）と OpenDocument ファイルは ZIP アーカイブであり、そのようにスキャンされ、その中のマクロ部分も含まれます。

アーカイブと同じ制限が適用されます。`max_decompressed_entry_size` と `max_decompressed_total_size` ディレクティブはデコードされる内容の量を制限し（制限を超えた内容は切り捨てられ、スキャンは部分的として記録されます）、1 つの PDF ドキュメントから公開されるエントリーの数は制限され、暗号化された PDF ドキュメントと Office ドキュメントは `block_encrypted_archives` が有効な場合にブロックされます（無効な場合、暗号化された内容はスキャンできないため、スキャンは部分的として記録されます）。部分的なスキャンの報告方法については、[スキャナー API](#user-content-SECTION3) を参照してください。

---


### 9. <a name="SECTION9"></a>法的情報

#### 9.0 セクションの前書き

ドキュメントのこのセクションでは、パッケージの使用と実装に関する法的考慮事項を説明し、関連する基本情報を提供します。これは、活動している国に存在する可能性のある法的要件への準拠を確実にするために、一部のユーザーにとって重要です。一部のユーザーは、この情報に合わせてウェブサイトのポリシーを調整する必要があるかもしれません。

まず、私（パッケージの作者）は弁護士でも、いかなる種類の法律の専門家でもないことをご了承ください。したがって、私は法的助言を提供する資格を持ちません。また、正確な法的要件は国や法域によって異なる場合があり、そうした要件が互いに矛盾することもあります（例えば、[プライバシーの権利](https://ja.wikipedia.org/wiki/%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC)や[忘れられる権利](https://ja.wikipedia.org/wiki/%E5%BF%98%E3%82%8C%E3%82%89%E3%82%8C%E3%82%8B%E6%A8%A9%E5%88%A9)を重視する国と、長期の[データの保持](https://en.wikipedia.org/wiki/Data_retention)を重視する国の場合など）。また、パッケージは特定の国や法域に限定されずに利用できるため、ユーザー層は地理的に多様である可能性が高いと考えられます。これらの点を踏まえ、私は、すべてのユーザーにとって、あらゆる面で「法的に準拠している」ことが何を意味するかを述べる立場にありません。ただし、ここに記載する情報が、パッケージの文脈で法的要件を満たすために何をする必要があるかをご自身で判断する助けになれば幸いです。ここに記載する情報について疑問や懸念がある場合、または法的な観点から追加の助けや助言が必要な場合は、資格のある法律の専門家に相談することをお勧めします。

#### 9.1 責任

パッケージのライセンスに記載されているとおり、パッケージはいかなる保証もなく提供されます。これには、あらゆる責任の範囲が含まれます（ただし、これに限定されません）。パッケージは、便利にご利用いただけるよう、またお役に立ち、何らかの利点をもたらすことを願って提供されています。ただし、パッケージを使用するか実装するかは、ご自身の選択です。パッケージを使用または実装する義務はありませんが、使用または実装する場合は、その決定に対してご自身が責任を負います。その決定の結果について、直接的、間接的、黙示的、その他いかなる性質であれ、私も、パッケージへのその他の貢献者も、法的責任を負いません。

#### 9.2 第三者

正確なコンフィギュレーションと実装に応じて、パッケージは場合により第三者と通信し、情報を共有することがあります。この情報は、一部の法域では、文脈によって「[個人識別情報](https://ja.wikipedia.org/wiki/%E5%80%8B%E4%BA%BA%E6%83%85%E5%A0%B1)」（PII）に該当すると定義されることがあります。

これらの第三者がこの情報をどのように使用するかは、各第三者が定める各種ポリシーに従い、このドキュメントの範囲外です。ただし、いずれの場合も、第三者との情報の共有を無効にできます。いずれの場合も、共有を有効にすることを選択した場合は、これらの第三者によるPIIのプライバシー、セキュリティ、および使用に関する懸念事項を確認するのは、ご自身の責任です。疑問がある場合、またはPIIに関する第三者の行為に不満がある場合は、第三者との情報の共有をすべて無効にすることをお勧めします。

透明性のため、共有される情報の種類と共有先を以下に示します。

##### 9.2.1 URLスキャナー

ファイルのアップロード内で見つかったURLは、パッケージのコンフィギュレーションに応じて、GoogleセーフブラウジングAPIと共有される場合があります。GoogleセーフブラウジングAPIは正しく動作するためにAPIキーを必要とするため、デフォルトでは無効になっています。

*関連するコンフィギュレーション・ディレクティブ：*
- `urlscanner` -> `google_api_key`

##### 9.2.2 VIRUSTOTAL

phpMusselがファイルのアップロードをスキャンするとき、パッケージの設定に応じて、そのファイルのハッシュがVirusTotal APIと共有される場合があります。将来、ファイル全体を共有できるようにする計画もありますが、現時点ではこの機能はサポートされていません。VirusTotal APIは正しく動作するためにAPIキーを必要とするため、デフォルトでは無効になっています。

VirusTotalと共有される情報（ファイルおよび関連するファイルメタデータを含む）は、研究目的で、同社のパートナー、関連会社、その他と共有されることもあります。詳細は、同社のプライバシーポリシーで説明されています。

*参照：[Privacy Policy &ndash; VirusTotal](https://support.virustotal.com/hc/en-us/articles/115002168385-Privacy-Policy)。*

*関連するコンフィギュレーション・ディレクティブ：*
- `virustotal` -> `vt_public_api_key`

#### 9.3 ロギング

ロギングは、いくつかの理由からphpMusselの重要な要素です。ロギングがなければ、誤検知を診断すること、特定の状況でphpMusselがどれだけ効果的かを正確に把握すること、問題点がどこにあり、意図したとおりに機能し続けるためにコンフィギュレーションやシグネチャにどのような変更が必要かを判断することは困難になる場合があります。ただし、ロギングはすべてのユーザーに望ましいとは限らず、完全に任意です。phpMusselでは、ロギングはデフォルトで無効になっています。有効にするには、phpMusselを適切に設定する必要があります。

また、ロギングが法的に許可されるかどうか、およびその範囲（例：記録できる情報の種類、期間、状況）は、法域や、phpMusselを実装する状況（例：個人として、企業として、商業的または非商業的に運用しているかどうか）によって異なる場合があります。そのため、このセクションを注意深くお読みいただくと役立つ場合があります。

phpMusselが実行できるロギングには複数の種類があります。ロギングの種類が異なれば、目的も情報の種類も異なります。

##### 9.3.0 スキャン・ログ

パッケージのコンフィギュレーションで有効にすると、phpMusselはスキャンするファイルのログを記録します。この種類のロギングは、2つの形式で使用できます：
- 判読可能なログ・ファイル。
- シリアライズされたログ・ファイル。

判読可能なログ・ファイルのエントリは、通常次のようになります（例）：

```
Sun, 19 Jul 2020 13:33:31 +0800 開始しました。
→ 「ascii_standard_testfile.txt」をチェックしています。
─→ phpMussel-Testfile.ASCII.Standardを検出しました（ascii_standard_testfile.txt）！
Sun, 19 Jul 2020 13:33:31 +0800 完了しました。
```

スキャン・ログ・エントリには、通常、次の情報が含まれます：
- ファイルがスキャンされた日時。
- スキャンしたファイルの名前。
- ファイル内で何が検出されたか（何かが検出された場合）。

*関連するコンフィギュレーション・ディレクティブ：*
- `general` -> `scan_log`
- `general` -> `scan_log_serialized`

これらのディレクティブを空のままにすると、この種類のロギングは無効のままです。

##### 9.3.1 アップロード・ログ

パッケージのコンフィギュレーションで有効にすると、phpMusselはブロックされたアップロードのログを記録します。

*ログ・エントリの例：*

```
日時: Sun, 19 Jul 2020 13:33:31 +0800
IPアドレス: 127.0.0.x
== スキャン結果（フラグが立てられた理由） ==
phpMussel-Testfile.ASCII.Standardを検出しました（ascii_standard_testfile.txt）！
== ハッシュ・シグネチャの再構築 ==
dcacac499064454218823fbabff7e09b5b011c0c877ee6f215f35bffb195b6e9:654:ascii_standard_testfile.txt
「1595142388-2e017ea9ac1478e45dc15794a1fc18c0.qfu」として検疫されました。
```

これらのログ・エントリには、通常、次の情報が含まれます：
- アップロードがブロックされた日時。
- アップロード元のIPアドレス。
- ファイルがブロックされた理由（検出されたもの）。
- ブロックされたファイルの名前。
- ブロックされたファイルのチェックサムとサイズ。
- ファイルが検疫されたかどうか、および検疫された場合の内部名。

*関連するコンフィギュレーション・ディレクティブ：*
- `web` -> `uploads_log`

##### 9.3.2 フロントエンド・ロギング

この種類のロギングはフロントエンドのログイン試行に関するもので、ユーザーがフロントエンドにログインしようとしたときにのみ発生します（フロントエンドへのアクセスが有効な場合）。

フロントエンドのログ・エントリには、ログインしようとしているユーザーのIPアドレス、試行が行われた日時、試行の結果（ログインに成功したか、失敗したか）が含まれます。フロントエンドのログ・エントリは、通常、次のようになります（例）：

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - ログインしました。
```

*関連するコンフィギュレーション・ディレクティブ：*
- `general` -> `frontend_log`

##### 9.3.3 ログ・ローテーション

一定期間後にログを削除したい場合や、法律によりログの削除が求められる場合があります（ログを保持できる期間が法律で制限されている場合など）。これは、パッケージのコンフィギュレーションで指定された日付・時刻のマーカーをログ・ファイルの名前に含め（例：`{yyyy}-{mm}-{dd}.log`）、ログ・ローテーションを有効にすることで実現できます（ログ・ローテーションでは、指定された制限を超えたときにログ・ファイルに対して何らかのアクションを実行できます）。

例えば、法律により30日後にログを削除する必要がある場合は、ログ・ファイルの名前の指定に `{dd}.log` を使用し（`{dd}` は日を表します）、`log_rotation_limit` の値を `30` に、`log_rotation_action` の値を `Delete` に設定します。

反対に、ログを長期間保持する必要がある場合は、ログ・ローテーションを使用しないか、`log_rotation_action` の値を `Archive` に設定してログ・ファイルを圧縮し、使用するディスク容量の合計を減らせます。

*関連するコンフィギュレーション・ディレクティブ：*
- `general` -> `log_rotation_limit`
- `general` -> `log_rotation_action`

##### 9.3.4 ログ切り捨て

必要に応じて、個々のログ・ファイルが一定のサイズを超えたときに切り詰めることもできます。

*関連するコンフィギュレーション・ディレクティブ：*
- `general` -> `truncate`

##### 9.3.5 IPアドレスの仮名化

まず、用語に馴染みがない方のために説明すると、「仮名化」とは、補足情報なしでは個人データを特定のデータ主体に関連付けることができないようにする処理を指します。ただし、その補足情報は別途保管され、個人データが自然人に関連付けられないようにするための技術的・組織的措置の対象である必要があります。

以下のリソースで詳しく説明されています：
- [[trust-hub.com] What is pseudonymisation?](https://www.trust-hub.com/news/what-is-pseudonymisation/)
- [[dataprotection.ie] Anonymisation and pseudonymisation](https://www.dataprotection.ie/docs/Anonymisation-and-pseudonymisation/1594.htm)
- [[Wikipedia] 仮名化](https://ja.wikipedia.org/wiki/%E4%BB%AE%E5%90%8D%E5%8C%96)

状況によっては、収集・処理・保存するPIIの匿名化または仮名化が法律で義務付けられる場合があります。この概念は以前からありますが、GDPR/DSVGOは「仮名化」に特に言及し、奨励しています。

必要に応じて、phpMusselはIPアドレスをログに記録するときに仮名化を行えます。仮名化すると、IPv4アドレスの最後のオクテット、およびIPv6アドレスの2つ目の部分より後のすべてが「x」に置き換えられます（実質的に、IPv4アドレスを、それが属する24番目のサブネットの最初のアドレスに、IPv6アドレスを32番目のサブネットの最初のアドレスに丸めることになります）。

*関連するコンフィギュレーション・ディレクティブ：*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 統計

phpMusselは、オプションで、ある時点以降にスキャンおよびブロックしたファイルの総数などの統計を記録できます。この機能はデフォルトで無効ですが、パッケージのコンフィギュレーションで有効にできます。記録される情報はPIIとは見なされません。

*関連するコンフィギュレーション・ディレクティブ：*
- `general` -> `statistics`

##### 9.3.7 暗号化

phpMusselは、キャッシュやログ情報を[暗号化](https://ja.wikipedia.org/wiki/%E6%9A%97%E5%8F%B7)しません。キャッシュとログの暗号化は将来導入される可能性がありますが、現時点で具体的な計画はありません。キャッシュやログなど、PIIや機密情報を含む可能性があるphpMusselの各部分に権限のない第三者がアクセスすることを懸念している場合は、phpMusselを公開アクセス可能な場所にインストールせず（例えば、標準の `public_html` ディレクトリや、一般的なウェブサーバーで利用可能な同等のディレクトリの外にインストールしてください）、インストール先のディレクトリに適切に厳しい権限を設定することをお勧めします。それでも懸念が解消されない場合は、懸念の原因となる情報がそもそも収集・記録されないようにphpMusselを設定してください（例えば、ロギングを無効にするなど）。

#### 9.4 Cookie

ユーザーがフロントエンドに正常にログインすると、phpMusselは後続のリクエストでユーザーを識別できるよう[Cookie](https://ja.wikipedia.org/wiki/HTTP_cookie)を設定します（つまり、Cookieはユーザーをログイン・セッションに対して認証するために使用されます）。ログイン・ページにはCookieの警告が目立つように表示され、関連する操作を行うとCookieが設定されることをユーザーに伝えます。Cookieは、コードベースの他の場所では設定されません。

#### 9.5 マーケティングと広告

phpMusselは、マーケティングや広告の目的で情報を収集・処理しません。また、収集または記録した情報を販売したり、そこから利益を得たりすることもありません。phpMusselは商業企業ではなく、いかなる商業的利益とも関係がないため、そのようなことをする意味はありません。これはプロジェクトの開始以来変わりなく、現在も同様です。さらに、そのようなことはプロジェクト全体の精神と目的に反するものであり、私がプロジェクトの維持を続ける限り、決して起こりません。

#### 9.6 プライバシーポリシー

状況によっては、ウェブサイトのすべてのページとセクションにプライバシーポリシーへのリンクをわかりやすく表示することが法律で義務付けられる場合があります。これは、ユーザーにプライバシーの取り扱い、収集するPIIの種類、およびその使用方法を十分に周知するために重要です。phpMusselの「アップロード拒否」ページにそのようなリンクを含められるよう、プライバシーポリシーのURLを指定するコンフィギュレーション・ディレクティブが用意されています。

*関連するコンフィギュレーション・ディレクティブ：*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO

一般データ保護規則（GDPR）は欧州連合（EU）の規則で、2018年5月25日に発効しました。この規則の主な目的は、EUの市民および居住者に自身の個人データに関する制御を与え、プライバシーと個人データに関するEU内の規制を統一することです。

この規則には、EUの内外にいる「データ主体」（識別された自然人または識別可能な自然人）の「[個人識別情報](https://ja.wikipedia.org/wiki/%E5%80%8B%E4%BA%BA%E6%83%85%E5%A0%B1)」（PII）の処理に関する具体的な規定が含まれています。規則に準拠するには、「企業」（規則に定義されているとおり）および関連するシステムとプロセスが、デフォルトで「<a href="https://ja.wikipedia.org/wiki/%E3%83%97%E3%83%A9%E3%82%A4%E3%83%90%E3%82%B7%E3%83%BC%E3%83%90%E3%82%A4%E3%83%87%E3%82%B6%E3%82%A4%E3%83%B3">プライバシー・バイ・デザイン</a>」を採用し、可能な限り高いプライバシー設定を使用し、保存または処理する情報に対して必要な保護措置（データの仮名化や完全な匿名化の実施を含みますが、これらに限りません）を講じ、収集するデータの種類、処理の方法と理由、保持期間、第三者と共有するかどうか、第三者と共有するデータの種類、共有の方法と理由などを、明確かつ誤解のないように宣言する必要があります。

規則に定義されているとおり、合法的な根拠がない限り、データを処理することはできません。一般に、データ主体のデータを合法的な根拠に基づいて処理するには、法的義務の遵守として行うか、データ主体から明示的で、十分な情報に基づく明確な同意を得た後に行う必要があります。

規制の一部は時間の経過とともに変化する可能性があるため、古い情報が広がるのを避けるには、パッケージのドキュメントにここで情報を記載するのではなく、信頼できる情報源から規制について学ぶ方がよいでしょう（ここに記載した情報は、規制の変化に伴い古くなる可能性があります）。

[EUR-Lex](https://eur-lex.europa.eu/)は、EU法に関する情報を提供する欧州連合公式サイトの一部で、GDPR/DSGVOに関する豊富な情報を24言語で（執筆時点）提供しており、PDF形式でのダウンロードも可能です。GDPR/DSGVOについて詳しく知るために、ここで提供されている情報を読むことをお勧めします：
- [REGULATION (EU) 2016/679 OF THE EUROPEAN PARLIAMENT AND OF THE COUNCIL](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex:32016R0679)

[Intersoft Consulting](https://www.intersoft-consulting.de/)も、GDPR/DSGVOに関する豊富な情報をドイツ語と英語で提供しており、さらに詳しく知るのに役立ちます：
- [General Data Protection Regulation (GDPR) – Final text neatly arranged](https://gdpr-info.eu/)

また、WikipediaにはGDPR/DSGVOの簡単な概要（権威あるものではありません）があります：
- [EU一般データ保護規則](https://ja.wikipedia.org/wiki/EU%E4%B8%80%E8%88%AC%E3%83%87%E3%83%BC%E3%82%BF%E4%BF%9D%E8%AD%B7%E8%A6%8F%E5%89%87)

---


最終更新日：2027年1月2日（2027.01.02）。
