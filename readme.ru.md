## Документация для phpMussel v3 (Русский)

### Содержание
- 1. [ПРЕДИСЛОВИЕ](#user-content-SECTION1)
- 2. [ИНСТАЛЛЯЦИЯ](#user-content-SECTION2)
- 3. [ИСПОЛЬЗОВАНИЕ](#user-content-SECTION3)
- 4. [РАСШИРЕНИЕ PHPMUSSEL](#user-content-SECTION4)
- 5. [НАСТРОЙКИ](#user-content-SECTION5)
- 6. [ФОРМАТ СИГНАТУР](#user-content-SECTION6)
- 7. [ИЗВЕСТНЫЕ ПРОБЛЕМЫ СОВМЕСТИМОСТИ](#user-content-SECTION7)
- 8. [ЧАСТО ЗАДАВАЕМЫЕ ВОПРОСЫ (FAQ)](#user-content-SECTION8)
- 9. [ЛЕГАЛЬНАЯ ИНФОРМАЦИЯ](#user-content-SECTION9)

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project change, it doesn't make sense for me to spend money on translations. Because I'm the sole author/developer/maintainer for the project and I'm not a polyglot, any translations I produce are very likely to contain errors. Unfortunately, that isn't likely to change. If you find any such errors, your help in correcting them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too difficult to work with, please refer to the original English source. If a translation is incomprehensible beyond repair, let me know which, and I can delete it. If you're not sure how to create a pull request, please ask; I can help.*

---


### 1. <a name="SECTION1"></a>ПРЕДИСЛОВИЕ

Спасибо за использование phpMussel — PHP-скрипта, предназначенного для обнаружения троянов, вирусов, вредоносных программ и других угроз в файлах, загружаемых в вашу систему, везде, где этот скрипт интегрирован, на основе сигнатур ClamAV и других.

[PHPMUSSEL](https://phpmussel.github.io/) — авторские права 2013 года и далее, GNU/GPLv2, автор [Caleb M (Maikuolan)](https://github.com/Maikuolan).

Этот скрипт является свободным программным обеспечением. Вы можете его передавать и/или модифицировать на условиях GNU General Public License, опубликованной Фондом свободного программного обеспечения (Free Software Foundation); либо под второй версией лицензии, либо любой другой более поздней версией (по вашему выбору). Этот скрипт распространяется в надежде, что он будет полезен, но без каких-либо гарантий. Подробные сведения о GNU General Public License находятся в файле `LICENSE.txt`, а также на страницах:
- <https://www.gnu.org/licenses/>.
- <https://opensource.org/licenses/>.

Особая благодарность [ClamAV](https://www.clamav.net/) за вдохновение для проекта и за сигнатуры, которые использует этот скрипт; без них скрипт, вероятно, не существовал бы или в лучшем случае имел бы весьма ограниченную ценность.

Также большая благодарность GitHub и Bitbucket за размещение файлов проекта, а также дополнительным источникам ряда сигнатур, используемых phpMussel: [PhishTank](https://www.phishtank.com/), [NLNetLabs](https://nlnetlabs.nl/), [Malware.Expert](https://malware.expert/) и другим. Особая благодарность всем, кто поддерживает проект, всем, кого я, возможно, забыл упомянуть, и вам — за использование этого скрипта.

---


### 2. <a name="SECTION2"></a>ИНСТАЛЛЯЦИЯ

#### 2.0 ИНСТАЛЛЯЦИЯ С ПОМОЩЬЮ COMPOSER

Рекомендуемый способ установки phpMussel v3: Composer.

Для удобства вы можете установить наиболее часто используемые зависимости phpMussel через старый основной репозиторий phpMussel:

`composer require phpmussel/phpmussel`

Кроме того, вы можете индивидуально выбирать, какие зависимости вам понадобятся в вашей реализации. Вполне возможно, что вам нужны только некоторые зависимости, а не все.

Чтобы что-то сделать с phpMussel, вам понадобится базовая кодовая база phpMussel:

`composer require phpmussel/core`

Предоставляет административный интерфейс для phpMussel:

`composer require phpmussel/frontend`

Предоставляет автоматическую проверку загрузки файлов для вашего сайта:

`composer require phpmussel/web`

Предоставляет возможность использовать phpMussel в качестве интерактивного приложения в режиме CLI:

`composer require phpmussel/cli`

Предоставляет мост между phpMussel и PHPMailer, позволяя phpMussel использовать PHPMailer для двухфакторной аутентификации, уведомления по электронной почте о заблокированных загрузках файлов и т.д.:

`composer require phpmussel/phpmailer`

Чтобы phpMussel мог что-либо обнаруживать, вам нужно установить сигнатуры. Для этого нет специального пакета. Чтобы установить сигнатуры, обратитесь к следующему разделу этого документа.

Кроме того, если не хотите использовать Composer, вы можете скачать предварительно упакованные ZIP-файлы отсюда:

https://github.com/phpMussel/Examples

Предварительно упакованные ZIP-архивы включают в себя все вышеупомянутые зависимости, а также все стандартные файлы сигнатур phpMussel, а также некоторые примеры того, как использовать phpMussel в вашей реализации.

#### <a name="INSTALLING_SIGNATURES"></a>2.1 ИНСТАЛЛЯЦИЯ СИГНАТУР

Сигнатуры нужны phpMussel для обнаружения конкретных угроз. Существует 2 основных метода установки сигнатур:

1. Создайте сигнатуры с помощью «SigTool» и установите вручную.
2. Загрузите сигнатуры из «phpMussel/Signatures» или «phpMussel/Examples» и установите вручную.

##### 2.1.0 Создайте сигнатуры с помощью «SigTool» и установите вручную

*См.: [Документация SigTool](https://github.com/phpMussel/SigTool#documentation).*

*Также обратите внимание: SigTool обрабатывает только сигнатуры из ClamAV. Чтобы получить сигнатуры из других источников, например написанных специально для phpMussel, которые включают сигнатуры, необходимые для обнаружения тестовых образцов phpMussel, этот метод должен быть дополнен одним из других методов, упомянутых здесь.*

##### 2.1.1 Загрузите сигнатуры из «phpMussel/Signatures» или «phpMussel/Examples» и установите вручную

В первую очередь, перейдите к [phpMussel/Signatures](https://github.com/phpMussel/Signatures). Репозиторий содержит различные файлы сигнатур, сжатые GZ. Загрузите нужные вам файлы, распакуйте их и скопируйте в каталог сигнатур вашей установки.

Альтернативно, скачайте последний ZIP из [phpMussel/Examples](https://github.com/phpMussel/Examples). Затем вы можете скопировать/вставить сигнатуры из этого архива в вашу установку.

---


### 3. <a name="SECTION3"></a>ИСПОЛЬЗОВАНИЕ

#### 3.0 НАСТРОЙКА PHPMUSSEL

После установки phpMussel вам понадобится файл конфигурации, чтобы вы могли его настроить. Файлы конфигурации phpMussel могут быть отформатированы как файлы INI или YML. Если вы работаете с одним из примеров ZIP, у вас уже есть два примера конфигурационных файлов, `phpmussel.ini` и `phpmussel.yml`; вы можете работать с этим, если хотите. Если вы не работаете с одним из примеров ZIP, вам нужно создать новый файл.

Если вы удовлетворены конфигурацией по умолчанию для phpMussel и не хотите ничего менять, вы можете использовать пустой файл в качестве файла конфигурации. Всё, что не настроено вашим файлом конфигурации, будет использовать значение по умолчанию, поэтому вам нужно явно настроить что-то только в том случае, если вы хотите, чтобы оно отличалось от значения по умолчанию (это означает, что пустой файл конфигурации заставит phpMussel использовать всю свою конфигурацию по умолчанию).

Если вы хотите использовать фронтенд phpMussel, вы можете настроить всё на странице конфигурации фронтенда. Но, начиная с v3, данные для входа в фронтенд хранятся в вашем файле конфигурации, поэтому, чтобы войти в фронтенд, вам нужно как минимум настроить учётную запись для входа, а затем вы сможете войти и использовать страницу конфигурации фронтенда для настройки всего остального.

Приведённые ниже фрагменты добавят учётную запись фронтенда с именем пользователя «admin» и паролем «password».

Для файлов INI:

```INI
[user.admin]
password='$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK'
permissions='1'
```

Для файлов YML:

```YAML
user.admin:
 password: "$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK"
 permissions: 1
```

Вы можете назвать файл конфигурации как угодно (при условии, что сохраняете его расширение, чтобы phpMussel знал, какой формат используется), и хранить его где угодно. Вы можете указать phpMussel, где искать файл конфигурации, указав его путь при создании экземпляра загрузчика. Если путь не указан, phpMussel попытается найти его в родительском каталоге vendor.

В некоторых средах, таких как Apache, можно даже поставить точку в начале имени файла конфигурации, чтобы скрыть его и предотвратить публичный доступ.

Обратитесь к разделу конфигурации этого документа для получения дополнительной информации о различных директивах конфигурации, доступных в phpMussel.

#### 3.1 PHPMUSSEL CORE

Независимо от того, как вы хотите использовать phpMussel, почти каждая реализация будет содержать что-то вроде этого, как минимум:

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
```

Как следует из имён этих классов, загрузчик (loader) отвечает за подготовку основных потребностей использования phpMussel, а сканер (scanner) отвечает за все функции сканирования.

Конструктор для загрузчика принимает пять параметров, все из которых необязательны.

```PHP
public function __construct(
    string $ConfigurationPath = '',
    string $CachePath = '',
    string $QuarantinePath = '',
    string $SignaturesPath = '',
    string $VendorPath = ''
)
```

Параметр 1: Полный путь к вашему файлу конфигурации. Если опущено, phpMussel будет искать файл конфигурации с именем `phpmussel.ini` или `phpmussel.yml`, в родительском каталоге «vendor».

Параметр 2: Путь к каталогу, который вы разрешаете phpMussel использовать для кэширования и временного хранения файлов. Если опущено, phpMussel попытается создать новый каталог для использования с именем `phpmussel-cache`, в родительском каталоге «vendor». Если вы хотите указать этот путь самостоятельно, было бы лучше выбрать пустой каталог, чтобы избежать нежелательной потери других данных в указанном каталоге.

Параметр 3: Путь к каталогу, который вы разрешаете phpMussel использовать для его карантина. Если опущено, phpMussel попытается создать новый каталог для использования с именем `phpmussel-quarantine`, в родительском каталоге «vendor». Если вы хотите указать этот путь самостоятельно, было бы лучше выбрать пустой каталог, чтобы избежать нежелательной потери других данных в указанном каталоге. Настоятельно рекомендуется запретить публичный доступ к каталогу, используемому для карантина.

Параметр 4: Путь к каталогу, содержащему файлы сигнатур для phpMussel. Если опущено, phpMussel попытается найти файлы сигнатур в каталоге с именем `phpmussel-signatures`, в родительском каталоге «vendor».

Параметр 5: Путь к вашему каталогу «vendor». Это никогда не должно указывать на что-либо еще. Если опущено, phpMussel попытается найти этот каталог самостоятельно. Этот параметр предоставлен для облегчения интеграции с реализациями, структура которых не обязательно совпадает с типичной структурой проекта Composer.

Конструктор для сканера принимает только один параметр, и он обязателен: Объект загрузчика. Поскольку он передается по ссылке, загрузчик должен быть создан в переменной (Создание загрузчика непосредственно в параметрах сканера: Неправильный способ использования phpMussel).

```PHP
public function __construct(\phpMussel\Core\Loader &$Loader)
```

#### 3.2 АВТОМАТИЧЕСКОЕ СКАНИРОВАНИЕ ЗАГРУЗКИ ФАЙЛОВ

Чтобы создать экземпляр обработчика загрузки:

```PHP
$Web = new \phpMussel\Web\Web($Loader, $Scanner);
```

Для сканирования загрузки файлов:

```PHP
$Web->scan();
```

При желании phpMussel может попытаться восстановить имена загрузок, если с ними что-то не так:

```PHP
$Web->demojibakefier();
```

В качестве полного примера:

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

*Попытка загрузить файл `ascii_standard_testfile.txt`, доброкачественный образец, предоставленный с единственной целью тестирования phpMussel:*

![Скриншот](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/web-v3.0.0-alpha2.png)

#### 3.3 РЕЖИМ CLI

Чтобы создать экземпляр обработчика CLI:

```PHP
$CLI = new \phpMussel\CLI\CLI($Loader, $Scanner);
```

В качестве полного примера:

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

*Скриншот:*

![Скриншот](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/cli-v3.5.0.png)

#### 3.4 ФРОНТЕНД

Чтобы создать экземпляр фронтенда:

```PHP
$FrontEnd = new \phpMussel\FrontEnd\FrontEnd($Loader, $Scanner);
```

В качестве полного примера:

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

*Скриншот:*

![Скриншот](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/frontend-v3.4.0.png)

#### 3.5 API СКАНЕРА

Вы также можете использовать API сканера phpMussel в других программах и скриптах, если хотите.

В качестве полного примера:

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

Метод `scan()` является наиболее важной частью этого примера. Метод `scan()` принимает два параметра:

```PHP
public function scan(mixed $Files, int $Format = 0): mixed
```

Первый параметр может быть строкой или массивом и сообщает сканеру, что он должен сканировать. Это может быть строка, указывающая конкретный файл или каталог, или массив таких строк для указания нескольких файлов/каталогов.

Когда в виде строки, он должен указывать, где данные могут быть найдены. Когда в виде массива, ключи массива должны указывать исходные имена проверяемых элементов, а значения должны указывать, где можно найти данные.

Второй параметр является целым числом и сообщает сканеру, как он должен возвращать результаты сканирования.

Укажите 1, чтобы вернуть результаты сканирования как массив целых чисел, по одному для каждого отсканированного элемента.

Эти целые числа имеют следующие значения:

Результаты | Описание
--:|:--
-5 | Указывает, что сканирование не удалось завершить по другим причинам.
-4 | Указывает, что данные не могут быть отсканированы из-за шифрования.
-3 | Указывает, что имеются проблемы с файлом сигнатур phpMussel.
-2 | Указывает, что обнаружены повреждённые файлы, но сканирование не завершено.
-1 | Означает, что для сканирования необходимы отсутствующие PHP-расширения или дополнения, поэтому сканирование не завершено.
0 | Говорит о том, что цель не существует, а следовательно не может быть и проверена.
1 | Означает, что цель успешно проверена и проблем не найдено.
2 | Цель успешно проверена, но имеются проблемы.

Укажите 2, чтобы вернуть результаты сканирования как логическое значение.

Результаты | Описание
:-:|:--
`true` | Проблемы обнаружены (цель сканирования плохая/опасная).
`false` | Проблемы не обнаружены (цель сканирования, вероятно, доброкачественная).

Укажите 3, чтобы возвращать результаты сканирования как массив читабельного текста, по одному для каждого отсканированного элемента.

*Пример вывода:*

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

Укажите 4, чтобы вернуть результаты сканирования в виде строки читабельного человеком текста (как в случае 3, но в одной строке).

*Пример вывода:*

```
Detected phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)! Detected phpMussel-Testfile.CoEx (coex_testfile.rtf)! Detected encrypted archive or container; Encrypted archives and containers not permitted (encrypted.zip)!
```

Укажите *любое другое значение*, чтобы вернуть форматированный текст (похожий на результаты сканирования при использовании CLI).

*Пример вывода:*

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

##### Частичное сканирование

Иногда phpMussel не может просканировать всё, что содержит цель. Это может произойти, когда цель больше `scannable_threshold`, когда содержимое сжатого файла или архива обрезается по одному из ограничений, применяемых при его распаковке (таких как `max_decompressed_entry_size` и `max_decompressed_total_size`), или когда архив или документ зашифрован, а `block_encrypted_archives` отключён. В таких случаях цель не блокируется, а то, что удалось просканировать, сообщается как не имеющее проблем. Чтобы различать «проблемы не найдены» и «проблемы не найдены, но не всё удалось проверить», сканер отслеживает такие цели:

- `$Scanner->wasPartial()` возвращает `true`, когда любая цель в последнем сканировании была просканирована только частично.
- `$Loader->ScanResultsPartial` — это массив целей, которые были просканированы только частично. Его ключи — имена целей (как они используются в результатах сканирования), а его значения — массивы причин: `scannable_threshold` (ограничение размера для сканируемых данных), `decompression_limit` (распаковка была обрезана), `archive_limit` (содержимое архива было обрезано) или `encrypted` (содержимое было зашифровано).
- Форматированный текст, возвращаемый для целей без проблем (например, вывод при использовании режима CLI), говорит «No problems found, but the scan was only partial.» вместо «No problems found.»

Другие форматы возврата (целые числа, логические значения и текст без форматирования) не затрагиваются.

*Смотрите также: [Как получить доступ к конкретным сведениям о файлах при их сканировании?](#user-content-SCAN_DEBUGGING)*

#### 3.6 ДВУХФАКТОРНАЯ АУТЕНТИФИКАЦИЯ

Возможно сделать фронтенд более безопасным, включив двухфакторную аутентификацию («2FA»). При входе в учётную запись с поддержкой 2FA на адрес электронной почты, связанный с этой учётной записью, отправляется электронное письмо. Это письмо содержит «код 2FA», который пользователь должен затем ввести в дополнение к имени пользователя и паролю, чтобы войти в систему с использованием этой учётной записи. Это означает, что получения пароля от учётной записи будет недостаточно, чтобы злоумышленник мог войти в эту учётную запись, поскольку ему также понадобится доступ к адресу электронной почты, связанному с этой учётной записью, чтобы получать и использовать код 2FA, связанный с сеансом.

После того, как вы установили PHPMailer, вам нужно будет заполнить директивы конфигурации для PHPMailer через страницу конфигурации phpMussel или файл конфигурации. Более подробная информация об этих директивах конфигурации содержится в разделе конфигурации этого документа. После того, как вы заполнили директивы конфигурации PHPMailer, установите `enable_two_factor` в `true`. На этом этапе должна быть включена двухфакторная аутентификация.

Затем вам нужно связать адрес электронной почты с учётной записью, чтобы phpMussel знал, куда отправлять коды 2FA при входе в эту учётную запись. Для этого используйте адрес электронной почты в качестве имени пользователя для учётной записи (например, `foo@bar.tld`) или укажите адрес электронной почты как часть имени пользователя так же, как при обычной отправке письма (например, `Foo Bar <foo@bar.tld>`).

---


### 4. <a name="SECTION4"></a>РАСШИРЕНИЕ PHPMUSSEL

phpMussel разработан с учётом расширяемости. Запросы на слияние (pull requests) в любой из репозиториев организации phpMussel и [вклады](https://github.com/phpMussel/.github/blob/master/CONTRIBUTING.md) в целом всегда приветствуются. Кроме того, если вам нужно изменить или расширить phpMussel способами, которые не подходят для этих конкретных репозиториев, это, безусловно, можно сделать (например, для модификаций или расширений, специфичных для вашей конкретной реализации, которые не могут быть опубликованы из-за требований конфиденциальности вашей организации или которые, возможно, лучше опубликовать в их собственном репозитории, например, для плагинов и новых пакетов Composer, которым требуется phpMussel).

Начиная с версии 3, все функции phpMussel существуют в виде классов, что означает, что в некоторых случаях механизмы [наследования объектов](https://www.php.net/manual/ru/language.oop5.inheritance.php), предоставляемые PHP, могут быть простым и подходящим способом расширения phpMussel.

phpMussel также предоставляет собственные механизмы расширяемости. До v3, предпочтительным механизмом была интегрированная система плагинов для phpMussel. Начиная с версии 3, предпочтительным механизмом является оркестратор событий.

Код шаблона для расширения phpMussel и для написания новых плагинов общедоступен в [репозитории шаблонов](https://github.com/phpMussel/plugin-boilerplates). Включен также список [всех поддерживаемых в настоящее время событий](https://github.com/phpMussel/plugin-boilerplates/tree/master/boilerplate-v3#currently-supported-events) и более подробные инструкции относительно того, как использовать шаблонный код.

Вы заметите, что структура кода шаблона v3 идентична структуре различных репозиториев phpMussel v3 в организации phpMussel. Это не совпадение. По возможности я бы рекомендовал использовать шаблонный код v3 для целей расширяемости и применять принципы проектирования, аналогичные принципам самого phpMussel v3. Если вы решите опубликовать свое новое расширение или плагин, вы можете интегрировать для него поддержку Composer, и тогда у других теоретически будет возможность использовать ваше расширение или плагин точно так же, как и сам phpMussel v3, просто подключив его вместе с остальными их зависимостями Composer и применив все необходимые обработчики событий в их реализации. (Конечно, не забудьте включить инструкции в свои публикации, чтобы другие знали о любых необходимых обработчиках событий и любой другой информации, которая может потребоваться для правильной установки и использования вашей публикации).

---


### 5. <a name="SECTION5"></a>НАСТРОЙКИ

Ниже представлен список директив конфигурации, принятых phpMussel, а также краткое описание их функций.

```
Конфигурация (v3)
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

#### «core» (Категория)
Общая конфигурация (любая конфигурация ядра, не относящаяся к другим категориям).

##### «scan_log» `[string]`
- Имя файла, в который записываются все результаты сканирования. Укажите имя файла или оставьте поле пустым, чтобы отключить.

Полезный совет: вы можете добавлять информацию о дате и времени к именам файлов журналов с помощью заполнителей формата времени. Доступные заполнители формата времени показаны в <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### «scan_log_serialized» `[string]`
- Имя файла, в который записываются все результаты сканирования (в сериализованном формате). Укажите имя файла или оставьте поле пустым, чтобы отключить.

Полезный совет: вы можете добавлять информацию о дате и времени к именам файлов журналов с помощью заполнителей формата времени. Доступные заполнители формата времени показаны в <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### «error_log» `[string]`
- Файл для регистрации обнаруженных нефатальных ошибок. Укажите имя файла или оставьте поле пустым, чтобы отключить регистрацию.

Полезный совет: вы можете добавлять информацию о дате и времени к именам файлов журналов с помощью заполнителей формата времени. Доступные заполнители формата времени показаны в <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### «outbound_request_log» `[string]`
- Файл для регистрации результатов любых исходящих запросов. Укажите имя файла или оставьте поле пустым, чтобы отключить.

Полезный совет: вы можете добавлять информацию о дате и времени к именам файлов журналов с помощью заполнителей формата времени. Доступные заполнители формата времени показаны в <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### «truncate» `[string]`
- Усекать лог-файлы, когда они достигают определённого размера? Значение — максимальный размер в Б/КБ/МБ/ГБ/ТБ, до которого может вырасти файл журнала перед усечением. Стандартное значение 0КБ отключает усечение (лог-файлы могут расти неограниченно). Примечание: относится к отдельным лог-файлам! Размер файлов журнала не учитывается совместно.

##### «log_rotation_limit» `[int]`
- Вращение журналов ограничивает количество лог-файлов, которые должны существовать в любой момент времени. Когда создаются новые лог-файлы, если общее количество лог-файлов превышает указанный предел, указанное действие будет выполнено. Здесь вы можете указать желаемый лимит. Значение 0 отключит вращение журналов.

##### «log_rotation_action» `[string]`
- Вращение журналов ограничивает количество лог-файлов, которые должны существовать в любой момент времени. Когда создаются новые лог-файлы, если общее количество лог-файлов превышает указанный предел, указанное действие будет выполнено. Здесь вы можете указать желаемое действие.

```
log_rotation_action
├─Delete ("Удаляйте самые старые лог-файлы, пока их количество не перестанет превышать лимит.")
└─Archive ("Сначала архивируйте, а затем удаляйте самые старые лог-файлы, пока их количество не перестанет превышать лимит.")
```

##### «timezone» `[string]`
- Часовой пояс для использования (например, Africa/Cairo, America/New_York, Asia/Tokyo, Australia/Perth, Europe/Berlin, Pacific/Guam, и т.д.). Укажите «SYSTEM», чтобы позволить PHP обрабатывать это автоматически.

```
timezone
├─SYSTEM ("Использовать часовой пояс по умолчанию.")
├─UTC ("UTC")
└─…Другие
```

##### «time_offset» `[int]`
- Смещение часового пояса в минутах.

##### «time_format» `[string]`
- Формат записи даты и времени, используемый phpMussel. Дополнительные варианты могут быть добавлены по запросу.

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
└─…Другие
```

__*Заполнитель – Объяснение – Пример на основе 2024-04-30T18:27:49+08:00.*__<br />
`{yyyy}` – Год – Например, 2024.<br />
`{yy}` – Сокращенный год – Например, 24.<br />
`{Mon}` – Сокращенное название месяца (на английском языке) – Например, Apr.<br />
`{mm}` – Месяц с ведущими нулями – Например, 04.<br />
`{m}` – Месяц – Например, 4.<br />
`{Day}` – Сокращенное название дня (на английском языке) – Например, Tue.<br />
`{dd}` – День с ведущими нулями – Например, 30.<br />
`{d}` – День – Например, 30.<br />
`{hh}` – Час с ведущими нулями (используется 24-часовой формат времени) – Например, 18.<br />
`{h}` – Час (используется 24-часовой формат времени) – Например, 18.<br />
`{ii}` – Минуты с ведущими нулями – Например, 27.<br />
`{i}` – Минута – Например, 27.<br />
`{ss}` – Секунды с ведущими нулями – Например, 49.<br />
`{s}` – Секунда – Например, 49.<br />
`{tz}` – Часовой пояс (без двоеточия) – Например, +0800.<br />
`{t:z}` – Часовой пояс (с двоеточием) – Например, +08:00.

##### «ipaddr» `[string]`
- Где искать IP-адрес входящих запросов? Полезно для таких сервисов, как Cloudflare. Стандарт = REMOTE_ADDR. ВНИМАНИЕ: Изменяйте это значение только в том случае, если вы понимаете последствия.

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (Стандарт)")
└─…Другие
```

Смотрите также:
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid forwarded_for configuration directive](https://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### «delete_on_sight» `[bool]`
- Включение этой директивы предписывает скрипту пытаться немедленно удалять любой просканированный файл, подлежащий загрузке, если он соответствует любым критериям обнаружения — по сигнатурам или иным способом. Файлы, определённые как «безопасные», останутся нетронутыми. В случае архивов будет удалён весь архив, даже если вредоносный файл является лишь одним из нескольких файлов внутри архива. При сканировании загружаемых файлов обычно нет необходимости включать эту директиву, поскольку PHP обычно автоматически очищает содержимое своего кэша после завершения выполнения и удаляет все загруженные через него на сервер файлы, если только они уже не были перемещены, скопированы или удалены. Эта директива добавлена здесь как дополнительная мера безопасности для тех, у кого PHP может вести себя не так, как ожидается. False = После сканирования оставить файл нетронутым [Стандарт]; True = После сканирования немедленно удалить файл, если он не признан безопасным.

##### «lang» `[string]`
- Задаёт язык phpMussel по умолчанию.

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

##### «lang_override» `[bool]`
- Локализовать в соответствии с HTTP_ACCEPT_LANGUAGE, когда это возможно? True = Да [Стандарт]; False = Нет.

##### «scan_cache_expiry» `[int]`
- Как долго phpMussel должна кэшировать результаты сканирования? Значение — число секунд, в течение которых кэшируются результаты сканирования. Стандартное значение — 21600 секунд (6 часов); значение 0 отключает кэширование результатов сканирования.

##### «maintenance_mode» `[bool]`
- Включить режим обслуживания? True = Да; False = Нет [Стандарт]. Отключает всё, кроме фронтенда. Иногда полезно при обновлении CMS, фреймворков и т.д.

##### «statistics» `[bool]`
- Отслеживать статистику использования phpMussel? True = Да; False = Нет [Стандарт].

##### «hide_version» `[bool]`
- Скрыть информацию о версии из журналов и вывода на страницу? True = Да; False = Нет [Стандарт].

##### «disabled_channels» `[string]`
- Это позволяет запретить phpMussel использовать определённые каналы при отправке запросов.

```
disabled_channels
├─GitHub ("GitHub")
├─BitBucket ("BitBucket")
├─VirusTotal_HTTPS ("VirusTotal (HTTPS)")
└─VirusTotal_HTTP ("VirusTotal (HTTP)")
```

##### «request_proxy» `[string]`
- Если вы хотите, чтобы исходящие запросы отправлялись через прокси-сервер, укажите этот прокси-сервер здесь. Если нет, оставьте это поле пустым.

##### «request_proxyauth» `[string]`
- Если исходящие запросы отправляются через прокси-сервер и этот прокси-сервер требует имя пользователя и пароль, укажите здесь имя пользователя и пароль (например, `user:pass`). Если нет, оставьте это поле пустым.

##### «default_timeout» `[int]`
- Тайм-аут по умолчанию для внешних запросов? Стандарт = 12 секунд.

#### «signatures» (Категория)
Конфигурация для сигнатур, файлов сигнатур и т.д.

##### «active» `[string]`
- Список активных файлов сигнатур, разделённых запятыми. Примечание: файлы сигнатур необходимо установить, прежде чем вы сможете их активировать. Чтобы тестовые файлы работали правильно, файлы сигнатур должны быть установлены и активированы.

##### «fail_silently» `[bool]`
- Должен ли phpMussel сообщать об отсутствии или повреждении файлов сигнатур? Если `fail_silently` деактивирована, то при сканировании будет сообщаться об отсутствующих и повреждённых файлах, а если `fail_silently` активирована, отсутствующие и повреждённые файлы будут игнорироваться и при сканировании будет сообщаться, что с этими файлами всё в порядке. Как правило, эту директиву следует оставить без изменений, если только вы не сталкиваетесь с аварийными завершениями или подобными проблемами. False = Деактивировано; True = Активировано [Стандарт].

##### «fail_extensions_silently» `[bool]`
- Должен ли phpMussel сообщать об отсутствии расширений? Если `fail_extensions_silently` деактивирована, то при сканировании будет сообщаться об отсутствии расширений, а если `fail_extensions_silently` активирована, отсутствующие расширения будут игнорироваться, и при сканировании будет сообщаться, что с этими файлами всё в порядке. Отключение этой директивы может повысить вашу безопасность, но также может привести к увеличению числа ложных срабатываний. False = Деактивировано; True = Активировано [Стандарт].

##### «detect_adware» `[bool]`
- Следует ли phpMussel анализировать сигнатуры для обнаружения рекламного ПО? False = Нет; True = Да [Стандарт].

##### «detect_joke_hoax» `[bool]`
- Следует ли phpMussel анализировать сигнатуры для обнаружения шуточных/ложных вредоносных программ и вирусов? False = Нет; True = Да [Стандарт].

##### «detect_pua_pup» `[bool]`
- Следует ли phpMussel анализировать сигнатуры для обнаружения потенциально нежелательных программ (PUA/PUP)? False = Нет; True = Да [Стандарт].

##### «detect_packer_packed» `[bool]`
- Следует ли phpMussel анализировать сигнатуры для обнаружения упаковщиков и упакованных данных? False = Нет; True = Да [Стандарт].

##### «detect_shell» `[bool]`
- Следует ли phpMussel анализировать сигнатуры для обнаружения шелл-скриптов? False = Нет; True = Да [Стандарт].

##### «detect_deface» `[bool]`
- Следует ли phpMussel анализировать сигнатуры для обнаружения дефейсмента (несанкционированного изменения веб-страниц) и дефейсеров? False = Нет; True = Да [Стандарт].

##### «detect_encryption» `[bool]`
- Следует ли phpMussel обнаруживать и блокировать зашифрованные файлы? False = Нет; True = Да [Стандарт].

##### «heuristic_threshold» `[int]`
- Некоторые сигнатуры phpMussel предназначены для выявления подозрительных и потенциально вредоносных признаков в файлах, не определяя при этом сами файлы как вредоносные напрямую. Значение этого «порога» сообщает phpMussel максимальный вес, допустимый до пометки таких файлов как вредоносных. Вес в этом контексте определяется как общее количество выявленных подозрительных и потенциально вредоносных признаков. По умолчанию это значение равно 3. Более низкое значение, как правило, приводит к большему числу ложных срабатываний, но и к большему числу помечаемых вредоносных файлов, тогда как более высокое значение обычно приводит к меньшему числу ложных срабатываний, но и к меньшему числу помечаемых вредоносных файлов. Как правило, лучше оставить это значение по умолчанию, если только вы не сталкиваетесь со связанными с ним проблемами.

#### «files» (Категория)
Специфика работы с файлами при сканировании.

##### «filesize_limit» `[string]`
- Ограничение размера файла в килобайтах. 65536 = 64МБ [Стандарт]; 0 = без ограничений (всегда «серый список»); принимается любое (положительное) числовое значение. Это может быть полезно, если конфигурация PHP вашей системы ограничивает объём памяти, доступный процессу, или ограничивает размер загружаемых файлов.

##### «filesize_response» `[bool]`
- Что делать с файлами, превышающими ограничение размера (если оно задано)? False = Добавить в белый список; True = Добавить в чёрный список [Стандарт].

##### «filetype_whitelist» `[string]`
- Белый список:

__Как это работает.__ Если ваша система разрешает загрузку только определённых типов файлов или явно запрещает некоторые типы файлов, указание этих типов в белом, чёрном и сером списках может повысить скорость сканирования, позволяя скрипту пропускать определённые типы файлов. Формат — CSV (значения, разделённые запятыми).

__Логичная последовательность обработки.__ Если тип файла внесён в белый список, файл не сканируется и не блокируется, а также не проверяется по чёрному и серому спискам. Если тип файла внесён в чёрный список, файл не сканируется, но всё равно блокируется, и не проверяется по серому списку. Если серый список пуст или если серый список не пуст и тип файла внесён в серый список, файл сканируется как обычно, и вопрос о его блокировке решается по результатам сканирования; но если серый список не пуст и тип файла в него не внесён, файл рассматривается как внесённый в чёрный список, то есть не сканируется, но всё равно блокируется.

##### «filetype_blacklist» `[string]`
- Чёрный список:

__Как это работает.__ Если ваша система разрешает загрузку только определённых типов файлов или явно запрещает некоторые типы файлов, указание этих типов в белом, чёрном и сером списках может повысить скорость сканирования, позволяя скрипту пропускать определённые типы файлов. Формат — CSV (значения, разделённые запятыми).

__Логичная последовательность обработки.__ Если тип файла внесён в белый список, файл не сканируется и не блокируется, а также не проверяется по чёрному и серому спискам. Если тип файла внесён в чёрный список, файл не сканируется, но всё равно блокируется, и не проверяется по серому списку. Если серый список пуст или если серый список не пуст и тип файла внесён в серый список, файл сканируется как обычно, и вопрос о его блокировке решается по результатам сканирования; но если серый список не пуст и тип файла в него не внесён, файл рассматривается как внесённый в чёрный список, то есть не сканируется, но всё равно блокируется.

##### «filetype_greylist» `[string]`
- Серый список:

__Как это работает.__ Если ваша система разрешает загрузку только определённых типов файлов или явно запрещает некоторые типы файлов, указание этих типов в белом, чёрном и сером списках может повысить скорость сканирования, позволяя скрипту пропускать определённые типы файлов. Формат — CSV (значения, разделённые запятыми).

__Логичная последовательность обработки.__ Если тип файла внесён в белый список, файл не сканируется и не блокируется, а также не проверяется по чёрному и серому спискам. Если тип файла внесён в чёрный список, файл не сканируется, но всё равно блокируется, и не проверяется по серому списку. Если серый список пуст или если серый список не пуст и тип файла внесён в серый список, файл сканируется как обычно, и вопрос о его блокировке решается по результатам сканирования; но если серый список не пуст и тип файла в него не внесён, файл рассматривается как внесённый в чёрный список, то есть не сканируется, но всё равно блокируется.

##### «check_archives» `[bool]`
- Нужно ли проверять содержимое архивов? False = Нет (никакой проверки); True = Да (будет проверяться) [Стандарт]. Поддерживаются: 7Z/7ZIP, AAR, APK, AR/DEB, BZ/BZIP2, CAB, EAR, GZ/GZIP, ISO, JAR, LHA/LZH, LZF, LZMA, PHAR, RAR, TAR, TBZ, TGZ, TXZ, TZST, WAR, XZ, Z, ZIP, ZSTD.

##### «filesize_archives» `[bool]`
- Применять чёрный/белый список по размеру файла к содержимому архивов? False = Нет (всё считать серым списком); True = Да [Стандарт].

##### «filetype_archives» `[bool]`
- Применять чёрный/белый список по типу файла к содержимому архивов? False = Нет (всё считать серым списком) [Стандарт]; True = Да.

##### «max_recursion» `[int]`
- Максимальная глубина рекурсии для архивов. Стандарт = 3.

##### «block_encrypted_archives» `[bool]`
- Обнаруживать и блокировать зашифрованные архивы и другие зашифрованные контейнеры (например, защищённые паролем PDF-документы и документы Microsoft Office)? phpMussel не может сканировать зашифрованные архивы и контейнеры. Не исключена вероятность того, что шифрование используется злоумышленником, чтобы обойти phpMussel, антивирусные сканеры и другие подобные средства защиты. Блокировка таких файлов может помочь снизить подобные риски. Если они не заблокированы, сканирование помечается как частичное. False = Нет; True = Да [Стандарт].

##### «max_files_in_archives» `[int]`
- Максимальное количество файлов для сканирования внутри архивов перед прекращением сканирования. Стандарт = 0 (без максимума).

##### «max_decompressed_entry_size» `[string]`
- Максимальный размер, до которого может быть распакован или декодирован отдельный фрагмент содержимого при сканировании phpMussel сжатых файлов (таких как GZ, BZ, XZ, Zstandard, LZMA, Z и LZF), файлов внутри архивов (таких как ZIP, RAR, 7Z, CAB, ISO, LHA, PHAR и AR), а также содержимого PDF-документов и составных OLE-файлов (например, документов Microsoft Office старых форматов). Архивы TAR не затрагиваются, поскольку их содержимое не сжато. Содержимое, превышающее этот размер, обрезается до указанного размера. Стандарт = 32МБ. Значение, равное нулю или меньше, восстанавливает настройку по умолчанию (вариант «без ограничений» намеренно не предусмотрен, поскольку в этом случае phpMussel оказался бы уязвим для «бомб декомпрессии»). Процесс сканирования требует в несколько раз больше памяти, чем объём самих сканируемых данных, поэтому, как и в случае с директивой scannable_threshold, это значение не должно превышать примерно одной пятой части объёма памяти, выделенной для PHP (phpMussel автоматически снижает этот лимит, если доступный для PHP объём памяти невелик). Это значение не должно превышать установленный общий лимит размера.

##### «max_decompressed_total_size» `[string]`
- Максимальный суммарный размер, до которого может быть распаковано или декодировано всё содержимое, извлечённое из одного архива (такого как ZIP, RAR, 7Z, CAB, ISO, LHA, PHAR или AR), PDF-документа или составного OLE-файла (например, документа Microsoft Office старого формата), при сканировании этого файла программой phpMussel. По достижении этого размера дальнейшее извлечение содержимого прекращается. Стандарт = 128МБ. Значение, равное нулю или меньше, восстанавливает настройки по умолчанию. Эта директива существует для того, чтобы небольшой файл при декодировании не потреблял чрезмерный объём памяти. Как и в случае с ограничением размера элемента, этот показатель автоматически уменьшается, когда у PHP остаётся мало доступной памяти.

##### «chameleon_from_php» `[bool]`
- Поиск PHP-заголовков в файлах, которые не были опознаны ни как PHP-файлы, ни как архивы. False = Деактивировано; True = Активировано.

##### «can_contain_php_file_extensions» `[string]`
- Список расширений файлов, которым разрешено содержать PHP-код, разделённых запятыми. Если включено обнаружение атак PHP-хамелеонов, файлы, содержащие PHP-код и имеющие расширения, которых нет в этом списке, будут обнаружены как атаки PHP-хамелеонов.

##### «chameleon_from_exe» `[bool]`
- Искать заголовки исполняемых файлов в файлах, которые не являются ни исполняемыми файлами, ни распознанными архивами, а также в исполняемых файлах с некорректными заголовками. False = Деактивировано; True = Активировано.

##### «chameleon_to_archive» `[bool]`
- Обнаружение неправильных заголовков в архивах и сжатых файлах. Поддерживаются: 7Z/7ZIP, AAR, APK, AR/DEB, BZ/BZIP2, CAB, EAR, GZ/GZIP, JAR, LHA/LZH, LZ4, LZIP, RAR, TBZ, TGZ, TXZ, TZST, WAR, XZ, ZIP, ZSTD. False = Деактивировано; True = Активировано.

##### «chameleon_to_doc» `[bool]`
- Поиск офисных документов с некорректными заголовками. Поддерживаются: DOC, DOCM, DOCX, DOT, DOTM, DOTX, ODF, ODG, ODP, ODS, ODT, OTG, OTP, OTS, OTT, POT, POTM, POTX, PPA, PPAM, PPS, PPSM, PPSX, PPT, PPTM, PPTX, SLDM, SLDX, WIZ, XLA, XLAM, XLM, XLS, XLSB, XLSM, XLSX, XLT, XLTM, XLTX, XLW. False = Деактивировано; True = Активировано.

##### «chameleon_to_img» `[bool]`
- Поиск изображений с некорректными заголовками. Поддерживаются: BMP, DIB, PNG, GIF, JPEG, JPG, XCF, PSD, PDD, WEBP. False = Деактивировано; True = Активировано.

##### «chameleon_to_pdf» `[bool]`
- Поиск PDF-файлов с некорректными заголовками. False = Деактивировано; True = Активировано.

##### «archive_file_extensions» `[string]`
- Распознаваемые расширения архивных файлов (формат CSV; добавляйте или удаляйте значения только при возникновении проблем; излишнее удаление может вызвать ложные срабатывания для архивных файлов, а излишнее добавление по сути внесёт добавляемые расширения в белый список и отключит для них обнаружение атак, специфичное для типа файла; изменяйте с осторожностью; также учтите, что это не влияет на то, какие архивы можно и нельзя анализировать на уровне содержимого). По умолчанию список содержит форматы, наиболее часто используемые в большинстве систем и CMS, но он не претендует на полноту.

##### «block_control_characters» `[bool]`
- Блокировать любые файлы, содержащие управляющие символы (отличные от перевода строки)? Если вы загружаете __*ТОЛЬКО*__ обычный текст, то можете включить эту опцию, чтобы обеспечить дополнительную защиту системы. Однако если вы загружаете что-либо, кроме обычного текста, её включение может привести к ложным срабатываниям. False = Не блокировать [Стандарт]; True = Блокировать.

##### «corrupted_exe» `[bool]`
- Повреждённые файлы и ошибки разбора. False = Игнорировать; True = Блокировать [Стандарт]. Обнаруживать и блокировать потенциально повреждённые PE-файлы (Portable Executable)? Часто (но не всегда), когда отдельные части PE-файла повреждены или не могут быть корректно разобраны, это может указывать на вирусное заражение. Методы, которые большинство антивирусных программ используют для обнаружения вирусов в PE-файлах, требуют определённого разбора этих файлов; программист вируса может знать об этом и специально пытаться этому воспрепятствовать, чтобы его вирус оставался незамеченным.

##### «decode_threshold» `[string]`
- Порог длины необработанных данных, в пределах которого следует обнаруживать команды декодирования (на случай заметных проблем с производительностью при сканировании). Стандарт = 512КБ. Ноль или null отключает порог (снимает любое такое ограничение по размеру файла).

##### «scannable_threshold» `[string]`
- Порог длины необработанных данных, которые phpMussel разрешено читать и сканировать (на случай заметных проблем с производительностью при сканировании). Стандарт = 32МБ. Ноль или null отключает порог. Как правило, это значение не должно быть меньше среднего размера загружаемых файлов, которые вы хотите и ожидаете получать на свой сервер или веб-сайт, не должно превышать значение директивы filesize_limit и не должно составлять более примерно одной пятой общего допустимого объёма памяти, выделенного PHP в файле конфигурации «php.ini». Эта директива нужна, чтобы не допустить использования phpMussel слишком большого объёма памяти (что помешало бы корректно сканировать файлы, превышающие определённый размер).

##### «allow_leading_trailing_dots» `[bool]`
- Разрешить точки в начале и в конце имён файлов? Иногда это может использоваться для скрытия файлов или чтобы обмануть некоторые системы и позволить обход каталога. False = Не разрешать [Стандарт]; True = Разрешать.

##### «block_macros» `[bool]`
- Пытаться заблокировать любые файлы, содержащие макросы? Некоторые типы документов и таблиц могут содержать исполняемые макросы, что создаёт опасный потенциальный вектор распространения вредоносных программ. False = Не блокировать [Стандарт]; True = Блокировать.

##### «only_allow_images» `[bool]`
- Когда установлено в true, любые файлы, обнаруженные сканером, которые не являются изображениями, будут помечены немедленно, без сканирования. Это может помочь сократить время, необходимое для завершения сканирования, в некоторых случаях. Стандартное значение — false.

##### «entropy_limit» `[float]`
- Предел энтропии для сигнатур, использующих нормализованные данные (стандарт 7.7). В этом контексте энтропия определяется как энтропия Шеннона содержимого сканируемого файла. Когда одновременно превышены предел энтропии и предел размера файла для энтропии, для снижения риска ложных срабатываний некоторые сигнатуры, использующие нормализованные данные, будут игнорироваться.

##### «entropy_filesize_limit» `[string]`
- Предел размера файла для энтропии сигнатур, использующих нормализованные данные (стандарт 256КБ). Когда одновременно превышены предел энтропии и предел размера файла для энтропии, для снижения риска ложных срабатываний некоторые сигнатуры, использующие нормализованные данные, будут игнорироваться.

#### «quarantine» (Категория)
Конфигурация для карантина.

##### «quarantine_key» `[string]`
- phpMussel может помещать заблокированные загруженные файлы на карантин, если вам это нужно. Обычные пользователи phpMussel, которые просто хотят защитить свои веб-сайты или хостинговое окружение и не заинтересованы в глубоком анализе отмеченных попыток загрузки файлов, должны оставить эту функцию отключённой; однако пользователи, заинтересованные в дальнейшем анализе отмеченных попыток загрузки файлов для исследования вредоносных программ или подобных целей, должны включить эту функцию. Помещение отмеченных попыток загрузки файлов на карантин иногда может также помочь при отладке ложных срабатываний, если это часто происходит. Чтобы отключить функцию карантина, просто оставьте директиву `quarantine_key` пустой или удалите её содержимое, если оно не пусто. Чтобы включить функцию карантина, введите в директиву какое-либо значение. `quarantine_key` — важный элемент безопасности функции карантина, необходимый для того, чтобы функция карантина не могла быть использована потенциальными злоумышленниками, а данные, хранящиеся на карантине, не могли быть выполнены. К значению `quarantine_key` следует относиться так же, как к паролям: чем длиннее, тем лучше, и хранить его в строгом секрете. Для наилучшего эффекта используйте вместе с `delete_on_sight`.

##### «quarantine_max_filesize» `[string]`
- Максимально допустимый размер файлов, которые могут быть помещены на карантин. Файлы, превышающие указанное значение, НЕ будут помещаться на карантин. Эта директива важна тем, что затрудняет потенциальному злоумышленнику заполнение вашего карантина нежелательными данными и возможное исчерпание дискового пространства на вашем хостинге. Стандарт = 2МБ.

##### «quarantine_max_usage» `[string]`
- Максимально допустимый объём памяти для карантина. Если общий объём, занимаемый карантином, достигает этого значения, самые старые файлы на карантине удаляются, пока общий объём не перестанет достигать этого значения. Эта директива важна тем, что затрудняет потенциальному злоумышленнику заполнение вашего карантина нежелательными данными и возможное исчерпание дискового пространства на вашем хостинге. Стандарт = 64МБ.

##### «quarantine_max_files» `[int]`
- Максимальное количество файлов, которые могут находиться на карантине. Когда в карантин добавляются новые файлы, при превышении этого числа старые файлы удаляются, пока их количество не перестанет превышать это число. Стандарт = 100.

#### «virustotal» (Категория)
Конфигурация для интеграции VirusTotal.

##### «vt_public_api_key» `[string]`
- Опционально phpMussel может сканировать файлы с помощью API VirusTotal, что обеспечивает значительно более высокий уровень защиты от вирусов, троянов, вредоносных программ и других угроз. По умолчанию сканирование файлов через API VirusTotal отключено. Для его включения требуется API-ключ от VirusTotal. Поскольку это может дать вам значительные преимущества, я настоятельно рекомендую включить эту функцию. Однако учтите: чтобы использовать API VirusTotal, вы __*ДОЛЖНЫ*__ согласиться с их Условиями обслуживания и __*ДОЛЖНЫ*__ соблюдать все правила, изложенные в документации VirusTotal! Вам НЕ разрешено использовать эту функцию интеграции, если вы не прочитали и не приняли Условия обслуживания VirusTotal и его API, а также если вы не прочитали и не поняли, как минимум, преамбулу документации VirusTotal Public API (всё после «VirusTotal Public API v2.0», но до «Contents»).

Смотрите также:
- [Terms of Service](https://www.virustotal.com/en/about/terms-of-service/)
- [Getting started](https://developers.virustotal.com/reference)

##### «vt_suspicion_level» `[int]`
- По умолчанию phpMussel ограничивает сканирование через API VirusTotal только теми файлами, которые он считает «подозрительными». При желании вы можете изменить это ограничение, изменив значение директивы `vt_suspicion_level`.

```
vt_suspicion_level
├─0 ("Сканировать только файлы с эвристическим весом."): Сканироваться будут только файлы,
│ имеющие некоторый эвристический вес.
│ Эвристический вес может быть получен от
│ сигнатур, предназначенных для
│ обнаружения общих отпечатков, связанных
│ с потенциальным заражением, которые не
│ обязательно гарантируют заражение. В
│ таких случаях проверка может служить
│ вторым мнением для результатов, которые
│ оправдывают подозрение, но сами по себе
│ не дают никакой уверенности.
├─1 ("Сканировать файлы с эвристическим весом, исполняемые файлы и файлы, потенциально содержащие исполняемые данные."): Примеры исполняемых файлов и файлов,
│ потенциально содержащих исполняемые
│ данные: файлы Windows PE, файлы Linux ELF, файлы
│ Mach-O, файлы DOCX, файлы ZIP и т.д.
└─2 (Сканировать все файлы.)
```

##### «vt_weighting» `[int]`
- Следует ли phpMussel применять результаты сканирования через API VirusTotal как обнаружения или как вес обнаружения? Эта директива существует потому, что хотя сканирование файла несколькими движками (как в VirusTotal) должно повышать вероятность обнаружения (и, следовательно, число выявленных вредоносных файлов), оно также может приводить к большему числу ложных срабатываний; поэтому в некоторых обстоятельствах результаты сканирования лучше использовать как оценку достоверности, а не как окончательный вывод. Если используется значение 0, результаты сканирования через API VirusTotal применяются как обнаружения: если какой-либо движок VirusTotal пометит сканируемый файл как вредоносный, phpMussel сочтёт файл вредоносным. Если используется любое другое значение, результаты сканирования через API VirusTotal применяются как вес обнаружения: количество движков VirusTotal, пометивших сканируемый файл как вредоносный, служит оценкой достоверности (или весом обнаружения) при решении, считать ли файл вредоносным (используемое значение задаёт минимальную оценку достоверности или вес, необходимые для признания файла вредоносным). По умолчанию используется значение 0.

##### «vt_quota_rate» `[int]`
- Согласно документации API VirusTotal, «количество любых запросов ограничено максимум 4 запросами в любой 1-минутный интервал времени. Если вы запускаете honeyclient, honeypot или другую автоматизацию, которая предоставляет ресурсы VirusTotal, а не только загружает отчёты, вам полагается более высокая квота запросов». По умолчанию phpMussel будет строго соблюдать эти ограничения, но поскольку эти квоты могут быть увеличены, вам предоставлены эти две директивы, чтобы указать phpMussel, какого лимита следует придерживаться. Если вам не предписано иное, увеличивать эти значения не рекомендуется, но если вы столкнулись с проблемами из-за достижения квоты запросов, уменьшение этих значений __*МОЖЕТ*__ иногда помочь справиться с такими проблемами. Ваш лимит запросов определяется как `vt_quota_rate` запросов любого типа в любой `vt_quota_time`-минутный интервал времени.

##### «vt_quota_time» `[int]`
- (См. описание выше).

#### «urlscanner» (Категория)
Конфигурация для сканера URL.

##### «google_api_key» `[string]`
- Включает запросы к API Google Safe Browsing, если задан необходимый API-ключ.

Смотрите также:
- [Google API Console](https://console.developers.google.com/)

##### «maximum_api_lookups» `[int]`
- Максимально допустимое количество запросов к API за одну итерацию сканирования. Поскольку каждый дополнительный запрос к API увеличивает общее время, необходимое для завершения итерации сканирования, вы можете установить лимит, чтобы ускорить общий процесс сканирования. При значении 0 такой лимит не применяется. Стандарт = 10.

##### «maximum_api_lookups_response» `[bool]`
- Что делать, если превышено максимально допустимое количество запросов к API? False = Ничего не делать (продолжить обработку) [Стандарт]; True = Отметить/заблокировать файл.

##### «cache_time» `[int]`
- Как долго (в секундах) должны кэшироваться результаты запросов к API? Стандарт — 3600 секунд (1 час).

#### «legal» (Категория)
Конфигурация для юридических требований.

##### «pseudonymise_ip_addresses» `[bool]`
- Псевдонимизировать IP-адреса при записи в журнал? True = Да [Стандарт]; False = Нет.

##### «privacy_policy» `[string]`
- Адрес соответствующей политики конфиденциальности, отображаемый в нижнем колонтитуле любых сгенерированных страниц. Укажите URL-адрес, или оставьте пустым для отключения.

#### «supplementary_cache_options» (Категория)
Дополнительные параметры кэша. Примечание: Изменение этих значений потенциально может привести к выходу из системы.

##### «prefix» `[string]`
- Указанное здесь значение будет добавляться в начало всех ключей записей кэша. Стандарт = «phpMussel_». Если на одном сервере существует несколько установок, это может быть полезно для раздельного хранения их кэшей.

##### «enable_apcu» `[bool]`
- Указывает, использовать ли APCu для кэширования. Стандарт = True.

##### «enable_memcached» `[bool]`
- Указывает, использовать ли Memcached для кэширования. Стандарт = False.

##### «enable_redis» `[bool]`
- Указывает, использовать ли Redis для кэширования. Стандарт = False.

##### «enable_pdo» `[bool]`
- Указывает, использовать ли PDO для кэширования. Стандарт = False.

##### «memcached_host» `[string]`
- Значение хоста Memcached. Стандарт = localhost.

##### «memcached_port» `[int]`
- Значение порта Memcached. Стандарт = «11211».

##### «redis_host» `[string]`
- Значение хоста Redis. Стандарт = localhost.

##### «redis_port» `[int]`
- Значение порта Redis. Стандарт = «6379».

##### «redis_timeout» `[float]`
- Значение тайм-аута Redis. Стандарт = «2.5».

##### «redis_database_number» `[int]`
- Номер базы данных Redis. Стандарт = 0. Примечание: В Redis Cluster нельзя использовать значения, отличные от 0.

##### «pdo_dsn» `[string]`
- Значение DSN PDO. Стандарт = «mysql:dbname=phpmussel;host=localhost;port=3306».

__FAQ.__ *<a href="https://github.com/phpMussel/Docs/blob/master/readme.ru.md#user-content-HOW_TO_USE_PDO" hreflang="ru-RU">Что такое «PDO DSN»? Как я могу использовать PDO с phpMussel?</a>*

##### «pdo_username» `[string]`
- Имя пользователя PDO.

##### «pdo_password» `[string]`
- Пароль PDO.

#### «frontend» (Категория)
Конфигурация для фронтенда.

##### «frontend_log» `[string]`
- Файл для записи всех попыток входа во фронтенд. Укажите имя файла или оставьте поле пустым, чтобы отключить.

Полезный совет: вы можете добавлять информацию о дате и времени к именам файлов журналов с помощью заполнителей формата времени. Доступные заполнители формата времени показаны в <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### «max_login_attempts» `[int]`
- Максимальное количество попыток входа во фронтенд. Стандарт = 5.

##### «numbers» `[string]`
- Как вы предпочитаете отображать числа? Выберите пример, который кажется вам наиболее правильным.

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

##### «default_algo» `[string]`
- Определяет, какой алгоритм использовать для всех будущих паролей и сеансов.

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### «theme» `[string]`
- Тема, которая будет использоваться для фронтенда.

```
theme
├─default ("Стандарт")
├─bluemetal ("Blue Metal")
├─fullmoon ("Full Moon")
├─moss ("Moss")
├─primer ("Primer")
├─primerdark ("Primer Dark")
├─rbi ("Red-Blue Inverted")
├─slate ("Slate")
└─…Другие
```

##### «theme_mode» `[string]`
- Режим темы, которая будет использоваться для фронтенда.

```
theme_mode
├─normal ("Нормальный")
└─inverted ("Перевернутый")
```

##### «magnification» `[float]`
- Увеличение шрифта. Стандарт = 1.

##### «custom_header» `[string]`
- Вставляется как HTML в самом начале всех страниц фронтенда. Это может быть полезно, если вы хотите включить логотип веб-сайта, персонализированный заголовок, скрипты и тому подобное на всех таких страницах.

##### «custom_footer» `[string]`
- Вставляется как HTML в самом начале всех страниц фронтенда. Это может быть полезно, если вы хотите включить юридическое уведомление, контактную ссылку, деловую информацию и тому подобное на всех таких страницах.

#### «web» (Категория)
Конфигурация для обработчика загрузки.

##### «uploads_log» `[string]`
- Файл, в котором должны регистрироваться все заблокированные загрузки. Укажите имя файла или оставьте поле пустым, чтобы отключить.

Полезный совет: вы можете добавлять информацию о дате и времени к именам файлов журналов с помощью заполнителей формата времени. Доступные заполнители формата времени показаны в <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### «forbid_on_block» `[bool]`
- Должен ли phpMussel отправлять заголовки 403 вместе с сообщением о блокировке загрузки файла или использовать обычный ответ 200 OK? False = Нет (200); True = Да (403) [Стандарт].

##### «unsupported_media_type_header» `[bool]`
- Должен ли phpMussel отправлять заголовки 415, когда загрузка заблокирована из-за типов файлов, внесённых в чёрный список? Если true, этот параметр заменяет `forbid_on_block`. False = Нет [Стандарт]; True = Да.

##### «max_uploads» `[int]`
- Максимальное количество файлов, которое phpMussel может просканировать при сканировании загружаемых файлов, прежде чем прервать сканирование и сообщить пользователю, что он загружает слишком много за раз. Обеспечивает защиту от теоретической атаки, при которой злоумышленник пытается вызвать DDoS вашей системы или CMS, перегружая phpMussel так, что PHP-процесс замедляется до полной остановки. Рекомендуется: 10. Вы можете увеличить или уменьшить это число в зависимости от скорости вашего оборудования. Учтите, что это число не учитывает и не включает содержимое архивов.

##### «ignore_upload_errors» `[bool]`
- Как правило, эту директиву следует оставить отключённой, если только она не требуется для корректной работы phpMussel в вашей системе. Обычно, когда директива отключена, phpMussel, обнаружив наличие элементов в `$_FILES` array(), пытается начать сканирование файлов, которые представляют эти элементы, и, если элементы пусты, возвращает сообщение об ошибке. Это правильное поведение phpMussel. Однако в некоторых CMS пустые элементы в `$_FILES` могут возникать в результате естественного поведения этих CMS, либо ошибки могут сообщаться тогда, когда их нет; в таких случаях обычное поведение phpMussel будет мешать нормальной работе этих CMS. Если у вас возникла такая ситуация, включение этой опции предпишет phpMussel не пытаться начинать сканирование таких пустых элементов, игнорировать их при обнаружении и не возвращать связанные с ними сообщения об ошибках, что позволит продолжить обработку запроса страницы. False = Деактивировано; True = Активировано.

##### «theme» `[string]`
- Тема, которая будет использоваться для событий блокировки.

```
theme
├─default ("Стандарт")
├─bluemetal ("Blue Metal")
├─fullmoon ("Full Moon")
├─moss ("Moss")
├─primer ("Primer")
├─primerdark ("Primer Dark")
├─rbi ("Red-Blue Inverted")
├─slate ("Slate")
└─…Другие
```

##### «theme_mode» `[string]`
- Режим темы, которая будет использоваться для событий блокировки.

```
theme_mode
├─normal ("Нормальный")
└─inverted ("Перевернутый")
```

##### «magnification» `[float]`
- Увеличение шрифта. Стандарт = 1.

##### «custom_header» `[string]`
- Вставляется как HTML в самом начале всех страниц «загрузка отклонена». Это может быть полезно, если вы хотите включить логотип веб-сайта, персонализированный заголовок, скрипты и тому подобное на всех таких страницах.

##### «custom_footer» `[string]`
- Вставляется как HTML в самом низу всех страниц «загрузка отклонена». Это может быть полезно, если вы хотите включить юридическое уведомление, контактную ссылку, деловую информацию и тому подобное на всех таких страницах.

#### «phpmailer» (Категория)
Конфигурация для PHPMailer (используется для двухфакторной аутентификации и для уведомлений по электронной почте).

##### «event_log» `[string]`
- Файл для регистрации всех событий, связанных с PHPMailer. Укажите имя файла или оставьте поле пустым, чтобы отключить.

Полезный совет: вы можете добавлять информацию о дате и времени к именам файлов журналов с помощью заполнителей формата времени. Доступные заполнители формата времени показаны в <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### «enable_two_factor» `[bool]`
- Эта директива определяет, использовать ли 2FA для учётных записей фронтенда.

##### «enable_notifications» `[string]`
- Если вы хотите получать уведомления по электронной почте, когда загрузка заблокирована, укажите здесь адрес получателя.

##### «skip_auth_process» `[bool]`
- Установка этой директивы в значение `true` предписывает PHPMailer пропустить процесс проверки подлинности, который обычно выполняется при отправке электронной почты через SMTP. Этого следует избегать, поскольку пропуск этого процесса может оставить исходящую электронную почту уязвимой для атак типа «человек посередине» (MITM), но это может быть необходимо в случаях, когда этот процесс мешает PHPMailer подключиться к SMTP-серверу.

##### «host» `[string]`
- Хост SMTP, используемый для исходящей электронной почты.

##### «port» `[int]`
- Номер порта для исходящей электронной почты. Стандарт = 587.

##### «smtp_secure» `[string]`
- Протокол, используемый при отправке электронной почты через SMTP (TLS или SSL).

```
smtp_secure
├─default ("-")
├─tls ("TLS")
└─ssl ("SSL")
```

##### «smtp_auth» `[bool]`
- Эта директива определяет, выполнять ли аутентификацию сеансов SMTP (обычно её следует оставить без изменений).

##### «username» `[string]`
- Имя пользователя, используемое при отправке электронной почты через SMTP.

##### «password» `[string]`
- Пароль для отправки электронной почты через SMTP.

##### «set_from_address» `[string]`
- Адрес отправителя, указываемый при отправке электронной почты через SMTP.

##### «set_from_name» `[string]`
- Имя отправителя, указываемое при отправке электронной почты через SMTP.

##### «add_reply_to_address» `[string]`
- Адрес для ответа, указываемый при отправке электронной почты через SMTP.

##### «add_reply_to_name» `[string]`
- Имя для ответа, указываемое при отправке электронной почты через SMTP.

---


### 6. <a name="SECTION6"></a>ФОРМАТ СИГНАТУР

Первые 9 байтов `[x0-x8]` файла сигнатур phpMussel: `phpMussel`. Это действует как «магическое число» (magic number), чтобы идентифицировать их как файлы сигнатур (это помогает предотвратить случайное использование файлов, которые не являются сигнатурными файлами). Следующий байт `[x9]` определяет тип файла сигнатур, который phpMussel должен знать, чтобы иметь возможность правильно интерпретировать файл сигнатур. Признаются следующие типы файлов сигнатур:

Тип | Байт | Описание
---|---|---
`General_Command_Detections` | `0?` | Для файлов сигнатур CSV (с разделителями-запятыми). Значения (сигнатуры) представляют собой строки с шестнадцатеричным кодированием для поиска внутри файлов. Сигнатуры здесь не имеют никаких имен или других деталей.
`Filename` | `1?` | Для сигнатур имён файлов.
`Hash` | `2?` | Для сигнатур хэшей.
`Standard` | `3?` | Для файлов сигнатур, которые работают непосредственно с содержимым файла.
`Standard_RegEx` | `4?` | Для файлов сигнатур, которые работают непосредственно с содержимым файла. Сигнатуры могут содержать регулярные выражения.
`Normalised` | `5?` | Для файлов сигнатур, которые работают с ANSI-нормализованным содержимым файла.
`Normalised_RegEx` | `6?` | Для файлов сигнатур, которые работают с ANSI-нормализованным содержимым файла. Сигнатуры могут содержать регулярные выражения.
`HTML` | `7?` | Для файлов сигнатур, которые работают с HTML-нормализованным содержимым файла.
`HTML_RegEx` | `8?` | Для файлов сигнатур, которые работают с HTML-нормализованным содержимым файла. Сигнатуры могут содержать регулярные выражения.
`PE_Extended` | `9?` | Для файлов сигнатур, которые работают с метаданными PE (кроме метаданных секций PE).
`PE_Sectional` | `A?` | Для файлов сигнатур, которые работают с метаданными секций PE.
`Complex_Extended` | `B?` | Для файлов сигнатур, которые работают с различными правилами на основе расширенных метаданных, сгенерированных phpMussel.
`URL_Scanner` | `C?` | Для файлов сигнатур, которые работают с URL-адресами.

Следующий байт: `[x10]`. Это символ новой строки, `[0A]`. На этом завершается заголовок файла сигнатур phpMussel.

Каждая непустая строка после этого является сигнатурой или правилом. Каждая сигнатура или правило занимает одну строку. Поддерживаемые форматы сигнатуры описаны ниже.

#### *СИГНАТУРЫ НАЗВАНИЙ ФАЙЛОВ*
Все сигнатуры названий файлов имеют следующий формат:

`NAME:FNRX`

Здесь NAME — название сигнатуры, а FNRX — шаблон регулярного выражения для сравнения (декодированных) имён файлов.

#### *СИГНАТУРЫ ХЭШ*
Все хэш-сигнатуры имеют следующий формат:

`HASH:FILESIZE:NAME`

Здесь HASH — хэш (обычно MD5, SHA1 или SHA256) всего файла, FILESIZE — общий объём этого файла, а NAME — название сигнатуры.

#### *PE-СЕКЦИОННЫЕ СИГНАТУРЫ*
Все PE-секционные сигнатуры имеют следующий формат:

`SIZE:HASH:NAME`

Здесь HASH — MD5-хэш одной секции PE-файла, SIZE — общий объём этой секции, а NAME — название сигнатуры.

#### *PE-РАСШИРЕННЫЕ СИГНАТУРЫ*
Все PE-расширенные сигнатуры имеют следующий формат:

`$VAR:HASH:SIZE:NAME`

Здесь `$VAR` — имя переменной PE, с которой нужно сравнивать, `HASH` — MD5-хэш этой переменной, `SIZE` — общий размер этой переменной, а `NAME` — название сигнатуры.

#### *КОМПЛЕКСНЫЕ РАСШИРЕННЫЕ СИГНАТУРЫ*
Комплексные расширенные сигнатуры сильно отличаются от других возможных типов сигнатур phpMussel: критерии, с которыми они сравниваются, задаются самими сигнатурами, и они могут сопоставляться с несколькими критериями. Критерии соответствия разделяются символом «;», а тип и данные каждого критерия — символом «:». Поэтому формат этих сигнатур обычно выглядит так:

`$variable1:SOMEDATA;$variable2:SOMEDATA;SignatureName`

Доступные «типы сопоставления» основаны на переменных, доступных сканеру в тот момент, когда происходит обработка этих сигнатур.

#### *ВСЕ ПРОЧИЕ СИГНАТУРЫ*
Все прочие сигнатуры имеют следующий формат:

`NAME:HEX:FROM:TO`

Здесь `NAME` — название сигнатуры, а `HEX` — сегмент файла в шестнадцатеричной кодировке, который должна проверить данная сигнатура. `FROM` и `TO` — необязательные параметры, задающие начальную и конечную позиции проверки в исходных данных. Если параметр опущен (или задан как `*`), ограничения отсутствуют, и сигнатура проверяется по всем исходным данным. Для сигнатур, не содержащих регулярных выражений, значение `HEX` можно при желании разбить на несколько частей, используя символ `>` в качестве разделителя. В этом случае каждая из частей должна быть найдена одна за другой именно в указанном порядке.

Смещения считаются в байтах данных, с которыми работает файл сигнатур (в соответствии с типами, перечисленными выше, будь то содержимое файла, содержимое файла, нормализованное в ANSI, или содержимое файла, нормализованное в HTML). Для FROM и TO принимаются следующие значения:

Значение | Действительно для | Описание
---|---|---
`*` | FROM, TO | Без ограничений.
`N` (целое число) | FROM | Пропустить первые N байт.
`N` (целое число) | TO | Проверить только N байт, начиная с того места, куда FROM помещает начало (таким образом, TO — это количество байт для проверки после FROM, а не позиция, отсчитываемая от начала данных).
`A` | FROM | Сигнатура должна совпадать в самом начале данных.
`Z` | TO | Сигнатура должна совпадать в самом конце данных (`A` и `Z` можно комбинировать).
`SEn` | FROM | Проверить только раздел с номером n (отсчёт с 0) файла, игнорируя TO.
`Sn` | FROM | Начать с начала раздела с номером n (отсчёт с 0).
`Sn+N` | FROM | Начать на N байт после начала раздела с номером n.
`SL` | FROM | Начать с начала последнего раздела.
`SL+N` | FROM | Начать на N байт после начала последнего раздела.

Примечания:

- Разделы существуют только для файлов Portable Executable (PE). Когда в файле нет раздела, на который ссылается сигнатура, сигнатура проверяется по всем данным.
- Когда за значением `+N` следует что-то кроме числа (например, `SL+0,4000`, где другие сканеры использовали бы второе число как «максимальный сдвиг»), используется только первое число, а остальное игнорируется (сигнатура проверяется с этой начальной позиции и далее, без максимального сдвига).
- Значения разделов относятся к файлу в том виде, в каком он находится на диске, поэтому они имеют смысл главным образом в файлах сигнатур, которые работают непосредственно с содержимым файла.
- Всё остальное, что нельзя прочитать как число, считается нулём.
- Для сигнатур, содержащих регулярные выражения, `A` и `Z` применяются как привязки начала данных (`\A`) и конца данных (`$`).

#### *REGEX (REGULAR EXPRESSIONS)*
Каждая форма регулярных выражений, понятных и правильно загружаемых PHP, должна также пониматься и phpMussel, чтобы правильно загружать сигнатуры. Однако я советую соблюдать крайнюю осторожность при написании новых сигнатур, основанных на регулярных выражениях, потому что, если вы не вполне уверены в своих действиях, результаты могут быть неожиданными. Если у вас нет абсолютной уверенности, то посмотрите исходный текст phpMussel, описывающий процесс обработки регулярных выражений. Помните, что все поисковые образцы, кроме имён файлов, метаданных архивов и MD5-проверочных образцов, должны быть закодированы в шестнадцатеричной системе счисления (за исключением синтаксиса, естественно)!

Поскольку шаблоны закодированы в шестнадцатеричном виде, длинные последовательности «любого байта» записываются как пары любых символов, например `(?:..){11060,}` для «не менее 11060 байт». PCRE (движок регулярных выражений, используемый PHP) компилирует каждое повторение группы отдельно и ограничивает скомпилированный размер шаблона, поэтому шаблон, который повторяет группу тысячи раз, может не скомпилироваться («regular expression is too large»). Сигнатура, которая не может быть скомпилирована, никогда не сможет ни с чем совпасть, и это происходит без каких-либо сообщений.

Чтобы избежать этого, phpMussel автоматически переписывает такие повторения при загрузке сигнатур регулярных выражений для содержимого файла, нормализованных данных и нормализованных HTML-данных. Повторения, записанные точно как `(?:..){N}`, `(?:..){N,}` или `(?:..){N,M}`, переписываются в эквивалентные формы, которые компилируются в намного меньший размер (например, `(?:..){11060,}` становится `.{22120}(?:..)*`, а `(?:..){400,500}` становится `.{800}(?:..){0,100}`), всякий раз, когда N равно 256 или больше. Действуют некоторые ограничения:

- Переписываются только повторения именно `(?:..)`, и только когда 2N не превышает 65535 (в противном случае шаблон остаётся как есть и всё равно может не скомпилироваться).
- Уменьшается только обязательная часть повторения (N). Необязательная часть диапазона (M минус N) не уменьшается, поэтому диапазон, который допускает несколько тысяч необязательных байт, всё равно может не скомпилироваться.
- Сигнатуры имён файлов и любые другие регулярные выражения не переписываются.
- При написании новых сигнатур используйте `.{2N}` (а не `(?:..){N}`) для совпадения с последовательностью из N байт и `(?:..)*` для последовательности любой длины.
- Это поведение было проверено только на PHP 7.3 и выше (PHP 7.2 использует более старую версию PCRE).

---


### 7. <a name="SECTION7"></a>ИЗВЕСТНЫЕ ПРОБЛЕМЫ СОВМЕСТИМОСТИ

#### СОВМЕСТИМОСТЬ С АНТИВИРУСНЫМ ПРОГРАММНЫМ ОБЕСПЕЧЕНИЕМ

Известно, что проблемы совместимости между phpMussel и некоторыми поставщиками антивирусов иногда возникали в прошлом. Когда у меня будет время, я проверю последнюю доступную версию кодовой базы phpMussel с помощью VirusTotal и, если там будут выявлены какие-либо проблемы, отмечу их здесь.

Когда я последний раз проверял (2026.12.26), проблем не было.

Я не проверяю файлы сигнатур, документацию или другое периферийное содержимое. Файлы сигнатур всегда вызывают ложные срабатывания, когда другие антивирусные решения обнаруживают их. Поэтому я настоятельно рекомендую, если вы планируете установить phpMussel на компьютер, где уже существует другое антивирусное решение, внести в белый список файлы сигнатур phpMussel.

*Смотрите также: [Графики Совместимости](https://maikuolan.github.io/Compatibility-Charts/).*

---


### 8. <a name="SECTION8"></a>ЧАСТО ЗАДАВАЕМЫЕ ВОПРОСЫ (FAQ)

- [Как часто обновляются сигнатуры?](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [Я столкнулся с проблемой при использовании phpMussel, и я не знаю, что с этим делать! Пожалуйста, помогите!](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [Я хочу использовать phpMussel v3 с версией PHP ниже 7.2.0; вы можете помочь?](#user-content-MINIMUM_PHP_VERSION_V3)
- [Могу ли я использовать одну установку phpMussel для защиты нескольких доменов?](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [Я не хочу сам устанавливать это и настраивать его для работы с моим сайтом; могу я просто заплатить вам, чтобы вы сделали это для меня?](#user-content-PAY_YOU_TO_DO_IT)
- [Могу ли я нанять вас или любого из разработчиков этого проекта для частной работы?](#user-content-HIRE_FOR_PRIVATE_WORK)
- [Мне нужны модификации, настройка и т.д. от специалиста; вы можете помочь?](#user-content-SPECIALIST_MODIFICATIONS)
- [Я разработчик, веб-дизайнер или программист. Могу ли я принять или предложить работу, связанную с этим проектом?](#user-content-ACCEPT_OR_OFFER_WORK)
- [Я хочу внести свой вклад в проект; могу я сделать это?](#user-content-WANT_TO_CONTRIBUTE)
- [Как получить доступ к конкретным сведениям о файлах при их сканировании?](#user-content-SCAN_DEBUGGING)
- [Черные списки – Белые списки – Серые списки – Что это такое и как их использовать?](#user-content-BLACK_WHITE_GREY)
- [Что такое «PDO DSN»? Как я могу использовать PDO с phpMussel?](#user-content-HOW_TO_USE_PDO)
- [Моя функция загрузки асинхронна (например, использует ajax, ajaj, json и т.д.). Я не вижу специальных сообщений или предупреждений, когда загрузка заблокирована. В чем дело?](#user-content-AJAX_AJAJ_JSON)
- [Может ли phpMussel обнаружить EICAR?](#user-content-DETECT_EICAR)
- [Как phpMussel защищает себя при сканировании архивов и сжатых файлов?](#user-content-ARCHIVE_SAFEGUARDS)
- [Что phpMussel сканирует внутри документов PDF и документов Microsoft Office?](#user-content-PDF_OLE_SCANNING)

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>Как часто обновляются сигнатуры?

Частота обновления зависит от файлов сигнатур. Мы стараемся поддерживать файлы сигнатур в максимально актуальном состоянии, но поскольку у всех нас есть другие обязательства и личная жизнь вне проекта, а также поскольку мы не получаем материальной компенсации (т.е. оплаты) за наши усилия по проекту, точный график обновления не может быть гарантирован. В целом обновления происходят, когда есть время. Мы всегда рады помощи, если вы готовы её предложить.

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>Я столкнулся с проблемой при использовании phpMussel, и я не знаю, что с этим делать! Пожалуйста, помогите!

- Используете ли вы последнюю версию программного обеспечения? Используете ли вы последние версии ваших файлов сигнатур? Если на любой из этих двух вопросов ответ отрицательный, сначала попробуйте обновить всё и попытайтесь решить проблему. Если она сохраняется, продолжайте чтение.
- Вы проверили всю документацию? Если нет, сделайте это. Если проблема не может быть решена с помощью документации, продолжите чтение.
- Проверяли ли вы **[страницу «issues»](https://github.com/phpMussel/phpMussel/issues)**, чтобы узнать, не упоминалась ли эта проблема ранее? Если она уже упоминалась, проверьте, были ли там предложены какие-либо предложения, идеи и/или решения, и при необходимости следуйте им, чтобы попытаться решить проблему.
- Если проблема не решена, пожалуйста, обратитесь за помощью, создав новую «issue» на странице «issues».

#### <a name="MINIMUM_PHP_VERSION_V3"></a>Я хочу использовать phpMussel v3 с версией PHP ниже 7.2.0; вы можете помочь?

Нет. PHP≥7.2 является минимальным требованием для phpMussel v3.

*Смотрите также: [Графики Совместимости](https://maikuolan.github.io/Compatibility-Charts/).*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>Могу ли я использовать одну установку phpMussel для защиты нескольких доменов?

Да.

#### <a name="PAY_YOU_TO_DO_IT"></a>Я не хочу сам устанавливать это и настраивать его для работы с моим сайтом; могу я просто заплатить вам, чтобы вы сделали это для меня?

Может быть. Это рассматривается в каждом конкретном случае. Расскажите, что вам нужно, что вы предлагаете, и мы расскажем вам, можем ли мы помочь.

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>Могу ли я нанять вас или любого из разработчиков этого проекта для частной работы?

*См. выше.*

#### <a name="SPECIALIST_MODIFICATIONS"></a>Мне нужны модификации, настройка и т.д. от специалиста; вы можете помочь?

*См. выше.*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>Я разработчик, веб-дизайнер или программист. Могу ли я принять или предложить работу, связанную с этим проектом?

Да. Наша лицензия не запрещает это.

#### <a name="WANT_TO_CONTRIBUTE"></a>Я хочу внести свой вклад в проект; могу я сделать это?

Да. Вклады в проект очень приветствуются. Для получения дополнительной информации см. «CONTRIBUTING.md».

#### <a name="SCAN_DEBUGGING"></a>Как получить доступ к конкретным сведениям о файлах при их сканировании?

Вы можете сделать это, назначив массив для использования для этой цели, прежде чем указывать phpMussel для их сканирования.

В приведённом ниже примере для этой цели назначается `$Foo`. После сканирования `/путь/к/файлу/...` подробная информация о файлах, содержащихся в `/путь/к/файлу/...`, будет содержаться в `$Foo`.

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);

$Scanner->setScanDebugArray($Foo);

$Results = $Scanner->scan('/путь/к/файлу/...');

var_dump($Foo);
```

Массив многомерный: его элементы представляют каждый сканируемый файл, а подэлементы содержат данные об этих файлах. Эти подэлементы следующие:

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

*† - Не предоставляется кэшированными результатами (предоставляется только для новых результатов сканирования).*

*‡ - Предоставляется только при сканировании файлов PE.*

При необходимости этот массив можно уничтожить с помощью следующего:

```PHP
$Scanner->destroyScanDebugArray($Foo);
```

#### <a name="BLACK_WHITE_GREY"></a>Черные списки – Белые списки – Серые списки – Что это такое и как их использовать?

Термины обозначают разные вещи в разных контекстах. В phpMussel есть три контекста, в которых используются эти термины: ответ на размер файла, ответ на тип файла и серый список сигнатур.

Для достижения нужного результата при минимальных затратах на обработку есть несколько простых вещей, которые phpMussel может проверить до фактического сканирования файлов, таких как размер, имя и расширение файла. Например, если файл слишком велик или если его расширение указывает на тип файла, который мы всё равно не хотим разрешать на наших веб-сайтах, мы можем немедленно пометить файл, не сканируя его.

Ответ на размер файла: так phpMussel реагирует, когда файл превышает указанный предел. Никакие фактические списки при этом не задействованы, но файл может считаться фактически занесённым в черный, белый или серый список в зависимости от его размера. Существуют две отдельные необязательные директивы конфигурации для указания предела и желаемого ответа соответственно.

Ответ на тип файла: так phpMussel реагирует на расширение файла. Существуют три отдельные необязательные директивы конфигурации, позволяющие явно указать, какие расширения должны быть занесены в черный, белый или серый список. Файл может считаться фактически занесённым в черный, белый или серый список, если его расширение соответствует любому из указанных расширений соответственно.

В этих двух контекстах включение в белый список означает, что файл не следует сканировать или помечать; включение в черный список означает, что его следует пометить (и поэтому сканировать его не нужно); включение в серый список означает, что требуется дальнейший анализ, чтобы определить, следует ли его пометить (то есть его нужно просканировать).

Серый список сигнатур: это список сигнатур, которые следует по существу игнорировать (это кратко упоминается ранее в документации). Когда срабатывает сигнатура из серого списка, phpMussel продолжает работать со своими сигнатурами и не предпринимает никаких особых действий в отношении такой сигнатуры. Черного списка сигнатур нет, потому что подразумеваемое поведение в любом случае является обычным поведением для сработавших сигнатур, а белого списка сигнатур нет, потому что подразумеваемое поведение не имело бы смысла с учетом того, как работает phpMussel и какие возможности уже существуют.

Серый список полезен, если вам нужно устранить проблемы, вызванные конкретной сигнатурой, без отключения или удаления всего файла сигнатур.

#### <a name="HOW_TO_USE_PDO"></a>Что такое «PDO DSN»? Как я могу использовать PDO с phpMussel?

«PDO» является акроним для «[PHP Data Objects](https://www.php.net/manual/ru/intro.pdo.php)» (объектов данных PHP). Он предоставляет интерфейс для PHP, чтобы иметь возможность подключаться к некоторым системам баз данных, обычно используемым различными приложениями PHP.

«DSN» является акроним для «[data source name](https://en.wikipedia.org/wiki/Data_source_name)» (имени источника данных). «PDO DSN» описывает, как PDO должен подключаться к базе данных.

phpMussel предоставляет возможность использовать PDO для целей кэширования. Чтобы это работало должным образом, вам необходимо соответствующим образом настроить phpMussel (включив PDO), создать новую базу данных для использования с phpMussel (если у вас ещё нет подходящей базы данных) и создать в вашей базе данных новую таблицу в соответствии со структурой, описанной ниже.

Когда соединение с базой данных успешно, но необходимая таблица не существует, phpMussel попытается создать её автоматически. Однако это поведение не было тщательно проверено, и успех не может быть гарантирован.

Это, конечно, применимо, только если вы действительно хотите, чтобы phpMussel использовал PDO. Если вы достаточно довольны тем, что phpMussel использует кэширование в плоских файлах (в соответствии с его конфигурацией по умолчанию) или любые другие предоставляемые варианты кэширования, вам не нужно беспокоиться о настройке баз данных, таблиц, и т.д.

Структура, описанная ниже, использует «phpmussel» в имени базы данных, но вы можете использовать любое имя, которое вы хотите для своей базы данных, при условии, что это же имя указано в конфигурации DSN.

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

Директива конфигурации phpMussel `pdo_dsn` должна быть настроена, как описано ниже.

```
Согласно базе данных драйвер используется...
├─4d (Предупреждение: экспериментально, не проверено, не рекомендуется!)
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └Хост, с которым нужно связаться, чтобы найти базу данных.
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └Имя базы данных для
│                │              │             использования.
│                │              │
│                │              └Номер порта для подключения к хосту.
│                │
│                └Хост, с которым нужно связаться, чтобы найти базу данных.
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └Имя базы данных для использования.
│    │          │
│    │          └Хост, с которым нужно связаться, чтобы найти базу данных.
│    │
│    └Возможные значения: «mssql», «sybase», «dblib».
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├Может быть путем к файлу локальной базы данных.
│                    │
│                    ├Может соединиться с хостом и номером порта.
│                    │
│                    └Вам следует обратиться к документации Firebird, если вы
│                     хотите использовать это.
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └Каталогизированная база данных для связи.
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └Каталогизированная база данных для связи.
├─mysql (Наиболее рекомендуется!)
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └Номер порта для подключения к
│                 │            │               хосту.
│                 │            │
│                 │            └Хост, с которым нужно связаться, чтобы найти
│                 │             базу данных.
│                 │
│                 └Имя базы данных для использования.
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├Может ссылаться на конкретную каталогизированную базу данных.
│               │
│               ├Может соединиться с хостом и номером порта.
│               │
│               └Вам следует обратиться к документации Oracle, если хотите
│                использовать это.
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├Может ссылаться на конкретную каталогизированную базу данных.
│         │
│         ├Может соединиться с хостом и номером порта.
│         │
│         └Вам следует обратиться к документации ODBC/DB2, если хотите
│          использовать это.
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └Имя базы данных для использования.
│               │              │
│               │              └Номер порта для подключения к хосту.
│               │
│               └Хост, с которым нужно связаться, чтобы найти базу данных.
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └Путь к файлу локальной базы данных для использования.
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └Имя базы данных для использования.
                   │         │
                   │         └Номер порта для подключения к хосту.
                   │
                   └Хост, с которым нужно связаться, чтобы найти базу данных.
```

Если вы не уверены, что использовать для какой-либо конкретной части вашего DSN, попробуйте сначала выяснить, работает ли она как есть, ничего не меняя.

Обратите внимание, что `pdo_username` и `pdo_password` должны совпадать с именем пользователя и паролем, которые вы выбрали для своей базы данных.

#### <a name="AJAX_AJAJ_JSON"></a>Моя функция загрузки асинхронна (например, использует ajax, ajaj, json и т.д.). Я не вижу специальных сообщений или предупреждений, когда загрузка заблокирована. В чем дело?

Это нормально. Стандартная страница phpMussel «Загрузка Отказана» отдаётся как HTML, чего должно быть достаточно для типичных синхронных запросов, но этого, вероятно, будет недостаточно, если ваша функция загрузки ожидает чего-то другого. Если ваша функция загрузки асинхронна или ожидает, что состояние загрузки будет передаваться асинхронно, есть несколько вещей, которые вы можете попробовать, чтобы phpMussel соответствовал возможностям вашей функции загрузки.

1. Создайте собственный шаблон вывода, чтобы возвращать что-то кроме HTML.
2. Создайте собственный плагин, позволяющий полностью обойти стандартную страницу «Загрузка Отказана» и сделать так, чтобы ваша функция загрузки выполняла что-то ещё, когда загрузка заблокирована (обработчик загрузки предоставляет некоторые точки расширения, которые могут быть полезны для этого).
3. Полностью отключите обработчик загрузки и просто вызовите phpMussel API из вашей функции загрузки.

#### <a name="DETECT_EICAR"></a>Может ли phpMussel обнаружить EICAR?

Да. Сигнатуры для обнаружения EICAR включены в «файл сигнатур стандартных регулярных выражений phpMussel» (`phpmussel_regex.db`). Пока этот файл сигнатур установлен и активирован, phpMussel должен уметь обнаруживать EICAR. Поскольку база данных ClamAV также включает множество сигнатур специально для обнаружения EICAR, ClamAV может легко обнаружить EICAR, но поскольку phpMussel использует только сокращенное подмножество сигнатур, предоставляемых ClamAV, их может быть недостаточно, чтобы phpMussel обнаружил EICAR. Возможность его обнаружения также может зависеть от вашей точной конфигурации.

#### <a name="ARCHIVE_SAFEGUARDS"></a>Как phpMussel защищает себя при сканировании архивов и сжатых файлов?

Архивы и сжатые файлы могут использоваться для сокрытия вредоносного содержимого, а также для атаки на сам сканер (например, с помощью очень маленького файла, который разворачивается в огромный объём данных, с помощью архивов, вложенных в архивы до абсурдной глубины, или с помощью архива, содержащего собственную копию). phpMussel применяет против этого несколько мер защиты:

- **Глубина рекурсии:** Архивы внутри архивов сканируются только до глубины, указанной в `max_recursion` (по умолчанию — 3). Всё, что вложено глубже, обнаруживается как «Recursion depth limit exceeded».
- **Квины:** В контексте архивов «квин» — это архив или сжатый файл, который содержит точную копию самого себя (или любого архива, который его содержит), что заставило бы сканер, рекурсивно распаковывающий архивы, работать до исчерпания ресурсов. Они обнаруживаются как «Quine» и далее не распаковываются.
- **Ограничения размера:** Директивы `max_decompressed_entry_size` и `max_decompressed_total_size` ограничивают, насколько большим может стать распакованное содержимое. Содержимое сверх ограничений обрезается (то, что в пределах ограничений, всё ещё сканируется), а сканирование помечается как частичное (см. [API сканера](#user-content-SECTION3)). Ограничения автоматически уменьшаются, когда в PHP доступно мало памяти.
- **Количество файлов:** Директива `max_files_in_archives` ограничивает количество файлов, которые будут просканированы из одного архива (по умолчанию ограничения нет).
- **Слои и время:** Сжатые данные внутри сжатых данных (например, файл GZ, содержащий файл BZ, содержащий...) распаковываются максимум до 16 слоёв, а распаковка сжатых файлов подчиняется бюджету времени (одна треть от `max_execution_time` в PHP, когда PHP ограничивает время выполнения, в противном случае 30 секунд).
- **Шифрование:** Поскольку содержимое зашифрованных архивов (и других зашифрованных контейнеров, таких как PDF-документы и документы Microsoft Office, защищённые паролем) не может быть просканировано, директиву `block_encrypted_archives` можно использовать для их блокировки.

Большинство форматов распаковываются собственным кодом phpMussel, но некоторые зависят от расширений PHP (ZIP — от `zip`, RAR — от `rar`, LZF — от `lzf` и BZ — от `bz2`; некоторые форматы используют `zlib` для содержимого, сжатого deflate). Когда расширение отсутствует, всё, что от него зависит, не может быть распаковано.

#### <a name="PDF_OLE_SCANNING"></a>Что phpMussel сканирует внутри документов PDF и документов Microsoft Office?

Каждый файл сначала сканируется целиком. Этого достаточно для содержимого, которое хранится как есть, но не для содержимого, которое хранится в преобразованном виде (например, сжатом), которое сигнатуры не могут увидеть без предварительного декодирования. Поэтому для документов PDF и составных файлов OLE (двоичный формат, используемый устаревшими документами Microsoft Office, такими как DOC, XLS и PPT, и частями макросов `vbaProject.bin` внутри современных документов Office) phpMussel декодирует такое содержимое и также сканирует его, обращаясь с ним примерно так же, как с содержимым архива:

- **Документы PDF:**
  - Встроенные файлы (сканируются под их настоящими именами и, если они сами являются архивами или документами, сканируются в свою очередь).
  - JavaScript.
  - Декодированное содержимое потоков объектов, поскольку сжатие иначе скрывает от сигнатур такие вещи, как действия запуска и открытия.
  - Данным перекрёстных ссылок документа не доверяют (они часто повреждены или подделаны во вредоносных файлах). Вместо этого просматривается каждый объект, найденный в файле, включая заменённые ревизии, оставшиеся после инкрементальных обновлений.
- **Составные файлы OLE:**
  - Исходный код макросов VBA (который хранится в сжатом виде и распаковывается для сканирования).
  - Объекты, встроенные в документ (например, файлы, встроенные в документы Word или Excel, и встроенные объекты презентаций PowerPoint), которые, в свою очередь, сканируются, включая любые макросы внутри них.
  - Современные документы Office (DOCX, XLSX, PPTX и так далее) и файлы OpenDocument являются ZIP-архивами и сканируются как таковые, включая любые части макросов внутри них.

Применяются те же ограничения, что и для архивов: директивы `max_decompressed_entry_size` и `max_decompressed_total_size` ограничивают объём декодируемого содержимого (содержимое сверх ограничений обрезается, а сканирование помечается как частичное), количество записей, предоставляемых из одного документа PDF, ограничено, а зашифрованные документы PDF и документы Office блокируются, когда включена директива `block_encrypted_archives` (в противном случае сканирование помечается как частичное, поскольку зашифрованное содержимое не может быть просканировано). См. [API сканера](#user-content-SECTION3), чтобы узнать, как сообщается о частичных сканированиях.

---


### 9. <a name="SECTION9"></a>ЛЕГАЛЬНАЯ ИНФОРМАЦИЯ

#### 9.0 ПРЕАМБУЛА РАЗДЕЛА

Этот раздел документации предназначен для описания возможных юридических соображений, касающихся использования и реализации пакета, и предоставления некоторой базовой связанной информации. Это может быть важно для некоторых пользователей в качестве средства обеспечения соответствия любым юридическим требованиям, которые могут существовать в странах, в которых они работают, и некоторым пользователям, возможно, придется корректировать свои политики веб-сайта в соответствии с этой информацией.

Прежде всего, поймите, что я (автор пакета) не являюсь квалифицированным юристом какого-либо рода. Поэтому я не имею права давать юридические консультации. Кроме того, в некоторых случаях, точные законодательные требования могут различаться между различными странами и юрисдикциями, и эти различные юридические требования могут иногда противоречить друг другу (как, например, в случае стран, которые поддерживают права на [неприкосновенность частной жизни](https://ru.wikipedia.org/wiki/%D0%9D%D0%B5%D0%BF%D1%80%D0%B8%D0%BA%D0%BE%D1%81%D0%BD%D0%BE%D0%B2%D0%B5%D0%BD%D0%BD%D0%BE%D1%81%D1%82%D1%8C_%D1%87%D0%B0%D1%81%D1%82%D0%BD%D0%BE%D0%B9_%D0%B6%D0%B8%D0%B7%D0%BD%D0%B8), и [право быть забытым](https://ru.wikipedia.org/wiki/%D0%9F%D1%80%D0%B0%D0%B2%D0%BE_%D0%BD%D0%B0_%D0%B7%D0%B0%D0%B1%D0%B2%D0%B5%D0%BD%D0%B8%D0%B5), по сравнению с странами, которые предпочитают [расширенное хранение данных](https://ru.wikipedia.org/wiki/%D0%97%D0%B0%D0%BA%D0%BE%D0%BD_%D0%AF%D1%80%D0%BE%D0%B2%D0%BE%D0%B9)). Учтите также, что доступ к пакету не ограничивается конкретными странами или юрисдикциями, и, следовательно, база пользователей пакета, вероятно, будет географически разнообразной. С учётом этих моментов я не могу утверждать, что это означает быть «юридически совместимым» для всех пользователей, во всех отношениях. Однако я надеюсь, что приведенная здесь информация поможет вам самим принять решение о том, что вы должны сделать, чтобы оставаться юридически совместимым в контексте пакета. Если у вас есть какие-либо сомнения относительно информации, или если вам нужна дополнительная помощь и рекомендации с юридической точки зрения, я бы рекомендовал обратиться к квалифицированному юристу.

#### 9.1 ОТВЕТСТВЕННОСТЬ

Как уже указано в лицензии на пакет, пакет предоставляется без каких-либо гарантий. Это включает (но не ограничивается) всю сферу ответственности. Пакет предоставляется вам для удобства, в надежде, что он будет полезен и принесет вам определенную пользу. Однако, используете ли вы пакет или реализуете его, это ваш собственный выбор. Вы не обязаны использовать или внедрять пакет, но когда вы это делаете, вы несете ответственность за это решение. Ни я, ни другие участники проекта не несем юридической ответственности за последствия решений, которые вы принимаете, независимо от того, являются ли они прямыми, косвенными, подразумеваемыми или иными.

#### 9.2 ТРЕТЬИ ЛИЦА

В зависимости от его точной конфигурации и реализации пакет может в некоторых случаях передавать информацию третьим лицам и обмениваться ею с ними. Эта информация может быть определена как «[персональные данные](https://ru.wikipedia.org/wiki/%D0%9F%D0%B5%D1%80%D1%81%D0%BE%D0%BD%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5_%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5)» (PII/ПИИ) в некоторых контекстах и в некоторых юрисдикциях.

Как эта информация может использоваться этими третьими лицами, зависит от различных политик, установленных этими третьими лицами, и выходит за рамки этой документации. Однако, во всех таких случаях обмен информацией с этими третьими лицами может быть отключен. Во всех таких случаях, если вы решите включить его, вы несете ответственность за исследование любых проблем, которые могут возникнуть в отношении конфиденциальности, безопасности и использования PII/ПИИ этими третьими лицами. Если существуют какие-либо сомнения, или если вы неудовлетворены действиями этих третьих лиц в отношении PII/ПИИ, лучше всего отключить весь обмен информацией с этими третьими лицами.

В целях прозрачности ниже описано, какая информация передаётся и кому.

##### 9.2.1 СКАНЕР URL

URL-адреса, найденные в загружаемых файлах, могут быть переданы API Google Safe Browsing, в зависимости от того, как настроен пакет. Для правильной работы API Google Safe Browsing требует ключей API, поэтому по умолчанию он отключен.

*Соответствующие директивы конфигурации:*
- `urlscanner` -> `google_api_key`

##### 9.2.2 VIRUS TOTAL

Когда phpMussel сканирует загружаемый файл, хэши этих файлов могут передаваться в API VirusTotal в зависимости от конфигурации пакета. В будущем также планируется возможность передачи файлов целиком, но в настоящее время эта функция пакетом не поддерживается. Для работы API VirusTotal требуется ключ API, поэтому по умолчанию он отключен.

Информация (включая файлы и связанные с ними метаданные), передаваемая в VirusTotal, также может передаваться их партнёрам, аффилированным лицам и другим в исследовательских целях. Это более подробно описано в их политике конфиденциальности.

*См.: [Privacy Policy &ndash; VirusTotal](https://support.virustotal.com/hc/en-us/articles/115002168385-Privacy-Policy).*

*Соответствующие директивы конфигурации:*
- `virustotal` -> `vt_public_api_key`

#### 9.3 ЖУРНАЛИРОВАНИЕ

Журналирование (альтернативно: регистрация, логирование) — это важная часть phpMussel по ряду причин. Без журналирования может быть трудно диагностировать ложные срабатывания, точно определить, насколько эффективен phpMussel в любом конкретном контексте, а также понять, где могут быть его недостатки и какие изменения могут потребоваться в его конфигурации или сигнатурах, чтобы он продолжал работать как задумано. Однако журналирование может быть нежелательно для некоторых пользователей и остаётся полностью необязательным. В phpMussel журналирование отключено по умолчанию. Чтобы включить его, phpMussel должен быть настроен соответствующим образом.

Кроме того, то, разрешено ли ведение журнала законом и в какой степени (например, какие типы информации могут регистрироваться, как долго и при каких обстоятельствах), может зависеть от юрисдикции и контекста, в котором реализуется phpMussel (например, действуете ли вы как физическое или юридическое лицо, на коммерческой или некоммерческой основе). Поэтому вам может быть полезно внимательно прочитать этот раздел.

phpMussel может выполнять несколько типов ведения журнала. Различные типы ведения журнала включают различные типы информации по разным причинам.

##### 9.3.0 ЖУРНАЛ СКАНИРОВАНИЯ

Когда включено в конфигурации пакета, phpMussel хранит журналы файлов, которые он сканирует. Этот тип ведения журнала доступен в двух разных форматах:
- Человекочитаемые лог-файлы.
- Сериализованные лог-файлы.

Записи в человекочитаемые лог-файлы обычно выглядят примерно так (в качестве примера):

```
Sun, 19 Jul 2020 13:33:31 +0800 Начало работы.
→ Проверяю «ascii_standard_testfile.txt».
─→ Обнаружено phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)!
Sun, 19 Jul 2020 13:33:31 +0800 Готово.
```

Запись журнала сканирования обычно включает следующую информацию:
- Дата и время сканирования файла.
- Имя сканируемого файла.
- Что было обнаружено в файле (если что-то было обнаружено).

*Соответствующие директивы конфигурации:*
- `general` -> `scan_log`
- `general` -> `scan_log_serialized`

Когда эти директивы остаются пустыми, этот тип ведения журнала останется отключенным.

##### 9.3.1 ЖУРНАЛ ЗАГРУЗОК

Когда включено в конфигурации пакета, phpMussel сохраняет журналы заблокированных загрузок.

*Например:*

```
Дата: Sun, 19 Jul 2020 13:33:31 +0800
IP-адрес: 127.0.0.x
== Результаты сканирования (почему помечены) ==
Обнаружено phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)!
== Реконструкция хэш-сигнатур ==
dcacac499064454218823fbabff7e09b5b011c0c877ee6f215f35bffb195b6e9:654:ascii_standard_testfile.txt
Помещен на карантин в «1595142388-2e017ea9ac1478e45dc15794a1fc18c0.qfu».
```

Эти записи журнала обычно включают следующую информацию:
- Дата и время, когда загрузка была заблокирована.
- IP-адрес, из которого произошла загрузка.
- Причина, по которой файл был заблокирован (что было обнаружено).
- Имя заблокированного файла.
- Контрольная сумма и размер заблокированного файла.
- Был ли файл помещен в карантин и под каким внутренним именем.

*Соответствующие директивы конфигурации:*
- `web` -> `uploads_log`

##### 9.3.2 ЖУРНАЛ ФРОНТЕНДА

Этот тип ведения журнала связан с попытками входа в фронтенд и возникает только тогда, когда пользователь пытается войти в фронтенд (при условии, что фронтенд включен).

Эти записи журнала содержат IP-адрес пользователя, пытающегося войти в систему, дату и время совершения попытки, и результаты попытки (успешный вход в систему или неудачная попытка входа). Обычно они выглядят примерно так (в качестве примера):

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - Вошли в систему.
```

*Соответствующие директивы конфигурации:*
- `general` -> `frontend_log`

##### 9.3.3 ВРАЩЕНИЕ ЖУРНАЛА

Возможно, вы захотите очистить журналы через определенный промежуток времени или, возможно, потребуется сделать это по закону (то есть, количество времени, которое законно допустимо для вас сохранять журналы, может быть ограничено законом). Вы можете достичь этого, включив маркеры даты/времени в имена ваших файлов журналов в соответствии с настройками вашего пакета (например, `{yyyy}-{mm}-{dd}.log`), и затем разрешить вращение журнала (вращение журнала позволяет выполнять некоторые действия с лог-файлами при превышении указанных пределов).

Например: если бы по закону мне требовалось удалять журналы через 30 дней, я мог бы указать `{dd}.log` в именах моих лог-файлов (`{dd}` представляет дни), установить значение `log_rotation_limit` равным 30 и установить значение `log_rotation_action` в `Delete`.

И наоборот, если вам необходимо сохранять журналы в течение длительного периода времени, вы можете либо не использовать поворот журнала вообще, либо вы можете установить значение `log_rotation_action` в `Archive`, чтобы сжать лог-файлы, тем самым уменьшив общий объем занимаемого ими дискового пространства.

*Соответствующие директивы конфигурации:*
- `general` -> `log_rotation_limit`
- `general` -> `log_rotation_action`

##### 9.3.4 УСЕЧЕНИЕ ЖУРНАЛА

Также возможно обрезать отдельные лог-файлы, если они превышают определенный размер, если это то, что вы хотите/нуждаетесь сделать.

*Соответствующие директивы конфигурации:*
- `general` -> `truncate`

##### 9.3.5 ПСЕВДОНИМИЗАЦИЯ IP-АДРЕСА

Во-первых, если вы не знакомы с термином, «псевдонимизация» — это обработка персональных данных таким образом, что их больше нельзя отнести к конкретному субъекту данных без дополнительной информации, при условии, что такая дополнительная информация хранится отдельно и подлежит техническим и организационным мерам, обеспечивающим невозможность отнести персональные данные к какому-либо физическому лицу.

В некоторых случаях вам может быть юридически предписано анонимизировать или псевдонимизировать любые PII/ПИИ, которые собираются, обрабатываются или хранятся. Хотя эта концепция существует уже довольно давно, GDPR/DSGVO особо упоминает и специально поощряет «псевдонимизацию».

phpMussel может псевдонимизировать IP-адреса при записи в журналы, если это то, что вам нужно или хотелось бы сделать. Когда phpMussel псевдонимизирует IP-адреса при записи в журналы, последний октет IPv4-адресов и всё после второй части IPv6-адресов представляются символом «x» (фактически округляя IPv4-адреса до начального адреса 24-й подсети, к которой они относятся, а IPv6-адреса — до начального адреса 32-й подсети, к которой они относятся).

*Соответствующие директивы конфигурации:*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 СТАТИСТИКА

phpMussel по желанию может отслеживать статистику, такую как общее количество файлов, отсканированных и заблокированных с определенного момента времени. Эта функция отключена по умолчанию, но можно включить с помощью конфигурации пакета. Тип отслеживаемой информации не должен рассматриваться как PII/ПИИ.

*Соответствующие директивы конфигурации:*
- `general` -> `statistics`

##### 9.3.7 ШИФРОВАНИЕ

phpMussel не шифрует свой кэш или какую-либо информацию журнала. [Шифрование](https://ru.wikipedia.org/wiki/%D0%A8%D0%B8%D1%84%D1%80%D0%BE%D0%B2%D0%B0%D0%BD%D0%B8%D0%B5) кэша и журналов может быть введено в будущем, но в настоящее время нет конкретных планов. Если вы обеспокоены тем, что несанкционированные третьи лица получают доступ к частям phpMussel, которые могут содержать PII/ПИИ или конфиденциальную информацию, такую как ее кэш или журналы, я бы рекомендовал не устанавливать phpMussel в общедоступном месте (например, установить phpMussel за пределами стандартного каталога `public_html` или его эквивалента, доступного большинству стандартных веб-серверов) и рекомендую установить соответствующие ограничительные права доступа для каталога установки. Если этого недостаточно для решения ваших проблем, настройте phpMussel таким образом, чтобы типы информации, вызывающие у вас опасения, не собирались и не регистрировались вовсе (например, путем отключения ведения журнала).

#### 9.4 КУКИ

Когда пользователь успешно входит в фронтенд, phpMussel устанавливает [куки](https://ru.wikipedia.org/wiki/Cookie), чтобы иметь возможность запоминать пользователя для последующих запросов (то есть куки используются для аутентификации пользователя в сеансе фронтенда). На странице входа в систему предупреждение о куки отображается на видном месте и сообщает пользователю, что куки будет установлен, если он выполнит соответствующее действие. Куки не устанавливаются ни в каком другом месте кодовой базы.

#### 9.5 МАРКЕТИНГ И РЕКЛАМА

phpMussel не собирает и не обрабатывает какую-либо информацию для маркетинговых или рекламных целей и не продает и не извлекает прибыль из какой-либо собранной или зарегистрированной информации. phpMussel не является коммерческим предприятием и не имеет отношения к каким-либо коммерческим интересам, поэтому делать это не имеет смысла. Это было так с самого начала проекта и остается так и сегодня. Кроме того, это было бы контрпродуктивно для духа и намеченной цели проекта в целом, и до тех пор, пока я продолжаю поддерживать проект, этого никогда не произойдёт.

#### 9.6 ПОЛИТИКА КОНФИДЕНЦИАЛЬНОСТИ

В некоторых случаях вам может быть юридически необходимо четко отображать ссылку на вашу политику конфиденциальности на всех страницах и разделах вашего сайта. Это может быть важно как средство обеспечения того, чтобы пользователи были хорошо информированы о ваших точных правилах конфиденциальности, типах PII/ПИИ, которые вы собираете, и о том, как вы собираетесь их использовать. Чтобы иметь возможность включить такую ссылку на странице phpMussel «Загрузка Отказана», предоставляется директива конфигурации для указания URL-адреса вашей политики конфиденциальности.

*Соответствующие директивы конфигурации:*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO

«Общий регламент по защите данных» (GDPR) — это регламент Европейского Союза, вступивший в силу 25 мая 2018 года. Основная цель регламента — дать гражданам и жителям ЕС контроль над их личными данными и унифицировать регулирование в ЕС в области конфиденциальности и персональных данных.

Регламент содержит конкретные положения, касающиеся обработки «[лично идентифицируемой информации](https://ru.wikipedia.org/wiki/%D0%9F%D0%B5%D1%80%D1%81%D0%BE%D0%BD%D0%B0%D0%BB%D1%8C%D0%BD%D1%8B%D0%B5_%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D0%B5)» (PII/ПИИ) любых «субъектов данных» (любого идентифицированного или идентифицируемого физического лица) из ЕС или на его территории. Чтобы соответствовать регламенту, «предприятия» (в определении регламента) и любые соответствующие системы и процессы должны по умолчанию реализовать «конфиденциальность по дизайну», должны использовать максимально строгие настройки конфиденциальности, должны обеспечивать необходимые гарантии для любой хранимой или обрабатываемой информации (включая, но не ограничиваясь, внедрением псевдонимизации или полной анонимизации данных), должны ясно и недвусмысленно заявлять, какие типы данных они собирают, как они их обрабатывают, с какой целью, как долго хранят и передают ли они эти данные третьим лицам, какие типы данных передаются третьим лицам, каким образом, зачем и т.д.

Данные не могут обрабатываться, если для этого нет законного основания в соответствии с определением регламента. Как правило, это означает, что обработка данных субъекта данных на законном основании должна осуществляться в соответствии с юридическими обязательствами или только после получения от субъекта данных явного, осведомлённого и недвусмысленного согласия.

Поскольку аспекты регламента могут со временем меняться, чтобы избежать распространения устаревшей информации, лучше узнать о регламенте из авторитетного источника, а не просто включать соответствующую информацию в документацию к пакету (которая в конечном итоге может устареть по мере развития регламента).

Некоторые рекомендуемые ресурсы для получения дополнительной информации:
- [GDPR — новые правила обработки персональных данных в Европе для международного IT-рынка](https://habr.com/en/companies/digitalrightscenter/articles/344064/)
- [Общий регламент по защите данных](https://ru.wikipedia.org/wiki/%D0%9E%D0%B1%D1%89%D0%B8%D0%B9_%D1%80%D0%B5%D0%B3%D0%BB%D0%B0%D0%BC%D0%B5%D0%BD%D1%82_%D0%BF%D0%BE_%D0%B7%D0%B0%D1%89%D0%B8%D1%82%D0%B5_%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85)
- [REGULATION (EU) 2016/679 OF THE EUROPEAN PARLIAMENT AND OF THE COUNCIL](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=celex:32016R0679)

---


Последнее обновление: 2 января 2027 г. (2027.01.02).
