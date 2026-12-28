## Documentação para phpMussel v3 (Português).

### Conteúdo
- 1. [PREÂMBULO](#user-content-SECTION1)
- 2. [COMO INSTALAR](#user-content-SECTION2)
- 3. [COMO USAR](#user-content-SECTION3)
- 4. [ESTENDENDO O PHPMUSSEL](#user-content-SECTION4)
- 5. [OPÇÕES DE CONFIGURAÇÃO](#user-content-SECTION5)
- 6. [FORMATO DE ASSINATURAS](#user-content-SECTION6)
- 7. [PROBLEMAS DE COMPATIBILIDADE CONHECIDOS](#user-content-SECTION7)
- 8. [PERGUNTAS MAIS FREQUENTES (FAQ)](#user-content-SECTION8)
- 9. [INFORMAÇÃO LEGAL](#user-content-SECTION9)

*Regarding translations: My native language is English. Because this is a free and open-source hobby project which generates zero income, and translatable content is likely to change as the features and functionality supported by the project change, it doesn't make sense for me to spend money on translations. Because I'm the sole author/developer/maintainer for the project and I'm not a polyglot, any translations I produce are very likely to contain errors. Unfortunately, that isn't likely to change. If you find any such errors, your help in correcting them would be very much appreciated. Pull requests are invited and encouraged. Otherwise, if you find these errors too difficult to work with, please refer to the original English source. If a translation is incomprehensible beyond repair, let me know which, and I can delete it. If you're not sure how to create a pull request, please ask; I can help.*

---


### 1. <a name="SECTION1"></a>PREÂMBULO

Obrigado por usar phpMussel, um PHP script projetado para detectar trojans, vírus, malware e outras ameaças dentro dos arquivos enviados para o seu sistema onde quer que o script é enganchado, baseado nas assinaturas do ClamAV e outros.

[PHPMUSSEL](https://phpmussel.github.io/) COPYRIGHT 2013 e além GNU/GPLv2 através do [Caleb M (Maikuolan)](https://github.com/Maikuolan).

Este script é um software livre; você pode redistribuí-lo e/ou modificá-lo de acordo com os termos da GNU General Public License como publicada pela Free Software Foundation; tanto a versão 2 da Licença, ou (a sua escolha) qualquer versão posterior. Este script é distribuído na esperança que possa ser útil, mas SEM QUALQUER GARANTIA; sem mesmo a implícita garantia de COMERCIALIZAÇÃO ou ADEQUAÇÃO A UM DETERMINADO FIM. Consulte a GNU General Public License para obter mais detalhes, localizado no arquivo `LICENSE.txt` e disponível também em:
- <https://www.gnu.org/licenses/>.
- <https://opensource.org/licenses/>.

Um especial obrigado para [ClamAV](https://www.clamav.net/) por o projeto inspiração e para as assinaturas que este script utiliza, sem o qual, o script provavelmente não existiria, ou no melhor, seria de utilidade muito limitada.

Um especial obrigado para GitHub e Bitbucket por hospedar os arquivos do projeto, e para os recursos adicionais de um número de assinaturas utilizados através do phpMussel: [PhishTank](https://www.phishtank.com/), [NLNetLabs](https://nlnetlabs.nl/), [Malware.Expert](https://malware.expert/) e outros, e um especial obrigado a todos aqueles que apoiam o projeto, a qualquer outra pessoa que eu possa ter esquecido de mencionar, e para você, por usar o script.

---


### 2. <a name="SECTION2"></a>COMO INSTALAR

#### 2.0 INSTALANDO COM COMPOSER

A maneira recomendada de instalar o phpMussel v3 é através do Composer.

Por conveniência, você pode instalar as dependências mais comuns do phpMussel por meio do repositório principal antigo do phpMussel:

`composer require phpmussel/phpmussel`

Como alternativa, você pode escolher individualmente quais dependências serão necessárias na sua implementação. É bem possível que você queira apenas dependências específicas e não precise de tudo.

Para fazer qualquer coisa com o phpMussel, você precisará da base de código principal do phpMussel:

`composer require phpmussel/core`

Fornece um recurso administrativo de front-end para o phpMussel:

`composer require phpmussel/frontend`

Fornece análise automática de carregamentos para o seu site:

`composer require phpmussel/web`

Fornece a capacidade de utilizar o phpMussel como um aplicativo interativo no modo CLI:

`composer require phpmussel/cli`

Fornece uma ponte entre o phpMussel e o PHPMailer, permitindo que o phpMussel utilize o PHPMailer para autenticação de dois fatores, notificação por email sobre carregamentos bloqueados, etc:

`composer require phpmussel/phpmailer`

Para que o phpMussel seja capaz de detectar qualquer coisa, você precisará instalar assinaturas. Não existe um pacote específico para isso. Para instalar assinaturas, consulte a próxima seção deste documento.

Como alternativa, se você não quiser usar o Composer, faça o download dos ZIPs pré-empacotados aqui:

https://github.com/phpMussel/Examples

Os ZIPs pré-empacotados incluem todas as dependências mencionadas acima, bem como todos os arquivos de assinatura padrão do phpMussel, além de alguns exemplos fornecidos sobre como usar o phpMussel em sua implementação.

#### <a name="INSTALLING_SIGNATURES"></a>2.1 INSTALANDO ASSINATURAS

As assinaturas são requeridas pela phpMussel para detectar ameaças específicas. Existem 2 métodos principais para instalar assinaturas:

1. Gerar assinaturas usando "SigTool" e instale-se manualmente.
2. Baixe as assinaturas de "phpMussel/Signatures" ou "phpMussel/Examples" e instale-se manualmente.

##### 2.1.0 Gerar assinaturas usando "SigTool" e instale-se manualmente.

*Vejo: [Documentação SigTool](https://github.com/phpMussel/SigTool#documentation).*

*Observe também: O SigTool processa apenas as assinaturas do ClamAV. Para obter assinaturas de outras fontes, como as escritas especificamente para o phpMussel, que incluem as assinaturas necessárias para detectar as amostras de teste do phpMussel, esse método precisará ser complementado por um dos outros métodos mencionados aqui.*

##### 2.1.1 Baixe as assinaturas de "phpMussel/Signatures" ou "phpMussel/Examples" e instale-se manualmente.

Primeiramente, vá para [phpMussel/Signatures](https://github.com/phpMussel/Signatures). O repositório contém vários arquivos de assinatura compactados em GZ. Baixe os arquivos que você precisa, descomprime-os, e copie-os para o diretório de assinaturas da sua instalação.

Alternativamente, faça o download do ZIP mais recente de [phpMussel/Examples](https://github.com/phpMussel/Examples). Você pode copiar/colar as assinaturas desse arquivo na sua instalação.

---


### 3. <a name="SECTION3"></a>COMO USAR

#### 3.0 CONFIGURANDO O PHPMUSSEL

Após instalar o phpMussel, você precisará de um arquivo de configuração para poder configurá-lo. Os arquivos de configuração do phpMussel podem ser formatados como arquivos INI ou YML. Se você estiver trabalhando em um dos ZIPs de exemplo, já terá dois arquivos de configuração exemplo disponíveis, `phpmussel.ini` e `phpmussel.yml`; você pode escolher um deles para trabalhar, se desejar. Se você não estiver trabalhando em um dos ZIPs de exemplo, precisará criar um novo arquivo.

Se você está satisfeito com a configuração padrão do phpMussel e não deseja alterar nada, pode usar um arquivo vazio como seu arquivo de configuração. Qualquer coisa que não seja configurada pelo seu arquivo de configuração utilizará seu padrão, portanto, você só precisará configurar algo explicitamente se desejar que ele seja diferente do seu padrão (ou seja, um arquivo de configuração vazio fará com que o phpMussel utilize toda a sua configuração padrão).

Se você quiser usar o front-end do phpMussel, poderá configurar tudo na página de configuração do front-end. Mas, desde a v3 em diante, as informações de login do front-end são armazenadas no seu arquivo de configuração, portanto, para fazer login no front-end, você precisará pelo menos configurar uma conta para fazer login e, a partir daí, você poderá fazer login e usar a página de configuração do front-end para configurar todo o resto.

Os trechos abaixo adicionarão uma nova conta ao front-end com o nome de usuário "admin" e a senha "password".

Para arquivos INI:

```INI
[user.admin]
password='$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK'
permissions='1'
```

Para arquivos YML:

```YAML
user.admin:
 password: "$2y$10$FPF5Im9MELEvF5AYuuRMSO.QKoYVpsiu1YU9aDClgrU57XtLof/dK"
 permissions: 1
```

Você pode nomear sua configuração como quiser (contanto que você mantenha sua extensão, para que o phpMussel saiba qual formato ele usa), e você pode armazená-lo onde quiser. Você pode dizer ao phpMussel onde encontrar seu arquivo de configuração, fornecendo seu caminho ao instanciar o carregador. Se nenhum caminho for fornecido, o phpMussel tentará localizá-lo no pai do diretório do vendor.

Em alguns ambientes, como o Apache, é possível colocar um ponto na frente da sua configuração para ocultá-lo e impedir o acesso do público.

Consulte a seção de configuração deste documento para obter mais informações sobre as várias diretivas de configuração disponíveis para o phpMussel.

#### 3.1 PHPMUSSEL CORE

Independentemente de como você deseja usar o phpMussel, quase todas as implementações conterão algo assim, no mínimo:

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);
```

Como os nomes dessas classes implicam, o carregador (loader) é responsável pela preparação das necessidades básicas do uso do phpMussel, e o scanner é responsável por toda a funcionalidade principal da análise.

O construtor para o carregador aceita cinco parâmetros, todos opcionais.

```PHP
public function __construct(
    string $ConfigurationPath = '',
    string $CachePath = '',
    string $QuarantinePath = '',
    string $SignaturesPath = '',
    string $VendorPath = ''
)
```

O primeiro parâmetro é o caminho completo para o seu arquivo de configuração. Quando omitido, o phpMussel procurará um arquivo de configuração chamado `phpmussel.ini` ou `phpmussel.yml`, no pai do diretório vendor.

O segundo parâmetro é o caminho para um diretório que você permite que o phpMussel use para cache e armazenamento temporário de arquivos. Quando omitido, o phpMussel tentará criar um novo diretório para usar, nomeado como `phpmussel-cache`, no pai do diretório vendor. Se você desejar especificar esse caminho, seria melhor escolher um diretório vazio, para evitar a perda indesejada de outros dados no diretório especificado.

O terceiro parâmetro é o caminho para um diretório que você permite que o phpMussel use para sua quarentena. Quando omitido, o phpMussel tentará criar um novo diretório para usar, nomeado como `phpmussel-quarentine`, no pai do diretório vendor. Se você desejar especificar esse caminho, seria melhor escolher um diretório vazio, para evitar a perda indesejada de outros dados no diretório especificado. É altamente recomendável que você impeça o acesso público ao diretório usado para quarentena.

O quarto parâmetro é o caminho para o diretório que contém os arquivos de assinatura do phpMussel. Quando omitido, o phpMussel tentará procurar os arquivos de assinatura em um diretório nomeado como `phpmussel-signatures`, no pai do diretório vendor.

O quinto parâmetro é o caminho para o diretório vendor. Nunca deve apontar para mais nada. Quando omitido, o phpMussel tentará localizar esse diretório por si mesmo. Este parâmetro é fornecido para facilitar a integração mais fácil com implementações que podem não necessariamente ter a mesma estrutura de um projeto típico do Composer.

O construtor do scanner aceita apenas um parâmetro e é obrigatório: O objeto do carregador instanciado. Como é passado por referência, o carregador deve ser instanciado para uma variável (instanciar o carregador diretamente no scanner para passar por valor não é a maneira correta de usar o phpMussel).

```PHP
public function __construct(\phpMussel\Core\Loader &$Loader)
```

#### 3.2 ANÁLISE AUTOMÁTICA DE CARREGAMENTOS DE ARQUIVOS

Para instanciar o manipulador de carregamentos:

```PHP
$Web = new \phpMussel\Web\Web($Loader, $Scanner);
```

Para analisar os carregamentos de arquivos:

```PHP
$Web->scan();
```

Opcionalmente, o phpMussel pode tentar reparar os nomes dos envios caso haja algo errado, se você quiser:

```PHP
$Web->demojibakefier();
```

Como um exemplo completo:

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

*Tentar de carregar o arquivo `ascii_standard_testfile.txt`, uma amostra benigna fornecida com o único objetivo de testar o phpMussel:*

![Screenshot](https://raw.githubusercontent.com/phpMussel/extras/master/screenshots/web-v3.0.0-alpha2.png)

#### 3.3 MODO CLI

Para instanciar o manipulador da CLI:

```PHP
$CLI = new \phpMussel\CLI\CLI($Loader, $Scanner);
```

Como um exemplo completo:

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

Para instanciar o front-end:

```PHP
$FrontEnd = new \phpMussel\FrontEnd\FrontEnd($Loader, $Scanner);
```

Como um exemplo completo:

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

#### 3.5 API DO SCANNER

Você também pode implementar a API do scanner phpMussel em outros programas e scripts, se desejar.

Como um exemplo completo:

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

A parte importante a ser observada nesse exemplo é o método `scan()`. O método `scan()` aceita dois parâmetros:

```PHP
public function scan(mixed $Files, int $Format = 0): mixed
```

O primeiro parâmetro pode ser uma string ou uma matriz e informa ao scanner o que deve ser escaneado. Pode ser uma string indicando um arquivo ou diretório específico, ou uma matriz de tais strings para especificar vários arquivos/diretórios.

Quando como uma string, deve apontar para onde os dados podem ser encontrados. Quando como uma matriz, as chaves da matriz devem indicar os nomes originais dos itens a serem escaneados, e os valores devem apontar para onde os dados podem ser encontrados.

O segundo parâmetro é um número inteiro e informa ao scanner como ele deve retornar os resultados do escaneamento.

Especifique 1 para retornar os resultados do escaneamento como uma matriz para cada item escaneado como números inteiros.

Esses números inteiros têm os seguintes significados:

Resultados | Descrição
--:|:--
-5 | Indica que a análise falhou ao concluir por outros motivos.
-4 | Indica que os dados não puderam ser analisados devido a encriptação.
-3 | Indica que problemas foram encontrados com os arquivos de assinatura do phpMussel.
-2 | Indica que dados corrompidos foram detectados durante o escaneamento, e portanto, a análise não foi concluída.
-1 | Indica que extensões ou complementos necessários pelo PHP para executar a análise estavam faltando, e portanto, a análise não foi concluída.
0 | Indica que o alvo de análise não existe, e portanto, havia nada para verificar.
1 | Indica que o alvo foi analisado e não foram detectados problemas.
2 | Indica que o alvo foi analisado e problemas foram detectados.

Especifique 2 para retornar os resultados do escaneamento como um booleano.

Resultados | Descrição
:-:|:--
`true` | Problemas foram detectados (o alvo da análise é ruim/perigoso).
`false` | Problemas não foram detectados (o alvo da análise provavelmente está bom).

Especifique 3 para retornar os resultados do escaneamento como uma matriz para cada item analisado como texto legível por humanos.

*Exemplo de saída:*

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

Especifique 4 para retornar os resultados do escaneamento como uma sequência de texto legível por humanos (como 3, mas implodiu).

*Exemplo de saída:*

```
Detected phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)! Detected phpMussel-Testfile.CoEx (coex_testfile.rtf)! Detected encrypted archive or container; Encrypted archives and containers not permitted (encrypted.zip)!
```

Especifique *qualquer outro valor* para retornar o texto formatado (como os resultados do escaneamento vistos ao usar a CLI).

*Exemplo de saída:*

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

##### Verificações parciais

Às vezes, o phpMussel não consegue verificar tudo o que um alvo contém. Isso pode acontecer quando o alvo é maior que `scannable_threshold`, quando o conteúdo de um arquivo compactado ou arquivo de armazenamento é cortado em um dos limites aplicados ao descompactá-lo (como `max_decompressed_entry_size` e `max_decompressed_total_size`), ou quando um arquivo de armazenamento ou documento está criptografado e `block_encrypted_archives` está desativado. Nesses casos, o alvo não é bloqueado, e o que pôde ser verificado é relatado como sem problemas. Para distinguir entre "nenhum problema encontrado" e "nenhum problema encontrado, mas nem tudo pôde ser verificado", o scanner mantém um registro desses alvos:

- `$Scanner->wasPartial()` retorna `true` quando qualquer alvo na verificação mais recente só pôde ser verificado parcialmente.
- `$Loader->ScanResultsPartial` é um array dos alvos que foram verificados apenas parcialmente. Suas chaves são os nomes dos alvos (como usados nos resultados da verificação), e seus valores são arrays dos motivos: `scannable_threshold` (o limite de tamanho para dados verificáveis), `decompression_limit` (a descompactação foi cortada), `archive_limit` (o conteúdo de um arquivo de armazenamento foi cortado) ou `encrypted` (o conteúdo estava criptografado).
- O texto formatado retornado para alvos sem problemas (por exemplo, a saída ao usar o modo CLI) diz "No problems found, but the scan was only partial." em vez de "No problems found."

Os outros formatos de retorno (inteiros, booleanos e texto sem formatação) não são afetados.

*Veja também: [Como acessar detalhes específicos sobre os arquivos quando eles são escaneados?](#user-content-SCAN_DEBUGGING)*

#### 3.6 AUTENTICAÇÃO DE DOIS FATORES

É possível tornar o front-end mais seguro ativando a autenticação de dois fatores ("2FA"). Ao fazer login numa conta ativada para 2FA, um e-mail é enviado para o endereço de e-mail associado a essa conta. Este e-mail contém um "código 2FA", que o usuário deve inserir, além do nome de usuário e da senha, para poder fazer login usando essa conta. Isso significa que a obtenção de uma senha de conta não seria suficiente para que qualquer hacker ou atacante em potencial pudesse fazer login nessa conta, já que eles também precisam ter acesso ao endereço de e-mail associado a essa conta para poder receber e utilizar o código 2FA associado à sessão, assim tornando assim o front-end mais seguro.

Depois de instalar o PHPMailer, você precisará preencher as diretivas de configuração do PHPMailer por meio da página de configuração para phpMussel ou do arquivo de configuração. Mais informações sobre essas diretivas de configuração estão incluídas na seção de configuração deste documento. Depois de preencher as diretivas de configuração do PHPMailer, defina `enable_two_factor` para `true`. A autenticação de dois fatores agora deve estar ativada.

Em seguida, você precisará associar um endereço de e-mail a uma conta para que o phpMussel saiba para onde enviar códigos 2FA ao fazer login com essa conta. Para fazer isso, use o endereço de e-mail como o nome de usuário da conta (como `foo@bar.tld`), ou incluir o endereço de e-mail como parte do nome de usuário da mesma forma que você faria ao enviar um e-mail normalmente (como `Foo Bar <foo@bar.tld>`).

---


### 4. <a name="SECTION4"></a>ESTENDENDO O PHPMUSSEL

O phpMussel é projetado com extensibilidade em mente. Solicitações pull a qualquer um dos repositórios da organização phpMussel e [contribuições](https://github.com/phpMussel/.github/blob/master/CONTRIBUTING.md) em geral são sempre bem-vindas. Além disso, se você precisar modificar ou estender o phpMussel de maneiras que não sejam adequadas para contribuir com esses repositórios específicos, isso é definitivamente possível (por exemplo, para modificações ou extensões específicas para sua implementação específica, que não podem ser publicados devido a necessidades de confidencialidade ou privacidade em sua organização, ou que podem ser publicados preferencialmente em seu próprio repositório, como plugins e novos pacotes Composer que requerem phpMussel).

Desde a v3, todas as funcionalidades do phpMussel existem como classes, o que significa que em alguns casos, os mecanismos de [herança de objetos](https://www.php.net/manual/pt_BR/language.oop5.inheritance.php) fornecidos pelo PHP podem ser uma maneira fácil e apropriada de estender o phpMussel.

phpMussel também fornece seus próprios mecanismos de extensibilidade. Antes da v3, o mecanismo preferido era o sistema de plugins integrado para phpMussel. Desde a v3, o mecanismo preferido é o orquestrador de eventos.

O código padrão para estender o phpMussel e escrever novos plug-ins está publicamente disponível no [repositório de código padrão](https://github.com/phpMussel/plugin-boilerplates). Também está incluída uma lista de [todos os eventos atualmente suportados](https://github.com/phpMussel/plugin-boilerplates/tree/master/boilerplate-v3#currently-supported-events) e instruções mais detalhadas sobre como usar o código padrão.

Você notará que a estrutura do código padrão da v3 é idêntica à estrutura dos vários repositórios do phpMussel v3 na organização phpMussel. Aquilo não é uma coincidência. Sempre que possível, eu recomendaria utilizar o código padrão da v3 para fins de extensibilidade e princípios de design semelhantes aos do phpMussel v3. Se você optar por publicar sua nova extensão ou plugin, você pode integrar o suporte do Composer para ele, e então deve ser teoricamente possível que outros utilizem sua extensão ou plugin exatamente da mesma maneira que o phpMussel v3, simplesmente exigindo-o junto com suas outras dependências do Composer e aplicando quaisquer manipuladores de eventos necessários em sua implementação. (Claro, não se esqueça de incluir instruções com suas publicações, para que outros saibam sobre quaisquer manipuladores de eventos necessários que possam existir, e qualquer outra informação que possa ser necessária para a instalação correta e utilização de sua publicação).

---


### 5. <a name="SECTION5"></a>OPÇÕES DE CONFIGURAÇÃO

O seguinte é uma lista das diretivas de configuração aceitas pelo phpMussel, juntamente com uma descrição de sua propósito e função.

```
Configuração (v3)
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

#### "core" (Categoria)
Configuração geral (quaisquer diretivas de configuração básicas que não pertençam a outras categorias).

##### "scan_log" `[string]`
- Nome do arquivo para registrar todos os resultados do escaneamentos. Especifique um nome de arquivo, ou deixe branco para desativar.

Dica útil: Você pode anexar informações de data/hora aos nomes dos arquivos de log usando espaços reservados de formato de hora. Os espaços reservados para formato de hora disponíveis são exibidos em <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "scan_log_serialized" `[string]`
- Nome do arquivo para registrar todos os resultados do escaneamentos (formato é serializado). Especifique um nome de arquivo, ou deixe branco para desativar.

Dica útil: Você pode anexar informações de data/hora aos nomes dos arquivos de log usando espaços reservados de formato de hora. Os espaços reservados para formato de hora disponíveis são exibidos em <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "error_log" `[string]`
- Um arquivo para registrar erros detectados que não são fatais. Especifique um nome de arquivo, ou deixe em branco para desativar.

Dica útil: Você pode anexar informações de data/hora aos nomes dos arquivos de log usando espaços reservados de formato de hora. Os espaços reservados para formato de hora disponíveis são exibidos em <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "outbound_request_log" `[string]`
- Um arquivo para registrar os resultados de quaisquer solicitações de saída. Especifique o nome de um arquivo, ou deixe em branco para desativar.

Dica útil: Você pode anexar informações de data/hora aos nomes dos arquivos de log usando espaços reservados de formato de hora. Os espaços reservados para formato de hora disponíveis são exibidos em <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "truncate" `[string]`
- Truncar arquivos de log quando atingem um determinado tamanho? Valor é o tamanho máximo em B/KB/MB/GB/TB que um arquivo de log pode crescer antes de ser truncado. O valor padrão de 0KB desativa o truncamento (arquivos de log podem crescer indefinidamente). Nota: Aplica-se a arquivos de log individuais! O tamanho dos arquivos de log não é considerado coletivamente.

##### "log_rotation_limit" `[int]`
- A rotação de log limita o número de arquivos de log que devem existir a qualquer momento. Quando novos arquivos de log são criados, se o número total de arquivos de log exceder o limite especificado, a ação especificada será executada. Você pode especificar o limite desejado aqui. Um valor de 0 desativará a rotação de log.

##### "log_rotation_action" `[string]`
- A rotação de log limita o número de arquivos de log que devem existir a qualquer momento. Quando novos arquivos de log são criados, se o número total de arquivos de log exceder o limite especificado, a ação especificada será executada. Você pode especificar a ação desejada aqui.

```
log_rotation_action
├─Delete ("Excluir os arquivos de log mais antigos, até que o limite deixe de ser excedido.")
└─Archive ("Primeiro arquivar e depois excluir os arquivos de log mais antigos, até que o limite deixe de ser excedido.")
```

##### "timezone" `[string]`
- Isso serve para especificar o fuso horário a ser usado (por exemplo, Africa/Cairo, America/New_York, Asia/Tokyo, Australia/Perth, Europe/Berlin, Pacific/Guam, etc.). Especifique "SYSTEM" para permitir que o PHP lide com isso automaticamente.

```
timezone
├─SYSTEM ("Usar o fuso horário padrão do sistema.")
├─UTC ("UTC")
└─…Outros
```

##### "time_offset" `[int]`
- Deslocamento do fuso horário em minutos.

##### "time_format" `[string]`
- O formato de notação de data/tempo utilizado pelo phpMussel. Opções adicionais podem ser adicionadas mediante solicitação.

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
└─…Outros
```

__*Espaço reservado – Explicação – Exemplo baseado em 2024-04-30T18:27:49+08:00.*__<br />
`{yyyy}` – O ano – Por exemplo, 2024.<br />
`{yy}` – O ano abreviado – Por exemplo, 24.<br />
`{Mon}` – O nome abreviado do mês (em inglês) – Por exemplo, Apr.<br />
`{mm}` – O mês com zeros à esquerda – Por exemplo, 04.<br />
`{m}` – O mês – Por exemplo, 4.<br />
`{Day}` – O nome abreviado do dia (em inglês) – Por exemplo, Tue.<br />
`{dd}` – O dia com zeros à esquerda – Por exemplo, 30.<br />
`{d}` – O dia – Por exemplo, 30.<br />
`{hh}` – A hora com zeros à esquerda (usa o formato de 24 horas) – Por exemplo, 18.<br />
`{h}` – A hora (usa o formato de 24 horas) – Por exemplo, 18.<br />
`{ii}` – O minuto com zeros à esquerda – Por exemplo, 27.<br />
`{i}` – O minuto – Por exemplo, 27.<br />
`{ss}` – O segundo com zeros à esquerda – Por exemplo, 49.<br />
`{s}` – O segundo – Por exemplo, 49.<br />
`{tz}` – O fuso horário (sem dois pontos) – Por exemplo, +0800.<br />
`{t:z}` – O fuso horário (com dois pontos) – Por exemplo, +08:00.

##### "ipaddr" `[string]`
- Onde encontrar o endereço IP das solicitações recebidas? Útil para serviços como o Cloudflare. Padrão = REMOTE_ADDR. ATENÇÃO: Não altere isso, a menos que compreenda as consequências.

```
ipaddr
├─HTTP_INCAP_CLIENT_IP ("HTTP_INCAP_CLIENT_IP (Incapsula)")
├─HTTP_CF_CONNECTING_IP ("HTTP_CF_CONNECTING_IP (Cloudflare)")
├─CF-Connecting-IP ("CF-Connecting-IP (Cloudflare)")
├─HTTP_X_FORWARDED_FOR ("HTTP_X_FORWARDED_FOR (Cloudbric)")
├─X-Forwarded-For ("X-Forwarded-For (Squid)")
├─Forwarded ("Forwarded")
├─REMOTE_ADDR ("REMOTE_ADDR (Padrão)")
└─…Outros
```

Veja também:
- [NGINX Reverse Proxy](https://docs.nginx.com/nginx/admin-guide/web-server/reverse-proxy/)
- [Squid forwarded_for configuration directive](https://www.squid-cache.org/Doc/config/forwarded_for/)
- [Forwarded - HTTP \| MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Forwarded)

##### "delete_on_sight" `[bool]`
- Ativar esta opção instrui o script a tentar excluir imediatamente qualquer arquivo de carregamento sinalizado que corresponda a algum critério de detecção, seja por assinaturas ou de outra forma. Arquivos considerados "limpos" não serão tocados. No caso de arquivos compactados, todo o conteúdo será excluído (independentemente de o arquivo problemático ser apenas um entre vários contidos no compactado). Para o caso da análise de carregamentos de arquivos, normalmente não é necessário ativar essa opção, pois o PHP costuma purgar automaticamente os conteúdos de seu cache ao final da execução, ou seja, em geral ele já exclui todos os arquivos enviados ao servidor por meio dele, salvo se tiverem sido movidos, copiados ou excluídos antes. Esta diretiva foi adicionada como medida extra de segurança para quem tem cópias do PHP que nem sempre se comportam como esperado. False = Após a análise, deixar o arquivo em paz [Padrão]; True = Após a análise, se não estiver limpo, excluir imediatamente.

##### "lang" `[string]`
- Especificar o idioma padrão do phpMussel.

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
- Detectar automaticamente o idioma conforme HTTP_ACCEPT_LANGUAGE sempre que possível? True = Sim [Padrão]; False = Não.

##### "scan_cache_expiry" `[int]`
- Por quanto tempo deve phpMussel cache os resultados do escaneamento? O valor é o número de segundos para armazenar em cache os resultados do escaneamento para. O padrão é 21600 segundo (6 horas); Um valor de 0 irá desativar o cache os resultados do escaneamento.

##### "maintenance_mode" `[bool]`
- Ativar o modo de manutenção? True = Sim; False = Não [Padrão]. Desativa tudo além do front-end. Às vezes útil para quando atualiza seu CMS, frameworks, etc.

##### "statistics" `[bool]`
- Monitorar as estatísticas de uso do phpMussel? True = Sim; False = Não [Padrão].

##### "hide_version" `[bool]`
- Ocultar informações de versão dos logs e da saída das páginas? True = Sim; False = Não [Padrão].

##### "disabled_channels" `[string]`
- Isso pode ser usado para impedir que o phpMussel use canais específicos ao enviar solicitações.

```
disabled_channels
├─GitHub ("GitHub")
├─BitBucket ("BitBucket")
├─VirusTotal_HTTPS ("VirusTotal (HTTPS)")
└─VirusTotal_HTTP ("VirusTotal (HTTP)")
```

##### "request_proxy" `[string]`
- Se você quiser que as solicitações de saída sejam enviadas por meio de um proxy, especifique esse proxy aqui. Caso contrário, deixe em branco.

##### "request_proxyauth" `[string]`
- Se estiver enviando solicitações de saída por meio de um proxy e se esse proxy exigir um nome de usuário e uma senha, especifique esse nome de usuário e senha aqui (por exemplo, `user:pass`). Caso contrário, deixe em branco.

##### "default_timeout" `[int]`
- Tempo limite padrão a ser usado para solicitações externas? Padrão = 12 segundos.

#### "signatures" (Categoria)
Configuração para assinaturas, arquivos de assinaturas, etc.

##### "active" `[string]`
- Uma lista dos arquivos de assinaturas ativos, delimitados por vírgulas. Nota: Arquivos de assinatura devem ser instalados primeiro, antes de você poder ativá-los. Para que os arquivos de teste funcionem corretamente, os arquivos de assinatura devem ser instalados e ativados.

##### "fail_silently" `[bool]`
- O phpMussel deve relatar quando os assinaturas arquivos estão perdido ou corrompido? Se `fail_silently` está desativado, perdidos e corrompidos arquivos serão relatado durante análise, e se `fail_silently` está ativado, perdidos e corrompidos arquivos serão ignoradas, com a análise relatando por estes arquivos em que não há problemas. Isso geralmente deve ser deixado sozinho a menos que você está experimentando PHP falhas ou semelhantes problemas. False = Desativado; True = Ativado [Padrão].

##### "fail_extensions_silently" `[bool]`
- O phpMussel deve relatar quando extensões não estão disponíveis? Se `fail_extensions_silently` está desativado, extensões indisponíveis serão relatado durante análise, e se `fail_extensions_silently` está ativado, extensões indisponíveis serão ignoradas, com a análise relatando por estes arquivos em que não há problemas. Desativando dessa diretiva pode potencialmente aumentar a sua segurança, mas também pode levar a um aumento de falsos positivos. False = Desativado; True = Ativado [Padrão].

##### "detect_adware" `[bool]`
- O phpMussel deve usar assinaturas para detectar adware? False = Não; True = Sim [Padrão].

##### "detect_joke_hoax" `[bool]`
- O phpMussel deve usar assinaturas para detectar piada/engano malwares/vírus? False = Não; True = Sim [Padrão].

##### "detect_pua_pup" `[bool]`
- O phpMussel deve usar assinaturas para detectar PUAs/PUPs? False = Não; True = Sim [Padrão].

##### "detect_packer_packed" `[bool]`
- O phpMussel deve usar assinaturas para detectar embaladores e dados embaladas? False = Não; True = Sim [Padrão].

##### "detect_shell" `[bool]`
- O phpMussel deve usar assinaturas para detectar shell scripts? False = Não; True = Sim [Padrão].

##### "detect_deface" `[bool]`
- O phpMussel deve usar assinaturas para detectar vandalismo e vândalos? False = Não; True = Sim [Padrão].

##### "detect_encryption" `[bool]`
- O phpMussel deve detectar e bloquear arquivos criptografados? False = Não; True = Sim [Padrão].

##### "heuristic_threshold" `[int]`
- Existem assinaturas específicas de phpMussel para identificando suspeitas e qualidades potencialmente maliciosos dos arquivos que estão sendo carregados sem por si só identificando aqueles arquivos que estão sendo carregados especificamente como sendo maliciosos. Este "threshold" (limiar) valor instrui phpMussel o que o total máximo peso de suspeitas e qualidades potencialmente maliciosos dos arquivos que estão sendo carregados que é permitida é antes que esses arquivos devem ser sinalizada como maliciosos. A definição de peso neste contexto é o número total de suspeitas e qualidades potencialmente maliciosos identificado. Por padrão, este valor será definido como 3. Um menor valor geralmente resultará numa maior ocorrência de falsos positivos mas um maior número de arquivos maliciosos sendo sinalizado, enquanto um maior valor geralmente resultará numa menor ocorrência de falsos positivos mas um menor número de arquivos maliciosos sendo sinalizado. É geralmente melhor a deixar esse valor em seu padrão a menos que você está enfrentando problemas relacionados a ela.

#### "files" (Categoria)
Os detalhes de como lidar com arquivos durante o escaneamento.

##### "filesize_limit" `[string]`
- Arquivo tamanho limit. Em KB. 65536 = 64MB [Padrão] 0 = Não limite (sempre greylisted), qualquer (positivo) numérico valor aceite. Isso pode ser útil quando sua PHP configuração limita a quantidade de memória que um processo pode ocupar ou se sua PHP configuração limita o arquivo tamanho de carregamentos.

##### "filesize_response" `[bool]`
- Que fazer com arquivos que excedam o limite de arquivo tamanho (se existir). False = Whitelist; True = Blacklist [Padrão].

##### "filetype_whitelist" `[string]`
- Whitelist:

__Como isso funciona.__ Se seu sistema só permite certos tipos de arquivos sejam carregado, ou se seu sistema explicitamente nega certos tipos de arquivos, especificando esses tipos de arquivos no whitelists, blacklists, e greylists pode aumentar a velocidado em que a análise é realizada através de permitindo o script para ignorar certos tipos de arquivos. O formato é CSV (Valores Separados Por Virgula).

__Ordem lógica de processamento.__ Se o tipo de arquivo está na whitelist, não escanear e não bloqueia o arquivo, e não escanear o arquivo contra o blacklist ou greylist. Se o tipo de arquivo está na blacklist, não escanear o arquivo, mas bloqueá-lo de qualquer maneira, e não escanear o arquivo contra o greylist. Se o greylist está vazia ou se o greylist não está vazia e o tipo de arquivo é no greylist, escanear o arquivo como por normal e determinar se a bloqueá-lo com base nos resultados do escaneamento, mas se o greylist não está vazia e o tipo de arquivo não é no greylist, tratar o arquivo da mesma maneira como está na blacklist, portanto não verificá-lo, mas bloqueá-lo de qualquer maneira.

##### "filetype_blacklist" `[string]`
- Blacklist:

__Como isso funciona.__ Se seu sistema só permite certos tipos de arquivos sejam carregado, ou se seu sistema explicitamente nega certos tipos de arquivos, especificando esses tipos de arquivos no whitelists, blacklists, e greylists pode aumentar a velocidado em que a análise é realizada através de permitindo o script para ignorar certos tipos de arquivos. O formato é CSV (Valores Separados Por Virgula).

__Ordem lógica de processamento.__ Se o tipo de arquivo está na whitelist, não escanear e não bloqueia o arquivo, e não escanear o arquivo contra o blacklist ou greylist. Se o tipo de arquivo está na blacklist, não escanear o arquivo, mas bloqueá-lo de qualquer maneira, e não escanear o arquivo contra o greylist. Se o greylist está vazia ou se o greylist não está vazia e o tipo de arquivo é no greylist, escanear o arquivo como por normal e determinar se a bloqueá-lo com base nos resultados do escaneamento, mas se o greylist não está vazia e o tipo de arquivo não é no greylist, tratar o arquivo da mesma maneira como está na blacklist, portanto não verificá-lo, mas bloqueá-lo de qualquer maneira.

##### "filetype_greylist" `[string]`
- Greylist:

__Como isso funciona.__ Se seu sistema só permite certos tipos de arquivos sejam carregado, ou se seu sistema explicitamente nega certos tipos de arquivos, especificando esses tipos de arquivos no whitelists, blacklists, e greylists pode aumentar a velocidado em que a análise é realizada através de permitindo o script para ignorar certos tipos de arquivos. O formato é CSV (Valores Separados Por Virgula).

__Ordem lógica de processamento.__ Se o tipo de arquivo está na whitelist, não escanear e não bloqueia o arquivo, e não escanear o arquivo contra o blacklist ou greylist. Se o tipo de arquivo está na blacklist, não escanear o arquivo, mas bloqueá-lo de qualquer maneira, e não escanear o arquivo contra o greylist. Se o greylist está vazia ou se o greylist não está vazia e o tipo de arquivo é no greylist, escanear o arquivo como por normal e determinar se a bloqueá-lo com base nos resultados do escaneamento, mas se o greylist não está vazia e o tipo de arquivo não é no greylist, tratar o arquivo da mesma maneira como está na blacklist, portanto não verificá-lo, mas bloqueá-lo de qualquer maneira.

##### "check_archives" `[bool]`
- Tentativa de escanear os conteúdos dos compactados arquivos? False = Não (Não escanear); True = Sim (Escanear) [Padrão]. Suportados: 7Z/7ZIP, AAR, APK, AR/DEB, BZ/BZIP2, CAB, EAR, GZ/GZIP, ISO, JAR, LHA/LZH, LZF, LZMA, PHAR, RAR, TAR, TBZ, TGZ, TXZ, TZST, WAR, XZ, Z, ZIP, ZSTD.

##### "filesize_archives" `[bool]`
- Herdar o arquivo tamanho blacklist/whitelist para o conteúdo de compactados arquivos? False = Não (greylist tudo); True = Sim [Padrão].

##### "filetype_archives" `[bool]`
- Herdar o arquivo tipo blacklist/whitelist para o conteúdo de compactados arquivos? False = Não (greylist tudo) [Padrão]; True = Sim.

##### "max_recursion" `[int]`
- Máxima recursão profundidade limite por compactados arquivos. Padrão = 3.

##### "block_encrypted_archives" `[bool]`
- Detectar e bloquear arquivos compactados criptografados e outros contêineres criptografados (como documentos PDF e documentos do Microsoft Office protegidos por senha)? Porque phpMussel não é capaz de analisar o conteúdo de arquivos compactados e contêineres criptografados, é possível que a criptografia pode ser empregado por um atacante como meio de tentar contornar phpMussel, analisadores antivírus e outras dessas protecções. Bloqueá-los poderia ajudar a reduzir tais riscos. Quando não estão bloqueados, a escaneamento é registrada como apenas parcial. False = Não; True = Sim [Padrão].

##### "max_files_in_archives" `[int]`
- Número máximo de arquivos a serem analisados dentro dos arquivos antes de abortar o escaneamento. Padrão = 0 (nenhum máximo).

##### "max_decompressed_entry_size" `[string]`
- Tamanho máximo que qualquer elemento de conteúdo pode atingir após ser descompactado ou decodificado quando phpMussel escanear arquivos comprimidos (como GZ, BZ, XZ, Zstandard, LZMA, Z e LZF), os arquivos contidos em arquivos compactados (como ZIP, RAR, 7Z, CAB, ISO, LHA, PHAR e AR), bem como do conteúdo de documentos PDF e arquivos compostos OLE (como documentos de versões anteriores do Microsoft Office). Arquivos TAR não são afetados, pois seu conteúdo não é compactado. O conteúdo que exceder esse tamanho é cortado nesse limite. Padrão = 32MB. Um valor igual ou inferior a zero restaura o padrão (deliberadamente, não existe uma configuração para "sem limite", pois isso deixaria o phpMussel exposto a "bombas de descompactado"). Escaneamento exige uma quantidade de memória várias vezes superior à dos dados que estão sendo analisados, portanto, assim como a diretiva scannable_threshold, esse valor não deve ultrapassar aproximadamente um quinto da memória alocada ao PHP (phpMussel reduz o limite automaticamente quando PHP dispõe de pouca memória). Este valor não deve ser superior ao limite de tamanho total.

##### "max_decompressed_total_size" `[string]`
- Tamanho máximo combinado que todo o conteúdo extraído de um único arquivo (como ZIP, RAR, 7Z, CAB, ISO, LHA, PHAR ou AR), documento PDF ou arquivo composto OLE (como um documento antigo do Microsoft Office) pode atingir após ser descompactado ou decodificado quando phpMussel examina o conteúdo desse arquivo. Assim que esse tamanho é atingido, nenhum conteúdo adicional é extraído. Padrão = 128MB. Um valor igual ou inferior a zero restaura o padrão. Esta diretiva existe para impedir que um arquivo pequeno consuma memória em excesso ao ser decodificado. Assim como o limite de tamanho de entrada, ele é reduzido automaticamente quando o PHP dispõe de pouca memória.

##### "chameleon_from_php" `[bool]`
- Olha por PHP header em arquivos que são não PHP arquivos nem reconhecidos compactados arquivos. False = Inativo; True = Ativo.

##### "can_contain_php_file_extensions" `[string]`
- Uma lista de extensões de arquivos com permissão para conter código PHP, separadas por vírgulas. Se a detecção de ataques de camaleão PHP estiver ativada, os arquivos que contêm código PHP, que possuem extensões que não estão nesta lista, serão detectados como ataques de camaleão PHP.

##### "chameleon_from_exe" `[bool]`
- Olha por executável headers em arquivos que são não executáveis nem reconhecidos compactados arquivos e por executáveis cujos headers estão incorretas. False = Inativo; True = Ativo.

##### "chameleon_to_archive" `[bool]`
- Detectar headers incorretas em arquivos compactados. Suportados: 7Z/7ZIP, AAR, APK, AR/DEB, BZ/BZIP2, CAB, EAR, GZ/GZIP, JAR, LHA/LZH, LZ4, LZIP, RAR, TBZ, TGZ, TXZ, TZST, WAR, XZ, ZIP, ZSTD. False = Inativo; True = Ativo.

##### "chameleon_to_doc" `[bool]`
- Olha por office documentos cujos headers estão incorretas. Suportados: DOC, DOCM, DOCX, DOT, DOTM, DOTX, ODF, ODG, ODP, ODS, ODT, OTG, OTP, OTS, OTT, POT, POTM, POTX, PPA, PPAM, PPS, PPSM, PPSX, PPT, PPTM, PPTX, SLDM, SLDX, WIZ, XLA, XLAM, XLM, XLS, XLSB, XLSM, XLSX, XLT, XLTM, XLTX, XLW. False = Inativo; True = Ativo.

##### "chameleon_to_img" `[bool]`
- Olha por imagens cujos headers estão incorretas. Suportados: BMP, DIB, PNG, GIF, JPEG, JPG, XCF, PSD, PDD, WEBP. False = Inativo; True = Ativo.

##### "chameleon_to_pdf" `[bool]`
- Olha por PDF arquivos cujos headers estão incorretas. False = Inativo; True = Ativo.

##### "archive_file_extensions" `[string]`
- Reconhecidos arquivos extensões (formato é CSV; só deve adicionar ou remover quando problemas ocorrem; desnecessariamente removendo pode causar falso-positivos para aparecer por compactados arquivos, enquanto desnecessariamente adicionando será essencialmente whitelist o que você está adicionando contra ataque específica detecção; modificar com cautela; Também notar que este não tem efeito em qual compactados arquivos podem e não podem ser analisados no escopo de conteúdo). A lista, como é padrão, é do formatos utilizados mais comumente através da maioria dos sistemas e CMS, mas intencionalmente não é necessariamente abrangente.

##### "block_control_characters" `[bool]`
- Bloquear todos os arquivos que contenham quaisquer caracteres de controle, exceto linha quebras? Se você está __*APENAS*__ carregando simple texto, então você pode ativar essa opção para fornecer alguma adicional proteção para seu sistema. Mas, se você carregar qualquer coisa que não seja de texto simples, ativando isso pode resultar em falso positivos. False = Não bloquear [Padrão]; True = Bloquear.

##### "corrupted_exe" `[bool]`
- Corrompidos arquivos e erros de análise. False = Ignorar; True = Bloquear [Padrão]. Detectar e bloquear potencialmente corrompidos PE (Portátil Executável) arquivos? Frequentemente (mas não sempre), quando certos aspectos de um PE arquivo é corrompido ou não pode ser analisado corretamente, essa pode ser indicativo de uma viral infecção. Os processos utilizados pela maioria dos antivírus programas para detectar vírus em PE arquivos requerem analisando os arquivos de certas maneiras, que, se o programador de um vírus é consciente de, especificamente irá tentar impedir, a fim de permitir seu vírus para permanecer não detectado.

##### "decode_threshold" `[string]`
- Opcional limitação para o comprimento dos dados para que dentro de decodificar comandos devem ser detectados (em caso de existirem quaisquer notável problemas de desempenho enquanto analisando). Padrão = 512KB. Zero ou nulo valor desativa o limitação (removendo qualquer limitação baseado em tamanho do arquivo).

##### "scannable_threshold" `[string]`
- Opcional limitação para o comprimento dos dados brutos para que phpMussel é permitido a ler e analisar (em caso de existirem quaisquer notável problemas de desempenho enquanto analisando). Padrão = 32MB. Zero ou nulo valor desativa o limitação. Em geral, esse valor não deve ser menor que o tamanho médio dos carregamentos que você quer e espera para receber no seu servidor ou website, não deve ser mais que o filesize_limit diretivo, e não deve ser menor que aproximadamente um quinto do total permissível memória alocação concedido para PHP através do "php.ini" configuração arquivo. Esta diretiva existe para tentar impedir phpMussel de usando demais memória (que seria impedir-lo de ser capaz de analisando arquivos acima de um certo tamanho com sucesso).

##### "allow_leading_trailing_dots" `[bool]`
- Permitir pontos iniciais e finais em nomes de arquivos? Às vezes, isso pode ser usado para ocultar arquivos, ou enganar alguns sistemas para permitir a passagem de diretórios. False = Não permitir [Padrão]. True = Permitir.

##### "block_macros" `[bool]`
- Tente bloquear todos os arquivos que contenham macros? Alguns tipos de documentos e planilhas podem conter macros executáveis, fornecendo assim um perigoso vetor potencial de malware. False = Não bloquear [Padrão]; True = Bloquear.

##### "only_allow_images" `[bool]`
- Quando definido como true, todos os arquivos encontrados pelo scanner que não são imagens serão sinalizados imediatamente, sem serem analisados. Isso pode ajudar a reduzir o tempo necessário para concluir uma análise em alguns casos. Defina como false por padrão.

##### "entropy_limit" `[float]`
- O limite de entropia para assinaturas que usam dados normalizados (o padrão é 7.7). Neste contexto, entropia é definida como a entropia de Shannon do conteúdo do arquivo que está sendo escaneado. Quando tanto o limite de entropia quanto o limite de tamanho do arquivo de entropia forem excedidos, para reduzir o risco de falsos positivos, algumas assinaturas que usam dados normalizados serão ignoradas.

##### "entropy_filesize_limit" `[string]`
- O limite de tamanho do arquivo de entropia para assinaturas que usam dados normalizados (o padrão é 256KB). Quando tanto o limite de entropia quanto o limite de tamanho do arquivo de entropia forem excedidos, para reduzir o risco de falsos positivos, algumas assinaturas que usam dados normalizados serão ignoradas.

#### "quarantine" (Categoria)
Configuração para a quarentena.

##### "quarantine_key" `[string]`
- O phpMussel pode colocar em quarentena os carregamentos de arquivos bloqueados, se isso é algo que você quer que ele faça. Casuais usuários de phpMussel de que simplesmente desejam proteger seus sites ou hospedagem sem ter qualquer interesse em profundamente analisando qualquer marcados tentados arquivos carregamentos deve deixar esta funcionalidade desativada, mas qualquer usuário interessado em mais profundamente analisando marcados tentados arquivos carregamentos para pesquisa de malware ou de semelhante tais coisas deve ativada essa funcionalidade. Quarentena de marcados tentados arquivos carregamentos às vezes pode também ajudar em depuração de falso-positivos, se isso é algo que ocorre com frequência para você. Por desativar a funcionalidade de quarentena, simplesmente deixar a diretiva `quarantine_key` vazio, ou apagar o conteúdo do diretivo, se ele não está já vazio. Por ativar a funcionalidade de quarentena, introduzir algum valor no diretiva. O `quarantine_key` é um importante segurança característica do quarentena funcionalidade necessária como um meio de prevenir a funcionalidade de quarentena de ser explorada por potenciais atacantes e como meio de evitar qualquer potencial execução de dados armazenados dentro da quarentena. O `quarantine_key` devem ser tratados da mesma maneira como suas senhas: O mais longo o mais melhor, e guardá-lo com força. Por melhor efeito, usar em conjunto com `delete_on_sight`.

##### "quarantine_max_filesize" `[string]`
- O máximo permitido tamanho do arquivos serem colocados em quarentena. Arquivos maiores que este valor NÃO serão colocados em quarentena. Esta diretiva é importante como um meio de torná-lo mais difícil por qualquer potenciais atacante para inundar sua quarentena com indesejados dados potencialmente causando excesso uso de dados no seu hospedagem serviço. Padrão = 2MB.

##### "quarantine_max_usage" `[string]`
- O uso máximo de memória permitido através do quarentena. Se o total de memória utilizada pelo quarentena atingir este valor, os mais antigos arquivos em quarentena serão apagados até que a total memória utilizada já não atinge este valor. Esta diretiva é importante como um meio de torná-lo mais difícil por qualquer potenciais atacante para inundar sua quarentena com indesejados dados potencialmente causando excesso uso de dados no seu hospedagem serviço. Padrão = 64MB.

##### "quarantine_max_files" `[int]`
- O número máximo de arquivos que podem existir na quarentena. Quando novos arquivos são adicionados à quarentena, se esse número for excedido, os arquivos antigos serão excluídos até que o restante não exceda mais esse número. Padrão = 100.

#### "virustotal" (Categoria)
Configuração para integração do Virus Total.

##### "vt_public_api_key" `[string]`
- Opcionalmente, phpMussel é capaz de verificar os arquivos usando o Virus Total API como uma maneira de fornecer um nível de proteção muito maior contra vírus, trojans, malware e outras ameaças. Por padrão, verificação de arquivos usando o Virus Total API está desativado. Para ativá-lo, um Virus Total API chave é necessária. Devido ao benefício significativo que isso poderia fornecer a você, é algo que eu recomendo ativar. Esteja ciente, porém, que para usar o Virus Total API, você __*DEVE*__ concordar com seus Termos de Uso e você __*DEVE*__ aderir a todas as orientações conforme descrito pelo da Virus Total documentação! Você NÃO tem permissão para usar este recurso de integração EXCETO SE: Você leu e concorda com os Termos de Uso da Virus Total e sua API. Você leu e você compreender, no mínimo, o preâmbulo da Virus Total Pública API documentação (tudo depois "VirusTotal Public API v2.0" mas antes "Contents").

Veja também:
- [Terms of Service](https://www.virustotal.com/en/about/terms-of-service/)
- [Getting started](https://developers.virustotal.com/reference)

##### "vt_suspicion_level" `[int]`
- Por padrão, phpMussel restringirá os arquivos que são verificado usando o Virus Total API a esses arquivos que considera "suspeito". Opcionalmente, você pode ajustar essa restrição via alterando o valor ao `vt_suspicion_level` diretiva.

```
vt_suspicion_level
├─0 ("Analisar apenas arquivos com peso heurístico."): Arquivos serão analisados apenas se incorrerem em algum peso heurístico. O
│ peso heurístico pode ser incorrido por meio de assinaturas destinadas a
│ capturar impressões digitais comuns associadas a possíveis infecções que
│ não garantem necessariamente a infecção. A pesquisa, nesses casos, pode
│ servir para fornecer uma segunda opinião para resultados que justificam a
│ suspeita, mas não fornecem nenhuma certeza.
├─1 ("Analisar arquivos com peso heurístico, arquivos executáveis, e arquivos potencialmente contendo dados executáveis."): Exemplos de arquivos executáveis, e arquivos potencialmente contendo dados
│ executáveis, incluem arquivos Windows PE, arquivos Linux ELF, arquivos
│ Mach-O, arquivos DOCX, arquivos ZIP, etc.
└─2 (Analisar todos os arquivos.)
```

##### "vt_weighting" `[int]`
- O phpMussel deve aplicar os resultados de analisando usando o Virus Total API como detecções ou como detecção ponderação? Esta diretiva existe, porque, embora verificando um arquivo usando múltiplos mecanismos (como Virus Total faz) deve resultar em um aumento da taxa de detecção (e por conseguinte em um maior número de arquivos maliciosos detectados), isto também pode resultar em um aumento número de falsos positivos, e por conseguinte, em algumas circunstâncias, os resultados de análise pode ser melhor utilizado como uma pontuação de confiança e não como uma conclusão definitiva. Se um valor de 0 é usado, os resultados de análise usando o Virus Total API será aplicado como detecções, e por conseguinte, Se qualquer mecanismo usado pelo Virus Total marca o arquivo que está sendo analisado como sendo malicioso, phpMussel considerará o arquivo a ser malicioso. Se qualquer outro valor é usado, os resultados de análise usando o Virus Total API será aplicado como detecção ponderação, e por conseguinte, o número de mecanismos utilizados pela Virus Total que marcar o arquivo que está sendo analisado como sendo malicioso servirá como uma pontuação de confiança (ou ponderação de detecção) para se ou não o arquivo que está sendo analisado deve ser considerado malicioso por phpMussel (o valor utilizado representará o mínima pontuação de confiança ou peso requerido a fim de ser considerado malicioso). Um valor de 0 é usado por padrão.

##### "vt_quota_rate" `[int]`
- De acordo com o Virus Total API documentação, é limitada a, no máximo, 4 solicitações de qualquer natureza dentro qualquer 1 minuto período de tempo. Se você executar um honeyclient, honeypot ou qualquer outro automação que vai fornecer recursos para Virus Total e não só recuperar relatórios você tem direito a uma melhor solicitações cota. Por padrão, phpMussel vai aderir estritamente a estas limitações, mas, devido à possibilidade de essas cotas a ser aumentada, estas duas diretivas são fornecidos como um meio para que você possa instruir phpMussel sobre o limite que deve aderir para. Excepto se tenha sido instruído a fazê-lo, não é recomendado para você aumentar esses valores, mas, se você encontrou problemas relacionados com a atingir sua cota, diminuir esses valores podem __*POR VEZES*__ ajudá-lo em lidar com estes problemas. Seu taxa limite é determinada como `vt_quota_rate` solicitações de qualquer natureza dentro qualquer `vt_quota_time` minuto período de tempo.

##### "vt_quota_time" `[int]`
- (Ver descrição acima).

#### "urlscanner" (Categoria)
Configuração para o analisador de URL.

##### "google_api_key" `[string]`
- Permite o uso do Google Safe Browsing API quando a API chave necessária está definida.

Veja também:
- [Google API Console](https://console.developers.google.com/)

##### "maximum_api_lookups" `[int]`
- Número máximo admissível de API solicitações para executar por cada iteração de análise. Porque cada API solicitação adicional irá acrescentar ao tempo total necessário para completar cada iteração de análise, você pode querer estipular uma limitação a fim de acelerar o processo de análise. Quando definido para 0, nenhuma número máximo admissível será aplicada. Definido para 10 por padrão.

##### "maximum_api_lookups_response" `[bool]`
- Que fazer se o número máximo admissível de API solicitações está ultrapassado? False = Fazer nada (continuar o processamento) [Padrão]; True = Marcar/bloquear o arquivo.

##### "cache_time" `[int]`
- Quanto tempo (em segundos) devem os resultados da API ser armazenados em cache? Padrão é 3600 segundos (1 hora).

#### "legal" (Categoria)
Configuração para requisitos legais.

##### "pseudonymise_ip_addresses" `[bool]`
- Pseudonimizar endereços IP ao gravar os arquivos de log? True = Sim [Padrão]; False = Não.

##### "privacy_policy" `[string]`
- O endereço de uma política de privacidade relevante a ser exibida no rodapé de qualquer página gerada. Especifique um URL, ou deixe em branco para desativar.

#### "supplementary_cache_options" (Categoria)
Opções de cache suplementares. Nota: Alterar esses valores pode, potencialmente, desconectar você.

##### "prefix" `[string]`
- O valor especificado aqui será adicionado ao começo das chaves para todas as entradas de cache. Padrão = "phpMussel_". Quando existem várias instalações no mesmo servidor, isso pode ser útil para manter seus caches separados uns dos outros.

##### "enable_apcu" `[bool]`
- Especifica se deve tentar usar o APCu para armazenamento em cache. Padrão = True.

##### "enable_memcached" `[bool]`
- Especifica se deve tentar usar o Memcached para armazenamento em cache. Padrão = False.

##### "enable_redis" `[bool]`
- Especifica se deve tentar usar o Redis para armazenamento em cache. Padrão = False.

##### "enable_pdo" `[bool]`
- Especifica se deve tentar usar o PDO para armazenamento em cache. Padrão = False.

##### "memcached_host" `[string]`
- Valor do host do Memcached. Padrão = localhost.

##### "memcached_port" `[int]`
- Valor da porta do Memcached. Padrão = "11211".

##### "redis_host" `[string]`
- Valor do host do Redis. Padrão = localhost.

##### "redis_port" `[int]`
- Valor da porta do Redis. Padrão = "6379".

##### "redis_timeout" `[float]`
- Valor de tempo limite do Redis. Padrão = "2.5".

##### "redis_database_number" `[int]`
- Número do banco de dados Redis. Padrão = 0. Nota: Não é possível usar valores diferentes de 0 com Redis Cluster.

##### "pdo_dsn" `[string]`
- Valor DSN do PDO. Padrão = "mysql:dbname=phpmussel;host=localhost;port=3306".

__FAQ.__ *<a href="https://github.com/phpMussel/Docs/blob/master/readme.pt.md#user-content-HOW_TO_USE_PDO" hreflang="pt">O que é um "PDO DSN"? Como posso usar o PDO com o phpMussel?</a>*

##### "pdo_username" `[string]`
- O nome de usuário do PDO.

##### "pdo_password" `[string]`
- A senha do PDO.

#### "frontend" (Categoria)
Configuração para o front-end.

##### "frontend_log" `[string]`
- Um arquivo para registrar tentativas de login no front-end. Especifique o nome de um arquivo, ou deixe em branco para desativar.

Dica útil: Você pode anexar informações de data/hora aos nomes dos arquivos de log usando espaços reservados de formato de hora. Os espaços reservados para formato de hora disponíveis são exibidos em <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "max_login_attempts" `[int]`
- Número máximo de tentativas de login no front-end. Padrão = 5.

##### "numbers" `[string]`
- Como você prefere que os números sejam exibidos? Selecione o exemplo que parece mais correto para você.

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
- Define qual algoritmo usar para todas as futuras senhas e sessões.

```
default_algo
├─PASSWORD_DEFAULT ("PASSWORD_DEFAULT")
├─PASSWORD_BCRYPT ("PASSWORD_BCRYPT")
├─PASSWORD_ARGON2I ("PASSWORD_ARGON2I")
└─PASSWORD_ARGON2ID ("PASSWORD_ARGON2ID (PHP >= 7.3.0)")
```

##### "theme" `[string]`
- O tema a ser usado no front-end.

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
└─…Outros
```

##### "theme_mode" `[string]`
- O modo para o tema a ser usado no front-end.

```
theme_mode
├─normal ("Normal")
└─inverted ("Invertido")
```

##### "magnification" `[float]`
- Ampliação da fonte. Padrão = 1.

##### "custom_header" `[string]`
- Inserido como HTML no início de todas as páginas do front-end. Isso pode ser útil caso você queira incluir um logotipo do site, cabeçalho personalizado, scripts ou algo semelhante em todas essas páginas.

##### "custom_footer" `[string]`
- Inserido como HTML no final de todas as páginas do front-end. Isso pode ser útil caso você queira incluir um aviso legal, link de contato, informações comerciais ou algo semelhante em todas essas páginas.

#### "web" (Categoria)
Configuração para o tratamento de carregamentos.

##### "uploads_log" `[string]`
- Onde todos os carregamentos bloqueados devem ser registrados. Especifique um nome de arquivo, ou deixe em branco para desativar.

Dica útil: Você pode anexar informações de data/hora aos nomes dos arquivos de log usando espaços reservados de formato de hora. Os espaços reservados para formato de hora disponíveis são exibidos em <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "forbid_on_block" `[bool]`
- Deve o phpMussel enviar cabeçalhos 403 com a mensagem de bloqueio de carregamento, ou manter os habituais 200 OK? False = Não (200); True = Sim (403) [Padrão].

##### "unsupported_media_type_header" `[bool]`
- O phpMussel deve enviar cabeçalhos 415 quando os carregamentos são bloqueados devido a tipos de arquivo na lista negra? Quando true, esta configuração substitui `forbid_on_block`. False = Não [Padrão]; True = Sim.

##### "max_uploads" `[int]`
- Número máximo de arquivos que o phpMussel pode analisar durante a varredura de carregamentos antes de abortar a varredura e informar ao usuário que ele está enviando arquivos demais de uma vez! Oferece proteção contra um ataque teórico no qual um atacante tenta derrubar seu sistema ou CMS com DDoS, sobrecarregando o phpMussel para desacelerar o processo PHP até travá-lo. Recomendado: 10. Você pode aumentar ou diminuir esse número dependendo do desempenho do seu hardware. Observe que esse número não considera nem inclui o conteúdo dos arquivos compactados.

##### "ignore_upload_errors" `[bool]`
- Essa diretiva geralmente deve ficar desativada, a menos que seja necessária para o funcionamento correto do phpMussel no seu sistema específico. Normalmente, quando está desativada, se o phpMussel detectar a presença de elementos no array `$_FILES`, ele tentará iniciar uma análise dos arquivos representados por esses elementos e, se esses elementos estiverem em branco ou vazios, o phpMussel retornará uma mensagem de erro. Esse é o comportamento adequado do phpMussel. No entanto, em alguns CMS, elementos vazios em `$_FILES` podem ocorrer como resultado do comportamento natural desses CMS, ou erros podem ser relatados mesmo quando não há nenhum; nesse caso, o comportamento normal do phpMussel estaria interferindo no comportamento normal desses CMS. Se tal situação ocorrer com você, ativar esta opção instruirá o phpMussel a não tentar iniciar uma análise para esses elementos vazios, a ignorá-los quando encontrados e a não retornar nenhuma mensagem de erro relacionada, permitindo assim a continuação da requisição da página. False = DESATIVADO; True = ATIVADO.

##### "theme" `[string]`
- O tema a ser usado para eventos de bloqueio.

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
└─…Outros
```

##### "theme_mode" `[string]`
- O modo do tema a ser usado para eventos de bloqueio.

```
theme_mode
├─normal ("Normal")
└─inverted ("Invertido")
```

##### "magnification" `[float]`
- Ampliação da fonte. Padrão = 1.

##### "custom_header" `[string]`
- Inserido como HTML na parte superior de todas as páginas "carregamento negado". Isso pode ser útil caso você queira incluir um logotipo do site, cabeçalho personalizado, scripts ou algo semelhante em todas essas páginas.

##### "custom_footer" `[string]`
- Inserido como HTML na parte inferior de todas as páginas "carregamento negado". Isso pode ser útil caso você queira incluir um aviso legal, link de contato, informações comerciais ou algo semelhante em todas essas páginas.

#### "phpmailer" (Categoria)
Configuração para PHPMailer (usado para autenticação de dois fatores e para notificações por e-mail).

##### "event_log" `[string]`
- Um arquivo para registrar todos os eventos em relação ao PHPMailer. Especifique o nome de um arquivo, ou deixe em branco para desativar.

Dica útil: Você pode anexar informações de data/hora aos nomes dos arquivos de log usando espaços reservados de formato de hora. Os espaços reservados para formato de hora disponíveis são exibidos em <a onclick="javascript:toggleconfigNav('coreRow','coreShowLink')" href="#config_core_time_format">`core➡time_format`</a>.

##### "enable_two_factor" `[bool]`
- Esta diretiva determina se deve usar 2FA para contas do front-end.

##### "enable_notifications" `[string]`
- Se você deseja ser notificado por email quando um carregamento estiver bloqueado, especifique o endereço de e-mail do destinatário aqui.

##### "skip_auth_process" `[bool]`
- Definir essa diretiva como `true` instrui o PHPMailer a ignorar o processo de autenticação que normalmente ocorre ao enviar e-mail via SMTP. Isso deve ser evitado, porque ignorar esse processo pode expor o e-mail de saída a ataques MITM, mas pode ser necessário nos casos em que esse processo impedir que o PHPMailer se conecte a um servidor SMTP.

##### "host" `[string]`
- O host SMTP a ser usado para e-mail de saída.

##### "port" `[int]`
- O número da porta a ser usado para e-mail de saída. Padrão = 587.

##### "smtp_secure" `[string]`
- O protocolo a ser usado ao enviar e-mail via SMTP (TLS ou SSL).

```
smtp_secure
├─default ("-")
├─tls ("TLS")
└─ssl ("SSL")
```

##### "smtp_auth" `[bool]`
- Esta diretiva determina se autenticar sessões SMTP (geralmente deve ser deixado em paz).

##### "username" `[string]`
- O nome de usuário a ser usada ao enviar e-mail via SMTP.

##### "password" `[string]`
- A senha a ser usada ao enviar e-mail via SMTP.

##### "set_from_address" `[string]`
- O endereço do remetente a ser citado ao enviar e-mail via SMTP.

##### "set_from_name" `[string]`
- O nome do remetente a ser citado ao enviar e-mail via SMTP.

##### "add_reply_to_address" `[string]`
- O endereço de resposta a ser citado ao enviar e-mail via SMTP.

##### "add_reply_to_name" `[string]`
- O nome da resposta a ser citado ao enviar e-mail via SMTP.

---


### 6. <a name="SECTION6"></a>FORMATO DE ASSINATURAS

Os primeiros 9 bytes `[x0-x8]` de um arquivo de assinaturas para phpMussel são `phpMussel`, e atua como um "número mágico" (magic number), para identificá-los como arquivos de assinaturas (isso ajuda a evitar que o phpMussel tente acidentalmente usar arquivos que não sejam arquivos de assinaturas). O próximo byte `[x9]` identifica o tipo de arquivo de assinaturas, que phpMussel deve saber para poder interpretar corretamente o arquivo de assinaturas. Os seguintes tipos de arquivos de assinaturas são reconhecidos:

Tipo | Byte | Descrição
---|---|---
`General_Command_Detections` | `0?` | Para arquivos de assinaturas usando CSV (valores separados por vírgula). Valores (assinaturas) são cadeias codificadas em hexadecimal para procurar dentro de arquivos. As assinaturas aqui não têm nenhum nome ou outros detalhes (apenas a cadeia a ser detectada).
`Filename` | `1?` | Para assinaturas do nomes de arquivos.
`Hash` | `2?` | Para assinaturas de hash.
`Standard` | `3?` | Para arquivos de assinaturas que funcionam diretamente com o conteúdos de arquivos.
`Standard_RegEx` | `4?` | Para arquivos de assinaturas que funcionam diretamente com o conteúdos de arquivos. As assinaturas podem conter expressões regulares.
`Normalised` | `5?` | Para arquivos de assinatura que funcionam com o conteúdos de arquivos normalizado para ANSI.
`Normalised_RegEx` | `6?` | Para arquivos de assinatura que funcionam com o conteúdos de arquivos normalizado para ANSI. As assinaturas podem conter expressões regulares.
`HTML` | `7?` | Para arquivos de assinatura que funcionam com o conteúdos de arquivos normalizado para HTML.
`HTML_RegEx` | `8?` | Para arquivos de assinatura que funcionam com o conteúdos de arquivos normalizado para HTML. As assinaturas podem conter expressões regulares.
`PE_Extended` | `9?` | Para arquivos de assinaturas que funcionam com os metadados de archivos PE (mas não com metadados seccionais PE).
`PE_Sectional` | `A?` | Para arquivos de assinaturas que funcionam com metadados seccionais PE.
`Complex_Extended` | `B?` | Para arquivos de assinaturas que funcionam com várias regras com base em metadados expandidos gerados pelo phpMussel.
`URL_Scanner` | `C?` | Para arquivos de assinaturas que funcionam com URLs.

O próximo byte `[x10]` é uma nova linha `[0A]`, e conclui o cabeçalho do arquivo de assinaturas para phpMussel.

Cada linha não vazia depois disso é uma assinatura ou regra. Cada assinatura ou regra ocupa uma linha. Os formatos de assinatura suportados são descritos abaixo.

#### *ASSINATURAS DE ARQUIVO NOME*
Todas as assinaturas de arquivo nome seguir o formato:

`NOME:FNRX`

Onde NOME é o nome para citar por essa assinatura e FNRX é o regex para verificar arquivos nomes (não codificados) contra.

#### *ASSINATURAS HASH*
Todas as assinaturas hash seguir o formato:

`HASH:TAMANHO:NOME`

Onde HASH é o hash (geralmente MD5, SHA1, ou SHA256) de um inteiro arquivo, TAMANHO é o total tamanho do arquivo e NOME é o nome para citar por essa assinatura.

#### *ASSINATURAS PE SECCIONAL*
Todas as assinaturas PE Seccional seguir o formato:

`TAMANHO:HASH:NOME`

Onde HASH é o hash MD5 de uma seção do PE arquivo, TAMANHO é o total tamanho da seção e NOME é o nome para citar por essa assinatura.

#### *ASSINATURAS PE ESTENDIDAS*
Todas as assinaturas PE estendidas seguir o formato:

`$VAR:HASH:TAMANHO:NOME`

Onde $VAR é o nome da PE variável para verificar contra, HASH é o MD5 dessa variável, TAMANHO é o tamanho total dessa variável e NOME é o nome para citar por essa assinatura.

#### *COMPLEXOS ESTENDIDAS ASSINATURAS*
Complexos estendidas assinaturas são bastante diferente para os outros tipos de assinaturas possíveis com phpMussel em que o que eles estão verificando contra é especificado pelas assinaturas e eles podem verificar contra vários critérios. Os critérios de verificação são delimitados por ";" e o verificação tipo e os verificação dados de cada verificação critérios é delimitados por ":" como assim que o formato por estas assinaturas tende a olhar um pouco assim:

`$variável1:ALGUNSDADOS;$variável2:ALGUNSDADOS;AssinaturaNome`

Os "tipos de verificação" disponíveis baseiam-se nas variáveis disponibilizadas ao scanner no ponto em que essas assinaturas são processadas.

#### *TODAS OUTRAS*
Todas as outras assinaturas seguir o formato:

`NOME:HEX:FROM:TO`

Onde `NOME` é o nome para citar por essa assinatura e `HEX` é um hexadecimal codificado segmento do arquivo intentado a ser correspondido pela dado assinatura. `TO` e `FROM` são opcionais parâmetros, indicando de onde e para quais posições nos origem dados para verificar contra. Quando omitido (ou quando for `*`), nenhuma restrição se aplica, e a assinatura é verificada em relação a todos os dados de origem. Para assinaturas que não contêm expressões regulares, o valor `HEX` pode, opcionalmente, ser dividido em várias partes utilizando `>` como separador. Nesse caso, cada parte deve ser encontrada, uma após a outra e na mesma ordem.

Os deslocamentos são contados em bytes dos dados com os quais o arquivo de assinaturas trabalha (conforme os tipos listados acima, seja o conteúdo do arquivo, o conteúdo do arquivo normalizado em ANSI ou o conteúdo do arquivo normalizado em HTML). Os seguintes valores são aceitos para FROM e TO:

Valor | Válido para | Descrição
---|---|---
`*` | FROM, TO | Sem restrição.
`N` (um número inteiro) | FROM | Ignorar os primeiros N bytes.
`N` (um número inteiro) | TO | Verificar apenas N bytes, começando de onde FROM coloca o início (assim, TO é uma quantidade de bytes a verificar após FROM, não uma posição contada desde o início dos dados).
`A` | FROM | A assinatura deve corresponder exatamente ao início dos dados.
`Z` | TO | A assinatura deve corresponder exatamente ao fim dos dados (`A` e `Z` podem ser combinados).
`SEn` | FROM | Verificar apenas a seção número n (contando a partir de 0) do arquivo, ignorando TO.
`Sn` | FROM | Começar do início da seção número n (contando a partir de 0).
`Sn+N` | FROM | Começar N bytes após o início da seção número n.
`SL` | FROM | Começar do início da última seção.
`SL+N` | FROM | Começar N bytes após o início da última seção.

Notas:

- As seções existem apenas para arquivos Portable Executable (PE). Quando o arquivo não tem a seção à qual a assinatura se refere, a assinatura é verificada em todos os dados.
- Quando um valor `+N` é seguido por algo diferente de um número (por exemplo, `SL+0,4000`, onde outros scanners usariam o segundo número como "deslocamento máximo"), apenas o primeiro número é usado e o restante é ignorado (a assinatura é verificada a partir dessa posição inicial, sem deslocamento máximo).
- Os valores de seção se referem ao arquivo como está no disco, então fazem sentido principalmente em arquivos de assinaturas que trabalham diretamente com o conteúdo do arquivo.
- Qualquer outra coisa que não possa ser lida como um número é tratada como zero.
- Para assinaturas que contêm expressões regulares, `A` e `Z` são aplicados como âncoras de início dos dados (`\A`) e fim dos dados (`$`).

#### *REGEX (REGULAR EXPRESSIONS)*
Qualquer forma de regex compreendido e processado corretamente pelo PHP também deve ser correctamente compreendido e processado por phpMussel e suas assinaturas. Mas, eu sugiro tomar extremo cuidado quando escrevendo novas assinaturas baseadas regex, porque, se você não está inteiramente certo do que está fazendo, isto pode tem altamente irregulares e inesperadas resultados. Olha para o código-fonte de phpMussel Se você não está totalmente certo sobre o contexto em que as regex declarações são processada. Além, lembre-se que todos isso (com exceção para arquivo nome, compactado arquivo metadados, MD5 a sintaxe) deve ser codificado hexadecimalmente!

Como os padrões são codificados em hexadecimal, longas sequências de "qualquer byte" são escritas como pares de quaisquer caracteres, por exemplo, `(?:..){11060,}` para "pelo menos 11060 bytes". O PCRE (o mecanismo de expressões regulares usado pelo PHP) compila cada repetição de um grupo separadamente e limita o tamanho compilado de um padrão, então um padrão que repete um grupo milhares de vezes pode não compilar ("regular expression is too large"). Uma assinatura que não pode ser compilada nunca corresponderá a nada, e o PHP não avisará você.

Para evitar isso, o phpMussel reescreve automaticamente essas repetições ao carregar assinaturas de expressões regulares para o conteúdo do arquivo, os dados normalizados e os dados normalizados em HTML. Repetições escritas exatamente como `(?:..){N}`, `(?:..){N,}` ou `(?:..){N,M}` são reescritas em formas equivalentes que compilam para um tamanho muito menor (por exemplo, `(?:..){11060,}` se torna `.{22120}(?:..)*`, e `(?:..){400,500}` se torna `.{800}(?:..){0,100}`), sempre que N for 256 ou mais. Alguns limites se aplicam:

- Apenas repetições de exatamente `(?:..)` são reescritas, e apenas quando 2N não excede 65535 (caso contrário, o padrão é deixado como está e pode ainda falhar ao compilar).
- Apenas a parte obrigatória de uma repetição (N) é reduzida. A parte opcional de um intervalo (M menos N) não é, então um intervalo que permite vários milhares de bytes opcionais pode ainda falhar ao compilar.
- Assinaturas de nomes de arquivo e quaisquer outras expressões regulares não são reescritas.
- Ao escrever novas assinaturas, use `.{2N}` (em vez de `(?:..){N}`) para corresponder a uma sequência de N bytes, e `(?:..)*` para uma sequência de qualquer comprimento.
- Esse comportamento só foi testado no PHP 7.3 e posteriores (o PHP 7.2 usa uma versão mais antiga do PCRE).

---


### 7. <a name="SECTION7"></a>CONHECIDOS COMPATIBILIDADE PROBLEMAS

#### ANTIVÍRUS SOFTWARE COMPATIBILIDADE

Problemas de compatibilidade entre o phpMussel e alguns fornecedores de antivírus às vezes ocorreram no passado. Assim que possível, verificarei a versão mais recente disponível do código-fonte do phpMussel no VirusTotal e, caso algum problema seja apontado, farei o registro aqui.

Quando verifiquei mais recentemente (2026.12.26), nenhum problema foi relatado.

Não verifico os arquivos de assinatura, a documentação ou outro conteúdo periférico. Os arquivos de assinatura sempre causam alguns falsos positivos quando detectados por outras soluções antivírus. Portanto, recomendo vivamente que, se você planeja instalar o phpMussel em uma máquina em que já exista outra solução antivírus, para adicionar os arquivos de assinatura do phpMussel na sua lista branca.

*Veja também: [Gráficos de Compatibilidade](https://maikuolan.github.io/Compatibility-Charts/).*

---


### 8. <a name="SECTION8"></a>PERGUNTAS MAIS FREQUENTES (FAQ)

- [Com que frequência as assinaturas são atualizadas?](#user-content-SIGNATURE_UPDATE_FREQUENCY)
- [Eu encontrei um problema ao usar phpMussel e eu não sei o que fazer sobre isso! Ajude-me!](#user-content-ENCOUNTERED_PROBLEM_WHAT_TO_DO)
- [Eu quero usar phpMussel v3 com uma versão PHP mais velha do que 7.2.0; Você pode ajudar?](#user-content-MINIMUM_PHP_VERSION_V3)
- [Posso usar uma única instalação do phpMussel para proteger vários domínios?](#user-content-PROTECT_MULTIPLE_DOMAINS)
- [Eu não quero mexer com a instalação deste e fazê-lo funcionar com o meu site; Posso pagar-te para fazer tudo por mim?](#user-content-PAY_YOU_TO_DO_IT)
- [Posso contratar você ou qualquer um dos desenvolvedores deste projeto para o trabalho privado?](#user-content-HIRE_FOR_PRIVATE_WORK)
- [Preciso de modificações especializadas, customizações, etc; Você pode ajudar?](#user-content-SPECIALIST_MODIFICATIONS)
- [Eu sou um desenvolvedor, designer de site, ou programador. Posso aceitar ou oferecer trabalho relacionado a este projeto?](#user-content-ACCEPT_OR_OFFER_WORK)
- [Quero contribuir para o projeto; Posso fazer isso?](#user-content-WANT_TO_CONTRIBUTE)
- [Como acessar detalhes específicos sobre os arquivos quando eles são analisados?](#user-content-SCAN_DEBUGGING)
- [Blacklists (listas negras) – Whitelists (listas brancas) – Greylists (listas cinzentas) – Quais são eles e como eu os uso?](#user-content-BLACK_WHITE_GREY)
- [O que é um "PDO DSN"? Como posso usar o PDO com o phpMussel?](#user-content-HOW_TO_USE_PDO)
- [Meu recurso de carregar é assíncrono (p.e., usa ajax, ajaj, json, etc). Não vejo nenhuma mensagem ou aviso especial quando um carregamento é bloqueado. O que está acontecendo?](#user-content-AJAX_AJAJ_JSON)
- [O phpMussel pode detectar o EICAR?](#user-content-DETECT_EICAR)
- [Como o phpMussel se protege ao verificar arquivos de armazenamento e arquivos compactados?](#user-content-ARCHIVE_SAFEGUARDS)
- [O que o phpMussel verifica dentro de documentos PDF e documentos do Microsoft Office?](#user-content-PDF_OLE_SCANNING)

#### <a name="SIGNATURE_UPDATE_FREQUENCY"></a>Com que frequência as assinaturas são atualizadas?

A frequência das atualizações varia de acordo com os arquivos de assinatura em questão. Todos os mantenedores dos arquivos de assinatura de phpMussel geralmente tentam manter suas assinaturas atualizadas como é possível, mas devido a que todos nós temos vários outros compromissos, nossas vidas fora do projeto, e devido a que nenhum de nós é financeiramente compensado (ou pago) para nossos esforços no projeto, um cronograma de atualização preciso não pode ser garantido. Geralmente, as assinaturas são atualizadas sempre que há tempo suficiente para atualizá-las. Assistência é sempre apreciada se você estiver disposto a oferecer qualquer.

#### <a name="ENCOUNTERED_PROBLEM_WHAT_TO_DO"></a>Eu encontrei um problema ao usar phpMussel e eu não sei o que fazer sobre isso! Ajude-me!

- Você está usando a versão mais recente do software? Você está usando as versões mais recentes de seus arquivos de assinatura? Se a resposta a qualquer destas duas perguntas é não, tente atualizar tudo primeiro, e verifique se o problema persiste. Se persistir, continue lendo.
- Você já examinou toda a documentação? Se não, por favor, faça isso. Se o problema não puder ser resolvido usando a documentação, continue lendo.
- Você já examinou a **[página de issues](https://github.com/phpMussel/phpMussel/issues)**, para ver se o problema foi mencionado antes? Se já foi mencionado antes, verificar se foram fornecidas sugestões, ideias e/ou soluções, e siga conforme necessário para tentar resolver o problema.
- Se o problema ainda persistir, por favor procure ajuda sobre isso através de criando um novo issue na página de issues.

#### <a name="MINIMUM_PHP_VERSION_V3"></a>Eu quero usar phpMussel v3 com uma versão PHP mais velha do que 7.2.0; Você pode ajudar?

Não. PHP≥7.2 é um requisito mínimo para phpMussel v3.

*Veja também: [Gráficos de Compatibilidade](https://maikuolan.github.io/Compatibility-Charts/).*

#### <a name="PROTECT_MULTIPLE_DOMAINS"></a>Posso usar uma única instalação do phpMussel para proteger vários domínios?

Sim.

#### <a name="PAY_YOU_TO_DO_IT"></a>Eu não quero mexer com a instalação deste e fazê-lo funcionar com o meu site; Posso pagar-te para fazer tudo por mim?

Talvez. Isso é considerado caso a caso. Deixe-nos saber do que você precisa, o que você está oferecendo, e nós vamos deixar você saber se podemos ajudar.

#### <a name="HIRE_FOR_PRIVATE_WORK"></a>Posso contratar você ou qualquer um dos desenvolvedores deste projeto para o trabalho privado?

*Veja acima.*

#### <a name="SPECIALIST_MODIFICATIONS"></a>Preciso de modificações especializadas, customizações, etc; Você pode ajudar?

*Veja acima.*

#### <a name="ACCEPT_OR_OFFER_WORK"></a>Eu sou um desenvolvedor, designer de site, ou programador. Posso aceitar ou oferecer trabalho relacionado a este projeto?

Sim. Nossa licença não proíbe isso.

#### <a name="WANT_TO_CONTRIBUTE"></a>Quero contribuir para o projeto; Posso fazer isso?

Sim. As contribuições para o projeto são muito bem-vindas. Consulte "CONTRIBUTING.md" para obter mais informações.

#### <a name="SCAN_DEBUGGING"></a>Como acessar detalhes específicos sobre os arquivos quando eles são escaneados?

Você pode acessar detalhes específicos sobre arquivos quando eles são escaneados, atribuindo uma matriz para usar para esse propósito antes de instruir o phpMussel para analisá-los.

No exemplo abaixo, `$Foo` é atribuído para este propósito. Depois de analisar `/caminho/de/arquivo/...`, informações detalhadas sobre os arquivos contidos em `/caminho/de/arquivo/...` serão contidas por `$Foo`.

```PHP
<?php
$Loader = new \phpMussel\Core\Loader();
$Scanner = new \phpMussel\Core\Scanner($Loader);

$Scanner->setScanDebugArray($Foo);

$Results = $Scanner->scan('/caminho/de/arquivo/...');

var_dump($Foo);
```

A matriz é uma matriz multidimensional consistindo em elementos que representam cada arquivo sendo analisado e subelementos que representam os detalhes sobre esses arquivos. Esses subelementos são os seguintes:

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

*† - Não fornecido com os resultados em cache (fornecido para novos resultados de análise apenas).*

*‡ - Fornecido ao analisar arquivos PE apenas.*

Opcionalmente, esta matriz pode ser destruída usando o seguinte:

```PHP
$Scanner->destroyScanDebugArray($Foo);
```

#### <a name="BLACK_WHITE_GREY"></a>Blacklists (listas negras) – Whitelists (listas brancas) – Greylists (listas cinzentas) – Quais são eles e como eu os uso?

Os termos têm diferentes significados em diferentes contextos. No phpMussel, existem três contextos em que esses termos são usados: Resposta do tamanho do arquivo, resposta do tipo de arquivo, e a lista cinza das assinaturas.

A fim de alcançar um resultado desejado a um custo mínimo para o processamento, existem algumas coisas simples que o phpMussel pode verificar antes de realmente verificar os arquivos, como tamanho, nome e extensão de um arquivo. Por exemplo; Se um arquivo é muito grande, ou se sua extensão indicar um tipo de arquivo que não queremos permitir em nossos sites de qualquer maneira, podemos marcar o arquivo imediatamente e não há necessidade de analisá-lo.

A resposta do tamanho do arquivo é a maneira como o phpMussel responde quando um arquivo excede um limite especificado. Embora nenhuma lista real esteja envolvida, um arquivo pode ser considerado na lista negra, na lista branca, ou na lista cinza, com base em seu tamanho. Existem duas diretivas de configuração opcionais separadas para especificar um limite e uma resposta desejada, respectivamente.

A resposta do tipo de arquivo é a maneira como o phpMussel responde à extensão do arquivo. Existem três diretivas de configuração opcionais separadas para especificar explicitamente quais extensões devem ser colocadas na lista negra, na lista de branca, ou na lista cinza. Um arquivo pode ser considerado na lista negra, na lista de branca, ou na lista cinza, se sua extensão corresponder a qualquer uma das extensões especificadas, respectivamente.

Nestes dois contextos, a lista branca significa que não deve ser analisada ou marcada; estar na lista negra significa que deve ser marcada (e que, portanto, não precisamos analisá-lo); e estar na lista cinza significa uma análise mais aprofundada é necessária para determinar se devemos marcá-lo (isto é, deve ser analisado).

A lista cinza da assinaturas é uma lista de assinaturas que devem ser essencialmente ignoradas (isso é brevemente mencionado anteriormente na documentação). Quando uma assinatura na lista cinza é desencadeadas, o phpMussel continua a trabalhar através de suas assinaturas e não toma nenhuma ação específica em relação à assinatura na lista cinza. Não há lista negra da assinaturas, porque o comportamento implícito é o comportamento normal para assinaturas desencadeadas de qualquer maneira, e não há lista branca da assinaturas, porque o comportamento implícito não faria realmente sentido em relação ao funcionamento normal do phpMussel e aos recursos que ele já possui.

A lista de cinza da assinaturas é útil se você precisar resolver problemas causados por uma assinatura específica sem desabilitar ou desinstalar todo os arquivo do assinaturas.

#### <a name="HOW_TO_USE_PDO"></a>O que é um "PDO DSN"? Como posso usar o PDO com o phpMussel?

"PDO" é um acrônimo para "[PHP data objects](https://www.php.net/manual/pt_BR/intro.pdo.php)" (objetos de dados PHP). Ele fornece uma interface para o PHP poder se conectar a alguns sistemas de banco de dados comumente utilizados por vários aplicativos PHP.

"DSN" é um acrônimo para "[data source name](https://pt.wikipedia.org/wiki/Data_source_name)" (nome da fonte de dados). O "PDO DSN" descreve ao PDO como ele deve se conectar a um banco de dados.

O phpMussel oferece a opção de utilizar o PDO para fins de armazenamento em cache. Para que isso funcione corretamente, você precisará configurar o phpMussel adequadamente, habilitando a PDO, criar um novo banco de dados para o phpMussel usar (se você ainda não tem em mente um banco de dados para o phpMussel usar), e criar um novo tabela em seu banco de dados de acordo com a estrutura descrita abaixo.

Quando uma conexão com o banco de dados for bem-sucedida, mas a tabela necessária não existir, ela tentará criá-la automaticamente. Mas, esse comportamento não foi extensivamente testado e o sucesso não pode ser garantido.

Obviamente, isso só se aplica se você realmente quiser que o phpMussel use o PDO. Se você estiver suficientemente satisfeito pelo phpMussel de usar o cache de arquivos simples (por sua configuração padrão) ou qualquer uma das várias outras opções de cache fornecidas, não será necessário se preocupar em configurar bancos de dados, tabelas e assim por diante.

A estrutura descrita abaixo usa "phpmussel" como o nome do banco de dados, mas você pode usar o nome que desejar para o banco de dados, contanto que o mesmo nome seja replicado na configuração do DSN.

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

A diretiva de configuração `pdo_dsn` do phpMussel deve ser configurada conforme descrito abaixo.

```
Dependendo do driver de banco de dados usado...
├─4d (Aviso: Experimental, não testado, não recomendado!)
│ │
│ │         ╔═══════╗
│ └─4D:host=localhost;charset=UTF-8
│           ╚╤══════╝
│            └O host para conectar-se para encontrar o banco de dados.
├─cubrid
│ │
│ │             ╔═══════╗      ╔═══╗        ╔═════╗
│ └─cubrid:host=localhost;port=33000;dbname=example
│               ╚╤══════╝      ╚╤══╝        ╚╤════╝
│                │              │            └O nome do banco de dados a ser
│                │              │             usado.
│                │              │
│                │              └O número da porta com a qual se conectar ao
│                │               host.
│                │
│                └O host para conectar-se para encontrar o banco de dados.
├─dblib
│ │
│ │ ╔═══╗      ╔═══════╗        ╔═════╗
│ └─dblib:host=localhost;dbname=example
│   ╚╤══╝      ╚╤══════╝        ╚╤════╝
│    │          │                └O nome do banco de dados a ser usado.
│    │          │
│    │          └O host para conectar-se para encontrar o banco de dados.
│    │
│    └Valores possíveis: "mssql", "sybase", "dblib".
├─firebird
│ │
│ │                 ╔═══════════════════╗
│ └─firebird:dbname=/path/to/database.fdb
│                   ╚╤══════════════════╝
│                    ├Pode ser um caminho para um arquivo de banco de dados
│                    │local.
│                    │
│                    ├Pode se conectar com um host e um número de porta.
│                    │
│                    └Você deve consultar a documentação do Firebird se quiser
│                     usá-lo.
├─ibm
│ │
│ │         ╔═════╗
│ └─ibm:DSN=example
│           ╚╤════╝
│            └O banco de dados catalogado para se conectar.
├─informix
│ │
│ │              ╔═════╗
│ └─informix:DSN=example
│                ╚╤════╝
│                 └O banco de dados catalogado para se conectar.
├─mysql (Mais recomendado!)
│ │
│ │              ╔═════╗      ╔═══════╗      ╔══╗
│ └─mysql:dbname=example;host=localhost;port=3306
│                ╚╤════╝      ╚╤══════╝      ╚╤═╝
│                 │            │              └O número da porta com a qual se
│                 │            │               conectar ao host.
│                 │            │
│                 │            └O host para conectar-se para encontrar o banco
│                 │             de dados.
│                 │
│                 └O nome do banco de dados a ser usado.
├─oci
│ │
│ │            ╔═════╗
│ └─oci:dbname=example
│              ╚╤════╝
│               ├Pode se referir ao banco de dados catalogado específico.
│               │
│               ├Pode se conectar com um host e um número de porta.
│               │
│               └Você deve consultar a documentação do Oracle se quiser usá-lo.
├─odbc
│ │
│ │      ╔═════╗
│ └─odbc:example
│        ╚╤════╝
│         ├Pode se referir ao banco de dados catalogado específico.
│         │
│         ├Pode se conectar com um host e um número de porta.
│         │
│         └Você deve consultar a documentação do ODBC/DB2 se quiser usá-lo.
├─pgsql
│ │
│ │            ╔═══════╗      ╔══╗        ╔═════╗
│ └─pgsql:host=localhost;port=5432;dbname=example
│              ╚╤══════╝      ╚╤═╝        ╚╤════╝
│               │              │           └O nome do banco de dados a ser
│               │              │            usado.
│               │              │
│               │              └O número da porta com a qual se conectar ao
│               │               host.
│               │
│               └O host para conectar-se para encontrar o banco de dados.
├─sqlite
│ │
│ │        ╔════════╗
│ └─sqlite:example.db
│          ╚╤═══════╝
│           └O caminho para o arquivo de banco de dados local a ser usado.
└─sqlsrv
  │
  │               ╔═══════╗ ╔══╗          ╔═════╗
  └─sqlsrv:Server=localhost,1521;Database=example
                  ╚╤══════╝ ╚╤═╝          ╚╤════╝
                   │         │             └O nome do banco de dados a ser usado.
                   │         │
                   │         └O número da porta com a qual se conectar ao host.
                   │
                   └O host para conectar-se para encontrar o banco de dados.
```

Se você não tiver certeza sobre o que usar para uma parte específica do seu DSN, tente primeiro verificar se funciona como está, sem alterar nada.

Note que `pdo_username` e `pdo_password` devem ser iguais ao nome de usuário e senha que você escolheu para o seu banco de dados.

#### <a name="AJAX_AJAJ_JSON"></a>Meu recurso de carregar é assíncrono (p.e., usa ajax, ajaj, json, etc). Não vejo nenhuma mensagem ou aviso especial quando um carregamento é bloqueado. O que está acontecendo?

Isto é normal. A página "Carregar Negado" padrão do phpMussel é servida como HTML, o que deve ser suficiente para solicitações síncronas típicas, mas isso provavelmente não será suficiente se o seu recurso de carregar estiver esperando outra coisa. Se o seu recurso de carregar for assíncrono ou esperar que um status de carregar seja exibido de forma assíncrona, existem algumas coisas que você pode tentar fazer para que o phpMussel atenda às necessidades do seu recurso de carregar.

1. Criando um modelo de saída personalizado para servir algo diferente de HTML.
2. Criando um plug-in personalizado para ignorar completamente a página "Carregar Negado" padrão e faça com que o manipulador de carregamento faça outra coisa quando um carregamento estiver bloqueado (existem alguns ganchos de plug-in fornecidos pelo manipulador do carregamento que podem ser úteis para isso).
3. Desabilitando completamente o manipulador de carregamentos e apenas chamando a API phpMussel de dentro do seu recurso de carregamento.

#### <a name="DETECT_EICAR"></a>O phpMussel pode detectar o EICAR?

Sim. Uma assinatura para detectar EICAR está incluída no "arquivo de assinaturas de expressões regulares padrão do phpMussel" (`phpmussel_regex.db`). Enquanto esse arquivo de assinaturas estiver instalado e ativado, o phpMussel deve ser capaz de detectar o EICAR. Visto que o banco de dados do ClamAV também inclui várias assinaturas especificamente para detectar EICAR, o ClamAV pode detectar facilmente EICAR, mas como o phpMussel utiliza apenas um subconjunto reduzido das assinaturas totais fornecidas pelo ClamAV, elas podem não ser suficientes para o phpMussel detectar o EICAR. A capacidade de detectá-lo também pode depender de sua configuração exata.

#### <a name="ARCHIVE_SAFEGUARDS"></a>Como o phpMussel se protege ao verificar arquivos de armazenamento e arquivos compactados?

Arquivos de armazenamento e arquivos compactados podem ser usados para esconder conteúdo malicioso, e também podem ser usados para atacar o próprio scanner (por exemplo, por um arquivo muito pequeno que se expande para uma enorme quantidade de dados, por arquivos de armazenamento aninhados dentro de outros até uma profundidade absurda, ou por um arquivo de armazenamento que contém uma cópia de si mesmo). O phpMussel aplica várias proteções contra isso:

- **Profundidade de recursão:** Arquivos de armazenamento dentro de outros arquivos de armazenamento são verificados apenas até a profundidade especificada por `max_recursion` (o padrão é 3). Qualquer coisa aninhada mais profundamente é detectada como "Recursion depth limit exceeded".
- **Quines:** No contexto de arquivos de armazenamento, um "quine" é um arquivo de armazenamento ou arquivo compactado que contém uma cópia exata de si mesmo (ou de qualquer arquivo de armazenamento que o contenha), o que faria um scanner que descompacta arquivos de armazenamento recursivamente continuar executando até ficar sem recursos. Eles são detectados como "Quine" e não são descompactados mais adiante.
- **Limites de tamanho:** As diretivas `max_decompressed_entry_size` e `max_decompressed_total_size` limitam o tamanho que o conteúdo descompactado pode atingir. O conteúdo além dos limites é cortado (o que está dentro dos limites ainda é verificado), e a verificação é marcada como parcial (veja [a API do scanner](#user-content-SECTION3)). Os limites são reduzidos automaticamente quando o PHP tem pouca memória disponível.
- **Número de arquivos:** A diretiva `max_files_in_archives` limita o número de arquivos que serão verificados dentro de um único arquivo de armazenamento (o padrão é sem limite).
- **Camadas e tempo:** Dados compactados dentro de dados compactados (por exemplo, um arquivo GZ que contém um arquivo BZ que contém...) são descompactados até no máximo 16 camadas, e a descompactação de arquivos compactados está sujeita a um limite de tempo (um terço do `max_execution_time` do PHP quando o PHP limita o tempo de execução, caso contrário, 30 segundos).
- **Criptografia:** Como o conteúdo de arquivos de armazenamento criptografados (e de outros contêineres criptografados, como documentos PDF e documentos do Microsoft Office protegidos por senha) não pode ser verificado, a diretiva `block_encrypted_archives` pode ser usada para bloqueá-los.

A maioria dos formatos é descompactada pelo próprio código do phpMussel, mas alguns dependem de extensões do PHP (ZIP em `zip`, RAR em `rar`, LZF em `lzf` e BZ em `bz2`; alguns formatos usam `zlib` para conteúdo compactado com deflate). Quando uma extensão está ausente, tudo o que depende dela não pode ser descompactado.

#### <a name="PDF_OLE_SCANNING"></a>O que o phpMussel verifica dentro de documentos PDF e documentos do Microsoft Office?

Cada arquivo é verificado primeiro como um todo. Isso é suficiente para conteúdo armazenado como está, mas não para conteúdo armazenado de forma transformada (compactado, por exemplo), que as assinaturas não conseguem ver sem que seja decodificado primeiro. Para documentos PDF e arquivos compostos OLE (o formato binário usado por documentos legados do Microsoft Office como DOC, XLS e PPT, e pelas partes de macro `vbaProject.bin` dentro de documentos modernos do Office), o phpMussel, portanto, decodifica esse conteúdo e o verifica também, tratando-o quase da mesma forma que trata o conteúdo de um arquivo de armazenamento:

- **Documentos PDF:**
  - Arquivos incorporados (verificados sob seus nomes reais e, se forem eles mesmos arquivos de armazenamento ou documentos, verificados por sua vez).
  - JavaScript.
  - O conteúdo decodificado dos fluxos de objetos, porque a compressão, de outra forma, esconde das assinaturas coisas como ações de início e abertura.
  - Não se confia nos dados de referência cruzada do documento (eles são frequentemente danificados ou falsificados em arquivos maliciosos). Em vez disso, cada objeto encontrado no arquivo é examinado, incluindo revisões substituídas deixadas por atualizações incrementais.
- **Arquivos compostos OLE:**
  - Código-fonte de macros VBA (que é armazenado compactado e é descompactado para verificação).
  - Objetos incorporados no documento (por exemplo, arquivos incorporados em documentos do Word ou Excel, e os objetos incorporados de apresentações do PowerPoint), que são, por sua vez, verificados, incluindo quaisquer macros dentro deles.
  - Documentos modernos do Office (DOCX, XLSX, PPTX e assim por diante) e arquivos OpenDocument são arquivos de armazenamento ZIP e são verificados como tal, incluindo quaisquer partes de macro dentro deles.

Os mesmos limites se aplicam como para arquivos de armazenamento: as diretivas `max_decompressed_entry_size` e `max_decompressed_total_size` limitam quanto conteúdo é decodificado (o conteúdo além dos limites é cortado e a verificação é marcada como parcial), o número de entradas expostas de um único documento PDF é limitado, e documentos PDF e documentos do Office criptografados são bloqueados quando `block_encrypted_archives` está ativado (caso contrário, a verificação é marcada como parcial, porque o conteúdo criptografado não pode ser verificado). Veja [a API do scanner](#user-content-SECTION3) para saber como as verificações parciais são relatadas.

---


### 9. <a name="SECTION9"></a>INFORMAÇÃO LEGAL

#### 9.0 PREÂMBULO DA SEÇÃO

Esta seção da documentação destina-se a descrever possíveis considerações legais em relação ao uso e implementação do pacote, e fornecer algumas informações básicas relacionadas. Isso pode ser importante para alguns usuários como um meio de garantir a conformidade com quaisquer requisitos legais que possam existir nos países nos quais eles operam, e alguns usuários podem precisar ajustar as políticas do site de acordo com essas informações.

Observe que eu (o autor do pacote) não sou advogado, nem profissional legal qualificado de qualquer tipo. Portanto, não estou legalmente qualificado para fornecer aconselhamento jurídico. Além disso, em alguns casos, exigências legais exatas podem variar entre diferentes países e jurisdições, e esses requisitos legais variados podem, às vezes, entrar em conflito (como, por exemplo, no caso de países que defendem os [direitos de privacidade](https://pt.wikipedia.org/wiki/Direito_%C3%A0_privacidade) e o [direito de ser esquecido](https://pt.wikipedia.org/wiki/Direito_ao_esquecimento), em contraste com países que favorecem a retenção prolongada de dados). Considere também que o acesso ao pacote não está restrito a países ou jurisdições específicos e, portanto, é provável que a base de usuários do pacote seja geograficamente diversa. Considerando esses pontos, não estou em posição de afirmar o que significa estar "em conformidade legal" para todos os usuários, em todos os aspectos. No entanto, espero que as informações aqui contidas o ajudem a decidir o que você deve fazer para permanecer em conformidade com a lei no contexto do pacote. Se tiver alguma dúvida ou preocupação em relação às informações aqui contidas, ou se precisar de ajuda e orientação adicionais de uma perspectiva legal, recomendo consultar um profissional jurídico qualificado.

#### 9.1 RESPONSABILIDADE

Conforme já declarado pela licença do pacote, o pacote é fornecido sem qualquer garantia. Isso inclui (mas não se limita a) qualquer responsabilidade. O pacote é fornecido a você para sua conveniência, na esperança de que seja útil e que traga algum benefício para você. No entanto, usar ou implementar o pacote é uma escolha sua. Você não é obrigado a usar ou implementar o pacote, mas, quando o faz, você é responsável por essa decisão. Nem eu nem qualquer outro colaborador do pacote somos legalmente responsáveis pelas consequências das decisões que você toma, sejam elas diretas, indiretas, implícitas ou de outra natureza.

#### 9.2 TERCEIROS

Dependendo de sua configuração e implementação exatas, o pacote pode se comunicar e compartilhar informações com terceiros em alguns casos. Essas informações podem ser consideradas "[informação pessoalmente identificável](https://pt.wikipedia.org/wiki/Informa%C3%A7%C3%A3o_pessoalmente_identific%C3%A1vel)" (PII) em alguns contextos, por algumas jurisdições.

A forma como essas informações podem ser usadas por esses terceiros está sujeita às várias políticas estabelecidas por eles e está fora do escopo desta documentação. No entanto, em todos esses casos, o compartilhamento de informações com esses terceiros pode ser desativado. Se você optar por ativá-lo, é sua responsabilidade pesquisar quaisquer preocupações que possa ter com relação à privacidade, segurança, e uso de PII por esses terceiros. Se houver alguma dúvida, ou se você estiver insatisfeito com a conduta desses terceiros em relação a PII, talvez seja melhor desativar todo o compartilhamento de informações com esses terceiros.

Para fins de transparência, os tipos de informações compartilhadas e com quem estão descritos abaixo.

##### 9.2.1 URL ANALISADOR

Os URLs encontrados nos carregamentos podem ser compartilhados com a API de navegação segura do Google, dependendo de como o pacote está configurado. A API de navegação segura do Google requer as chaves de API para funcionar corretamente e, portanto, é desativada por padrão.

*Diretivas de configuração relevantes:*
- `urlscanner` -> `google_api_key`

##### 9.2.2 VIRUS TOTAL

Quando o phpMussel analisa um carregamento, os hashes desses arquivos podem ser compartilhados com a API do Virus Total, dependendo de como o pacote está configurado. Há planos para compartilhar arquivos inteiros em algum momento no futuro, mas essa funcionalidade não é suportada pelo pacote no momento. A API do Virus Total requer uma chave de API para funcionar corretamente e, portanto, está desativada por padrão.

As informações (incluindo arquivos e metadados de arquivos relacionados) compartilhadas com o Virus Total também podem ser compartilhadas com seus parceiros, afiliados, e vários outros para fins de pesquisa. Isso é descrito em mais detalhes por sua política de privacidade.

*Vejo: [Privacy Policy &ndash; VirusTotal](https://support.virustotal.com/hc/en-us/articles/115002168385-Privacy-Policy).*

*Diretivas de configuração relevantes:*
- `virustotal` -> `vt_public_api_key`

#### 9.3 REGISTRO

O registro é uma parte importante do phpMussel por vários motivos. Sem o registro, pode ser difícil diagnosticar falsos positivos, determinar exatamente o quão bem o phpMussel funciona em qualquer contexto específico, e determinar onde suas deficiências podem ser, e quais mudanças podem ser necessárias para sua configuração ou assinaturas de acordo, para que ele continue funcionando como pretendido. Não obstante, o registro pode não ser desejável para todos os usuários e permanece totalmente opcional. No phpMussel, o registro está desabilitado por padrão. Para ativá-lo, o phpMussel deve ser configurado de acordo.

Adicionalmente, se o registro é legalmente permissível, e na medida em que é legalmente permissível (por exemplo, os tipos de informações que podem ser registradas, por quanto tempo, e sob quais circunstâncias), pode variar, dependendo da jurisdição e do contexto onde a phpMussel é implementada (por exemplo, se você está operando como indivíduo, como entidade corporativa, e se está numa base comercial ou não comercial). Portanto, pode ser útil que você leia atentamente essa seção.

Existem vários tipos de registro que o phpMussel pode executar. Diferentes tipos de registro envolvem diferentes tipos de informações, por diferentes razões.

##### 9.3.0 LOGS DE ANÁLISE

Quando habilitado na configuração do pacote, o phpMussel mantém logs dos arquivos que analisa. Este tipo do registro está disponível em dois formatos diferentes:
- Arquivos de log legíveis para humanos.
- Arquivos de log serializados.

As entradas para um arquivo de log legível para humanos geralmente se parece com isso (como um exemplo):

```
Sun, 19 Jul 2020 13:33:31 +0800 Começado.
→ Verificando "ascii_standard_testfile.txt".
─→ Detectado phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)!
Sun, 19 Jul 2020 13:33:31 +0800 Terminado.
```

Uma entrada do log de análise geralmente inclui as seguintes informações:
- A data e hora em que o arquivo foi analisado.
- O nome do arquivo analisado.
- O que foi detectado no arquivo (se algo foi detectado).

*Diretivas de configuração relevantes:*
- `general` -> `scan_log`
- `general` -> `scan_log_serialized`

Quando essas diretivas são deixadas vazias, esse tipo de log permanecerá desabilitado.

##### 9.3.1 LOG DO CARREGAMENTOS

Quando habilitado na configuração do pacote, o phpMussel mantém logs dos carregamentos que foram bloqueados.

*Como um exemplo:*

```
Data: Sun, 19 Jul 2020 13:33:31 +0800
Endereço IP: 127.0.0.x
== Resultados do escaneamento (por que indicado) ==
Detectado phpMussel-Testfile.ASCII.Standard (ascii_standard_testfile.txt)!
== Reconstrução de assinaturas hash ==
dcacac499064454218823fbabff7e09b5b011c0c877ee6f215f35bffb195b6e9:654:ascii_standard_testfile.txt
Em quarentena como "1595142388-2e017ea9ac1478e45dc15794a1fc18c0.qfu".
```

Essas entradas de log geralmente incluem as seguintes informações:
- A data e a hora em que o carregamento foi bloqueado.
- O endereço IP de onde o carregamento foi originado.
- A razão pela qual o arquivo foi bloqueado (o que foi detectado).
- O nome do arquivo bloqueado.
- A soma de verificação e o tamanho do arquivo estão bloqueados.
- Se o arquivo foi colocado em quarentena, e sob qual nome interno.

*Diretivas de configuração relevantes:*
- `web` -> `uploads_log`

##### 9.3.2 REGISTRO DO FRONT-END

Esse tipo de registro está associado a tentativas de login no front-end, e ocorre apenas quando um usuário tenta efetuar login no front-end (supondo que o acesso ao front-end esteja ativado).

Uma entrada de registro do front-end contém o endereço IP do usuário que está tentando efetuar login, a data e a hora em que a tentativa ocorreu, e os resultados da tentativa (se teve sucesso ou não). Uma entrada de registro do front-end geralmente se parece com isso (como um exemplo):

```
x.x.x.x - Day, dd Mon 20xx hh:ii:ss +0000 - "admin" - Conectado.
```

*Diretivas de configuração relevantes:*
- `general` -> `frontend_log`

##### 9.3.3 ROTAÇÃO DE REGISTRO

Você pode querer apagar os registros após certo período, ou pode ser obrigado a fazê-lo por lei (ou seja, o período pelo qual você pode manter registros legalmente pode ser limitado por lei). Você pode conseguir isso incluindo marcadores de data/hora nos nomes de seus arquivos de log conforme especificado pela sua configuração de pacote (por exemplo, `{yyyy}-{mm}-{dd}.log`) e, em seguida, ativando a rotação de registro (a rotação de registro permite que você execute alguma ação nos arquivos de log quando os limites especificados são excedidos).

Por exemplo, se eu fosse legalmente obrigado a excluir registros após 30 dias, poderia especificar `{dd}.log` nos nomes dos meus arquivos de log (`{dd}` representa dias), definir o valor de `log_rotation_limit` como 30 e, em seguida, definir o valor de `log_rotation_action` como `Delete`.

Por outro lado, se você precisar reter registros por um longo período, pode optar por não usar a rotação de registros, ou pode definir o valor de `log_rotation_action` como `Archive`, para compactar arquivos de log, reduzindo assim a quantidade total de espaço em disco que eles ocupam.

*Diretivas de configuração relevantes:*
- `general` -> `log_rotation_limit`
- `general` -> `log_rotation_action`

##### 9.3.4 TRUNCAMENTO DE REGISTRO

Também é possível truncar arquivos de log individuais quando eles excedem um certo tamanho, se isso for algo que você possa precisar ou desejar fazer.

*Diretivas de configuração relevantes:*
- `general` -> `truncate`

##### 9.3.5 PSEUDONIMIZAÇÃO DE ENDEREÇOS IP

Em primeiro lugar, se você não estiver familiarizado com o termo, "pseudonimização" refere-se ao tratamento de dados pessoais de tal forma que eles não possam mais ser atribuídos a um titular de dados específico sem recorrer a informações suplementares, desde que essas informações suplementares sejam mantidas separadamente e sujeitas a medidas técnicas e organizacionais destinadas a garantir que os dados pessoais não sejam atribuídos a uma pessoa natural identificada ou identificável.

Em algumas circunstâncias, você pode ser legalmente obrigado a anonimizar ou pseudonimizar qualquer PII coletada, processada ou armazenada. Embora esse conceito exista há algum tempo, o GDPR/DSGVO menciona expressamente a "pseudonimização" e a incentiva de forma específica.

O phpMussel é capaz de pseudonimizar endereços IP ao registrá-los, se isso for algo que você possa precisar ou desejar fazer. Quando o phpMussel pseudonimiza endereços IP ao registrá-los, o último octeto dos endereços IPv4 e tudo o que vem após a segunda parte dos endereços IPv6 são representados por um "x" (na prática, arredondando os endereços IPv4 para o endereço inicial da sub-rede /24 em que se encontram e os endereços IPv6 para o endereço inicial da sub-rede /32 em que se encontram).

*Diretivas de configuração relevantes:*
- `legal` -> `pseudonymise_ip_addresses`

##### 9.3.6 ESTATISTICAS

O phpMussel é opcionalmente capaz de rastrear estatísticas como o número total de arquivos escaneados e bloqueados desde algum ponto específico no tempo. Esta funcionalidade está desativada por padrão, mas pode ser ativada através da configuração do pacote. O tipo de informação rastreada não deve ser considerado como PII.

*Diretivas de configuração relevantes:*
- `general` -> `statistics`

##### 9.3.7 ENCRIPTAÇÃO

phpMussel não criptografa seu cache ou qualquer informação de registro. A [encriptação](https://pt.wikipedia.org/wiki/Encripta%C3%A7%C3%A3o) de cache e registro pode ser introduzida no futuro, mas não há planos específicos para ela atualmente. Se você estiver preocupado com o acesso de terceiros não autorizados a partes do phpMussel que possam conter PII ou informações confidenciais, como cache ou logs, recomendo que o phpMussel não seja instalado em um local de acesso público (por exemplo, instale o phpMussel fora do diretório `public_html` padrão ou seu equivalente disponível para a maioria dos servidores web padrão) e que as permissões apropriadamente restritivas sejam impostas para o diretório em que ele reside. Se isso não for suficiente para resolver suas preocupações, configure o phpMussel para que os tipos de informações que causam suas preocupações não sejam coletados ou registrados em primeiro lugar (tal como desabilitar o registro em log).

#### 9.4 COOKIES

Quando um usuário efetua login com êxito no front-end, o phpMussel define um [cookie](https://pt.wikipedia.org/wiki/Cookie_(inform%C3%A1tica)) para poder lembrar o usuário das solicitações subsequentes (isto é, os cookies são usados para autenticar o usuário numa sessão de login). Na página de login, um aviso de cookie é exibido de forma proeminente, avisando o usuário que um cookie será definido se ele se envolver na ação relevante. Os cookies não são definidos em nenhum outro ponto da base de código.

#### 9.5 MARKETING E PUBLICIDADE

A phpMussel não coleta ou processa qualquer informação para fins de marketing ou publicidade, e nem vende nem lucra com qualquer informação coletada ou registrada. A phpMussel não é uma empresa comercial, nem está relacionada a nenhum interesse comercial, portanto, fazer essas coisas não faria sentido. Este tem sido o caso desde o início do projeto, e continua sendo o caso hoje. Além disso, fazer essas coisas seria contraproducente para o espírito e propósito do projeto como um todo, e enquanto eu continuar a manter o projeto, nunca acontecerá.

#### 9.6 POLÍTICA DE PRIVACIDADE

Em algumas circunstâncias, você pode ser legalmente obrigado a exibir claramente um link para sua política de privacidade em todas as páginas e seções do seu site. Isso pode ser importante como um meio de garantir que os usuários estejam bem informados sobre suas práticas de privacidade exatas, os tipos de PII que você coletar, e como você pretende usá-lo. Para poder incluir esse link na página "Carregar Negado" do phpMussel, é fornecida uma diretiva de configuração para especificar o URL da sua política de privacidade.

*Diretivas de configuração relevantes:*
- `legal` -> `privacy_policy`

#### 9.7 GDPR/DSGVO

O Regulamento Geral sobre a Proteção de Dados (GDPR) é um regulamento da União Europeia, que entrou em vigor em 25 de maio de 2018. O principal objetivo do regulamento é dar aos cidadãos e residentes da UE controle sobre seus próprios dados pessoais e unificar a regulamentação na UE em matéria de privacidade e dados pessoais.

O regulamento contém disposições específicas relativas ao tratamento de "[informações pessoalmente identificáveis](https://pt.wikipedia.org/wiki/Informa%C3%A7%C3%A3o_pessoalmente_identific%C3%A1vel)" (PII) de quaisquer "titulares de dados" (qualquer pessoa natural identificada ou identificável) na UE ou proveniente dela. Para estar em conformidade com o regulamento, "empresas" (conforme definido pelo regulamento), e quaisquer sistemas e processos relevantes devem implementar "[privacidade desde a concepção](https://pt.wikipedia.org/wiki/Privacidade_desde_a_concep%C3%A7%C3%A3o)" por padrão, devem usar as configurações de privacidade mais altas possíveis, devem implementar as proteções necessárias para qualquer informação armazenada ou processada (incluindo, mas não limitado a, a implementação de pseudonimização ou anonimização completa de dados), devem declarar clara e inequivocamente os tipos de dados que coletam, como os processam, por quais motivos, por quanto tempo os retêm, se compartilham esses dados com terceiros, quais tipos de dados são compartilhados com terceiros, como, por que e assim por diante.

Os dados não podem ser tratados a menos que haja uma base legal para isso, conforme definido pelo regulamento. Geralmente, isso significa que, para tratar legalmente os dados de um titular, o tratamento deve ser feito em conformidade com obrigações legais ou somente após a obtenção do consentimento explícito, informado e inequívoco do titular dos dados.

Como os aspectos da regulamentação podem evoluir ao longo do tempo, a fim de evitar a propagação de informações desatualizadas, pode ser melhor aprender sobre a regulamentação a partir de uma fonte oficial, em vez de simplesmente incluir as informações relevantes aqui na documentação do pacote (o que pode eventualmente ficar desatualizado à medida que a regulamentação evolui).

[EUR-Lex](https://eur-lex.europa.eu/) (uma parte do site oficial da União Europeia que fornece informações sobre a legislação da UE) fornece informações abrangentes sobre o GDPR/DSGVO, disponíveis em 24 idiomas diferentes (no momento da escrita deste texto) e para download em formato PDF. Recomendo vivamente ler as informações que fornecem para saber mais sobre o GDPR/DSGVO:
- [REGULAMENTO (UE) 2016/679 DO PARLAMENTO EUROPEU E DO CONSELHO](https://eur-lex.europa.eu/legal-content/PT/TXT/?uri=celex:32016R0679)

Como alternativa, há uma breve visão geral (não oficial) do GDPR/DSGVO disponível na Wikipedia:
- [Regulamento Geral sobre a Proteção de Dados](https://pt.wikipedia.org/wiki/Regulamento_Geral_sobre_a_Prote%C3%A7%C3%A3o_de_Dados)

---


Última Atualização: 28 de Dezembro de 2026 (2026.12.28).
