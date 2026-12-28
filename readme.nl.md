## Documentatie voor phpMussel v3 (Nederlands).

### Inhoud
- 1. [PREAMBULE](#user-content-SECTION1)
- 2. [HOE TE INSTALLEREN](#user-content-SECTION2)
- 3. [HOE TE GEBRUIKEN](#user-content-SECTION3)
- 4. [PHPMUSSEL UITBREIDEN](#user-content-SECTION4)
- 5. [CONFIGURATIEOPTIES](#user-content-SECTION5)
- 6. [SIGNATUREFORMAAT](#user-content-SECTION6)
- 7. [BEKENDE COMPATIBILITEITSPROBLEMEN](#user-content-SECTION7)
- 8. [VEELGESTELDE VRAGEN (FAQ)](#user-content-SECTION8)
- 9. [JURIDISCHE INFORMATIE](#user-content-SECTION9)

*Over de vertalingen: Mijn moedertaal is Engels. Omdat dit een gratis en open-source hobbyproject is dat geen inkomsten genereert, en de te vertalen inhoud waarschijnlijk verandert naarmate de functies en mogelijkheden van het project veranderen, heeft het voor mij geen zin om geld aan vertalingen uit te geven. Omdat ik de enige auteur/ontwikkelaar/beheerder van het project ben en geen polyglot ben, is de kans groot dat vertalingen die ik maak fouten bevatten. Helaas zal dat waarschijnlijk niet veranderen. Als u zulke fouten vindt, wordt uw hulp bij het corrigeren ervan zeer op prijs gesteld. Pull-requests zijn welkom en worden aangemoedigd. Als u anders moeilijk met deze fouten overweg kunt, raadpleeg dan de oorspronkelijke Engelse tekst. Als een vertaling onherstelbaar onbegrijpelijk is, laat me dan weten welke, en ik kan deze verwijderen. Als u niet weet hoe u een pull-request maakt, vraag het dan gerust; ik kan u helpen.*

---


### 1. <a name="SECTION1"></a>PREAMBULE

Dank u voor het gebruiken van phpMussel, een PHP-script ontwikkeld om trojans, virussen, malware en andere bedreigingen te ontworpen, binnen bestanden geüpload naar uw systeem waar het script is haakte, gebaseerd op de signatures van ClamAV en anderen.

[PHPMUSSEL](https://phpmussel.github.io/) COPYRIGHT 2013 en verder GNU/GPLv2 van [Caleb M (Maikuolan)](https://github.com/Maikuolan).

Dit script is gratis software; u kunt, onder de voorwaarden van de GNU General Public License zoals gepubliceerd door de Free Software Foundation, herdistribueren en/of wijzigen dit; ofwel versie 2 van de Licentie, of (naar uw keuze) enige latere versie. Dit script wordt gedistribueerd in de hoop dat het nuttig zal zijn, maar ZONDER ENIGE GARANTIE; zonder zelfs de impliciete garantie van VERKOOPBAARHEID of GESCHIKTHEID VOOR EEN BEPAALD DOEL. Zie de GNU General Public License voor meer informatie, gelegen in het `LICENSE.txt` bestand en ook beschikbaar uit:
- <https://www.gnu.org/licenses/>.
- <https://opensource.org/licenses/>.

Speciale dank aan [ClamAV](https://www.clamav.net/) zowel voor project inspiratie en voor de signatures dat dit script maakt gebruik daarvan, zonder welke, het script zou waarschijnlijk niet bestaan, of op zijn best, zou heeft zeer beperkte waarde.

Speciale dank aan GitHub en Bitbucket voor het hosten van de project-bestanden, en de extra bronnen van een aantal signatures gebruikt door phpMussel: [PhishTank](https://www.phishtank.com/), [NLNetLabs](https://nlnetlabs.nl/), [Malware.Expert](https://malware.expert/) en anderen, en speciale dank aan allen die het project steunen, aan iemand anders die ik anders misschien vergeten te vermelden, en voor u, voor het gebruik van het script.

---


### 2. <a name="SECTION2"></a>HOE TE INSTALLEREN

#### 2.0 INSTALLEREN MET COMPOSER

De aanbevolen manier om phpMussel v3 te installeren is via Composer.

Gemakshalve, u kunt de meest benodigde phpMussel-afhankelijkheden installeren via de oude hoofd phpMussel-repository:

`composer require phpmussel/phpmussel`

Als alternatief, u kunt individueel kiezen welke afhankelijkheden u nodig heeft bij uw implementatie. Het is heel goed mogelijk dat u alleen specifieke afhankelijkheden wilt en niet alles nodig heeft.

Om iets met phpMussel te doen, heb u de phpMussel core codebase nodig:

`composer require phpmussel/core`

Biedt een frontend administratieve faciliteit voor phpMussel:

`composer require phpmussel/frontend`

Biedt automatisch scannen van bestandsuploads voor uw website:

`composer require phpmussel/web`

Biedt de mogelijkheid om phpMussel te gebruiken als een interactieve CLI-modus applicatie:

`composer require phpmussel/cli`

Biedt een brug tussen phpMussel en PHPMailer, zodat phpMussel kan gebruiken PHPMailer voor tweefactorauthenticatie, e-mailmelding over geblokkeerde bestandsuploads, enz:

`composer require phpmussel/phpmailer`

Om phpMussel alles te laten detecteren, moet u signatures installeren. Daar is geen specifiek pakket voor dat. Raadpleeg het volgende gedeelte van dit document om signatures te installeren.

Als u Composer niet wilt gebruiken, u kunt ook voorverpakte ZIP's vanaf hier downloaden:

https://github.com/phpMussel/Examples

De voorverpakte ZIP's bevatten alle bovengenoemde afhankelijkheden, evenals alle standaard phpMussel-signatuurbestanden, samen met enkele voorbeelden voor het gebruik van phpMussel bij uw implementatie.

#### <a name="INSTALLING_SIGNATURES"></a>2.1 SIGNATURES INSTALLEREN

Signatures zijn vereist door phpMussel voor het opsporen van specifieke bedreigingen. Er zijn 2 hoofdmethoden om signatures te installeren:

1. Genereer signatures met behulp van "SigTool" en installeer handmatig.
2. Download signatures van "phpMussel/Signatures" of "phpMussel/Examples" en installeer handmatig.

##### 2.1.0 Genereer signatures met behulp van "SigTool" en installeer handmatig.

*Zien: [SigTool documentatie](https://github.com/phpMussel/SigTool#documentation).*

*Let ook op: SigTool verwerkt alleen de signatures van ClamAV. Om signatures van andere bronnen te verkrijgen, zoals die speciaal geschreven voor phpMussel, die de signatures bevat die nodig zijn voor het detecteren van phpMussel's testvoorbeelden, zal deze methode moeten worden aangevuld met een van de andere hier genoemde methoden.*

##### 2.1.1 Download signatures van "phpMussel/Signatures" of "phpMussel/Examples" en installeer handmatig.

Allereerst, ga naar [phpMussel/Signatures](https://github.com/phpMussel/Signatures). De repository bevat verschillende GZ-gecomprimeerde signatuurbestanden. Download de bestanden die u nodig hebt, decomprimeer ze, en kopieer ze naar de signatuurbestandsmap van uw installatie.

Alternatief, download de meest recente ZIP van [phpMussel/Examples](https://github.com/phpMussel/Examples). Vervolgens u kunt de signatures uit dat archief naar uw installatie kopiëren/plakken.

---


### 3. <a name="SECTION3"></a>HOE TE GEBRUIKEN

#### 3.0 PHPMUSSEL CONFIGUREREN

Na het installeren van phpMussel heb u een configuratiebestand nodig zodat u het kunt configureren. phpMussel-configuratiebestanden kunnen worden opgemaakt als INI- of YML-bestanden. Als u werkt met een van de voorbeeld-ZIP's, heeft u al twee voorbeeldconfiguratiebestanden beschikbaar, `phpmussel.ini` en `phpmussel.yml`; u kunt een van die kiezen om uit te werken, als u dat wilt. Als u niet werkt vanuit een van de voorbeeld-ZIP's, moet u een nieuw bestand maken.

Als u tevreden bent met de standaard configuratie voor phpMussel en u wilt niets veranderen, dan kunt u een leeg bestand gebruiken als uw configuratiebestand. Alles wat niet door uw configuratiebestand is geconfigureerd gebruikt de standaard, dus u hoeft alleen iets expliciet te configureren als u wilt dat het anders is dan de standaard (dit betekent dat een leeg configuratiebestand ervoor zorgt dat phpMussel de standaardconfiguratie gebruikt).

Als u de phpMussel frontend wilt gebruiken, u kunt alles configureren vanaf de frontend configuratiepagina. Maar sinds v3 wordt frontend login-informatie opgeslagen in uw configuratiebestand, dus om in te loggen op de frontend, moet u op zijn minst een account configureren om in te loggen, en vanaf daar u kunt inloggen en de frontend configuratiepagina gebruiken om al het andere te configureren.

De onderstaande fragmenten voegen een nieuw account toe aan de frontend met de gebruikersnaam "admin" en het wachtwoord "password".

Voor INI-bestanden:

```INI
[user.admin]
password='$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK'
permissions='1'
```

Voor YML-bestanden:

```YAML
user.admin:
 password: "$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK"
 permissions: 1
```

U kunt uw configuratie een naam geven die u maar wilt (zolang u de extensie ervan behoudt, zodat phpMussel weet welk formaat het gebruikt), en u kunt hem opbergen waar u maar wilt. U kunt phpMussel vertellen waar het uw configuratiebestand kunt vinden door het pad op te geven bij het instantiëren van de lader. Als er geen pad wordt opgegeven, probeert phpMussel het te lokaliseren binnen de bovenliggende map van de vendorsmap.

In sommige omgevingen, zoals Apache, is het zelfs mogelijk om een punt aan de voorkant van uw configuratie te plaatsen om deze te verbergen en openbare toegang te voorkomen.

Raadpleeg het configuratiegedeelte van dit document voor meer informatie over de verschillende configuratierichtlijnen die beschikbaar zijn voor phpMussel.

#### 3.1 PHPMUSSEL CORE

Ongeacht hoe u phpMussel wilt gebruiken, bijna elke implementatie zal minimaal zoiets bevatten:

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
```

Zoals de namen van deze klassen aangeven, de loader is verantwoordelijk voor het voorbereiden van de basisbehoeften van het gebruik van phpMussel, en de scanner is verantwoordelijk voor alle kernscanfunctionaliteit.

De constructor voor de loader accepteert vijf parameters, allemaal optioneel.

```PHP
public function __construct(
    string $ConfigurationPath = '',
    string $CachePath = '',
    string $QuarantinePath = '',
    string $SignaturesPath = '',
    string $VendorPath = ''
)
```

De eerste parameter is het volledige pad naar uw configuratiebestand. Indien weggelaten, zoekt phpMussel naar een configuratiebestand met de naam `phpmussel.ini` of `phpmussel.yml` in de bovenliggende map van de vendor-map.

De tweede parameter is het pad naar een map die u toestaat phpMussel te gebruiken voor caching en tijdelijke bestandsopslag. Indien weggelaten, phpMussel zal proberen een nieuwe map te maken, genaamd `phpmussel-cache`, in de bovenliggende map van de vendor-map. Als u dit pad zelf wilt specificeren, het beste een lege map te kiezen om ongewenst verlies van andere gegevens in de opgegeven map te voorkomen.

De derde parameter is het pad naar een map die u phpMussel toestaat te gebruiken voor zijn quarantaine. Indien weggelaten, phpMussel zal proberen een nieuwe map te maken, genaamd `phpmussel-quarantine`, in de bovenliggende map van de vendor-map. Als u dit pad zelf wilt specificeren, het beste een lege map te kiezen om ongewenst verlies van andere gegevens in de opgegeven map te voorkomen. Het wordt ten zeerste aanbevolen om openbare toegang tot de map die voor quarantaine wordt gebruikt te voorkomen.

De vierde parameter is het pad naar de map met de signatuurbestanden voor phpMussel. Indien weggelaten, phpMussel zal proberen te zoeken naar de signatuurbestanden in een map met de naam `phpmussel-signatures` in de bovenliggende map van de vendor-map.

De vijfde parameter is het pad naar uw vendor-map. Het mag nooit naar iets anders verwijzen. Indien weggelaten, phpMussel zal proberen deze map zelf te lokaliseren. Deze parameter is bedoeld om de integratie met implementaties die mogelijk niet noodzakelijk dezelfde structuur hebben als een typisch Composer-project te vergemakkelijken.

De constructor voor de scanner accepteert slechts één parameter en deze is verplicht: Het geïnstantieerde loader-object. Aangezien het door verwijzing wordt doorgegeven, moet de loader worden geïnstantieerd naar een variabele (instantiëren van de loader direct in de parameters van de scanner is niet de juiste manier om phpMussel te gebruiken).

```PHP
public function __construct(\phpMussel\Core\Loader &$Loader)
```

#### 3.2 AUTOMATISCH SCANNEN VAN BESTANDEN UPLOADEN

Om de uploadhandler te instantiëren:

```PHP
$Web = new \phpMussel\Web\Web($Loader, $Scanner);
```

Voor het scannen van bestandsuploads:

```PHP
$Web->scan();
```

Optioneel, phpMussel kan proberen de namen van uploads te herstellen voor het geval er iets mis is, als u wilt:

```PHP
$Web->demojibakefier();
```

Als compleet voorbeeld:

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

*Probeert het bestand `ascii_standard_testfile.txt` te uploaden, een onschadelijk bestand dat uitsluitend is bedoeld om phpMussel te testen:*

![Screenshot](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/web-v3.0.0-alpha2.png)

#### 3.3 CLI-MODUS

Om de CLI-handler te instantiëren:

```PHP
$CLI = new \phpMussel\CLI\CLI($Loader, $Scanner);
```

Als compleet voorbeeld:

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

#### 3.4 FRONTEND

Om de front-end te instantiëren:

```PHP
$FrontEnd = new \phpMussel\FrontEnd\FrontEnd($Loader, $Scanner);
```

Als compleet voorbeeld:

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

#### 3.5 SCANNER-API

U kunt de phpMussel scanner-API ook in andere programma's en scripts implementeren, als u dat wilt.

Als compleet voorbeeld:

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

Het belangrijkste onderdeel dat uit dat voorbeeld moet worden opgemerkt, is de `scan()`-methode. De `scan()`-methode accepteert twee parameters:

```PHP
public function scan(mixed $Files, int $Format = 0): mixed
```

De eerste parameter kan een string of een array zijn en vertelt de scanner wat hij moet scannen. Het kan een string zijn die een specifiek bestand of een specifieke map aangeeft, of een array van dergelijke strings om meerdere bestanden/mappen op te geven.

Wanneer het een string is, moet het verwijzen naar waar de gegevens kunnen worden gevonden. Wanneer het een array is, moeten de array-sleutels de oorspronkelijke namen van de te scannen items aangeven, en moeten de waarden verwijzen naar waar de gegevens kunnen worden gevonden.

De tweede parameter is een integer en vertelt de scanner hoe deze de scanresultaten moet retourneren.

Geef 1 op om de scanresultaten te retourneren als een array voor elk item dat wordt gescand als integers.

Deze integers hebben de volgende betekenis:

Resultaten | Beschrijving
--:|:--
-5 | Betekent dat de scan om andere redenen niet is voltooid.
-4 | Betekent dat de data niet konden worden gescand vanwege encryptie.
-3 | Betekent problemen werden aangetroffen met de phpMussel signatuurbestanden.
-2 | Betekent dat beschadigd gegevens tijdens de scan werd ontdekt en dus de scan niet voltooid.
-1 | Betekent dat uitbreidingen of addons vereist door PHP om de scan te voeren werd ontbraken zijn en dus de scan niet voltooid.
0 | Betekent dat het scandoel bestaat niet en dus was er niets te scannen.
1 | Betekent dat het doel met succes werden gescand en geen problemen gedetecteerd.
2 | Betekent dat het doel met succes werd gescand en problemen werden gedetecteerd.

Geef 2 op om de scanresultaten als boolean te retourneren.

Resultaten | Beschrijving
:-:|:--
`true` | Er zijn problemen gedetecteerd (scandoel is slecht/gevaarlijk).
`false` | Er zijn geen problemen gevonden (scandoel is waarschijnlijk in orde).

Geef 3 op om de scanresultaten als een array te retourneren voor elk item dat wordt gescand als voor mensen leesbare tekst.

*Voorbeeld output:*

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

Geef 4 op om de scanresultaten te retourneren als tekst die voor mensen leesbaar is (zoals 3, maar geïmplodeerd).

*Voorbeeld output:*

```
Detected phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)! Detected phpMussel-Testfile.CoEx (coex_testfile.rtf)! Detected encrypted archive or container; Encrypted archives and containers not permitted (encrypted.zip)!
```

Geef *ieder andere waarde* op om opgemaakte tekst te retourneren (d.w.z., de scanresultaten die worden gezien bij gebruik van CLI).

*Voorbeeld output:*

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

##### Gedeeltelijke scans

Soms kan phpMussel niet alles scannen wat een doel bevat. Dit kan gebeuren wanneer het doel groter is dan `scannable_threshold`, wanneer de inhoud van een gecomprimeerd bestand of archief wordt afgekapt bij een van de limieten die tijdens het uitpakken worden toegepast (zoals `max_decompressed_entry_size` en `max_decompressed_total_size`), of wanneer een archief of document versleuteld is en `block_encrypted_archives` is uitgeschakeld. In zulke gevallen wordt het doel niet geblokkeerd, en wat gescand kon worden, wordt als zonder problemen gemeld. Om onderscheid te maken tussen "geen problemen gevonden" en "geen problemen gevonden, maar niet alles kon worden gecontroleerd", houdt de scanner zulke doelen bij:

- `$Scanner->wasPartial()` geeft `true` terug wanneer een doel in de meest recente scan slechts gedeeltelijk kon worden gescand.
- `$Loader->ScanResultsPartial` is een array van de doelen die slechts gedeeltelijk werden gescand. De sleutels zijn de namen van de doelen (zoals gebruikt in de scanresultaten), en de waarden zijn arrays van de redenen: `scannable_threshold` (de groottelimiet voor scanbare gegevens), `decompression_limit` (het decomprimeren werd afgekapt), `archive_limit` (de inhoud van een archief werd afgekapt) of `encrypted` (de inhoud was versleuteld).
- De opgemaakte tekst die wordt teruggegeven voor doelen zonder problemen (bijvoorbeeld de uitvoer bij gebruik van de CLI-modus) zegt "No problems found, but the scan was only partial." in plaats van "No problems found."

De andere retourformaten (gehele getallen, booleaanse waarden en tekst zonder opmaak) worden niet beïnvloed.

*Zie ook: [Hoe krijgt u toegang tot specifieke gegevens over bestanden als ze worden gescand?](#user-content-SCAN_DEBUGGING)*

#### 3.6 TWEE-FACTOR AUTHENTICATIE

Het is mogelijk om de frontend veiliger te maken door twee-factor authenticatie ("2FA") in te schakelen. Bij inloggen met een account waarvoor 2FA is ingeschakeld, een e-mail wordt verzonden naar het e-mailadres dat aan dat account is gekoppeld. Deze e-mail bevat een "2FA-code", die de gebruiker vervolgens moet invoeren, in aanvulling op de gebruikersnaam en het wachtwoord, om te kunnen inloggen met dat account. Dit betekent dat het verkrijgen van een accountwachtwoord niet genoeg is voor een hacker of potentiële aanvaller om zich bij dat account te kunnen aanmelden, omdat ze ook al toegang moeten hebben tot het e-mailadres dat aan dat account is gekoppeld om de 2FA-code die aan de sessie is gekoppeld te kunnen ontvangen en gebruiken, daarmee het frontend veiliger maken.

Nadat u PHPMailer heeft geïnstalleerd, moet u de configuratie-richtlijnen voor PHPMailer invullen via de configuratiepagina of het configuratiebestand van phpMussel. Meer informatie over deze configuratie-richtlijnen is opgenomen in de configuratiesectie van dit document. Nadat u de PHPMailer-configuratie-richtlijnen hebt ingevuld, stelt u `enable_two_factor` in op `true`. Twee-factor authenticatie moet nu worden ingeschakeld.

Volgende, u moet een e-mailadres koppelen aan een account, zodat phpMussel weet waar 2FA-codes moeten worden verzonden wanneer hij zich aanmeldt met dat account. Om dit te doen, gebruik het e-mailadres als de gebruikersnaam voor het account (b.v., `foo@bar.tld`), of neem het e-mailadres op als onderdeel van de gebruikersnaam op dezelfde manier als bij het normaal verzenden van een e-mail (b.v., `Foo Bar <foo@bar.tld>`).

---


### 4. <a name="SECTION4"></a>PHPMUSSEL UITBREIDEN

phpMussel is ontworpen met het oog op uitbreidbaarheid. Pull-aanvragen naar de repositories van de phpMussel-organisatie en [bijdragen](https://github.com/phpMussel/.github/blob/master/CONTRIBUTING.md) in het algemeen zijn altijd welkom. Ook, als u phpMussel moet aanpassen of uitbreiden op manieren die niet geschikt zijn om die specifieke repositories bij te dragen, dat is zeker mogelijk (b.v., voor aanpassingen of uitbreidingen die specifiek zijn voor uw specifieke implementatie, die kan niet worden gepubliceerd vanwege vertrouwelijkheid of privacybehoeften binnen uw organisatie, of die bij voorkeur in hun eigen repository worden gepubliceerd, zoals voor plug-ins en nieuwe Composer-pakketten die phpMussel vereisen).

Sinds v3 bestaat alle phpMussel-functionaliteit als klassen, wat betekent dat in sommige gevallen de [objectoverervingsmechanismen](https://www.php.net/manual/en/language.oop5.inheritance.php) van PHP een gemakkelijke en geschikte manier kunnen zijn om phpMussel uit te breiden.

phpMussel biedt ook zijn eigen mechanismen voor uitbreidbaarheid. Vóór v3 was het mechanisme dat de voorkeur heeft het geïntegreerde plug-insysteem voor phpMussel. Sinds v3 is het mechanisme dat de voorkeur heeft de events orchestrator.

Boilerplate-code voor het uitbreiden van phpMussel en voor het schrijven van nieuwe plug-ins is publiekelijk beschikbaar op de [boilerplates-repository](https://github.com/phpMussel/plugin-boilerplates). Inbegrepen is ook een lijst van [alle momenteel ondersteunde evenementen](https://github.com/phpMussel/plugin-boilerplates/tree/master/boilerplate-v3#currently-supported-events) en meer gedetailleerde instructies over het gebruik van de boilerplate-code.

Je zult merken dat de structuur van de v3-boilerplate-code identiek is aan de structuur van de verschillende phpMussel v3-repositories bij de phpMussel-organisatie. Dat is geen toeval. Waar mogelijk zou ik aanraden om de v3-boilerplate-code te gebruiken voor uitbreidingsdoeleinden en vergelijkbare ontwerpprincipes te gebruiken als die van phpMussel v3 zelf. Als u ervoor kiest om uw nieuwe extensie of plug-in te publiceren, kunt u Composer-ondersteuning ervoor integreren, en het zou dan theoretisch mogelijk moeten zijn voor anderen om uw extensie of plug-in op exact dezelfde manier te gebruiken als phpMussel v3 zelf, door het simpelweg samen met hun andere Composer-afhankelijkheden, en het toepassen van alle noodzakelijke event handlers bij hun implementatie. (Natuurlijk, vergeet niet om instructies bij uw publicaties te voegen, zodat anderen op de hoogte zijn van eventuele noodzakelijke event handlers en alle andere informatie die nodig kan zijn voor de juiste installatie en gebruik van uw publicatie).

---


### 5. <a name="SECTION5"></a>CONFIGURATIEOPTIES

Hieronder volgt een lijst met de configuratierichtlijnen die door phpMussel zijn geaccepteerd, samen met een beschrijving van hun doel en functie.

```
Configuratie (v3)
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

#### "core" (Categorie)
Algemene configuratie (elke kernconfiguratie die niet tot andere categorieën behoort).

##### "scan_log" `[string]`
- Bestandsnaam van het bestand te opnemen alle scanresultaten. Geef een bestandsnaam of laat leeg om te uitschakelen.

Handige tip: U kunt datum-/tijdinformatie aan de namen van logbestanden toevoegen door tijdelijke aanduidingen voor de tijdnotatie te gebruiken. Beschikbare tijdelijke aanduidingen voor tijdnotatie worden weergegeven bij <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "scan_log_serialized" `[string]`
- Bestandsnaam van het bestand te opnemen alle scanresultaten (formaat is geserialiseerd). Geef een bestandsnaam of laat leeg om te uitschakelen.

Handige tip: U kunt datum-/tijdinformatie aan de namen van logbestanden toevoegen door tijdelijke aanduidingen voor de tijdnotatie te gebruiken. Beschikbare tijdelijke aanduidingen voor tijdnotatie worden weergegeven bij <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "error_log" `[string]`
- Een bestand voor het vastleggen van gedetecteerde niet-fatale fouten. Geef een bestandsnaam op, of laat leeg om uit te schakelen.

Handige tip: U kunt datum-/tijdinformatie aan de namen van logbestanden toevoegen door tijdelijke aanduidingen voor de tijdnotatie te gebruiken. Beschikbare tijdelijke aanduidingen voor tijdnotatie worden weergegeven bij <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "outbound_request_log" `[string]`
- Een bestand voor het loggen van de resultaten van eventuele uitgaande verzoeken. Geef een bestandsnaam op, of laat leeg om uit te schakelen.

Handige tip: U kunt datum-/tijdinformatie aan de namen van logbestanden toevoegen door tijdelijke aanduidingen voor de tijdnotatie te gebruiken. Beschikbare tijdelijke aanduidingen voor tijdnotatie worden weergegeven bij <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "truncate" `[string]`
- Logbestanden afkappen wanneer ze een bepaalde grootte bereiken? Waarde is de maximale grootte in B/KB/MB/GB/TB waartoe een logbestand kan groeien voordat het wordt afgekapt. De standaardwaarde van 0KB schakelt het afkappen uit (logbestanden kunnen onbeperkt groeien). Notitie: Van toepassing op individuele logbestanden! De groottes van logbestanden worden niet bij elkaar opgeteld.

##### "log_rotation_limit" `[int]`
- Logrotatie beperkt het aantal logbestanden dat op elk moment zou moeten bestaan. Wanneer nieuwe logbestanden worden gemaakt en het totale aantal logbestanden de opgegeven limiet overschrijdt, wordt de opgegeven actie uitgevoerd. U kunt hier de gewenste limiet opgeven. Een waarde van 0 zal logrotatie uitschakelen.

##### "log_rotation_action" `[string]`
- Logrotatie beperkt het aantal logbestanden dat op elk moment zou moeten bestaan. Wanneer nieuwe logbestanden worden gemaakt en het totale aantal logbestanden de opgegeven limiet overschrijdt, wordt de opgegeven actie uitgevoerd. U kunt hier de gewenste actie opgeven.

```
log_rotation_action
├─Delete ("De oudste logbestanden verwijderen, totdat de limiet niet langer wordt overschreden.")
└─Archive ("Eerst de oudste logbestanden archiveren en vervolgens verwijderen, totdat de limiet niet langer wordt overschreden.")
```

##### "timezone" `[string]`
- Dit wordt gebruikt om de te gebruiken tijdzone op te geven (bijv. Africa/Cairo, America/New_York, Asia/Tokyo, Australia/Perth, Europe/Berlin, Pacific/Guam, enz.). Geef "SYSTEM" op om PHP dit automatisch voor u te laten afhandelen.

```
timezone
├─SYSTEM ("De standaardtijdzone van het systeem gebruiken.")
├─UTC ("UTC")
└─…Anders
```

##### "time_offset" `[int]`
- Tijdzone-offset in minuten.

##### "time_format" `[string]`
- De datum notatie gebruikt door phpMussel. Extra opties kunnen worden toegevoegd op aanvraag.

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
└─…Anders
```

__*Tijdelijke aanduiding – Uitleg – Voorbeeld gebaseerd op 2024-04-30T18:27:49+08:00.*__<br />
`{yyyy}` – Het jaartal – B.v., 2024.<br />
`{yy}` – Het afgekorte jaartal – B.v., 24.<br />
`{Mon}` – De afgekorte naam van de maand (in het Engels) – B.v., Apr.<br />
`{mm}` – De maand met voorloopnullen – B.v., 04.<br />
`{m}` – De maand – B.v., 4.<br />
`{Day}` – De afgekorte naam van de dag (in het Engels) – B.v., Tue.<br />
`{dd}` – De dag met voorloopnullen – B.v., 30.<br />
`{d}` – De dag – B.v., 30.<br />
`{hh}` – Het uur met voorloopnullen (gebruikt 24-uurs tijd) – B.v., 18.<br />
`{h}` – Het uur (gebruikt 24-uurs tijd) – B.v., 18.<br />
`{ii}` – De minuut met voorloopnullen – B.v., 27.<br />
`{i}` – De minuut – B.v., 27.<br />
`{ss}` – De seconde met voorloopnullen – B.v., 49.<br />
`{s}` – De seconde – B.v., 49.<br />
`{tz}` – De tijdzone (zonder dubbele punt) – B.v., +0800.<br />
`{t:z}` – De tijdzone (met dubbele punt) – B.v., +08:00.

##### "ipaddr" `[string]`
- Waar is het IP-adres van inkomende verzoeken te vinden? Handig voor diensten zoals Cloudflare. Standaard = REMOTE_ADDR. WAARSCHUWING: Verander dit niet, tenzij u de gevolgen begrijpt.

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (Standaard)")
└─…Anders
```

Zie ook:
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid forwarded_for configuration directive](https://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### "delete_on_sight" `[bool]`
- Het inschakelen van dit richtlijn zal instrueren het script om elke gescande geprobeerd bestand upload dat gecontroleerd tegen elke detectie criteria te proberen onmiddellijk verwijderen, via signatures of anderszins. Bestanden vastbesloten te zijn schoon zal niet worden aangeraakt. In het geval van archieven, het hele archief wordt verwijderd, ongeacht of niet het overtredende bestand is slechts één van meerdere bestanden vervat in het archief. Voor het geval van bestand upload scannen, doorgaans, het is niet nodig om dit richtlijn te inschakelen, omdat doorgaans, PHP zal automatisch zuiveren de inhoud van zijn cache wanneer de uitvoering is voltooid, wat betekent dat het doorgans zal verwijdert ieder bestanden geüpload doorheen aan de server tenzij ze zijn verhuisd, gekopieerd of verwijderd alreeds. Dit richtlijn is toegevoegd hier als een extra maatregel van veiligheid voor degenen wier kopies van PHP misschien niet altijd gedragen op de manier verwacht. False = Na het scannen, met rust laten het bestand [Standaard]; True = Na het scannen, als niet schoon, onmiddellijk verwijderen.

##### "lang" `[string]`
- Geef de standaardtaal voor phpMussel op.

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
- Waar mogelijk lokaliseren volgens HTTP_ACCEPT_LANGUAGE? True = Ja [Standaard]; False = Nee.

##### "scan_cache_expiry" `[int]`
- Hoe lang moeten phpMussel cache de resultaten van de scan? Waarde is het aantal seconden dat de resultaten van het scannen moet wordt gecached voor. Standaard is 21600 seconden (6 uur); Een waarde van 0 zal uitschakelen caching de resultaten van de scan.

##### "maintenance_mode" `[bool]`
- Inschakelen de onderhoudsmodus? True = Ja; False = Nee [Standaard]. Schakelt alles anders dan het frontend uit. Soms nuttig bij het bijwerken van uw CMS, frameworks, enz.

##### "statistics" `[bool]`
- Track phpMussel gebruiksstatistieken? True = Ja; False = Nee [Standaard].

##### "hide_version" `[bool]`
- Versleutelingsinformatie uit logs en pagina-uitvoer verbergen? True = Ja; False = Nee [Standaard].

##### "disabled_channels" `[string]`
- Dit kan worden gebruikt om te voorkomen dat phpMussel bepaalde kanalen gebruikt bij het verzenden van verzoeken.

```
disabled_channels
├─GitHub ("GitHub")
├─BitBucket ("BitBucket")
├─VirusTotal_HTTPS ("VirusTotal (HTTPS)")
└─VirusTotal_HTTP ("VirusTotal (HTTP)")
```

##### "request_proxy" `[string]`
- Als u wilt dat uitgaande verzoeken via een proxy worden verzonden, geeft u hier die proxy op. Indien dit niet het geval is, laat u dit veld leeg.

##### "request_proxyauth" `[string]`
- Als u uitgaande verzoeken via een proxy verzendt en als die proxy een gebruikersnaam en wachtwoord vereist, geeft u die gebruikersnaam en dat wachtwoord hier op (bijv. `user:pass`). Indien dit niet het geval is, laat u dit veld leeg.

##### "default_timeout" `[int]`
- Standaard time-out om te gebruiken voor externe verzoeken? Standaard = 12 seconden.

#### "signatures" (Categorie)
Configuratie voor signatures, signatuurbestanden, enz.

##### "active" `[string]`
- Een lijst van de actief signatuurbestanden, gescheiden door komma's. Notitie: Signatuurbestanden moeten eerst worden geïnstalleerd voordat u ze kunt activeren. Om de testbestanden correct te laten werken, moeten de signatuurbestanden worden geïnstalleerd en geactiveerd.

##### "fail_silently" `[bool]`
- Moet phpMussel rapporteren wanneer signatuurbestanden zijn ontbrekend of beschadigd? Als `fail_silently` is uitgeschakeld, ontbrekende en beschadigde bestanden zal worden gerapporteerd op het scannen, en als `fail_silently` is ingeschakeld, ontbrekende en beschadigde bestanden zal zijn genegeerd, met het scannen rapporten voor het bestanden die er geen problemen. Dit moet in het algemeen met rust gelaten worden tenzij u ervaart mislukt of soortgelijke problemen. False = Uitgeschakeld; True = Ingeschakeld [Standaard].

##### "fail_extensions_silently" `[bool]`
- Moet phpMussel rapporteren wanneer extensies zijn ontbreken? Als `fail_extensions_silently` is uitgeschakeld, ontbrekende extensies zal worden gerapporteerd op het scannen, en als `fail_extensions_silently` is ingeschakeld, ontbrekende extensies zal zijn genegeerd, met het scannen rapporten voor het bestanden die er geen problemen. Het uitschakelen van dit richtlijn kunt mogelijk verhogen van uw veiligheid, maar kunt ook leiden tot een toename van valspositieven. False = Uitgeschakeld; True = Ingeschakeld [Standaard].

##### "detect_adware" `[bool]`
- Moet phpMussel verwerken signatures voor het detecteren van adware? False = Nee; True = Ja [Standaard].

##### "detect_joke_hoax" `[bool]`
- Moet phpMussel verwerken signatures voor het detecteren van grap/beetnemerij malware/virussen? False = Nee; True = Ja [Standaard].

##### "detect_pua_pup" `[bool]`
- Moet phpMussel verwerken signatures voor het detecteren van PUAs/PUPs? False = Nee; True = Ja [Standaard].

##### "detect_packer_packed" `[bool]`
- Moet phpMussel verwerken signatures voor het detecteren van verpakkers en verpakt gegevens? False = Nee; True = Ja [Standaard].

##### "detect_shell" `[bool]`
- Moet phpMussel verwerken signatures voor het detecteren van shell scripts? False = Nee; True = Ja [Standaard].

##### "detect_deface" `[bool]`
- Moet phpMussel verwerken signatures voor het detecteren van schendingen/defacements en schenders/defacers? False = Nee; True = Ja [Standaard].

##### "detect_encryption" `[bool]`
- Moet phpMussel versleutelde bestanden detecteren en blokkeren? False = Nee; True = Ja [Standaard].

##### "heuristic_threshold" `[int]`
- Er zijn bepaalde signatures van phpMussel dat zijn bedoeld om verdachte en potentieel kwaadaardige kwaliteiten te identificeren van bestanden wordt geüpload zonder zichzelf om bestanden wordt geüpload te identificeren specifiek als kwaadaardige. Dit "threshold" waarde vertelt phpMussel het maximaal totaalgewicht van verdachte en potentieel kwaadaardige kwaliteiten van bestanden wordt geüpload dat is toelaatbaar voordat deze bestanden worden gemarkeerd als kwaadaardig. De definitie van gewicht in dit verband is het aantal van verdachte en potentieel kwaadaardige kwaliteiten dat zijn geïdentificeerd. Standaard, dit waarde wordt ingesteld op 3. Algemeen, een lagere waarde zal resulteren in meer valspositieven maar meer kwaadaardige bestanden wordt gemarkeerd, terwijl een hogere waarde zal resulteren in minder valspositieven maar minder kwaadaardige bestanden wordt gemarkeerd. Algemeen, het is beste om dit waarde te laten op zijn standaard, tenzij u problemen ondervindt met betrekking tot het.

#### "files" (Categorie)
De details over het omgaan met bestanden tijdens het scannen.

##### "filesize_limit" `[string]`
- Bestandsgrootte limiet in KB. 65536 = 64MB [Standaard]; 0 = Geen limiet (altijd op de greylist), ieder (positief) numerieke waarde aanvaard. Dit kunt handig zijn als uw PHP configuratie beperkt de hoeveelheid van geheugen een proces kunt houden of als u PHP configuratie beperkt het bestandsgrootte van uploads.

##### "filesize_response" `[bool]`
- Wat te doen met bestanden dat overschrijden het bestandsgrootte limiet (als aanwezig). False = Whitelist; True = Blacklist [Standaard].

##### "filetype_whitelist" `[string]`
- Whitelist:

__Hoe dit werkt.__ Als uw systeem vergunningen alleen specifieke bestandstypen te uploaden, of als uw systeem expliciet ontkent bepaalde bestandstypen, specificeren deze bestandstypen in whitelists, blacklists, en greylists kunt toenemen de snelheid waarin scannen is uitgevoerd via vergunningen het script te negeren bepaalde bestandstypen. Formaat is CSV (komma's gescheiden waarden).

__Logische volgorde van de verwerking.__ Als het bestandstype is op de whitelist, niet scannen en niet blokkeren het bestand, en niet controleer het bestand tegen de blacklist of de greylist. Als het bestandstype is op de blacklist, niet scannen het bestand maar blokkeren het niettemin, en niet controleer het bestand tegen de greylist. Als de greylist is leeg of als de greylist is niet leeg en het bestandstype is op de greylist, scannen het bestand als per normaal en bepalen als om het gebaseerd op de resultaten van de scan te blokkeren, maar als de greylist is niet leeg en het bestandstype is niet op de greylist, behandel het bestand alsof op de blacklist, dus om het niet te scannen, maar toch blokkeren het niettemin.

##### "filetype_blacklist" `[string]`
- Blacklist:

__Hoe dit werkt.__ Als uw systeem vergunningen alleen specifieke bestandstypen te uploaden, of als uw systeem expliciet ontkent bepaalde bestandstypen, specificeren deze bestandstypen in whitelists, blacklists, en greylists kunt toenemen de snelheid waarin scannen is uitgevoerd via vergunningen het script te negeren bepaalde bestandstypen. Formaat is CSV (komma's gescheiden waarden).

__Logische volgorde van de verwerking.__ Als het bestandstype is op de whitelist, niet scannen en niet blokkeren het bestand, en niet controleer het bestand tegen de blacklist of de greylist. Als het bestandstype is op de blacklist, niet scannen het bestand maar blokkeren het niettemin, en niet controleer het bestand tegen de greylist. Als de greylist is leeg of als de greylist is niet leeg en het bestandstype is op de greylist, scannen het bestand als per normaal en bepalen als om het gebaseerd op de resultaten van de scan te blokkeren, maar als de greylist is niet leeg en het bestandstype is niet op de greylist, behandel het bestand alsof op de blacklist, dus om het niet te scannen, maar toch blokkeren het niettemin.

##### "filetype_greylist" `[string]`
- Greylist:

__Hoe dit werkt.__ Als uw systeem vergunningen alleen specifieke bestandstypen te uploaden, of als uw systeem expliciet ontkent bepaalde bestandstypen, specificeren deze bestandstypen in whitelists, blacklists, en greylists kunt toenemen de snelheid waarin scannen is uitgevoerd via vergunningen het script te negeren bepaalde bestandstypen. Formaat is CSV (komma's gescheiden waarden).

__Logische volgorde van de verwerking.__ Als het bestandstype is op de whitelist, niet scannen en niet blokkeren het bestand, en niet controleer het bestand tegen de blacklist of de greylist. Als het bestandstype is op de blacklist, niet scannen het bestand maar blokkeren het niettemin, en niet controleer het bestand tegen de greylist. Als de greylist is leeg of als de greylist is niet leeg en het bestandstype is op de greylist, scannen het bestand als per normaal en bepalen als om het gebaseerd op de resultaten van de scan te blokkeren, maar als de greylist is niet leeg en het bestandstype is niet op de greylist, behandel het bestand alsof op de blacklist, dus om het niet te scannen, maar toch blokkeren het niettemin.

##### "check_archives" `[bool]`
- Om de inhoud van archieven proberen te controleer? False = Nee (niet doen controleer); True = Ja (doen controleer) [Standaard]. Ondersteunde: 7Z/7ZIP, AAR, APK, AR/DEB, BZ/BZIP2, CAB, EAR, GZ/GZIP, ISO, JAR, LHA/LZH, LZF, LZMA, PHAR, RAR, TAR, TBZ, TGZ, TXZ, TZST, WAR, XZ, Z, ZIP, ZSTD.

##### "filesize_archives" `[bool]`
- Erven het bestandsgrootte blacklist/whitelist staat om de inhoud van archieven? False = Nee (gewoon greylist alles); True = Ja [Standaard].

##### "filetype_archives" `[bool]`
- Erven het bestandstype blacklist/whitelist staat om de inhoud van archieven? False = Nee (gewoon greylist alles) [Standaard]; True = Ja.

##### "max_recursion" `[int]`
- Maximale recursiediepte limiet voor archieven. Standaard = 3.

##### "block_encrypted_archives" `[bool]`
- Versleutelde archieven en andere versleutelde containers (zoals met een wachtwoord beveiligde pdf-documenten en Microsoft Office-documenten) detecteren en blokkeren? Omdat phpMussel is niet in staat te scannen de inhoud van versleutelde archieven en containers, het is mogelijk dat versleuteling kan worden toegepast door een aanvaller als middel van probeert te omzeilen phpMussel, anti-virus scanners en andere dergelijke beveiligingen. Het blokkeren hiervan zou kunnen helpen om dergelijke risico's te verminderen. Wanneer ze niet worden geblokkeerd, wordt de scan als slechts gedeeltelijk gerapporteerd. False = Nee; True = Ja [Standaard].

##### "max_files_in_archives" `[int]`
- Maximumaantal bestanden dat vanuit archieven moet worden gescand voordat de scan wordt afgebroken. Standaard = 0 (geen maximum).

##### "max_decompressed_entry_size" `[string]`
- De maximale grootte waartoe een afzonderlijk inhoudsbestand mag worden gedecomprimeerd of gedecodeerd wanneer phpMussel gecomprimeerde bestanden (zoals GZ, BZ, XZ, Zstandard, LZMA, Z en LZF), de bestanden in archieven (zoals ZIP, RAR, 7Z, CAB, ISO, LHA, PHAR en AR) scant, evenals de inhoud van PDF-documenten en OLE-samengestelde bestanden (zoals oudere Microsoft Office-documenten). TAR-archieven worden niet beïnvloed, omdat de inhoud ervan niet gecomprimeerd is. Inhoud die deze omvang zou overschrijden, wordt op dit formaat afgekapt. Standaard = 32MB. Een waarde van nul of lager herstelt de standaardinstelling (er is bewust geen instelling voor "geen limiet", omdat phpMussel daardoor kwetsbaar zou worden voor decompressiebommen). Het scannen vereist vele malen meer geheugen dan de omvang van de gegevens die worden gescand, daarom mag deze waarde, net als bij de richtlijn scannable_threshold, niet meer bedragen dan ongeveer een vijfde van het aan PHP toegewezen geheugen (phpMussel verlaagt de limiet automatisch wanneer er voor PHP slechts beperkt geheugen beschikbaar is). Deze waarde mag niet groter zijn dan de totale groottelimiet.

##### "max_decompressed_total_size" `[string]`
- De maximale gecombineerde omvang die alle inhoud, geëxtraheerd uit een enkel archief (zoals ZIP, RAR, 7Z, CAB, ISO, LHA, PHAR of AR), PDF-document of OLE-samengesteld bestand (zoals een verouderd Microsoft Office-document), mag bereiken na decompressie of decodering wanneer phpMussel de inhoud van dat bestand scant. Zodra deze omvang is bereikt, wordt verdere inhoud niet meer geëxtraheerd. Standaard = 128MB. Een waarde van nul of lager herstelt de standaardinstelling. Deze richtlijn is bedoeld om te voorkomen dat een klein bestand bij het decoderen overmatig veel geheugen in beslag neemt. Net als de limiet voor de grootte van een invoer, wordt deze automatisch verlaagd wanneer PHP over weinig geheugen beschikt.

##### "chameleon_from_php" `[bool]`
- Zoeken naar PHP header in bestanden die niet zijn PHP-bestanden noch herkende archieven. False = Uitgeschakeld; True = Ingeschakeld.

##### "can_contain_php_file_extensions" `[string]`
- Een lijst met bestandsextensies die PHP-code mogen bevatten, gescheiden door komma's. Als PHP chameleon aanval detectie is ingeschakeld, zullen bestanden die PHP-code bevatten, met extensies die niet op deze lijst staan, worden gedetecteerd als PHP chameleon aanvallen.

##### "chameleon_from_exe" `[bool]`
- Zoeken naar PHP header in bestanden die niet zijn executables noch herkende archieven en naar executables waarvan de headers zijn onjuist. False = Uitgeschakeld; True = Ingeschakeld.

##### "chameleon_to_archive" `[bool]`
- Detecteer onjuiste headers in archieven en gecomprimeerde bestanden. Ondersteunde: 7Z/7ZIP, AAR, APK, AR/DEB, BZ/BZIP2, CAB, EAR, GZ/GZIP, JAR, LHA/LZH, LZ4, LZIP, RAR, TBZ, TGZ, TXZ, TZST, WAR, XZ, ZIP, ZSTD. False = Uitgeschakeld; True = Ingeschakeld.

##### "chameleon_to_doc" `[bool]`
- Zoeken naar office documenten waarvan headers zijn onjuist. Ondersteunde: DOC, DOCM, DOCX, DOT, DOTM, DOTX, ODF, ODG, ODP, ODS, ODT, OTG, OTP, OTS, OTT, POT, POTM, POTX, PPA, PPAM, PPS, PPSM, PPSX, PPT, PPTM, PPTX, SLDM, SLDX, WIZ, XLA, XLAM, XLM, XLS, XLSB, XLSM, XLSX, XLT, XLTM, XLTX, XLW. False = Uitgeschakeld; True = Ingeschakeld.

##### "chameleon_to_img" `[bool]`
- Zoeken naar beelden waarvan headers zijn onjuist. Ondersteunde: BMP, DIB, PNG, GIF, JPEG, JPG, XCF, PSD, PDD, WEBP. False = Uitgeschakeld; True = Ingeschakeld.

##### "chameleon_to_pdf" `[bool]`
- Zoeken naar PDF-bestanden waarvan headers zijn onjuist. False = Uitgeschakeld; True = Ingeschakeld.

##### "archive_file_extensions" `[string]`
- Herkende archief bestandsextensies (formaat is CSV; moet alleen toevoegen of verwijderen wanneer problemen voorkomen; onnodig verwijderen kan leiden tot valspositieven te verschijnen voor archiefbestanden, terwijl onnodig toevoeging zal effectief whitelist wat u toevoegt van aanval-specifieke detectie; wijzigen met voorzichtigheid; ook noteren dat Dit heeft geen effect op welke archieven kan en niet kan wordt geanalyseerd op inhoudsniveau). De lijst, als is bij standaard, geeft die formaten gebruikt meest vaak door de meeste systemen en CMS, maar opzettelijk is niet noodzakelijk alomvattend.

##### "block_control_characters" `[bool]`
- Blokkeren alle bestanden bevatten controle karakters (andere dan nieuwe regels)? Als u __*ALLEEN*__ uploaden platte tekst, dan u kan inschakelen dit optie te bieden extra bescherming aan uw systeem. Hoewel, als u uploaden iets anders dan platte tekst, inschakelen dit kan leiden tot valspositieven. False = Niet blokkeren [Standaard]; True = Doen blokkeren.

##### "corrupted_exe" `[bool]`
- Corrupte bestanden en verwerking fouten. False = Negeren; True = Blokkeren [Standaard]. Detecteren en blokkeren mogelijk beschadigd PE (Portable Executable) bestanden? Vaak (maar niet altijd), wanneer bepaalde aspecten van een PE-bestand zijn beschadigd of kan niet correct worden verwerkt, het kan wijzen op een virale infectie. De processen gebruikt door de meeste anti-virus programma's om virussen in PE-bestanden te detecteren vereisen de verwerking van die bestanden op bepaalde manieren, dat, als de programmeur van een virus kent, specifiek zal proberen te verhinderen, zodat haar virus onopgemerkt blijven.

##### "decode_threshold" `[string]`
- Drempelwaarde de lengte van onverwerkte gegevens waarbinnen decoderen commando's moeten gedetecteerd worden (in het geval er enige merkbare prestatieproblemen terwijl scannen). Standaard = 512KB. Zero of nulwaarde zal uitschakelen het drempelwaarde (het verwijderen van een dergelijke limiet gebaseerd op bestandsgrootte).

##### "scannable_threshold" `[string]`
- Drempelwaarde de lengte van onverwerkte gegevens dat phpMussel is toegestaan te lezen en scan (in het geval er enige merkbare prestatieproblemen terwijl scannen). Standaard = 32MB. Zero of nulwaarde zal uitschakelen het drempelwaarde. Algemeen, dit waarde moeten niet zijn lagere dan de gemiddelde bestandsgrootte van het bestandsuploads dat u wilt en verwacht te ontvangen aan uw server of website, moeten niet zijn meer dan de filesize_limit richtlijn, en moeten niet zijn meet dan ongeveer een vijfde van de totale toegestane geheugentoewijzing toegekend aan PHP via de "php.ini" configuratiebestand. Dit richtlijn bestaat te proberen om phpMussel te verhinderen van het gebruik van teveel geheugen (dat zou verhinderen het van de mogelijkheid te scannen bestanden met succes boven een bepaalde bestandsgrootte).

##### "allow_leading_trailing_dots" `[bool]`
- Sta voorlopende en achterliggende stippen toe in bestandsnamen? Dit kan soms worden gebruikt om bestanden te verbergen, of om sommige systemen te misleiden om doorverwijzing van mappen mogelijk te maken. False = Niet toestaan [Standaard]. True = Toestaan.

##### "block_macros" `[bool]`
- Probeer u alle bestanden met macro's te blokkeren? Sommige soorten documenten en spreadsheets kunnen uitvoerbare macro's bevatten, waardoor een gevaarlijke potentiële malwarevector wordt geboden. False = Niet blokkeren [Standaard]; True = Doen blokkeren.

##### "only_allow_images" `[bool]`
- Indien ingesteld op true, bestanden die door de scanner worden aangetroffen en geen afbeeldingen zijn, worden direct gemarkeerd, zonder dat ze worden gescand. Dit kan in sommige gevallen de tijd verkorten die nodig is om een scan te voltooien. Standaard ingesteld op false.

##### "entropy_limit" `[float]`
- De entropielimiet voor signatures die genormaliseerde gegevens gebruiken (standaard is 7.7). In deze context wordt entropie gedefinieerd als de shannon-entropie van de inhoud van het bestand dat wordt gescand. Wanneer zowel de entropielimiet als de limiet voor de entropiebestandsgrootte worden overschreden, worden sommige signatures die genormaliseerde gegevens gebruiken genegeerd om het risico op valspositieven te verkleinen.

##### "entropy_filesize_limit" `[string]`
- De limiet voor de bestandsgrootte van entropie voor signatures die genormaliseerde gegevens gebruiken (standaard is 256KB). Wanneer zowel de entropielimiet als de limiet voor de entropiebestandsgrootte worden overschreden, worden sommige signatures die genormaliseerde gegevens gebruiken genegeerd om het risico op valspositieven te verkleinen.

#### "quarantine" (Categorie)
Configuratie voor de quarantaine.

##### "quarantine_key" `[string]`
- phpMussel kan geblokkeerde bestandsuploads in quarantaine plaatsen, als dit is iets wat u wilt doen. Regelmatige gebruikers van phpMussel dat gewoon willen om hun websites of hosting-omgeving te beschermen zonder enige interesse in diep analyseren van gevlagd geprobeerd bestandsuploads moet dit functionaliteit hebben uitgeschakeld, maar elke gebruikers geïnteresseerd in de verdere analyse van gevlagd geprobeerd bestandsuploads voor malware onderzoek of voor soortgelijke zaken moeten inschakelen dit functionaliteit. Quarantaine van gevlagd geprobeerd bestandsuploads kunt ook somtijds helpen bij het opsporen van valspositieven, als dit is iets dat vaak voorkomt voor u. Voor de uitschakelen van quarantaine functionaliteit, gewoon laat de `quarantine_key` richtlijn leeg, of wissen de inhoud van de richtlijn als het niet leeg alreeds. Voor de inschakelen van quarantaine functionaliteit, invoeren soms waarde in de richtlijn. De `quarantine_key` is een belangrijke beveiliging kenmerk van de quarantaine functionaliteit vereist als middel om de functionaliteit quarantaine te verhinderen exploitatie door potentiële aanvallers en als middel om verhinderen van elke mogelijke gegevens uitvoering van gegevens opgeslagen in de quarantaine. De `quarantine_key` moeten op dezelfde manier als uw wachtwoorden worden behandeld: De langer de beter, en bewaken het goed. Voor het beste gevolg, gebruik in combinatie met `delete_on_sight`.

##### "quarantine_max_filesize" `[string]`
- De maximaal toegestane bestandsgrootte van bestanden te worden in quarantaine plaatsen. Bestanden groter dan de opgegeven waarde zal NIET in quarantaine plaatsen. Dit richtlijn is belangrijk als een middel van maak het moeilijker voor potentiële aanvallers te overspoelen uw quarantaine met ongewenste gegevens potentieel veroorzaakt weggelopen gebruiksgegevens op uw hosting service. Standaard = 2MB.

##### "quarantine_max_usage" `[string]`
- De maximale geheugengebruik toegestaan voor de quarantaine. Als de totale geheugengebruik van de quarantaine bereikt dit waarde, de oudste bestanden in quarantaine zullen worden verwijderd totdat het totale geheugengebruik niet meer bereikt dit waarde. Dit richtlijn is belangrijk als een middel van maak het moeilijker voor potentiële aanvallers te overspoelen uw quarantaine met ongewenste gegevens potentieel veroorzaakt weggelopen gebruiksgegevens op uw hosting service. Standaard = 64MB.

##### "quarantine_max_files" `[int]`
- Het maximale aantal bestanden dat in de quarantaine kan bestaan. Wanneer nieuwe bestanden aan de quarantaine worden toegevoegd, worden oude bestanden, als dit aantal wordt overschreden, verwijderd totdat de rest dit aantal niet overschrijdt. Standaard = 100.

#### "virustotal" (Categorie)
Configuratie voor Virus Totale integratie.

##### "vt_public_api_key" `[string]`
- Optioneel, met phpMussel, het is mogelijk om bestanden te scannen met behulp van de Virus Total API als een manier om een sterk verbeterde mate van bescherming te bieden tegen virussen, trojans, malware en andere bedreigingen. Standaard, scannen van bestanden met behulp van de Virus Total API is uitgeschakeld. Om het te inschakelen, een Virus Total API-sleutel is nodig. Vanwege de aanzienlijke voordeel dat dit zou kunnen om u te voorzien, het is iets dat ik sterk aanbevelen te inschakelen. Wees u ervan bewust, echter, dat voor gebruik op de Virus Total API, u __*MOET*__ akkoord gaan hun Algemene Voorwaarden en u __*MOET*__ voldoen aan alle richtlijnen per beschreven door de Virus Total documentatie! U bent NIET toegestaan om dit integratie functie te gebruiken TENZIJ: U heeft gelezen en u akkoord met de Algemene Voorwaarden van de Virus Total en zijn API. U heeft gelezen en u begrijpt, ten minste, de preambule van de Virus Total Public API-documentatie (alles na "VirusTotal Public API v2.0" maar vóór "Contents").

Zie ook:
- [Terms of Service](https://www.virustotal.com/en/about/terms-of-service/)
- [Getting started](https://developers.virustotal.com/reference)

##### "vt_suspicion_level" `[int]`
- Normaal, phpMussel zal beperken welke bestanden scant met behulp van de Virus Total API om het bestanden die zijn beschouwd "achterdochtig". Optioneel, u kan dit beperking aan te passen door de waarde van het `vt_suspicion_level` richtlijn.

```
vt_suspicion_level
├─0 ("Scan alleen bestanden met heuristisch gewicht."): Bestanden worden alleen gescand als ze een heuristisch gewicht hebben.
│ Heuristisch gewicht kan worden verkregen uit signatures die bedoeld zijn om
│ veelvoorkomende vingerafdrukken op te vangen die verband houden met een
│ mogelijke infectie die niet noodzakelijkerwijs een infectie garandeert. De
│ zoekopdracht kan in dergelijke gevallen dienen om een second opinion te
│ geven voor resultaten die een verdenking rechtvaardigen, maar verder geen
│ absoluut vertrouwen bieden.
├─1 ("Scan bestanden met heuristisch gewicht, uitvoerbare bestanden, en bestanden die mogelijk uitvoerbare gegevens bevatten."): Voorbeelden van uitvoerbare bestanden, en bestanden die mogelijk uitvoerbare
│ gegevens bevatten, omvatten Windows PE-bestanden, Linux ELF-bestanden,
│ Mach-O-bestanden, DOCX-bestanden, ZIP-bestanden, enz.
└─2 (Scan alle bestanden.)
```

##### "vt_weighting" `[int]`
- Moeten phpMussel de resultaten van het scannen met behulp van de Virus Total API toe te passen als detecties of detectie weging? Dit richtlijn bestaat, omdat, hoewel het scannen van een bestand met behulp van meerdere motoren (als Virus Total doet) moet leiden tot een verhoogde aantal van detecties (en dus in een hoger aantal van kwaadaardige bestanden worden gedetecteerd), het kan ook leiden tot een hoger aantal van valspositieven, en daarom, in sommige gevallen, de resultaten van de scan kan beter worden benut als betrouwbaarheidsscore eerder dan als een definitieve conclusie. Als een waarde van 0 wordt gebruikt, de resultaten van het scannen met behulp van de Virus Total API zal worden toegepast als detecties, en zo, als een motor gebruikt door Virus Total vlaggen het bestand wordt gescand als kwaadaardige, phpMussel zal het bestand overwegen kwaadaardig te zijn. Als een andere waarde wordt gebruikt, de resultaten van het scannen met behulp van de Virus Total API zal worden toegepast als detectie weging, en zo, het aantal van motoren gebruikt door Virus Total dat vlag het bestand wordt gescand als kwaadaardige zal dienen als een betrouwbaarheidsscore (of detectie weging) voor of het bestand dat wordt gescand moet worden beschouwd als kwaadaardige door phpMussel (de waarde die wordt gebruikt zal vertegenwoordigen de minimale betrouwbaarheidsscore of weging vereist om kwaadaardige te worden beschouwd). Een waarde van 0 wordt standaard gebruikt.

##### "vt_quota_rate" `[int]`
- Volgens de Virus Total API-documentatie, het is beperkt tot maximaal 4 verzoeken van welke aard in elk 1 minuut tijdsbestek. Als u een honeyclient, honeypot of andere automatisering te voorzien, dat gaat om middelen te verschaffen om VirusTotal en niet alleen rapporten opvragen heeft u recht op een hogere API-quotum. Normaal, phpMussel zal strikt houden aan deze beperkingen, maar vanwege de mogelijkheid van deze API-quotum verhoogd te worden, deze twee richtlijnen worden verstrekt als middel voor u om instrueren phpMussel wat limiet moeten houden worden. Tenzij u heeft geïnstrueerd om dit te doen, het is niet aan te raden voor u om deze waarden te verhogen, maar, als u heeft ondervonden problemen met betrekking tot uw tarief quota bereiken, afnemende deze waarden kunnen u soms helpen in het omgaan met deze problemen. Uw maximaal tarief bepaald als `vt_quota_rate` verzoeken van welke aard in elk `vt_quota_time` minuut tijdsbestek.

##### "vt_quota_time" `[int]`
- (Zie bovenstaande beschrijving).

#### "urlscanner" (Categorie)
Configuratie voor de URL-scanner.

##### "google_api_key" `[string]`
- Inschakelt gebruik van de Google Safe Browsing API wanneer de noodzakelijke API sleutel wordt gedefinieerd.

Zie ook:
- [Google API Console](https://console.developers.google.com/)

##### "maximum_api_lookups" `[int]`
- Maximaal toelaatbaar aantal van de API verzoeken te voeren per individuele scan iteratie. Omdat elke extra API verzoek zullen toevoegen aan de totale tijd die nodig te voltooien elke scan iteratie, u kunt wensen om een beperking te specificeren teneinde versnellen het algehele scanproces. Wanneer ingesteld op 0, geen dergelijk maximaal toelaatbaar aantal wordt toegepast. Ingesteld op 10 standaard.

##### "maximum_api_lookups_response" `[bool]`
- Wat te doen als het maximaal toelaatbaar aantal van API verzoeken wordt overschreden? False = Niets doen (voortzetten de verwerking) [Standaard]; True = Merken/blokkeren het bestand.

##### "cache_time" `[int]`
- Hoe lang (in seconden) moeten de resultaten van de API verzoeken worden gecached voor? Standaard is 3600 seconden (1 uur).

#### "legal" (Categorie)
Configuratie voor wettelijke vereisten.

##### "pseudonymise_ip_addresses" `[bool]`
- IP-adressen pseudonimiseren bij het schrijven van logbestanden? True = Ja [Standaard]; False = Nee.

##### "privacy_policy" `[string]`
- Het adres van een relevant privacybeleid dat moet worden weergegeven in de voettekst van eventuele gegenereerde pagina's. Geef een URL, of laat leeg om uit te schakelen.

#### "supplementary_cache_options" (Categorie)
Aanvullende cache-opties. Opmerking: Als u deze waarden wijzigt, wordt u mogelijk uitgelogd.

##### "prefix" `[string]`
- De hier opgegeven waarde wordt toegevoegd aan alle cache-invoersleutels. Standaard = "phpMussel_". Als er meerdere installaties op dezelfde server staan, kan dit handig zijn om hun caches gescheiden van elkaar te houden.

##### "enable_apcu" `[bool]`
- Dit geeft aan of APCu moet worden gebruikt voor caching. Standaard = True.

##### "enable_memcached" `[bool]`
- Dit geeft aan of Memcached moet worden gebruikt voor caching. Standaard = False.

##### "enable_redis" `[bool]`
- Dit geeft aan of Redis moet worden gebruikt voor caching. Standaard = False.

##### "enable_pdo" `[bool]`
- Dit geeft aan of PDO moet worden gebruikt voor caching. Standaard = False.

##### "memcached_host" `[string]`
- Memcached hostwaarde. Standaard = localhost.

##### "memcached_port" `[int]`
- Memcached poortwaarde. Standaard = "11211".

##### "redis_host" `[string]`
- Redis hostwaarde. Standaard = localhost.

##### "redis_port" `[int]`
- Redis poortwaarde. Standaard = "6379".

##### "redis_timeout" `[float]`
- Redis timeoutwaarde. Standaard = "2.5".

##### "redis_database_number" `[int]`
- Redis-databasenummer. Standaard = 0. Opmerking: Kan geen andere waarden dan 0 gebruiken met Redis Cluster.

##### "pdo_dsn" `[string]`
- PDO DSN-waarde. Standaard = "mysql:dbname=phpmussel;host=localhost;port=3306".

__FAQ.__ *<a href="https://github.com/phpMussel/Docs/blob/master/readme.nl.md#user-content-HOW_TO_USE_PDO" hreflang="nl-NL">Wat is een "PDO DSN"? Hoe kan ik PDO gebruiken met phpMussel?</a>*

##### "pdo_username" `[string]`
- PDO gebruikersnaam.

##### "pdo_password" `[string]`
- PDO wachtwoord.

#### "frontend" (Categorie)
Configuratie voor de front-end.

##### "frontend_log" `[string]`
- Bestand om de inlogpogingen bij de front-end te loggen. Geef een bestandsnaam op, of laat leeg om uit te schakelen.

Handige tip: U kunt datum-/tijdinformatie aan de namen van logbestanden toevoegen door tijdelijke aanduidingen voor de tijdnotatie te gebruiken. Beschikbare tijdelijke aanduidingen voor tijdnotatie worden weergegeven bij <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "max_login_attempts" `[int]`
- Maximaal aantal inlogpogingen bij de front-end. Standaard = 5.

##### "numbers" `[string]`
- Hoe wilt u dat getallen worden weergegeven? Selecteer het voorbeeld dat u het meest correct lijkt.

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
- Definieert welk algoritme u wilt gebruiken voor alle toekomstige wachtwoorden en sessies.

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### "theme" `[string]`
- Het thema dat voor de front-end gebruikt moet worden.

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
└─…Anders
```

##### "theme_mode" `[string]`
- De modus voor het thema dat voor de front-end gebruikt moet worden.

```
theme_mode
├─normal ("Normaal")
└─inverted ("Omgekeerd")
```

##### "magnification" `[float]`
- Vergroting van de lettergrootte. Standaard = 1.

##### "custom_header" `[string]`
- Ingevoegd als HTML aan het begin van alle pagina's van de front-end. Dit kan handig zijn als u op al dergelijke pagina's een websitelogo, gepersonaliseerde koptekst, scripts, of iets dergelijks wilt opnemen.

##### "custom_footer" `[string]`
- Ingevoegd als HTML onderaan alle pagina's van de front-end. Dit kan handig zijn als u op al dergelijke pagina's een juridische kennisgeving, een contactlink, bedrijfsinformatie, of iets dergelijks wilt opnemen.

#### "web" (Categorie)
Configuratie voor de uploadhandler.

##### "uploads_log" `[string]`
- Waar alle geblokkeerde uploads moeten worden geregistreerd. Geef een bestandsnaam of laat leeg om te uitschakelen.

Handige tip: U kunt datum-/tijdinformatie aan de namen van logbestanden toevoegen door tijdelijke aanduidingen voor de tijdnotatie te gebruiken. Beschikbare tijdelijke aanduidingen voor tijdnotatie worden weergegeven bij <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "forbid_on_block" `[bool]`
- Moet phpMussel reageren met 403 headers met het bestanden upload geblokkeerd bericht, of blijven met de gebruikelijke 200 OK? False = Nee (200); True = Ja (403) [Standaard].

##### "unsupported_media_type_header" `[bool]`
- Moet phpMussel 415 headers verzenden wanneer uploads worden geblokkeerd vanwege bestandstypes op de zwarte lijst? Indien true, deze vervangt instelling `forbid_on_block`. False = Nee [Standaard]; True = Ja.

##### "max_uploads" `[int]`
- Maximaal toegestane aantal bestanden te scannen tijdens bestandsupload scan voordat aborteren de scan en informeren de gebruiker ze zijn uploaden van te veel in een keer! Biedt bescherming tegen een theoretische aanval waardoor een aanvaller probeert te DDoS uw systeem of CMS door overbelasting phpMussel te vertragen het PHP proces tot stilstand. Aanbevolen: 10. U zou kunnen wil te verhogen of verlagen dit nummer afhankelijk van de snelheid van uw hardware. Noteren dat dit aantal niet verklaren voor of opnemen de inhoud van de archieven.

##### "ignore_upload_errors" `[bool]`
- Dit richtlijn moet in het algemeen worden uitgeschakeld tenzij het is vereist voor de juiste functionaliteit van phpMussel op uw specifieke systeem. Normaal, wanneer uitgeschakeld, wanneer phpMussel detecteert de aanwezigheid van elementen van de `$_FILES` array(), het zal proberen initiëren een scan van het bestanden deze elementen vertegenwoordigen, en, als deze elementen zijn leeg, phpMussel zal terugkeren een foutmelding. Dit is het juiste gedrag voor phpMussel. Dat gezegd hebbende, voor sommige CMS, lege elementen in `$_FILES` kan optreden als gevolg van het natuurlijke gedrag van deze CMS, of fouten zouden zijn gerapporteerd wanneer er geen, in welk geval, het normale gedrag voor phpMussel zullen bemoeien met het normale gedrag van deze CMS. Als dergelijke een situatie optreedt voor u, inschakelen dit optie zal instrueren phpMussel niet te proberen te initiëren scannen voor dergelijke lege elementen, negeer hem wanneer gevonden en niet terugkeren gerelateerde foutmeldingen, dus toelaten de voortzetting van de paginaverzoek. False = UITGESCHAKELD; True = INGESCHAKELD.

##### "theme" `[string]`
- Het thema dat gebruikt moet worden voor blokgebeurtenissen.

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
└─…Anders
```

##### "theme_mode" `[string]`
- De modus voor het thema dat gebruikt moet worden voor blokgebeurtenissen.

```
theme_mode
├─normal ("Normaal")
└─inverted ("Omgekeerd")
```

##### "magnification" `[float]`
- Vergroting van de lettergrootte. Standaard = 1.

##### "custom_header" `[string]`
- Ingevoegd als HTML aan het begin van alle "upload geweigerd" pagina's. Dit kan handig zijn als u op al dergelijke pagina's een websitelogo, gepersonaliseerde koptekst, scripts, of iets dergelijks wilt opnemen.

##### "custom_footer" `[string]`
- Ingevoegd als HTML onderaan alle "upload geweigerd" pagina's. Dit kan handig zijn als u op al dergelijke pagina's een juridische kennisgeving, een contactlink, bedrijfsinformatie, of iets dergelijks wilt opnemen.

#### "phpmailer" (Categorie)
Configuratie voor PHPMailer (gebruikt voor tweefactorauthenticatie en voor e-mailmeldingen).

##### "event_log" `[string]`
- Een bestand voor het loggen van alle evenementen met betrekking tot PHPMailer. Geef een bestandsnaam op, of laat leeg om uit te schakelen.

Handige tip: U kunt datum-/tijdinformatie aan de namen van logbestanden toevoegen door tijdelijke aanduidingen voor de tijdnotatie te gebruiken. Beschikbare tijdelijke aanduidingen voor tijdnotatie worden weergegeven bij <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "enable_two_factor" `[bool]`
- Deze richtlijn bepaalt of 2FA wordt gebruikt voor accounts van de front-end.

##### "enable_notifications" `[string]`
- Als u via e-mail op de hoogte wilt worden gehouden wanneer een upload wordt geblokkeerd, geeft u hier het e-mailadres van de ontvanger op.

##### "skip_auth_process" `[bool]`
- Wanneer `true`, geeft PHPMailer opdracht om het verificatieproces over te slaan dat normaal optreedt bij het verzenden van e-mail via SMTP. Dit moet worden vermeden, omdat bij het overslaan van dit verificatieproces uitgaande e-mail aan MITM-aanvallen kan worden blootgesteld, maar kan nodig zijn in gevallen waarin dit verificatieproces verhindert dat PHPMailer verbinding maakt met een SMTP-server.

##### "host" `[string]`
- De SMTP-host dat moet worden gebruikt voor uitgaande e-mail.

##### "port" `[int]`
- Het poortnummer dat moet worden gebruikt voor uitgaande e-mail. Standaard = 587.

##### "smtp_secure" `[string]`
- Het protocol voor het verzenden van e-mail via SMTP (TLS of SSL).

```
smtp_secure
├─default ("-")
├─tls ("TLS")
└─ssl ("SSL")
```

##### "smtp_auth" `[bool]`
- Deze richtlijn bepaalt of SMTP-sessies moeten worden geverifieerd (moet meestal alleen worden gelaten).

##### "username" `[string]`
- De gebruikersnaam voor het verzenden van e-mail via SMTP.

##### "password" `[string]`
- Het wachtwoord voor het verzenden van e-mail via SMTP.

##### "set_from_address" `[string]`
- Het afzenderadres voor het verzenden van e-mail via SMTP.

##### "set_from_name" `[string]`
- De naam van de afzender voor het verzenden van e-mail via SMTP.

##### "add_reply_to_address" `[string]`
- Het antwoordadres voor het verzenden van e-mail via SMTP.

##### "add_reply_to_name" `[string]`
- De antwoordnaam voor het verzenden van e-mail via SMTP.

---


### 6. <a name="SECTION6"></a>SIGNATUREFORMAAT

De eerste 9 bytes `[x0-x8]` van een phpMussel signatuurbestand zijn `phpMussel`, en fungeren als een "magisch nummer" (magic number), om ze te identificeren als signatuurbestanden (dit helpt om te voorkomen dat phpMussel per ongeluk probeert bestanden te gebruiken die geen signatuurbestanden zijn). De volgende byte `[x9]` identificeert het type signatuurbestand, dat phpMussel moet weten om het signatuurbestand correct te kunnen interpreteren. De volgende typen signatuurbestanden worden herkend:

Type | Byte | Beschrijving
---|---|---
`General_Command_Detections` | `0?` | Voor CSV (komma gescheiden waarden) signatuurbestanden. Waarden (signatures) zijn hexadecimale gecodeerde strings om te zoeken naar bestanden. Signatures hier hebben geen namen of andere details (alleen de string die wordt gedetecteerd).
`Filename` | `1?` | Voor bestandsnaam signatures.
`Hash` | `2?` | Voor hash signatures.
`Standard` | `3?` | Voor signatuurbestanden die direct met de inhoud van het bestand werken.
`Standard_RegEx` | `4?` | Voor signatuurbestanden die direct met de inhoud van het bestand werken. Signatures kunnen reguliere expressies bevatten.
`Normalised` | `5?` | Voor signatuurbestanden die werken met ANSI-genormaliseerde bestandsinhoud.
`Normalised_RegEx` | `6?` | Voor signatuurbestanden die werken met ANSI-genormaliseerde bestandsinhoud. Signatures kunnen reguliere expressies bevatten.
`HTML` | `7?` | Voor signatuurbestanden die werken met HTML-genormaliseerde bestandsinhoud.
`HTML_RegEx` | `8?` | Voor signatuurbestanden die werken met HTML-genormaliseerde bestandsinhoud. Signatures kunnen reguliere expressies bevatten.
`PE_Extended` | `9?` | Voor signatuurbestanden die werken met PE metadata (andere dan PE sectionele metadata).
`PE_Sectional` | `A?` | Voor signatuurbestanden die werken met PE sectionele metadata.
`Complex_Extended` | `B?` | Voor signatuurbestanden die werken met verschillende regels op basis van uitgebreide metadata die gegenereerd worden door phpMussel.
`URL_Scanner` | `C?` | Voor signatuurbestanden die werken met URL's.

De volgende byte `[x10]` is een nieuwe lijn `[0A]`, en concludeert de phpMussel signatuurbestand header.

Elke lijn daarna die niet lege is een signature of regel. Elke signature of regel bevat één lijn. De ondersteunde signature formaten worden hieronder beschreven.

#### *BESTANDSNAAM SIGNATURES*
Alle bestandsnaam signatures volgt het formaat:

`NAME:FNRX`

Waar NAME is de naam te noemen voor dat signature en FNRX is de reguliere expressie patroon om bestandsnamen (ongecodeerde) te controleer tegen.

#### *HASH SIGNATURES*
Alle HASH signatures volgt het formaat:

`HASH:FILESIZE:NAME`

Waar HASH is de hash (doorgaans MD5, SHA1, of SHA256) van een hele bestand, FILESIZE is de totale grootte van het bestand en NAME is de naam te noemen voor dat signature.

#### *PE SECTIONELE SIGNATURES*
Alle PE sectionele signatures volgt het formaat:

`SIZE:HASH:NAME`

Waar HASH is de MD5 hash van een sectie van een PE bestand, SIZE is de totale grootte van die sectie en NAME is de naam te noemen voor dat signature.

#### *PE UITGEBREIDE SIGNATURES*
Alle PE uitgebreide signatures volgt het formaat:

`$VAR:HASH:SIZE:NAME`

Waar $VAR is de naam van de PE-variabele te controleer tegen, HASH is de MD5 hash van die variabele, SIZE is de totale grootte van die variabele en NAME is de naam te noemen voor dat signature.

#### *COMPLEXE UITGEBREIDE SIGNATURES*
Complexe uitgebreid signatures zijn nogal verschillend van de andere signature typen mogelijk met phpMussel, doordat wat ze gecontroleerd tegen wordt bepaald door de signatures zelf en ze kunnen controleer tegen meervoudig criteria. De controle criteria zijn begrensd door ";" en de controle type en de controle gegevens van elke controle criteria wordt begrensd door ":" zoals zo dat formaat voor deze signatures heeft de neiging om een beetje uitzien als:

`$variable1:GEGEVENS;$variable2:GEGEVENS;Signaturenaam`

De beschikbare "controle type" zijn gebaseerd op de variabelen die aan de scanner worden gepresenteerd op het moment dat deze signatures worden verwerkt.

#### *AL HET ANDERE*
Alle andere signatures volgt het formaat:

`NAME:HEX:FROM:TO`

Waar `NAME` is de naam te noemen voor dat signature en `HEX` is een hexadecimale gecodeerd segment van het bestand bestemd om te worden gecontroleerd door de gegeven signature. `FROM` en `TO` optioneel parameters zijn, aangeeft van waaruit en waaraan in de brongegevens om te controleren tegen. Indien weggelaten (of bij gebruik van `*`) geldt er geen beperking en wordt de signature getoetst aan alle brongegevens. Voor signaturen die geen reguliere expressies bevatten, kan `HEX` optioneel worden opgesplitst in meerdere delen door gebruik te maken van `>` als scheidingsteken. In dat geval moet elk deel worden teruggevonden, na elkaar en in de aangegeven volgorde.

Offsets worden geteld in bytes van de gegevens waarmee het signatuurbestand werkt (zoals bij de hierboven genoemde typen, of dat nu de bestandsinhoud, de ANSI-genormaliseerde bestandsinhoud of de HTML-genormaliseerde bestandsinhoud is). De volgende waarden worden geaccepteerd voor FROM en TO:

Waarde | Geldig voor | Beschrijving
---|---|---
`*` | FROM, TO | Geen beperking.
`N` (een geheel getal) | FROM | De eerste N bytes overslaan.
`N` (een geheel getal) | TO | Controleer alleen N bytes, beginnend waar FROM het begin plaatst (TO is dus een aantal bytes om na FROM te controleren, geen positie geteld vanaf het begin van de gegevens).
`A` | FROM | De signature moet overeenkomen helemaal aan het begin van de gegevens.
`Z` | TO | De signature moet overeenkomen helemaal aan het einde van de gegevens (`A` en `Z` kunnen worden gecombineerd).
`SEn` | FROM | Controleer alleen de sectie met nummer n (geteld vanaf 0) van het bestand, en negeer TO.
`Sn` | FROM | Begin aan het begin van de sectie met nummer n (geteld vanaf 0).
`Sn+N` | FROM | Begin N bytes na het begin van de sectie met nummer n.
`SL` | FROM | Begin aan het begin van de laatste sectie.
`SL+N` | FROM | Begin N bytes na het begin van de laatste sectie.

Opmerkingen:

- Secties bestaan alleen voor Portable Executable (PE)-bestanden. Wanneer het bestand de sectie niet heeft waarnaar de signature verwijst, wordt de signature tegen alle gegevens gecontroleerd.
- Wanneer een `+N`-waarde wordt gevolgd door iets anders dan een getal (bijvoorbeeld `SL+0,4000`, waarbij andere scanners het tweede getal als "maximale verschuiving" zouden gebruiken), wordt alleen het eerste getal gebruikt en wordt de rest genegeerd (de signature wordt vanaf die startpositie gecontroleerd, zonder maximale verschuiving).
- Sectiewaarden verwijzen naar het bestand zoals het op schijf staat, dus ze zijn voornamelijk zinvol in signatuurbestanden die rechtstreeks met de bestandsinhoud werken.
- Alles wat niet als getal kan worden gelezen, wordt als nul behandeld.
- Voor signatures die reguliere expressies bevatten, worden `A` en `Z` toegepast als ankers voor begin van gegevens (`\A`) en einde van gegevens (`$`).

#### *REGEX (REGULAR EXPRESSIONS)*
Elke vorm van reguliere expressie begrepen en correct verwerkt door moet ook correct worden begrepen en verwerkt door phpMussel en signatures. Echter, Ik stel voor het nemen van extreem voorzichtigheid bij het schrijven van nieuwe signatures op basis van reguliere expressie, omdat, als u niet helemaal zeker wat u doet, kan er zeer onregelmatig en/of onverwachte resultaten worden. Neem een kijkje op de phpMussel broncode als u niet helemaal zeker over de context waarin regex verklaringen geïnterpreteerd worden. Ook, vergeet niet dat alle patronen (met uitzondering van bestandsnaam, archief metadata en MD5 patronen) moet hexadecimaal gecodeerd worden (voorgaande patroon syntaxis, natuurlijk)!

Omdat patronen hexadecimaal zijn gecodeerd, worden lange reeksen van "elke willekeurige byte" geschreven als paren van willekeurige tekens, bijvoorbeeld `(?:..){11060,}` voor "ten minste 11060 bytes". PCRE (de engine voor reguliere expressies die door PHP wordt gebruikt) compileert elke herhaling van een groep apart en beperkt de gecompileerde grootte van een patroon, dus een patroon dat een groep duizenden keren herhaalt, kan niet worden gecompileerd ("regular expression is too large"). Een signature die niet kan worden gecompileerd, kan nooit ergens mee overeenkomen, en PHP zal het je niet vertellen.

Om dit te voorkomen, herschrijft phpMussel zulke herhalingen automatisch bij het laden van signatures van reguliere expressies voor bestandsinhoud, genormaliseerde gegevens en HTML-genormaliseerde gegevens. Herhalingen die precies als `(?:..){N}`, `(?:..){N,}` of `(?:..){N,M}` zijn geschreven, worden herschreven naar equivalente vormen die naar een veel kleinere grootte compileren (bijvoorbeeld `(?:..){11060,}` wordt `.{22120}(?:..)*`, en `(?:..){400,500}` wordt `.{800}(?:..){0,100}`), wanneer N 256 of meer is. Er gelden enkele beperkingen:

- Alleen herhalingen van precies `(?:..)` worden herschreven, en alleen wanneer 2N niet meer dan 65535 is (anders blijft het patroon zoals het is, en kan het nog steeds niet worden gecompileerd).
- Alleen het verplichte deel van een herhaling (N) wordt kleiner gemaakt. Het optionele deel van een bereik (M min N) niet, dus een bereik dat enkele duizenden optionele bytes toestaat, kan nog steeds niet worden gecompileerd.
- Signatures voor bestandsnamen en alle andere reguliere expressies worden niet herschreven.
- Gebruik bij het schrijven van nieuwe signatures `.{2N}` (in plaats van `(?:..){N}`) om een reeks van N bytes te vinden, en `(?:..)*` voor een reeks van willekeurige lengte.
- Dit gedrag is alleen getest op PHP 7.3 en hoger (PHP 7.2 gebruikt een oudere versie van PCRE).

---


### 7. <a name="SECTION7"></a>BEKENDE COMPATIBILITEITSPROBLEMEN

#### ANTI-VIRUS SOFTWARECOMPATIBILITEIT

Compatibiliteitsproblemen tussen phpMussel en sommige antivirusleveranciers zijn in het verleden soms bekend. Wanneer ik de gelegenheid heb, controleer ik de laatst beschikbare versie van de phpMussel-codebase via VirusTotal, en als daar problemen worden gemeld, vermeld ik die hier.

Toen ik het laatst controleerde (2026.12.26), werden er geen problemen gemeld.

Ik geen signatuurbestanden, documentatie of andere randinhoud controleer. De signatuurbestanden veroorzaken altijd een aantal valse positieven wanneer andere antivirusoplossingen deze detecteren. Ik zou daarom ten zeerste aanbevelen dat als u phpMussel wilt installeren op een machine waar al een andere antivirusoplossing bestaat, de phpMussel-signatuurbestanden op de witte lijst worden gezet.

*Zie ook: [Compatibiliteitskaarten](https://maikuolan.github.io/Compatibility-Charts/).*

---


### 8. <a name="SECTION8"></a>VEELGESTELDE VRAGEN (FAQ)

- [Hoe vaak worden signatures bijgewerkt?](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [Ik heb een fout tegengekomen tijdens het gebruik van phpMussel en ik weet niet wat te doen! Help alstublieft!](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [Ik wil phpMussel v3 gebruiken met een PHP-versie ouder dan 7.2.0; Kan u helpen?](#user-content-MINIMUM_PHP_VERSION_V3)
- [Kan ik een enkele phpMussel-installatie gebruiken om meerdere domeinen te beschermen?](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [Ik wil niet tijd verspillen met het installeren van dit en om het te laten werken met mijn website; Kan ik u betalen om het te doen?](#user-content-PAY_YOU_TO_DO_IT)
- [Kan ik u of een van de ontwikkelaars van dit project voor privéwerk huren?](#user-content-HIRE_FOR_PRIVATE_WORK)
- [Ik heb speciale modificaties en aanpassingen nodig; Kan u helpen?](#user-content-SPECIALIST_MODIFICATIONS)
- [Ik ben een ontwikkelaar, website ontwerper, of programmeur. Kan ik werken aan dit project accepteren of aanbieden?](#user-content-ACCEPT_OR_OFFER_WORK)
- [Ik wil bijdragen aan het project; Kan ik dit doen?](#user-content-WANT_TO_CONTRIBUTE)
- [Hoe krijgt u toegang tot specifieke gegevens over bestanden als ze worden gescand?](#user-content-SCAN_DEBUGGING)
- [Blacklists (zwarte lijsten) – Whitelists (witte lijsten) – Greylists (grijze lijst) – Wat zijn ze en hoe gebruik ik ze?](#user-content-BLACK_WHITE_GREY)
- [Wat is een "PDO DSN"? Hoe kan ik PDO gebruiken met phpMussel?](#user-content-HOW_TO_USE_PDO)
- [Mijn uploadfaciliteit is asynchroon (b.v., gebruikt ajax, ajaj, json, enz). Ik zie geen speciaal bericht of waarschuwing wanneer een upload is geblokkeerd. Wat is er aan de hand?](#user-content-AJAX_AJAJ_JSON)
- [Kan phpMussel EICAR detecteren?](#user-content-DETECT_EICAR)
- [Hoe beschermt phpMussel zichzelf bij het scannen van archieven en gecomprimeerde bestanden?](#user-content-ARCHIVE_SAFEGUARDS)
- [Wat scant phpMussel in PDF-documenten en Microsoft Office-documenten?](#user-content-PDF_OLE_SCANNING)

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>Hoe vaak worden signatures bijgewerkt?

Bijwerkfrequentie varieert afhankelijk van de signatuurbestanden betrokken. Alle de onderhouders voor phpMussel signatuurbestanden algemeen proberen om hun signatures regelmatig bijgewerkt te houden, maar als gevolg van dat ieder van ons hebben verschillende andere verplichtingen, ons leven buiten het project, en zijn niet financieel gecompenseerd (d.w.z., betaald) voor onze inspanningen aan het project, een nauwkeurige updateschema kan niet worden gegarandeerd. In het algemeen, signatures zullen worden bijgewerkt wanneer er genoeg tijd om dit te doen. Het verlenen van bijstand wordt altijd gewaardeerde als u bent bereid om dat te doen.

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>Ik heb een fout tegengekomen tijdens het gebruik van phpMussel en ik weet niet wat te doen! Help alstublieft!

- Gebruikt u de nieuwste versie van de software? Gebruikt u de nieuwste versies van uw signatuurbestanden? Indien het antwoord op een van deze twee vragen is nee, probeer eerst om alles te bijwerken, en controleer of het probleem zich blijft voordoen. Als dit aanhoudt, lees verder.
- Hebt u door alle documentatie gecontroleerd? Zo niet, doe dat dan. Als het probleem niet kan worden opgelost met behulp van de documentatie, lees verder.
- Hebt u de **[issues pagina](https://github.com/phpMussel/phpMussel/issues)** gecontroleerd, om te zien of het probleem al eerder is vermeld? Als het eerder vermeld, controleer of eventuele suggesties, ideeën en/of oplossingen werden verstrekt, en volg als per nodig om te proberen het probleem op te lossen.
- Als het probleem blijft bestaan, zoek hulp door een nieuw issue op de issues pagina te maken.

#### <a name="MINIMUM_PHP_VERSION_V3"></a>Ik wil phpMussel v3 gebruiken met een PHP-versie ouder dan 7.2.0; Kan u helpen?

Nee. PHP≥7.2 is een minimale vereiste voor phpMussel v3.

*Zie ook: [Compatibiliteitskaarten](https://maikuolan.github.io/Compatibility-Charts/).*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>Kan ik een enkele phpMussel-installatie gebruiken om meerdere domeinen te beschermen?

Ja.

#### <a name="PAY_YOU_TO_DO_IT"></a>Ik wil niet tijd verspillen met het installeren van dit en om het te laten werken met mijn website; Kan ik u betalen om het te doen?

Misschien. Dit wordt per geval beoordeeld. Laat ons weten wat u nodig hebt, wat u aanbiedt, en wij laten u weten of we kunnen helpen.

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>Kan ik u of een van de ontwikkelaars van dit project voor privéwerk huren?

*Zie hierboven.*

#### <a name="SPECIALIST_MODIFICATIONS"></a>Ik heb speciale modificaties en aanpassingen nodig; Kan u helpen?

*Zie hierboven.*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>Ik ben een ontwikkelaar, website ontwerper, of programmeur. Kan ik werken aan dit project accepteren of aanbieden?

Ja. Onze licentie verbiedt dit niet.

#### <a name="WANT_TO_CONTRIBUTE"></a>Ik wil bijdragen aan het project; Kan ik dit doen?

Ja. Bijdragen aan het project zijn zeer welkom. Zie voor meer informatie "CONTRIBUTING.md".

#### <a name="SCAN_DEBUGGING"></a>Hoe krijgt u toegang tot specifieke gegevens over bestanden als ze worden gescand?

U kunt toegang krijgen tot specifieke gegevens over bestanden als ze worden gescand door een array toe te wijzen om hiervoor te gebruiken voordat u phpMussel instructeert om ze te scannen.

In het onderstaande voorbeeld, `$Foo` is hiervoor toegewezen. Na het scannen `/bestandspad/...`, gedetailleerde informatie over de bestanden die `/bestandspad/...` bevat zullen door `$Foo` worden opgenomen.

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);

$Scanner->setScanDebugArray($Foo);

$Results = $Scanner->scan('/bestandspad/...');

var_dump($Foo);
```

De array is multidimensionaal. Elementen vertegenwoordigen de bestanden die moeten worden gescand, en subelementen vertegenwoordigen de details over deze bestanden. Deze subelementen zijn als volgt:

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

*† - Niet voorzien van cache-resultaten (alleen voor nieuwe scanresultaten voorzien).*

*‡ - Alleen bij het scannen van PE-bestanden voorzien.*

Optioneel, deze array kan worden vernietigd door het volgende te gebruiken:

```PHP
$Scanner->destroyScanDebugArray($Foo);
```

#### <a name="BLACK_WHITE_GREY"></a>Blacklists (zwarte lijsten) – Whitelists (witte lijsten) – Greylists (grijze lijst) – Wat zijn ze en hoe gebruik ik ze?

De termen brengen verschillende betekenissen over in verschillende contexten. In phpMussel zijn er drie contexten waarin deze termen worden gebruikt: Bestandsgrootte respons, bestandstype respons, en de signature greylist.

Om een gewenst resultaat te bereiken tegen minimale kosten voor verwerking, zijn er enkele eenvoudige dingen die phpMussel kan controleren voordat bestanden daadwerkelijk worden gescand, zoals de grootte, de naam en de extensie van een bestand. Bijvoorbeeld; Als een bestand te groot is, of als de extensie een bestandstype aangeeft dat we sowieso niet willen toestaan op onze websites, we kunnen het bestand onmiddellijk markeren en hoeven het niet te scannen.

Bestandsgrootte respons is de manier waarop phpMussel reageert wanneer een bestand een opgegeven limiet overschrijdt. Hoewel er geen echte lijsten bij betrokken zijn, kan een bestand op basis van zijn grootte als effectief op de zwarte lijst, op de witte lijst of in de grijze lijst worden beschouwd. Er zijn twee afzonderlijke, optionele configuratie richtlijnen om respectievelijk een limiet en een gewenst antwoord op te geven.

Bestandstype respons is de manier waarop phpMussel reageert op de extensie van het bestand. Er zijn drie afzonderlijke, optionele configuratie richtlijnen om expliciet aan te geven welke extensies op de zwarte lijst, op de witte lijst of in de grijze lijst moeten staan. Een bestand kan als effectief worden beschouwd op de zwarte lijst, op de witte lijst of in de grijze lijst als de extensie overeenkomt met een van de opgegeven extensies.

In deze twee contexten, op de witte lijst staan betekent dat deze niet mag worden gescand of gemarkeerd; op de zwarte lijst staan betekent dat deze moet worden gemarkeerd (en daarom hoeft het niet te scannen); en op de grijze lijst staan betekent dat verdere analyse vereist is om te bepalen of we het moeten markeren (d.w.z, het moet worden gescand).

De signature greylist is een lijst met signatures die in essentie moet worden genegeerd (dit wordt eerder in de documentatie kort genoemd). Wanneer een signature op de signature greylist wordt geactiveerd, blijft phpMussel werken door zijn signatures en onderneemt geen specifieke actie met betrekking tot de signature dat op de greylist staat. Er is geen zwarte lijst, omdat het impliciete gedrag is hetzelfde als het normaal gedrag voor getriggerde signatures, en er is geen signature witte lijst, omdat het impliciete gedrag niet echt zinvol is in overweging van hoe phpMussel normaal werkt en de mogelijkheden die het al heeft.

De signature grijze lijst is handig als u problemen wilt oplossen die door een bepaalde signature worden veroorzaakt zonder het volledige signatuurbestand uit te schakelen of te deinstalleren.

#### <a name="HOW_TO_USE_PDO"></a>Wat is een "PDO DSN"? Hoe kan ik PDO gebruiken met phpMussel?

"PDO" is een acroniem voor "[PHP Data Objects](https://www.php.net/manual/en/intro.pdo.php)". Het biedt een interface voor PHP met sommige databasesystemen te verbinden die vaak worden gebruikt door verschillende PHP-applicaties.

"DSN" is een acroniem voor "[data source name](https://en.wikipedia.org/wiki/Data_source_name)". De "PDO DSN" beschrijft aan PDO hoe te verbinden met een database.

phpMussel biedt de optie om PDO te gebruiken voor cachingdoeleinden. Om dit correct te laten werken, moet u phpMussel dienovereenkomstig configureren, PDO ingeschakeld gemaakt, een nieuwe database maken die phpMussel kan gebruiken (als u nog geen database voor phpMussel in gedachten hebt), en een nieuwe tabel in uw database maken in overeenstemming met de hieronder beschreven structuur.

Wanneer een databaseverbinding succesvol is, maar de benodigde tabel bestaat niet, zal deze proberen de tabel automatisch aan te maken. Dit gedrag is echter niet uitgebreid getest en succes kan niet worden gegarandeerd.

Dit is natuurlijk alleen van toepassing als u daadwerkelijk wilt dat phpMussel PDO gebruikt. Als u tevreden bent dat phpMussel flatfile caching gebruikt (volgens de standaardconfiguratie), of een van de andere aangeboden cachingopties, hoeft u zich geen zorgen te maken over het opzetten van databases, tabellen, enzovoort.

De hieronder beschreven structuur gebruikt "phpmussel" als de databasenaam, maar u kunt elke gewenste naam gebruiken voor uw database, zolang diezelfde naam wordt gerepliceerd in uw DSN-configuratie.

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

phpMussel's `pdo_dsn` configuratie-richtlijn moet worden geconfigureerd zoals hieronder beschreven.

```
Afhankelijk van welk databasestuurprogramma wordt gebruikt...
├─4d (Waarschuwing: Experimenteel, niet getest, niet aanbevolen!)
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └De host waarmee verbinding wordt gemaakt om de database te
│             vinden.
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └De naam van de te gebruiken
│                │              │             database.
│                │              │
│                │              └Het poortnummer waarmee verbinding moet worden
│                │               gemaakt met de host.
│                │
│                └De host waarmee verbinding wordt gemaakt om de database te
│                 vinden.
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └De naam van de te gebruiken database.
│    │          │
│    │          └De host waarmee verbinding wordt gemaakt om de database te
│    │           vinden.
│    │
│    └Mogelijke waarden: "mssql", "sybase", "dblib".
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├Kan een pad zijn naar een lokaal databasebestand.
│                    │
│                    ├Kan verbinding maken met een host en poortnummer.
│                    │
│                    └Raadpleeg de Firebird-documentatie als u hiervan gebruik
│                     wilt maken.
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └De gecatalogiseerde database waarmee verbinding wordt gemaakt.
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └De gecatalogiseerde database waarmee verbinding wordt
│                  gemaakt.
├─mysql (Meest aanbevolen!)
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └Het poortnummer waarmee
│                 │            │               verbinding moet worden gemaakt
│                 │            │               met de host.
│                 │            │
│                 │            └De host waarmee verbinding wordt gemaakt om de
│                 │             database te vinden.
│                 │
│                 └De naam van de te gebruiken database.
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├Kan verwijzen naar de specifieke gecatalogiseerde database.
│               │
│               ├Kan verbinding maken met een host en poortnummer.
│               │
│               └Raadpleeg de Oracle-documentatie als u hiervan gebruik wilt
│                maken.
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├Kan verwijzen naar de specifieke gecatalogiseerde database.
│         │
│         ├Kan verbinding maken met een host en poortnummer.
│         │
│         └Raadpleeg de ODBC/DB2-documentatie als u hiervan gebruik wilt maken.
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └De naam van de te gebruiken
│               │              │            database.
│               │              │
│               │              └Het poortnummer waarmee verbinding moet worden
│               │               gemaakt met de host.
│               │
│               └De host waarmee verbinding wordt gemaakt om de database te
│                vinden.
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └Het pad naar het te gebruiken lokale databasebestand.
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └De naam van de te gebruiken database.
                   │         │
                   │         └Het poortnummer waarmee verbinding moet worden
                   │          gemaakt met de host.
                   │
                   └De host waarmee verbinding wordt gemaakt om de database te
                    vinden.
```

Als u niet zeker weet wat u voor een bepaald deel van uw DSN moet gebruiken, probeer dan eerst te kijken of het werkt zoals het is, zonder iets te veranderen.

Merk op dat `pdo_username` en `pdo_password` hetzelfde moeten zijn als de gebruikersnaam en het wachtwoord dat u hebt gekozen voor uw database.

#### <a name="AJAX_AJAJ_JSON"></a>Mijn uploadfaciliteit is asynchroon (b.v., gebruikt ajax, ajaj, json, enz). Ik zie geen speciaal bericht of waarschuwing wanneer een upload is geblokkeerd. Wat is er aan de hand?

Dit is normaal. De standaardpagina "Upload Geweigerd" van phpMussel wordt als HTML weergegeven, wat voldoende zou moeten zijn voor typische synchrone verzoeken, maar waarschijnlijk zal niet voldoende zijn als uw uploadfaciliteit iets anders verwacht. Als uw uploadfaciliteit asynchroon is, of verwacht dat een uploadstatus asynchroon wordt weergegeven, er zijn enkele dingen die u zou kunnen proberen om phpMussel te voorzien in de behoeften van uw uploadfaciliteit.

1. Maak een aangepaste uitvoersjabloon om iets anders dan HTML weer te geven.
2. Maak een aangepaste plug-in om de standaardpagina "Upload Geweigerd" volledig te omzeilen en laat de uploadhandler iets anders doen wanneer een upload wordt geblokkeerd (er zijn enkele plug-inhaken die door de uploadhandler worden geleverd die hiervoor kunnen helpen).
3. Schakel de uploadhandler volledig uit en roep in plaats daarvan de phpMussel API aan alleen vanuit uw uploadfaciliteit.

#### <a name="DETECT_EICAR"></a>Kan phpMussel EICAR detecteren?

Ja. Een signature voor het detecteren van EICAR is opgenomen in het "phpMussel standard regular expressions signature file" (`phpmussel_regex.db`). Zolang dat signatuurbestand is geïnstalleerd en geactiveerd, zou phpMussel moeten kunnen EICAR detecteren. Omdat de ClamAV-database ook tal van signatures bevat die specifiek zijn bedoeld voor het detecteren van EICAR, ClamAV kan gemakkelijk EICAR detecteren, maar aangezien phpMussel slechts een beperkte subset van de totale signatures die door ClamAV worden geleverd gebruikt, zijn ze op zichzelf misschien niet voldoende voor phpMussel om EICAR te detecteren. De mogelijkheid om het te detecteren kan ook afhangen van uw exacte configuratie.

#### <a name="ARCHIVE_SAFEGUARDS"></a>Hoe beschermt phpMussel zichzelf bij het scannen van archieven en gecomprimeerde bestanden?

Archieven en gecomprimeerde bestanden kunnen worden gebruikt om schadelijke inhoud te verbergen, en ze kunnen ook worden gebruikt om de scanner zelf aan te vallen (bijvoorbeeld door een heel klein bestand dat uitgroeit tot een enorme hoeveelheid gegevens, door archieven die tot een absurde diepte in archieven zijn genest, of door een archief dat een kopie van zichzelf bevat). phpMussel past verschillende beveiligingen toe hiertegen:

- **Recursiediepte:** Archieven in archieven worden alleen gescand tot de diepte die is opgegeven door `max_recursion` (de standaardwaarde is 3). Alles wat dieper is genest, wordt gedetecteerd als "Recursion depth limit exceeded".
- **Quines:** In de context van archieven is een "quine" een archief of gecomprimeerd bestand dat een exacte kopie van zichzelf bevat (of van een archief dat het bevat), waardoor een scanner die archieven recursief uitpakt zou blijven draaien tot de bronnen op zijn. Deze worden gedetecteerd als "Quine" en niet verder uitgepakt.
- **Groottelimieten:** De richtlijnen `max_decompressed_entry_size` en `max_decompressed_total_size` beperken hoe groot uitgepakte inhoud kan worden. Inhoud boven de limieten wordt afgekapt (wat binnen de limieten valt, wordt nog steeds gescand), en de scan wordt als gedeeltelijk gemarkeerd (zie [de scanner-API](#user-content-SECTION3)). De limieten worden automatisch verlaagd wanneer PHP weinig geheugen beschikbaar heeft.
- **Aantal bestanden:** De richtlijn `max_files_in_archives` beperkt het aantal bestanden dat uit één archief wordt gescand (de standaardwaarde is geen limiet).
- **Lagen en tijd:** Gecomprimeerde gegevens in gecomprimeerde gegevens (bijvoorbeeld een GZ-bestand dat een BZ-bestand bevat dat ...) worden uitgepakt tot maximaal 16 lagen, en het uitpakken van gecomprimeerde bestanden is onderworpen aan een tijdsbudget (een derde van de `max_execution_time` van PHP wanneer PHP de uitvoeringstijd beperkt, anders 30 seconden).
- **Versleuteling:** Omdat de inhoud van versleutelde archieven (en van andere versleutelde containers, zoals met een wachtwoord beveiligde PDF-documenten en Microsoft Office-documenten) niet kan worden gescand, kan de richtlijn `block_encrypted_archives` worden gebruikt om ze te blokkeren.

De meeste formaten worden uitgepakt door phpMussels eigen code, maar sommige zijn afhankelijk van PHP-extensies (ZIP van `zip`, RAR van `rar`, LZF van `lzf` en BZ van `bz2`; sommige formaten gebruiken `zlib` voor deflate-gecomprimeerde inhoud). Wanneer een extensie ontbreekt, kan alles wat ervan afhangt niet worden uitgepakt.

#### <a name="PDF_OLE_SCANNING"></a>Wat scant phpMussel in PDF-documenten en Microsoft Office-documenten?

Elk bestand wordt eerst als geheel gescand. Dat is genoeg voor inhoud die wordt opgeslagen zoals ze is, maar niet voor inhoud die in een omgezette vorm wordt opgeslagen (bijvoorbeeld gecomprimeerd), die signatures niet kunnen zien zonder dat ze eerst wordt gedecodeerd. Voor PDF-documenten en OLE-samengestelde bestanden (het binaire formaat dat wordt gebruikt door oudere Microsoft Office-documenten zoals DOC, XLS en PPT, en door de `vbaProject.bin`-macroparts in moderne Office-documenten) decodeert phpMussel daarom zulke inhoud en scant die ook, waarbij het ze ongeveer op dezelfde manier behandelt als de inhoud van een archief:

- **PDF-documenten:**
  - Ingebedde bestanden (gescand onder hun echte namen, en als ze zelf archieven of documenten zijn, op hun beurt gescand).
  - JavaScript.
  - De gedecodeerde inhoud van objectstromen, omdat compressie anders dingen zoals start- en openacties voor signatures verbergt.
  - De kruisverwijzingsgegevens van het document worden niet vertrouwd (ze zijn vaak beschadigd of vervalst in schadelijke bestanden). In plaats daarvan wordt elk object dat in het bestand wordt gevonden bekeken, inclusief eerdere versies die zijn achtergelaten door incrementele updates.
- **OLE-samengestelde bestanden:**
  - VBA-macrobroncode (die gecomprimeerd wordt opgeslagen en voor het scannen wordt gedecomprimeerd).
  - Objecten die in het document zijn ingebed (bijvoorbeeld bestanden die in Word- of Excel-documenten zijn ingebed, en de ingebedde objecten van PowerPoint-presentaties), die op hun beurt worden gescand, inclusief eventuele macro's daarin.
  - Moderne Office-documenten (DOCX, XLSX, PPTX enzovoort) en OpenDocument-bestanden zijn ZIP-archieven en worden als zodanig gescand, inclusief eventuele macroparts daarin.

Dezelfde limieten gelden als voor archieven: de richtlijnen `max_decompressed_entry_size` en `max_decompressed_total_size` beperken hoeveel inhoud wordt gedecodeerd (inhoud boven de limieten wordt afgekapt en de scan wordt als gedeeltelijk gemarkeerd), het aantal items dat uit één PDF-document wordt blootgesteld is beperkt, en versleutelde PDF-documenten en Office-documenten worden geblokkeerd wanneer `block_encrypted_archives` is ingeschakeld (anders wordt de scan als gedeeltelijk gemarkeerd, omdat de versleutelde inhoud niet kan worden gescand). Zie [de scanner-API](#user-content-SECTION3) voor hoe gedeeltelijke scans worden gemeld.

---


### 9. <a name="SECTION9"></a>JURIDISCHE INFORMATIE

#### 9.0 SECTIE PREAMBULE

Deze sectie van de documentatie is bedoeld om mogelijke juridische overwegingen met betrekking tot het gebruik en de implementatie van het pakket te beschrijven, en om wat daarmee verband houdende basisinformatie te verstrekken. Dit kan voor sommige gebruikers belangrijk zijn om te voldoen aan eventuele wettelijke vereisten in de landen waarin zij actief zijn, en sommige gebruikers moeten mogelijk hun websitebeleid aanpassen in overeenstemming met deze informatie.

Houd er rekening mee dat ik (de auteur van het pakket) geen advocaat ben, en geen gekwalificeerde juridische professional van welke aard dan ook. Daarom ben ik niet juridisch bevoegd om juridisch advies te geven. Ook kunnen in sommige gevallen de exacte wettelijke vereisten per land en rechtsgebied verschillen, en deze uiteenlopende vereisten kunnen soms met elkaar in strijd zijn (zoals bijvoorbeeld in het geval van landen die voorrang geven aan [privacyrechten](https://nl.wikipedia.org/wiki/Privacy) en het [recht om te worden vergeten](https://nl.wikipedia.org/wiki/Recht_om_vergeten_te_worden), tegenover landen die voorrang geven aan uitgebreide [dataretentie](https://nl.wikipedia.org/wiki/Dataretentie)). Houd er ook rekening mee dat de toegang tot het pakket niet beperkt is tot specifieke landen of rechtsgebieden, en dat de gebruikers van het pakket daarom waarschijnlijk geografisch verspreid zijn. Gezien deze punten ben ik niet in de positie om te zeggen wat het voor alle gebruikers in alle opzichten betekent om "aan de wet te voldoen". Ik hoop echter dat de informatie hierin u zal helpen om zelf te beslissen wat u moet doen om in de context van het pakket aan de wet te blijven voldoen. Als u twijfels of zorgen hebt over de informatie hierin, of als u aanvullende juridische hulp en advies nodig hebt, raad ik u aan een gekwalificeerde juridische professional te raadplegen.

#### 9.1 AANSPRAKELIJKHEID EN VERANTWOORDELIJKHEID

Zoals al vermeld in de licentie van het pakket, wordt het pakket geleverd zonder enige garantie. Dit omvat (maar is niet beperkt tot) elke vorm van aansprakelijkheid. Het pakket wordt u voor uw gemak aangeboden, in de hoop dat het nuttig zal zijn, en dat het u enig voordeel oplevert. Of u het pakket gebruikt of implementeert, is echter uw eigen keuze. U bent niet verplicht om het pakket te gebruiken of te implementeren, maar als u dat doet, bent u verantwoordelijk voor die beslissing. Noch ik, noch andere bijdragers aan het pakket, zijn juridisch aansprakelijk voor de gevolgen van de beslissingen die u neemt, ongeacht of deze direct, indirect, impliciet of anderszins zijn.

#### 9.2 DERDEN

Afhankelijk van de precieze configuratie en implementatie, kan het pakket in sommige gevallen communiceren en informatie delen met derden. Deze informatie kan in sommige contexten door sommige rechtsgebieden worden gedefinieerd als "[persoonsgegevens](https://nl.wikipedia.org/wiki/Persoonsgegevens)".

Hoe deze informatie door deze derden kan worden gebruikt, is onderworpen aan de verschillende beleidsregels van deze derden, en valt buiten het bestek van deze documentatie. In al deze gevallen kan het delen van informatie met deze derden echter worden uitgeschakeld. Als u ervoor kiest om het in te schakelen, is het in al deze gevallen uw verantwoordelijkheid om eventuele zorgen die u hebt over de privacy, de veiligheid en het gebruik van persoonsgegevens door deze derden te onderzoeken. Als er twijfels bestaan, of als u niet tevreden bent met de manier waarop deze derden met persoonsgegevens omgaan, is het wellicht het beste om het delen van informatie met deze derden volledig uit te schakelen.

Met het oog op transparantie wordt hieronder beschreven welke soort informatie wordt gedeeld, en met wie.

##### 9.2.0 WEBFONTS

Sommige aangepaste thema's, evenals de standaard UI ("gebruikersinterface") voor de frontend van phpMussel en de pagina "Upload Geweigerd", kunnen webfonts gebruiken om esthetische redenen. Webfonts zijn standaard uitgeschakeld, maar indien ingeschakeld, vindt directe communicatie plaats tussen de browser van de gebruiker en de service die de webfonts host. Dit kan mogelijk inhouden dat informatie wordt doorgegeven zoals het IP-adres van de gebruiker, user agent, besturingssysteem, en andere details die beschikbaar zijn voor het verzoek. De meeste van deze webfonts worden gehost door de [Google Fonts](https://fonts.google.com/)-service.

*Relevante configuratieopties:*
- `general` -> `disable_webfonts`

##### 9.2.1 URL SCANNER

URL's die worden gevonden in bestandsuploads kunnen worden gedeeld met de Google Safe Browsing API, afhankelijk van hoe het pakket is geconfigureerd. De Google Safe Browsing API heeft API-sleutels nodig om correct te werken, en is daarom standaard uitgeschakeld.

*Relevante configuratieopties:*
- `urlscanner` -> `google_api_key`

##### 9.2.2 VIRUS TOTAL

Wanneer phpMussel een bestandsupload scant, kunnen de hashes van die bestanden worden gedeeld met de Virus Total API, afhankelijk van hoe het pakket is geconfigureerd. Er zijn plannen om op enig moment in de toekomst volledige bestanden te kunnen delen, maar deze functie wordt op dit moment niet door het pakket ondersteund. De Virus Total API heeft een API-sleutel nodig om correct te werken, en is daarom standaard uitgeschakeld.

Informatie (inclusief bestanden en gerelateerde bestandsmetadata) die wordt gedeeld met Virus Total, kan ook worden gedeeld met hun partners en diverse anderen voor onderzoeksdoeleinden. Dit wordt in meer detail beschreven in hun privacybeleid.

*Zien: [Privacy Policy &ndash; VirusTotal](https://support.virustotal.com/hc/en-us/articles/115002168385-Privacy-Policy).*

*Relevante configuratieopties:*
- `virustotal` -> `vt_public_api_key`

#### 9.3 LOGGEN

Te toggen is om een aantal redenen een belangrijk onderdeel van phpMussel. Zonder loggen kan het moeilijk zijn om valse positieven te diagnosticeren, om precies vast te stellen hoe performant phpMussel zich in een bepaalde context bevindt, en het kan moeilijk zijn om te bepalen waar zijn tekortkomingen kunnen zijn, en welke veranderingen nodig kunnen zijn voor de configuratie of signatures dienovereenkomstig, zodat het blijft functioneren zoals bedoeld. Ongeacht, loggen is misschien niet wenselijk voor alle gebruikers, en blijft volledig optioneel. In phpMussel te loggen is standaard uitgeschakeld. Om dit in te schakelen, moet phpMussel dienovereenkomstig worden geconfigureerd.

Ook, als te loggen wettelijk toegestaan is, en voor zover dat wettelijk toegestaan is (bijvoorbeeld, de soorten informatie die kan worden vastgelegd, voor hoelang, en onder welke omstandigheden), kan variëren, afhankelijk van het rechtsgebied en de context waarin phpMussel wordt geïmplementeerd (bijvoorbeeld, of u als een individu, als een bedrijf, en op commerciële of niet-commerciële basis opereert). Het kan daarom nuttig zijn om dit gedeelte zorgvuldig door te lezen.

phpMussel kan informatie op verschillende manieren loggen, wat verschillende soorten informatie inhoudt, om verschillende redenen.

##### 9.3.0 SCAN LOGS

Indien ingeschakeld in de pakketconfiguratie houdt phpMussel logs bij van de bestanden die worden gescand. Dit type loggen is beschikbaar in twee verschillende indelingen:
- Door mensen leesbare logbestanden.
- Geserialiseerde logbestanden.

Invoer naar een mensen leesbaar logbestand ziet er meestal als volgt uit (bijvoorbeeld):

```
Sun, 19 Jul 2020 13:33:31 +0800 Gestart.
→ "ascii_standard_testfile.txt" aan het verifiëren.
─→ Gedetecteerd phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)!
Sun, 19 Jul 2020 13:33:31 +0800 Afgewerkt.
```

Een scan log bevat meestal de volgende informatie:
- De datum en tijd waarop het bestand is gescand.
- De naam van het gescande bestand.
- Wat werd er in het bestand gedetecteerd (als er iets werd gedetecteerd).

*Relevante configuratieopties:*
- `general` -> `scan_log`
- `general` -> `scan_log_serialized`

Wanneer deze richtlijnen leeg worden gelaten, blijft dit type logboek uitgeschakeld.

##### 9.3.1 UPLOADS LOG

Indien ingeschakeld in de pakketconfiguratie houdt phpMussel logs bij van de uploads die zijn geblokkeerd.

*Als voorbeeld:*

```
Datum: Sun, 19 Jul 2020 13:33:31 +0800
IP adres: 127.0.0.x
== Scanresultaten (waarom gemarkeerd) ==
Gedetecteerd phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)!
== Hash signatures reconstructie ==
dcacac499064454218823fbabff7e09b5b011c0c877ee6f215f35bffb195b6e9:654:ascii_standard_testfile.txt
In quarantaine geplaatst als "1595142388-2e017ea9ac1478e45dc15794a1fc18c0.qfu".
```

Deze logs bevatten doorgaans de volgende informatie:
- De datum en tijd waarop de upload is geblokkeerd.
- Het IP-adres waar de upload vandaan komt.
- De reden waarom het bestand werd geblokkeerd (wat werd gedetecteerd).
- De naam van het bestand geblokkeerd.
- De checksum en de grootte van het bestand geblokkeerd.
- Of het bestand in quarantaine is geplaatst en onder welke interne naam.

*Relevante configuratieopties:*
- `web` -> `uploads_log`

##### 9.3.2 FRONTEND LOGGEN

Dit type loggen is bedoeld voor pogingen om bij de frontend in te loggen, en gebeurt alleen op wanneer een gebruiker zich probeert in te loggen bij de frontend (ervan uitgaande dat de frontend-toegang is ingeschakeld).

Een frontend logsinvoer bevat het IP-adres van de gebruiker die probeert in te loggen, de datum en tijd waarop de poging heeft plaatsgevonden, en de resultaten van de poging (ingelogd succesvol of niet). Een frontend logsinvoer ziet er meestal als volgt uit (bijvoorbeeld):

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - Ingelogd.
```

*Relevante configuratieopties:*
- `general` -> `frontend_log`

##### 9.3.3 LOGROTATIE

Mogelijk wilt u logbestanden na een bepaalde periode opschonen, of bent u daartoe wettelijk verplicht (d.w.z. de tijd dat u logbestanden wettelijk mag bewaren, kan bij wet beperkt zijn). U kunt dit bereiken door datum/tijd-markeringen op te nemen in de namen van uw logbestanden, zoals gespecificeerd in uw pakketconfiguratie (bijv. `{yyyy}-{mm}-{dd}.log`), en vervolgens logrotatie in te schakelen (met logrotatie kunt u een actie op logbestanden uitvoeren wanneer opgegeven limieten worden overschreden).

Bijvoorbeeld: Als ik wettelijk verplicht was om logbestanden na 30 dagen te verwijderen, zou ik `{dd}.log` in de namen van mijn logbestanden kunnen opgeven (`{dd}` staat voor dagen), de waarde van `log_rotation_limit` op 30 kunnen zetten, en de waarde van `log_rotation_action` op `Delete` kunnen zetten.

Omgekeerd, als u verplicht bent om logbestanden gedurende lange tijd te bewaren, kunt u ofwel helemaal geen logrotatie gebruiken, ofwel de waarde van `log_rotation_action` op `Archive` zetten om logbestanden te comprimeren, waardoor ze in totaal minder schijfruimte innemen.

*Relevante configuratieopties:*
- `general` -> `log_rotation_limit`
- `general` -> `log_rotation_action`

##### 9.3.4 LOGTRUNCATIE

Het is ook mogelijk om afzonderlijke logbestanden af te kappen wanneer ze een bepaalde grootte overschrijden, als dit iets is dat u misschien nodig hebt of zou willen doen.

*Relevante configuratieopties:*
- `general` -> `truncate`

##### 9.3.5 PSEUDONIMISERING VAN IP-ADRESSEN

Ten eerste, als u niet bekend bent met de term: "pseudonimisering" verwijst naar het zodanig verwerken van persoonsgegevens dat ze zonder aanvullende informatie niet meer aan een specifieke betrokkene kunnen worden gekoppeld, op voorwaarde dat die aanvullende informatie afzonderlijk wordt bewaard en onderworpen is aan technische en organisatorische maatregelen om ervoor te zorgen dat persoonsgegevens niet aan een natuurlijke persoon kunnen worden gekoppeld.

De volgende bronnen kunnen helpen om dit in meer detail uit te leggen:
- [[privacycompany.eu] Wat is het verschil tussen pseudonimiseren en anonimiseren van persoonsgegevens en wat zijn de gevolgen?](https://www.privacycompany.eu/blog-wat-is-het-verschil-tussen-pseudonimiseren-en-anonimiseren-van-persoonsgegevens-en-wat-zijn-de-gevolgen/)
- [[nen.nl] Pseudonimisatie](https://www.nen.nl/Normontwikkeling/Pseudonimisatie.htm)
- [[considerati.com] Anonimiseren en pseudonimiseren: wat is het verschil en wat is het belang ervan?](https://www.considerati.com/nl/publicaties/blog/anonimiseren-en-pseudonimiseren-wat-is-het-verschil-en-wat-is-het-belang-ervan/)
- [[Wikipedia] Pseudonimiseren](https://nl.wikipedia.org/wiki/Pseudonimiseren)

In sommige omstandigheden kunt u wettelijk verplicht zijn om PII die is verzameld, verwerkt of opgeslagen, te anonimiseren of te pseudonimiseren. Hoewel dit concept al geruime tijd bestaat, wordt "pseudonimisering" met name in de GDPR/DSGVO/AVG genoemd en specifiek aangemoedigd.

phpMussel kan IP-adressen pseudonimiseren wanneer ze worden gelogd, als dit iets is dat u misschien nodig hebt of zou willen doen. Wanneer phpMussel IP-adressen bij het loggen pseudonimiseert, worden het laatste octet van IPv4-adressen, en alles na het tweede deel van IPv6-adressen, weergegeven als een "x" (waarmee IPv4-adressen in feite worden afgerond naar het beginadres van het 24e subnet waarvan ze deel uitmaken, en IPv6-adressen naar het beginadres van het 32e subnet waarvan ze deel uitmaken).

*Relevante configuratieopties:*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 STATISTIEKEN

phpMussel is optioneel in staat om statistieken bij te houden, zoals het totale aantal gescande en geblokkeerde bestanden sinds een bepaald tijdstip. Deze functie is standaard uitgeschakeld, maar kan worden ingeschakeld via de pakketconfiguratie. Het type gevolgde informatie moet niet als PII worden beschouwd.

*Relevante configuratieopties:*
- `general` -> `statistics`

##### 9.3.7 ENCRYPTIE

phpMussel codeert de cache of logboekinformatie niet. [Encryptie](https://nl.wikipedia.org/wiki/Encryptie) voor de cache en logs kunnen in de toekomst worden geïntroduceerd, maar er zijn momenteel geen specifieke plannen voor. Als u zich zorgen maakt over ongeautoriseerde derden die toegang krijgen tot delen van phpMussel die mogelijk PII of gevoelige informatie bevatten, zoals de cache of logbestanden, raad ik phpMussel aan niet te installeren op een openbare locatie (b.v., installeer phpMussel buiten de standaard `public_html` folder of gelijkwaardig daarvan beschikbaar voor de meeste standaard webservers) en dat de juiste beperkende machtigingen worden afgedwongen voor de folder waar deze zich bevindt. Als dat niet voldoende is om uw zorgen weg te nemen, configureer dan phpMussel als zodanig dat de soorten informatie die uw zorgen veroorzaken, niet zullen worden verzameld of ingelogd (zoals door loggen uit te schakelen).

#### 9.4 COOKIES

Wanneer een gebruiker zich met succes ingelogd bij de frontend, stelt phpMussel een [cookie](https://nl.wikipedia.org/wiki/Cookie_(internet)) in om de gebruiker te kunnen onthouden voor volgende verzoeken (d.w.z., cookies worden gebruikt om de gebruiker te authenticeren voor een login-sessie). Op de inlogpagina wordt een cookiewaarschuwing prominent weergegeven, waardoor de gebruiker wordt gewaarschuwd dat een cookie zal worden ingesteld als deze zich bezighoudt met de relevante actie. Cookies zijn niet ingesteld op andere punten in de codebase.

#### 9.5 MARKETING EN ADVERTEREN

phpMussel verzamelt of verwerkt geen informatie voor marketing of advertentie doeleinden, en verkoopt of profiteert niet van verzamelde of geregistreerde informatie. phpMussel is geen commerciële onderneming, en houdt geen verband met commerciële belangen, dus het zou geen zin hebben om deze dingen te doen. Dit is sinds het begin van het project het geval geweest, en is nog steeds het geval. Bovendien zou het doen van deze dingen contraproductief zijn ten opzichte van de geest en het beoogde doel van het project als geheel, en zolang ik het project blijf onderhouden, zal het nooit gebeuren.

#### 9.6 PRIVACYBELEID

In sommige omstandigheden kan het wettelijk verplicht zijn om duidelijk een link naar uw privacybeleid te tonen op alle pagina's en secties van uw website. Dit kan belangrijk zijn als middel om ervoor te zorgen dat gebruikers goed geïnformeerd zijn over uw exacte privacypraktijken, de soorten PII die u verzamelt, en hoe u van plan bent om het te gebruiken. Om een dergelijke link op de pagina "Upload Geweigerd" van phpMussel te kunnen opnemen, wordt een configuratie-optie verstrekt om de URL van uw privacybeleid op te geven.

*Relevante configuratieopties:*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO/AVG

De Algemene Verordening Gegevensbescherming (AVG, of GDPR/DSGVO) is een verordening van de Europese Unie, die op 25 mei 2018 van toepassing is geworden. Het primaire doel van de verordening is om burgers en inwoners van de EU controle te geven over hun eigen persoonsgegevens, en om de regelgeving binnen de EU met betrekking tot privacy en persoonsgegevens te harmoniseren.

De verordening bevat specifieke bepalingen over de verwerking van "[persoonsgegevens](https://nl.wikipedia.org/wiki/Persoonsgegevens)" (PII) van "betrokkenen" (elke geïdentificeerde of identificeerbare natuurlijke persoon) vanuit of binnen de EU. Om aan de verordening te voldoen, moeten "ondernemingen" (zoals gedefinieerd door de verordening), en alle relevante systemen en processen, standaard "[privacy by design](https://autoriteitpersoonsgegevens.nl/nl/zelf-doen/privacycheck/privacy-design)" implementeren, de hoogst mogelijke privacy-instellingen gebruiken, de nodige waarborgen implementeren voor alle opgeslagen of verwerkte informatie (inclusief, maar niet beperkt tot, pseudonimisering of volledige anonimisering van gegevens), en duidelijk en ondubbelzinnig verklaren welke soorten gegevens zij verzamelen, hoe zij deze verwerken, om welke redenen, hoe lang zij deze bewaren, en of zij deze gegevens met derden delen, welke soorten gegevens met derden worden gedeeld, hoe, waarom, enzovoort.

Gegevens mogen niet worden verwerkt, tenzij daarvoor een wettelijke grondslag bestaat, zoals gedefinieerd door de verordening. In het algemeen betekent dit dat de gegevens van een betrokkene alleen rechtmatig kunnen worden verwerkt om aan wettelijke verplichtingen te voldoen, of nadat de betrokkene uitdrukkelijke, goed geïnformeerde en ondubbelzinnige toestemming heeft gegeven.

Omdat aspecten van de verordening in de loop van de tijd kunnen veranderen, is het, om de verspreiding van verouderde informatie te voorkomen, wellicht beter om via een gezaghebbende bron kennis te nemen van de verordening, in plaats van de relevante informatie simpelweg hier in de documentatie van het pakket op te nemen (die uiteindelijk verouderd kan raken naarmate de verordening verandert).

[EUR-Lex](https://eur-lex.europa.eu/) (een onderdeel van de officiële website van de Europese Unie dat informatie biedt over EU-wetgeving) biedt uitgebreide informatie over GDPR/DSGVO/AVG, beschikbaar in 24 verschillende talen (op het moment van schrijven), en te downloaden in PDF-formaat. Ik raad zeker aan om de informatie die zij bieden te lezen, om meer te leren over GDPR/DSGVO/AVG:
- [VERORDENING (EU) 2016/679 VAN HET EUROPEES PARLEMENT EN DE RAAD](https://eur-lex.europa.eu/legal-content/NL/TXT/?uri=celex:32016R0679)

[Intersoft Consulting](https://www.intersoft-consulting.de/) biedt ook uitgebreide informatie over GDPR/DSGVO/AVG, beschikbaar in het Duits en Engels, die nuttig kan zijn om meer te leren over GDPR/DSGVO/AVG:
- [General Data Protection Regulation (GDPR) – Final text neatly arranged](https://gdpr-info.eu/)

Als alternatief is er op Wikipedia een kort (niet-gezaghebbend) overzicht van GDPR/DSGVO/AVG beschikbaar:
- [Algemene verordening gegevensbescherming](https://nl.wikipedia.org/wiki/Algemene_verordening_gegevensbescherming)

---


Laatst Bijgewerkt: 28 December 2026 (2026.12.28).
