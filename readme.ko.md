## phpMussel v3 설명서 (한국어).

### 목차
- 1. [서문](#user-content-SECTION1)
- 2. [설치 방법](#user-content-SECTION2)
- 3. [사용 방법](#user-content-SECTION3)
- 4. [PHPMUSSEL 확장](#user-content-SECTION4)
- 5. [구성 옵션](#user-content-SECTION5)
- 6. [서명 형식](#user-content-SECTION6)
- 7. [알려진 호환성 문제](#user-content-SECTION7)
- 8. [자주 묻는 질문 (FAQ)](#user-content-SECTION8)
- 9. [법률 정보](#user-content-SECTION9)

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project change, it doesn't make sense for me to spend money on translations. Because I'm the sole author/developer/maintainer for the project and I'm not a polyglot, any translations I produce are very likely to contain errors. Unfortunately, that isn't likely to change. If you find any such errors, your help in correcting them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too difficult to work with, please refer to the original English source. If a translation is incomprehensible beyond repair, let me know which, and I can delete it. If you're not sure how to create a pull request, please ask; I can help.*

---


### 1. <a name="SECTION1"></a>서문

스크립트가 통합된 곳에서 ClamAV 등의 서명을 기반으로 시스템에 업로드된 파일 내의 트로이 목마, 바이러스, 멀웨어 및 기타 위협 요소를 탐지하기 위한 PHP 스크립트인 phpMussel을 이용해 주셔서 감사합니다.

[PHPMUSSEL](https://phpmussel.github.io/) COPYRIGHT 2013 and beyond GNU/GPLv2 by [Caleb M (Maikuolan)](https://github.com/Maikuolan).

이 스크립트는 자유 소프트웨어입니다; 자유 소프트웨어 재단이 공표한 GNU 일반 공중 사용 허가서의 버전 2 또는 그 이후 버전 (선택 사항)의 조건에 따라 이를 재배포하거나 수정할 수 있습니다. 이 스크립트가 유용할 것이라는 희망에서 배포되었지만 어떠한 보증도 하지 않습니다; 상품성 또는 특정 목적에 대한 적합성에 대한 묵시적인 보증조차 하지 않습니다. 자세한 사항은 `LICENSE.txt` 파일 또는 다음 링크에서 확인할 수 있는 GNU 일반 공중 사용 허가서를 참조하시기 바랍니다:
- <https://www.gnu.org/licenses/>.
- <https://opensource.org/licenses/>.

프로젝트에 영감을 주고 이 스크립트가 활용하는 서명을 제공하는 [ClamAV](https://www.clamav.net/)에게 감사의 말씀을 드립니다. 그 서명 없이는 이 스크립트가 존재하지 않았거나 극히 제한적인 가치밖에 없었을 것입니다.

프로젝트 파일을 호스팅하는 GitHub과 Bitbucket, phpMussel이 활용하는 서명의 추가적인 소스: [PhishTank](https://www.phishtank.com/), [NLNetLabs](https://nlnetlabs.nl/), [Malware.Expert](https://malware.expert/) 등, 이 프로젝트를 지원해 주신 분들, 제가 잊어버리고 언급하지 못했을 다른 분들, 그리고 이 스크립트를 사용해 주신 여러분께 감사의 말씀을 드립니다.

---


### 2. <a name="SECTION2"></a>설치 방법

#### 2.0 COMPOSER를 이용하여 설치

phpMussel v3을 설치하는 권장되는 방법은 Composer를 통해 설치하는 것입니다.

편의를 위해 예전의 주 저장소를 통해 가장 일반적으로 필요한 phpMussel 의존성을 설치할 수 있습니다:

`composer require phpmussel/phpmussel`

또는 구현 시 필요할 의존성을 개별적으로 선택할 수 있습니다. 특정 의존성만 원하고 모든 것이 다 필요하지는 않을 가능성이 높습니다.

phpMussel을 이용하여 무엇이든 하려면 phpMussel 코어 코드베이스가 필요합니다:

`composer require phpmussel/core`

phpMussel에 대한 프론트엔드 관리 기능을 제공합니다:

`composer require phpmussel/frontend`

웹 사이트에 대해 자동 파일 업로드 검사를 제공합니다:

`composer require phpmussel/web`

phpMussel을 대화형 CLI 모드 애플리케이션으로 활용할 수 있도록 해 줍니다:

`composer require phpmussel/cli`

phpMussel과 PHPMailer를 연결하여 phpMussel이 2단계 인증, 차단된 파일 업로드에 대한 이메일 알림 등에 PHPMailer를 활용할 수 있도록 해 줍니다:

`composer require phpmussel/phpmailer`

phpMussel이 무엇이든 감지하려면 서명을 설치해야 합니다. 이를 위한 특정 패키지는 없습니다. 서명을 설치하려면 이 문서의 다음 섹션을 참조하십시오.

또는 Composer를 사용하고 싶지 않다면 여기에서 사전 패키지된 ZIP을 다운로드할 수 있습니다:

https://github.com/phpMussel/Examples

사전 패키지된 ZIP에는 앞서 언급한 모든 의존성과 모든 표준 phpMussel 서명 파일과 구현 시 phpMussel을 사용하는 방법에 대한 예제가 포함되어 있습니다.

#### <a name="INSTALLING_SIGNATURES"></a>2.1 서명 설치

phpMussel은 특정 위협을 감지하기 위해 서명을 요구합니다. 서명을 설치하는 2가지 주요 방법이 있습니다:

1. "SigTool"을 이용하여 서명 생성 및 수동 설치.
2. "phpMussel/Signatures"나 "phpMussel/Examples"에서 서명 다운로드 후 수동 설치.

##### 2.1.0 "SigTool"을 이용하여 서명 생성 및 수동 설치

*참조: [SigTool 설명서](https://github.com/phpMussel/SigTool#documentation).*

*참고 사항: SigTool은 ClamAV의 서명만 처리합니다. phpMussel의 테스트 샘플을 탐지하는 데 필요한 서명이 포함된 phpMussel 전용 서명과 같이 다른 소스에서 서명을 얻으려면 여기에 언급된 다른 방법으로 보완해야 합니다.*

##### 2.1.1 "phpMussel/Signatures"나 "phpMussel/Examples"에서 서명 다운로드 후 수동 설치

먼저 [phpMussel/Signatures](https://github.com/phpMussel/Signatures)로 이동하십시오. 저장소에 다양한 GZ 압축 서명 파일이 포함되어 있습니다. 필요한 파일을 다운로드하고 압축을 푼 다음 설치본의 signatures 디렉토리에 복사하십시오.

또는 [phpMussel/Examples](https://github.com/phpMussel/Examples)에서 최신 ZIP을 다운로드하십시오. 그리고 해당 압축 파일에 들어 있는 서명을 설치본에 복사/붙여넣기할 수 있습니다.

---


### 3. <a name="SECTION3"></a>사용 방법

#### 3.0 PHPMUSSEL 구성

phpMussel을 설치한 후 이를 구성하기 위해 구성 파일이 필요합니다. phpMussel 구성 파일에 INI나 YML 파일 형식을 사용할 수 있습니다. 예제 ZIP 중 하나를 이용하여 작업하는 경우 이미 두 가지 예제 구성 파일인 `phpmussel.ini`와 `phpmussel.yml` 파일이 있습니다; 원한다면 둘 중 하나를 선택하여 작업할 수 있습니다. 예제 ZIP 중 하나를 이용하여 작업하지 않는다면 새 파일을 만들어야 합니다.

phpMussel의 기본 구성에 만족하고 아무것도 변경하지 않으려면 빈 파일을 구성 파일로 사용할 수 있습니다. 구성 파일에서 구성되지 않은 것은 기본값을 사용하므로 기본값과 다른 것을 사용하고 싶은 것만 명시적으로 구성하면 됩니다 (즉, 빈 구성 파일은 phpMussel이 모든 기본값을 사용하도록 합니다).

phpMussel 프론트엔드를 사용하고 싶다면 프론트엔드 구성 페이지에서 모든 것을 구성할 수 있습니다. 단 v3부터는 프론트엔드 로그인 정보가 구성 파일에 저장되므로 프론트엔드에 로그인하려면 최소한 로그인할 때 사용할 계정을 구성해야 하며, 그런 다음 로그인한 후 프론트엔드 구성 페이지를 이용하여 다른 것들을 구성할 수 있습니다.

아래는 사용자 이름이 "admin"이고 비밀번호가 "password"인 새 계정을 프론트엔드에 추가합니다.

INI 파일의 경우:

```INI
[user.admin]
password='$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK'
permissions='1'
```

YML 파일의 경우:

```YAML
user.admin:
 password: "$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK"
 permissions: 1
```

원하는 대로 구성 이름을 지정할 수 있으며 (어떤 형식을 사용하는지 phpMussel이 알 수 있도록 확장자를 유지하는 한) 원하는 곳에 저장할 수 있습니다. 로더를 인스턴스화할 때 경로를 제공하여 phpMussel이 어디서 구성 파일을 찾을지 알려줄 수 있습니다. 경로가 제공되지 않으면 phpMussel은 vendor 디렉토리의 상위에서 구성 파일 찾기를 시도합니다.

Apache와 같은 일부 환경에서는 구성 파일 앞에 점을 붙여 이를 숨기고 공개 액세스를 막을 수도 있습니다.

phpMussel에서 사용할 수 있는 다양한 구성 지시문에 대한 자세한 내용은 이 문서의 구성 섹션을 참조하십시오.

#### 3.1 PHPMUSSEL 코어

phpMussel을 어떻게 사용하고 싶든 거의 모든 구현에는 최소한 다음과 같은 내용이 포함됩니다:

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
```

클래스 이름이 암시하듯이 로더는 phpMussel을 사용하는 데 기본적으로 필요한 것들을 준비하는 것을 담당하고 스캐너는 모든 핵심 검사 기능을 담당합니다.

로더의 생성자는 매개변수 5개를 허용하며 모두 선택 사항입니다.

```PHP
public function __construct(
    string $ConfigurationPath = '',
    string $CachePath = '',
    string $QuarantinePath = '',
    string $SignaturesPath = '',
    string $VendorPath = ''
)
```

1번째 매개변수는 구성 파일의 전체 경로입니다. 생략하면 phpMussel은 vendor 디렉토리의 상위에서 `phpmussel.ini`나 `phpmussel.yml`이라는 이름의 구성 파일을 찾습니다.

2번째 매개변수는 phpMussel이 캐싱과 임시 파일 저장에 사용하도록 허용하는 디렉토리의 경로입니다. 생략하면 phpMussel은 vendor 디렉토리의 상위에 `phpmussel-cache`라는 이름으로 사용할 새 디렉토리 만들기를 시도합니다. 이 경로를 직접 지정하고 싶다면 지정된 디렉토리에 있는 다른 데이터의 원치 않는 손실을 방지하기 위해 빈 디렉토리를 선택하는 것이 가장 좋습니다.

3번째 매개변수는 phpMussel이 격리에 사용하도록 허용하는 디렉토리의 경로입니다. 생략하면 phpMussel은 vendor 디렉토리의 상위에 `phpmussel-quarantine`이라는 이름으로 사용할 새 디렉토리 만들기를 시도합니다. 이 경로를 직접 지정하고 싶다면 지정된 디렉토리에 있는 다른 데이터의 원치 않는 손실을 방지하기 위해 빈 디렉토리를 선택하는 것이 가장 좋습니다. 격리에 사용되는 디렉토리에 대한 공개 액세스를 막는 것이 좋습니다.

4번째 매개변수는 phpMussel의 서명 파일이 포함된 디렉토리의 경로입니다. 생략하면 phpMussel은 vendor 디렉토리의 상위에 있는 `phpmussel-signatures`라는 이름의 디렉토리에서 서명 파일 찾기를 시도합니다.

5번째 매개변수는 vendor 디렉토리의 경로입니다. 절대로 다른 것을 가리켜서는 안 됩니다. 생략하면 phpMussel은 스스로 이 디렉토리 찾기를 시도합니다. 이 매개변수는 일반적인 Composer 프로젝트와 구조가 같지 않을 수도 있는 구현과 쉽게 통합할 수 있도록 제공됩니다.

스캐너의 생성자는 매개변수 1개만 허용하며 이는 필수입니다: 인스턴스화된 로더 객체. 이는 참조로 전달되므로 변수를 이용하여 인스턴스화해야 합니다 (값으로 전달하기 위해 스캐너 내에서 직접 인스턴스화하는 것은 phpMussel을 사용하는 올바른 방법이 아닙니다).

```PHP
public function __construct(\phpMussel\Core\Loader &$Loader)
```

#### 3.2 자동 파일 업로드 검사

업로드 핸들러를 인스턴스화하려면:

```PHP
$Web = new \phpMussel\Web\Web($Loader, $Scanner);
```

파일 업로드를 검사하려면:

```PHP
$Web->scan();
```

선택적으로, 원하는 경우 phpMussel은 문제가 있는 경우 업로드의 이름 복구를 시도할 수 있습니다:

```PHP
$Web->demojibakefier();
```

완전한 예를 들면:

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

*phpMussel 테스트 전용으로 제공되는 무해한 샘플인 `ascii_standard_testfile.txt` 파일 업로드 시도:*

![스크린샷](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/web-v3.0.0-alpha2.png)

#### 3.3 CLI 모드

CLI 핸들러를 인스턴스화하려면:

```PHP
$CLI = new \phpMussel\CLI\CLI($Loader, $Scanner);
```

완전한 예를 들면:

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

*스크린샷:*

![스크린샷](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/cli-v3.5.0.png)

#### 3.4 프론트엔드

프론트엔드를 인스턴스화하려면:

```PHP
$FrontEnd = new \phpMussel\FrontEnd\FrontEnd($Loader, $Scanner);
```

완전한 예를 들면:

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

*스크린샷:*

![스크린샷](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/frontend-v3.4.0.png)

#### 3.5 스캐너 API

원하는 경우 다른 프로그램이나 스크립트에서 phpMussel 스캐너 API를 구현할 수도 있습니다.

완전한 예를 들면:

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

해당 예시에서 주목해야 할 중요한 부분은 `scan()` 메서드입니다. `scan()` 메서드는 매개변수 2개를 허용합니다:

```PHP
public function scan(mixed $Files, int $Format = 0): mixed
```

1번째 매개변수는 문자열이나 배열일 수 있으며 스캐너에 무엇을 검사해야 하는지 알려줍니다. 특정 파일이나 디렉토리를 나타내는 문자열이나 여러 파일/디렉토리를 지정하는 이러한 문자열의 배열일 수 있습니다.

문자열인 경우 데이터를 찾을 수 있는 위치를 가리켜야 합니다. 배열인 경우 배열 키는 검사할 항목의 원래 이름을 나타내야 하고 값은 데이터를 찾을 수 있는 위치를 가리켜야 합니다.

2번째 매개변수는 정수이며 스캐너가 검사 결과를 반환하는 방법을 알려줍니다.

검사 결과를 검사한 각 항목에 대한 정수의 배열로 반환하려면 1을 지정하십시오.

이러한 정수의 의미는 다음과 같습니다:

결과 | 설명
--:|:--
-5 | 다른 이유로 검사를 완료하지 못했음을 나타냄.
-4 | 암호화로 인해 데이터를 검사할 수 없었음을 나타냄.
-3 | phpMussel 서명 파일에 문제가 있었음을 나타냄.
-2 | 검사 중 손상된 데이터가 감지되어 검사를 완료하지 못했음을 나타냄.
-1 | PHP가 검사를 수행하기 위해 요구하는 확장 기능이나 애드온이 없어서 검사를 완료하지 못했음을 나타냄.
0 | 검사 대상이 존재하지 않아서 검사할 것이 없었음을 나타냄.
1 | 대상이 성공적으로 검사되었고 문제가 감지되지 않았음을 나타냄.
2 | 대상이 성공적으로 검사되었고 문제가 감지되었음을 나타냄.

검사 결과를 부울로 반환하려면 2를 지정하십시오.

결과 | 설명
:-:|:--
`true` | 문제가 감지됨 (검사 대상이 악의적이거나 위험함).
`false` | 문제가 감지되지 않음 (검사 대상이 정상일 수 있음).

검사 결과를 검사한 각 항목에 대한 사람이 읽을 수 있는 텍스트의 배열로 반환하려면 3을 지정하십시오.

*출력 예시:*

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

검사 결과를 사람이 읽을 수 있는 텍스트의 문자열로 반환하려면 4를 지정하십시오 (3과 비슷하지만 합쳐져 있습니다).

*출력 예시:*

```
Detected phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)! Detected phpMussel-Testfile.CoEx (coex_testfile.rtf)! Detected encrypted archive or container; Encrypted archives and containers not permitted (encrypted.zip)!
```

형식화된 텍스트 (즉, CLI를 사용할 때 표시되는 검사 결과)를 반환하려면 다른 값을 지정하십시오.

*출력 예시:*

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

##### 부분 스캔

때때로 phpMussel은 대상에 포함된 모든 것을 스캔할 수 없습니다. 이는 대상이 `scannable_threshold`보다 크거나, 압축 파일이나 아카이브의 내용이 압축을 풀 때 적용되는 제한 중 하나에서 잘릴 때(예: `max_decompressed_entry_size` 및 `max_decompressed_total_size`), 또는 아카이브나 문서가 암호화되어 있고 `block_encrypted_archives`가 비활성화되어 있을 때 발생합니다. 이러한 경우 대상은 차단되지 않으며, 스캔할 수 있었던 내용은 문제 없음으로 보고됩니다. "문제 없음"과 "문제 없음, 하지만 모든 것을 확인하지 못함"을 구분하기 위해 스캐너는 이러한 대상을 기록합니다:

- `$Scanner->wasPartial()`은 최근 스캔에서 어떤 대상이라도 부분적으로만 스캔될 수 있었을 때 `true`를 반환합니다.
- `$Loader->ScanResultsPartial`은 부분적으로만 스캔된 대상의 배열입니다. 키는 대상의 이름(스캔 결과에서 사용되는 것)이고, 값은 이유의 배열입니다: `scannable_threshold`(스캔 가능한 데이터의 크기 제한), `decompression_limit`(압축 풀기가 잘림), `archive_limit`(아카이브 내용이 잘림), `encrypted`(내용이 암호화됨).
- 문제가 없는 대상에 대해 반환되는 서식 있는 텍스트(예: CLI 모드 사용 시 출력)는 "No problems found." 대신 "No problems found, but the scan was only partial."라고 말합니다.

다른 반환 형식(정수, 부울, 서식 없는 텍스트)은 영향을 받지 않습니다.

*참조: [파일을 검사할 때 파일에 대한 특정 세부 정보에 액세스하는 방법은 무엇입니까?](#user-content-SCAN_DEBUGGING)*

#### 3.6 2단계 인증

2단계 인증 ("2FA")을 활성화해서 프론트엔드를 더 안전하게 만들 수 있습니다. 2FA를 사용하는 계정에 로그인하면 해당 계정과 연결된 이메일 주소로 이메일이 전송됩니다. 이 이메일에는 "2FA 코드"가 포함되어 있습니다. 사용자는 이 계정으로 로그인하기 위해 사용자 이름과 비밀번호 외에도 해당 코드를 입력해야 합니다. 즉, 공격자가 해당 계정에 로그인하려면 계정 비밀번호만으로는 충분하지 않습니다. 세션과 관련된 2FA 코드를 수신하고 활용하려면 해당 계정과 연결된 이메일 주소에 대한 액세스 권한이 있어야 합니다.

PHPMailer를 설치한 후 phpMussel 구성 페이지 또는 구성 파일을 통해 PHPMailer의 구성 지시문을 채워야 합니다. 이러한 구성 지시문에 대한 자세한 내용은 이 설명서의 구성 섹션에 포함되어 있습니다. PHPMailer 구성 지시문을 채운 후에는 `enable_two_factor`를 `true`로 설정하십시오. 이제 2FA가 활성화되어야 합니다.

다음으로, phpMussel이 해당 계정으로 로그인할 때 어디로 2FA 코드를 보낼지 알 수 있도록 이메일 주소를 계정과 연결해야 합니다. 이렇게 하려면 이메일 주소를 계정의 사용자 이름으로 사용하거나 (`foo@bar.tld`처럼) 일반적으로 이메일을 보낼 때처럼 이메일 주소를 사용자 이름에 포함시키십시오 (`Foo Bar <foo@bar.tld>`처럼).

---


### 4. <a name="SECTION4"></a>PHPMUSSEL 확장

phpMussel은 확장성을 염두에 두고 설계되었습니다. phpMussel 조직의 저장소에 대한 풀 리퀘스트와 일반적인 [기여](https://github.com/phpMussel/.github/blob/master/CONTRIBUTING.md)는 언제나 환영합니다. 그러나 특정 저장소에 기여하기에는 적합하지 않은 방법으로 phpMussel을 수정하거나 확장해야 한다면 그렇게 하는 것도 가능합니다 (예: 조직에서 기밀성이나 개인 정보 보호가 필요하여 공개할 수 없거나 phpMussel을 요구하는 플러그인과 새 Composer 패키지와 같이 자체 저장소에서 공개하는 것이 좋을 수 있는 특정 구현 전용인 수정이나 확장의 경우).

v3부터 모든 phpMussel 기능은 클래스로 존재하며 이는 경우에 따라서는 PHP에서 제공하는 [객체 상속](https://www.php.net/manual/en/language.oop5.inheritance.php) 메커니즘이 phpMussel을 확장하는 쉽고 적절한 방법이 될 수 있음을 의미합니다.

phpMussel은 확장성을 위한 자체 메커니즘도 제공합니다. v3 이전에 선호되는 메커니즘은 phpMussel의 통합 플러그인 시스템이었습니다. v3부터 선호되는 메커니즘은 이벤트 오케스트레이터입니다.

phpMussel을 확장하고 새 플러그인을 작성하기 위한 보일러플레이트 코드는 [보일러플레이트 저장소](https://github.com/phpMussel/plugin-boilerplates)에 공개되어 있습니다. [현재 지원하는 모든 이벤트](https://github.com/phpMussel/plugin-boilerplates/tree/master/boilerplate-v3#currently-supported-events) 목록과 보일러플레이트 코드를 사용하는 방법에 대한 더 자세한 설명도 포함되어 있습니다.

v3 보일러플레이트 코드의 구조는 phpMussel 조직의 다양한 phpMussel v3 저장소의 구조와 동일하다는 것을 알 수 있습니다. 그것은 우연이 아닙니다. 가능하면 확장 목적으로 v3 보일러플레이트 코드를 활용하고 phpMussel v3 자체와 유사한 설계 원칙을 활용하는 것을 추천합니다. 새 확장이나 플러그인을 공개하기로 선택한 경우 이에 대한 Composer 지원을 통합할 수 있으며 그러면 다른 사람들이 phpMussel v3 자체와 같은 방법으로 다른 Composer 의존성과 함께 확장이나 플러그인을 요구하고 구현에 필요한 이벤트 핸들러를 적용하는 것만으로 확장이나 플러그인을 활용하는 것이 이론적으로 가능할 것입니다. (물론 다른 사람들이 존재할 수도 있는 필요한 이벤트 핸들러와 공개한 것의 올바른 설치와 활용에 필요한 기타 정보를 알 수 있도록 설명을 포함하는 것을 잊지 마십시오).

---


### 5. <a name="SECTION5"></a>구성 옵션

다음은 phpMussel이 허용하는 구성 지시문 목록과 그들의 목적과 기능에 대한 설명입니다.

```
구성 (v3)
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

#### "core" (카테고리)
일반 구성 (다른 카테고리에 속하지 않는 핵심 구성).

##### "scan_log" `[string]`
- 모든 검사 결과를 기록할 파일의 이름. 파일 이름을 지정하거나, 비활성화하려면 비워 두십시오.

유용한 팁: 시간 형식 자리 표시자를 사용하여 로그 파일 이름에 날짜/시간 정보를 붙일 수 있습니다. 사용할 수 있는 시간 형식 자리 표시자는 <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>에 표시되어 있습니다.

##### "scan_log_serialized" `[string]`
- 모든 검사 결과를 기록할 파일의 이름 (직렬화된 형식 사용). 파일 이름을 지정하거나, 비활성화하려면 비워 두십시오.

유용한 팁: 시간 형식 자리 표시자를 사용하여 로그 파일 이름에 날짜/시간 정보를 붙일 수 있습니다. 사용할 수 있는 시간 형식 자리 표시자는 <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>에 표시되어 있습니다.

##### "error_log" `[string]`
- 감지된 치명적이지 않은 오류를 기록할 파일. 파일 이름을 지정하거나, 비활성화하려면 비워 두십시오.

유용한 팁: 시간 형식 자리 표시자를 사용하여 로그 파일 이름에 날짜/시간 정보를 붙일 수 있습니다. 사용할 수 있는 시간 형식 자리 표시자는 <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>에 표시되어 있습니다.

##### "outbound_request_log" `[string]`
- 아웃바운드 요청의 결과를 기록할 파일. 파일 이름을 지정하거나, 비활성화하려면 비워 두십시오.

유용한 팁: 시간 형식 자리 표시자를 사용하여 로그 파일 이름에 날짜/시간 정보를 붙일 수 있습니다. 사용할 수 있는 시간 형식 자리 표시자는 <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>에 표시되어 있습니다.

##### "truncate" `[string]`
- 로그 파일이 특정 크기에 도달하면 로그 파일을 자르시겠습니까? 값은 로그 파일이 잘리기 전에 커질 수 있는 최대 크기(B/KB/MB/GB/TB 단위)입니다. 기본값인 0KB는 잘라내기를 비활성화합니다 (로그 파일이 무한정 커질 수 있음). 참고: 개별 로그 파일에 적용됩니다! 로그 파일의 크기는 전체적으로 고려되지 않습니다.

##### "log_rotation_limit" `[int]`
- 로그 회전은 한 번에 존재할 수 있는 로그 파일 수를 제한합니다. 새 로그 파일이 만들어질 때 로그 파일 총 개수가 지정된 제한을 초과하면 지정된 동작이 수행됩니다. 여기에서 원하는 제한을 지정할 수 있습니다. 값을 0으로 설정하면 로그 회전이 비활성화됩니다.

##### "log_rotation_action" `[string]`
- 로그 회전은 한 번에 존재할 수 있는 로그 파일 수를 제한합니다. 새 로그 파일이 만들어질 때 로그 파일 총 개수가 지정된 제한을 초과하면 지정된 동작이 수행됩니다. 여기에서 원하는 동작을 지정할 수 있습니다.

```
log_rotation_action
├─Delete ("제한을 더 이상 초과하지 않을 때까지 가장 오래된 로그 파일을 삭제합니다.")
└─Archive ("먼저 보관한 후, 제한을 더 이상 초과하지 않을 때까지 가장 오래된 로그 파일을 삭제합니다.")
```

##### "timezone" `[string]`
- 사용할 시간대를 지정하는 데 사용됩니다 (예: Africa/Cairo, America/New_York, Asia/Tokyo, Australia/Perth, Europe/Berlin, Pacific/Guam 등). PHP가 이를 자동으로 처리하도록 하려면 "SYSTEM"을 지정하십시오.

```
timezone
├─SYSTEM ("시스템 기본 시간대 사용.")
├─UTC ("UTC")
└─…다른
```

##### "time_offset" `[int]`
- 분 단위 시간대 오프셋.

##### "time_format" `[string]`
- phpMussel이 사용하는 날짜/시간 표기 형식. 요청 시 옵션이 추가될 수 있습니다.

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
└─…다른
```

__*Placeholder – 설명 – 2024-04-30T18:27:49+08:00 기준 예시.*__<br />
`{yyyy}` – 연도 – 예: 2024.<br />
`{yy}` – 줄여 쓴 연도 – 예: 24.<br />
`{Mon}` – 줄여 쓴 월 이름 (영어) – 예: Apr.<br />
`{mm}` – 앞에 0이 붙은 월 – 예: 04.<br />
`{m}` – 월 – 예: 4.<br />
`{Day}` – 줄여 쓴 요일 이름 (영어) – 예: Tue.<br />
`{dd}` – 앞에 0이 붙은 일 – 예: 30.<br />
`{d}` – 해당 월의 일 – 예: 30.<br />
`{hh}` – 앞에 0이 붙은 시간 (24시간제 사용) – 예: 18.<br />
`{h}` – 시간 (24시간제 사용) – 예: 18.<br />
`{ii}` – 앞에 0이 붙은 분 – 예: 27.<br />
`{i}` – 분 – 예: 27.<br />
`{ss}` – 앞에 0이 붙은 초 – 예: 49.<br />
`{s}` – 초 – 예: 49.<br />
`{tz}` – 시간대 (콜론 없음) – 예: +0800.<br />
`{t:z}` – 시간대 (콜론 있음) – 예: +08:00.

##### "ipaddr" `[string]`
- 연결 요청의 IP 주소를 찾을 위치? Cloudflare와 같은 서비스에 유용합니다. Default (기본 설정) = REMOTE_ADDR. 주의: 결과를 이해하지 않는 한 이를 변경하지 마십시오.

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (기본값)")
└─…다른
```

참조:
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid forwarded_for configuration directive](https://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### "delete_on_sight" `[bool]`
- 이 지시문을 활성화하면 스크립트가 감지 기준(서명 또는 기타 방식)에 해당하는 업로드된 파일을 검사 후 즉시 삭제하려고 시도합니다. "클린"으로 판단된 파일은 건드리지 않습니다. 아카이브의 경우, 문제의 파일이 아카이브에 포함된 여러 파일 중 하나에 불과하더라도 아카이브 전체가 삭제됩니다. 파일 업로드 검사에서는 일반적으로 이 지시문을 활성화할 필요가 없습니다. 왜냐하면 PHP는 보통 실행이 끝나면 캐시의 내용을 자동으로 정리하므로, 파일이 이미 이동, 복사 또는 삭제되지 않은 한 서버에 업로드된 파일을 삭제하기 때문입니다. 이 지시문은 PHP가 항상 예상대로 동작하지 않을 수 있는 환경에서 추가적인 보안 조치로 마련되어 있습니다. False = 검사 후 파일을 그대로 둠 (기본 설정); True = 검사 후 클린 상태가 아니면 즉시 삭제.

##### "lang" `[string]`
- phpMussel의 기본 언어를 설정합니다.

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
- 가능할 때마다 HTTP_ACCEPT_LANGUAGE에 따라 현지화하시겠습니까? True = 예 (Default / 기본 설정); False = 아니오.

##### "scan_cache_expiry" `[int]`
- phpMussel이 스캐닝 결과를 얼마 동안 캐시해야 합니까? 값은 스캐닝 결과를 캐시할 시간(초)입니다. 기본값은 21600초 (6시간)이며, 값을 0으로 설정하면 스캐닝 결과 캐싱이 비활성화됩니다.

##### "maintenance_mode" `[bool]`
- 유지 관리 모드를 활성화하시겠습니까? True = 예; False = 아니오 (Default / 기본 설정). 프론트엔드 이외의 모든 것을 비활성화합니다. CMS, 프레임워크 등을 업데이트할 때 유용합니다.

##### "statistics" `[bool]`
- phpMussel 사용 통계를 추적합니까? True = 예; False = 아니오 (Default / 기본 설정).

##### "hide_version" `[bool]`
- 로그 및 페이지 출력에서 버전 정보 숨기기? True = 예; False = 아니오 (Default / 기본 설정).

##### "disabled_channels" `[string]`
- 이것은 phpMussel이 요청을 보낼 때 특정 채널을 사용하지 못하게 하는 데 사용할 수 있습니다.

```
disabled_channels
├─GitHub ("GitHub")
├─BitBucket ("BitBucket")
├─VirusTotal_HTTPS ("VirusTotal (HTTPS)")
└─VirusTotal_HTTP ("VirusTotal (HTTP)")
```

##### "request_proxy" `[string]`
- 아웃바운드 요청을 프록시를 통해 보내려면, 여기에 해당 프록시를 지정하십시오. 그렇지 않은 경우, 이 항목을 비워 두십시오.

##### "request_proxyauth" `[string]`
- 프록시를 통해 아웃바운드 요청을 보내고 해당 프록시에 사용자 이름과 비밀번호가 필요한 경우, 여기에 해당 사용자 이름과 비밀번호를 지정하십시오 (예를 들어, `user:pass`). 그렇지 않은 경우, 이 항목을 비워 두십시오.

##### "default_timeout" `[int]`
- 외부 요청에 사용할 기본 제한 시간? Default (기본 설정) = 12초.

#### "signatures" (카테고리)
서명, 서명 파일, 등의 설정.

##### "active" `[string]`
- 쉼표로 구분된 활성 서명 파일 목록입니다. 참고: 서명 파일은 설치한 후에만 활성화할 수 있습니다. 테스트 파일이 올바르게 작동하려면 서명 파일을 설치하고 활성화해야 합니다.

##### "fail_silently" `[bool]`
- 서명 파일이 누락되거나 손상된 경우 phpMussel이 이를 보고해야 합니까? `fail_silently`가 비활성화된 경우 스캔 시 누락되거나 손상된 파일이 보고되고, `fail_silently`가 활성화된 경우 무시되어 해당 파일에 대해 스캔 보고서에 문제가 보고되지 않습니다. 충돌이나 이와 유사한 문제가 발생하지 않는 한 일반적으로 이 설정을 그대로 두는 것이 좋습니다. False = 비활성화; True = 활성화 (Default / 기본 설정).

##### "fail_extensions_silently" `[bool]`
- 확장자가 없는 경우 phpMussel이 이를 보고해야 합니까? `fail_extensions_silently`가 비활성화된 경우 스캔 시 누락된 확장자가 보고되고, `fail_extensions_silently`가 활성화된 경우 누락된 확장자가 무시되어 해당 파일에 대해 스캔 보고서에 문제가 보고되지 않습니다. 이 지시문을 비활성화하면 보안이 향상될 수 있지만 거짓 양성이 증가할 수도 있습니다. False = 비활성화; True = 활성화 (Default / 기본 설정).

##### "detect_adware" `[bool]`
- phpMussel이 애드웨어 탐지를 위해 서명을 분석해야 합니까? `false` = 아니오; True = 예 (Default / 기본 설정).

##### "detect_joke_hoax" `[bool]`
- phpMussel이 장난/허위 맬웨어/바이러스 탐지를 위해 서명을 분석해야 합니까? `false` = 아니오; True = 예 (Default / 기본 설정).

##### "detect_pua_pup" `[bool]`
- phpMussel이 PUA/PUP 탐지를 위해 서명을 분석해야 합니까? `false` = 아니오; True = 예 (Default / 기본 설정).

##### "detect_packer_packed" `[bool]`
- phpMussel이 패커와 패킹된 데이터 탐지를 위해 서명을 분석해야 합니까? `false` = 아니오; True = 예 (Default / 기본 설정).

##### "detect_shell" `[bool]`
- phpMussel이 셸 스크립트 탐지를 위해 서명을 분석해야 합니까? `false` = 아니오; True = 예 (Default / 기본 설정).

##### "detect_deface" `[bool]`
- phpMussel이 훼손 및 훼손자를 탐지하기 위해 서명을 분석해야 합니까? `false` = 아니오; True = 예 (Default / 기본 설정).

##### "detect_encryption" `[bool]`
- phpMussel이 암호화된 파일을 탐지하고 차단해야 합니까? `false` = 아니오; True = 예 (Default / 기본 설정).

##### "heuristic_threshold" `[int]`
- 일부 phpMussel 서명은 파일에서 의심스럽고 잠재적으로 악의적인 징후를 식별하기 위한 것으로, 그 자체로 해당 파일을 악성으로 식별하지는 않습니다. 이 임계값은 phpMussel이 해당 파일에 악성으로 플래그를 지정하기 전에 허용되는 최대 가중치를 알려줍니다. 이 맥락에서 가중치의 정의는 식별된 의심스럽고 잠재적으로 악의적인 징후의 총 수입니다. 기본적으로 이 값은 3으로 설정됩니다. 값이 낮으면 일반적으로 거짓 양성 발생률이 높아지고 플래그가 지정되는 악성 파일 수는 늘어나며, 값이 높으면 일반적으로 거짓 양성 발생률이 낮아지고 플래그가 지정되는 악성 파일 수는 줄어듭니다. 일반적으로 이 값과 관련된 문제가 발생하지 않는 한 기본값으로 두는 것이 가장 좋습니다.

#### "files" (카테고리)
스캔 시 파일을 처리하는 방법에 대한 세부 사항.

##### "filesize_limit" `[string]`
- 파일 크기 제한 (단위: KB). 65536 = 64MB (Default / 기본 설정); 0 = 제한 없음 (항상 그레이리스트 처리). 양수 값은 모두 허용됩니다. PHP 설정에서 프로세스의 메모리 양을 제한하거나 업로드 파일 크기를 제한하는 경우 유용할 수 있습니다.

##### "filesize_response" `[bool]`
- 파일 크기 제한을 초과하는 파일을 처리하는 방법. False = 화이트리스트; True = 블랙리스트 (Default / 기본 설정).

##### "filetype_whitelist" `[string]`
- 파일 유형 화이트리스트:

__작동 원리.__ 시스템이 특정 유형의 파일만 업로드하도록 허용하거나 특정 유형의 파일을 명시적으로 거부하는 경우, 해당 파일 유형을 화이트리스트, 블랙리스트 및 그레이리스트에 지정하면 스크립트가 특정 파일 유형을 건너뛸 수 있으므로 스캔 속도가 빨라질 수 있습니다. 형식은 CSV(쉼표로 구분된 값)입니다.

__프로세스의 논리적 순서.__ 파일 유형이 화이트리스트에 있으면 파일을 스캔하지 않고 차단하지 않으며, 블랙리스트나 그레이리스트와 비교하지 않습니다. 파일 유형이 블랙리스트에 있으면 파일을 스캔하지 않지만 차단하며, 그레이리스트와 비교하지 않습니다. 그레이리스트가 비어 있거나, 그레이리스트가 비어 있지 않고 파일 유형이 그레이리스트에 있으면 평소처럼 파일을 스캔하고 스캔 결과에 따라 차단 여부를 결정합니다. 그러나 그레이리스트가 비어 있지 않고 파일 유형이 그레이리스트에 없으면 파일을 블랙리스트로 취급하여 스캔하지 않고 차단합니다.

##### "filetype_blacklist" `[string]`
- 파일 유형 블랙리스트:

__작동 원리.__ 시스템이 특정 유형의 파일만 업로드하도록 허용하거나 특정 유형의 파일을 명시적으로 거부하는 경우, 해당 파일 유형을 화이트리스트, 블랙리스트 및 그레이리스트에 지정하면 스크립트가 특정 파일 유형을 건너뛸 수 있으므로 스캔 속도가 빨라질 수 있습니다. 형식은 CSV(쉼표로 구분된 값)입니다.

__프로세스의 논리적 순서.__ 파일 유형이 화이트리스트에 있으면 파일을 스캔하지 않고 차단하지 않으며, 블랙리스트나 그레이리스트와 비교하지 않습니다. 파일 유형이 블랙리스트에 있으면 파일을 스캔하지 않지만 차단하며, 그레이리스트와 비교하지 않습니다. 그레이리스트가 비어 있거나, 그레이리스트가 비어 있지 않고 파일 유형이 그레이리스트에 있으면 평소처럼 파일을 스캔하고 스캔 결과에 따라 차단 여부를 결정합니다. 그러나 그레이리스트가 비어 있지 않고 파일 유형이 그레이리스트에 없으면 파일을 블랙리스트로 취급하여 스캔하지 않고 차단합니다.

##### "filetype_greylist" `[string]`
- 파일 유형 그레이리스트:

__작동 원리.__ 시스템이 특정 유형의 파일만 업로드하도록 허용하거나 특정 유형의 파일을 명시적으로 거부하는 경우, 해당 파일 유형을 화이트리스트, 블랙리스트 및 그레이리스트에 지정하면 스크립트가 특정 파일 유형을 건너뛸 수 있으므로 스캔 속도가 빨라질 수 있습니다. 형식은 CSV(쉼표로 구분된 값)입니다.

__프로세스의 논리적 순서.__ 파일 유형이 화이트리스트에 있으면 파일을 스캔하지 않고 차단하지 않으며, 블랙리스트나 그레이리스트와 비교하지 않습니다. 파일 유형이 블랙리스트에 있으면 파일을 스캔하지 않지만 차단하며, 그레이리스트와 비교하지 않습니다. 그레이리스트가 비어 있거나, 그레이리스트가 비어 있지 않고 파일 유형이 그레이리스트에 있으면 평소처럼 파일을 스캔하고 스캔 결과에 따라 차단 여부를 결정합니다. 그러나 그레이리스트가 비어 있지 않고 파일 유형이 그레이리스트에 없으면 파일을 블랙리스트로 취급하여 스캔하지 않고 차단합니다.

##### "check_archives" `[bool]`
- 아카이브의 콘텐츠를 검사할지 여부. False = 검사하지 않음; True = 검사 (Default / 기본 설정). 지원 대상: 7Z/7ZIP, AAR, APK, AR/DEB, BZ/BZIP2, CAB, EAR, GZ/GZIP, ISO, JAR, LHA/LZH, LZF, LZMA, PHAR, RAR, TAR, TBZ, TGZ, TXZ, TZST, WAR, XZ, Z, ZIP, ZSTD.

##### "filesize_archives" `[bool]`
- 파일 크기 블랙리스트/화이트리스트 적용을 아카이브의 콘텐츠에도 적용할지 여부? `false` = 아니오 (모두 그레이리스트만 적용); True = 예 (Default / 기본 설정).

##### "filetype_archives" `[bool]`
- 파일 유형 블랙리스트/화이트리스트 적용을 아카이브의 콘텐츠에도 적용할지 여부? `false` = 아니오 (모두 그레이리스트만 적용) (Default / 기본 설정); True = 예.

##### "max_recursion" `[int]`
- 아카이브에 대한 최대 재귀 깊이입니다. 기본 설정 = 3.

##### "block_encrypted_archives" `[bool]`
- 암호화된 아카이브 및 기타 암호화된 컨테이너(비밀번호로 보호된 PDF 문서나 Microsoft Office 문서 등)를 탐지하고 차단하시겠습니까? phpMussel은 암호화된 아카이브나 컨테이너 내부의 콘텐츠를 검사할 수 없기 때문에, 공격자가 phpMussel이나 안티바이러스 스캐너, 기타 유사한 보호 수단을 우회하려는 목적으로 암호화를 악용할 가능성이 있습니다. 이러한 항목을 차단하면 그러한 위험을 줄이는 데 도움이 될 수 있습니다. 차단되지 않은 경우, 해당 스캔은 부분적인 것으로 보고됩니다. False = 아니오; True = 예 (Default / 기본 설정).

##### "max_files_in_archives" `[int]`
- 검사를 중단하기 전에 아카이브에서 검사할 최대 파일 수입니다. 기본 설정 = 0 (최대값 없음).

##### "max_decompressed_entry_size" `[string]`
- phpMussel이 압축 파일(GZ, BZ, XZ, Zstandard, LZMA, Z 및 LZF 등), 아카이브(ZIP, RAR, 7Z, CAB, ISO, LHA, PHAR, AR 등) 내의 파일, 그리고 PDF 문서와 OLE 복합 파일(구형 Microsoft Office 문서 등)의 콘텐츠를 검사할 때, 개별 콘텐츠 항목 하나가 압축 해제되거나 디코딩될 수 있는 최대 크기입니다. TAR 아카이브는 그 내부 콘텐츠가 압축되어 있지 않기 때문에 영향을 받지 않습니다. 이 크기를 초과하는 콘텐츠는 해당 크기에서 잘립니다. Default / 기본 설정 = 32MB. "0" 이하의 값을 설정하면 기본값으로 복원됩니다("제한 없음"을 위한 설정은 의도적으로 마련되어 있지 않은데, 이는 "압축 폭탄" 공격에 phpMussel이 노출될 위험이 있기 때문입니다). 스캔 작업에는 스캔 대상 데이터보다 몇 배 더 많은 메모리가 필요합니다. 따라서 scannable_threshold 지시문과 마찬가지로, 이 설정값은 PHP에 할당된 메모리의 약 5분의 1을 넘지 않아야 합니다(PHP에서 사용 가능한 메모리가 부족할 경우, phpMussel이 스스로 이 제한값을 낮춥니다). 이 값은 전체 크기 제한을 초과해서는 안 됩니다.

##### "max_decompressed_total_size" `[string]`
- phpMussel이 단일 아카이브(ZIP, RAR, 7Z, CAB, ISO, LHA, PHAR 또는 AR 등), PDF 문서나 OLE 복합 파일(예: 구형 Microsoft Office 문서)의 내용을 검사할 때, 해당 파일에서 추출된 모든 콘텐츠가 압축 해제되거나 디코딩된 상태에서 가질 수 있는 최대 합산 크기입니다. 이 크기에 도달하면, 그 이후의 콘텐츠는 추출되지 않습니다. Default / 기본 설정 = 128MB. "0" 이하의 값은 기본값으로 되돌립니다. 이 지시문은 작은 파일이 디코딩될 때 과도한 메모리를 점유하는 것을 막기 위해 존재합니다. 항목 크기 제한과 마찬가지로, PHP에서 사용 가능한 메모리가 부족해지면 이 값도 자동으로 줄어듭니다.

##### "chameleon_from_php" `[bool]`
- PHP 파일도 아니고 인식된 아카이브도 아닌 파일에서 PHP 헤더를 찾습니다. False = 끄기; True = 켜기.

##### "can_contain_php_file_extensions" `[string]`
- 쉼표로 구분된, PHP 코드를 포함할 수 있는 파일 확장자 목록. PHP 카멜레온 공격 탐지가 활성화된 경우 이 목록에 없는 확장자를 가진, PHP 코드를 포함한 파일은 PHP 카멜레온 공격으로 탐지됩니다.

##### "chameleon_from_exe" `[bool]`
- 실행 파일도 아니고 인식된 아카이브도 아닌 파일에서 실행 파일 헤더를, 그리고 헤더가 잘못된 실행 파일을 찾습니다. False = 끄기; True = 켜기.

##### "chameleon_to_archive" `[bool]`
- 아카이브 및 압축 파일에서 잘못된 헤더를 탐지합니다 (7Z/7ZIP, AAR, APK, AR/DEB, BZ/BZIP2, CAB, EAR, GZ/GZIP, JAR, LHA/LZH, LZ4, LZIP, RAR, TBZ, TGZ, TXZ, TZST, WAR, XZ, ZIP, ZSTD가 지원됩니다). False = 끄기; True = 켜기.

##### "chameleon_to_doc" `[bool]`
- 헤더가 잘못된 오피스 문서를 찾습니다 (DOC, DOCM, DOCX, DOT, DOTM, DOTX, ODF, ODG, ODP, ODS, ODT, OTG, OTP, OTS, OTT, POT, POTM, POTX, PPA, PPAM, PPS, PPSM, PPSX, PPT, PPTM, PPTX, SLDM, SLDX, WIZ, XLA, XLAM, XLM, XLS, XLSB, XLSM, XLSX, XLT, XLTM, XLTX, XLW가 지원됩니다). False = 끄기; True = 켜기.

##### "chameleon_to_img" `[bool]`
- 헤더가 잘못된 이미지 파일을 찾습니다 (BMP, DIB, PNG, GIF, JPEG, JPG, XCF, PSD, PDD, WEBP가 지원됩니다). False = 끄기; True = 켜기.

##### "chameleon_to_pdf" `[bool]`
- 헤더가 잘못된 PDF 파일을 찾습니다. False = 끄기; True = 켜기.

##### "archive_file_extensions" `[string]`
- 인식 가능한 아카이브 파일 확장자 (CSV 형식; 문제가 발생할 때만 추가하거나 제거해야 합니다. 불필요하게 제거하면 아카이브 파일에 오진이 발생할 수 있고, 불필요하게 추가하면 추가한 확장자가 공격별 탐지에서 사실상 화이트리스트에 등록됩니다. 주의하여 수정하십시오. 또한 이는 콘텐츠 수준에서 아카이브를 분석할 수 있는지 여부에는 영향을 주지 않습니다). 기본적으로 대부분의 시스템과 CMS에서 가장 흔히 사용되는 형식을 나열하며, 모든 형식을 포함하는 것을 목적으로 하지는 않습니다.

##### "block_control_characters" `[bool]`
- 줄 바꿈을 제외한 제어 문자를 포함하는 파일을 차단할지 여부? 일반 텍스트만 업로드하는 경우 이 옵션을 켜서 시스템에 추가 보호를 제공할 수 있습니다. 그러나 일반 텍스트 이외의 파일도 업로드하는 경우 이 옵션을 켜면 오진이 발생할 수 있습니다. False = 차단하지 않음 (Default / 기본 설정); True = 차단.

##### "corrupted_exe" `[bool]`
- 손상된 파일 및 구문 분석 오류. False = 무시; True = 차단 (Default / 기본 설정). 손상되었을 가능성이 있는 PE(Portable Executable) 파일을 탐지하고 차단할지 여부. PE 파일의 일부가 손상되었거나 올바르게 구문 분석할 수 없는 경우는 항상 그런 것은 아니지만 바이러스 감염의 징후일 수 있습니다. 대부분의 안티바이러스 프로그램이 PE 파일에서 바이러스를 탐지하는 과정은 해당 파일을 특정 방식으로 구문 분석해야 하며, 바이러스 제작자는 이를 알고 바이러스가 탐지되지 않도록 그러한 분석을 피하려고 시도할 수 있습니다.

##### "decode_threshold" `[string]`
- 디코드 명령을 탐지할 원시 데이터의 길이 임계값 (스캐닝 중 눈에 띄는 성능 문제가 있는 경우 필요에 따라 설정). 기본값 = 512KB. 0 또는 null 값은 임계값을 비활성화합니다 (파일 크기에 따른 제한을 제거합니다).

##### "scannable_threshold" `[string]`
- phpMussel이 읽고 스캔할 수 있는 원시 데이터의 길이 임계값 (스캐닝 중 눈에 띄는 성능 문제가 있는 경우 필요에 따라 설정). 기본값 = 32MB. 0 또는 null 값은 임계값을 비활성화합니다. 일반적으로 이 값은 서버나 웹사이트에서 받기를 원하고 예상하는 업로드 파일의 평균 파일 크기보다 작아서는 안 되고, filesize_limit 지시문보다 커서도 안 되며, "php.ini" 설정을 통해 PHP에 할당된 전체 허용 메모리의 약 5분의 1을 초과해서도 안 됩니다. 이 지시문은 phpMussel이 메모리를 너무 많이 사용하지 않도록 하기 위해 존재합니다 (이로 인해 일정 크기 이상의 파일을 성공적으로 스캔하지 못할 수 있습니다).

##### "allow_leading_trailing_dots" `[bool]`
- 파일 이름에 선행 및 후행 점을 허용하시겠습니까? 이것은 때때로 파일을 숨기거나 일부 시스템을 속여 디렉토리 트래버설을 허용하는 데 사용될 수 있습니다. False = 허용하지 않음 (Default / 기본 설정); True = 허용.

##### "block_macros" `[bool]`
- 매크로가 포함된 파일을 차단하려고 합니까? 일부 유형의 문서 및 스프레드시트에는 실행 매크로가 포함될 수 있으므로 잠재적으로 위험한 맬웨어 경로를 제공합니다. False = 차단하지 않음 (Default / 기본 설정); True = 차단.

##### "only_allow_images" `[bool]`
- true로 설정하면 스캐너가 발견한 이미지가 아닌 파일은 스캔하지 않고 즉시 플래그가 지정됩니다. 경우에 따라 스캔을 완료하는 데 필요한 시간을 줄이는 데 도움이 될 수 있습니다. 기본값은 false입니다.

##### "entropy_limit" `[float]`
- 정규화된 데이터를 사용하는 서명의 엔트로피 제한 (기본값은 7.7입니다). 이 맥락에서 엔트로피는 스캔되는 파일 내용의 섀넌 엔트로피로 정의됩니다. 엔트로피 한도와 엔트로피 파일 크기 한도를 모두 초과하는 경우, 오진의 위험을 줄이기 위해 정규화된 데이터를 사용하는 일부 서명은 무시됩니다.

##### "entropy_filesize_limit" `[string]`
- 정규화된 데이터를 사용하는 서명의 엔트로피 파일 크기 제한 (기본값은 256KB입니다). 엔트로피 한도와 엔트로피 파일 크기 한도를 모두 초과하는 경우, 오진의 위험을 줄이기 위해 정규화된 데이터를 사용하는 일부 서명은 무시됩니다.

#### "quarantine" (카테고리)
격리 설정.

##### "quarantine_key" `[string]`
- phpMussel은 원하는 경우 차단된 파일 업로드를 격리할 수 있습니다. 웹사이트나 호스팅 환경을 보호하기만 하면 되고 플래그가 지정된 업로드 파일을 깊이 분석하는 데 관심이 없는 일반 사용자는 이 기능을 비활성화된 상태로 두어야 하지만, 맬웨어 연구 등을 위해 플래그가 지정된 업로드 파일을 더 분석하려는 사용자는 이 기능을 활성화하는 것이 좋습니다. 플래그가 지정된 업로드 파일을 격리하면 거짓 양성이 자주 발생하는 경우 디버깅에 도움이 될 수도 있습니다. 격리 기능을 비활성화하려면 `quarantine_key` 지시문을 비워 두거나, 이미 비어 있지 않은 경우 해당 지시문의 내용을 지우십시오. 격리 기능을 활성화하려면 지시문에 값을 입력하십시오. `quarantine_key`는 격리 기능의 중요한 보안 요소로, 격리 기능이 잠재적 공격자에 의해 악용되는 것과 격리된 데이터가 실행되는 것을 방지하는 역할을 합니다. `quarantine_key`는 비밀번호처럼 취급해야 합니다. 길수록 더 안전하며, 안전하게 보관하십시오. 최상의 효과를 얻으려면 `delete_on_sight`와 함께 사용하십시오.

##### "quarantine_max_filesize" `[string]`
- 격리할 수 있는 최대 파일 크기. 이 값보다 큰 파일은 격리되지 않습니다. 이 지시문은 잠재적 공격자가 비정상적으로 큰 파일로 격리를 가득 채워 호스팅 서비스의 데이터 사용량이 폭증하는 것을 막는 데 중요합니다. 기본값 = 2MB.

##### "quarantine_max_usage" `[string]`
- 격리에 사용할 수 있는 최대 메모리 양. 격리가 사용하는 총 메모리가 이 값에 도달하면, 총 사용 메모리가 더 이상 이 값에 도달하지 않을 때까지 가장 오래된 격리 파일이 삭제됩니다. 이 지시문은 잠재적 공격자가 원치 않는 데이터로 격리를 가득 채워 호스팅 서비스의 데이터 사용량이 폭증하는 것을 막는 데 중요합니다. 기본 설정 = 64MB.

##### "quarantine_max_files" `[int]`
- 격리에 존재할 수 있는 최대 파일 수입니다. 격리 저장소에 새 파일이 추가되었을 때 이 수를 초과하면, 나머지 파일이 더 이상 이 수를 초과하지 않을 때까지 오래된 파일이 삭제됩니다. 기본 설정 = 100.

#### "virustotal" (카테고리)
VirusTotal 통합 설정.

##### "vt_public_api_key" `[string]`
- 선택 사항이지만, phpMussel은 VirusTotal API를 사용하여 파일을 스캔함으로써 바이러스, 트로이 목마, 맬웨어 및 기타 위협에 대한 보호 수준을 크게 높일 수 있습니다. 기본적으로 VirusTotal API를 사용한 파일 스캔은 비활성화되어 있습니다. 활성화하려면 VirusTotal의 API 키가 필요합니다. 이 기능이 제공할 수 있는 이점이 매우 크기 때문에 활성화하는 것을 강력히 권장합니다. 그러나 VirusTotal API를 사용하려면 VirusTotal의 서비스 약관에 동의하고 VirusTotal 문서에 설명된 모든 지침을 준수해야 합니다! 다음 조건을 충족하지 않으면 이 통합 기능을 사용할 수 없습니다: VirusTotal 및 해당 API의 서비스 약관을 읽고 이에 동의해야 합니다. 최소한 VirusTotal Public API 문서의 전문(VirusTotal Public API v2.0 이후부터 Contents 이전까지)을 읽고 이해해야 합니다.

참조:
- [Terms of Service](https://www.virustotal.com/en/about/terms-of-service/)
- [Getting started](https://developers.virustotal.com/reference)

##### "vt_suspicion_level" `[int]`
- 기본적으로 phpMussel은 VirusTotal API를 사용하여 검사할 파일을 "의심스럽다"고 판단하는 파일로 제한합니다. 선택적으로 `vt_suspicion_level` 지시문의 값을 변경하여 이 제한을 조정할 수 있습니다.

```
vt_suspicion_level
├─0 ("휴리스틱 가중치가 있는 파일만 스캔합니다."): 파일에 휴리스틱 가중치가 있는 경우에만 스캔됩니다.
│ 휴리스틱 가중치는 잠재적 감염과 관련된 일반적인
│ 지문을 포착하기 위한 서명에서 발생할 수 있으며,
│ 이러한 지문이 반드시 감염을 보장하지는 않습니다.
│ 이러한 경우 API 조회는 의심할 만하지만 확실한 결론을
│ 제공하지는 않는 결과에 대한 두 번째 의견을 제공할 수
│ 있습니다.
├─1 ("휴리스틱 가중치가 있는 파일, 실행 파일 및 잠재적으로 실행 가능한 데이터를 포함하는 파일을 스캔합니다."): 실행 파일 및 잠재적으로 실행 가능한 데이터를 포함하는
│ 파일의 예로는 Windows PE 파일, Linux ELF 파일, Mach-O 파일, DOCX
│ 파일, ZIP 파일 등이 있습니다.
└─2 (모든 파일을 스캔합니다.)
```

##### "vt_weighting" `[int]`
- phpMussel이 VirusTotal API를 사용한 스캔 결과를 탐지로 적용할지, 탐지 가중치로 적용할지 여부? 이 지시문이 존재하는 이유는, 여러 엔진(VirusTotal처럼)을 사용하여 파일을 스캔하면 탐지율이 높아지고(따라서 탐지되는 악성 파일 수가 늘어나지만) 거짓 양성도 증가할 수 있으므로, 어떤 상황에서는 스캔 결과를 확정적인 결론이 아니라 신뢰 점수로 사용하는 것이 더 나을 수 있기 때문입니다. 값이 0이면 VirusTotal API를 사용한 스캔 결과는 탐지로 적용되며, 따라서 VirusTotal이 사용하는 엔진 중 하나라도 스캔 중인 파일에 악성으로 플래그를 지정하면 phpMussel은 해당 파일을 악성으로 간주합니다. 다른 값을 사용하면 VirusTotal API를 사용한 스캔 결과는 탐지 가중치로 적용되며, 따라서 스캔 중인 파일에 악성으로 플래그를 지정한 VirusTotal 엔진의 수가, 해당 파일을 phpMussel이 악성으로 간주해야 하는지 여부에 대한 신뢰 점수(또는 탐지 가중치) 역할을 합니다(사용되는 값은 악성으로 간주되기 위해 필요한 최소 신뢰 점수 또는 가중치를 나타냅니다). 기본값은 0입니다.

##### "vt_quota_rate" `[int]`
- VirusTotal API 문서에 따르면 "1분당 최대 4회의 모든 종류의 요청으로 제한됩니다. 허니클라이언트, 허니팟 또는 보고서만 검색하는 것이 아니라 VirusTotal에 리소스를 제공하는 기타 자동화를 운영하는 경우에는 더 높은 요청 속도 할당량을 받을 수 있습니다". 기본적으로 phpMussel은 이러한 제한을 엄격히 준수하지만, 속도 할당량이 증가할 가능성이 있으므로, phpMussel이 준수해야 할 한도를 지정할 수 있도록 이 두 지시문이 제공됩니다. 지시를 받지 않는 한 이 값을 높이는 것은 권장되지 않지만, 속도 할당량에 도달하는 문제가 발생한 경우 이 값을 낮추면 그러한 문제를 해결하는 데 도움이 될 수 있습니다. 속도 제한은 지정된 `vt_quota_time`분 시간 범위 내에서의 `vt_quota_rate`회의 모든 종류의 요청으로 결정됩니다.

##### "vt_quota_time" `[int]`
- (위의 설명 참조).

#### "urlscanner" (카테고리)
URL 스캐너 설정.

##### "google_api_key" `[string]`
- 필요한 API 키가 정의되면 Google Safe Browsing API 조회가 활성화됩니다.

참조:
- [Google API Console](https://console.developers.google.com/)

##### "maximum_api_lookups" `[int]`
- 개별 스캔 반복당 수행할 수 있는 최대 API 조회 횟수입니다. API 조회가 추가될 때마다 각 스캔 반복을 완료하는 데 필요한 총 시간이 늘어나므로, 전체 스캔 속도를 높이기 위해 제한을 설정하고 싶을 수 있습니다. 0으로 설정하면 최대 허용 횟수가 적용되지 않습니다. 기본값은 10입니다.

##### "maximum_api_lookups_response" `[bool]`
- 허용된 최대 API 조회 횟수를 초과한 경우의 처리입니다. False = 아무것도 하지 않음 (처리 계속) (Default / 기본 설정); True = 파일에 플래그 지정/차단.

##### "cache_time" `[int]`
- API 조회의 결과를 얼마나 캐시할지 (초 단위)? 기본값은 3600초 (1시간).

#### "legal" (카테고리)
법적 요구 사항 설정.

##### "pseudonymise_ip_addresses" `[bool]`
- 로그 파일을 쓸 때 IP 주소를 가명화하시겠습니까? True = 예 (Default / 기본 설정); False = 아니오.

##### "privacy_policy" `[string]`
- 생성된 페이지의 바닥글에 표시할 관련 개인 정보 처리 방침의 주소입니다. URL을 지정하거나, 사용하지 않으려면 비워 두십시오.

#### "supplementary_cache_options" (카테고리)
보충 캐시 옵션. 참고: 이 값을 변경하면 잠재적으로 로그아웃될 수 있습니다.

##### "prefix" `[string]`
- 여기에 지정된 값은 모든 캐시 항목 키 앞에 추가됩니다. Default (기본값) = "phpMussel_". 동일한 서버에 여러 설치가 있는 경우, 캐시를 서로 분리하여 유지하는 데 유용할 수 있습니다.

##### "enable_apcu" `[bool]`
- 캐싱에 APCu를 사용할지 여부를 지정합니다. Default (기본값) = True.

##### "enable_memcached" `[bool]`
- 캐싱에 Memcached를 사용할지 여부를 지정합니다. Default (기본값) = False.

##### "enable_redis" `[bool]`
- 캐싱에 Redis를 사용할지 여부를 지정합니다. Default (기본값) = False.

##### "enable_pdo" `[bool]`
- 캐싱에 PDO를 사용할지 여부를 지정합니다. Default (기본값) = False.

##### "memcached_host" `[string]`
- Memcached 호스트 값. Default (기본값) = localhost.

##### "memcached_port" `[int]`
- Memcached 포트 값. Default (기본값) = "11211".

##### "redis_host" `[string]`
- Redis 호스트 값. Default (기본값) = localhost.

##### "redis_port" `[int]`
- Redis 포트 값. Default (기본값) = "6379".

##### "redis_timeout" `[float]`
- Redis 시간 초과 값. Default (기본값) = "2.5".

##### "redis_database_number" `[int]`
- Redis 데이터베이스 번호입니다. Default (기본값) = 0. 참고: Redis 클러스터에서는 0 이외의 값을 사용할 수 없습니다.

##### "pdo_dsn" `[string]`
- PDO DSN 값. Default (기본값) = "mysql:dbname=phpmussel;host=localhost;port=3306".

__자주하는 질문.__ *<a href="https://github.com/phpMussel/Docs/blob/master/readme.ko.md#user-content-HOW_TO_USE_PDO" hreflang="ko-KR">"PDO DSN"은 무엇입니까? phpMussel과 함께 PDO를 사용하려면 어떻게 해야 합니까?</a>*

##### "pdo_username" `[string]`
- PDO 사용자 이름.

##### "pdo_password" `[string]`
- PDO 암호.

#### "frontend" (카테고리)
프론트엔드 설정.

##### "frontend_log" `[string]`
- 프론트엔드 로그인 시도를 기록하는 파일. 파일 이름을 지정하거나, 비활성화하려면 비워 두십시오.

유용한 팁: 시간 형식 자리 표시자를 사용하여 로그 파일 이름에 날짜/시간 정보를 붙일 수 있습니다. 사용할 수 있는 시간 형식 자리 표시자는 <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>에 표시되어 있습니다.

##### "max_login_attempts" `[int]`
- 프론트엔드 최대 로그인 시도 횟수. Default / 기본 설정 = 5.

##### "numbers" `[string]`
- 숫자를 어떻게 표시하는 것을 선호합니까? 가장 정확해 보이는 예를 선택하십시오.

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
- 향후 모든 암호와 세션에 사용할 알고리즘을 정의합니다.

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### "theme" `[string]`
- 프론트엔드에 사용할 테마입니다.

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
└─…다른
```

##### "theme_mode" `[string]`
- 프론트엔드에 사용할 테마의 모드입니다.

```
theme_mode
├─normal ("정상")
└─inverted ("반전")
```

##### "magnification" `[float]`
- 글꼴 배율. Default (기본 설정) = 1.

##### "custom_header" `[string]`
- 모든 프론트엔드 페이지의 맨 처음에 HTML로 삽입됩니다. 웹사이트 로고, 개인화된 헤더, 스크립트 등을 모든 페이지에 포함하려는 경우 유용할 수 있습니다.

##### "custom_footer" `[string]`
- 모든 프론트엔드 페이지의 맨 아래에 HTML로 삽입됩니다. 법적 고지, 연락처 링크, 비즈니스 정보 등을 모든 페이지에 포함하려는 경우 유용할 수 있습니다.

#### "web" (카테고리)
업로드 핸들러 설정.

##### "uploads_log" `[string]`
- 차단된 모든 업로드를 기록할 위치. 파일 이름을 지정하거나, 비활성화하려면 비워 두십시오.

유용한 팁: 시간 형식 자리 표시자를 사용하여 로그 파일 이름에 날짜/시간 정보를 붙일 수 있습니다. 사용할 수 있는 시간 형식 자리 표시자는 <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>에 표시되어 있습니다.

##### "forbid_on_block" `[bool]`
- phpMussel이 파일 업로드 차단 메시지와 함께 403 헤더를 보내야 합니까, 아니면 일반적인 200 OK를 사용해야 합니까? False = 아니오 (200); True = 예 (403) (Default / 기본 설정).

##### "unsupported_media_type_header" `[bool]`
- 블랙리스트에 등록된 파일 유형으로 인해 업로드가 차단될 때 phpMussel이 415 헤더를 보내야 합니까? true인 경우 이 설정이 `forbid_on_block`보다 우선합니다. False = 아니오 (Default / 기본 설정); True = 예.

##### "max_uploads" `[int]`
- 업로드를 스캔할 때 phpMussel이 스캔을 중단하고 사용자에게 한 번에 너무 많은 파일을 업로드하고 있다고 알리기 전까지 스캔할 수 있는 최대 파일 수입니다. 공격자가 phpMussel에 부하를 주어 PHP 프로세스가 멈출 정도로 느려지게 만들어 시스템이나 CMS에 DDoS 공격을 시도하는 이론적인 공격으로부터 보호합니다. 권장 값: 10. 하드웨어 속도에 따라 이 숫자를 높이거나 낮출 수 있습니다. 이 숫자는 아카이브의 내용을 계산하거나 포함하지 않는다는 점에 유의하십시오.

##### "ignore_upload_errors" `[bool]`
- 일반적으로 이 지시문은 특정 시스템에서 phpMussel이 올바르게 작동하기 위해 필요한 경우가 아니면 비활성화된 상태로 두어야 합니다. 비활성화된 상태에서 phpMussel이 `$_FILES` array()에 요소가 있는 것을 감지하면, 그 요소가 나타내는 파일의 스캔을 시작하려고 시도하며, 해당 요소가 비어 있으면 phpMussel은 오류 메시지를 반환합니다. 이는 phpMussel의 올바른 동작입니다. 그러나 일부 CMS에서는 `$_FILES`의 빈 요소가 해당 CMS의 정상적인 동작의 결과로 발생하거나, 오류가 없는데도 오류가 보고될 수 있으며, 이 경우 phpMussel의 정상 동작이 해당 CMS의 정상 동작을 방해합니다. 이러한 상황이 발생하는 경우 이 옵션을 활성화하면 phpMussel이 이러한 빈 요소에 대해 스캔을 시작하지 않고, 발견 시 무시하며, 관련 오류 메시지를 반환하지 않도록 지시하여 해당 페이지 요청을 계속 진행할 수 있습니다. False = OFF (비활성화); True = ON (활성화).

##### "theme" `[string]`
- 블록 이벤트에 사용할 테마입니다.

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
└─…다른
```

##### "theme_mode" `[string]`
- 블록 이벤트에 사용할 테마의 모드입니다.

```
theme_mode
├─normal ("정상")
└─inverted ("반전")
```

##### "magnification" `[float]`
- 글꼴 배율. Default (기본 설정) = 1.

##### "custom_header" `[string]`
- 모든 "업로드 거부" 페이지의 맨 처음에 HTML로 삽입됩니다. 웹사이트 로고, 개인화된 헤더, 스크립트 등을 모든 페이지에 포함하려는 경우 유용할 수 있습니다.

##### "custom_footer" `[string]`
- 모든 "업로드 거부" 페이지의 맨 아래에 HTML로 삽입됩니다. 법적 고지, 연락처 링크, 비즈니스 정보 등을 모든 페이지에 포함하려는 경우 유용할 수 있습니다.

#### "phpmailer" (카테고리)
PHPMailer 설정 (2단계 인증 및 이메일 알림에 사용됩니다).

##### "event_log" `[string]`
- PHPMailer와 관련된 모든 이벤트를 기록하는 파일입니다. 파일 이름을 지정하거나, 비활성화하려면 비워 두십시오.

유용한 팁: 시간 형식 자리 표시자를 사용하여 로그 파일 이름에 날짜/시간 정보를 붙일 수 있습니다. 사용할 수 있는 시간 형식 자리 표시자는 <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>에 표시되어 있습니다.

##### "enable_two_factor" `[bool]`
- 이 지시문은 프론트엔드 계정에 2FA를 사용할지 여부를 결정합니다.

##### "enable_notifications" `[string]`
- 업로드가 차단될 때 이메일로 알림을 받으려면, 여기에서 수신자 이메일 주소를 지정하십시오.

##### "skip_auth_process" `[bool]`
- 이 지시문을 `true`로 설정하면 PHPMailer가 SMTP를 통해 이메일을 보낼 때 일반적으로 수행되는 인증 프로세스를 건너뛰도록 지시합니다. 이 프로세스를 건너뛰면 아웃바운드 이메일이 MITM 공격에 노출될 수 있으므로 피해야 하지만, 이 프로세스 때문에 PHPMailer가 SMTP 서버에 연결할 수 없는 경우에는 필요할 수 있습니다.

##### "host" `[string]`
- 아웃바운드 이메일에 사용할 SMTP 호스트입니다.

##### "port" `[int]`
- 아웃바운드 이메일에 사용할 포트 번호입니다. Default (기본 설정) = 587.

##### "smtp_secure" `[string]`
- SMTP를 통해 이메일을 보낼 때 사용할 프로토콜 (TLS 또는 SSL).

```
smtp_secure
├─default ("-")
├─tls ("TLS")
└─ssl ("SSL")
```

##### "smtp_auth" `[bool]`
- 이 지시문은 SMTP 세션을 인증할지 여부를 결정합니다 (보통 변경할 필요가 없습니다).

##### "username" `[string]`
- SMTP를 통해 이메일을 보낼 때 사용할 사용자 이름입니다.

##### "password" `[string]`
- SMTP를 통해 이메일을 보낼 때 사용할 비밀번호입니다.

##### "set_from_address" `[string]`
- SMTP를 통해 이메일을 보낼 때 사용할 발신자 주소입니다.

##### "set_from_name" `[string]`
- SMTP를 통해 이메일을 보낼 때 사용할 발신자 이름입니다.

##### "add_reply_to_address" `[string]`
- SMTP를 통해 이메일을 보낼 때 사용할 회신 주소입니다.

##### "add_reply_to_name" `[string]`
- SMTP를 통해 이메일을 보낼 때 사용할 회신 이름입니다.

---


### 6. <a name="SECTION6"></a>서명 형식

phpMussel 서명 파일의 첫 번째 9바이트 `[x0-x8]`는 `phpMussel`이며, "매직 넘버"(magic number) 역할을 하여 해당 파일이 서명 파일임을 식별합니다(phpMussel이 서명 파일이 아닌 파일을 실수로 사용하지 않도록 하는 데 도움이 됩니다). 다음 바이트 `[x9]`는 서명 파일의 유형을 식별합니다. 서명 파일을 올바르게 해석하려면 이 값을 알아야 합니다. 다음 유형의 서명 파일이 인식됩니다:

유형 | 바이트 | 설명
---|---|---
`General_Command_Detections` | `0?` | CSV(쉼표로 구분된 값) 서명 파일용입니다. 값(서명)은 파일에서 찾을 16진수로 인코딩된 문자열입니다. 여기서 서명에는 이름이나 기타 세부 정보가 없습니다(탐지할 문자열만 있음).
`Filename` | `1?` | 파일 이름 서명용입니다.
`Hash` | `2?` | 해시 서명용입니다.
`Standard` | `3?` | 파일 내용을 직접 다루는 서명 파일용입니다.
`Standard_RegEx` | `4?` | 파일 내용을 직접 다루는 서명 파일용입니다. 서명에 정규 표현식을 포함할 수 있습니다.
`Normalised` | `5?` | ANSI 정규화된 파일 내용을 다루는 서명 파일용입니다.
`Normalised_RegEx` | `6?` | ANSI 정규화된 파일 내용을 다루는 서명 파일용입니다. 서명에 정규 표현식을 포함할 수 있습니다.
`HTML` | `7?` | HTML 정규화된 파일 내용을 다루는 서명 파일용입니다.
`HTML_RegEx` | `8?` | HTML 정규화된 파일 내용을 다루는 서명 파일용입니다. 서명에 정규 표현식을 포함할 수 있습니다.
`PE_Extended` | `9?` | PE 메타데이터(PE 섹션 메타데이터 제외)를 다루는 서명 파일용입니다.
`PE_Sectional` | `A?` | PE 섹션 메타데이터를 다루는 서명 파일용입니다.
`Complex_Extended` | `B?` | phpMussel에 의해 생성된 확장 메타데이터를 기반으로 다양한 규칙을 다루는 서명 파일용입니다.
`URL_Scanner` | `C?` | URL을 다루는 서명 파일용입니다.

그다음 바이트 `[x10]`은 개행 `[0A]`이며, phpMussel 서명 파일 헤더를 끝냅니다.

이후 각 비어 있지 않은 행은 서명 또는 규칙입니다. 각 서명 또는 규칙은 한 줄을 차지합니다. 지원되는 서명 형식은 다음과 같습니다.

#### *파일 이름 서명*
모든 파일 이름 서명은 다음 형식을 따릅니다:

`NAME:FNRX`

NAME은 그 서명을 가리키는 이름이고, FNRX는 파일 이름(인코딩되지 않음)과 일치시킬 정규식 패턴입니다.

#### *해시 서명*
모든 해시 서명은 다음 형식을 따릅니다:

`HASH:FILESIZE:NAME`

HASH는 전체 파일의 해시(보통 MD5, SHA1 또는 SHA256)이고, FILESIZE는 해당 파일의 전체 크기이며, NAME은 그 서명을 가리키는 이름입니다.

#### *PE 섹션 서명*
모든 PE 섹션 서명은 다음 형식을 따릅니다:

`SIZE:HASH:NAME`

HASH는 PE 파일 섹션의 MD5 해시이고, SIZE는 해당 섹션의 전체 크기이며, NAME은 그 서명을 가리키는 이름입니다.

#### *PE 확장 서명*
모든 PE 확장 서명은 다음 형식을 따릅니다:

`$VAR:HASH:SIZE:NAME`

$VAR는 일치시킬 PE 변수의 이름이고, HASH는 해당 변수의 MD5 해시이며, SIZE는 해당 변수의 전체 크기이고, NAME은 그 서명을 가리키는 이름입니다.

#### *복합 확장 서명*
복합 확장 서명은 phpMussel에서 가능한 다른 유형의 서명과 다소 다릅니다. 일치 대상은 서명 자체에서 지정하며, 여러 기준과 일치할 수 있습니다. 일치 기준은 ";"로 구분하고, 각 기준의 일치 유형과 일치 데이터는 ":"로 구분하므로, 이러한 서명의 형식은 보통 다음과 같습니다:

`$variable1:SOMEDATA;$variable2:SOMEDATA;SignatureName`

사용 가능한 "타입"은 해당 서명들이 처리되는 시점에 스캐너에 노출되는 변수들을 기반으로 합니다.

#### *기타*
다른 모든 서명은 다음 형식을 따릅니다:

`NAME:HEX:FROM:TO`

`NAME`은 그 서명을 가리키는 이름이고, `HEX`는 주어진 서명이 일치시키려는 파일의 16진수로 인코딩된 세그먼트입니다. `FROM`과 `TO`는 선택적 매개변수로, 원본 데이터의 어느 위치에서 어느 위치까지 확인할지 나타냅니다. 생략하거나 `*`를 지정하면 제한이 적용되지 않으며, 서명은 모든 원본 데이터에 대해 확인됩니다. 정규 표현식을 포함하지 않는 서명의 경우 `>`를 구분자로 사용하여 `HEX` 값을 여러 부분으로 나눌 수 있습니다. 이 경우 각 부분은 같은 순서대로 차례차례 발견되어야 합니다.

오프셋은 서명 파일이 작업하는 데이터의 바이트 단위로 계산됩니다(위의 유형에 따라 파일 내용, ANSI 정규화된 파일 내용, 또는 HTML 정규화된 파일 내용). FROM과 TO에는 다음 값이 허용됩니다:

값 | 유효 대상 | 설명
---|---|---
`*` | FROM, TO | 제한 없음.
`N`(정수) | FROM | 처음 N바이트를 건너뜁니다.
`N`(정수) | TO | FROM이 시작 위치를 정하는 곳부터 N바이트만 확인합니다(따라서 TO는 FROM 이후에 확인할 바이트 수이며, 데이터 시작부터 계산한 위치가 아닙니다).
`A` | FROM | 서명이 데이터의 맨 처음에 일치해야 합니다.
`Z` | TO | 서명이 데이터의 맨 끝에 일치해야 합니다(`A`와 `Z`는 결합할 수 있습니다).
`SEn` | FROM | 파일의 섹션 번호 n(0부터 계산)만 확인하고 TO는 무시합니다.
`Sn` | FROM | 섹션 번호 n(0부터 계산)의 시작부터 시작합니다.
`Sn+N` | FROM | 섹션 번호 n의 시작에서 N바이트 뒤부터 시작합니다.
`SL` | FROM | 마지막 섹션의 시작부터 시작합니다.
`SL+N` | FROM | 마지막 섹션의 시작에서 N바이트 뒤부터 시작합니다.

참고:

- 섹션은 Portable Executable (PE) 파일에만 존재합니다. 파일에 서명이 참조하는 섹션이 없으면, 서명은 모든 데이터에 대해 확인됩니다.
- `+N` 값 뒤에 숫자가 아닌 것이 오면(예: `SL+0,4000`, 다른 스캐너는 두 번째 숫자를 "최대 이동"으로 사용함), 첫 번째 숫자만 사용되고 나머지는 무시됩니다(서명은 그 시작 위치부터 확인되며 최대 이동은 없습니다).
- 섹션 값은 디스크에 있는 파일을 나타내므로, 주로 파일 내용을 직접 다루는 서명 파일에서 의미가 있습니다.
- 숫자로 읽을 수 없는 다른 것은 모두 0으로 처리됩니다.
- 정규 표현식을 포함하는 서명의 경우, `A`와 `Z`는 데이터 시작(`\A`)과 데이터 끝(`$`) 앵커로 적용됩니다.

#### *정규 표현식*
PHP에서 이해하고 올바르게 처리하는 모든 형태의 정규 표현식은 phpMussel과 그 서명에서도 올바르게 이해되고 처리되어야 합니다. 그러나 정규 표현식 기반의 새 서명을 작성할 때는 각별히 주의하십시오. 무엇을 하는지 완전히 확신하지 못하면 예상치 못한 결과가 나올 수 있습니다. 정규 표현식이 구문 분석되는 맥락을 잘 모르겠다면 phpMussel 소스 코드를 참조하십시오. 또한 모든 패턴(파일 이름, 아카이브 메타데이터, MD5 패턴 제외)은 (패턴 구문 자체를 제외하고) 16진수로 인코딩되어야 한다는 점을 기억하십시오!

패턴은 16진수로 인코딩되므로, "임의의 바이트"의 긴 연속은 임의의 문자 쌍으로 작성됩니다(예: "최소 11060바이트"는 `(?:..){11060,}`). PCRE(PHP가 사용하는 정규 표현식 엔진)는 그룹의 각 반복을 따로 컴파일하고 패턴의 컴파일된 크기를 제한하므로, 그룹을 수천 번 반복하는 패턴은 컴파일에 실패할 수 있습니다("regular expression is too large"). 컴파일할 수 없는 서명은 어떤 것과도 일치할 수 없으며, PHP는 그 사실을 알려주지 않습니다.

이를 피하기 위해 phpMussel은 파일 내용, 정규화된 데이터, HTML 정규화된 데이터의 정규 표현식 서명을 로드할 때 이러한 반복을 자동으로 다시 씁니다. `(?:..){N}`, `(?:..){N,}`, 또는 `(?:..){N,M}`으로 정확히 쓰인 반복은 훨씬 작은 크기로 컴파일되는 동등한 형태로 다시 씁니다(예: `(?:..){11060,}`은 `.{22120}(?:..)*`로, `(?:..){400,500}`은 `.{800}(?:..){0,100}`으로). 이는 N이 256 이상일 때마다 적용됩니다. 몇 가지 제한이 있습니다:

- 정확히 `(?:..)`의 반복만 다시 쓰며, 2N이 65535를 넘지 않을 때만 다시 씁니다(그렇지 않으면 패턴은 그대로 남고 컴파일에 실패할 수 있습니다).
- 반복의 필수 부분(N)만 작게 만듭니다. 범위의 선택 부분(M에서 N을 뺀 것)은 작게 만들지 않으므로, 수천 개의 선택 바이트를 허용하는 범위는 여전히 컴파일에 실패할 수 있습니다.
- 파일 이름 서명과 다른 정규 표현식은 다시 쓰지 않습니다.
- 새 서명을 작성할 때는 N바이트의 연속을 일치시키려면 `.{2N}`(`(?:..){N}` 대신)을, 임의 길이의 연속에는 `(?:..)*`을 사용하십시오.
- 이 동작은 PHP 7.3 이상에서만 테스트되었습니다(PHP 7.2는 더 오래된 버전의 PCRE를 사용합니다).

---


### 7. <a name="SECTION7"></a>알려진 호환성 문제

#### 안티바이러스 소프트웨어와의 호환성

phpMussel과 일부 안티바이러스 공급 업체 간의 호환성 문제는 과거에 가끔 발생하는 것으로 알려져 있습니다. 시간이 날 때마다 phpMussel 코드베이스의 최신 버전을 VirusTotal에서 확인하고, 그곳에서 문제가 발견되면 여기에 기록해 두겠습니다.

가장 최근에 확인했을 때(2026년 12월 26일) 아무런 문제도 보고되지 않았습니다.

저는 서명 파일, 설명서 또는 기타 주변 콘텐츠를 확인하지 않습니다. 서명 파일은 다른 안티바이러스 솔루션이 이를 탐지할 때 항상 일부 오탐지를 유발합니다. 따라서 다른 안티바이러스 솔루션이 이미 있는 머신에 phpMussel을 설치할 계획이라면 phpMussel 서명 파일을 허용 목록에 추가할 것을 강력히 권장합니다.

*참조: [호환성 차트](https://maikuolan.github.io/Compatibility-Charts/).*

---


### 8. <a name="SECTION8"></a>자주 묻는 질문 (FAQ)

- [서명은 얼마나 자주 업데이트됩니까?](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [phpMussel을 사용하는 데 문제가 발생했지만 무엇을 해야 할지 모르겠습니다! 도와주십시오!](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [7.2.0보다 오래된 PHP 버전에서 phpMussel v3을 사용하고 싶습니다; 도와주실 수 있습니까?](#user-content-MINIMUM_PHP_VERSION_V3)
- [단일 phpMussel 설치를 사용하여 여러 도메인을 보호할 수 있습니까?](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [이 스크립트를 직접 설치해 제 웹 사이트에서 작동하게 만들고 싶지 않습니다; 비용을 지불하면 대신 해 주실 수 있습니까?](#user-content-PAY_YOU_TO_DO_IT)
- [귀하 또는 이 프로젝트의 모든 개발자는 고용 가능합니까?](#user-content-HIRE_FOR_PRIVATE_WORK)
- [전문가의 변경 및 사용자 맞춤형 등이 필요합니다; 도와주실 수 있습니까?](#user-content-SPECIALIST_MODIFICATIONS)
- [저는 개발자, 웹 사이트 디자이너, 또는 프로그래머입니다. 이 프로젝트 관련 작업을 할 수 있습니까?](#user-content-ACCEPT_OR_OFFER_WORK)
- [프로젝트에 기여하고 싶습니다; 이렇게 할 수 있습니까?](#user-content-WANT_TO_CONTRIBUTE)
- [파일을 검사할 때 파일에 대한 특정 세부 정보에 액세스하는 방법은 무엇입니까?](#user-content-SCAN_DEBUGGING)
- [블랙리스트 – 화이트리스트 – 그레이리스트 – 그들은 무엇이며 어떻게 사용합니까?](#user-content-BLACK_WHITE_GREY)
- ["PDO DSN"은 무엇입니까? phpMussel과 함께 PDO를 사용하려면 어떻게 해야 합니까?](#user-content-HOW_TO_USE_PDO)
- [내 업로드 기능이 비동기입니다 (예를 들어, ajax, ajaj, json 등을 사용합니다). 업로드가 차단되면 특별한 메시지나 경고가 표시되지 않습니다. 어떻게 된 것입니까?](#user-content-AJAX_AJAJ_JSON)
- [phpMussel이 EICAR를 감지할 수 있습니까?](#user-content-DETECT_EICAR)
- [phpMussel은 아카이브와 압축 파일을 스캔할 때 어떻게 자신을 보호합니까?](#user-content-ARCHIVE_SAFEGUARDS)
- [phpMussel은 PDF 문서와 Microsoft Office 문서 안에서 무엇을 스캔합니까?](#user-content-PDF_OLE_SCANNING)

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>서명은 얼마나 자주 업데이트됩니까?

업데이트 빈도는 서명 파일에 따라 다릅니다. phpMussel 서명 파일의 모든 메인테이너가 자주 업데이트를 시도하지만, 모든 메인테이너에게는 프로젝트 외에도 다양한 일과 생활이 있고 아무도 이에 대한 재정적 보상을 받지 않으므로, 정확한 업데이트 일정은 보장되지 않습니다. 일반적으로 업데이트할 시간이 충분하면 서명이 업데이트됩니다. 도움을 제공해 주실 수 있다면 언제나 감사하게 생각합니다.

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>phpMussel을 사용하는 데 문제가 발생했지만 무엇을 해야 할지 모르겠습니다! 도와주십시오!

- 최신 소프트웨어 버전을 사용하고 있습니까? 최신 서명 파일 버전을 사용하고 있습니까? 둘 중 하나라도 그렇지 않다면 먼저 모두 업데이트해 보고, 문제가 계속되는지 확인하십시오. 계속되면 계속 읽어보십시오.
- 문서를 모두 확인했습니까? 그렇지 않다면 확인하십시오. 문서를 사용하여 문제를 해결할 수 없다면 계속 읽어보십시오.
- **[이슈 페이지를](https://github.com/phpMussel/phpMussel/issues)** 확인했습니까? 문제가 이전에 언급되었는지 확인하십시오. 언급되었다면 제안, 아이디어 및/또는 해결책이 제공되었는지 확인하고, 필요한 경우 이를 따라 문제를 해결해 보십시오.
- 문제가 해결되지 않으면 이슈 페이지에서 새 이슈를 작성해 주시기 바랍니다.

#### <a name="MINIMUM_PHP_VERSION_V3"></a>7.2.0보다 오래된 PHP 버전에서 phpMussel v3을 사용하고 싶습니다; 도와주실 수 있습니까?

아니오. PHP≥7.2는 phpMussel v3의 최소 요구 사항입니다.

*참조: [호환성 차트](https://maikuolan.github.io/Compatibility-Charts/).*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>단일 phpMussel 설치를 사용하여 여러 도메인을 보호할 수 있습니까?

예.

#### <a name="PAY_YOU_TO_DO_IT"></a>이 스크립트를 직접 설치해 제 웹 사이트에서 작동하게 만들고 싶지 않습니다; 비용을 지불하면 대신 해 주실 수 있습니까?

아마도 그렇습니다. 이는 사례별로 검토하고 있습니다. 필요한 것과 제공할 수 있는 것을 알려 주시면 도와드릴 수 있는지 알려 드리겠습니다.

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>귀하 또는 이 프로젝트의 모든 개발자는 고용 가능합니까?

*위를 참조하십시오.*

#### <a name="SPECIALIST_MODIFICATIONS"></a>전문가의 변경 및 사용자 맞춤형 등이 필요합니다; 도와주실 수 있습니까?

*위를 참조하십시오.*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>저는 개발자, 웹 사이트 디자이너, 또는 프로그래머입니다. 이 프로젝트 관련 작업을 할 수 있습니까?

예. 저희 라이선스는 이를 금지하지 않습니다.

#### <a name="WANT_TO_CONTRIBUTE"></a>프로젝트에 기여하고 싶습니다; 이렇게 할 수 있습니까?

예. 프로젝트에 기여를 환영합니다. 자세한 내용은 "CONTRIBUTING.md"를 참조하십시오.

#### <a name="SCAN_DEBUGGING"></a>파일을 검사할 때 파일에 대한 특정 세부 정보에 액세스하는 방법은 무엇입니까?

phpMussel이 파일을 스캔하도록 지시하기 전에 이 목적에 사용할 배열을 할당하면, 파일을 스캔할 때 파일에 대한 특정 세부 정보에 액세스할 수 있습니다.

다음 예제에서는 이 목적을 위해 `$Foo`가 할당되어 있습니다. `/파일/경로/...`를 스캔한 후 `/파일/경로/...`에 포함된 파일에 대한 자세한 정보는 `$Foo`에 저장됩니다.

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);

$Scanner->setScanDebugArray($Foo);

$Results = $Scanner->scan('/파일/경로/...');

var_dump($Foo);
```

배열은 다차원입니다. 요소는 검사되는 각 파일을 나타냅니다. 하위 요소는 이러한 파일의 내용을 나타냅니다. 하위 요소는 다음과 같습니다.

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

*† - 캐시된 결과는 제공되지 않습니다(새로운 스캔 결과만 제공됩니다).*

*‡ - PE 파일을 스캔하는 경우에만 제공됩니다.*

필요한 경우, 이 배열은 다음을 사용하여 삭제합니다.

```PHP
$Scanner->destroyScanDebugArray($Foo);
```

#### <a name="BLACK_WHITE_GREY"></a>블랙리스트 – 화이트리스트 – 그레이리스트 – 그들은 무엇이며 어떻게 사용합니까?

용어는 문맥에 따라 다른 의미를 전달합니다. phpMussel에서는 이 용어들이 사용되는 세 가지 상황이 있습니다: 파일 크기 응답, 파일 형식 응답, 서명 그레이리스트.

최소한의 처리 비용으로 원하는 결과를 얻으려면, phpMussel이 파일을 실제로 스캔하기 전에 파일의 크기, 이름, 확장자 등 몇 가지 간단한 항목을 확인할 수 있습니다. 예를 들어, 파일이 너무 크거나 확장자가 웹 사이트에 허용하지 않으려는 파일 유형을 나타내는 경우, 파일을 스캔할 필요 없이 즉시 플래그를 지정할 수 있습니다.

파일 크기 응답은 파일이 지정된 제한을 초과할 때 phpMussel이 응답하는 방식입니다. 실제 목록이 사용되지는 않지만, 파일은 크기에 따라 사실상 블랙리스트, 화이트리스트 또는 그레이리스트에 있는 것으로 간주될 수 있습니다. 제한과 원하는 응답을 각각 지정하는 두 개의 별도 선택적 구성 지시문이 있습니다.

파일 형식 응답은 phpMussel이 파일 확장자에 응답하는 방식입니다. 어떤 확장자를 블랙리스트, 화이트리스트 또는 그레이리스트에 둘지 명시적으로 지정하는 세 개의 별도 선택적 구성 지시문이 있습니다. 확장자가 지정된 확장자 중 하나와 일치하면, 파일은 해당 목록에 사실상 등재된 것으로 간주될 수 있습니다.

이 두 맥락에서 화이트리스트에 있다는 것은 스캔하거나 플래그를 지정하지 않아야 함을 의미합니다. 블랙리스트에 있다는 것은 플래그를 지정해야 함을 의미합니다(따라서 스캔할 필요가 없습니다). 그레이리스트에 있다는 것은 플래그를 지정할지 결정하기 위해 추가 분석이 필요함을 의미합니다(즉, 스캔해야 합니다).

서명 그레이리스트는 기본적으로 무시해야 하는 서명 목록입니다(이 내용은 위 문서에서 간단히 설명했습니다). 서명 그레이리스트에 있는 서명이 트리거되면, phpMussel은 계속해서 다른 서명을 처리하며 해당 그레이리스트 서명에 대해 특별한 조치를 취하지 않습니다. 트리거된 서명에 대해 암묵적으로 취하는 동작이 이미 phpMussel의 정상적인 동작이므로 서명 블랙리스트는 없으며, phpMussel이 일반적으로 작동하는 방식과 이미 제공하는 기능을 고려할 때 암묵적인 동작이 의미가 없으므로 서명 화이트리스트도 없습니다.

서명 파일 전체를 비활성화하거나 제거하지 않고 특정 서명으로 인한 문제를 해결해야 하는 경우 서명 그레이리스트가 유용합니다.

#### <a name="HOW_TO_USE_PDO"></a>"PDO DSN"은 무엇입니까? phpMussel과 함께 PDO를 사용하려면 어떻게 해야 합니까?

"PDO"는 "[PHP Data Objects](https://www.php.net/manual/en/intro.pdo.php)"의 약어입니다(PHP 데이터 객체). PDO는 PHP가 다양한 PHP 응용 프로그램에서 일반적으로 사용되는 일부 데이터베이스 시스템에 연결할 수 있도록 인터페이스를 제공합니다.

"DSN"은 "[data source name](https://en.wikipedia.org/wiki/Data_source_name)"의 약어입니다 (데이터 소스 이름). "PDO DSN"은 PDO가 데이터베이스에 연결하는 방법을 설명합니다.

phpMussel은 캐싱 목적으로 PDO를 활용할 수 있는 옵션을 제공합니다. 이 기능이 제대로 작동하려면, phpMussel을 적절히 구성하고(PDO를 사용하도록 설정), 사용할 phpMussel용 데이터베이스를 새로 만들고(아직 phpMussel용 데이터베이스가 없다면), 아래 설명된 구조에 따라 데이터베이스에 새 테이블을 만드십시오.

데이터베이스 연결에 성공했지만 필요한 테이블이 존재하지 않으면, phpMussel이 자동으로 테이블을 만들려고 시도합니다. 그러나 이 동작은 광범위하게 테스트되지 않았으며 성공을 보장할 수 없습니다.

물론 이는 phpMussel이 PDO를 사용하도록 하려는 경우에만 적용됩니다. 플랫 파일 캐싱(기본값) 또는 제공된 다른 캐싱 옵션 중 원하는 방식으로 충분하다면 데이터베이스, 테이블 등을 설정할 필요가 없습니다.

아래 설명된 구조는 "phpmussel"을 데이터베이스 이름으로 사용하지만, DSN 구성에 같은 이름이 그대로 사용되는 한 데이터베이스에 원하는 이름을 사용할 수 있습니다.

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

phpMussel의 `pdo_dsn` 구성 지시문은 아래와 같이 설정해야 합니다.

```
사용되는 데이터베이스 드라이버에 따라...
├─4d (경고 : 실험적, 테스트 되지 않은, 권장하지 않음!)
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └데이터베이스를 찾기 위해 연결할 호스트입니다.
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └사용할 데이터베이스의 이름입니다.
│                │              │
│                │              └호스트에 연결할 포트 번호입니다.
│                │
│                └데이터베이스를 찾기 위해 연결할 호스트입니다.
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └사용할 데이터베이스의 이름입니다.
│    │          │
│    │          └데이터베이스를 찾기 위해 연결할 호스트입니다.
│    │
│    └가능한 값 : "mssql", "sybase", "dblib".
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├로컬 데이터베이스 파일의 경로일 수 있습니다.
│                    │
│                    ├호스트 및 포트 번호와 연결할 수 있습니다.
│                    │
│                    └이것을 사용하려면 Firebird 설명서를 참조하십시오.
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └연결할 카탈로그 된 데이터베이스입니다.
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └연결할 카탈로그 된 데이터베이스입니다.
├─mysql (가장 추천!)
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └호스트에 연결할 포트 번호입니다.
│                 │            │
│                 │            └데이터베이스를 찾기 위해 연결할 호스트입니다.
│                 │
│                 └사용할 데이터베이스의 이름입니다.
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├카탈로그 된 특정 데이터베이스를 참조 할 수 있습니다.
│               │
│               ├호스트 및 포트 번호와 연결할 수 있습니다.
│               │
│               └이것을 사용하려면 Oracle 설명서를 참조하십시오.
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├카탈로그 된 특정 데이터베이스를 참조 할 수 있습니다.
│         │
│         ├호스트 및 포트 번호와 연결할 수 있습니다.
│         │
│         └이것을 사용하려면 ODBC/DB2 설명서를 참조하십시오.
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └사용할 데이터베이스의 이름입니다.
│               │              │
│               │              └호스트에 연결할 포트 번호입니다.
│               │
│               └데이터베이스를 찾기 위해 연결할 호스트입니다.
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └사용할 로컬 데이터베이스 파일의 경로입니다.
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └사용할 데이터베이스의 이름입니다.
                   │         │
                   │         └호스트에 연결할 포트 번호입니다.
                   │
                   └데이터베이스를 찾기 위해 연결할 호스트입니다.
```

DSN의 특정 부분에 무엇을 사용해야 할지 확실하지 않으면, 아무것도 변경하지 않고 그대로 작동하는지 먼저 확인하십시오.

`pdo_username` 및 `pdo_password`는 데이터베이스에 대해 선택한 사용자 이름 및 비밀번호와 같아야 합니다.

#### <a name="AJAX_AJAJ_JSON"></a>내 업로드 기능이 비동기입니다 (예를 들어, ajax, ajaj, json 등을 사용합니다). 업로드가 차단되면 특별한 메시지나 경고가 표시되지 않습니다. 어떻게 된 것입니까?

이것은 정상입니다. phpMussel의 표준 "업로드 거부" 페이지는 HTML로 제공됩니다. 일반적인 동기 요청에는 충분하지만, 업로드 기능이 다른 것을 기대하는 경우에는 충분하지 않을 수 있습니다. 업로드 기능이 비동기식이거나 업로드 상태가 비동기식으로 제공될 것으로 예상되는 경우, phpMussel이 업로드 기능의 요구를 충족하도록 시도할 수 있는 몇 가지 방법이 있습니다.

1. HTML 이외의 것을 제공하기 위해 사용자 지정 출력 템플릿 작성.
2. 표준 "업로드 거부" 페이지를 완전히 무시하고 업로드가 차단될 때 업로드 핸들러가 다른 작업을 수행하도록 사용자 지정 플러그인 작성(이 목적을 위해 업로더 핸들러가 제공하는 플러그인 훅이 있습니다).
3. 업로드 핸들러를 완전히 비활성화하고 대신 업로드 기능 내에서 phpMussel API를 호출하십시오.

#### <a name="DETECT_EICAR"></a>phpMussel이 EICAR를 감지할 수 있습니까?

예. EICAR 탐지용 서명은 "phpMussel 표준 정규식 서명 파일"(`phpmussel_regex.db`)에 포함되어 있습니다. 서명 파일이 설치 및 활성화되어 있는 한, phpMussel은 EICAR를 탐지할 수 있어야 합니다. ClamAV 데이터베이스에는 특히 EICAR 탐지용 서명이 다수 포함되어 있으므로 ClamAV는 EICAR를 쉽게 탐지할 수 있지만, phpMussel은 ClamAV가 제공하는 전체 서명 중 일부만 사용하므로 phpMussel만으로 EICAR를 탐지하기에는 충분하지 않을 수 있습니다. EICAR 탐지 기능은 정확한 구성에 따라 달라질 수 있습니다.

#### <a name="ARCHIVE_SAFEGUARDS"></a>phpMussel은 아카이브와 압축 파일을 스캔할 때 어떻게 자신을 보호합니까?

아카이브와 압축 파일은 악성 내용을 숨기는 데 사용될 수 있으며, 스캐너 자체를 공격하는 데에도 사용될 수 있습니다(예: 아주 작은 파일이 엄청난 양의 데이터로 확장되는 경우, 아카이브가 말도 안 되게 깊이 아카이브 안에 중첩된 경우, 또는 아카이브가 자신의 복사본을 포함하는 경우). phpMussel은 이에 대해 여러 보호 조치를 적용합니다:

- **재귀 깊이:** 아카이브 안의 아카이브는 `max_recursion`으로 지정된 깊이(기본값은 3)까지만 스캔됩니다. 더 깊이 중첩된 것은 "Recursion depth limit exceeded"로 감지됩니다.
- **퀸(Quine):** 아카이브의 맥락에서 "quine"은 자신(또는 자신을 포함하는 아카이브)의 정확한 복사본을 포함하는 아카이브 또는 압축 파일입니다. 이 때문에 아카이브를 재귀적으로 푸는 스캐너는 자원이 바닥날 때까지 계속 실행됩니다. 이러한 것은 "Quine"으로 감지되며 더 이상 풀리지 않습니다.
- **크기 제한:** `max_decompressed_entry_size` 및 `max_decompressed_total_size` 지시문은 압축이 풀린 내용이 얼마나 커질 수 있는지를 제한합니다. 제한을 넘는 내용은 잘리며(제한 안의 내용은 계속 스캔됨), 스캔은 부분으로 표시됩니다([스캐너 API](#user-content-SECTION3) 참조). PHP에 사용 가능한 메모리가 적으면 제한이 자동으로 낮아집니다.
- **파일 수:** `max_files_in_archives` 지시문은 하나의 아카이브 안에서 스캔할 파일 수를 제한합니다(기본값은 제한 없음).
- **레이어와 시간:** 압축된 데이터 안의 압축된 데이터(예: GZ 파일 안에 BZ 파일이 있고 그 안에...)는 최대 16개 레이어까지 풀리며, 압축 파일 풀기에는 시간 예산이 적용됩니다(PHP가 실행 시간을 제한하면 PHP의 `max_execution_time`의 3분의 1, 그렇지 않으면 30초).
- **암호화:** 암호화된 아카이브의 내용(및 암호로 보호된 PDF 문서와 Microsoft Office 문서 같은 다른 암호화된 컨테이너의 내용)은 스캔할 수 없으므로, `block_encrypted_archives` 지시문을 사용하여 차단할 수 있습니다.

대부분의 형식은 phpMussel 자체 코드로 풀리지만, 일부는 PHP 확장에 의존합니다(ZIP는 `zip`, RAR은 `rar`, LZF는 `lzf`, BZ는 `bz2`; 일부 형식은 deflate로 압축된 내용에 `zlib`를 사용합니다). 확장이 없으면 그에 의존하는 것은 풀 수 없습니다.

#### <a name="PDF_OLE_SCANNING"></a>phpMussel은 PDF 문서와 Microsoft Office 문서 안에서 무엇을 스캔합니까?

모든 파일은 먼저 전체로 스캔됩니다. 이는 있는 그대로 저장된 내용에는 충분하지만, 변환된 형태로 저장된 내용(예: 압축된 것)에는 충분하지 않습니다. 서명은 먼저 디코드하지 않으면 이를 볼 수 없습니다. 따라서 PDF 문서와 OLE 복합 파일(DOC, XLS, PPT 같은 레거시 Microsoft Office 문서와 최신 Office 문서 내의 `vbaProject.bin` 매크로 부분이 사용하는 이진 형식)의 경우, phpMussel은 그러한 내용을 디코드하고 스캔도 하며, 아카이브의 내용과 거의 같은 방식으로 처리합니다:

- **PDF 문서:**
  - 포함된 파일(실제 이름으로 스캔되며, 그 자체가 아카이브나 문서이면 차례로 스캔됨).
  - JavaScript.
  - 객체 스트림의 디코드된 내용(압축이 없으면 실행 및 열기 작업 같은 것이 서명에 보이지 않게 되기 때문).
  - 문서의 상호 참조 데이터는 신뢰하지 않습니다(악성 파일에서는 자주 손상되거나 위조됩니다). 대신 파일에서 발견되는 모든 객체를 살펴보며, 증분 업데이트로 남은 대체된 리비전도 포함합니다.
- **OLE 복합 파일:**
  - VBA 매크로 소스 코드(압축되어 저장되며 스캔을 위해 압축이 풀림).
  - 문서에 포함된 객체(예: Word 또는 Excel 문서에 포함된 파일, PowerPoint 프레젠테이션의 포함된 객체). 이들도 차례로 스캔되며, 그 안의 매크로도 포함합니다.
  - 최신 Office 문서(DOCX, XLSX, PPTX 등)와 OpenDocument 파일은 ZIP 아카이브이며 그대로 스캔되며, 그 안의 매크로 부분도 포함합니다.

아카이브와 동일한 제한이 적용됩니다: `max_decompressed_entry_size` 및 `max_decompressed_total_size` 지시문은 디코드되는 내용의 양을 제한하고(제한을 넘는 내용은 잘리며 스캔은 부분으로 표시됨), 하나의 PDF 문서에서 노출되는 항목 수는 제한되며, 암호화된 PDF 문서와 Office 문서는 `block_encrypted_archives`가 활성화되면 차단됩니다(그렇지 않으면 암호화된 내용을 스캔할 수 없으므로 스캔이 부분으로 표시됩니다). 부분 스캔이 보고되는 방식은 [스캐너 API](#user-content-SECTION3)를 참조하십시오.

---


### 9. <a name="SECTION9"></a>법률 정보

#### 9.0 섹션 프리앰블

이 절은 패키지의 사용 및 구현에 관한 가능한 법적 고려 사항을 설명하고 기본적인 관련 정보를 제공하기 위한 것입니다. 이 정보는 자국에 존재할 수 있는 법적 요구 사항을 준수하는 데 일부 사용자에게 중요할 수 있으며, 일부 사용자는 이 정보에 따라 웹 사이트 정책을 조정해야 할 수도 있습니다.

무엇보다, 저(패키지 저자)는 변호사나 자격을 갖춘 법률 전문가가 아님을 밝힙니다. 따라서 저는 법률 자문을 제공할 자격이 없습니다. 또한 법적 요구 사항은 국가와 관할 구역마다 다를 수 있으며, 이러한 다양한 법적 요구 사항이 서로 충돌할 수도 있습니다(예: [개인 정보 보호 권리와](https://ko.wikipedia.org/wiki/%EC%A0%95%EB%B3%B4%ED%86%B5%EC%8B%A0%EB%A7%9D_%EC%9D%B4%EC%9A%A9%EC%B4%89%EC%A7%84_%EB%B0%8F_%EC%A0%95%EB%B3%B4%EB%B3%B4%ED%98%B8_%EB%93%B1%EC%97%90_%EA%B4%80%ED%95%9C_%EB%B2%95%EB%A5%A0#%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4%EC%9D%98_%EB%B3%B4%ED%98%B8) [잊혀진 권리](https://namu.wiki/w/%EC%9E%8A%ED%9E%90%20%EA%B6%8C%EB%A6%AC)를 선호하는 국가와 확장된 데이터 보존을 선호하는 국가의 경우). 패키지에 대한 액세스는 특정 국가나 관할 지역에만 국한되지 않으므로 패키지 사용자 기반은 지리적으로 다양할 수 있습니다. 이러한 점을 고려할 때, 저는 모든 사용자에게 모든 측면에서 "법적으로 준수하는" 것이 무엇을 의미하는지 단정할 입장이 아닙니다. 그러나 여기에 있는 정보가 패키지 맥락에서 법적으로 준수하기 위해 무엇을 해야 하는지 스스로 결정하는 데 도움이 되기를 바랍니다. 이 정보에 의심스러운 점이 있거나 법률적 관점에서 추가 도움이나 조언이 필요하면 자격을 갖춘 법률 전문가와 상담할 것을 권장합니다.

#### 9.1 책임

패키지 라이선스에서 이미 명시한 바와 같이, 패키지에는 어떠한 보증도 없습니다. 여기에는 모든 책임 범위가 포함되지만 이에 국한되지는 않습니다. 이 패키지는 편의를 위해 제공되며, 유용할 것으로 기대되며, 귀하에게 도움이 될 것입니다. 그러나 귀하가 패키지를 사용하거나 구현할지는 귀하의 선택입니다. 귀하는 패키지를 사용하거나 구현할 의무가 없지만, 그렇게 하는 경우 그 결정에 대한 책임은 귀하에게 있습니다. 저와 패키지의 다른 모든 기여자는 귀하가 내린 결정의 결과(직접적, 간접적, 암시적 또는 기타 어떤 형태이든)에 대해 법적 책임을 지지 않습니다.

#### 9.2 제3자

정확한 구성과 구현에 따라, 패키지는 경우에 따라 제3자와 통신하고 정보를 공유할 수 있습니다. 이 정보는 일부 관할 구역의 일부 상황에서 "[개인 식별 정보](https://ko.wikipedia.org/wiki/%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4)"(PII)로 정의될 수 있습니다.

이 정보가 제3자에 의해 어떻게 사용될 수 있는지는 제3자가 정한 다양한 정책의 적용을 받으며, 이 설명서의 범위를 벗어납니다. 그러나 이러한 모든 경우에 제3자와의 정보 공유를 비활성화할 수 있습니다. 정보 공유를 활성화하기로 선택한 경우, 제3자의 개인 정보, 보안 및 PII 사용과 관련하여 우려되는 사항을 조사하는 것은 귀하의 책임입니다. 의심스러운 점이 있거나 PII와 관련된 제3자의 행위에 만족하지 않는 경우, 해당 제3자와의 모든 정보 공유를 비활성화하는 것이 가장 좋습니다.

투명성을 위해 공유되는 정보의 유형과 공유 대상은 아래에 설명되어 있습니다.

##### 9.2.1 URL 스캐너

파일 업로드에서 발견된 URL은 패키지 구성 방식에 따라 Google 안전 브라우징 API와 공유될 수 있습니다. Google 안전 브라우징 API는 제대로 작동하려면 API 키가 필요하므로 기본적으로 비활성화되어 있습니다.

*관련 구성 지시문:*
- `urlscanner` -> `google_api_key`

##### 9.2.2 VIRUS TOTAL

phpMussel은 파일 업로드를 스캔할 때 패키지 구성 방식에 따라 해당 파일의 해시를 VirusTotal API와 공유할 수 있습니다. 향후 전체 파일도 공유할 수 있도록 할 계획이 있지만, 현재 이 기능은 패키지에서 지원되지 않습니다. VirusTotal API는 제대로 작동하려면 API 키가 필요하므로 기본적으로 비활성화되어 있습니다.

VirusTotal과 공유되는 정보(파일 및 관련 파일 메타데이터 포함)는 연구 목적으로 파트너, 계열사 및 기타 여러 사람들과 공유될 수도 있습니다. 이에 대한 자세한 내용은 해당 개인 정보 처리 방침에 설명되어 있습니다.

*참조: [Privacy Policy &ndash; VirusTotal](https://support.virustotal.com/hc/en-us/articles/115002168385-Privacy-Policy).*

*관련 구성 지시문:*
- `virustotal` -> `vt_public_api_key`

#### 9.3 로깅

로깅은 여러 가지 이유로 phpMussel의 중요한 부분입니다. 로깅이 없으면 오탐을 진단하고, phpMussel이 특정 맥락에서 얼마나 효과적인지 파악하고, 어디에 부족한 점이 있는지, 그리고 의도한 대로 계속 작동하려면 구성이나 서명에 어떤 변경이 필요한지 확인하기 어려울 수 있습니다. 그러나 로깅은 모든 사용자에게 바람직한 것은 아니며 전적으로 선택 사항입니다. phpMussel에서 로깅은 기본적으로 비활성화되어 있습니다. 이를 활성화하려면 phpMussel을 그에 맞게 구성해야 합니다.

또한 로깅이 법적으로 허용되는지 여부와 그 범위(예: 기록할 수 있는 정보의 유형, 보관 기간 및 상황)는 관할 지역과 phpMussel이 구현되는 맥락(예: 개인 또는 법인으로 운영되는지, 상업적 또는 비상업적 기반인지)에 따라 달라질 수 있습니다. 따라서 이 섹션을 주의 깊게 읽는 것이 유용할 수 있습니다.

phpMussel이 수행할 수 있는 로깅에는 여러 유형이 있습니다. 서로 다른 유형의 로깅에는 서로 다른 이유로 서로 다른 유형의 정보가 포함됩니다.

##### 9.3.0 스캔 로그

패키지 구성에서 활성화하면, phpMussel은 스캔하는 파일의 로그를 보존합니다. 이 유형의 로깅은 다음 두 가지 형식으로 사용할 수 있습니다:
- 사람이 읽을 수 있는 로그 파일.
- 직렬화된 로그 파일.

사람이 읽을 수 있는 로그 파일 항목은 일반적으로 다음과 같습니다(예시):

```
Sun, 19 Jul 2020 13:33:31 +0800 시작합니다.
→ "ascii_standard_testfile.txt"를 확인 중입니다.
─→ phpMussel-Testfile.ASCII.Standard을 발견했습니다 (ascii_standard_testfile.txt)!
Sun, 19 Jul 2020 13:33:31 +0800 완료.
```

스캔 로그 항목에는 일반적으로 다음 정보가 포함됩니다:
- 파일을 스캔한 날짜와 시간.
- 스캔한 파일의 이름.
- 파일에서 발견된 내용(감지된 것이 있는 경우).

*관련 구성 지시문:*
- `general` -> `scan_log`
- `general` -> `scan_log_serialized`

이러한 지시문을 비워 두면 이 유형의 로깅은 비활성화된 상태로 유지됩니다.

##### 9.3.1 업로드 로그

패키지 구성에서 활성화하면, phpMussel은 차단된 업로드의 로그를 보존합니다.

*예로서 :*

```
날짜 : Sun, 19 Jul 2020 13:33:31 +0800
IP 주소 : 127.0.0.x
== 스캔 결과 (신고 된 이유) ==
phpMussel-Testfile.ASCII.Standard을 발견했습니다 (ascii_standard_testfile.txt)!
== 해시 서명 재구성 ==
dcacac499064454218823fbabff7e09b5b011c0c877ee6f215f35bffb195b6e9:654:ascii_standard_testfile.txt
"1595142388-2e017ea9ac1478e45dc15794a1fc18c0.qfu"로 격리.
```

이러한 로그 항목에는 일반적으로 다음 정보가 포함됩니다 :
- 업로드가 차단된 날짜와 시간.
- 업로드가 시작된 IP 주소.
- 파일이 차단된 이유(감지된 내용).
- 차단된 파일의 이름.
- 차단된 파일의 체크섬과 파일 크기.
- 파일이 격리되었는지 여부와 사용된 내부 이름.

*관련 구성 지시문:*
- `web` -> `uploads_log`

##### 9.3.2 프론트엔드 로깅

이 로깅은 프론트엔드 로그인 시도와 관련이 있으며, 프론트엔드 액세스가 활성화된 경우 사용자가 프론트엔드에 로그인을 시도할 때만 발생합니다.

프론트엔드 로그 항목에는 로그인을 시도하는 사용자의 IP 주소, 시도가 발생한 날짜와 시간, 시도 결과(로그인 성공 또는 로그인 실패)가 포함됩니다. 프론트엔드 로그 항목은 일반적으로 다음과 같이 표시됩니다(예시):

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - 로그인 했습니다.
```

*관련 구성 지시문:*
- `general` -> `frontend_log`

##### 9.3.3 로그 회전

일정 기간 후에 로그를 제거하고 싶거나, 법에 따라 제거해야 할 수도 있습니다(즉, 로그를 합법적으로 보관할 수 있는 기간은 법률에 의해 제한될 수 있습니다). 로그 파일 이름에 패키지 구성에 지정된 날짜/시간 표시자(예: `{yyyy}-{mm}-{dd}.log`)를 포함한 다음 로그 회전을 활성화하여 이 작업을 수행할 수 있습니다(로그 회전은 지정된 제한을 초과하면 로그 파일에 대해 몇 가지 작업을 수행할 수 있게 합니다).

예: 법에 따라 30일 후에 로그를 삭제해야 한다면, 로그 파일 이름에 `{dd}.log`를 지정하고(`{dd}`는 일수를 나타냄), `log_rotation_limit` 값을 30으로 설정하며, `log_rotation_action` 값을 `Delete`로 설정할 수 있습니다.

반대로 오랜 기간 동안 로그를 보관해야 한다면, 로그 회전을 사용하지 않거나 로그 파일을 압축하기 위해 `log_rotation_action` 값을 `Archive`로 설정할 수 있습니다(이렇게 하면 로그가 차지하는 총 디스크 공간이 줄어듭니다).

*관련 구성 지시문:*
- `general` -> `log_rotation_limit`
- `general` -> `log_rotation_action`

##### 9.3.4 로그 자르기

원하는 경우 특정 크기를 초과하는 개별 로그 파일을 자를 수 있습니다.

*관련 구성 지시문:*
- `general` -> `truncate`

##### 9.3.5 IP 주소 PSEUDONYMISATION

먼저, 이 용어에 익숙하지 않다면 "pseudonymisation"은 보충 정보 없이 특정 "데이터 주체"에게 더 이상 연결할 수 없는 방식으로 개인 데이터를 처리하는 것을 의미합니다. 단, 이러한 보충 정보는 별도로 유지되고 개인 데이터가 어떤 자연인에게도 연결될 수 없도록 기술적 및 조직적 조치가 적용되어야 합니다.

다음 자료에서 추가 정보를 얻을 수 있습니다.
- [[trust-hub.com] What is pseudonymisation?](https://www.trust-hub.com/news/what-is-pseudonymisation/)
- [[Wikipedia] 가명정보화](https://ko.wikipedia.org/wiki/%EA%B0%80%EB%AA%85%EC%A0%95%EB%B3%B4%ED%99%94)

어떤 경우에는 수집, 처리 또는 저장되는 "PII"를 익명화하거나 가명처리해야 할 법적 의무가 있을 수 있습니다. 이 개념은 상당 기간 존재해 왔지만, GDPR/DSGVO는 특히 "pseudonymisation"을 언급하고 장려합니다.

원하는 경우 phpMussel은 IP 주소를 기록할 때 이를 수행할 수 있습니다. 기록할 때 IPv4 주소의 마지막 옥텟과 IPv6 주소의 두 번째 부분 이후의 모든 항목은 "x"로 표시됩니다(사실상 IPv4 주소를 속한 24번째 서브넷의 첫 주소로, IPv6 주소를 속한 32번째 서브넷의 첫 주소로 반올림합니다).

*관련 구성 지시문:*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 통계

phpMussel은 선택적으로 특정 시점 이후 스캔 및 차단된 총 파일 수와 같은 통계를 추적할 수 있습니다. 이 기능은 기본적으로 비활성화되어 있지만 패키지 구성을 통해 활성화할 수 있습니다. 추적되는 정보 유형은 PII로 간주되어서는 안 됩니다.

*관련 구성 지시문:*
- `general` -> `statistics`

##### 9.3.7 암호화

phpMussel은 캐시나 로그 정보를 [암호화](https://ko.wikipedia.org/wiki/%EC%95%94%ED%98%B8%ED%99%94)하지 않습니다. 캐시 및 로그 암호화는 향후 도입될 수 있지만 현재 구체적인 계획은 없습니다. 승인되지 않은 제3자가 PII 또는 캐시나 로그 같은 민감한 정보가 포함될 수 있는 phpMussel의 일부에 액세스하는 것이 우려된다면, phpMussel을 공개적으로 접근 가능한 위치에 설치하지 않는 것(예: 대부분의 표준 웹 서버에서 사용할 수 있는 표준 `public_html` 디렉토리 또는 이에 상응하는 디렉토리 외부에 phpMussel 설치)과 phpMussel이 위치한 디렉토리에 적절하게 제한적인 권한을 적용하는 것을 권장합니다. 그래도 우려 사항이 해결되지 않으면, 우려를 일으키는 유형의 정보가 애초에 수집되거나 기록되지 않도록 phpMussel을 구성하십시오(예: 로깅 비활성화).

#### 9.4 COOKIE (쿠키)

사용자가 프론트엔드에 성공적으로 로그인하면, phpMussel은 후속 요청에 대해 사용자를 기억할 수 있도록 [쿠키](https://ko.wikipedia.org/wiki/HTTP_%EC%BF%A0%ED%82%A4)를 설정합니다(즉, 쿠키는 로그인 세션에 대해 사용자를 인증하는 데 사용됩니다). 로그인 페이지에는 쿠키 경고가 눈에 띄게 표시되어, 사용자가 관련 작업을 수행하면 쿠키가 설정된다는 사실을 경고합니다. 쿠키는 코드베이스의 다른 어느 곳에서도 설정되지 않습니다.

#### 9.5 마케팅과 광고

phpMussel은 마케팅이나 광고 목적으로 어떤 정보도 수집하거나 처리하지 않으며, 수집하거나 기록한 정보를 판매하거나 그로부터 이익을 얻지 않습니다. phpMussel은 상업 기업이 아니며 상업적 이익과 관련이 없으므로 이러한 일을 하는 것은 의미가 없습니다. 이는 프로젝트가 시작된 이래로 지금까지 계속되어 온 상태입니다. 또한 이러한 일을 하는 것은 프로젝트 전체의 정신과 의도된 목적에 반하는 일이며, 제가 프로젝트를 계속 유지하는 한 결코 일어나지 않을 것입니다.

#### 9.6 개인 정보 처리 방침

경우에 따라 웹 사이트의 모든 페이지와 섹션에 개인 정보 처리 방침에 대한 링크를 명확하게 표시해야 할 법적 의무가 있을 수 있습니다. 이는 사용자가 정확한 개인 정보 보호 관행, 수집하는 PII 유형 및 사용 방법을 잘 알 수 있도록 하는 데 중요할 수 있습니다. 이러한 링크를 phpMussel의 "업로드 거부" 페이지에 포함할 수 있도록 개인 정보 처리 방침의 URL을 지정하는 구성 지시문이 제공됩니다.

*관련 구성 지시문:*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO

일반 데이터 보호 규정(GDPR)은 2018년 5월 25일 발효된 유럽 연합(EU)의 규정입니다. 이 규정의 주요 목표는 EU 시민과 주민에게 자신의 개인 데이터에 대한 통제권을 부여하고, 프라이버시 및 개인 데이터와 관련된 EU 내 규정을 통일하는 것입니다.

이 규정에는 EU 출신 또는 EU 내의 "데이터 주체"(식별된 또는 식별 가능한 자연인)의 "[개인 식별 정보](https://ko.wikipedia.org/wiki/%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4)"(PII) 처리와 관련된 특정 조항이 포함되어 있습니다. 이 규정을 준수하려면 "기업"(규정에 정의된 대로)과 관련 시스템 및 프로세스는 기본적으로 "디자인에 의한 개인 정보 보호"를 구현해야 하고, 가능한 가장 높은 개인 정보 설정을 사용해야 하며, 저장되거나 처리되는 정보에 필요한 안전 조치를 구현해야 합니다(여기에는 데이터의 가명처리 또는 완전한 익명처리 구현이 포함되지만 이에 국한되지는 않습니다). 또한 수집하는 데이터의 유형, 처리 방법, 처리 이유, 보유 기간, 제3자와의 공유 여부, 제3자와 공유하는 데이터의 유형과 방법 및 이유 등을 명확하고 모호하지 않게 선언해야 합니다.

규정에 정의된 대로 합법적인 근거가 없는 한 데이터를 처리할 수 없습니다. 일반적으로 이는 법적 의무를 준수하거나, 데이터 주체로부터 명시적이고 정보에 입각한 모호하지 않은 동의를 얻은 후에만 데이터 주체의 데이터를 처리할 수 있음을 의미합니다.

규정의 일부 측면은 시간이 지남에 따라 변경될 수 있으므로, 구식 정보의 확산을 피하려면 관련 정보를 여기 문서에 단순히 포함하기보다는 권위 있는 출처에서 규정에 대해 배우는 것이 더 좋을 수 있습니다(여기 포함된 정보는 규정이 발전함에 따라 결국 구식이 될 수 있습니다).

더 자세히 알아보기 위해 권장되는 자료:
- [유럽 개인정보보호법, GDPR을 알아보자 | HACKTAGON](https://hacktagon.github.io/chinnie/law/gdpr/privacy/GDPR_01)
- [REGULATION (EU) 2016/679 OF THE EUROPEAN PARLIAMENT AND OF THE COUNCIL](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex:32016R0679)
- [일반 데이터 보호 규칙](https://ko.wikipedia.org/wiki/%EC%9D%BC%EB%B0%98_%EB%8D%B0%EC%9D%B4%ED%84%B0_%EB%B3%B4%ED%98%B8_%EA%B7%9C%EC%B9%99)

---


최종 업데이트 : 2027년 1월 1일.
