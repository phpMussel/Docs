## Documentation pour phpMussel v3 (Français).

### Contenu
- 1. [PRÉAMBULE](#user-content-SECTION1)
- 2. [COMMENT INSTALLER](#user-content-SECTION2)
- 3. [COMMENT UTILISER](#user-content-SECTION3)
- 4. [EXTENSION DE PHPMUSSEL](#user-content-SECTION4)
- 5. [OPTIONS DE CONFIGURATION](#user-content-SECTION5)
- 6. [FORMATS DE SIGNATURES](#user-content-SECTION6)
- 7. [PROBLÈMES DE COMPATIBILITÉ CONNUS](#user-content-SECTION7)
- 8. [QUESTIONS FRÉQUEMMENT POSÉES (FAQ)](#user-content-SECTION8)
- 9. [INFORMATION LÉGALE](#user-content-SECTION9)

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project change, it doesn't make sense for me to spend money on translations. Because I'm the sole author/developer/maintainer for the project and I'm not a polyglot, any translations I produce are very likely to contain errors. Unfortunately, that isn't likely to change. If you find any such errors, your help in correcting them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too difficult to work with, please refer to the original English source. If a translation is incomprehensible beyond repair, let me know which, and I can delete it. If you're not sure how to create a pull request, please ask; I can help.*

---


### 1. <a name="SECTION1"></a>PRÉAMBULE

Merci d'utiliser phpMussel, un script PHP conçu pour détecter les chevaux de Troie, les virus, les logiciels malveillants et d'autres menaces dans les fichiers téléchargés sur votre système, partout où le script est intégré, sur la base des signatures de ClamAV et d'autres sources.

[PHPMUSSEL](https://phpmussel.github.io/) COPYRIGHT 2013 et au-delà GNU/GPLv2 par [Caleb M (Maikuolan)](https://github.com/Maikuolan).

Ce script est un logiciel libre ; vous pouvez le redistribuer et/ou le modifier selon les termes de la GNU General Public License telle que publiée par la Free Software Foundation ; soit la version 2 de la Licence, ou (à votre choix) toute version ultérieure. Ce script est distribué dans l'espoir qu'il sera utile, mais SANS AUCUNE GARANTIE, sans même la garantie implicite de COMMERCIALISATION ou D'ADAPTATION À UN USAGE PARTICULIER. Voir la GNU General Public License pour plus de détails ; elle se trouve dans le fichier `LICENSE.txt` et est également disponible à partir de :
- <https://www.gnu.org/licenses/>.
- <https://opensource.org/licenses/>.

Un grand merci à [ClamAV](https://www.clamav.net/) pour avoir inspiré le projet et pour les signatures que ce script utilise, sans lesquelles le script n'existerait probablement pas ou, au mieux, aurait une valeur très limitée.

Un grand merci à GitHub et Bitbucket pour l'hébergement des fichiers du projet, ainsi qu'aux sources supplémentaires d'un certain nombre de signatures utilisées par phpMussel : [PhishTank](https://www.phishtank.com/), [NLNetLabs](https://nlnetlabs.nl/), [Malware.Expert](https://malware.expert/) et d'autres ; et merci à tous ceux qui soutiennent le projet, à toute autre personne que j'aurais pu oublier de mentionner, et à vous, pour l'utilisation de ce script.

---


### 2. <a name="SECTION2"></a>COMMENT INSTALLER

#### 2.0 INSTALLATION AVEC COMPOSER

La méthode recommandée pour installer phpMussel v3 est d'utiliser Composer.

Pour plus de commodité, vous pouvez installer les dépendances phpMussel les plus courantes via l'ancien dépôt phpMussel principal :

`composer require phpmussel/phpmussel`

Sinon, vous pouvez choisir les dépendances dont vous avez besoin pour votre implémentation. Il est possible que vous ne vouliez que certaines dépendances et que vous n'ayez pas besoin de tout.

Pour faire quoi que ce soit avec phpMussel, vous aurez besoin de la base de code principale de phpMussel :

`composer require phpmussel/core`

Fournit une interface d'administration (front-end) pour phpMussel :

`composer require phpmussel/frontend`

Fournit l'analyse automatique des fichiers téléchargés pour votre site web :

`composer require phpmussel/web`

Fournit la possibilité d'utiliser phpMussel comme une application interactive en mode CLI :

`composer require phpmussel/cli`

Fournit un pont entre phpMussel et PHPMailer, permettant à phpMussel d'utiliser PHPMailer pour l'authentification à deux facteurs, les notifications par e-mail des téléchargements de fichiers bloqués, etc. :

`composer require phpmussel/phpmailer`

Pour que phpMussel puisse détecter quoi que ce soit, vous devrez installer des signatures. Il n'existe pas de paquet spécifique pour cela. Pour installer des signatures, reportez-vous à la section suivante de ce document.

Sinon, si vous ne souhaitez pas utiliser Composer, vous pouvez télécharger des fichiers ZIP préemballés à partir d'ici :

https://github.com/phpMussel/Examples

Les fichiers ZIP préemballés contiennent toutes les dépendances mentionnées ci-dessus, ainsi que tous les fichiers de signature phpMussel standard et des exemples montrant comment utiliser phpMussel dans votre implémentation.

#### <a name="INSTALLING_SIGNATURES"></a>2.1 INSTALLATION DES SIGNATURES

Des signatures sont nécessaires pour que phpMussel détecte des menaces spécifiques. Il existe deux méthodes principales pour installer des signatures :

1. Générer des signatures à l'aide de « SigTool » et les installer manuellement.
2. Télécharger les signatures de « phpMussel/Signatures » ou de « phpMussel/Examples » et les installer manuellement.

##### 2.1.0 Générer des signatures à l'aide de « SigTool » et les installer manuellement

*Voir : [Documentation de SigTool](https://github.com/phpMussel/SigTool#documentation).*

*À noter également : SigTool ne traite que les signatures de ClamAV. Pour obtenir des signatures d'autres sources, telles que celles écrites spécifiquement pour phpMussel, y compris les signatures nécessaires pour détecter les échantillons de test de phpMussel, vous devrez compléter cette méthode par l'une des autres méthodes mentionnées ici.*

##### 2.1.1 Télécharger les signatures de « phpMussel/Signatures » ou de « phpMussel/Examples » et les installer manuellement

Tout d'abord, rendez-vous sur [phpMussel/Signatures](https://github.com/phpMussel/Signatures). Le dépôt contient plusieurs fichiers de signature compressés GZ. Téléchargez les fichiers dont vous avez besoin, décompressez-les et copiez-les dans le répertoire des signatures de votre installation.

Sinon, téléchargez le fichier ZIP le plus récent de [phpMussel/Examples](https://github.com/phpMussel/Examples). Vous pouvez ensuite copier les signatures de cette archive dans votre installation.

---


### 3. <a name="SECTION3"></a>COMMENT UTILISER

#### 3.0 CONFIGURER PHPMUSSEL

Après avoir installé phpMussel, vous aurez besoin d'un fichier de configuration pour pouvoir le configurer. Les fichiers de configuration de phpMussel peuvent être formatés sous forme de fichiers INI ou YML. Si vous travaillez à partir de l'un des fichiers ZIP d'exemple, vous disposez déjà de deux fichiers de configuration d'exemple, `phpmussel.ini` et `phpmussel.yml` ; vous pouvez en choisir un si vous le souhaitez. Si vous ne travaillez pas à partir de l'un des fichiers ZIP d'exemple, vous devrez créer un nouveau fichier.

Si vous êtes satisfait de la configuration par défaut de phpMussel et que vous ne souhaitez rien changer, vous pouvez utiliser un fichier vide comme fichier de configuration. Tout ce qui n'est pas configuré par votre fichier de configuration utilisera sa valeur par défaut ; vous n'avez donc besoin de configurer explicitement une option que si vous souhaitez qu'elle diffère de sa valeur par défaut (un fichier de configuration vide amène phpMussel à utiliser toute sa configuration par défaut).

Si vous souhaitez utiliser le front-end de phpMussel, vous pouvez tout configurer depuis la page de configuration du front-end. Cependant, depuis la v3, les informations de connexion au front-end sont stockées dans votre fichier de configuration ; pour vous connecter au front-end, vous devrez donc au minimum configurer un compte à utiliser pour la connexion. Ensuite, vous pourrez vous connecter et utiliser la page de configuration du front-end pour configurer tout le reste.

Les extraits ci-dessous ajouteront un nouveau compte au front-end avec le nom d'utilisateur « admin » et le mot de passe « password ».

Pour les fichiers INI :

```INI
[user.admin]
password='$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK'
permissions='1'
```

Pour les fichiers YML :

```YAML
user.admin:
 password: "$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK"
 permissions: 1
```

Vous pouvez donner à votre fichier de configuration le nom que vous souhaitez (tant que vous conservez son extension, afin que phpMussel sache quel format il utilise), et vous pouvez le stocker où vous le souhaitez. Vous pouvez indiquer à phpMussel où trouver votre fichier de configuration en fournissant son chemin lors de l'instanciation du loader. Si aucun chemin n'est fourni, phpMussel essaiera de le localiser dans le répertoire parent du répertoire vendor.

Dans certains environnements, comme Apache, vous pouvez également masquer votre fichier de configuration et empêcher l'accès public en plaçant un point au début de son nom.

Reportez-vous à la section de configuration de ce document pour plus d'informations sur les différentes directives de configuration disponibles pour phpMussel.

#### 3.1 PHPMUSSEL CORE

Quelle que soit la façon dont vous souhaitez utiliser phpMussel, presque toutes les implémentations contiendront au minimum quelque chose comme ceci :

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
```

Comme les noms de ces classes l'impliquent, le loader est responsable de la préparation des éléments de base nécessaires à l'utilisation de phpMussel, et le scanner est responsable de toutes les fonctionnalités d'analyse principales.

Le constructeur du loader accepte cinq paramètres, tous facultatifs.

```PHP
public function __construct(
    string $ConfigurationPath = '',
    string $CachePath = '',
    string $QuarantinePath = '',
    string $SignaturesPath = '',
    string $VendorPath = ''
)
```

Le premier paramètre est le chemin complet de votre fichier de configuration. Lorsqu'il est omis, phpMussel recherchera un fichier de configuration nommé `phpmussel.ini` ou `phpmussel.yml`, dans le répertoire parent du répertoire vendor.

Le deuxième paramètre est le chemin vers un répertoire que vous autorisez phpMussel à utiliser pour la mise en cache et le stockage de fichiers temporaires. Lorsqu'il est omis, phpMussel essaiera de créer un nouveau répertoire à utiliser, nommé `phpmussel-cache`, dans le répertoire parent du répertoire vendor. Si vous souhaitez spécifier ce chemin vous-même, il est préférable de choisir un répertoire vide, afin d'éviter la perte indésirable d'autres données dans le répertoire spécifié.

Le troisième paramètre est le chemin vers un répertoire que vous autorisez phpMussel à utiliser pour sa quarantaine. Lorsqu'il est omis, phpMussel essaiera de créer un nouveau répertoire à utiliser, nommé `phpmussel-quarantine`, dans le répertoire parent du répertoire vendor. Si vous souhaitez spécifier ce chemin vous-même, il est préférable de choisir un répertoire vide, afin d'éviter la perte indésirable d'autres données dans le répertoire spécifié. Il est fortement recommandé d'empêcher l'accès public au répertoire utilisé pour la quarantaine.

Le quatrième paramètre est le chemin vers le répertoire contenant les fichiers de signature de phpMussel. Lorsqu'il est omis, phpMussel recherchera les fichiers de signature dans un répertoire nommé `phpmussel-signatures`, dans le répertoire parent du répertoire vendor.

Le cinquième paramètre est le chemin vers votre répertoire vendor. Il ne doit jamais pointer vers autre chose. Lorsqu'il est omis, phpMussel essaiera de localiser ce répertoire lui-même. Ce paramètre est fourni afin de faciliter l'intégration avec des implémentations qui n'ont pas nécessairement la même structure qu'un projet Composer typique.

Le constructeur du scanner n'accepte qu'un seul paramètre, et il est obligatoire : l'objet loader instancié. Comme il est passé par référence, le loader doit être affecté à une variable (instancier le loader directement dans le constructeur du scanner pour le passer par valeur n'est pas la bonne façon d'utiliser phpMussel).

```PHP
public function __construct(\phpMussel\Core\Loader &$Loader)
```

#### 3.2 ANALYSE AUTOMATIQUE DES TÉLÉCHARGEMENTS DE FICHIERS

Pour instancier le gestionnaire de téléchargements :

```PHP
$Web = new \phpMussel\Web\Web($Loader, $Scanner);
```

Pour analyser les fichiers téléchargés :

```PHP
$Web->scan();
```

En option, phpMussel peut tenter de réparer les noms des fichiers téléchargés s'ils présentent des problèmes :

```PHP
$Web->demojibakefier();
```

Exemple complet :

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

*Tentative de téléchargement du fichier `ascii_standard_testfile.txt`, un échantillon bénin fourni dans le seul but de tester phpMussel :*

![Capture d'écran](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/web-v3.0.0-alpha2.png)

#### 3.3 MODE CLI

Pour instancier le gestionnaire CLI :

```PHP
$CLI = new \phpMussel\CLI\CLI($Loader, $Scanner);
```

Exemple complet :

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

*Capture d'écran :*

![Capture d'écran](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/cli-v3.5.0.png)

#### 3.4 FRONT-END

Pour instancier le front-end :

```PHP
$FrontEnd = new \phpMussel\FrontEnd\FrontEnd($Loader, $Scanner);
```

Exemple complet :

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

*Capture d'écran :*

![Capture d'écran](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/frontend-v3.4.0.png)

#### 3.5 API DU SCANNER

Vous pouvez également implémenter l'API du scanner de phpMussel dans d'autres programmes et scripts.

Exemple complet :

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

La partie importante à noter dans cet exemple est la méthode `scan()`. La méthode `scan()` accepte deux paramètres :

```PHP
public function scan(mixed $Files, int $Format = 0): mixed
```

Le premier paramètre peut être une chaîne ou un tableau et indique au scanner ce qu'il doit analyser. Il peut s'agir d'une chaîne indiquant un fichier ou un répertoire spécifique, ou d'un tableau de telles chaînes pour spécifier plusieurs fichiers ou répertoires.

Lorsqu'il s'agit d'une chaîne, elle doit pointer vers l'emplacement des données. Lorsqu'il s'agit d'un tableau, les clés du tableau doivent indiquer les noms d'origine des éléments à analyser, et les valeurs doivent pointer vers l'emplacement des données.

Le deuxième paramètre est un entier et indique au scanner comment renvoyer ses résultats d'analyse.

Spécifiez 1 pour renvoyer les résultats de l'analyse sous forme de tableau contenant un entier pour chaque élément analysé.

Ces entiers ont les significations suivantes :

Résultats | Description
--:|:--
-5 | Indique que l'analyse n'a pas pu se terminer pour d'autres raisons.
-4 | Indique que les données n'ont pas pu être analysées en raison du chiffrement.
-3 | Indique que des problèmes ont été rencontrés avec les fichiers de signature de phpMussel.
-2 | Indique que des données corrompues ont été détectées pendant l'analyse et que l'analyse n'a donc pas pu se terminer.
-1 | Indique que des extensions requises par PHP pour exécuter l'analyse étaient manquantes et que l'analyse n'a donc pas pu se terminer.
0 | Indique que la cible de l'analyse n'existe pas et qu'il n'y avait donc rien à analyser.
1 | Indique que la cible a été analysée avec succès et qu'aucun problème n'a été détecté.
2 | Indique que la cible a été analysée avec succès et que des problèmes ont été détectés.

Spécifiez 2 pour renvoyer les résultats de l'analyse sous forme de valeur booléenne.

Résultats | Description
:-:|:--
`true` | Des problèmes ont été détectés (la cible de l'analyse est mauvaise ou dangereuse).
`false` | Aucun problème n'a été détecté (la cible de l'analyse est probablement sûre).

Spécifiez 3 pour renvoyer les résultats de l'analyse sous forme de tableau contenant un texte lisible par l'homme pour chaque élément analysé.

*Exemple de sortie :*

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

Spécifiez 4 pour renvoyer les résultats de l'analyse sous forme de chaîne de texte lisible par l'homme (comme 3, mais réunis en une seule chaîne).

*Exemple de sortie :*

```
Detected phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)! Detected phpMussel-Testfile.CoEx (coex_testfile.rtf)! Detected encrypted archive or container; Encrypted archives and containers not permitted (encrypted.zip)!
```

Spécifiez *toute autre valeur* pour renvoyer le texte formaté (c'est-à-dire les résultats d'analyse affichés lors de l'utilisation de la CLI).

*Exemple de sortie :*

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

##### Analyses partielles

Parfois, phpMussel ne peut pas analyser tout ce que contient une cible. Cela peut se produire lorsque la cible est plus grande que `scannable_threshold`, lorsque le contenu d'un fichier compressé ou d'une archive est coupé à l'une des limites appliquées lors de son déballage (comme `max_decompressed_entry_size` et `max_decompressed_total_size`), ou lorsqu'une archive ou un document est chiffré et que `block_encrypted_archives` est désactivé. Dans de tels cas, la cible n'est pas bloquée, et ce qui a pu être analysé est signalé comme sans problème. Pour distinguer « aucun problème détecté » de « aucun problème détecté, mais tout n'a pas pu être vérifié », le scanner tient un registre de ces cibles :

- `$Scanner->wasPartial()` renvoie `true` lorsqu'une cible quelconque de l'analyse la plus récente n'a pu être analysée que partiellement.
- `$Loader->ScanResultsPartial` est un tableau des cibles qui n'ont été analysées que partiellement. Ses clés sont les noms des cibles (tels qu'utilisés dans les résultats d'analyse), et ses valeurs sont des tableaux des raisons : `scannable_threshold` (la limite de taille pour les données analysables), `decompression_limit` (la décompression a été coupée), `archive_limit` (le contenu d'une archive a été coupé) ou `encrypted` (le contenu était chiffré).
- Le texte formaté renvoyé pour les cibles sans problème (par exemple, la sortie en mode CLI) indique « No problems found, but the scan was only partial. » au lieu de « No problems found. »

Les autres formats de retour (entiers, booléens et texte sans formatage) ne sont pas affectés.

*Voir également : [Comment accéder à des détails spécifiques sur les fichiers lorsqu'ils sont analysés ?](#user-content-SCAN_DEBUGGING)*

#### 3.6 AUTHENTIFICATION À DEUX FACTEURS

Il est possible de renforcer la sécurité du front-end en activant l'authentification à deux facteurs (« 2FA »). Lors de la connexion à un compte pour lequel la 2FA est activée, un e-mail est envoyé à l'adresse e-mail associée à ce compte. Cet e-mail contient un « code 2FA », que l'utilisateur doit ensuite saisir, en plus du nom d'utilisateur et du mot de passe, pour pouvoir se connecter avec ce compte. Cela signifie que l'obtention du mot de passe d'un compte ne suffirait pas à un attaquant pour se connecter à ce compte, car il aurait également besoin d'accéder à l'adresse e-mail associée à ce compte afin de recevoir et d'utiliser le code 2FA associé à la session.

Après avoir installé PHPMailer, vous devrez renseigner les directives de configuration de PHPMailer via la page de configuration ou le fichier de configuration de phpMussel. Plus d'informations sur ces directives de configuration sont incluses dans la section de configuration de ce document. Après avoir renseigné les directives de configuration de PHPMailer, définissez `enable_two_factor` sur `true`. L'authentification à deux facteurs devrait maintenant être activée.

Ensuite, vous devrez associer une adresse e-mail à un compte, afin que phpMussel sache où envoyer les codes 2FA lors de la connexion avec ce compte. Pour ce faire, utilisez l'adresse e-mail comme nom d'utilisateur du compte (comme `foo@bar.tld`), ou incluez l'adresse e-mail dans le nom d'utilisateur de la même manière que lors de l'envoi normal d'un e-mail (comme `Foo Bar <foo@bar.tld>`).

---


### 4. <a name="SECTION4"></a>EXTENSION DE PHPMUSSEL

phpMussel est conçu dans un souci d'extensibilité. Les demandes de tirage (pull requests) vers l'un des dépôts de l'organisation phpMussel, et les [contributions](https://github.com/phpMussel/.github/blob/master/CONTRIBUTING.md) en général, sont toujours les bienvenues. Cependant, si vous avez besoin de modifier ou d'étendre phpMussel d'une manière qui ne convient pas pour être renvoyée à ces dépôts, c'est possible (par exemple, pour des modifications ou des extensions spécifiques à votre implémentation particulière, qui ne peuvent pas être rendues publiques en raison d'exigences de confidentialité ou de vie privée au sein de votre organisation, ou qui gagneraient à être publiées dans leur propre dépôt, comme les plugins et les nouveaux paquets Composer qui nécessitent phpMussel).

Depuis la v3, toutes les fonctionnalités de phpMussel existent sous forme de classes, ce qui signifie que dans certains cas, les mécanismes [d'héritage d'objets](https://www.php.net/manual/fr/language.oop5.inheritance.php) fournis par PHP peuvent constituer un moyen simple et approprié d'étendre phpMussel.

phpMussel fournit également ses propres mécanismes d'extensibilité. Avant la v3, le mécanisme privilégié était le système de plugins intégré à phpMussel. Depuis la v3, le mécanisme privilégié est l'orchestrateur d'événements.

Un code type (boilerplate) pour étendre phpMussel et écrire de nouveaux plugins est disponible publiquement dans le [dépôt de boilerplates](https://github.com/phpMussel/plugin-boilerplates). Il contient également une liste de tous les [événements actuellement pris en charge](https://github.com/phpMussel/plugin-boilerplates/tree/master/boilerplate-v3#currently-supported-events) et des instructions plus détaillées sur la façon d'utiliser ce code type.

Vous remarquerez que la structure du code type de la v3 est identique à la structure des différents dépôts phpMussel v3 de l'organisation phpMussel. Ce n'est pas une coïncidence. Dans la mesure du possible, je recommande d'utiliser le code type de la v3 à des fins d'extensibilité, et d'appliquer des principes de conception similaires à ceux de phpMussel v3 lui-même. Si vous choisissez de publier votre nouvelle extension ou plugin, vous pouvez y intégrer la prise en charge de Composer, et il devrait alors être théoriquement possible pour d'autres d'utiliser votre extension ou plugin exactement comme phpMussel v3 lui-même, en l'exigeant simplement avec leurs autres dépendances Composer, et en appliquant les gestionnaires d'événements nécessaires dans leur implémentation. (Bien sûr, n'oubliez pas d'inclure des instructions avec votre publication, afin que les autres sachent quels gestionnaires d'événements sont nécessaires et disposent de toute autre information nécessaire à l'installation et à l'utilisation correctes de votre publication.)

---


### 5. <a name="SECTION5"></a>OPTIONS DE CONFIGURATION

Voici une liste des directives de configuration acceptées par phpMussel, avec une description de leur objectif et leur fonction.

```
Configuration (v3)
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

#### « core » (Catégorie)
Configuration générale (toute configuration de base n'appartenant pas à d'autres catégories).

##### « scan_log » `[string]`
- Nom du fichier à enregistrer tous les résultats de l'analyse. Spécifiez un nom de fichier, ou laissez vide à désactiver.

Conseil utile : Vous pouvez joindre des informations de date/heure aux noms des fichiers journaux à l'aide d'espaces réservés du format horaire. Les espaces réservés du format horaire disponibles sont affichés en <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### « scan_log_serialized » `[string]`
- Nom du fichier à enregistrer tous les résultats de l'analyse (le format est sérialisé). Spécifiez un nom de fichier, ou laissez vide à désactiver.

Conseil utile : Vous pouvez joindre des informations de date/heure aux noms des fichiers journaux à l'aide d'espaces réservés du format horaire. Les espaces réservés du format horaire disponibles sont affichés en <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### « error_log » `[string]`
- Un fichier pour l'enregistrement des erreurs non fatales détectées. Spécifiez un fichier, ou laissez vide pour désactiver.

Conseil utile : Vous pouvez joindre des informations de date/heure aux noms des fichiers journaux à l'aide d'espaces réservés du format horaire. Les espaces réservés du format horaire disponibles sont affichés en <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### « outbound_request_log » `[string]`
- Un fichier pour l'enregistrement des résultats de toutes les requêtes sortantes. Spécifiez un fichier, ou laissez vide pour désactiver.

Conseil utile : Vous pouvez joindre des informations de date/heure aux noms des fichiers journaux à l'aide d'espaces réservés du format horaire. Les espaces réservés du format horaire disponibles sont affichés en <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### « truncate » `[string]`
- Tronquer les fichiers journaux lorsqu'ils atteignent une certaine taille ? La valeur est la taille maximale en o/Ko/Mo/Go/To que peut atteindre un fichier journal avant d'être tronqué. La valeur par défaut de 0Ko désactive la troncature (les fichiers journaux peuvent croître indéfiniment). Remarque : S'applique aux fichiers journaux individuels ! La taille des fichiers journaux n'est pas considérée collectivement.

##### « log_rotation_limit » `[int]`
- La rotation du journal limite le nombre de fichiers journaux qui doivent exister à un moment donné. Lorsque de nouveaux fichiers journaux sont créés, si le nombre total de fichiers journaux dépasse la limite spécifiée, l'action spécifiée sera effectuée. Vous pouvez spécifier la limite souhaitée ici. Une valeur de 0 désactivera la rotation du journal.

##### « log_rotation_action » `[string]`
- La rotation du journal limite le nombre de fichiers journaux qui doivent exister à un moment donné. Lorsque de nouveaux fichiers journaux sont créés, si le nombre total de fichiers journaux dépasse la limite spécifiée, l'action spécifiée sera effectuée. Vous pouvez spécifier l'action souhaitée ici.

```
log_rotation_action
├─Delete ("Supprimez les fichiers journaux les plus anciens, jusqu'à ce que la limite ne soit plus dépassée.")
└─Archive ("Tout d'abord archiver, puis supprimez les fichiers journaux les plus anciens, jusqu'à ce que la limite ne soit plus dépassée.")
```

##### « timezone » `[string]`
- Ceci est utilisé pour spécifier le fuseau horaire à utiliser (par exemple, Africa/Cairo, America/New_York, Asia/Tokyo, Australia/Perth, Europe/Berlin, Pacific/Guam, etc.). Spécifiez « SYSTEM » pour laisser PHP gérer cela automatiquement pour vous.

```
timezone
├─SYSTEM ("Utilisez le fuseau horaire par défaut du système.")
├─UTC ("UTC")
└─…Autres
```

##### « time_offset » `[int]`
- Décalage horaire en minutes.

##### « time_format » `[string]`
- Le format de notation de la date/heure utilisé par phpMussel. Des options supplémentaires peuvent être ajoutées sur requête.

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
└─…Autres
```

__*Espace réservé – Explication – Exemple basé sur 2024-04-30T18:27:49+08:00.*__<br />
`{yyyy}` – L'année – Par exemple, 2024.<br />
`{yy}` – L'année abrégée – Par exemple, 24.<br />
`{Mon}` – Le nom abrégé du mois (en anglais) – Par exemple, Apr.<br />
`{mm}` – Le mois avec des zéros non significatifs – Par exemple, 04.<br />
`{m}` – Le mois – Par exemple, 4.<br />
`{Day}` – Le nom abrégé du jour (en anglais) – Par exemple, Tue.<br />
`{dd}` – Le jour avec des zéros non significatifs – Par exemple, 30.<br />
`{d}` – Le jour – Par exemple, 30.<br />
`{hh}` – L'heure avec des zéros non significatifs (utilise le format 24 heures) – Par exemple, 18.<br />
`{h}` – L'heure (utilise le format 24 heures) – Par exemple, 18.<br />
`{ii}` – La minute avec des zéros non significatifs – Par exemple, 27.<br />
`{i}` – La minute – Par exemple, 27.<br />
`{ss}` – La seconde avec des zéros non significatifs – Par exemple, 49.<br />
`{s}` – La seconde – Par exemple, 49.<br />
`{tz}` – Le fuseau horaire (sans deux points) – Par exemple, +0800.<br />
`{t:z}` – Le fuseau horaire (avec deux points) – Par exemple, +08:00.

##### « ipaddr » `[string]`
- Où trouver l'adresse IP des requêtes ? Utile pour des services tels que Cloudflare. Défaut = REMOTE_ADDR. AVERTISSEMENT : Ne modifiez pas ceci si vous ne comprenez pas les conséquences.

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (Défaut)")
└─…Autres
```

Voir également :
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid forwarded_for configuration directive](https://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### « delete_on_sight » `[bool]`
- Mise en cette option sera instruire le script à tenter immédiatement supprimer tout fichiers elle constate au cours de son analyse correspondant à des critères de détection, que ce soit via des signatures ou autrement. Fichiers jugées propre ne seront pas touchés. Dans le cas des archives, l'ensemble d'archive sera supprimé (indépendamment de si le incriminé fichier est que l'un de plusieurs fichiers contenus dans l'archive). Pour le cas d'analyse de fichiers téléchargement, généralement, il n'est pas nécessaire d'activer cette option sur, parce généralement, PHP faire purger automatiquement les contenus de son cache lorsque l'exécution est terminée, ce qui signifie que il va généralement supprimer tous les fichiers téléchargés à travers elle au serveur sauf qu'ils ont déménagé, copié ou supprimé déjà. L'option est ajoutée ici comme une supplémentaire mesure de sécurité pour ceux dont copies de PHP peut pas toujours se comporter de la manière attendu. False = Après l'analyse, laissez le fichier tel quel [Défaut] ; True = Après l'analyse, si pas propre, supprimer immédiatement.

##### « lang » `[string]`
- Spécifiez la langue par défaut pour phpMussel.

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

##### « lang_override » `[bool]`
- Localiser selon HTTP_ACCEPT_LANGUAGE autant que possible ? True = Oui [Défaut] ; False = Non.

##### « scan_cache_expiry » `[int]`
- Pour combien de temps devrait phpMussel cache les résultats de l'analyse ? La valeur est le nombre de secondes pour mettre en cache les résultats de l'analyse pour. Par défaut est 21600 secondes (6 heures) ; Une valeur de 0 désactive mettre en cache les résultats de l'analyse.

##### « maintenance_mode » `[bool]`
- Activer le mode de maintenance ? True = Oui ; False = Non [Défaut]. Désactive tout autre que l'accès frontal. Parfois utile pour la mise à jour de votre CMS, des frameworks, etc.

##### « statistics » `[bool]`
- Suivre les statistiques d'utilisation pour phpMussel ? True = Oui ; False = Non [Défaut].

##### « hide_version » `[bool]`
- Masquer les informations de version à partir des journaux et de la sortie de la page ? True = Oui ; False = Non [Défaut].

##### « disabled_channels » `[string]`
- Ceci peut être utilisé pour empêcher phpMussel d'utiliser des canaux particuliers lors de l'envoi de requêtes.

```
disabled_channels
├─GitHub ("GitHub")
├─BitBucket ("BitBucket")
├─VirusTotal_HTTPS ("VirusTotal (HTTPS)")
└─VirusTotal_HTTP ("VirusTotal (HTTP)")
```

##### « request_proxy » `[string]`
- Si vous souhaitez que les requêtes sortantes soient envoyées via un proxy, spécifiez ce proxy ici. Sinon, laissez ce champ vide.

##### « request_proxyauth » `[string]`
- Si vous envoyez des requêtes sortantes via un proxy et si ce proxy nécessite un nom d'utilisateur et un mot de passe, spécifiez ce nom d'utilisateur et ce mot de passe ici (par exemple, `user:pass`). Sinon, laissez ce champ vide.

##### « default_timeout » `[int]`
- Délai d'attente par défaut à utiliser pour les requêtes externes ? Défaut = 12 secondes.

#### « signatures » (Catégorie)
Configuration pour les signatures, fichiers de signatures, etc.

##### « active » `[string]`
- Une liste des fichiers de signatures active, délimitée par des virgules. Remarque : Les fichiers de signatures doivent d'abord être installés, avant de pouvoir les activer. Pour que les fichiers de test fonctionnent correctement, les fichiers de signature doivent être installés et activés.

##### « fail_silently » `[bool]`
- phpMussel devrait-il signaler quand les extensions sont manquantes ? Si `fail_extensions_silently` est désactivé, extensions manquantes seront signalé sur analyse, et si `fail_extensions_silently` est activé, extensions manquantes seront ignorés, avec l'analyse signalés pour ceux fichiers qu'il n'y a pas de problèmes. La désactivation de cette directive peut potentiellement augmenter votre sécurité, mais peut aussi conduire à une augmentation de faux positifs. False = Désactivé ; True = Activé [Défaut].

##### « fail_extensions_silently » `[bool]`
- phpMussel devrait-il signaler quand les extensions sont manquantes ? Si `fail_extensions_silently` est désactivé, extensions manquantes seront signalé sur analyse, et si `fail_extensions_silently` est activé, extensions manquantes seront ignorés, avec l'analyse signalés pour ceux fichiers qu'il n'y a pas de problèmes. La désactivation de cette directive peut potentiellement augmenter votre sécurité, mais peut aussi conduire à une augmentation de faux positifs. False = Désactivé ; True = Activé [Défaut].

##### « detect_adware » `[bool]`
- phpMussel devrait-il utiliser des signatures pour détecter les adwares ? False = Non ; True = Oui [Défaut].

##### « detect_joke_hoax » `[bool]`
- phpMussel devrait-il utiliser des signatures pour détecter les blagues/canulars malware/virus ? False = Non ; True = Oui [Défaut].

##### « detect_pua_pup » `[bool]`
- phpMussel devrait-il utiliser des signatures pour détecter les PUAs/PUPs ? False = Non ; True = Oui [Défaut].

##### « detect_packer_packed » `[bool]`
- phpMussel devrait-il utiliser des signatures pour détecter les emballeurs et des données emballés ? False = Non ; True = Oui [Défaut].

##### « detect_shell » `[bool]`
- phpMussel devrait-il utiliser des signatures pour détecter les scripts shell ? False = Non ; True = Oui [Défaut].

##### « detect_deface » `[bool]`
- phpMussel devrait-il utiliser des signatures pour détecter les defacements and defacers ? False = Non ; True = Oui [Défaut].

##### « detect_encryption » `[bool]`
- phpMussel devrait-il détecter et bloquer les fichiers chiffrés ? False = Non ; True = Oui [Défaut].

##### « heuristic_threshold » `[int]`
- Il ya certaines signatures des phpMussel qui sont destinés à identifier des suspectes et potentiellement malveillants qualités des fichiers en cours de téléchargement sans en eux-mêmes identifier les fichiers en cours de téléchargement spécifiquement comme étant malveillants. Cette « threshold » (seuil) valeur raconte à phpMussel ce que le total maximum poids des suspectes et potentiellement malveillants qualités des fichiers en cours de téléchargement pour ce qui est admissible avant que ces fichiers doivent être signalés comme malveillant. La définition du poids dans ce contexte est le nombre total de suspectes et potentiellement malveillants qualités identifié. Par défaut, cette valeur sera fixée à 3. Une valeur inférieur va résulter généralement avec une fréquence supérieur de faux positifs mais une nombre supérieur de fichiers signalé comme malveillant, tandis qu'une valeur inférieur va résulter généralement avec une fréquence inférieur de faux positifs mais un nombre inférieur de fichiers signalé comme malveillant. Il est généralement préférable de laisser cette valeur à sa valeur défaut, sauf si vous rencontrez des problèmes qui sont liés à elle.

#### « files » (Catégorie)
Les spécificités de la gestion des fichiers lors de l'analyse.

##### « filesize_limit » `[string]`
- Limite de taille des fichiers en Ko. 65536 = 64Mo [Défaut] ; 0 = Pas limite (toujours en liste grise), tout (positif) valeur numérique acceptée. Cela peut être utile lorsque votre configuration de PHP limite la quantité de mémoire qu'un processus peut contenir ou si votre configuration de PHP limite la taille du fichier téléchargements.

##### « filesize_response » `[bool]`
- Que faire avec des fichiers qui dépassent la limite de taille des fichiers (si existant). False = Énumérer Blanche ; True = Énumérer Noire [Défaut].

##### « filetype_whitelist » `[string]`
- Liste Blanche :

__Comment cela fonctionne.__ Si votre système permettre seulement particuliers types des fichiers, ou si votre système nie explicitement particuliers types des fichiers, spécifiant les types des fichiers dans listes blanches, listes noires et listes grises peut augmenter la vitesse à laquelle l'analyse est effectuée en permettant le script à sauter particuliers types des fichiers. Format est CSV (virgule séparées valeurs).

__L'ordre logique de l'application.__ Si le type de fichier est listé blanche, n'analyser pas ni bloquer pas le fichier, et ne vérifie pas le fichier contre la liste noire ou la liste grise. Si le type de fichier est listé noire, n'analyser pas le fichier mais bloquer de toute façon, et ne vérifie pas le fichier contre la liste grise. Si la liste grise est vide ou si la liste grise n'est vide pas et le type de fichier est listé grise, analyser le fichier comme d'habitude et déterminer si de bloquer basés des résultats de l'analyse, mais si la liste grise n'est vide pas et le type de fichier n'est listé grise pas, traiter le fichier comme listé noire, donc n'analyse pas mais bloque de toute façon.

##### « filetype_blacklist » `[string]`
- Liste Noire :

__Comment cela fonctionne.__ Si votre système permettre seulement particuliers types des fichiers, ou si votre système nie explicitement particuliers types des fichiers, spécifiant les types des fichiers dans listes blanches, listes noires et listes grises peut augmenter la vitesse à laquelle l'analyse est effectuée en permettant le script à sauter particuliers types des fichiers. Format est CSV (virgule séparées valeurs).

__L'ordre logique de l'application.__ Si le type de fichier est listé blanche, n'analyser pas ni bloquer pas le fichier, et ne vérifie pas le fichier contre la liste noire ou la liste grise. Si le type de fichier est listé noire, n'analyser pas le fichier mais bloquer de toute façon, et ne vérifie pas le fichier contre la liste grise. Si la liste grise est vide ou si la liste grise n'est vide pas et le type de fichier est listé grise, analyser le fichier comme d'habitude et déterminer si de bloquer basés des résultats de l'analyse, mais si la liste grise n'est vide pas et le type de fichier n'est listé grise pas, traiter le fichier comme listé noire, donc n'analyse pas mais bloque de toute façon.

##### « filetype_greylist » `[string]`
- Liste Gris :

__Comment cela fonctionne.__ Si votre système permettre seulement particuliers types des fichiers, ou si votre système nie explicitement particuliers types des fichiers, spécifiant les types des fichiers dans listes blanches, listes noires et listes grises peut augmenter la vitesse à laquelle l'analyse est effectuée en permettant le script à sauter particuliers types des fichiers. Format est CSV (virgule séparées valeurs).

__L'ordre logique de l'application.__ Si le type de fichier est listé blanche, n'analyser pas ni bloquer pas le fichier, et ne vérifie pas le fichier contre la liste noire ou la liste grise. Si le type de fichier est listé noire, n'analyser pas le fichier mais bloquer de toute façon, et ne vérifie pas le fichier contre la liste grise. Si la liste grise est vide ou si la liste grise n'est vide pas et le type de fichier est listé grise, analyser le fichier comme d'habitude et déterminer si de bloquer basés des résultats de l'analyse, mais si la liste grise n'est vide pas et le type de fichier n'est listé grise pas, traiter le fichier comme listé noire, donc n'analyse pas mais bloque de toute façon.

##### « check_archives » `[bool]`
- Essayer vérifier les contenus des archives ? False = Non (ne pas vérifier) ; True = Oui (vérifier) [Défaut]. Supporté : 7Z/7ZIP, AAR, APK, AR/DEB, BZ/BZIP2, CAB, EAR, GZ/GZIP, ISO, JAR, LHA/LZH, LZF, LZMA, PHAR, RAR, TAR, TBZ, TGZ, TXZ, TZST, WAR, XZ, Z, ZIP, ZSTD.

##### « filesize_archives » `[bool]`
- Étendre taille du fichier liste noire/blanche paramètres à le contenu des archives ? False = Non (énumérer grise tout) ; True = Oui [Défaut].

##### « filetype_archives » `[bool]`
- Étendre type de fichier liste noire/blanche paramètres à le contenu des archives ? False = Non (énumérer grise tout) [Défaut] ; True = Oui.

##### « max_recursion » `[int]`
- Maximum récursivité profondeur limite pour archives. Défaut = 3.

##### « block_encrypted_archives » `[bool]`
- Détecter et bloquer les archives chiffrées ainsi que d'autres conteneurs chiffrés (tels que les documents PDF et les documents Microsoft Office protégés par mot de passe) ? Parce phpMussel est pas capable d'analyse du contenu des archives et conteneurs chiffrées, il est possible que le chiffrement peut être utilisé par un attaquant un moyen a tenter de contourner phpMussel, analyseurs anti-virus et d'autres protections. Les bloquer pourrait contribuer à réduire de tels risques. Lorsqu'ils ne sont pas bloqués, l'analyse est signalée comme étant seulement partielle. False = Non ; True = Oui [Défaut].

##### « max_files_in_archives » `[int]`
- Nombre maximal de fichiers à analyser à partir d'archives avant l'abandon de l'analyse. Défaut = 0 (n'est pas un maximum).

##### « max_decompressed_entry_size » `[string]`
- Taille maximale qu'un élément de contenu peut atteindre après décompression ou décodage lorsque phpMussel analyse des fichiers compressés (tels que GZ, BZ, XZ, Zstandard, LZMA, Z et LZF), les fichiers contenus dans des archives (tels que ZIP, RAR, 7Z, CAB, ISO, LHA, PHAR et AR), ainsi que le contenu de documents PDF et de fichiers composés OLE (tels que les anciens documents Microsoft Office). Les archives TAR ne sont pas affectées, car leur contenu n'est pas compressé. Le contenu qui dépasserait cette taille est tronqué à cette limite. Défaut = 32Mo. Une valeur égale ou inférieure à zéro rétablit le paramètre par défaut (il n'existe volontairement aucune option « sans limite », car cela exposerait phpMussel à des « bombes de décompression »). L'analyse nécessite une quantité de mémoire nettement supérieure à celle des données analysées ; par conséquent, tout comme pour la directive scannable_threshold, cette valeur ne devrait pas dépasser environ un cinquième de la mémoire allouée à PHP (phpMussel réduit automatiquement cette limite lorsque la mémoire disponible pour PHP est restreinte). Cette valeur ne doit pas dépasser la limite de taille totale.

##### « max_decompressed_total_size » `[string]`
- Taille combinée maximale à laquelle tout le contenu extrait d'un seul archive (tel que ZIP, RAR, 7Z, CAB, ISO, LHA, PHAR ou AR), document PDF ou d'un fichier composé OLE (tel qu'un ancien document Microsoft Office) peut être décompressé ou décodé lorsque phpMussel analyse le contenu de ce fichier. Une fois cette taille atteinte, aucun contenu supplémentaire n'est extrait. Défaut = 128Mo. Une valeur égale ou inférieure à zéro rétablit la valeur par défaut. Cette directive a pour but d'empêcher un petit fichier de consommer une quantité excessive de mémoire lors de son décodage. Tout comme la limite de taille des entrées, celle-ci est réduite automatiquement lorsque PHP dispose de peu de mémoire.

##### « chameleon_from_php » `[bool]`
- Vérifier pour les en-têtes PHP dans les fichiers qui ne sont pas de PHP ni reconnue comme archives. False = Désactivé ; True = Activé.

##### « can_contain_php_file_extensions » `[string]`
- Une liste d'extensions de fichiers autorisés à contenir du code PHP, séparés par des virgules. Si la détection des attaques de caméléon PHP est activée, les fichiers qui contiennent du code PHP, qui ont des extensions qui ne sont pas sur cette liste, seront détectés comme des attaques de caméléon PHP.

##### « chameleon_from_exe » `[bool]`
- Vérifier pour les en-têtes d'exécutables dans les fichiers qui ne sont pas fichiers exécutable ni reconnue comme archives et pour exécutables dont les en-têtes sont incorrects. False = Désactivé ; True = Activé.

##### « chameleon_to_archive » `[bool]`
- Détecter les en-têtes incorrects dans les archives et les fichiers compressés. Supporté : 7Z/7ZIP, AAR, APK, AR/DEB, BZ/BZIP2, CAB, EAR, GZ/GZIP, JAR, LHA/LZH, LZ4, LZIP, RAR, TBZ, TGZ, TXZ, TZST, WAR, XZ, ZIP, ZSTD. False = Désactivé ; True = Activé.

##### « chameleon_to_doc » `[bool]`
- Vérifier pour les documents office dont les en-têtes sont incorrects. Supporté : DOC, DOCM, DOCX, DOT, DOTM, DOTX, ODF, ODG, ODP, ODS, ODT, OTG, OTP, OTS, OTT, POT, POTM, POTX, PPA, PPAM, PPS, PPSM, PPSX, PPT, PPTM, PPTX, SLDM, SLDX, WIZ, XLA, XLAM, XLM, XLS, XLSB, XLSM, XLSX, XLT, XLTM, XLTX, XLW. False = Désactivé ; True = Activé.

##### « chameleon_to_img » `[bool]`
- Vérifier pour les images dont les en-têtes sont incorrects. Supporté : BMP, DIB, PNG, GIF, JPEG, JPG, XCF, PSD, PDD, WEBP. False = Désactivé ; True = Activé.

##### « chameleon_to_pdf » `[bool]`
- Vérifier pour les fichiers PDF dont les en-têtes sont incorrects. False = Désactivé ; True = Activé.

##### « archive_file_extensions » `[string]`
- Les extensions de fichiers d'archives reconnus (format est CSV ; devraient ajouter ou supprimer seulement quand problèmes surviennent ; supprimer inutilement peut entraîner des faux positifs à paraître pour archive fichiers, tandis que ajoutant inutilement sera essentiellement liste blanche ce que vous ajoutez à partir de l'attaque spécifique détection ; modifier avec prudence ; aussi noter que cela n'a aucun effet sur ce archives peut et ne peut pas être analysé au niveau du contenu). La liste, comme en cas de défaut, énumère les formats plus couramment utilisé dans la majorité des systèmes et CMS, mais volontairement pas nécessairement complète.

##### « block_control_characters » `[bool]`
- Bloquer tous les fichiers contenant les caractères de contrôle (autre que les sauts de ligne) ? Si vous êtes __*SEULEMENT*__ télécharger de brut texte fichiers, puis vous pouvez activer cette option à fournir une supplémentaire protection à votre système. Mais, si vous télécharger quelque chose plus que brut texte, l'activation de cette peut créer faux positifs. False = Ne pas bloquer [Défaut] ; True = Bloquer.

##### « corrupted_exe » `[bool]`
- Fichiers corrompus et erreurs d'analyse. False = Ignorer ; True = Bloquer [Défaut]. Détecter et bloquer les fichiers PE (Portable Executable) potentiellement corrompus ? Souvent (mais pas toujours), lorsque certains aspects d'un fichier PE sont corrompus ou ne peut pas être analysée correctement, il peut être le signe d'une infection virale. Les processus utilisés par la plupart des programmes anti-virus pour détecter les virus dans fichiers PE requérir l'analyse de ces fichiers par méthodes certaines, de ce que, si le programmeur d'un virus est conscient de, seront spécifiquement tenter d'empêcher, en vue de permettre leur virus n'être pas détectée.

##### « decode_threshold » `[string]`
- Seuil à la longueur de brutes données dans laquelle commandes des décodages doivent être détectés (dans le cas où il ya remarquable performance problèmes au cours de l'analyse). Défaut = 512Ko. Zéro ou nulle valeur désactive le seuil (supprimant toute restriction basé sur la taille du fichier).

##### « scannable_threshold » `[string]`
- Seuil à la longueur de données brutes dans laquelle phpMussel est autorisé à lire et à analyser (dans le cas où il ya remarquable performance problèmes au cours de l'analyse). Défaut = 32Mo. Zéro ou nulle valeur désactive le seuil. En général, cette valeur ne doit pas être moins que la moyenne tailles des fichiers des téléchargements que vous voulez et s'attendent à recevoir de votre serveur ou site web, ne devrait pas être plus que la filesize_limit directive, et ne devrait pas être plus que d'un cinquième de l'allocation de totale mémoire autorisée à PHP via le "php.ini" fichier de configuration. Cette directive existe pour tenter d'empêcher phpMussel d'utiliser trop de mémoire (ce qui l'empêcherait d'être capable d'analyse fichiers dessus d'une certaine taille avec succès).

##### « allow_leading_trailing_dots » `[bool]`
- Autoriser les points de début et de fin dans les noms de fichiers ? Cela peut parfois être utilisé pour cacher des fichiers, ou pour tromper certains systèmes en permettant la traversée de répertoires. False = Ne pas autoriser [Défaut]. True = Autoriser.

##### « block_macros » `[bool]`
- Essayez de bloquer tous les fichiers contenant des macros ? Certains types de documents et feuilles de calcul peuvent contenir des macros exécutables, fournissant ainsi un dangereux vecteur potentiel pour logiciels malveillants. False = Ne pas bloquer [Défaut] ; True = Bloquer.

##### « only_allow_images » `[bool]`
- Lorsqu'il est défini sur true, tous les fichiers rencontrés par le scanner qui ne sont pas des images seront immédiatement marqués, sans être analysés. Cela peut aider à réduire le temps nécessaire pour terminer une analyse dans certains cas. Défini sur false par défaut.

##### « entropy_limit » `[float]`
- La limite d'entropie pour les signatures qui utilisent des données normalisées (la valeur par défaut est 7.7). Dans ce contexte, l'entropie est définie comme l'entropie de Shannon du contenu du fichier en cours d'analyse. Lorsque la limite d'entropie et la limite de taille du fichier d'entropie sont dépassées, afin de réduire le risque de faux positifs, certaines signatures qui utilisent des données normalisées seront ignorées.

##### « entropy_filesize_limit » `[string]`
- La limite de taille du fichier d'entropie pour les signatures qui utilisent des données normalisées (la valeur par défaut est 256Ko). Lorsque la limite d'entropie et la limite de taille du fichier d'entropie sont dépassées, afin de réduire le risque de faux positifs, certaines signatures qui utilisent des données normalisées seront ignorées.

#### « quarantine » (Catégorie)
Configuration pour la quarantaine.

##### « quarantine_key » `[string]`
- phpMussel est capable de mettre en quarantaine les téléchargements de fichiers bloqués, si cela est quelque chose que vous voulez qu'il fasse. L'utilisateurs de phpMussel qui souhaitent simplement de protéger leurs sites ou environnement d'hébergement sans avoir un intérêt profond dans d'analyse de quelconque marqué fichier téléchargement tentatives devrait laisser cette fonctionnalité désactivée, mais tous les utilisateurs intéressés dans d'analyse plus approfondie de tenté fichier téléchargements pour la recherche des logiciels malveillants ou pour des choses semblables devraient permettre cette fonctionnalité. La quarantaine de marqué fichier téléchargement tentatives peut parfois aider également dans le débogage des faux positifs, si cela est quelque chose qui se produit fréquemment pour vous. Pour désactiver la fonctionnalité de quarantaine, il suffit de laisser la directive `quarantine_key` vide, ou effacer le contenu de cette directive si elle est pas déjà vide. Pour activer la fonctionnalité de quarantaine, entrer une valeur dans la directive. Le `quarantine_key` est une élément important de la sécurité de la fonctionnalité de quarantaine requis en tant que moyen de prévention de la fonctionnalité de quarantaine d'être exploités par des attaquants potentiels en tant que moyen de prévention toute potentielle exécution de données stockées dans la quarantaine. Le `quarantine_key` devrait être traité de la même manière que vos mots de passe : Le plus sera le mieux, et conservez-le bien. Pour un meilleur effet, utiliser en conjonction avec `delete_on_sight`.

##### « quarantine_max_filesize » `[string]`
- La maximum taille autorisée de fichiers mis en quarantaine. Fichiers au-dessus de cette valeur ne sera pas placé en quarantaine. Cette directive est un important moyen de rendre plus difficile pour des agresseurs potentiels d'inonder votre quarantaine avec des données non désirées ce qui pourrait causer l'emballement d'utilisation des données sur votre service d'hébergement. Défaut = 2Mo.

##### « quarantine_max_usage » `[string]`
- La maximale utilisation autorisée de la mémoire pour la quarantaine. Si la totale d'utilisée mémoire par la quarantaine atteint cette valeur, les anciens fichiers en quarantaine seront supprimés jusqu'à ce que la totale mémoire utilisée n'atteint pas cette valeur. Cette directive est un important moyen de rendre plus difficile pour des agresseurs potentiels d'inonder votre quarantaine avec des données non désirées ce qui pourrait causer l'emballement d'utilisation des données sur votre service d'hébergement. Défaut = 64Mo.

##### « quarantine_max_files » `[int]`
- Le nombre maximal de fichiers pouvant exister dans la quarantaine. Lorsque de nouveaux fichiers sont ajoutés à la quarantaine, si ce nombre est dépassé, les anciens fichiers seront supprimés jusqu'à ce que le reste ne dépasse plus ce nombre. Défaut = 100.

#### « virustotal » (Catégorie)
Configuration pour l'intégration de Virus Total.

##### « vt_public_api_key » `[string]`
- Facultativement, phpMussel est capable d'analyser les fichiers en utilisant l'API Virus Total comme un moyen de fournir un renforcée niveau de protection contre les virus, trojans, logiciels malveillants et autres menaces. Par défaut, l'analyse des fichiers en utilisant l'API Virus Total est désactivé. Pour activer, une Total Virus API clé est nécessaire. En raison de le significative avantage que cela pourrait fournir pour vous, il est quelque chose que je recommande fortement pour l'activer. Veuillez être conscient, cependant, que pour utiliser l'API Virus Total, vous __*DEVEZ*__ accepter leurs conditions d'utilisation (Terms of Service) et vous __*DEVEZ*__ respecter toutes les directives selon décrit par la documentation Virus Total ! Vous N'ÊTES PAS autorisé à utiliser cette fonctionnalité SAUF SI : Vous avez lu et accepté les Conditions d'Utilisation (Terms of Service) de Total Virus et son API. Vous avez lu et vous comprendre, au minimum, le préambule du Virus Total Publique API documentation (tout ce qui suit « VirusTotal Public API v2.0 » mais avant « Contents »).

Voir également :
- [Terms of Service](https://www.virustotal.com/en/about/terms-of-service/)
- [Getting started](https://developers.virustotal.com/reference)

##### « vt_suspicion_level » `[int]`
- Par défaut, phpMussel va restreindre les fichiers de l'analyse utilisant l'API Virus Total à ces fichiers qu'il juges comme soupçonneux. Facultativement, vous pouvez régler cette restriction par changeant la valeur de la `vt_suspicion_level` directive.

```
vt_suspicion_level
├─0 ("Analyser seulement les fichiers avec un poids heuristique."): Les fichiers seront analysés s'ils ont un poids heuristique, mais dans
│ aucun autre cas. Le poids heuristique peut être induit par des signatures
│ destinées à capturer des empreintes digitales communes associées à une
│ infection potentielle qui ne garantissent pas nécessairement l'infection.
│ L'utilisation de l'API, dans de tels cas, peut servir à fournir une
│ deuxième opinion pour des résultats qui justifient des soupçons mais ne
│ fournissent aucune certitude.
├─1 ("Analysez les fichiers avec un poids heuristique, les fichiers exécutables, et les fichiers contenant potentiellement des données exécutables."): Exemples des fichiers exécutables, et de fichiers contenant potentiellement
│ des données exécutables, incluent les fichiers Windows PE, les fichiers
│ Linux ELF, les fichiers Mach-O, les fichiers DOCX, les fichiers ZIP, etc.
└─2 (Analysez tous les fichiers.)
```

##### « vt_weighting » `[int]`
- phpMussel devrait-il appliquer les résultats de l'analyse en utilisant l'API Virus Total comme détections ou comme pondération de détection ? Cette directive existe, parce que, quoique analyse d'un fichier à l'aide de plusieurs moteurs (comme Virus Total fait) devrait résulter en un augmenté taux de détection (et donc en un plus grand nombre de fichiers malveillants être détectés), il peut également résulter en un plus grand nombre de faux positifs, et donc, dans certaines circonstances, les résultats de l'analyse peuvent être mieux utilisées comme un score de confiance plutôt que comme une conclusion définitive. Si la valeur 0 est utilisée, les résultats de l'analyse en utilisant l'API Virus Total seront être appliquées comme détections, et donc, si quelconque moteur utilisé par Virus Total marques le fichier analysé comme étant malveillants, phpMussel va considérer le fichier comme malveillant. Si quelconque autre valeur est utilisée, les résultats de l'analyse en utilisant l'API Virus Total sera appliquée comme pondération de détection, et donc, le nombre de moteurs utilisés par Total Virus que marque le fichier analysé comme étant malveillant sera servir un score de confiance (ou une pondération de détection) pour savoir si ou non le fichier êtant analysé devrait être considéré comme malveillant par phpMussel (la valeur utilisée représentera le minimum score de confiance ou le poids requis pour être considéré comme malveillant). Une valeur de 0 est utilisée par défaut.

##### « vt_quota_rate » `[int]`
- Selon l'API Virus Total documentation, elle est limitée à au plus 4 demandes de toute nature dans un laps de 1 minute de temps. Si vous exécutez un honeyclient, honeypot ou autre automatisation qui va fournir les ressources pour Virus Total et pas seulement récupérer des rapports vous avez droit à un plus élevée demande quota. Par défaut, phpMussel va adhérer strictement à ces limitations, mais en raison de la possibilité de ces quotas étant augmenté, ces deux directives sont fournies comme un moyen pour vous d'instruire phpMussel à quelle limite il faut adhérer. Sauf si vous avez été invité à le faire, on ne recommande pas pour vous d'augmenter ces valeurs, mais, si vous avez rencontré des problèmes relatifs à atteindre votre quota, diminuant ces valeurs __*PEUT*__ parfois vous aider dans le traitement de ces problèmes. Votre quota est déterminée comme `vt_quota_rate` demandes de toute nature dans un laps de `vt_quota_time` minute de temps.

##### « vt_quota_time » `[int]`
- (Voir description ci-dessus).

#### « urlscanner » (Catégorie)
Configuration pour le scanner d'URL.

##### « google_api_key » `[string]`
- Permet cherches de l'API Google Safe Browsing quand l'API clé nécessaire est définie.

Voir également :
- [Google API Console](https://console.developers.google.com/)

##### « maximum_api_lookups » `[int]`
- Nombre de cherches maximal de l'API pour effectuer par itération d'analyse individuelle. Parce que chaque API cherche supplémentaire va ajouter à la durée totale requise pour compléter chaque itération d'analyse, vous pouvez prévoir une limitation afin d'accélérer le processus d'analyse. Quand défini comme 0, pas de telles nombre maximum admissible sera appliquée. Défini comme 10 par défaut.

##### « maximum_api_lookups_response » `[bool]`
- Que faire si le nombre de cherches de l'API maximal est dépassée ? False = Ne fais rien (poursuivre le traitement) [Défaut] ; True = Marque/bloquer le fichier.

##### « cache_time » `[int]`
- Combien de temps (en secondes) devrait les résultats du cherches de l'API être conservé dans le cache ? Défaut est 3600 secondes (1 heure).

#### « legal » (Catégorie)
Configuration pour les exigences légales.

##### « pseudonymise_ip_addresses » `[bool]`
- Pseudonymiser les adresses IP lors de la journalisation ? True = Oui [Défaut] ; False = Non.

##### « privacy_policy » `[string]`
- L'adresse d'une politique de confidentialité pertinente à afficher dans le pied de page des pages générées. Spécifiez une URL, ou laissez vide pour désactiver.

#### « supplementary_cache_options » (Catégorie)
Options de cache supplémentaires. Remarque : La modification de ces valeurs peut potentiellement vous déconnecter.

##### « prefix » `[string]`
- La valeur spécifiée ici sera ajoutée à toutes les clés d'entrée du cache. Défaut = « phpMussel_ ». Lorsque plusieurs installations existent sur le même serveur, cela peut être utile pour séparer leurs caches les uns des autres.

##### « enable_apcu » `[bool]`
- Spécifie s'il faut essayer d'utiliser APCu pour la mise en cache. Défaut = True.

##### « enable_memcached » `[bool]`
- Spécifie s'il faut essayer d'utiliser Memcached pour la mise en cache. Défaut = False.

##### « enable_redis » `[bool]`
- Spécifie s'il faut essayer d'utiliser Redis pour la mise en cache. Défaut = False.

##### « enable_pdo » `[bool]`
- Spécifie s'il faut essayer d'utiliser PDO pour la mise en cache. Défaut = False.

##### « memcached_host » `[string]`
- Valeur de l'hôte Memcached. Défaut = localhost.

##### « memcached_port » `[int]`
- Valeur du port Memcached. Défaut = « 11211 ».

##### « redis_host » `[string]`
- Valeur de l'hôte Redis. Défaut = localhost.

##### « redis_port » `[int]`
- Valeur du port Redis. Défaut = « 6379 ».

##### « redis_timeout » `[float]`
- Valeur du délai d'attente Redis. Défaut = « 2.5 ».

##### « redis_database_number » `[int]`
- Numéro de base de données Redis. Défaut = 0. Remarque : Impossible d'utiliser des valeurs autres que 0 avec Redis Cluster.

##### « pdo_dsn » `[string]`
- Valeur de DSN de PDO. Défaut = « mysql:dbname=phpmussel;host=localhost;port=3306 ».

__FAQ.__ *<a href="https://github.com/phpMussel/Docs/blob/master/readme.fr.md#user-content-HOW_TO_USE_PDO" hreflang="fr-FR">Qu'est-ce qu'un « PDO DSN » ? Comment utiliser PDO avec phpMussel ?</a>*

##### « pdo_username » `[string]`
- Nom d'utilisateur PDO.

##### « pdo_password » `[string]`
- Mot de passe PDO.

#### « frontend » (Catégorie)
Configuration pour l'accès frontal.

##### « frontend_log » `[string]`
- Fichier pour l'enregistrement des tentatives de connexion à l'accès frontal. Spécifiez un fichier, ou laissez vide pour désactiver.

Conseil utile : Vous pouvez joindre des informations de date/heure aux noms des fichiers journaux à l'aide d'espaces réservés du format horaire. Les espaces réservés du format horaire disponibles sont affichés en <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### « max_login_attempts » `[int]`
- Nombre maximal de tentatives de connexion (l'accès frontal). Défaut = 5.

##### « numbers » `[string]`
- Comment préférez-vous que les nombres soient affichés ? Sélectionnez l'exemple qui vous paraît le plus approprié.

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

##### « default_algo » `[string]`
- Définit quel algorithme utiliser pour tous les mots de passe et les sessions à l'avenir.

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### « theme » `[string]`
- Le thème à utiliser pour l'accès frontal.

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
└─…Autres
```

##### « theme_mode » `[string]`
- Le mode pour le thème à utiliser pour l'accès frontal.

```
theme_mode
├─normal ("Normale")
└─inverted ("Inversé")
```

##### « magnification » `[float]`
- Grossissement des polices. Défaut = 1.

##### « custom_header » `[string]`
- Inséré en tant que HTML au tout début de toutes les pages frontales. Cela peut être utile si vous souhaitez inclure un logo de site web, un en-tête personnalisé, des scripts, ou similaires sur toutes ces pages.

##### « custom_footer » `[string]`
- Inséré en tant que HTML au tout bas de toutes les pages frontales. Cela peut être utile si vous souhaitez inclure une mention légale, un lien de contact, des informations commerciales, ou similaires sur toutes ces pages.

#### « web » (Catégorie)
Configuration du gestionnaire de téléchargements.

##### « uploads_log » `[string]`
- Où tous les téléchargements bloqués doivent être enregistrés. Spécifiez un nom de fichier, ou laissez vide à désactiver.

Conseil utile : Vous pouvez joindre des informations de date/heure aux noms des fichiers journaux à l'aide d'espaces réservés du format horaire. Les espaces réservés du format horaire disponibles sont affichés en <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### « forbid_on_block » `[bool]`
- phpMussel devrait-il envoyer les en-têtes 403 avec le fichier téléchargement bloqué message, ou rester avec l'habitude 200 bien (200 OK) ? False = Non (200) ; True = Oui (403) [Défaut].

##### « unsupported_media_type_header » `[bool]`
- phpMussel devrait-il envoyer les en-têtes 415 lorsque les téléchargements sont bloqués en raison du types de fichiers sur la liste noire ? Lorsqu'il est true, ce paramètre remplace `forbid_on_block`. False = Non [Défaut] ; True = Oui.

##### « max_uploads » `[int]`
- Maximum admissible nombre de fichiers pour analyse lorsque l'analyse de fichier téléchargements avant d'abandonner l'analyse et informer l'utilisateur qu'ils sont téléchargement trop à la fois ! Fournit protection contre une théorique attaque par lequel un attaquant tente à DDoS votre système ou CMS par surchargeant phpMussel à ralentir le processus de PHP à une halte. Recommandé : 10. Vous pouvez désirer d'augmenter ou diminuer ce nombre dépendamment de la vitesse de votre hardware. Notez que ce nombre ne tient pas compte pour ou inclure le contenus des archives.

##### « ignore_upload_errors » `[bool]`
- Cette directive doit généralement être DÉSACTIVÉ sauf si cela est nécessaire pour la correcte fonctionnalité de phpMussel sur votre spécifique système. Normalement, lorsque DÉSACTIVÉ, lorsque phpMussel détecte la présence d'éléments dans le `$_FILES`() tableau, il va tenter de lancer une analyse du fichiers que ces éléments représentent, et, si ces éléments sont vide, phpMussel retourne un message d'erreur. Ce comportement est normal pour phpMussel. Mais, pour certains CMS, vides éléments dans `$_FILES` peuvent survenir à la suite du naturel comportement de ces CMS, ou erreurs peuvent être signalés quand il ne sont pas tout, dans ce cas, le normal comportement pour phpMussel seront interférer avec le normal comportement de ces CMS. Si telle une situation se produit pour vous, ACTIVATION de cette option sera instruire phpMussel ne pas à tenter de lancer d'analyses pour ces vides éléments, ignorer quand il est reconnu et ne pas à retourner tout de connexes messages d'erreur, permettant ainsi la continuation de la requête de page. False = Désactivé ; True = Activé.

##### « theme » `[string]`
- Le thème à utiliser pour les événements de blocage.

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
└─…Autres
```

##### « theme_mode » `[string]`
- Le mode pour le thème à utiliser pour les événements de blocage.

```
theme_mode
├─normal ("Normale")
└─inverted ("Inversé")
```

##### « magnification » `[float]`
- Grossissement des polices. Défaut = 1.

##### « custom_header » `[string]`
- Inséré en tant que HTML au tout début de toutes les pages « téléchargement refusé ». Cela peut être utile si vous souhaitez inclure un logo de site web, un en-tête personnalisé, des scripts, ou similaires sur toutes ces pages.

##### « custom_footer » `[string]`
- Inséré en tant que HTML au tout bas de toutes les pages « téléchargement refusé ». Cela peut être utile si vous souhaitez inclure une mention légale, un lien de contact, des informations commerciales, ou similaires sur toutes ces pages.

#### « phpmailer » (Catégorie)
Configuration pour PHPMailer (utilisé pour l'authentification à deux facteurs et pour les notifications par e-mail).

##### « event_log » `[string]`
- Fichier pour l'enregistrement de tous les événements relatifs à PHPMailer. Spécifiez un fichier, ou laissez vide pour désactiver.

Conseil utile : Vous pouvez joindre des informations de date/heure aux noms des fichiers journaux à l'aide d'espaces réservés du format horaire. Les espaces réservés du format horaire disponibles sont affichés en <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### « enable_two_factor » `[bool]`
- Cette directive détermine s'il faut utiliser 2FA pour les comptes frontaux.

##### « enable_notifications » `[string]`
- Si vous souhaitez être averti par e-mail lorsqu'un téléchargement est bloqué, indiquez ici l'adresse e-mail du destinataire.

##### « skip_auth_process » `[bool]`
- Définir cette directive sur `true` instruit à PHPMailer de sauter le processus d'authentification qui se produit normalement lors de l'envoi d'e-mail via SMTP. Cela doit être évité, car sauter du processus peut exposer l'e-mail sortant aux attaques MITM, mais peut être nécessaire dans les cas où ce processus empêche PHPMailer de se connecter à un serveur SMTP.

##### « host » `[string]`
- Hôte SMTP à utiliser pour les e-mails sortants.

##### « port » `[int]`
- Le numéro de port à utiliser pour l'e-mail sortant. Défaut = 587.

##### « smtp_secure » `[string]`
- Le protocole à utiliser lors de l'envoi d'e-mail via SMTP (TLS ou SSL).

```
smtp_secure
├─default ("-")
├─tls ("TLS")
└─ssl ("SSL")
```

##### « smtp_auth » `[bool]`
- Cette directive détermine si les sessions SMTP doivent être authentifiées (elles doivent généralement être laissées seules).

##### « username » `[string]`
- Le nom d'utilisateur à utiliser lors de l'envoi d'e-mail via SMTP.

##### « password » `[string]`
- Le mot de passe à utiliser lors de l'envoi d'e-mail via SMTP.

##### « set_from_address » `[string]`
- L'adresse de l'expéditeur à citer lors de l'envoi d'e-mail via SMTP.

##### « set_from_name » `[string]`
- Le nom de l'expéditeur à citer lors de l'envoi d'e-mail via SMTP.

##### « add_reply_to_address » `[string]`
- L'adresse de réponse à citer lors de l'envoi d'e-mail via SMTP.

##### « add_reply_to_name » `[string]`
- Le nom pour répondre à citer lors de l'envoi d'e-mail via SMTP.

---


### 6. <a name="SECTION6"></a>FORMATS DE SIGNATURES

Les 9 premiers octets `[x0-x8]` d'un fichier de signatures de phpMussel sont `phpMussel` et servent de « nombre magique » (magic number) pour les identifier comme fichiers de signature (cela aide à empêcher phpMussel d'utiliser accidentellement des fichiers qui ne sont pas des fichiers de signature). L'octet suivant `[x9]` identifie le type du fichier de signatures, que phpMussel doit connaître pour pouvoir interpréter correctement le fichier de signatures. Les types de fichiers de signatures suivants sont reconnus :

Type | Octet | Description
---|---|---
`General_Command_Detections` | `0?` | Pour les fichiers de signatures CSV (valeurs séparées par des virgules). Les valeurs (signatures) sont des chaînes encodées en hexadécimal à rechercher dans les fichiers. Les signatures ici n'ont ni nom ni autres détails (seulement la chaîne à détecter).
`Filename` | `1?` | Pour les signatures de nom de fichier.
`Hash` | `2?` | Pour les signatures de hachage.
`Standard` | `3?` | Pour les fichiers de signatures qui travaillent directement avec le contenu du fichier.
`Standard_RegEx` | `4?` | Pour les fichiers de signatures qui travaillent directement avec le contenu du fichier. Les signatures peuvent contenir des expressions régulières.
`Normalised` | `5?` | Pour les fichiers de signatures qui travaillent avec le contenu du fichier normalisé ANSI.
`Normalised_RegEx` | `6?` | Pour les fichiers de signatures qui travaillent avec le contenu du fichier normalisé ANSI. Les signatures peuvent contenir des expressions régulières.
`HTML` | `7?` | Pour les fichiers de signatures qui travaillent avec le contenu du fichier normalisé HTML.
`HTML_RegEx` | `8?` | Pour les fichiers de signatures qui travaillent avec le contenu du fichier normalisé HTML. Les signatures peuvent contenir des expressions régulières.
`PE_Extended` | `9?` | Pour les fichiers de signatures qui travaillent avec les métadonnées PE (autres que les métadonnées PE sectionnelles).
`PE_Sectional` | `A?` | Pour les fichiers de signatures qui travaillent avec les métadonnées PE sectionnelles.
`Complex_Extended` | `B?` | Pour les fichiers de signatures qui fonctionnent avec diverses règles basées sur les métadonnées étendues générées par phpMussel.
`URL_Scanner` | `C?` | Pour les fichiers de signatures qui fonctionnent avec les URLs.

L'octet suivant `[x10]` est un saut de ligne `[0A]` et conclut l'en-tête du fichier de signatures de phpMussel.

Chaque ligne non vide qui suit est une signature ou une règle. Chaque signature ou règle occupe une seule ligne. Les formats de signatures pris en charge sont décrits ci-dessous.

#### *SIGNATURES POUR LES NOMS DE FICHIERS*
Toutes les signatures de nom de fichier suivent le format :

`NOM:FNRX`

Où NOM est le nom à citer pour cette signature et FNRX est le motif d'expression régulière à faire correspondre aux noms de fichiers (non codés).

#### *SIGNATURES HASH*
Toutes les signatures de hachage suivent le format :

`HASH:TAILLE:NOM`

Où HASH est le hachage (généralement MD5, SHA1 ou SHA256) d'un fichier entier, TAILLE est la taille totale de ce fichier et NOM est le nom à citer pour cette signature.

#### *SIGNATURES PE SECTIONNELLE*
Toutes les signatures PE sectionnelles suivent le format :

`TAILLE:HASH:NOM`

Où HASH est le hachage MD5 d'une section d'un fichier PE, TAILLE est la taille totale de cette section et NOM est le nom à citer pour cette signature.

#### *SIGNATURES PE ÉTENDUES*
Toutes les signatures PE étendues suivent le format :

`$VAR:HASH:TAILLE:NOM`

Où $VAR est le nom de la variable PE à comparer, HASH est le hachage MD5 de cette variable, TAILLE est la taille totale de cette variable et NOM est le nom à citer pour cette signature.

#### *SIGNATURES COMPLEXES ÉTENDUES*
Les signatures complexes étendues sont assez différentes des autres types de signatures possibles avec phpMussel : ce à quoi elles correspondent est spécifié par les signatures elles-mêmes, et elles peuvent correspondre à plusieurs critères. Les critères sont délimités par « ; », et le type et les données de chaque critère sont délimités par « : » ; le format de ces signatures ressemble donc généralement à :

`$variable1:CERTAINSDONNÉES;$variable2:CERTAINSDONNÉES;SignatureNom`

Les « types de correspondance » disponibles reposent sur les variables exposées au scanner au moment où ces signatures sont traitées.

#### *TOUT LE RESTE*
Toutes les autres signatures suivent le format :

`NOM:HEX:FROM:TO`

Où `NOM` est le nom à citer pour cette signature et `HEX` est un segment du fichier encodé en hexadécimal, destiné à être trouvé par la signature donnée. `FROM` et `TO` sont des paramètres facultatifs qui indiquent depuis et jusqu'à quelles positions dans les données sources la vérification doit être effectuée. Lorsqu'ils sont omis (ou lorsqu'ils valent `*`), aucune restriction ne s'applique et la signature est vérifiée sur l'ensemble des données sources. Pour les signatures qui ne contiennent pas d'expressions régulières, `HEX` peut éventuellement être divisé en plusieurs parties en utilisant `>` comme séparateur ; dans ce cas, chaque partie doit être trouvée, l'une après l'autre et dans le même ordre.

Les décalages sont comptés en octets des données avec lesquelles le fichier de signature travaille (selon les types indiqués ci-dessus, qu'il s'agisse du contenu du fichier, du contenu du fichier normalisé en ANSI ou du contenu du fichier normalisé en HTML). Les valeurs suivantes sont acceptées pour FROM et TO :

Valeur | Valide pour | Description
---|---|---
`*` | FROM, TO | Aucune restriction.
`N` (un nombre entier) | FROM | Ignorer les N premiers octets.
`N` (un nombre entier) | TO | Ne vérifier que N octets, à partir de l'endroit où FROM place le début (ainsi, TO est un nombre d'octets à vérifier après FROM, et non une position comptée depuis le début des données).
`A` | FROM | La signature doit correspondre au tout début des données.
`Z` | TO | La signature doit correspondre à la toute fin des données (`A` et `Z` peuvent être combinés).
`SEn` | FROM | Ne vérifier que la section numéro n (en comptant à partir de 0) du fichier, en ignorant TO.
`Sn` | FROM | Commencer au début de la section numéro n (en comptant à partir de 0).
`Sn+N` | FROM | Commencer N octets après le début de la section numéro n.
`SL` | FROM | Commencer au début de la dernière section.
`SL+N` | FROM | Commencer N octets après le début de la dernière section.

Remarques :

- Les sections n'existent que pour les fichiers Portable Executable (PE). Lorsque le fichier n'a pas la section à laquelle la signature fait référence, la signature est vérifiée par rapport à toutes les données.
- Lorsqu'une valeur `+N` est suivie d'autre chose qu'un nombre (par exemple, `SL+0,4000`, où d'autres scanners utiliseraient le second nombre comme « décalage maximal »), seul le premier nombre est utilisé et le reste est ignoré (la signature est vérifiée à partir de cette position de départ, sans décalage maximal).
- Les valeurs de section se réfèrent au fichier tel qu'il est sur le disque, elles n'ont donc de sens principalement dans les fichiers de signature qui travaillent directement avec le contenu du fichier.
- Tout autre élément qui ne peut pas être lu comme un nombre est traité comme zéro.
- Pour les signatures qui contiennent des expressions régulières, `A` et `Z` sont appliqués comme ancres de début de données (`\A`) et de fin de données (`$`).

#### *REGEX (EXPRESSIONS RÉGULIÈRES)*
Toute forme de regex comprise et correctement traitée par PHP devrait aussi être correctement comprise et traitée par phpMussel et ses signatures. Cependant, je vous conseille de faire preuve d'une grande prudence lorsque vous écrivez de nouvelles signatures à base d'expressions régulières, car si vous n'êtes pas entièrement sûr de ce que vous faites, les résultats pourraient être inattendus. Consultez le code source de phpMussel si vous n'êtes pas sûr du contexte dans lequel les expressions régulières sont analysées. De plus, rappelez-vous que tous les motifs (à l'exception des motifs de nom de fichier, de métadonnées d'archive et de MD5) doivent être encodés en hexadécimal (sans compter la syntaxe du motif elle-même, bien sûr) !

Étant donné que les motifs sont encodés en hexadécimal, les longues séquences d'« octet quelconque » s'écrivent sous forme de paires de caractères quelconques, par exemple `(?:..){11060,}` pour « au moins 11060 octets ». PCRE (le moteur d'expressions régulières utilisé par PHP) compile chaque répétition d'un groupe séparément et limite la taille compilée d'un motif, de sorte qu'un motif qui répète un groupe des milliers de fois peut échouer à la compilation (« regular expression is too large »). Une signature qui ne peut pas être compilée ne peut jamais correspondre à quoi que ce soit, et cela se produit silencieusement.

Pour éviter cela, phpMussel réécrit automatiquement ces répétitions lors du chargement des signatures d'expressions régulières pour le contenu de fichier, les données normalisées et les données normalisées HTML. Les répétitions écrites exactement comme `(?:..){N}`, `(?:..){N,}` ou `(?:..){N,M}` sont réécrites en formes équivalentes qui se compilent en une taille bien plus petite (par exemple, `(?:..){11060,}` devient `.{22120}(?:..)*`, et `(?:..){400,500}` devient `.{800}(?:..){0,100}`), chaque fois que N est de 256 ou plus. Certaines limites s'appliquent :

- Seules les répétitions de `(?:..)` exactement sont réécrites, et seulement lorsque 2N ne dépasse pas 65535 (sinon, le motif est laissé tel quel et peut toujours échouer à la compilation).
- Seule la partie obligatoire d'une répétition (N) est réduite. La partie facultative d'une plage (M moins N) ne l'est pas, de sorte qu'une plage qui autorise plusieurs milliers d'octets facultatifs peut toujours échouer à la compilation.
- Les signatures de noms de fichiers et toute autre expression régulière ne sont pas réécrites.
- Lors de l'écriture de nouvelles signatures, utilisez `.{2N}` (plutôt que `(?:..){N}`) pour correspondre à une séquence de N octets, et `(?:..)*` pour une séquence de toute longueur.
- Ce comportement n'a été testé que sur PHP 7.3 et supérieur (PHP 7.2 utilise une version plus ancienne de PCRE).

---


### 7. <a name="SECTION7"></a>PROBLÈMES DE COMPATIBILITÉ CONNUS

#### COMPATIBILITÉ AVEC LES LOGICIELS ANTI-VIRUS

Des problèmes de compatibilité entre phpMussel et certains fournisseurs d'anti-virus se sont produits par le passé. Lorsque c'est possible, je vérifie la dernière version disponible de la base de code de phpMussel auprès de VirusTotal et je note ici tout problème signalé.

La dernière fois que j'ai vérifié (2026.12.26), aucun problème n'a été signalé.

Je ne vérifie pas les fichiers de signature, la documentation ni tout autre contenu périphérique. Les fichiers de signature provoquent toujours des faux positifs lorsque d'autres solutions anti-virus les détectent. Je recommande donc fortement, si vous envisagez d'installer phpMussel sur une machine où une autre solution anti-virus est déjà présente, d'ajouter les fichiers de signature de phpMussel à la liste blanche.

*Voir également : [Tableaux de Compatibilité](https://maikuolan.github.io/Compatibility-Charts/).*

---


### 8. <a name="SECTION8"></a>QUESTIONS FRÉQUEMMENT POSÉES (FAQ)

- [À quelle fréquence les signatures sont-elles mises à jour ?](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [J'ai rencontré un problème lors de l'utilisation de phpMussel et je ne sais pas quoi faire ! Veuillez m'aider !](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [Je veux utiliser phpMussel v3 avec une version de PHP antérieure à 7.2.0. Pouvez-vous m'aider ?](#user-content-MINIMUM_PHP_VERSION_V3)
- [Puis-je utiliser une seule installation de phpMussel pour protéger plusieurs domaines ?](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [Je ne veux pas installer phpMussel et le faire fonctionner avec mon site web moi-même. Puis-je simplement vous payer pour le faire à ma place ?](#user-content-PAY_YOU_TO_DO_IT)
- [Puis-je vous embaucher, ou embaucher l'un des développeurs de ce projet, pour un travail privé ?](#user-content-HIRE_FOR_PRIVATE_WORK)
- [J'ai besoin de modifications spécialisées, de personnalisations, etc. Pouvez-vous m'aider ?](#user-content-SPECIALIST_MODIFICATIONS)
- [Je suis développeur, concepteur de sites web ou programmeur. Puis-je accepter ou proposer des travaux liés à ce projet ?](#user-content-ACCEPT_OR_OFFER_WORK)
- [Je veux contribuer au projet. Puis-je le faire ?](#user-content-WANT_TO_CONTRIBUTE)
- [Comment accéder à des détails spécifiques sur les fichiers lorsqu'ils sont analysés ?](#user-content-SCAN_DEBUGGING)
- [Listes noires – Listes blanches – Listes grises – Que sont-elles et comment les utiliser ?](#user-content-BLACK_WHITE_GREY)
- [Qu'est-ce qu'un « PDO DSN » ? Comment utiliser PDO avec phpMussel ?](#user-content-HOW_TO_USE_PDO)
- [Ma fonctionnalité de téléchargement est asynchrone (par exemple, elle utilise ajax, ajaj, json, etc.). Je ne vois aucun message ni avertissement particulier lorsqu'un téléchargement est bloqué. Que se passe-t-il ?](#user-content-AJAX_AJAJ_JSON)
- [phpMussel peut-il détecter EICAR ?](#user-content-DETECT_EICAR)
- [Comment phpMussel se protège-t-il lors de l'analyse d'archives et de fichiers compressés ?](#user-content-ARCHIVE_SAFEGUARDS)
- [Que scanne phpMussel à l'intérieur des documents PDF et des documents Microsoft Office ?](#user-content-PDF_OLE_SCANNING)

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>À quelle fréquence les signatures sont-elles mises à jour ?

La fréquence de mise à jour varie selon les fichiers de signature concernés. Tous les mainteneurs des fichiers de signature de phpMussel s'efforcent généralement de garder leurs signatures aussi à jour que possible, mais comme nous avons tous d'autres engagements et une vie en dehors du projet, et comme aucun de nous n'est rémunéré pour ses efforts sur le projet, un calendrier de mise à jour précis ne peut pas être garanti. Généralement, les signatures sont mises à jour dès qu'il y a suffisamment de temps pour le faire. Toute aide est toujours appréciée si vous souhaitez en apporter.

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>J'ai rencontré un problème lors de l'utilisation de phpMussel et je ne sais pas quoi faire à ce sujet ! Aidez-moi !

- Utilisez-vous la dernière version du logiciel ? Utilisez-vous les dernières versions de vos fichiers de signature ? Si la réponse à l'une de ces deux questions est non, essayez d'abord de tout mettre à jour et vérifiez si le problème persiste. S'il persiste, continuez votre lecture.
- Avez-vous parcouru toute la documentation ? Si non, veuillez le faire. Si le problème ne peut pas être résolu à l'aide de la documentation, continuez votre lecture.
- Avez-vous vérifié la **[page des issues](https://github.com/phpMussel/phpMussel/issues)**, pour voir si le problème a déjà été mentionné ? Si c'est le cas, vérifiez si des suggestions, des idées et/ou des solutions ont été proposées, et suivez-les si nécessaire pour tenter de résoudre le problème.
- Si le problème persiste, veuillez demander de l'aide en créant un nouveau ticket sur la page des issues.

#### <a name="MINIMUM_PHP_VERSION_V3"></a>Je veux utiliser phpMussel v3 avec une version de PHP antérieure à 7.2.0. Pouvez-vous m'aider ?

Non. PHP ≥ 7.2 est une exigence minimale pour phpMussel v3.

*Voir également : [Tableaux de Compatibilité](https://maikuolan.github.io/Compatibility-Charts/).*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>Puis-je utiliser une seule installation de phpMussel pour protéger plusieurs domaines ?

Oui.

#### <a name="PAY_YOU_TO_DO_IT"></a>Je ne veux pas installer phpMussel et le faire fonctionner avec mon site web moi-même. Puis-je simplement vous payer pour le faire à ma place ?

Peut-être. Ceci est examiné au cas par cas. Faites-nous savoir ce dont vous avez besoin et ce que vous proposez, et nous vous dirons si nous pouvons vous aider.

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>Puis-je vous embaucher, ou embaucher l'un des développeurs de ce projet, pour un travail privé ?

*Voir ci-dessus.*

#### <a name="SPECIALIST_MODIFICATIONS"></a>J'ai besoin de modifications spécialisées, de personnalisations, etc. Pouvez-vous m'aider ?

*Voir ci-dessus.*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>Je suis développeur, concepteur de sites web ou programmeur. Puis-je accepter ou proposer des travaux liés à ce projet ?

Oui. Notre licence ne l'interdit pas.

#### <a name="WANT_TO_CONTRIBUTE"></a>Je veux contribuer au projet. Puis-je le faire ?

Oui. Les contributions au projet sont les bienvenues. Veuillez consulter « CONTRIBUTING.md » pour plus d'informations.

#### <a name="SCAN_DEBUGGING"></a>Comment accéder à des détails spécifiques sur les fichiers lorsqu'ils sont analysés ?

Vous pouvez accéder à des détails spécifiques sur les fichiers lorsqu'ils sont analysés en affectant à cet usage un tableau avant de demander à phpMussel de les analyser.

Dans l'exemple ci-dessous, `$Foo` est affecté à cet usage. Après avoir analysé `/chemin/du/fichier/...`, des informations détaillées sur les fichiers contenus dans `/chemin/du/fichier/...` seront stockées dans `$Foo`.

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);

$Scanner->setScanDebugArray($Foo);

$Results = $Scanner->scan('/chemin/du/fichier/...');

var_dump($Foo);
```

Le tableau est un tableau multidimensionnel composé d'éléments représentant chaque fichier analysé et des sous-éléments représentant les détails de ces fichiers. Ces sous-éléments sont les suivants :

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

*† - Non fourni avec les résultats mis en cache (fourni uniquement pour les nouveaux résultats d'analyse).*

*‡ - Fourni uniquement lors de l'analyse de fichiers PE.*

En option, ce tableau peut être détruit à l'aide de ce qui suit :

```PHP
$Scanner->destroyScanDebugArray($Foo);
```

#### <a name="BLACK_WHITE_GREY"></a>Listes noires – Listes blanches – Listes grises – Que sont-elles, et comment puis-je les utiliser ?

Les termes veulent dire des choses différentes selon le contexte. Dans phpMussel, ces termes sont utilisés dans trois contextes : la réponse à la taille du fichier, la réponse au type de fichier et la liste grise des signatures.

Afin d'obtenir le résultat souhaité au coût de traitement le plus faible, phpMussel peut vérifier certaines choses simples avant d'analyser les fichiers, comme la taille, le nom et l'extension d'un fichier. Par exemple, si un fichier est trop volumineux, ou si son extension indique un type de fichier que nous ne voulons de toute façon pas autoriser sur nos sites web, nous pouvons signaler le fichier immédiatement sans l'analyser.

La réponse à la taille du fichier est la façon dont phpMussel réagit lorsqu'un fichier dépasse une limite spécifiée. Bien qu'aucune liste réelle n'intervienne, un fichier peut être considéré comme effectivement sur liste noire, sur liste blanche ou sur liste grise en fonction de sa taille. Deux directives de configuration facultatives distinctes servent à spécifier respectivement une limite et la réponse souhaitée.

La réponse au type de fichier est la façon dont phpMussel réagit à l'extension d'un fichier. Trois directives de configuration facultatives distinctes servent à spécifier explicitement quelles extensions doivent être sur liste noire, sur liste blanche ou sur liste grise. Un fichier peut être considéré comme effectivement sur liste noire, sur liste blanche ou sur liste grise si son extension correspond respectivement à l'une des extensions spécifiées.

Dans ces deux contextes, être sur liste blanche signifie que le fichier ne doit pas être analysé ni signalé ; être sur liste noire signifie qu'il doit être signalé (et n'a donc pas besoin d'être analysé) ; et être sur liste grise signifie qu'une analyse plus approfondie est nécessaire pour déterminer s'il faut le signaler (c'est-à-dire qu'il doit être analysé).

La liste grise des signatures est une liste de signatures qui doivent essentiellement être ignorées (ceci est brièvement mentionné plus haut dans la documentation). Lorsqu'une signature de la liste grise des signatures est déclenchée, phpMussel poursuit le traitement de ses signatures et ne prend aucune action particulière concernant cette signature. Il n'existe pas de liste noire des signatures, car le comportement implicite est le comportement normal des signatures déclenchées de toute façon ; et il n'existe pas de liste blanche des signatures, car le comportement implicite n'aurait pas de sens compte tenu du fonctionnement normal de phpMussel et des capacités dont il dispose déjà.

La liste grise des signatures est utile si vous devez résoudre des problèmes causés par une signature particulière sans désactiver ni désinstaller le fichier de signatures entier.

#### <a name="HOW_TO_USE_PDO"></a>Qu'est-ce qu'un « PDO DSN » ? Comment utiliser PDO avec phpMussel ?

« PDO » est un acronyme pour « [PHP Data Objects](https://www.php.net/manual/fr/intro.pdo.php) » (objets de données PHP). Il fournit une interface permettant à PHP de se connecter à certains systèmes de base de données couramment utilisés par diverses applications PHP.

« DSN » est un acronyme pour « [data source name](https://fr.wikipedia.org/wiki/Data_Source_Name) » (nom de source de données). Le « PDO DSN » explique à PDO comment se connecter à une base de données.

phpMussel offre la possibilité d'utiliser PDO à des fins de mise en cache. Pour que cela fonctionne correctement, vous devez configurer phpMussel en conséquence (en activant PDO), créer une nouvelle base de données à utiliser par phpMussel (si vous n'en avez pas déjà une en tête), puis créer une nouvelle table dans votre base de données conformément à la structure décrite ci-dessous.

Lorsqu'une connexion à la base de données réussit mais que la table nécessaire n'existe pas, phpMussel tentera de la créer automatiquement. Cependant, ce comportement n'a pas été testé de manière approfondie et le succès ne peut pas être garanti.

Bien sûr, cela ne s'applique que si vous souhaitez réellement que phpMussel utilise PDO. Si vous êtes satisfait que phpMussel utilise la mise en cache en fichiers plats (son option par défaut), ou l'une des autres options de mise en cache proposées, vous n'aurez pas besoin de configurer des bases de données, des tables, etc.

La structure décrite ci-dessous utilise « phpmussel » comme nom de base de données, mais vous pouvez utiliser le nom que vous souhaitez pour votre base de données, tant que ce même nom est reproduit dans votre configuration DSN.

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

La directive de configuration `pdo_dsn` de phpMussel doit être configurée comme décrit ci-dessous.

```
En fonction du pilote de base de données utilisé ...
├─4d (Avertissement : Expérimental, non testé, non recommandé !)
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └L'hôte avec lequel se connecter pour trouver la base de données.
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └Le nom de la base de données à
│                │              │             utiliser.
│                │              │
│                │              └Le numéro de port auquel se connecter.
│                │
│                └L'hôte avec lequel se connecter pour trouver la base de
│                 données.
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └Le nom de la base de données à utiliser.
│    │          │
│    │          └L'hôte avec lequel se connecter pour trouver la base de
│    │           données.
│    │
│    └Valeurs possibles : « mssql », « sybase », « dblib ».
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├Peut être un chemin d'accès à un fichier de base de
│                    │données local.
│                    │
│                    ├Peut se connecter avec un hôte et un numéro de port.
│                    │
│                    └Vous devriez vous référer à la documentation Firebird si
│                     vous voulez l'utiliser.
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └Avec quelle base de données cataloguée vous connecter.
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └Avec quelle base de données cataloguée vous connecter.
├─mysql (Le plus recommandé !)
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └Le numéro de port auquel se
│                 │            │               connecter.
│                 │            │
│                 │            └L'hôte avec lequel se connecter pour trouver la
│                 │             base de données.
│                 │
│                 └Le nom de la base de données à utiliser.
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├Peut faire référence à la base de données cataloguée
│               │spécifique.
│               │
│               ├Peut se connecter avec un hôte et un numéro de port.
│               │
│               └Vous devriez vous référer à la documentation Oracle si vous
│                voulez l'utiliser.
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├Peut faire référence à la base de données cataloguée spécifique.
│         │
│         ├Peut se connecter avec un hôte et un numéro de port.
│         │
│         └Vous devriez vous référer à la documentation ODBC/DB2 si vous voulez
│          l'utiliser.
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └Le nom de la base de données à
│               │              │            utiliser.
│               │              │
│               │              └Le numéro de port auquel se connecter.
│               │
│               └L'hôte avec lequel se connecter pour trouver la base de
│                données.
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └Le chemin d'accès au fichier de base de données local à utiliser.
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └Le nom de la base de données à
                   │         │              utiliser.
                   │         │
                   │         └Le numéro de port auquel se connecter.
                   │
                   └L'hôte avec lequel se connecter pour trouver la base de
                    données.
```

Si vous ne savez pas quoi utiliser pour une partie particulière de votre DSN, essayez d'abord la valeur telle quelle, sans rien changer, et vérifiez si cela fonctionne.

Notez que `pdo_username` et `pdo_password` doivent être identiques au nom d'utilisateur et au mot de passe que vous avez choisis pour votre base de données.

#### <a name="AJAX_AJAJ_JSON"></a>Ma fonctionnalité de téléchargement est asynchrone (par exemple, elle utilise ajax, ajaj, json, etc.). Je ne vois aucun message ni avertissement particulier lorsqu'un téléchargement est bloqué. Que se passe-t-il ?

C'est normal. La page standard « Téléchargement Refusé » de phpMussel est servie au format HTML, ce qui devrait suffire pour les requêtes synchrones typiques, mais ne suffira probablement pas si votre fonctionnalité de téléchargement s'attend à autre chose. Si votre fonctionnalité de téléchargement est asynchrone, ou si elle s'attend à ce que le statut d'un téléchargement soit servi de manière asynchrone, vous pouvez essayer certaines choses pour que phpMussel réponde aux besoins de votre fonctionnalité de téléchargement.

1. Créer un modèle de sortie personnalisé pour servir autre chose que du HTML.
2. Créer un plugin personnalisé pour contourner entièrement la page standard « Téléchargement Refusé » et faire en sorte que le gestionnaire de téléchargements fasse autre chose lorsqu'un téléchargement est bloqué (le gestionnaire de téléchargements fournit des points d'ancrage de plugin qui pourraient être utiles à cette fin).
3. Désactiver entièrement le gestionnaire de téléchargements et appeler simplement l'API de phpMussel depuis votre fonctionnalité de téléchargement.

#### <a name="DETECT_EICAR"></a>phpMussel peut-il détecter EICAR ?

Oui. Une signature pour détecter EICAR est incluse dans le « fichier de signature d'expressions régulières standard de phpMussel » (`phpmussel_regex.db`). Tant que ce fichier de signature est installé et activé, phpMussel devrait être capable de détecter EICAR. Étant donné que la base de données ClamAV comprend également de nombreuses signatures spécifiquement pour la détection d'EICAR, ClamAV peut facilement détecter EICAR, mais comme phpMussel n'utilise qu'un sous-ensemble réduit de l'ensemble des signatures fournies par ClamAV, elles pourraient ne pas suffire à elles seules pour que phpMussel détecte EICAR. La capacité de le détecter peut également dépendre de votre configuration exacte.

#### <a name="ARCHIVE_SAFEGUARDS"></a>Comment phpMussel se protège-t-il lors de l'analyse d'archives et de fichiers compressés ?

Les archives et les fichiers compressés peuvent être utilisés pour cacher du contenu malveillant, et peuvent aussi être utilisés pour attaquer le scanner lui-même (par exemple, par un fichier très petit qui se développe en une quantité énorme de données, par des archives imbriquées dans des archives jusqu'à une profondeur excessive, ou par une archive qui contient une copie d'elle-même). phpMussel applique plusieurs mesures de protection contre ces attaques :

- **Profondeur de récursion :** Les archives dans les archives ne sont analysées que jusqu'à la profondeur spécifiée par `max_recursion` (la valeur par défaut est 3). Tout ce qui est imbriqué plus profondément est détecté comme « Recursion depth limit exceeded ».
- **Quines :** Dans le contexte des archives, un « quine » est une archive ou un fichier compressé qui contient une copie exacte de lui-même (ou de toute archive qui le contient), ce qui ferait qu'un scanner qui décompresse les archives récursivement s'exécuterait jusqu'à épuisement des ressources. Ceux-ci sont détectés comme « Quine » et ne sont pas déballés davantage.
- **Limites de taille :** Les directives `max_decompressed_entry_size` et `max_decompressed_total_size` limitent la taille que le contenu déballé peut atteindre. Le contenu au-delà des limites est coupé (ce qui est dans les limites est encore analysé), et l'analyse est marquée comme partielle (voir [l'API du scanner](#user-content-SECTION3)). Les limites sont réduites automatiquement lorsque PHP dispose de peu de mémoire.
- **Nombre de fichiers :** La directive `max_files_in_archives` limite le nombre de fichiers qui seront analysés à l'intérieur d'une seule archive (par défaut, aucune limite).
- **Couches et durée :** Les données compressées dans des données compressées (par exemple, un fichier GZ qui contient un fichier BZ qui contient...) sont déballées jusqu'à un maximum de 16 couches, et le déballage des fichiers compressés est soumis à un budget de temps (un tiers du `max_execution_time` de PHP lorsque PHP limite le temps d'exécution, sinon 30 secondes).
- **Chiffrement :** Étant donné que le contenu des archives chiffrées (et d'autres conteneurs chiffrés, comme les documents PDF et les documents Microsoft Office protégés par mot de passe) ne peut pas être analysé, la directive `block_encrypted_archives` peut être utilisée pour les bloquer.

La plupart des formats sont déballés par le propre code de phpMussel, mais certains dépendent d'extensions PHP (ZIP dépend de `zip`, RAR de `rar`, LZF de `lzf` et BZ de `bz2` ; certains formats utilisent `zlib` pour le contenu compressé avec deflate). Lorsqu'une extension manque, tout ce qui en dépend ne peut pas être déballé.

#### <a name="PDF_OLE_SCANNING"></a>Que scanne phpMussel à l'intérieur des documents PDF et des documents Microsoft Office ?

Chaque fichier est d'abord analysé dans son ensemble. Cela suffit pour le contenu qui est stocké tel quel, mais pas pour le contenu qui est stocké sous une forme transformée (compressé, par exemple), que les signatures ne peuvent pas voir sans qu'il soit d'abord décodé. Pour les documents PDF et les fichiers composés OLE (le format binaire utilisé par les anciens documents Microsoft Office tels que DOC, XLS et PPT, et par les parties de macro `vbaProject.bin` dans les documents Office modernes), phpMussel décode donc ce contenu et l'analyse aussi, en le traitant à peu près de la même manière qu'il traite le contenu d'une archive :

- **Documents PDF :**
  - Les fichiers incorporés (analysés sous leur vrai nom et, s'ils sont eux-mêmes des archives ou des documents, analysés à leur tour).
  - Le JavaScript.
  - Le contenu décodé des flux d'objets, car la compression cache sinon des choses comme les actions de lancement et d'ouverture aux signatures.
  - Il n'est pas fait confiance aux données de référence croisée du document (elles sont fréquemment endommagées ou falsifiées dans les fichiers malveillants). Chaque objet trouvé dans le fichier est examiné à la place, y compris les révisions remplacées laissées par les mises à jour incrémentielles.
- **Fichiers composés OLE :**
  - Le code source des macros VBA (qui est stocké compressé et qui est décompressé pour l'analyse).
  - Les objets incorporés dans le document (par exemple, les fichiers incorporés dans les documents Word ou Excel, et les objets incorporés des présentations PowerPoint), qui sont à leur tour analysés, y compris les macros qu'ils contiennent.
  - Les documents Office modernes (DOCX, XLSX, PPTX et ainsi de suite) et les fichiers OpenDocument sont des archives ZIP, et sont analysés comme telles, y compris les parties de macro qu'ils contiennent.

Les mêmes limites que pour les archives s'appliquent : les directives `max_decompressed_entry_size` et `max_decompressed_total_size` limitent la quantité de contenu décodée (le contenu au-delà des limites est coupé et l'analyse est marquée comme partielle), le nombre d'entrées exposées depuis un seul document PDF est limité, et les documents PDF et documents Office chiffrés sont bloqués lorsque `block_encrypted_archives` est activé (sinon, l'analyse est marquée comme partielle, car le contenu chiffré ne peut pas être analysé). Voir [l'API du scanner](#user-content-SECTION3) pour savoir comment les analyses partielles sont signalées.

---


### 9. <a name="SECTION9"></a>INFORMATION LÉGALE

#### 9.0 PRÉAMBULE DE LA SECTION

Cette section de la documentation est destinée à décrire les considérations juridiques possibles concernant l'utilisation et la mise en œuvre du paquet, et à fournir quelques informations de base connexes. Cela peut être important pour certains utilisateurs afin de garantir le respect des exigences légales qui peuvent exister dans les pays où ils opèrent, et certains utilisateurs peuvent avoir besoin d'ajuster leurs politiques de site web conformément à ces informations.

Veuillez noter que je (l'auteur du paquet) ne suis ni avocat ni professionnel du droit qualifié, de quelque nature que ce soit. Par conséquent, je ne suis pas légalement qualifié pour fournir des conseils juridiques. De plus, dans certains cas, les exigences légales peuvent varier selon les pays et les juridictions, et ces différentes exigences juridiques peuvent parfois entrer en conflit (comme, par exemple, dans le cas des pays qui favorisent le droit à la [vie privée](https://fr.wikipedia.org/wiki/Vie_priv%C3%A9e) et le [droit à l'oubli](https://fr.wikipedia.org/wiki/Droit_%C3%A0_l%27oubli), par rapport aux pays qui favorisent la [conservation des données](https://fr.wikipedia.org/wiki/Conservation_des_donn%C3%A9es) étendue). Considérez également que l'accès au paquet n'est pas limité à des pays ou des juridictions spécifiques, et que la base d'utilisateurs du paquet est donc susceptible d'être géographiquement diversifiée. Ces points pris en compte, je ne suis pas en mesure de dire ce que signifie être « conforme à la loi » pour tous les utilisateurs, à tous égards. Cependant, j'espère que les informations contenues dans le présent document vous aideront à décider de ce que vous devez faire pour respecter la loi dans le cadre du paquet. Si vous avez des doutes ou des préoccupations concernant les informations contenues dans le présent document, ou si vous avez besoin d'aide supplémentaire et de conseils d'un point de vue juridique, je vous recommande de consulter un professionnel du droit qualifié.

#### 9.1 RESPONSABILITÉ

Comme l'indique la licence du paquet, le paquet est fourni sans aucune garantie. Cela inclut (mais n'est pas limité à) toute responsabilité. Le paquet est fourni pour votre commodité, dans l'espoir qu'il vous sera utile et qu'il vous apportera un certain avantage. Cependant, utiliser ou mettre en œuvre le paquet est votre propre décision. Vous n'êtes pas obligé de l'utiliser ou de le mettre en œuvre, mais lorsque vous le faites, vous êtes responsable de cette décision. Ni moi, ni aucun autre contributeur au paquet, ne sommes légalement responsables des conséquences des décisions que vous prenez, qu'elles soient directes, indirectes, implicites ou autres.

#### 9.2 TIERS

En fonction de sa configuration et de son implémentation exactes, le paquet peut communiquer et partager des informations avec des tiers dans certains cas. Ces informations peuvent être considérées comme des « [données personnelles](https://fr.wikipedia.org/wiki/Donn%C3%A9es_personnelles) » (PII) dans certains contextes, par certaines juridictions.

La manière dont ces informations peuvent être utilisées par ces tiers est soumise aux différentes politiques énoncées par ces tiers et ne relève pas de cette documentation. Cependant, dans tous ces cas, le partage d'informations avec ces tiers peut être désactivé. Dans tous ces cas, si vous choisissez de l'activer, il vous incombe d'examiner toute préoccupation que vous pourriez avoir concernant la confidentialité, la sécurité et l'utilisation des PII par ces tiers. Si des doutes existent, ou si vous n'êtes pas satisfait de la conduite de ces tiers en ce qui concerne les PII, il peut être préférable de désactiver tout partage d'informations avec ces tiers.

Dans un souci de transparence, le type d'informations partagées, et avec qui, est décrit ci-dessous.

##### 9.2.1 SCANNER D'URL

Les URL trouvées dans les fichiers téléchargés peuvent être partagées avec l'API Google Safe Browsing, selon la configuration du paquet. L'API Google Safe Browsing exige des clés API pour fonctionner correctement et est donc désactivée par défaut.

*Directives de configuration pertinentes :*
- `urlscanner` -> `google_api_key`

##### 9.2.2 VIRUSTOTAL

Lorsque phpMussel analyse un fichier téléchargé, les hachages de ces fichiers peuvent être partagés avec l'API VirusTotal, selon la configuration du paquet. Il est prévu de pouvoir partager des fichiers entiers à un moment donné à l'avenir, mais cette fonctionnalité n'est pas prise en charge par le paquet pour le moment. L'API VirusTotal exige une clé API pour fonctionner correctement et est donc désactivée par défaut.

Les informations (y compris les fichiers et les métadonnées de fichiers associées) partagées avec VirusTotal peuvent également être partagées avec leurs partenaires, affiliés et divers autres à des fins de recherche. Cela est décrit plus en détail dans leur politique de confidentialité.

*Voir : [Privacy Policy &ndash; VirusTotal](https://support.virustotal.com/hc/en-us/articles/115002168385-Privacy-Policy).*

*Directives de configuration pertinentes :*
- `virustotal` -> `vt_public_api_key`

#### 9.3 JOURNALISATION

La journalisation est une partie importante de phpMussel pour un certain nombre de raisons. Sans journalisation, il peut être difficile de diagnostiquer les faux positifs, de déterminer exactement l'efficacité de phpMussel dans un contexte particulier, et de déterminer où se situent ses lacunes et quels changements peuvent être nécessaires dans sa configuration ou ses signatures pour qu'il continue de fonctionner comme prévu. Cependant, la journalisation peut ne pas être souhaitable pour tous les utilisateurs et reste entièrement facultative. Dans phpMussel, la journalisation est désactivée par défaut. Pour l'activer, phpMussel doit être configuré en conséquence.

En outre, la légalité de la journalisation et son étendue (par exemple, les types d'informations qui peuvent être journalisées, pendant combien de temps et dans quelles circonstances) peuvent varier selon la juridiction et le contexte dans lequel phpMussel est mis en œuvre (par exemple, selon que vous agissez en tant que particulier ou en tant qu'entreprise, et sur une base commerciale ou non commerciale). Il peut donc être utile de lire attentivement cette section.

Il existe plusieurs types de journalisation que phpMussel peut effectuer. Différents types de journalisation impliquent différents types d'informations, pour différentes raisons.

##### 9.3.0 JOURNAUX D'ANALYSE

Lorsqu'elle est activée dans la configuration du paquet, la journalisation conserve les entrées des fichiers analysés par phpMussel. Ce type de journalisation est disponible en deux formats différents :
- Fichiers journaux lisibles par l'homme.
- Fichiers journaux sérialisés.

Les entrées d'un fichier journal lisible par l'homme ressemblent généralement à ceci (à titre d'exemple) :

```
Sun, 19 Jul 2020 13:33:31 +0800 Commencé.
→ Vérifie « ascii_standard_testfile.txt ».
─→ Détecté phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt) !
Sun, 19 Jul 2020 13:33:31 +0800 Terminé.
```

Une entrée de journal d'analyse inclut généralement les informations suivantes :
- La date et l'heure auxquelles le fichier a été analysé.
- Le nom du fichier analysé.
- Ce qui a été détecté dans le fichier (si quelque chose a été détecté).

*Directives de configuration pertinentes :*
- `general` -> `scan_log`
- `general` -> `scan_log_serialized`

Lorsque ces directives sont laissées vides, ce type de journalisation reste désactivé.

##### 9.3.1 JOURNAUX DES TÉLÉCHARGEMENTS

Lorsqu'elle est activée dans la configuration du paquet, la journalisation conserve les entrées des téléchargements qui ont été bloqués.

*Exemple d'entrée de journal :*

```
Date : Sun, 19 Jul 2020 13:33:31 +0800
Adresse IP : 127.0.0.x
== Résultats d'analyse (pourquoi marqué) ==
Détecté phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt) !
== Reconstruction de signatures hachage ==
dcacac499064454218823fbabff7e09b5b011c0c877ee6f215f35bffb195b6e9:654:ascii_standard_testfile.txt
Mis en quarantaine comme « 1595142388-2e017ea9ac1478e45dc15794a1fc18c0.qfu ».
```

Ces entrées de journal incluent généralement les informations suivantes :
- La date et l'heure auxquelles le téléchargement a été bloqué.
- L'adresse IP d'origine du téléchargement.
- La raison pour laquelle le fichier a été bloqué (ce qui a été détecté).
- Le nom du fichier bloqué.
- La somme de contrôle et la taille du fichier bloqué.
- Si le fichier a été mis en quarantaine, et sous quel nom interne.

*Directives de configuration pertinentes :*
- `web` -> `uploads_log`

##### 9.3.2 JOURNALISATION DU FRONT-END

Ce type de journalisation concerne les tentatives de connexion au front-end et ne se produit que lorsqu'un utilisateur tente de se connecter au front-end (en supposant que l'accès au front-end soit activé).

Une entrée de journal du front-end contient l'adresse IP de l'utilisateur qui tente de se connecter, la date et l'heure de la tentative, et les résultats de la tentative (connexion réussie ou échouée). Une entrée de journal du front-end ressemble généralement à ceci (à titre d'exemple) :

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - Connecté.
```

*Directives de configuration pertinentes :*
- `general` -> `frontend_log`

##### 9.3.3 ROTATION DES JOURNAUX

Vous voudrez peut-être purger les journaux après un certain temps, ou la loi peut vous y obliger (c'est-à-dire que la durée pendant laquelle il est légalement permis de conserver les journaux peut être limitée par la loi). Vous pouvez y parvenir en incluant des marqueurs de date/heure dans les noms de vos fichiers journaux (par exemple, `{yyyy}-{mm}-{dd}.log`), conformément à la configuration de votre paquet, puis en activant la rotation des journaux (la rotation des journaux vous permet d'effectuer certaines actions sur les fichiers journaux lorsque les limites spécifiées sont dépassées).

Par exemple, si j'étais légalement tenu de supprimer les journaux après 30 jours, je pourrais spécifier `{dd}.log` dans les noms de mes fichiers journaux (`{dd}` représente les jours), définir la valeur de `log_rotation_limit` sur 30, et définir la valeur de `log_rotation_action` sur `Delete`.

À l'inverse, si vous devez conserver les journaux pendant une période prolongée, vous pouvez soit ne pas utiliser la rotation des journaux, soit définir la valeur de `log_rotation_action` sur `Archive`, pour compresser les fichiers journaux, réduisant ainsi la quantité totale d'espace disque qu'ils occupent.

*Directives de configuration pertinentes :*
- `general` -> `log_rotation_limit`
- `general` -> `log_rotation_action`

##### 9.3.4 TRONCATION DES JOURNAUX

Il est également possible de tronquer des fichiers journaux individuels lorsqu'ils dépassent une certaine taille, si vous en avez besoin ou si vous le souhaitez.

*Directives de configuration pertinentes :*
- `general` -> `truncate`

##### 9.3.5 PSEUDONYMISATION D'ADRESSE IP

Tout d'abord, si vous n'êtes pas familier avec le terme, « pseudonymisation » désigne le traitement de données à caractère personnel de telle façon que celles-ci ne puissent plus être attribuées à une personne concernée précise sans avoir recours à des informations supplémentaires, pour autant que ces informations supplémentaires soient conservées séparément et soumises à des mesures techniques et organisationnelles afin de garantir que les données à caractère personnel ne soient pas attribuées à une personne physique identifiée ou identifiable.

Les ressources suivantes peuvent aider à l'expliquer plus en détail :
- [[les-infostrateges.com] RGPD : entre anonymisation et pseudonymisation](https://www.les-infostrateges.com/actu/18012505/rgpd-entre-anonymisation-et-pseudonymisation)
- [[Wikipedia] Pseudonymisation](https://fr.wikipedia.org/wiki/Pseudonymisation)

Dans certaines circonstances, vous pouvez être légalement tenu d'anonymiser ou de pseudonymiser toute PII collectée, traitée ou stockée. Bien que ce concept existe depuis longtemps, le GDPR/DSGVO mentionne expressément la « pseudonymisation » et l'encourage spécifiquement.

phpMussel est capable de pseudonymiser les adresses IP lors de leur journalisation, si vous en avez besoin ou si vous le souhaitez. Lorsque phpMussel pseudonymise les adresses IP lors de leur journalisation, l'octet final des adresses IPv4 et tout ce qui suit la deuxième partie des adresses IPv6 sont remplacés par un « x » (ce qui revient, en pratique, à arrondir les adresses IPv4 à l'adresse initiale du sous-réseau /24 dans lequel elles se trouvent, et les adresses IPv6 à l'adresse initiale du sous-réseau /32 dans lequel elles se trouvent).

*Directives de configuration pertinentes :*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 STATISTIQUES

phpMussel peut facultativement suivre des statistiques telles que le nombre total de fichiers analysés et bloqués depuis un certain moment. Cette fonctionnalité est désactivée par défaut, mais peut être activée via la configuration du paquet. Le type d'informations suivi ne doit pas être considéré comme des PII.

*Directives de configuration pertinentes :*
- `general` -> `statistics`

##### 9.3.7 CHIFFREMENT

phpMussel ne chiffre ni son cache ni aucune information de journal. Le [chiffrement](https://fr.wikipedia.org/wiki/Chiffrement) du cache et des journaux pourrait être introduit à l'avenir, mais il n'existe actuellement aucun plan spécifique à ce sujet. Si vous craignez que des tiers non autorisés accèdent à des parties de phpMussel pouvant contenir des PII ou des informations sensibles, comme son cache ou ses journaux, je recommande de ne pas installer phpMussel dans un emplacement accessible au public (par exemple, installez phpMussel en dehors du répertoire `public_html` standard ou de l'équivalent disponible sur la plupart des serveurs web standard) et d'appliquer des autorisations restrictives appropriées au répertoire où il réside. Si cela ne suffit pas à répondre à vos préoccupations, configurez phpMussel de manière à ce que les types d'informations qui vous préoccupent ne soient pas collectés ni journalisés dès le départ (par exemple en désactivant la journalisation).

#### 9.4 COOKIES

Lorsqu'un utilisateur se connecte avec succès au front-end, phpMussel définit un [cookie](https://en.wikipedia.org/wiki/HTTP_cookie) afin de pouvoir se souvenir de l'utilisateur pour les requêtes suivantes (c'est-à-dire que les cookies servent à authentifier l'utilisateur pour une session de connexion). Sur la page de connexion, un avertissement relatif aux cookies est affiché de manière visible, avertissant l'utilisateur qu'un cookie sera défini s'il effectue l'action concernée. Les cookies ne sont définis à aucun autre endroit du code.

#### 9.5 MARKETING ET PUBLICITÉ

phpMussel ne collecte ni ne traite aucune information à des fins de marketing ou de publicité, et ne vend ni ne tire aucun profit des informations collectées ou journalisées. phpMussel n'est pas une entreprise commerciale et n'est lié à aucun intérêt commercial ; faire ces choses n'aurait donc aucun sens. Cela a été le cas depuis le début du projet et l'est toujours aujourd'hui. De plus, cela serait contre-productif par rapport à l'esprit et à l'objectif du projet dans son ensemble, et tant que je continuerai à maintenir le projet, cela n'arrivera jamais.

#### 9.6 POLITIQUE DE CONFIDENTIALITÉ

Dans certaines circonstances, vous pouvez être légalement tenu d'afficher clairement un lien vers votre politique de confidentialité sur toutes les pages et sections de votre site web. Cela peut être important pour s'assurer que les utilisateurs sont bien informés de vos pratiques exactes en matière de confidentialité, des types de PII que vous collectez et de la façon dont vous avez l'intention de les utiliser. Afin de pouvoir inclure un tel lien sur la page « Téléchargement Refusé » de phpMussel, une directive de configuration permet de spécifier l'URL de votre politique de confidentialité.

*Directives de configuration pertinentes :*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO

Le règlement général sur la protection des données (GDPR) est un règlement de l'Union européenne entré en vigueur le 25 mai 2018. L'objectif principal de ce règlement est de donner aux citoyens et aux résidents de l'UE le contrôle de leurs propres données personnelles et d'unifier la réglementation au sein de l'UE en matière de vie privée et de données personnelles.

Le règlement contient des dispositions spécifiques relatives au traitement des « [informations personnelles identifiables](https://fr.wikipedia.org/wiki/Donn%C3%A9es_personnelles) » (PII) de toute « personne concernée » (toute personne physique identifiée ou identifiable) située dans l'UE ou originaire de l'UE. Pour être conforme au règlement, les « entreprises » (telles que définies par le règlement) et tous les systèmes et processus pertinents doivent mettre en œuvre la « [protection de la vie privée dès la conception](https://fr.wikipedia.org/wiki/Protection_de_la_vie_priv%C3%A9e_d%C3%A8s_la_conception) » par défaut, doivent utiliser les paramètres de confidentialité les plus élevés possibles, doivent mettre en œuvre les garanties nécessaires pour toute information stockée ou traitée (y compris, mais sans s'y limiter, la mise en œuvre de la pseudonymisation ou de l'anonymisation complète des données), et doivent déclarer clairement et sans ambiguïté les types de données qu'elles collectent, comment elles les traitent, pour quelles raisons, pendant combien de temps elles les conservent, et si elles partagent ces données avec des tiers, les types de données partagés avec des tiers, comment, pourquoi, et ainsi de suite.

Les données ne peuvent être traitées que s'il existe une base légale pour le faire, telle que définie par le règlement. En général, cela signifie que pour traiter les données d'une personne concernée sur une base légale, cela doit être fait conformément à des obligations légales, ou uniquement après avoir obtenu un consentement explicite, bien informé et sans ambiguïté de la personne concernée.

Étant donné que certains aspects du règlement peuvent évoluer avec le temps, afin d'éviter la diffusion d'informations obsolètes, il peut être préférable de s'informer sur le règlement auprès d'une source faisant autorité, plutôt que de simplement inclure les informations pertinentes ici dans la documentation du paquet (qui peut devenir obsolète à mesure que le règlement évolue).

[EUR-Lex](https://eur-lex.europa.eu/) (une partie du site officiel de l'Union européenne qui fournit des informations sur le droit de l'UE) fournit des informations détaillées sur le GDPR/DSGVO, disponibles en 24 langues différentes (au moment de la rédaction de ce document) et proposées au téléchargement au format PDF. Je recommande vivement de lire les informations qu'ils fournissent pour en savoir plus sur le GDPR/DSGVO :
- [RÈGLEMENT (UE) 2016/679 DU PARLEMENT EUROPÉEN ET DU CONSEIL](https://eur-lex.europa.eu/legal-content/FR/TXT/?uri=celex:32016R0679)

Sinon, un bref aperçu (non officiel) du GDPR/DSGVO est disponible sur Wikipedia :
- [Règlement général sur la protection des données](https://fr.wikipedia.org/wiki/R%C3%A8glement_g%C3%A9n%C3%A9ral_sur_la_protection_des_donn%C3%A9es)

---


Dernière mise à jour : 1 janvier 2027 (2027.01.01).
