## Documentazione per phpMussel v3 (Italiano).

### Contenuti
- 1. [PREAMBOLO](#user-content-SECTION1)
- 2. [COME INSTALLARE](#user-content-SECTION2)
- 3. [COME USARE](#user-content-SECTION3)
- 4. [ESTENDENDO PHPMUSSEL](#user-content-SECTION4)
- 5. [OPZIONI DI CONFIGURAZIONE](#user-content-SECTION5)
- 6. [FORMATO DELLE FIRME](#user-content-SECTION6)
- 7. [PROBLEMI DI COMPATIBILITÀ NOTI](#user-content-SECTION7)
- 8. [DOMANDE FREQUENTI (FAQ)](#user-content-SECTION8)
- 9. [INFORMAZIONI LEGALI](#user-content-SECTION9)

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project change, it doesn't make sense for me to spend money on translations. Because I'm the sole author/developer/maintainer for the project and I'm not a polyglot, any translations I produce are very likely to contain errors. Unfortunately, that isn't likely to change. If you find any such errors, your help in correcting them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too difficult to work with, please refer to the original English source. If a translation is incomprehensible beyond repair, let me know which, and I can delete it. If you're not sure how to create a pull request, please ask; I can help.*

---


### 1. <a name="SECTION1"></a>PREAMBOLO

Grazie per aver scelto phpMussel, uno script PHP progettato per rilevare trojan, virus, malware e altre minacce nei file caricati sul sistema, ovunque lo script sia integrato, basato sulle firme di ClamAV e di altri.

[PHPMUSSEL](https://phpmussel.github.io/) COPYRIGHT 2013 e oltre GNU/GPLv2 [Caleb M (Maikuolan)](https://github.com/Maikuolan).

Questo script è software libero; è possibile ridistribuirlo e/o modificarlo secondo i termini della GNU General Public License, come pubblicata dalla Free Software Foundation; sia la versione 2 della licenza, sia (a propria scelta) una versione successiva. Questo script è distribuito nella speranza che sia utile, ma SENZA ALCUNA GARANZIA; senza neppure le garanzie implicite di COMMERCIABILITÀ o IDONEITÀ PER UNO SCOPO PARTICOLARE. Per ulteriori dettagli, vedere la GNU General Public License, disponibile nel file `LICENSE.txt` e anche all'indirizzo:
- <https://www.gnu.org/licenses/>.
- <https://opensource.org/licenses/>.

Un ringraziamento speciale a [ClamAV](https://www.clamav.net/), sia per l'ispirazione del progetto sia per le firme utilizzate da questo script: senza di esse, probabilmente lo script non esisterebbe o, nella migliore delle ipotesi, avrebbe un valore molto limitato.

Un ringraziamento speciale a GitHub e Bitbucket per l'hosting dei file del progetto e alle ulteriori fonti di alcune delle firme utilizzate da phpMussel: [PhishTank](https://www.phishtank.com/), [NLNetLabs](https://nlnetlabs.nl/), [Malware.Expert](https://malware.expert/) e altri, e un ringraziamento a tutti coloro che sostengono il progetto, a chiunque altro possa essere stato dimenticato, e a tutti coloro che utilizzano lo script.

---


### 2. <a name="SECTION2"></a>COME INSTALLARE

#### 2.0 INSTALLAZIONE CON COMPOSER

Il modo consigliato per installare phpMussel v3 è tramite Composer.

Per comodità, è possibile installare le dipendenze di phpMussel più comunemente necessarie tramite il vecchio repository principale di phpMussel:

`composer require phpmussel/phpmussel`

In alternativa, è possibile scegliere singolarmente quali dipendenze servono per la propria implementazione. Potrebbe essere necessario solo un sottoinsieme specifico di dipendenze, e non tutto.

Per utilizzare phpMussel in qualsiasi modo, è necessaria la base di codice principale (core) di phpMussel:

`composer require phpmussel/core`

Fornisce un'interfaccia amministrativa front-end per phpMussel:

`composer require phpmussel/frontend`

Fornisce la scansione automatica dei caricamenti di file per il proprio sito web:

`composer require phpmussel/web`

Fornisce la possibilità di utilizzare phpMussel come applicazione interattiva in modalità CLI:

`composer require phpmussel/cli`

Fornisce un ponte tra phpMussel e PHPMailer, consentendo a phpMussel di utilizzare PHPMailer per l'autenticazione a due fattori, le notifiche via e-mail sui caricamenti di file bloccati, ecc:

`composer require phpmussel/phpmailer`

Affinché phpMussel possa rilevare qualsiasi cosa, è necessario installare le firme. Non esiste un pacchetto specifico a tale scopo. Per installare le firme, fare riferimento alla sezione successiva di questo documento.

In alternativa, se non si desidera utilizzare Composer, è possibile scaricare degli archivi ZIP preconfezionati da qui:

https://github.com/phpMussel/Examples

Gli archivi ZIP preconfezionati includono tutte le dipendenze sopra indicate, nonché tutti i file di firma standard di phpMussel, insieme ad alcuni esempi su come utilizzare phpMussel nella propria implementazione.

#### <a name="INSTALLING_SIGNATURES"></a>2.1 INSTALLAZIONE DELLE FIRME

Le firme sono necessarie a phpMussel per rilevare minacce specifiche. Esistono 2 metodi principali per installare le firme:

1. Generare le firme con «SigTool» e installarle manualmente.
2. Scaricare le firme da «phpMussel/Signatures» o da «phpMussel/Examples» e installarle manualmente.

##### 2.1.0 Generare le firme con «SigTool» e installarle manualmente

*Vedere: [Documentazione di SigTool](https://github.com/phpMussel/SigTool#documentation).*

*Nota anche: SigTool elabora solo le firme di ClamAV. Per ottenere firme da altre fonti, come quelle scritte appositamente per phpMussel (che includono le firme necessarie per rilevare i campioni di test di phpMussel), questo metodo dovrà essere integrato con uno degli altri metodi qui indicati.*

##### 2.1.1 Scaricare le firme da «phpMussel/Signatures» o «phpMussel/Examples» e installarle manualmente

Innanzitutto, visitare [phpMussel/Signatures](https://github.com/phpMussel/Signatures). Il repository contiene vari file di firma compressi con GZ. Scaricare i file necessari, decomprimerli e copiarli nella directory delle firme dell'installazione.

In alternativa, scaricare l'archivio ZIP più recente da [phpMussel/Examples](https://github.com/phpMussel/Examples). Le firme contenute in tale archivio possono quindi essere copiate/incollate nella propria installazione.

---


### 3. <a name="SECTION3"></a>COME USARE

#### 3.0 CONFIGURAZIONE DI PHPMUSSEL

Dopo aver installato phpMussel, è necessario un file di configurazione per configurarlo. I file di configurazione di phpMussel possono essere in formato INI o YML. Se si utilizza uno degli archivi ZIP di esempio, saranno già disponibili due file di configurazione di esempio, `phpmussel.ini` e `phpmussel.yml`; è possibile scegliere uno di questi come base, se lo si desidera. Se non si utilizza uno degli archivi ZIP di esempio, sarà necessario creare un nuovo file.

Se la configurazione predefinita di phpMussel è soddisfacente e non si desidera modificare nulla, è possibile utilizzare un file vuoto come file di configurazione. Tutto ciò che non è configurato nel file di configurazione utilizza il proprio valore predefinito, quindi è necessario configurare esplicitamente qualcosa solo se lo si vuole diverso dal valore predefinito (un file di configurazione vuoto fa sì che phpMussel utilizzi tutta la configurazione predefinita).

Se si desidera utilizzare il front-end di phpMussel, è possibile configurare tutto dalla pagina di configurazione del front-end. Tuttavia, dalla v3 in poi le informazioni di accesso del front-end sono memorizzate nel file di configurazione; quindi, per accedere al front-end, è necessario almeno configurare un account con cui accedere e, da quel momento, sarà possibile accedere e utilizzare la pagina di configurazione del front-end per configurare tutto il resto.

Gli esempi seguenti aggiungono un nuovo account al front-end con il nome utente «admin» e la password «password».

Per i file INI:

```INI
[user.admin]
password='$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK'
permissions='1'
```

Per i file YML:

```YAML
user.admin:
 password: "$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK"
 permissions: 1
```

Il file di configurazione può avere qualsiasi nome (purché se ne conservi l'estensione, in modo che phpMussel sappia quale formato utilizza) e può essere memorizzato in qualsiasi posizione. È possibile indicare a phpMussel dove trovare il file di configurazione fornendone il percorso al momento dell'istanziazione del loader. Se non viene fornito alcun percorso, phpMussel proverà a trovarlo nella directory principale della directory vendor.

In alcuni ambienti, come Apache, è anche possibile nascondere il file di configurazione e impedirne l'accesso pubblico inserendo un punto all'inizio del nome.

Per ulteriori informazioni sulle varie direttive di configurazione disponibili per phpMussel, fare riferimento alla sezione di configurazione di questo documento.

#### 3.1 PHPMUSSEL CORE

Indipendentemente da come si desideri utilizzare phpMussel, quasi tutte le implementazioni conterranno almeno qualcosa di simile a quanto segue:

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
```

Come suggeriscono i nomi di queste classi, il loader è responsabile della preparazione degli elementi di base necessari per utilizzare phpMussel, e lo scanner è responsabile di tutte le funzionalità principali di scansione.

Il costruttore del loader accetta cinque parametri, tutti facoltativi.

```PHP
public function __construct(
    string $ConfigurationPath = '',
    string $CachePath = '',
    string $QuarantinePath = '',
    string $SignaturesPath = '',
    string $VendorPath = ''
)
```

Il primo parametro è il percorso completo del file di configurazione. Se omesso, phpMussel cercherà un file di configurazione denominato `phpmussel.ini` o `phpmussel.yml`, nella directory principale della directory vendor.

Il secondo parametro è il percorso di una directory che si autorizza phpMussel a utilizzare per la memorizzazione in cache e l'archiviazione temporanea dei file. Se omesso, phpMussel tenterà di creare una nuova directory da utilizzare, denominata `phpmussel-cache`, nella directory principale della directory vendor. Se si desidera specificare personalmente questo percorso, è preferibile scegliere una directory vuota, per evitare la perdita indesiderata di altri dati nella directory specificata.

Il terzo parametro è il percorso di una directory che si autorizza phpMussel a utilizzare per la quarantena. Se omesso, phpMussel tenterà di creare una nuova directory da utilizzare, denominata `phpmussel-quarantine`, nella directory principale della directory vendor. Se si desidera specificare personalmente questo percorso, è preferibile scegliere una directory vuota, per evitare la perdita indesiderata di altri dati nella directory specificata. Si consiglia vivamente di impedire l'accesso pubblico alla directory utilizzata per la quarantena.

Il quarto parametro è il percorso della directory che contiene i file di firma di phpMussel. Se omesso, phpMussel cercherà i file di firma in una directory denominata `phpmussel-signatures`, nella directory principale della directory vendor.

Il quinto parametro è il percorso della directory vendor. Non dovrebbe mai indicare altro. Se omesso, phpMussel tenterà di individuare questa directory autonomamente. Questo parametro è fornito per facilitare l'integrazione con implementazioni che potrebbero non avere la stessa struttura di un tipico progetto Composer.

Il costruttore dello scanner accetta un solo parametro, obbligatorio: l'oggetto loader istanziato. Poiché viene passato per riferimento, il loader deve essere istanziato in una variabile (creare un'istanza del loader direttamente nello scanner, passandola per valore, non è il modo corretto di utilizzare phpMussel).

```PHP
public function __construct(\phpMussel\Core\Loader &$Loader)
```

#### 3.2 SCANSIONE AUTOMATICA DEI CARICAMENTI DI FILE

Per istanziare il gestore dei caricamenti:

```PHP
$Web = new \phpMussel\Web\Web($Loader, $Scanner);
```

Per scansionare i caricamenti di file:

```PHP
$Web->scan();
```

Facoltativamente, phpMussel può tentare di riparare i nomi dei caricamenti se presentano problemi:

```PHP
$Web->demojibakefier();
```

Come esempio completo:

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

*Tentativo di caricare il file `ascii_standard_testfile.txt`, un campione benigno fornito al solo scopo di testare phpMussel:*

![Screenshot](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/web-v3.0.0-alpha2.png)

#### 3.3 MODALITÀ CLI

Per istanziare il gestore CLI:

```PHP
$CLI = new \phpMussel\CLI\CLI($Loader, $Scanner);
```

Come esempio completo:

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

Per istanziare il front-end:

```PHP
$FrontEnd = new \phpMussel\FrontEnd\FrontEnd($Loader, $Scanner);
```

Come esempio completo:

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

#### 3.5 API DELLO SCANNER

Se lo si desidera, l'API dello scanner di phpMussel può essere implementata anche all'interno di altri programmi e script.

Come esempio completo:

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

La parte importante da notare in questo esempio è il metodo `scan()`. Il metodo `scan()` accetta due parametri:

```PHP
public function scan(mixed $Files, int $Format = 0): mixed
```

Il primo parametro può essere una stringa o un array e indica allo scanner cosa scansionare. Può essere una stringa che indica un file o una directory specifici, oppure un array di tali stringhe per specificare più file/directory.

Quando è una stringa, dovrebbe indicare dove si trovano i dati. Quando è un array, le chiavi dell'array dovrebbero indicare i nomi originali degli elementi da scansionare e i valori dovrebbero indicare dove si trovano i dati.

Il secondo parametro è un numero intero e indica allo scanner come restituire i risultati della scansione.

Specificare 1 per restituire i risultati della scansione come un array contenente un numero intero per ciascun elemento scansionato.

Questi numeri interi hanno i seguenti significati:

Risultati | Descrizione
--:|:--
-5 | Indica che la scansione non è stata completata per altri motivi.
-4 | Indica che i dati non possono essere scansionati a causa della crittografia.
-3 | Indica che sono stati riscontrati problemi con i file di firma di phpMussel.
-2 | Indica che sono stati rilevati dati corrotti durante la scansione e quindi la scansione non è stata completata.
-1 | Indica che mancavano le estensioni richieste da PHP per eseguire la scansione e quindi la scansione non è stata completata.
0 | Indica che l'obiettivo della scansione non esiste e quindi non c'era nulla da scansionare.
1 | Indica che l'obiettivo è stato scansionato correttamente e non sono stati rilevati problemi.
2 | Indica che l'obiettivo è stato scansionato correttamente e sono stati rilevati problemi.

Specificare 2 per restituire i risultati della scansione come valore booleano.

Risultati | Descrizione
:-:|:--
`true` | Sono stati rilevati problemi (l'obiettivo della scansione è pericoloso).
`false` | Non sono stati rilevati problemi (l'obiettivo della scansione è probabilmente benigno).

Specificare 3 per restituire i risultati della scansione come un array contenente testo leggibile per ciascun elemento scansionato.

*Esempio di output:*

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

Specificare 4 per restituire i risultati della scansione come una stringa di testo leggibile (come 3, ma unita in un'unica stringa).

*Esempio di output:*

```
Detected phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)! Detected phpMussel-Testfile.CoEx (coex_testfile.rtf)! Detected encrypted archive or container; Encrypted archives and containers not permitted (encrypted.zip)!
```

Specificare *qualsiasi altro valore* per restituire testo formattato (cioè i risultati della scansione visualizzati quando si utilizza la modalità CLI).

*Esempio di output:*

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

##### Scansioni parziali

A volte, phpMussel non può scansionare tutto ciò che un obiettivo contiene. Questo può accadere quando l'obiettivo è più grande di `scannable_threshold`, quando il contenuto di un file compresso o di un archivio viene troncato in corrispondenza di uno dei limiti applicati durante l'estrazione (come `max_decompressed_entry_size` e `max_decompressed_total_size`), oppure quando un archivio o un documento è crittografato e `block_encrypted_archives` è disabilitato. In tali casi, l'obiettivo non viene bloccato e ciò che è stato possibile scansionare viene segnalato come privo di problemi. Per distinguere tra «nessun problema trovato» e «nessun problema trovato, ma non è stato controllato tutto», lo scanner tiene traccia di tali obiettivi:

- `$Scanner->wasPartial()` restituisce `true` quando qualsiasi obiettivo dell'ultima scansione poteva essere scansionato solo parzialmente.
- `$Loader->ScanResultsPartial` è un array degli obiettivi che sono stati scansionati solo parzialmente. Le sue chiavi sono i nomi degli obiettivi (come usati nei risultati della scansione) e i suoi valori sono array dei motivi: `scannable_threshold` (il limite di dimensione per i dati scansionabili), `decompression_limit` (la decompressione è stata troncata), `archive_limit` (il contenuto di un archivio è stato troncato) o `encrypted` (il contenuto era crittografato).
- Il testo formattato restituito per gli obiettivi senza problemi (ad esempio, l'output quando si utilizza la modalità CLI) indica «No problems found, but the scan was only partial.» invece di «No problems found.»

Gli altri formati di ritorno (interi, booleani e testo senza formattazione) non sono interessati.

*Vedere anche: [Come accedere a dettagli specifici sui file durante la scansione?](#user-content-SCAN_DEBUGGING)*

#### 3.6 AUTENTICAZIONE A DUE FATTORI

È possibile rendere il front-end più sicuro abilitando l'autenticazione a due fattori («2FA»). Quando si accede a un account con 2FA abilitato, viene inviato un messaggio e-mail all'indirizzo associato a tale account. Tale messaggio contiene un «codice 2FA», che l'utente deve inserire, oltre al nome utente e alla password, per poter accedere con tale account. Ciò significa che ottenere la password di un account non sarebbe sufficiente per consentire a un utente malintenzionato di accedere a tale account, perché avrebbe bisogno anche dell'accesso all'indirizzo e-mail associato per ricevere e utilizzare il codice 2FA associato alla sessione.

Dopo aver installato PHPMailer, è necessario compilare le direttive di configurazione di PHPMailer tramite la pagina di configurazione di phpMussel o il file di configurazione. Ulteriori informazioni su queste direttive di configurazione sono incluse nella sezione di configurazione di questo documento. Dopo aver compilato le direttive di configurazione di PHPMailer, impostare `enable_two_factor` su `true`. L'autenticazione a due fattori dovrebbe essere ora abilitata.

Successivamente, è necessario associare un indirizzo e-mail a un account, in modo che phpMussel sappia dove inviare i codici 2FA quando si accede con tale account. A tale scopo, utilizzare l'indirizzo e-mail come nome utente dell'account (come `foo@bar.tld`), oppure includere l'indirizzo e-mail come parte del nome utente nello stesso modo in cui si farebbe quando si invia normalmente un messaggio e-mail (come `Foo Bar <foo@bar.tld>`).

---


### 4. <a name="SECTION4"></a>ESTENDERE PHPMUSSEL

phpMussel è progettato pensando all'estensibilità. Le richieste di pull verso qualsiasi repository dell'organizzazione phpMussel e i [contributi](https://github.com/phpMussel/.github/blob/master/CONTRIBUTING.md) in generale sono sempre benvenuti. Tuttavia, se è necessario modificare o estendere phpMussel in modi non adatti a essere inviati a quei repository, ciò è possibile (ad esempio, per modifiche o estensioni specifiche della propria implementazione, che non possono essere rese pubbliche per esigenze di riservatezza o privacy della propria organizzazione, o che sarebbe preferibile pubblicare in un repository dedicato, come per plugin e nuovi pacchetti Composer che richiedono phpMussel).

Dalla v3, tutte le funzionalità di phpMussel esistono come classi; ciò significa che in alcuni casi i meccanismi di [ereditarietà degli oggetti](https://www.php.net/manual/en/language.oop5.inheritance.php) forniti da PHP potrebbero essere un modo semplice e appropriato per estendere phpMussel.

phpMussel fornisce anche meccanismi propri per l'estensibilità. Prima della v3, il meccanismo preferito era il sistema di plugin integrato di phpMussel. Dalla v3, il meccanismo preferito è l'orchestratore di eventi.

Il codice boilerplate per estendere phpMussel e per scrivere nuovi plugin è disponibile pubblicamente nel [repository boilerplates](https://github.com/phpMussel/plugin-boilerplates). È incluso anche un elenco di [tutti gli eventi attualmente supportati](https://github.com/phpMussel/plugin-boilerplates/tree/master/boilerplate-v3#currently-supported-events) e istruzioni più dettagliate su come utilizzare il codice boilerplate.

Si noterà che la struttura del codice boilerplate v3 è identica alla struttura dei vari repository di phpMussel v3 nell'organizzazione phpMussel. Non è una coincidenza. Quando possibile, si consiglia di utilizzare il codice boilerplate v3 per scopi di estensibilità e di adottare principi di progettazione simili a quelli di phpMussel v3 stesso. Se si sceglie di pubblicare la propria nuova estensione o il proprio plugin, è possibile integrarvi il supporto per Composer e, in linea teorica, altri potranno utilizzare l'estensione o il plugin esattamente come phpMussel v3 stesso, richiedendolo semplicemente insieme alle altre dipendenze Composer e applicando gli eventuali gestori di eventi necessari nella propria implementazione. (Naturalmente, è importante includere istruzioni con la pubblicazione, in modo che altri sappiano dell'esistenza di eventuali gestori di eventi necessari e di qualsiasi altra informazione utile per la corretta installazione e l'utilizzo della pubblicazione.)

---


### 5. <a name="SECTION5"></a>OPZIONI DI CONFIGURAZIONE

Il seguente è un elenco delle direttive di configurazione accettate da phpMussel, insieme con una descrizione del loro scopo e funzione.

```
Configurazione (v3)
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

#### «core» (Categoria)
Configurazione generale (eventuali direttive di configurazione di base non appartenenti ad altre categorie).

##### «scan_log» `[string]`
- Il nome del file in cui registrare tutti i risultati della scansione. Specificare un nome di file, o lasciare vuoto per disabilitare.

Consiglio utile: è possibile allegare informazioni su data/ora ai nomi dei file di log usando i segnaposto del formato ora. I segnaposto del formato ora disponibili sono mostrati in <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### «scan_log_serialized» `[string]`
- Il nome del file in cui registrare tutti i risultati della scansione (utilizzando un formato serializzato). Specificare un nome di file, o lasciare vuoto per disabilitare.

Consiglio utile: è possibile allegare informazioni su data/ora ai nomi dei file di log usando i segnaposto del formato ora. I segnaposto del formato ora disponibili sono mostrati in <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### «error_log» `[string]`
- Un file per la registrazione di eventuali errori non fatali rilevati. Specificare un nome di file, o lasciare vuoto per disabilitare.

Consiglio utile: è possibile allegare informazioni su data/ora ai nomi dei file di log usando i segnaposto del formato ora. I segnaposto del formato ora disponibili sono mostrati in <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### «outbound_request_log» `[string]`
- Un file per la registrazione dei risultati di eventuali richieste in uscita. Specificare un nome di file, o lasciare vuoto per disabilitare.

Consiglio utile: è possibile allegare informazioni su data/ora ai nomi dei file di log usando i segnaposto del formato ora. I segnaposto del formato ora disponibili sono mostrati in <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### «truncate» `[string]`
- Troncare i file di log quando raggiungono una determinata dimensione? Il valore è la dimensione massima in B/KB/MB/GB/TB che un file di log può raggiungere prima di essere troncato. Il valore predefinito di 0KB disabilita il troncamento (i file di log possono crescere indefinitamente). Nota: si applica ai singoli file di log! La dimensione dei file di log non viene considerata collettivamente.

##### «log_rotation_limit» `[int]`
- La rotazione dei log limita il numero di file di log che dovrebbero esistere in qualsiasi momento. Quando vengono creati nuovi file di log, se il numero totale di file di log supera il limite specificato, verrà eseguita l'azione specificata. Qui è possibile specificare il limite desiderato. Un valore pari a 0 disabilita la rotazione dei log.

##### «log_rotation_action» `[string]`
- La rotazione dei log limita il numero di file di log che dovrebbero esistere in qualsiasi momento. Quando vengono creati nuovi file di log, se il numero totale di file di log supera il limite specificato, verrà eseguita l'azione specificata. Qui è possibile specificare l'azione desiderata.

```
log_rotation_action
├─Delete ("Elimina i file di log più vecchi, finché il limite non viene più superato.")
└─Archive ("Archivia e poi elimina i file di log più vecchi, finché il limite non viene più superato.")
```

##### «timezone» `[string]`
- Serve a specificare il fuso orario da utilizzare (per esempio, Africa/Cairo, America/New_York, Asia/Tokyo, Australia/Perth, Europe/Berlin, Pacific/Guam). Specificare «SYSTEM» per consentire a PHP di gestirlo automaticamente.

```
timezone
├─SYSTEM ("Utilizza il fuso orario predefinito del sistema.")
├─UTC ("UTC")
└─…Altro
```

##### «time_offset» `[int]`
- Scostamento del fuso orario in minuti.

##### «time_format» `[string]`
- Il formato di notazione di data/ora usato da phpMussel. Ulteriori opzioni possono essere aggiunte su richiesta.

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
└─…Altro
```

__*Segnaposto – Spiegazione – Esempio basato sul 2024-04-30T18:27:49+08:00.*__<br />
`{yyyy}` – L'anno – Per esempio, 2024.<br />
`{yy}` – L'anno abbreviato – Per esempio, 24.<br />
`{Mon}` – Il nome abbreviato del mese (in inglese) – Per esempio, Apr.<br />
`{mm}` – Il mese con gli zeri iniziali – Per esempio, 04.<br />
`{m}` – Il mese – Per esempio, 4.<br />
`{Day}` – Il nome abbreviato del giorno (in inglese) – Per esempio, Tue.<br />
`{dd}` – Il giorno con gli zeri iniziali – Per esempio, 30.<br />
`{d}` – Il giorno – Per esempio, 30.<br />
`{hh}` – L'ora con gli zeri iniziali (utilizza il formato 24 ore) – Per esempio, 18.<br />
`{h}` – L'ora (utilizza il formato 24 ore) – Per esempio, 18.<br />
`{ii}` – I minuti con gli zeri iniziali – Per esempio, 27.<br />
`{i}` – I minuti – Per esempio, 27.<br />
`{ss}` – Il secondo con gli zeri iniziali – Per esempio, 49.<br />
`{s}` – Il secondo – Per esempio, 49.<br />
`{tz}` – Il fuso orario (senza i due punti) – Per esempio, +0800.<br />
`{t:z}` – Il fuso orario (con i due punti) – Per esempio, +08:00.

##### «ipaddr» `[string]`
- Dove trovare l'indirizzo IP delle richieste in arrivo? Utile per servizi come Cloudflare. Predefinito = REMOTE_ADDR. AVVISO: non modificare questa direttiva se non se ne comprendono le conseguenze.

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (Predefinito)")
└─…Altro
```

Vedere anche:
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid forwarded_for configuration directive](https://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### «delete_on_sight» `[bool]`
- Abilitando questa direttiva, lo script tenterà di eliminare immediatamente qualsiasi file caricato e analizzato che corrisponda a qualsiasi criterio di rilevazione, tramite firme o altro. I file determinati come «puliti» non verranno toccati. Nel caso degli archivi, verrà eliminato l'intero archivio, indipendentemente dal fatto che il file non pulito sia solo uno dei vari file contenuti nell'archivio. Per la scansione dei caricamenti di file di solito non è necessario abilitare questa direttiva, perché PHP di solito elimina automaticamente il contenuto della propria cache al termine dell'esecuzione, eliminando dal server tutti i file caricati tramite PHP, a meno che non siano già stati spostati, copiati o eliminati. Questa direttiva è aggiunta qui come misura di sicurezza aggiuntiva per chi ha copie di PHP che non si comportano sempre come previsto. False = Dopo la scansione, lasciare il file in pace [Predefinito]; True = Dopo la scansione, se non pulito, eliminarlo immediatamente.

##### «lang» `[string]`
- Specifica la lingua predefinita per phpMussel.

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
- Localizzare secondo HTTP_ACCEPT_LANGUAGE quando possibile? True = Sì [Predefinito]; False = No.

##### «scan_cache_expiry» `[int]`
- Per quanto tempo phpMussel deve memorizzare nella cache i risultati della scansione? Il valore è il numero di secondi per cui memorizzare nella cache i risultati della scansione. Il valore predefinito è 21600 secondi (6 ore); un valore pari a 0 disabilita la memorizzazione nella cache dei risultati della scansione.

##### «maintenance_mode» `[bool]`
- Abilitare la modalità di manutenzione? True = Sì; False = No [Predefinito]. Disattiva tutto tranne il front-end. A volte utile per l'aggiornamento di CMS, framework, ecc.

##### «statistics» `[bool]`
- Monitorare le statistiche di utilizzo di phpMussel? True = Sì; False = No [Predefinito].

##### «hide_version» `[bool]`
- Nascondere le informazioni sulla versione dai log e dall'output delle pagine? True = Sì; False = No [Predefinito].

##### «disabled_channels» `[string]`
- Questo può essere usato per impedire a phpMussel di usare canali particolari quando invia richieste.

```
disabled_channels
├─GitHub ("GitHub")
├─BitBucket ("BitBucket")
├─VirusTotal_HTTPS ("VirusTotal (HTTPS)")
└─VirusTotal_HTTP ("VirusTotal (HTTP)")
```

##### «request_proxy» `[string]`
- Se si desidera che le richieste in uscita vengano inviate tramite un proxy, specificarlo qui. In caso contrario, lasciare vuoto questo campo.

##### «request_proxyauth» `[string]`
- Se si inviano richieste in uscita tramite un proxy e se tale proxy richiede un nome utente e una password, specificare qui il nome utente e la password (per esempio, `user:pass`). In caso contrario, lasciare vuoto questo campo.

##### «default_timeout» `[int]`
- Timeout predefinito da utilizzare per le richieste esterne? Predefinito = 12 secondi.

#### «signatures» (Categoria)
Configurazione per firme, file di firma, ecc.

##### «active» `[string]`
- Un elenco dei file di firma attivi, separati da virgole. Nota: prima di poterli attivare, è necessario installare i file di firma. Per il corretto funzionamento dei file di test, i file di firma devono essere installati e attivati.

##### «fail_silently» `[bool]`
- phpMussel deve segnalare quando i file di firma mancano o sono danneggiati? Se `fail_silently` è disattivato, i file mancanti e danneggiati verranno segnalati durante la scansione; se `fail_silently` è abilitato, i file mancanti e danneggiati verranno ignorati e la scansione non segnalerà problemi per quei file. In genere questa direttiva dovrebbe essere lasciata così com'è, a meno che non si verifichino arresti anomali o problemi simili. False = Disattivato; True = Attivato [Predefinito].

##### «fail_extensions_silently» `[bool]`
- phpMussel deve segnalare quando mancano estensioni? Se `fail_extensions_silently` è disattivato, le estensioni mancanti verranno segnalate durante la scansione; se `fail_extensions_silently` è abilitato, le estensioni mancanti verranno ignorate e la scansione non segnalerà problemi per quei file. Disattivare questa direttiva potrebbe aumentare la sicurezza, ma potrebbe anche portare a un aumento dei falsi positivi. False = Disattivato; True = Attivato [Predefinito].

##### «detect_adware» `[bool]`
- phpMussel deve analizzare le firme per rilevare adware? False = No; True = Sì [Predefinito].

##### «detect_joke_hoax» `[bool]`
- phpMussel deve analizzare le firme per rilevare malware/virus di scherzo o inganno? False = No; True = Sì [Predefinito].

##### «detect_pua_pup» `[bool]`
- phpMussel deve analizzare le firme per rilevare PUA/PUP? False = No; True = Sì [Predefinito].

##### «detect_packer_packed» `[bool]`
- phpMussel deve analizzare le firme per rilevare packer e dati impacchettati? False = No; True = Sì [Predefinito].

##### «detect_shell» `[bool]`
- phpMussel deve analizzare le firme per rilevare shell script? False = No; True = Sì [Predefinito].

##### «detect_deface» `[bool]`
- phpMussel deve analizzare le firme per rilevare sfiguramenti e sfiguratori? False = No; True = Sì [Predefinito].

##### «detect_encryption» `[bool]`
- phpMussel deve rilevare e bloccare i file crittografati? False = No; True = Sì [Predefinito].

##### «heuristic_threshold» `[int]`
- Alcune firme di phpMussel sono destinate a identificare indicatori sospetti e potenzialmente dannosi nei file, senza identificare direttamente quei file come dannosi. Questo valore di «soglia» (threshold) indica a phpMussel il peso massimo consentito prima di contrassegnare quei file come dannosi. In questo contesto, il peso è il numero totale di indicatori sospetti e potenzialmente dannosi identificati. Per predefinito, questo valore è impostato su 3. Un valore inferiore comporterà in genere un numero maggiore di falsi positivi ma un numero maggiore di file dannosi contrassegnati, mentre un valore superiore comporterà in genere un numero inferiore di falsi positivi ma un numero inferiore di file dannosi contrassegnati. In genere è meglio lasciare questo valore al suo predefinito, a meno che non si verifichino problemi correlati.

#### «files» (Categoria)
I dettagli su come gestire i file durante la scansione.

##### «filesize_limit» `[string]`
- Limite di dimensione del file in KB. 65536 = 64MB [Predefinito]; 0 = Nessun limite (sempre in lista grigia). È accettato qualsiasi valore numerico (positivo). Questo può essere utile quando la configurazione di PHP limita la quantità di memoria che un processo può usare o se la configurazione di PHP limita la dimensione dei caricamenti di file.

##### «filesize_response» `[bool]`
- Cosa fare con i file che superano il limite di dimensione del file (se esiste). False = Lista bianca; True = Lista nera [Predefinito].

##### «filetype_whitelist» `[string]`
- Lista bianca:

__Come funziona.__ Se il sistema consente solo determinati tipi di file per i caricamenti, o se il sistema nega esplicitamente determinati tipi di file, specificare quei tipi di file nelle liste bianca, nera e/o grigia può aumentare la velocità di esecuzione della scansione, consentendo allo script di ignorare alcuni tipi di file. Il formato è CSV (valori separati da virgola).

__Logico ordine del trattamento.__ Se il tipo di file è nella lista bianca, non scansionare e non bloccare il file e non controllarlo rispetto alla lista nera o alla lista grigia. Se il tipo di file è nella lista nera, non scansionare il file ma bloccarlo comunque e non controllarlo rispetto alla lista grigia. Se la lista grigia è vuota oppure se la lista grigia non è vuota e il tipo di file è nella lista grigia, scansionare il file come di normale e stabilire se bloccarlo in base ai risultati della scansione; ma se la lista grigia non è vuota e il tipo di file non è nella lista grigia, trattare il file come se fosse nella lista nera, quindi non scansionarlo ma bloccarlo comunque.

##### «filetype_blacklist» `[string]`
- Lista nera:

__Come funziona.__ Se il sistema consente solo determinati tipi di file per i caricamenti, o se il sistema nega esplicitamente determinati tipi di file, specificare quei tipi di file nelle liste bianca, nera e/o grigia può aumentare la velocità di esecuzione della scansione, consentendo allo script di ignorare alcuni tipi di file. Il formato è CSV (valori separati da virgola).

__Logico ordine del trattamento.__ Se il tipo di file è nella lista bianca, non scansionare e non bloccare il file e non controllarlo rispetto alla lista nera o alla lista grigia. Se il tipo di file è nella lista nera, non scansionare il file ma bloccarlo comunque e non controllarlo rispetto alla lista grigia. Se la lista grigia è vuota oppure se la lista grigia non è vuota e il tipo di file è nella lista grigia, scansionare il file come di normale e stabilire se bloccarlo in base ai risultati della scansione; ma se la lista grigia non è vuota e il tipo di file non è nella lista grigia, trattare il file come se fosse nella lista nera, quindi non scansionarlo ma bloccarlo comunque.

##### «filetype_greylist» `[string]`
- Lista grigia:

__Come funziona.__ Se il sistema consente solo determinati tipi di file per i caricamenti, o se il sistema nega esplicitamente determinati tipi di file, specificare quei tipi di file nelle liste bianca, nera e/o grigia può aumentare la velocità di esecuzione della scansione, consentendo allo script di ignorare alcuni tipi di file. Il formato è CSV (valori separati da virgola).

__Logico ordine del trattamento.__ Se il tipo di file è nella lista bianca, non scansionare e non bloccare il file e non controllarlo rispetto alla lista nera o alla lista grigia. Se il tipo di file è nella lista nera, non scansionare il file ma bloccarlo comunque e non controllarlo rispetto alla lista grigia. Se la lista grigia è vuota oppure se la lista grigia non è vuota e il tipo di file è nella lista grigia, scansionare il file come di normale e stabilire se bloccarlo in base ai risultati della scansione; ma se la lista grigia non è vuota e il tipo di file non è nella lista grigia, trattare il file come se fosse nella lista nera, quindi non scansionarlo ma bloccarlo comunque.

##### «check_archives» `[bool]`
- Tentare di verificare il contenuto degli archivi? False = No; True = Sì [Predefinito]. Supportati: 7Z/7ZIP, AAR, APK, AR/DEB, BZ/BZIP2, CAB, EAR, GZ/GZIP, ISO, JAR, LHA/LZH, LZF, LZMA, PHAR, RAR, TAR, TBZ, TGZ, TXZ, TZST, WAR, XZ, Z, ZIP, ZSTD.

##### «filesize_archives» `[bool]`
- Trasferire la lista nera/lista bianca della dimensione dei file al contenuto degli archivi? False = No (tutto in lista grigia); True = Sì [Predefinito].

##### «filetype_archives» `[bool]`
- Trasferire la lista nera/lista bianca dei tipi di file al contenuto degli archivi? False = No (tutto in lista grigia) [Predefinito]; True = Sì.

##### «max_recursion» `[int]`
- Limite massimo di profondità di ricorsione per gli archivi. Predefinito = 3.

##### «block_encrypted_archives» `[bool]`
- Rilevare e bloccare archivi crittografati e altri contenitori crittografati (come documenti PDF e documenti Microsoft Office protetti da password)? Poiché phpMussel non è in grado di scansionare il contenuto di archivi e contenitori crittografati, è possibile che la crittografia venga usata da un attaccante come mezzo per tentare di aggirare phpMussel, gli scanner antivirus e altre protezioni simili. Bloccarli potrebbe contribuire a ridurre tali rischi. Quando non vengono bloccati, la scansione viene segnalata come solo parziale. False = No; True = Sì [Predefinito].

##### «max_files_in_archives» `[int]`
- Numero massimo di file da scansionare dagli archivi prima di interrompere la scansione. Predefinito = 0 (nessun massimo).

##### «max_decompressed_entry_size» `[string]`
- Dimensione massima che un singolo elemento di contenuto può raggiungere una volta decompresso o decodificato nel momento in cui phpMussel esegue la scansione di file compressi (come GZ, BZ, XZ, Zstandard, LZMA, Z e LZF), dei file contenuti negli archivi (come ZIP, RAR, 7Z, CAB, ISO, LHA, PHAR e AR) e del contenuto di documenti PDF e di file composti OLE (come i documenti delle versioni precedenti di Microsoft Office). Gli archivi TAR non ne risentono, poiché il loro contenuto non è compresso. Il contenuto che supera questa dimensione viene troncato a tale dimensione. Predefinito = 32MB. Un valore pari o inferiore a zero ripristina l'impostazione predefinita (non è stata prevista intenzionalmente un'opzione per indicare «nessun limite», poiché ciò esporrebbe phpMussel al rischio di «bombe di decompressione»). L'esecuzione di una scansione richiede una quantità di memoria svariate volte superiore a quella dei dati analizzati, pertanto, analogamente alla direttiva scannable_threshold, questo valore non dovrebbe superare circa un quinto della memoria allocata a PHP (phpMussel riduce automaticamente il limite quando la memoria a disposizione di PHP è scarsa). Questo valore non dovrebbe essere superiore al limite di dimensione totale.

##### «max_decompressed_total_size» `[string]`
- Dimensione massima complessiva che può raggiungere il contenuto estratto da un singolo archivio (come ZIP, RAR, 7Z, CAB, ISO, LHA, PHAR o AR), documento PDF o file composto OLE (come un documento delle versioni precedenti di Microsoft Office) una volta decompresso o decodificato nel momento in cui phpMussel ne analizza il contenuto. Una volta raggiunta questa dimensione, non viene estratto alcun ulteriore contenuto. Predefinito = 128MB. Un valore pari o inferiore a zero ripristina l'impostazione predefinita. Questa direttiva serve a impedire che un file di piccole dimensioni occupi una quantità eccessiva di memoria una volta decodificato. Analogamente al limite di dimensione delle voci, questo valore viene ridotto automaticamente quando PHP dispone di poca memoria.

##### «chameleon_from_php» `[bool]`
- Cercare intestazioni di PHP in file che non sono né file PHP né archivi riconosciuti. False = Disattivato; True = Attivato.

##### «can_contain_php_file_extensions» `[string]`
- Un elenco di estensioni di file autorizzate a contenere codice PHP, separato da virgole. Se il rilevamento degli attacchi camaleonte di PHP è abilitato, i file che contengono codice PHP e che hanno estensioni non presenti in questo elenco verranno rilevati come attacchi camaleonte di PHP.

##### «chameleon_from_exe» `[bool]`
- Cercare intestazioni di eseguibili in file che non sono né eseguibili né archivi riconosciuti e in eseguibili con intestazioni errate. False = Disattivato; True = Attivato.

##### «chameleon_to_archive» `[bool]`
- Rilevare intestazioni errate in archivi e file compressi. Supportati: 7Z/7ZIP, AAR, APK, AR/DEB, BZ/BZIP2, CAB, EAR, GZ/GZIP, JAR, LHA/LZH, LZ4, LZIP, RAR, TBZ, TGZ, TXZ, TZST, WAR, XZ, ZIP, ZSTD. False = Disattivato; True = Attivato.

##### «chameleon_to_doc» `[bool]`
- Cercare documenti Office con intestazioni errate. Supportati: DOC, DOCM, DOCX, DOT, DOTM, DOTX, ODF, ODG, ODP, ODS, ODT, OTG, OTP, OTS, OTT, POT, POTM, POTX, PPA, PPAM, PPS, PPSM, PPSX, PPT, PPTM, PPTX, SLDM, SLDX, WIZ, XLA, XLAM, XLM, XLS, XLSB, XLSM, XLSX, XLT, XLTM, XLTX, XLW. False = Disattivato; True = Attivato.

##### «chameleon_to_img» `[bool]`
- Cercare immagini con intestazioni errate. Supportati: BMP, DIB, PNG, GIF, JPEG, JPG, XCF, PSD, PDD, WEBP. False = Disattivato; True = Attivato.

##### «chameleon_to_pdf» `[bool]`
- Cercare file PDF con intestazioni errate. False = Disattivato; True = Attivato.

##### «archive_file_extensions» `[string]`
- Estensioni di file di archivio riconosciute (il formato è CSV; aggiungere o rimuovere voci solo quando si verificano problemi; rimuovere voci senza necessità può causare falsi positivi per i file di archivio, mentre aggiungere voci senza necessità mette essenzialmente nella lista bianca ciò che si aggiunge dal rilevamento di attacchi specifici; modificare con cautela; notare anche che questo non ha alcun effetto su quali archivi possono essere analizzati a livello di contenuto e quali no). Per predefinito, l'elenco contiene i formati più comunemente usati nella maggior parte dei sistemi e dei CMS, ma non è inteso come completo.

##### «block_control_characters» `[bool]`
- Bloccare tutti i file contenenti caratteri di controllo (ad eccezione delle nuove righe)? Se si carica __*SOLO*__ testo normale, è possibile attivare questa opzione per fornire una protezione aggiuntiva al sistema. Tuttavia, se si carica qualcosa di diverso da testo normale, attivare questa opzione può causare falsi positivi. False = Non bloccare [Predefinito]; True = Bloccare.

##### «corrupted_exe» `[bool]`
- File corrotti ed errori di analisi sintattica. False = Ignorarli; True = Bloccarli [Predefinito]. Rilevare e bloccare i file PE (Portable Executable) potenzialmente corrotti? Spesso (ma non sempre), quando alcuni aspetti di un file PE sono corrotti o non possono essere analizzati correttamente, questo può indicare un'infezione virale. I processi usati dalla maggior parte dei programmi antivirus per rilevare i virus nei file PE richiedono di analizzare quei file in determinati modi; il programmatore di un virus può essere consapevole di ciò e può cercare specificamente di impedirlo, per consentire al proprio virus di rimanere inosservato.

##### «decode_threshold» `[string]`
- Soglia per la lunghezza dei dati grezzi entro cui rilevare i comandi di decodifica (nel caso di problemi evidenti di prestazioni durante la scansione). Predefinito = 512KB. Un valore pari a zero o nullo disabilita la soglia (rimuovendo tale limitazione basata sulla dimensione del file).

##### «scannable_threshold» `[string]`
- Soglia per la lunghezza dei dati grezzi che phpMussel è autorizzato a leggere e scansionare (nel caso di problemi evidenti di prestazioni durante la scansione). Predefinito = 32MB. Un valore pari a zero o nullo disabilita la soglia. In generale, questo valore non dovrebbe essere inferiore alla dimensione media dei caricamenti di file che si desidera e si prevede di ricevere sul server o sul sito web, non dovrebbe essere superiore alla direttiva filesize_limit e non dovrebbe essere superiore a circa un quinto della memoria totale consentita a PHP tramite il file di configurazione «php.ini». Questa direttiva esiste per cercare di evitare che phpMussel usi troppa memoria (il che le impedirebbe di completare correttamente la scansione di file oltre una certa dimensione).

##### «allow_leading_trailing_dots» `[bool]`
- Consentire punti iniziali e finali nei nomi dei file? A volte questo può essere usato per nascondere file o per ingannare alcuni sistemi e consentire l'attraversamento di directory. False = Non consentire [Predefinito]; True = Consentire.

##### «block_macros» `[bool]`
- Tentare di bloccare qualsiasi file contenente macro? Alcuni tipi di documenti e fogli di calcolo possono contenere macro eseguibili, fornendo così un potenziale vettore pericoloso di malware. False = Non bloccare [Predefinito]; True = Bloccare.

##### «only_allow_images» `[bool]`
- Se impostato su true, qualsiasi file rilevato dallo scanner che non sia un'immagine verrà contrassegnato immediatamente, senza essere scansionato. Ciò può aiutare a ridurre il tempo necessario per completare una scansione in alcuni casi. Impostato su false per predefinito.

##### «entropy_limit» `[float]`
- Il limite di entropia per le firme che usano dati normalizzati (il valore predefinito è 7.7). In questo contesto, l'entropia è definita come l'entropia di Shannon del contenuto del file sottoposto a scansione. Quando vengono superati sia il limite di entropia sia il limite di dimensione del file di entropia, per ridurre il rischio di falsi positivi, alcune firme che usano dati normalizzati verranno ignorate.

##### «entropy_filesize_limit» `[string]`
- Il limite di dimensione del file di entropia per le firme che usano dati normalizzati (il valore predefinito è 256KB). Quando vengono superati sia il limite di entropia sia il limite di dimensione del file di entropia, per ridurre il rischio di falsi positivi, alcune firme che usano dati normalizzati verranno ignorate.

#### «quarantine» (Categoria)
Configurazione per la quarantena.

##### «quarantine_key» `[string]`
- phpMussel è in grado di mettere in quarantena i caricamenti di file bloccati, se si desidera questa funzione. Gli utenti occasionali di phpMussel che desiderano semplicemente proteggere i propri siti web o ambienti di hosting, senza interesse ad analizzare in profondità i caricamenti di file sospetti contrassegnati, dovrebbero lasciare questa funzionalità disattivata, ma ogni utente interessato a un'analisi più approfondita dei caricamenti di file sospetti contrassegnati per la ricerca di malware o scopi simili dovrebbe attivare questa funzionalità. La messa in quarantena dei caricamenti di file sospetti contrassegnati può a volte aiutare anche il debug dei falsi positivi, se questo è un problema che si verifica di frequente. Per disattivare la funzionalità di quarantena, lasciare vuota la direttiva `quarantine_key` o cancellare il contenuto di tale direttiva, se non è già vuoto. Per abilitare la funzionalità di quarantena, inserire un valore nella direttiva. La `quarantine_key` è un importante elemento di sicurezza della funzionalità di quarantena, necessario per impedire che la funzionalità di quarantena venga sfruttata da potenziali attaccanti e per impedire qualsiasi potenziale esecuzione dei dati memorizzati nella quarantena. La `quarantine_key` deve essere trattata come le password: più lunga è, meglio è, e va custodita con cura. Per il miglior effetto, usarla insieme a `delete_on_sight`.

##### «quarantine_max_filesize» `[string]`
- La dimensione massima consentita per i file da mettere in quarantena. I file di dimensioni superiori a questo valore NON verranno messi in quarantena. Questa direttiva è importante per rendere più difficile per eventuali attaccanti inondare la quarantena con dati indesiderati, causando potenzialmente un consumo eccessivo di dati sul servizio di hosting. Predefinito = 2MB.

##### «quarantine_max_usage» `[string]`
- Il consumo massimo di memoria consentito per la quarantena. Se la memoria totale usata dalla quarantena raggiunge questo valore, i file in quarantena più vecchi verranno eliminati finché la memoria totale usata non scende più a questo valore. Questa direttiva è importante per rendere più difficile per eventuali attaccanti inondare la quarantena con dati indesiderati, causando potenzialmente un consumo eccessivo di dati sul servizio di hosting. Predefinito = 64MB.

##### «quarantine_max_files» `[int]`
- Il numero massimo di file che possono esistere nella quarantena. Quando vengono aggiunti nuovi file alla quarantena, se questo numero viene superato, i file più vecchi verranno eliminati finché il numero residuo non supera più questo valore. Predefinito = 100.

#### «virustotal» (Categoria)
Configurazione per l'integrazione di VirusTotal.

##### «vt_public_api_key» `[string]`
- Facoltativamente, phpMussel è in grado di scansionare file usando l'API di VirusTotal come modo per fornire un livello di protezione notevolmente migliorato contro virus, trojan, malware e altre minacce. Per predefinito, la scansione di file con l'API di VirusTotal è disattivata. Per abilitarla, è necessaria una chiave API di VirusTotal. Dato il vantaggio significativo che questo potrebbe offrire, se ne consiglia vivamente l'attivazione. Tuttavia, si ricorda che per usare l'API di VirusTotal è __*NECESSARIO*__ accettare i Termini di servizio (Terms of Service) e __*È NECESSARIO*__ rispettare tutte le linee guida descritte nella documentazione di VirusTotal! NON È CONSENTITO usare questa funzionalità di integrazione A MENO CHE: si siano letti e accettati i Termini di servizio di VirusTotal e della sua API; si siano letti e compresi, come minimo, il preambolo della documentazione dell'API pubblica di VirusTotal (tutto dopo «VirusTotal Public API v2.0» ma prima di «Contents»).

Vedere anche:
- [Terms of Service](https://www.virustotal.com/en/about/terms-of-service/)
- [Getting started](https://developers.virustotal.com/reference)

##### «vt_suspicion_level» `[int]`
- Per predefinito, phpMussel limita i file che scansiona usando l'API di VirusTotal a quelli che considera «sospetti». Facoltativamente, è possibile modificare questa restrizione cambiando il valore della direttiva `vt_suspicion_level`.

```
vt_suspicion_level
├─0 ("Analizza solo i file con peso euristico."): I file verranno scansionati solo se hanno un peso euristico. Il peso
│ euristico può derivare da firme destinate a rilevare impronte digitali
│ comuni associate a potenziali infezioni che non garantiscono necessariamente
│ l'infezione. La richiesta, in questi casi, può servire a fornire una
│ seconda opinione per risultati che giustificano il sospetto ma non
│ forniscono alcuna certezza.
├─1 ("Scansiona file con peso euristico, file eseguibili e file potenzialmente contenenti dati eseguibili."): Esempi di file eseguibili e di file potenzialmente contenenti dati
│ eseguibili includono file Windows PE, file Linux ELF, file Mach-O, file
│ DOCX, file ZIP, ecc.
└─2 (Scansiona tutti i file.)
```

##### «vt_weighting» `[int]`
- phpMussel deve applicare i risultati della scansione con l'API di VirusTotal come rilevamenti o come ponderazione dei rilevamenti? Questa direttiva esiste perché, sebbene scansionare un file con più motori (come fa VirusTotal) dovrebbe comportare un tasso di rilevamento maggiore (e quindi un numero maggiore di file dannosi rilevati), può anche comportare un numero maggiore di falsi positivi; quindi, in alcune circostanze, può essere meglio usare i risultati della scansione come punteggio di confidenza anziché come conclusione definitiva. Se viene usato un valore pari a 0, i risultati della scansione con l'API di VirusTotal verranno applicati come rilevamenti e quindi, se un motore usato da VirusTotal contrassegna il file sottoposto a scansione come dannoso, phpMussel considererà il file come dannoso. Se viene usato qualsiasi altro valore, i risultati della scansione con l'API di VirusTotal verranno applicati come ponderazione dei rilevamenti e quindi il numero di motori usati da VirusTotal che contrassegnano il file sottoposto a scansione come dannoso servirà come punteggio di confidenza (o ponderazione dei rilevamenti) per stabilire se il file sottoposto a scansione debba essere considerato dannoso da phpMussel (il valore usato rappresenterà il punteggio di confidenza o peso minimo richiesto per essere considerato dannoso). Per predefinito viene usato un valore pari a 0.

##### «vt_quota_rate» `[int]`
- Secondo la documentazione dell'API di VirusTotal, è limitata a un massimo di 4 richieste di qualsiasi tipo in qualsiasi intervallo di 1 minuto. Se si esegue un honeyclient, un honeypot o qualsiasi altra automazione che fornisce risorse a VirusTotal e non solo recupera report, si ha diritto a una quota di richieste più alta. Per predefinito, phpMussel rispetta rigorosamente questi limiti, ma poiché tali quote possono essere aumentate, queste due direttive sono fornite come mezzo per indicare a phpMussel quale limite rispettare. A meno che non sia stato richiesto, aumentare questi valori non è raccomandato, ma se si incontrano problemi relativi al raggiungimento della propria quota, diminuire questi valori __*POTREBBE*__ a volte aiutare a gestire questi problemi. Il limite di frequenza è determinato come `vt_quota_rate` richieste di qualsiasi tipo in qualsiasi intervallo di `vt_quota_time` minuti.

##### «vt_quota_time» `[int]`
- (Vedere la descrizione precedente).

#### «urlscanner» (Categoria)
Configurazione per lo scanner URL.

##### «google_api_key» `[string]`
- Abilita le richieste alle API di Google Safe Browsing quando è definita la chiave API necessaria.

Vedere anche:
- [Google API Console](https://console.developers.google.com/)

##### «maximum_api_lookups» `[int]`
- Numero massimo di richieste API consentite per ogni singola iterazione di scansione. Poiché ogni richiesta API aggiuntiva aumenta il tempo totale necessario per completare ogni iterazione di scansione, si potrebbe desiderare di impostare un limite per velocizzare il processo di scansione complessivo. Se impostato su 0, non verrà applicato alcun numero massimo. Impostato su 10 per predefinito.

##### «maximum_api_lookups_response» `[bool]`
- Cosa fare se viene superato il numero massimo di richieste API consentite? False = Non fare nulla (continuare l'elaborazione) [Predefinito]; True = Contrassegnare/bloccare il file.

##### «cache_time» `[int]`
- Per quanto tempo (in secondi) dovrebbero essere memorizzati nella cache i risultati delle richieste API? Il valore predefinito è 3600 secondi (1 ora).

#### «legal» (Categoria)
Configurazione per i requisiti legali.

##### «pseudonymise_ip_addresses» `[bool]`
- Pseudonimizzare gli indirizzi IP durante la scrittura dei file di log? True = Sì [Predefinito]; False = No.

##### «privacy_policy» `[string]`
- L'indirizzo di una politica sulla privacy pertinente da visualizzare nel piè di pagina delle pagine generate. Specificare un URL o lasciare vuoto per disabilitare.

#### «supplementary_cache_options» (Categoria)
Opzioni aggiuntive di memorizzazione nella cache. Nota: la modifica di questi valori potrebbe causare la disconnessione.

##### «prefix» `[string]`
- Il valore specificato qui verrà anteposto a tutte le chiavi di ingresso della cache. Predefinito = «phpMussel_». Quando esistono più installazioni sullo stesso server, questo può essere utile per mantenere separate le loro cache.

##### «enable_apcu» `[bool]`
- Specifica se tentare di usare APCu per la memorizzazione nella cache. Predefinito = True.

##### «enable_memcached» `[bool]`
- Specifica se tentare di usare Memcached per la memorizzazione nella cache. Predefinito = False.

##### «enable_redis» `[bool]`
- Specifica se tentare di usare Redis per la memorizzazione nella cache. Predefinito = False.

##### «enable_pdo» `[bool]`
- Specifica se tentare di usare PDO per la memorizzazione nella cache. Predefinito = False.

##### «memcached_host» `[string]`
- Il valore dell'host Memcached. Predefinito = localhost.

##### «memcached_port» `[int]`
- Il valore della porta Memcached. Predefinito = «11211».

##### «redis_host» `[string]`
- Il valore dell'host Redis. Predefinito = localhost.

##### «redis_port» `[int]`
- Il valore della porta Redis. Predefinito = «6379».

##### «redis_timeout» `[float]`
- Il valore del timeout per Redis. Predefinito = «2.5».

##### «redis_database_number» `[int]`
- Il numero del database Redis. Predefinito = 0. Nota: non è possibile usare valori diversi da 0 con Redis Cluster.

##### «pdo_dsn» `[string]`
- Il valore del DSN per PDO. Predefinito = «mysql:dbname=phpmussel;host=localhost;port=3306».

__FAQ.__ *<a href="https://github.com/phpMussel/Docs/blob/master/readme.it.md#user-content-HOW_TO_USE_PDO" hreflang="it-IT">Che cos'è un «DSN PDO»? Come si può usare PDO con phpMussel?</a>*

##### «pdo_username» `[string]`
- Il nome utente per PDO.

##### «pdo_password» `[string]`
- La password per PDO.

#### «frontend» (Categoria)
Configurazione per il front-end.

##### «frontend_log» `[string]`
- File per la registrazione dei tentativi di accesso al front-end. Specificare un nome di file, o lasciare vuoto per disabilitare.

Consiglio utile: è possibile allegare informazioni su data/ora ai nomi dei file di log usando i segnaposto del formato ora. I segnaposto del formato ora disponibili sono mostrati in <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### «max_login_attempts» `[int]`
- Numero massimo di tentativi di accesso al front-end. Predefinito = 5.

##### «numbers» `[string]`
- Come si preferisce che i numeri vengano visualizzati? Selezionare l'esempio che sembra più corretto.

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
- Definisce quale algoritmo utilizzare per tutte le password e le sessioni future.

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### «theme» `[string]`
- Il tema da utilizzare per il front-end.

```
theme
├─default ("Predefinito")
├─bluemetal ("Blue Metal")
├─fullmoon ("Full Moon")
├─moss ("Moss")
├─primer ("Primer")
├─primerdark ("Primer Dark")
├─rbi ("Red-Blue Inverted")
├─slate ("Slate")
└─…Altro
```

##### «theme_mode» `[string]`
- La modalità del tema da utilizzare per il front-end.

```
theme_mode
├─normal ("Normale")
└─inverted ("Invertito")
```

##### «magnification» `[float]`
- Ingrandimento del carattere. Predefinito = 1.

##### «custom_header» `[string]`
- Inserito come HTML all'inizio di tutte le pagine del front-end. Questo può essere utile se si desidera includere il logo di un sito web, un'intestazione personalizzata, script, o simili in tutte queste pagine.

##### «custom_footer» `[string]`
- Inserito come HTML alla fine di tutte le pagine del front-end. Questo può essere utile se si desidera includere un avviso legale, un link di contatto, informazioni commerciali, o simili in tutte queste pagine.

#### «web» (Categoria)
Configurazione per il gestore dei caricamenti.

##### «uploads_log» `[string]`
- Dove registrare tutti i caricamenti bloccati. Specificare un nome di file, o lasciare vuoto per disabilitare.

Consiglio utile: è possibile allegare informazioni su data/ora ai nomi dei file di log usando i segnaposto del formato ora. I segnaposto del formato ora disponibili sono mostrati in <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### «forbid_on_block» `[bool]`
- phpMussel deve inviare un'intestazione 403 con il messaggio di caricamento bloccato, o usare il solito 200 OK? False = No (200); True = Sì (403) [Predefinito].

##### «unsupported_media_type_header» `[bool]`
- phpMussel deve inviare un'intestazione 415 quando i caricamenti vengono bloccati a causa di un tipo di file nella lista nera? Se true, questa impostazione sostituisce `forbid_on_block`. False = No [Predefinito]; True = Sì.

##### «max_uploads» `[int]`
- Numero massimo di file che phpMussel può scansionare durante la scansione dei caricamenti prima di interrompere la scansione e informare l'utente che sta caricando troppi file in una volta. Fornisce protezione contro un attacco teorico in cui un attaccante tenta di eseguire un DDoS sul sistema o sul CMS sovraccaricando phpMussel fino a bloccare il processo PHP. Raccomandato: 10. Si può desiderare di aumentare o ridurre questo numero in base alla velocità dell'hardware. Nota: questo numero non tiene conto del contenuto degli archivi e non lo include.

##### «ignore_upload_errors» `[bool]`
- Questa direttiva dovrebbe generalmente essere disattivata, a meno che non sia necessaria per il corretto funzionamento di phpMussel sul proprio sistema. Normalmente, quando è disattivata, se phpMussel rileva la presenza di elementi nella matrice `$_FILES` array(), tenta di avviare una scansione dei file rappresentati da tali elementi; se tali elementi sono vuoti, phpMussel restituisce un messaggio di errore. Questo è il comportamento corretto per phpMussel. Tuttavia, per alcuni CMS, elementi vuoti in `$_FILES` possono verificarsi a causa del normale comportamento di quei CMS, oppure possono essere segnalati errori quando non ce ne sono; in tal caso, il normale comportamento di phpMussel interferirebbe con il normale comportamento di quei CMS. Se si verifica una situazione simile, abilitare questa opzione indicherà a phpMussel di non tentare di avviare scansioni per tali elementi vuoti, di ignorarli quando vengono trovati e di non restituire messaggi di errore correlati, consentendo così la prosecuzione della richiesta della pagina. False = OFF; True = ON.

##### «theme» `[string]`
- Il tema da utilizzare per gli eventi di blocco.

```
theme
├─default ("Predefinito")
├─bluemetal ("Blue Metal")
├─fullmoon ("Full Moon")
├─moss ("Moss")
├─primer ("Primer")
├─primerdark ("Primer Dark")
├─rbi ("Red-Blue Inverted")
├─slate ("Slate")
└─…Altro
```

##### «theme_mode» `[string]`
- La modalità del tema da utilizzare per gli eventi di blocco.

```
theme_mode
├─normal ("Normale")
└─inverted ("Invertito")
```

##### «magnification» `[float]`
- Ingrandimento del carattere. Predefinito = 1.

##### «custom_header» `[string]`
- Inserito come HTML all'inizio di tutte le pagine di «caricamento negato». Questo può essere utile se si desidera includere il logo di un sito web, un'intestazione personalizzata, script, o simili in tutte queste pagine.

##### «custom_footer» `[string]`
- Inserito come HTML alla fine di tutte le pagine di «caricamento negato». Questo può essere utile se si desidera includere un avviso legale, un link di contatto, informazioni commerciali, o simili in tutte queste pagine.

#### «phpmailer» (Categoria)
Configurazione per PHPMailer (usato per l'autenticazione a due fattori e per le notifiche e-mail).

##### «event_log» `[string]`
- Un file per registrare tutti gli eventi relativi a PHPMailer. Specificare un nome di file, o lasciare vuoto per disabilitare.

Consiglio utile: è possibile allegare informazioni su data/ora ai nomi dei file di log usando i segnaposto del formato ora. I segnaposto del formato ora disponibili sono mostrati in <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### «enable_two_factor» `[bool]`
- Questa direttiva determina se usare 2FA per gli account del front-end.

##### «enable_notifications» `[string]`
- Se si desidera ricevere una notifica e-mail quando un caricamento viene bloccato, specificare qui l'indirizzo e-mail del destinatario.

##### «skip_auth_process» `[bool]`
- Impostando questa direttiva su `true`, PHPMailer salta il processo di autenticazione che normalmente avviene quando si invia un'e-mail tramite SMTP. Questo dovrebbe essere evitato, perché saltare questo processo può esporre le e-mail in uscita ad attacchi MITM, ma può essere necessario nei casi in cui questo processo impedisce a PHPMailer di connettersi a un server SMTP.

##### «host» `[string]`
- L'host SMTP da usare per le e-mail in uscita.

##### «port» `[int]`
- Il numero di porta da usare per le e-mail in uscita. Predefinito = 587.

##### «smtp_secure» `[string]`
- Il protocollo da usare per l'invio di e-mail tramite SMTP (TLS o SSL).

```
smtp_secure
├─default ("-")
├─tls ("TLS")
└─ssl ("SSL")
```

##### «smtp_auth» `[bool]`
- Questa direttiva determina se autenticare le sessioni SMTP (di solito va lasciata così com'è).

##### «username» `[string]`
- Il nome utente da usare per l'invio di e-mail tramite SMTP.

##### «password» `[string]`
- La password da usare per l'invio di e-mail tramite SMTP.

##### «set_from_address» `[string]`
- L'indirizzo del mittente da indicare quando si invia un'e-mail tramite SMTP.

##### «set_from_name» `[string]`
- Il nome del mittente da indicare quando si invia un'e-mail tramite SMTP.

##### «add_reply_to_address» `[string]`
- L'indirizzo di risposta da indicare quando si invia un'e-mail tramite SMTP.

##### «add_reply_to_name» `[string]`
- Il nome di risposta da indicare quando si invia un'e-mail tramite SMTP.

---


### 6. <a name="SECTION6"></a>FORMATO DELLE FIRME

I primi 9 byte `[x0-x8]` di un file di firma di phpMussel sono `phpMussel` e fungono da «numero magico» (magic number) per identificarli come file di firma (questo contribuisce a evitare che phpMussel utilizzi accidentalmente file che non sono file di firma). Il byte successivo `[x9]` identifica il tipo di file di firma, che phpMussel deve conoscere per poter interpretare correttamente il file. Sono riconosciuti i seguenti tipi di file di firma:

Tipo | Byte | Descrizione
---|---|---
`General_Command_Detections` | `0?` | Per i file di firma CSV (valori separati da virgole). I valori (firme) sono stringhe codificate in esadecimale da cercare all'interno dei file. Le firme qui non hanno nomi o altri dettagli (solo la stringa da rilevare).
`Filename` | `1?` | Per le firme basate sul nome di file.
`Hash` | `2?` | Per le firme basate su hash.
`Standard` | `3?` | Per i file di firma che lavorano direttamente con il contenuto dei file.
`Standard_RegEx` | `4?` | Per i file di firma che lavorano direttamente con il contenuto dei file. Le firme possono contenere espressioni regolari.
`Normalised` | `5?` | Per i file di firma che lavorano con contenuto di file normalizzato in ANSI.
`Normalised_RegEx` | `6?` | Per i file di firma che lavorano con contenuto di file normalizzato in ANSI. Le firme possono contenere espressioni regolari.
`HTML` | `7?` | Per i file di firma che lavorano con contenuto di file normalizzato in HTML.
`HTML_RegEx` | `8?` | Per i file di firma che lavorano con contenuto di file normalizzato in HTML. Le firme possono contenere espressioni regolari.
`PE_Extended` | `9?` | Per i file di firma che lavorano con metadati PE (diversi dai metadati delle sezioni PE).
`PE_Sectional` | `A?` | Per i file di firma che lavorano con i metadati delle sezioni PE.
`Complex_Extended` | `B?` | Per i file di firma che lavorano con varie regole basate su metadati estesi generati da phpMussel.
`URL_Scanner` | `C?` | Per i file di firma che lavorano con gli URL.

Il byte successivo `[x10]` è un carattere di nuova riga `[0A]` e conclude l'intestazione del file di firma di phpMussel.

Ogni riga non vuota successiva è una firma o una regola. Ogni firma o regola occupa una riga. I formati di firma supportati sono descritti di seguito.

#### *FIRME DEI NOMI DI FILE*
Tutte le firme dei nomi di file seguono il formato:

`NOME:FNRX`

dove NOME è il nome da citare per quella firma e FNRX è il modello di espressione regolare con cui confrontare i nomi di file (non codificato).

#### *FIRME HASH*
Tutte le firme hash seguono il formato:

`HASH:DIMENSIONE:NOME`

dove HASH è l'hash (di solito MD5, SHA1 o SHA256) dell'intero file, DIMENSIONE è la dimensione totale di tale file e NOME è il nome da citare per quella firma.

#### *FIRME DI SEZIONE PE*
Tutte le firme di sezione PE seguono il formato:

`DIMENSIONE:HASH:NOME`

dove HASH è l'hash MD5 di una sezione di un file PE, DIMENSIONE è la dimensione totale di tale sezione e NOME è il nome da citare per quella firma.

#### *FIRME PE ESTESE*
Tutte le firme PE estese seguono il formato:

`$VAR:HASH:DIMENSIONE:NOME`

dove $VAR è il nome della variabile PE con cui confrontare, HASH è l'hash MD5 di tale variabile, DIMENSIONE è la dimensione totale di tale variabile e NOME è il nome da citare per quella firma.

#### *FIRME ESTESE COMPLESSE*
Le firme estese complesse sono piuttosto diverse dagli altri tipi di firma possibili con phpMussel, poiché ciò con cui corrispondono è specificato dalle firme stesse e possono corrispondere in base a più criteri. I criteri di corrispondenza sono delimitati da «;», e il tipo e i dati di corrispondenza di ogni criterio sono delimitati da «:», quindi il formato di queste firme tende ad assomigliare a:

`$variabile1:DATI;$variabile2:DATI;NomeFirma`

I «tipi di corrispondenza» disponibili dipendono dalle variabili esposte allo scanner nel punto in cui queste firme vengono elaborate.

#### *TUTTE LE ALTRE*
Tutte le altre firme seguono il formato:

`NOME:HEX:FROM:TO`

dove `NOME` è il nome da citare per quella firma e `HEX` è un segmento del file codificato in esadecimale che la firma intende rilevare. `FROM` e `TO` sono parametri facoltativi che indicano da e fino a quali posizioni nei dati di origine eseguire il controllo. Se omessi (o se `*`), non si applica alcuna restrizione e la firma viene confrontata con tutti i dati di origine. Per le firme che non contengono espressioni regolari, `HEX` può essere facoltativamente suddiviso in più parti utilizzando `>` come separatore; in tal caso ogni parte deve essere trovata, una dopo l'altra e nello stesso ordine.

Gli offset sono contati in byte dei dati con cui lavora il file di firma (secondo i tipi elencati sopra: contenuto del file, contenuto del file normalizzato in ANSI o contenuto del file normalizzato in HTML). Per FROM e TO sono accettati i seguenti valori:

Valore | Valido per | Descrizione
---|---|---
`*` | FROM, TO | Nessuna restrizione.
`N` (un numero intero) | FROM | Salta i primi N byte.
`N` (un numero intero) | TO | Controlla solo N byte, partendo da dove FROM mette l'inizio (quindi TO è un numero di byte da controllare dopo FROM, non una posizione contata dall'inizio dei dati).
`A` | FROM | La firma deve corrispondere all'inizio esatto dei dati.
`Z` | TO | La firma deve corrispondere alla fine esatta dei dati (`A` e `Z` possono essere combinati).
`SEn` | FROM | Controlla solo la sezione numero n (contando da 0) del file, ignorando TO.
`Sn` | FROM | Inizia dall'inizio della sezione numero n (contando da 0).
`Sn+N` | FROM | Inizia N byte dopo l'inizio della sezione numero n.
`SL` | FROM | Inizia dall'inizio dell'ultima sezione.
`SL+N` | FROM | Inizia N byte dopo l'inizio dell'ultima sezione.

Note:

- Le sezioni esistono solo per i file Portable Executable (PE). Quando il file non ha la sezione a cui si riferisce la firma, la firma viene controllata rispetto a tutti i dati.
- Quando un valore `+N` è seguito da qualcosa di diverso da un numero (ad esempio, `SL+0,4000`, dove altri scanner userebbero il secondo numero come «spostamento massimo»), viene usato solo il primo numero e il resto viene ignorato (la firma viene controllata da quella posizione di partenza in poi, senza spostamento massimo).
- I valori di sezione si riferiscono al file così com'è su disco, quindi sono significativi principalmente nei file di firma che lavorano direttamente con il contenuto del file.
- Qualsiasi altra cosa che non può essere letta come numero viene trattata come zero.
- Per le firme che contengono espressioni regolari, `A` e `Z` vengono applicati come ancore di inizio dei dati (`\A`) e fine dei dati (`$`).

#### *REGEX (ESPRESSIONI REGOLARI)*
Qualsiasi forma di regex compresa ed elaborata correttamente da PHP dovrebbe essere compresa ed elaborata correttamente anche da phpMussel e dalle sue firme. Tuttavia, si consiglia di prestare molta attenzione quando si scrivono nuove firme basate su regex, perché, se non si è del tutto sicuri di ciò che si sta facendo, i risultati potrebbero essere imprevisti. Se non si è sicuri del contesto in cui le espressioni regolari vengono interpretate, fare riferimento al codice sorgente di phpMussel. È inoltre importante ricordare che tutti i modelli (a eccezione dei modelli per i nomi di file, i metadati degli archivi e MD5) devono essere codificati in esadecimale (esclusa la sintassi del modello, naturalmente)!

Poiché i modelli sono codificati in esadecimale, le lunghe sequenze di «qualsiasi byte» vengono scritte come coppie di caratteri qualsiasi, ad esempio `(?:..){11060,}` per «almeno 11060 byte». PCRE (il motore di espressioni regolari utilizzato da PHP) compila ogni ripetizione di un gruppo separatamente e limita la dimensione compilata di un modello, quindi un modello che ripete un gruppo migliaia di volte può non riuscire a compilarsi («regular expression is too large»). Una firma che non può essere compilata non potrà mai corrispondere a nulla, e ciò avviene senza alcun avviso.

Per evitarlo, phpMussel riscrive automaticamente tali ripetizioni quando carica le firme delle espressioni regolari per il contenuto dei file, i dati normalizzati e i dati normalizzati in HTML. Le ripetizioni scritte esattamente come `(?:..){N}`, `(?:..){N,}` o `(?:..){N,M}` vengono riscritte in forme equivalenti che si compilano in una dimensione molto inferiore (ad esempio, `(?:..){11060,}` diventa `.{22120}(?:..)*`, e `(?:..){400,500}` diventa `.{800}(?:..){0,100}`) ogni volta che N è 256 o più. Si applicano alcuni limiti:

- Vengono riscritte solo le ripetizioni di esattamente `(?:..)`, e solo quando 2N non supera 65535 (altrimenti il modello viene lasciato com'è e potrebbe comunque non compilarsi).
- Viene ridotta solo la parte obbligatoria di una ripetizione (N). La parte facoltativa di un intervallo (M meno N) non viene ridotta, quindi un intervallo che consente diverse migliaia di byte facoltativi può comunque non compilarsi.
- Le firme dei nomi di file e qualsiasi altra espressione regolare non vengono riscritte.
- Quando si scrivono nuove firme, utilizzare `.{2N}` (anziché `(?:..){N}`) per corrispondere a una sequenza di N byte, e `(?:..)*` per una sequenza di qualsiasi lunghezza.
- Questo comportamento è stato testato solo su PHP 7.3 e versioni successive (PHP 7.2 utilizza una versione precedente di PCRE).

---


### 7. <a name="SECTION7"></a>PROBLEMI DI COMPATIBILITÀ NOTI

#### COMPATIBILITÀ CON SOFTWARE ANTIVIRUS

In passato si sono verificati problemi di compatibilità tra phpMussel e alcuni produttori di antivirus. Quando possibile, verifico l'ultima versione disponibile del codice di phpMussel con VirusTotal e segnalo qui eventuali problemi.

Quando ho eseguito l'ultimo controllo (2026.12.26), non sono stati segnalati problemi.

Non controllo i file di firma, la documentazione o altri contenuti periferici. I file di firma causano sempre alcuni falsi positivi quando vengono rilevati da altre soluzioni antivirus. Pertanto, si consiglia vivamente, se si prevede di installare phpMussel su una macchina su cui è già presente un'altra soluzione antivirus, di inserire i file di firma di phpMussel nella lista bianca.

*Vedere anche: [Tabelle di compatibilità](https://maikuolan.github.io/Compatibility-Charts/).*

---


### 8. <a name="SECTION8"></a>DOMANDE FREQUENTI (FAQ)

- [Con quale frequenza vengono aggiornate le firme?](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [Ho incontrato un problema durante l'utilizzo di phpMussel e non so cosa fare! Serve aiuto!](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [Voglio utilizzare phpMussel v3 con una versione di PHP precedente alla 7.2.0. È possibile avere aiuto?](#user-content-MINIMUM_PHP_VERSION_V3)
- [È possibile utilizzare un'unica installazione di phpMussel per proteggere più domini?](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [Non voglio installare il pacchetto e farlo funzionare con il sito web personalmente. È possibile pagare per farlo eseguire al mio posto?](#user-content-PAY_YOU_TO_DO_IT)
- [È possibile assumere l'autore o uno degli sviluppatori di questo progetto per lavori privati?](#user-content-HIRE_FOR_PRIVATE_WORK)
- [Ho bisogno di modifiche specialistiche, personalizzazioni, ecc. È possibile avere aiuto?](#user-content-SPECIALIST_MODIFICATIONS)
- [Sono uno sviluppatore, un web designer o un programmatore. Posso accettare o offrire lavori relativi a questo progetto?](#user-content-ACCEPT_OR_OFFER_WORK)
- [Voglio contribuire al progetto. È possibile?](#user-content-WANT_TO_CONTRIBUTE)
- [Come è possibile accedere a dettagli specifici sui file durante la scansione?](#user-content-SCAN_DEBUGGING)
- [Liste nere – Liste bianche – Liste grigie – Cosa sono e come si usano?](#user-content-BLACK_WHITE_GREY)
- [Che cos'è un «PDO DSN»? Come è possibile utilizzare PDO con phpMussel?](#user-content-HOW_TO_USE_PDO)
- [La mia funzionalità di caricamento è asincrona (ad esempio, utilizza ajax, ajaj, json, ecc.). Non vedo alcun messaggio o avviso speciale quando un caricamento viene bloccato. Cosa sta succedendo?](#user-content-AJAX_AJAJ_JSON)
- [phpMussel può rilevare EICAR?](#user-content-DETECT_EICAR)
- [In che modo phpMussel si protegge quando scansiona archivi e file compressi?](#user-content-ARCHIVE_SAFEGUARDS)
- [Cosa scansiona phpMussel all'interno di documenti PDF e documenti Microsoft Office?](#user-content-PDF_OLE_SCANNING)

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>Con quale frequenza vengono aggiornate le firme?

La frequenza di aggiornamento varia a seconda dei file di firma in questione. Tutti i manutentori dei file di firma di phpMussel cercano in genere di mantenere le proprie firme il più possibile aggiornate, ma poiché tutti abbiamo altri impegni e una vita al di fuori del progetto, e poiché nessuno di noi riceve un compenso economico (cioè non viene pagato) per il proprio lavoro sul progetto, non è possibile garantire un calendario di aggiornamento preciso. In genere le firme vengono aggiornate quando c'è abbastanza tempo per farlo. L'aiuto è sempre apprezzato, se si è disposti a offrirlo.

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>Ho incontrato un problema durante l'utilizzo di phpMussel e non so cosa fare! Serve aiuto!

- Si sta utilizzando la versione più recente del software? Si stanno utilizzando le versioni più recenti dei file di firma? Se la risposta a una di queste due domande è no, provare prima ad aggiornare tutto e verificare se il problema persiste. Se persiste, continuare la lettura.
- È stata consultata tutta la documentazione? In caso negativo, si prega di farlo. Se il problema non può essere risolto con la documentazione, continuare la lettura.
- È stata consultata la **[pagina delle segnalazioni](https://github.com/phpMussel/phpMussel/issues)** per verificare se il problema è già stato segnalato? Se è già stato segnalato, verificare se sono stati forniti suggerimenti, idee e/o soluzioni e seguirli come necessario per cercare di risolvere il problema.
- Se il problema persiste, si prega di richiedere aiuto creando una nuova segnalazione nella pagina delle segnalazioni.

#### <a name="MINIMUM_PHP_VERSION_V3"></a>Voglio utilizzare phpMussel v3 con una versione di PHP precedente alla 7.2.0. È possibile avere aiuto?

No. PHP≥7.2 è un requisito minimo per phpMussel v3.

*Vedere anche: [Tabelle di compatibilità](https://maikuolan.github.io/Compatibility-Charts/).*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>È possibile utilizzare un'unica installazione di phpMussel per proteggere più domini?

Sì.

#### <a name="PAY_YOU_TO_DO_IT"></a>Non voglio installare il pacchetto e farlo funzionare con il sito web personalmente. È possibile pagare per farlo eseguire al mio posto?

Forse. Le richieste vengono considerate caso per caso. Indicare cosa serve e cosa si offre, e si saprà dire se è possibile aiutare.

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>È possibile assumere l'autore o uno degli sviluppatori di questo progetto per lavori privati?

*Vedere sopra.*

#### <a name="SPECIALIST_MODIFICATIONS"></a>Ho bisogno di modifiche specialistiche, personalizzazioni, ecc. È possibile avere aiuto?

*Vedere sopra.*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>Sono uno sviluppatore, un web designer o un programmatore. Posso accettare o offrire lavori relativi a questo progetto?

Sì. La nostra licenza non lo vieta.

#### <a name="WANT_TO_CONTRIBUTE"></a>Voglio contribuire al progetto. È possibile?

Sì. I contributi al progetto sono molto graditi. Per ulteriori informazioni, vedere «CONTRIBUTING.md».

#### <a name="SCAN_DEBUGGING"></a>Come è possibile accedere a dettagli specifici sui file durante la scansione?

È possibile accedere a dettagli specifici sui file durante la scansione assegnando un array da utilizzare a tale scopo prima di istruire phpMussel a scansionarli.

Nell'esempio seguente, `$Foo` viene assegnato a questo scopo. Dopo la scansione di `/percorso/del/file/...`, le informazioni dettagliate sui file contenuti in `/percorso/del/file/...` vengono memorizzate in `$Foo`.

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);

$Scanner->setScanDebugArray($Foo);

$Results = $Scanner->scan('/percorso/del/file/...');

var_dump($Foo);
```

L'array è un array multidimensionale composto da elementi che rappresentano ciascun file scansionato e da sottoelementi che rappresentano i dettagli su tali file. Questi sottoelementi sono i seguenti:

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

*† - Non forniti con i risultati memorizzati in cache (forniti solo per i nuovi risultati di scansione).*

*‡ - Forniti solo durante la scansione di file PE.*

Facoltativamente, questo array può essere distrutto utilizzando quanto segue:

```PHP
$Scanner->destroyScanDebugArray($Foo);
```

#### <a name="BLACK_WHITE_GREY"></a>Liste nere – Liste bianche – Liste grigie – Cosa sono e come si usano?

I termini hanno significati diversi in contesti diversi. In phpMussel, questi termini vengono utilizzati in tre contesti: la risposta alla dimensione dei file, la risposta al tipo di file e la lista grigia delle firme.

Per ottenere il risultato desiderato con il minimo costo di elaborazione, ci sono alcune cose semplici che phpMussel può controllare prima di scansionare effettivamente i file, come la dimensione, il nome e l'estensione di un file. Ad esempio, se un file è troppo grande, o se la sua estensione indica un tipo di file che non si desidera comunque consentire sui propri siti web, il file può essere immediatamente contrassegnato senza scansionarlo.

La risposta alla dimensione dei file è il modo in cui phpMussel risponde quando un file supera un limite specificato. Sebbene non siano coinvolte liste effettive, un file può essere considerato di fatto in lista nera, in lista bianca o in lista grigia in base alla sua dimensione. Esistono due direttive di configurazione separate e facoltative per specificare rispettivamente un limite e la risposta desiderata.

La risposta al tipo di file è il modo in cui phpMussel risponde all'estensione di un file. Esistono tre direttive di configurazione separate e facoltative per specificare esplicitamente quali estensioni devono essere inserite nella lista nera, nella lista bianca o nella lista grigia. Un file può essere considerato di fatto in lista nera, in lista bianca o in lista grigia se la sua estensione corrisponde a una delle estensioni specificate.

In questi due contesti, l'inserimento nella lista bianca significa che il file non deve essere scansionato né contrassegnato; l'inserimento nella lista nera significa che il file deve essere contrassegnato (e quindi non è necessario scansionarlo); l'inserimento nella lista grigia significa che è necessaria un'ulteriore analisi per determinare se contrassegnarlo (cioè, che deve essere scansionato).

La lista grigia delle firme è un elenco di firme che in sostanza deve essere ignorato (questo è brevemente menzionato prima nella documentazione). Quando viene attivata una firma presente nella lista grigia delle firme, phpMussel continua a elaborare le sue firme e non intraprende alcuna azione particolare riguardo alla firma in lista grigia. Non esiste una lista nera delle firme, perché il comportamento implicito è comunque il comportamento normale per le firme attivate, e non esiste una lista bianca delle firme, perché il comportamento implicito non avrebbe senso in base a come funziona normalmente phpMussel e alle funzionalità di cui dispone già.

La lista grigia delle firme è utile se è necessario risolvere problemi causati da una particolare firma senza disabilitare o disinstallare l'intero file di firma.

#### <a name="HOW_TO_USE_PDO"></a>Che cos'è un «PDO DSN»? Come è possibile utilizzare PDO con phpMussel?

«PDO» è l'acronimo di «[PHP Data Objects](https://www.php.net/manual/en/intro.pdo.php)» (oggetti dati PHP). Fornisce un'interfaccia che consente a PHP di connettersi ad alcuni sistemi di database comunemente utilizzati da varie applicazioni PHP.

«DSN» è l'acronimo di «[data source name](https://it.wikipedia.org/wiki/Database_Source_Name)» (nome dell'origine dati). Il «PDO DSN» descrive a PDO come deve connettersi a un database.

phpMussel offre la possibilità di utilizzare PDO per scopi di memorizzazione in cache. Affinché ciò funzioni correttamente, è necessario configurare phpMussel di conseguenza (abilitando PDO), creare un nuovo database da utilizzare per phpMussel (se non se ne ha già uno in mente) e creare una nuova tabella nel database secondo la struttura descritta di seguito.

Quando una connessione a un database ha esito positivo ma la tabella necessaria non esiste, phpMussel tenterà di crearla automaticamente. Tuttavia, questo comportamento non è stato ampiamente testato e non è possibile garantirne il successo.

Naturalmente, questo vale solo se si desidera effettivamente che phpMussel utilizzi PDO. Se va bene che phpMussel utilizzi la memorizzazione in cache su file (la sua impostazione predefinita) o una qualsiasi delle altre opzioni di cache fornite, non sarà necessario configurare database, tabelle e così via.

La struttura descritta di seguito utilizza «phpmussel» come nome del database, ma è possibile utilizzare qualsiasi nome per il database, purché lo stesso nome sia riportato anche nella configurazione del DSN.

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

La direttiva di configurazione `pdo_dsn` di phpMussel dovrebbe essere configurata come descritto di seguito.

```
A seconda del driver del database utilizzato...
├─4d (Avvertimento: Sperimentale, non testato, non raccomandato!)
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └L'host con cui connettersi per trovare il database.
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └Il nome del database da
│                │              │             utilizzare.
│                │              │
│                │              └Il numero di porta con cui connettersi
│                │               all'host.
│                │
│                └L'host con cui connettersi per trovare il database.
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └Il nome del database da utilizzare.
│    │          │
│    │          └L'host con cui connettersi per trovare il database.
│    │
│    └Valori possibili: "mssql", "sybase", "dblib".
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├Può essere un percorso verso un file di database locale.
│                    │
│                    ├Può connettersi con un host e un numero di porta.
│                    │
│                    └Leggere la documentazione di Firebird per utilizzare
│                     questa opzione.
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └Il database catalogato con cui connettersi.
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └Il database catalogato con cui connettersi.
├─mysql (Più raccomandato!)
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └Il numero di porta con cui
│                 │            │               connettersi all'host.
│                 │            │
│                 │            └L'host con cui connettersi per trovare il
│                 │             database.
│                 │
│                 └Il nome del database da utilizzare.
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├Può fare riferimento al database catalogato specifico.
│               │
│               ├Può connettersi con un host e un numero di porta.
│               │
│               └Leggere la documentazione di Oracle per utilizzare questa
│                opzione.
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├Può fare riferimento al database catalogato specifico.
│         │
│         ├Può connettersi con un host e un numero di porta.
│         │
│         └Leggere la documentazione di ODBC/DB2 per utilizzare questa
│          opzione.
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └Il nome del database da utilizzare.
│               │              │
│               │              └Il numero di porta con cui connettersi
│               │               all'host.
│               │
│               └L'host con cui connettersi per trovare il database.
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └Il percorso del file di database locale da utilizzare.
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └Il nome del database da utilizzare.
                   │         │
                   │         └Il numero di porta con cui connettersi all'host.
                   │
                   └L'host con cui connettersi per trovare il database.
```

Se non si è sicuri di cosa utilizzare per una parte particolare del DSN, provare prima così com'è, senza modificare nulla, e verificare se funziona.

Notare che `pdo_username` e `pdo_password` devono essere uguali al nome utente e alla password scelti per il database.

#### <a name="AJAX_AJAJ_JSON"></a>La mia funzionalità di caricamento è asincrona (ad esempio, utilizza ajax, ajaj, json, ecc.). Non vedo alcun messaggio o avviso speciale quando un caricamento viene bloccato. Cosa sta succedendo?

Questo è normale. La pagina standard «Caricamento Negato» di phpMussel viene servita come HTML, il che dovrebbe essere sufficiente per le tipiche richieste sincrone, ma probabilmente non sarà sufficiente se la funzionalità di caricamento si aspetta qualcos'altro. Se la funzionalità di caricamento è asincrona o si aspetta che lo stato del caricamento venga fornito in modo asincrono, ci sono alcune cose che si possono provare affinché phpMussel soddisfi le esigenze della funzionalità di caricamento.

1. Creare un modello di output personalizzato per fornire qualcosa di diverso dall'HTML.
2. Creare un plugin personalizzato per ignorare completamente la pagina standard «Caricamento Negato» e far sì che il gestore dei caricamenti faccia qualcos'altro quando un caricamento viene bloccato (il gestore dei caricamenti fornisce alcuni hook per plugin che potrebbero essere utili a questo scopo).
3. Disabilitare completamente il gestore dei caricamenti e chiamare semplicemente l'API di phpMussel dall'interno della funzionalità di caricamento.

#### <a name="DETECT_EICAR"></a>phpMussel può rilevare EICAR?

Sì. Una firma per il rilevamento di EICAR è inclusa nel «file di firma delle espressioni regolari standard di phpMussel» (`phpmussel_regex.db`). Purché tale file di firma sia installato e attivato, phpMussel dovrebbe essere in grado di rilevare EICAR. Poiché anche il database di ClamAV include numerose firme specifiche per il rilevamento di EICAR, ClamAV può facilmente rilevarlo; tuttavia, poiché phpMussel utilizza solo un sottoinsieme ridotto delle firme totali fornite da ClamAV, queste potrebbero non essere sufficienti da sole a phpMussel per rilevare EICAR. La capacità di rilevarlo può dipendere anche dalla configurazione esatta.

#### <a name="ARCHIVE_SAFEGUARDS"></a>In che modo phpMussel si protegge quando scansiona archivi e file compressi?

Gli archivi e i file compressi possono essere utilizzati per nascondere contenuti malevoli e possono essere utilizzati anche per attaccare lo scanner stesso (ad esempio, con un file molto piccolo che si espande in una quantità enorme di dati, con archivi annidati dentro altri archivi fino a una profondità eccessiva, o con un archivio che contiene una copia di se stesso). phpMussel applica diverse protezioni contro questi attacchi:

- **Profondità di ricorsione:** Gli archivi dentro gli archivi vengono scansionati solo fino alla profondità specificata da `max_recursion` (il valore predefinito è 3). Tutto ciò che è annidato più in profondità viene rilevato come «Recursion depth limit exceeded».
- **Quine:** Nel contesto degli archivi, un «quine» è un archivio o un file compresso che contiene una copia esatta di se stesso (o di qualsiasi archivio che lo contiene), il che farebbe sì che uno scanner che estrae archivi ricorsivamente proceda fino all'esaurimento delle risorse. Questi vengono rilevati come «Quine» e non vengono estratti ulteriormente.
- **Limiti di dimensione:** Le direttive `max_decompressed_entry_size` e `max_decompressed_total_size` limitano quanto può diventare grande il contenuto estratto. Il contenuto oltre i limiti viene troncato (ciò che è entro i limiti viene comunque scansionato) e la scansione viene contrassegnata come parziale (vedere [l'API dello scanner](#user-content-SECTION3)). I limiti vengono ridotti automaticamente quando PHP ha poca memoria disponibile.
- **Numero di file:** La direttiva `max_files_in_archives` limita il numero di file che verranno scansionati da un singolo archivio (il valore predefinito è nessun limite).
- **Livelli e tempo:** I dati compressi dentro dati compressi (ad esempio, un file GZ che contiene un file BZ che contiene...) vengono estratti fino a un massimo di 16 livelli, e l'estrazione dei file compressi è soggetta a un budget di tempo (un terzo del `max_execution_time` di PHP quando PHP limita il tempo di esecuzione, altrimenti 30 secondi).
- **Crittografia:** Poiché il contenuto degli archivi crittografati (e di altri contenitori crittografati, come documenti PDF e documenti Microsoft Office protetti da password) non può essere scansionato, la direttiva `block_encrypted_archives` può essere utilizzata per bloccarli.

La maggior parte dei formati viene estratta dal codice di phpMussel stesso, ma alcuni dipendono da estensioni PHP (ZIP da `zip`, RAR da `rar`, LZF da `lzf` e BZ da `bz2`; alcuni formati usano `zlib` per contenuti compressi con deflate). Quando un'estensione manca, tutto ciò che dipende da essa non può essere estratto.

#### <a name="PDF_OLE_SCANNING"></a>Cosa scansiona phpMussel all'interno di documenti PDF e documenti Microsoft Office?

Ogni file viene prima scansionato nella sua interezza. Questo è sufficiente per il contenuto memorizzato così com'è, ma non per il contenuto memorizzato in forma trasformata (compresso, ad esempio), che le firme non possono vedere senza che venga prima decodificato. Per i documenti PDF e i file composti OLE (il formato binario usato dai documenti Microsoft Office legacy come DOC, XLS e PPT, e dalle parti macro `vbaProject.bin` all'interno dei documenti Office moderni), phpMussel decodifica quindi tale contenuto e lo scansiona anche, trattandolo più o meno allo stesso modo in cui tratta il contenuto di un archivio:

- **Documenti PDF:**
  - I file incorporati (scansionati con i loro nomi reali e, se sono essi stessi archivi o documenti, scansionati a loro volta).
  - JavaScript.
  - Il contenuto decodificato dei flussi di oggetti, perché la compressione altrimenti nasconde alle firme cose come le azioni di avvio e apertura.
  - Non ci si affida ai dati di riferimento incrociato del documento (sono frequentemente danneggiati o falsificati nei file malevoli). Invece, viene esaminato ogni oggetto trovato nel file, comprese le revisioni superate lasciate dagli aggiornamenti incrementali.
- **File composti OLE:**
  - Il codice sorgente delle macro VBA (che è memorizzato compresso e viene decompresso per la scansione).
  - Gli oggetti incorporati nel documento (ad esempio, i file incorporati nei documenti Word o Excel, e gli oggetti incorporati delle presentazioni PowerPoint), che vengono a loro volta scansionati, comprese eventuali macro al loro interno.
  - I documenti Office moderni (DOCX, XLSX, PPTX e così via) e i file OpenDocument sono archivi ZIP e vengono scansionati come tali, comprese eventuali parti macro al loro interno.

Si applicano gli stessi limiti degli archivi: le direttive `max_decompressed_entry_size` e `max_decompressed_total_size` limitano quanto contenuto viene decodificato (il contenuto oltre i limiti viene troncato e la scansione viene contrassegnata come parziale), il numero di voci esposte da un singolo documento PDF è limitato, e i documenti PDF e i documenti Office crittografati vengono bloccati quando `block_encrypted_archives` è abilitato (altrimenti la scansione viene contrassegnata come parziale, perché il contenuto crittografato non può essere scansionato). Vedere [l'API dello scanner](#user-content-SECTION3) per come vengono segnalate le scansioni parziali.

---


### 9. <a name="SECTION9"></a>INFORMAZIONI LEGALI

#### 9.0 PREAMBOLO DELLA SEZIONE

Questa sezione della documentazione intende descrivere le possibili considerazioni legali riguardanti l'uso e l'implementazione del pacchetto e fornire alcune informazioni di base correlate. Per alcuni utenti ciò può essere importante per garantire la conformità ai requisiti legali che possono esistere nei paesi in cui operano, e alcuni utenti potrebbero dover adeguare le politiche del proprio sito web in base a queste informazioni.

Si tenga presente che io (l'autore del pacchetto) non sono un avvocato, né un professionista legale qualificato di alcun tipo. Pertanto, non sono legalmente qualificato per fornire consulenza legale. Inoltre, in alcuni casi i requisiti legali esatti possono variare tra paesi e giurisdizioni, e tali requisiti possono talvolta entrare in conflitto (come, per esempio, nel caso di paesi che favoriscono i [diritti alla privacy](https://it.wikipedia.org/wiki/Privacy) e il [diritto all'oblio](https://it.wikipedia.org/wiki/Diritto_all%27oblio), rispetto a paesi che favoriscono la [conservazione estesa dei dati](https://it.wikipedia.org/wiki/Direttiva_sulla_conservazione_dei_dati)). Si consideri inoltre che l'accesso al pacchetto non è limitato a paesi o giurisdizioni specifici, e quindi la base di utenti del pacchetto è probabilmente eterogenea dal punto di vista geografico. Considerati questi punti, non sono in grado di affermare cosa significhi essere «conformi alla legge» per tutti gli utenti, sotto ogni aspetto. Tuttavia, si spera che le informazioni qui contenute aiutino a decidere autonomamente cosa fare per rispettare la legge nel contesto del pacchetto. In caso di dubbi o preoccupazioni riguardo alle informazioni qui contenute, o se serve ulteriore aiuto o consulenza da un punto di vista legale, si consiglia di rivolgersi a un professionista legale qualificato.

#### 9.1 RESPONSABILITÀ

Come già indicato dalla licenza del pacchetto, il pacchetto viene fornito senza alcuna garanzia. Ciò include (ma non si limita a) qualsiasi ambito di responsabilità. Il pacchetto viene fornito per comodità, nella speranza che sia utile e arrechi qualche vantaggio. Tuttavia, l'utilizzo o l'implementazione del pacchetto è una scelta personale. Non è obbligatorio utilizzarlo o implementarlo, ma chi lo fa è responsabile di tale decisione. Né io né alcun altro contributore del pacchetto siamo legalmente responsabili delle conseguenze delle decisioni prese, siano esse dirette, indirette, implicite o di altro tipo.

#### 9.2 TERZE PARTI

A seconda della configurazione e dell'implementazione esatte, in alcuni casi il pacchetto può comunicare e condividere informazioni con terze parti. In alcuni contesti, da alcune giurisdizioni, queste informazioni possono essere considerate «[dati personali](https://it.wikipedia.org/wiki/Dati_personali)» (PII).

Il modo in cui tali terze parti possono utilizzare queste informazioni è soggetto alle varie politiche stabilite da tali terze parti e non rientra nell'ambito di questa documentazione. Tuttavia, in tutti questi casi, la condivisione di informazioni con tali terze parti può essere disabilitata. In tutti questi casi, se si sceglie di abilitarla, è responsabilità dell'utente verificare eventuali dubbi riguardanti la privacy, la sicurezza e l'utilizzo delle PII da parte di tali terze parti. In caso di dubbi o se il comportamento di tali terze parti riguardo alle PII non soddisfa, potrebbe essere preferibile disabilitare ogni condivisione di informazioni con tali terze parti.

Ai fini della trasparenza, di seguito sono descritti il tipo di informazioni condivise e i destinatari.

##### 9.2.1 SCANNER DI URL

Gli URL trovati nei caricamenti di file possono essere condivisi con l'API Google Safe Browsing, a seconda di come è configurato il pacchetto. L'API Google Safe Browsing richiede chiavi API per funzionare correttamente ed è quindi disabilitata per impostazione predefinita.

*Direttive di configurazione rilevanti:*
- `urlscanner` -> `google_api_key`

##### 9.2.2 VIRUSTOTAL

Quando phpMussel esegue la scansione di un caricamento di file, gli hash di tali file possono essere condivisi con l'API di VirusTotal, a seconda di come è configurato il pacchetto. Esistono piani per condividere in futuro anche interi file, ma al momento questa funzionalità non è supportata dal pacchetto. L'API di VirusTotal richiede una chiave API per funzionare correttamente ed è quindi disabilitata per impostazione predefinita.

Le informazioni condivise con VirusTotal (inclusi i file e i relativi metadati) possono essere condivise anche con i loro partner, affiliati e varie altre terze parti a fini di ricerca. Ciò è descritto in modo più dettagliato dalla loro informativa sulla privacy.

*Vedere: [Privacy Policy &ndash; VirusTotal](https://support.virustotal.com/hc/en-us/articles/115002168385-Privacy-Policy).*

*Direttive di configurazione rilevanti:*
- `virustotal` -> `vt_public_api_key`

#### 9.3 REGISTRAZIONE

La registrazione è una parte importante di phpMussel per diversi motivi. Senza la registrazione può essere difficile diagnosticare i falsi positivi, accertare esattamente quanto è efficace phpMussel in un particolare contesto, determinare dove si trovino le sue carenze e quali modifiche possano essere necessarie alla sua configurazione o alle sue firme per continuare a funzionare come previsto. Tuttavia, la registrazione potrebbe non essere gradita a tutti gli utenti e rimane del tutto facoltativa. In phpMussel la registrazione è disabilitata per impostazione predefinita. Per abilitarla, è necessario configurare phpMussel di conseguenza.

Inoltre, se la registrazione sia legalmente ammessa e in che misura (ad esempio, i tipi di informazioni che possono essere registrati, per quanto tempo e in quali circostanze), può variare a seconda della giurisdizione e del contesto in cui phpMussel è implementato (ad esempio, se si opera come singolo individuo o come entità aziendale, e se su base commerciale o non commerciale). Può quindi essere utile leggere attentamente questa sezione.

Esistono diversi tipi di registrazione che phpMussel può eseguire. Diversi tipi di registrazione riguardano diversi tipi di informazioni, per motivi diversi.

##### 9.3.0 REGISTRI DI SCANSIONE

Quando è abilitata nella configurazione del pacchetto, phpMussel conserva i registri dei file che scansiona. Questo tipo di registrazione è disponibile in due formati diversi:
- File di registro leggibili.
- File di registro serializzati.

Le voci di un file di registro leggibile di norma hanno un aspetto simile a questo (ad esempio):

```
Sun, 19 Jul 2020 13:33:31 +0800 Iniziato.
→ Controllando "ascii_standard_testfile.txt".
─→ Rilevato phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)!
Sun, 19 Jul 2020 13:33:31 +0800 Finito.
```

Una voce del registro di scansione in genere include le seguenti informazioni:
- La data e l'ora in cui il file è stato scansionato.
- Il nome del file scansionato.
- Cosa è stato rilevato nel file (se è stato rilevato qualcosa).

*Direttive di configurazione rilevanti:*
- `general` -> `scan_log`
- `general` -> `scan_log_serialized`

Quando queste direttive vengono lasciate vuote, questo tipo di registrazione rimane disabilitato.

##### 9.3.1 REGISTRO DEI CARICAMENTI

Quando è abilitato nella configurazione del pacchetto, phpMussel conserva i registri dei caricamenti che sono stati bloccati.

*Esempio di voce del registro:*

```
Data: Sun, 19 Jul 2020 13:33:31 +0800
Indirizzo IP: 127.0.0.x
== Risultati della scansione (perché contrassegnati) ==
Rilevato phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)!
== Ricostruzione delle firme hash ==
dcacac499064454218823fbabff7e09b5b011c0c877ee6f215f35bffb195b6e9:654:ascii_standard_testfile.txt
In quarantena come "1595142388-2e017ea9ac1478e45dc15794a1fc18c0.qfu".
```

Queste voci di registro in genere includono le seguenti informazioni:
- La data e l'ora in cui il caricamento è stato bloccato.
- L'indirizzo IP da cui ha avuto origine il caricamento.
- Il motivo per cui il file è stato bloccato (ciò che è stato rilevato).
- Il nome del file bloccato.
- Il checksum e la dimensione del file bloccato.
- Se il file è stato messo in quarantena, e con quale nome interno.

*Direttive di configurazione rilevanti:*
- `web` -> `uploads_log`

##### 9.3.2 REGISTRAZIONE DEL FRONT-END

Questo tipo di registrazione riguarda i tentativi di accesso al front-end e si verifica solo quando un utente tenta di accedere al front-end (supponendo che l'accesso al front-end sia abilitato).

Una voce del registro del front-end contiene l'indirizzo IP dell'utente che tenta di accedere, la data e l'ora del tentativo e l'esito del tentativo (accesso riuscito o accesso non riuscito). Una voce del registro del front-end di norma ha un aspetto simile a questo (ad esempio):

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - Connesso.
```

*Direttive di configurazione rilevanti:*
- `general` -> `frontend_log`

##### 9.3.3 ROTAZIONE DEI REGISTRI

Potrebbe essere necessario eliminare i registri dopo un certo periodo di tempo, o potrebbe essere richiesto dalla legge (cioè, il periodo per cui è legalmente ammesso conservare i registri può essere limitato dalla legge). È possibile ottenere ciò includendo indicatori di data/ora nei nomi dei file di registro, come specificato dalla configurazione del pacchetto (ad esempio, `{yyyy}-{mm}-{dd}.log`), e abilitando la rotazione dei registri (la rotazione dei registri consente di eseguire un'azione sui file di registro quando vengono superati i limiti specificati).

Ad esempio, se fossi legalmente tenuto a eliminare i registri dopo 30 giorni, potrei specificare `{dd}.log` nei nomi dei miei file di registro (`{dd}` rappresenta i giorni), impostare il valore di `log_rotation_limit` su 30 e impostare il valore di `log_rotation_action` su `Delete`.

Al contrario, se è necessario conservare i registri per un periodo prolungato, è possibile non utilizzare affatto la rotazione dei registri, oppure impostare il valore di `log_rotation_action` su `Archive` per comprimere i file di registro, riducendo così lo spazio su disco totale che occupano.

*Direttive di configurazione rilevanti:*
- `general` -> `log_rotation_limit`
- `general` -> `log_rotation_action`

##### 9.3.4 TRONCAMENTO DEI REGISTRI

È anche possibile troncare singoli file di registro quando superano una determinata dimensione, se necessario o desiderato.

*Direttive di configurazione rilevanti:*
- `general` -> `truncate`

##### 9.3.5 PSEUDONIMIZZAZIONE DEGLI INDIRIZZI IP

Innanzitutto, se il termine non è noto, la «pseudonimizzazione» indica il trattamento dei dati personali in modo tale che non possano più essere attribuiti a un interessato specifico senza informazioni aggiuntive, a condizione che tali informazioni aggiuntive siano conservate separatamente e soggette a misure tecniche e organizzative atte a garantire che i dati personali non siano attribuiti a una persona fisica identificata o identificabile.

In alcune circostanze, potrebbe essere legalmente necessario anonimizzare o pseudonimizzare qualsiasi PII raccolta, elaborata o memorizzata. Sebbene questo concetto esista da molto tempo, il GDPR/DSGVO menziona in particolare e incoraggia specificamente la «pseudonimizzazione».

phpMussel è in grado di pseudonimizzare gli indirizzi IP durante la loro registrazione, se necessario o desiderato. Quando phpMussel pseudonimizza gli indirizzi IP durante la registrazione, l'ultimo ottetto degli indirizzi IPv4 e tutto ciò che segue la seconda parte degli indirizzi IPv6 vengono rappresentati da una «x» (di fatto arrotondando gli indirizzi IPv4 all'indirizzo iniziale della 24ª sottorete di appartenenza e gli indirizzi IPv6 all'indirizzo iniziale della 32ª sottorete di appartenenza).

*Direttive di configurazione rilevanti:*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 STATISTICHE

phpMussel è in grado, facoltativamente, di tracciare statistiche come il numero totale di file scansionati e bloccati a partire da un certo momento. Questa funzione è disabilitata per impostazione predefinita, ma può essere abilitata tramite la configurazione del pacchetto. Il tipo di informazioni tracciate non deve essere considerato PII.

*Direttive di configurazione rilevanti:*
- `general` -> `statistics`

##### 9.3.7 CRITTOGRAFIA

phpMussel non crittografa la cache né alcuna informazione di registro. La [crittografia](https://it.wikipedia.org/wiki/Crittografia) della cache e dei registri potrebbe essere introdotta in futuro, ma al momento non esistono piani specifici. Chi è preoccupato che terze parti non autorizzate possano accedere a parti di phpMussel che contengono PII o informazioni sensibili, come cache o registri, dovrebbe installare phpMussel in una posizione non accessibile pubblicamente (ad esempio, al di fuori della directory `public_html` standard o dell'equivalente disponibile sulla maggior parte dei server web standard) e applicare autorizzazioni adeguatamente restrittive alla directory in cui risiede. Se ciò non basta a risolvere i dubbi, configurare phpMussel in modo che i tipi di informazioni che suscitano preoccupazione non vengano raccolti o registrati fin dall'inizio (ad esempio, disabilitando la registrazione).

#### 9.4 COOKIE

Quando un utente accede correttamente al front-end, phpMussel imposta un [cookie](https://it.wikipedia.org/wiki/Cookie) per ricordare l'utente nelle richieste successive (cioè, i cookie vengono utilizzati per autenticare l'utente a una sessione di accesso). Nella pagina di accesso viene visualizzato in modo ben visibile un avviso sui cookie, che informa l'utente che verrà impostato un cookie se compie l'azione pertinente. I cookie non vengono impostati in altri punti del codice.

#### 9.5 MARKETING E PUBBLICITÀ

phpMussel non raccoglie né elabora informazioni per scopi di marketing o pubblicità, e non vende né trae profitto da alcuna informazione raccolta o registrata. phpMussel non è un'impresa commerciale né è collegato a interessi commerciali, quindi fare queste cose non avrebbe alcun senso. È così dall'inizio del progetto e continua a esserlo oggi. Inoltre, ciò sarebbe controproducente rispetto allo spirito e allo scopo del progetto nel suo complesso e, finché continuerò a mantenere il progetto, non accadrà mai.

#### 9.6 INFORMATIVA SULLA PRIVACY

In alcune circostanze potrebbe essere legalmente necessario mostrare chiaramente un link alla propria informativa sulla privacy su tutte le pagine e sezioni del proprio sito web. Ciò può essere importante per garantire che gli utenti siano ben informati sulle proprie pratiche di privacy, sui tipi di PII raccolti e su come si intende utilizzarli. Per poter includere tale link nella pagina «Caricamento Negato» di phpMussel, è fornita una direttiva di configurazione per specificare l'URL della propria informativa sulla privacy.

*Direttive di configurazione rilevanti:*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO

Il regolamento generale sulla protezione dei dati (GDPR) è un regolamento dell'Unione europea entrato in vigore il 25 maggio 2018. L'obiettivo principale del regolamento è dare ai cittadini e ai residenti dell'UE il controllo sui propri dati personali e unificare la normativa all'interno dell'UE in materia di privacy e dati personali.

Il regolamento contiene disposizioni specifiche relative al trattamento di «[dati personali](https://it.wikipedia.org/wiki/Dati_personali)» (PII) di qualsiasi «interessato» (qualsiasi persona fisica identificata o identificabile) situata nell'UE o proveniente dall'UE. Per essere conformi al regolamento, le «imprese» (come definite dal regolamento) e qualsiasi sistema e processo pertinente devono attuare la «[privacy by design](https://it.wikipedia.org/wiki/Privacy_by_design)» per impostazione predefinita, devono utilizzare le impostazioni di privacy più elevate possibili, devono attuare le salvaguardie necessarie per qualsiasi informazione memorizzata o elaborata (inclusa, ma non solo, l'attuazione della pseudonimizzazione o dell'anonimizzazione completa dei dati) e devono dichiarare in modo chiaro e inequivocabile i tipi di dati che raccolgono, come li elaborano, per quali ragioni, per quanto tempo li conservano, se condividono tali dati con terze parti, quali tipi di dati condividono con terze parti, come, perché e così via.

I dati non possono essere elaborati se non esiste una base giuridica per farlo, come definita dal regolamento. In generale, ciò significa che per trattare i dati di un interessato su base giuridica, il trattamento deve avvenire in conformità con obblighi legali, oppure solo dopo aver ottenuto dall'interessato un consenso esplicito, informato e inequivocabile.

Poiché alcuni aspetti del regolamento possono evolversi nel tempo, per evitare di diffondere informazioni obsolete può essere preferibile informarsi sul regolamento presso una fonte autorevole, anziché includere semplicemente le informazioni pertinenti qui nella documentazione del pacchetto (che potrebbe diventare obsoleta con l'evolversi del regolamento).

[EUR-Lex](https://eur-lex.europa.eu/) (una parte del sito web ufficiale dell'Unione europea che fornisce informazioni sul diritto dell'UE) fornisce ampie informazioni sul GDPR/DSGVO, disponibili in 24 lingue diverse (al momento della stesura del presente documento) e scaricabili in formato PDF. Si consiglia di leggere le informazioni che forniscono per saperne di più sul GDPR/DSGVO:
- [REGOLAMENTO (UE) 2016/679 DEL PARLAMENTO EUROPEO E DEL CONSIGLIO](https://eur-lex.europa.eu/legal-content/IT/TXT/?uri=celex:32016R0679)

In alternativa, su Wikipedia è disponibile una breve panoramica (non ufficiale) del GDPR/DSGVO:
- [Regolamento generale sulla protezione dei dati](https://it.wikipedia.org/wiki/Regolamento_generale_sulla_protezione_dei_dati)

---


Ultimo aggiornamento: 2 gennaio 2027 (2027.01.02).
