---
title: "Apache #3: Entendendo a configuração"
date: 2026-12-02 18:00
categoria: Série Apache
tags: [linux, apache, servidores]
capa: assets/img/posts/2026-12-02-apache-03-configuracao/capa.svg
resumo: "No terceiro post da série sobre Apache, a gente abre a caixa-preta da configuração: como funcionam as diretivas, o que são os contextos <Directory>, <Files> e <Location>, em que ordem eles são aplicados e como o Apache junta tantos arquivos com Include e o esquema de available/enabled. E, de quebra, resolve o aviso AH00558."
---

> Este post faz parte da [Série sobre Apache](/categorias/serie-apache)

## Introdução

Sejam bem-vindos a mais um post da série sobre Apache! No [post anterior](/posts/apache-2-instalacao-e-primeiro-contato), instalamos o Apache, passeamos pela estrutura de diretórios e colocamos um Hello World no ar. Mas teve uma coisa que ficou para trás: a gente ainda não abriu nenhum arquivo de configuração para entender o que está escrito lá dentro.

É isso que vamos fazer hoje. Vamos ver como é uma **diretiva**, o que são os **contextos** (aqueles blocos `<Directory>`, `<Location>` e companhia), em que **ordem** o Apache aplica tudo isso e como ele junta dezenas de arquivos em uma configuração só. No final, a gente usa tudo isso para se livrar daquele aviso `AH00558` que aparece no `configtest`.

Esse é o post mais "conceitual" da parte prática da série, mas é o que vai fazer todos os próximos fazerem sentido. Bora?

## Diretivas

A configuração do Apache é, basicamente, uma lista de **diretivas**: instruções de uma linha, com um **nome** seguido de um ou mais **valores**. Para começar, vamos abrir o arquivo do site padrão, aquele que mostrou o "It works!" no post anterior. Ele tem muitos comentários, então este comando mostra só as linhas que importam:

```bash
grep -vE '^\s*(#|$)' /etc/apache2/sites-available/000-default.conf
```

```apache
<VirtualHost *:80>
	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/html
	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

Cada linha de dentro é uma diretiva. A `DocumentRoot`, por exemplo, diz qual pasta do disco tem os arquivos do site, e a `ErrorLog` diz onde gravar os erros. Esse `${APACHE_LOG_DIR}` é uma variável que vem do arquivo `envvars`, que vimos no post anterior, e vale `/var/log/apache2`.

As regras de escrita são poucas:

- **uma diretiva por linha**, no formato `Nome valor1 valor2...`;
- o **nome não diferencia maiúsculas de minúsculas** (`DocumentRoot` e `documentroot` funcionam igual), mas os **valores podem diferenciar**, como caminhos de arquivos;
- valores com espaços vão **entre aspas**: `DocumentRoot "/var/www/meu site"`;
- uma linha muito longa pode continuar na próxima terminando com `\`;
- **comentários** começam com `#` e precisam ocupar a **linha inteira**. Diferente de muitas linguagens, o Apache não aceita comentário no fim de uma diretiva, e um `Listen 80 # porta http` dá erro.

### Três diretivas para conhecer agora

Algumas diretivas aparecem em qualquer configuração. Estas três já estão no seu servidor:

**`Listen`** diz em qual porta (e, opcionalmente, em qual IP) o Apache fica esperando conexões. Ela fica no `ports.conf`:

```apache
Listen 80

<IfModule ssl_module>
	Listen 443
</IfModule>
```

Esse `<IfModule>` é um bloco condicional: o `Listen 443` só vale se o módulo de SSL estiver ativo. Ou seja, a porta do HTTPS só abre quando o HTTPS for configurado, lá no quinto post.

**`DocumentRoot`** é a pasta do disco que corresponde à raiz do site. Com `DocumentRoot /var/www/html`, a URL `/blog/foto.png` vira o arquivo `/var/www/html/blog/foto.png`.

**`ServerName`** é o nome do servidor (ou do site), como `www.exemplo.com.br`. Ele é usado quando o Apache precisa montar uma URL para ele mesmo, por exemplo num redirecionamento, e vai ser a peça principal dos **Virtual Hosts** no próximo post. Repare que ela **não está em lugar nenhum** da configuração padrão. É exatamente disso que o aviso `AH00558` reclama: sem um `ServerName`, o Apache tenta adivinhar o próprio nome e avisa que não conseguiu.

> A [documentação oficial](https://httpd.apache.org/docs/2.4/mod/directives.html) tem uma página para cada diretiva, sempre com os campos **Syntax**, **Default**, **Context** e **Module**. O campo **Context** diz **onde** aquela diretiva pode ser usada, e é justamente o assunto da próxima seção.

## Contextos

Nem toda diretiva vale para o servidor inteiro. Muitas vezes você quer que uma regra se aplique só a uma pasta, só a um tipo de arquivo ou só a um endereço. Para isso existem os **contextos**, que no arquivo aparecem como blocos parecidos com tags de HTML.

Os três mais importantes são:

- **`<Directory>`:** aplica as diretivas a uma **pasta do disco** e a tudo que está dentro dela;
- **`<Files>`:** aplica as diretivas a **arquivos com um certo nome**, estejam eles em qualquer pasta;
- **`<Location>`:** aplica as diretivas a um **caminho da URL**, independentemente de existir um arquivo correspondente no disco.

![Diferença entre Directory e Location](directory-location.svg)
_`<Location>` olha para a URL pedida; `<Directory>` e `<Files>` olham para o arquivo no disco_

Cada um deles tem uma versão que aceita **expressões regulares**: `<DirectoryMatch>`, `<FilesMatch>` e `<LocationMatch>`. E o `<VirtualHost>` que apareceu no `000-default.conf` também é um contexto, que a gente vai destrinchar no próximo post.

### `<Directory>`: regras por pasta

Abra o `/etc/apache2/apache2.conf` e procure pelos blocos `<Directory>`. Você vai encontrar estes três:

```apache
<Directory />
	Options FollowSymLinks
	AllowOverride None
	Require all denied
</Directory>

<Directory /usr/share>
	AllowOverride None
	Require all granted
</Directory>

<Directory /var/www/>
	Options Indexes FollowSymLinks
	AllowOverride None
	Require all granted
</Directory>
```

Eles mostram uma ideia muito importante de segurança: o primeiro bloco vale para **o disco inteiro** (`/`) e **nega tudo** com `Require all denied`. Os outros dois liberam (`Require all granted`) apenas as pastas que realmente devem ser servidas. Ou seja, se por algum erro de configuração o Apache apontar para `/etc`, ele responde com `403` em vez de entregar os seus arquivos de sistema.

A diretiva `Options` liga ou desliga funcionalidades por pasta. O `Indexes` liberado em `/var/www/` faz o Apache **listar o conteúdo** de uma pasta que não tem `index.html`. Para ver isso acontecendo, crie uma pasta com alguns arquivos:

```bash
sudo mkdir /var/www/html/arquivos
sudo touch /var/www/html/arquivos/{notas.txt,backup.zip,senhas.txt}
```

Acessando `http://192.168.15.150/arquivos/`, aparece uma página "Index of /arquivos" com a lista de tudo que está lá dentro, `senhas.txt` incluído. Não é algo que você quer em produção! Para desligar, edite o `/etc/apache2/sites-available/000-default.conf` e coloque um bloco `<Directory>` dentro do `<VirtualHost>`:

```apache
<VirtualHost *:80>
	ServerAdmin webmaster@localhost
	DocumentRoot /var/www/html

	<Directory /var/www/html>
		Options -Indexes
	</Directory>

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

O `-` na frente de `Indexes` significa "tire essa opção do que já estava valendo", mantendo as outras (como o `FollowSymLinks`). Agora o de sempre:

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
```

E a mesma URL passa a responder `403 Forbidden`. Os arquivos continuam acessíveis por quem souber o nome exato, mas a listagem sumiu.

### `<Files>`: regras por nome de arquivo

O `<Files>` não se importa com a pasta, só com o **nome** do arquivo. O próprio `apache2.conf` tem um exemplo, na versão com expressão regular:

```apache
<FilesMatch "^\.ht">
	Require all denied
</FilesMatch>
```

Ele bloqueia qualquer arquivo cujo nome começa com `.ht`, como o `.htaccess` e o `.htpasswd`, que guardam configurações e senhas e nunca devem ser baixados por um visitante. No mesmo estilo, dá para bloquear aquele `senhas.txt` em qualquer lugar do site:

```apache
<Files "senhas.txt">
	Require all denied
</Files>
```

### `<Location>`: regras por URL

O `<Location>` trabalha com o **caminho da URL**, e é útil justamente para coisas que **não existem como arquivo** no disco. O Ubuntu já vem com um exemplo ativo, no arquivo `/etc/apache2/mods-enabled/status.conf`:

```apache
<Location /server-status>
	SetHandler server-status
	Require local
</Location>
```

Não existe nenhuma pasta `/var/www/html/server-status`. Quando alguém acessa essa URL, o Apache entrega uma página gerada por ele mesmo, com estatísticas do servidor. E o `Require local` deixa ela acessível **só a partir da própria máquina**. Faça o teste: no servidor, rode `curl http://localhost/server-status` e veja a página; do seu computador, o mesmo endereço pelo IP responde `403`.

> Para proteger **arquivos**, use `<Directory>` ou `<Files>`, e não `<Location>`. O mesmo arquivo pode ser alcançado por URLs diferentes (com barras duplicadas, maiúsculas, links simbólicos...), e uma regra em `<Location>` pode deixar alguma dessas portas aberta. A própria documentação do Apache faz esse alerta.

### A ordem de aplicação

Quando vários contextos valem para a mesma requisição, o Apache não aplica na ordem em que eles aparecem no arquivo. Ele junta tudo em **etapas**, sempre nesta sequência:

![Ordem em que o Apache aplica os contextos](ordem-contextos.svg)
_Cada etapa pode sobrescrever o que foi definido nas anteriores_

1. **`<Directory>`** (e os arquivos `.htaccess`), do caminho **mais curto** para o mais longo. Por isso o `<Directory />` que nega tudo é aplicado antes do `<Directory /var/www/>` que libera;
2. **`<DirectoryMatch>`**, com expressões regulares;
3. **`<Files>`** e **`<FilesMatch>`**;
4. **`<Location>`** e **`<LocationMatch>`**;
5. **`<If>`**, um contexto com condições que a gente não vai usar por enquanto.

A regra de ouro é: **quem é aplicado depois ganha**. Na prática, isso significa que um `<Location>` sobrescreve um `<Directory>`. Se você negar o acesso a uma pasta com `<Directory>` e, em outro arquivo, alguém colocar um `Require all granted` em um `<Location />`, a pasta fica **liberada**, porque o `<Location>` vem por último. Mais um motivo para não usar `<Location>` com arquivos do disco.

Ah, e os contextos que estão **dentro** de um `<VirtualHost>` são aplicados depois dos equivalentes de fora dele. Assim, cada site consegue ajustar as regras globais, que foi exatamente o que fizemos com o `Options -Indexes`.

## Organizando os arquivos

Agora que sabemos ler uma diretiva, falta entender como o Apache sabe **quais arquivos** ler. Tudo começa no `apache2.conf`. Se você procurar por `Include` nele, vai encontrar estas linhas:

```apache
IncludeOptional mods-enabled/*.load
IncludeOptional mods-enabled/*.conf
Include ports.conf
IncludeOptional conf-enabled/*.conf
IncludeOptional sites-enabled/*.conf
```

A diretiva `Include` faz o Apache ler outro arquivo naquele ponto, como se o conteúdo dele estivesse escrito ali. O `IncludeOptional` é igual, mas não dá erro se o padrão não encontrar nenhum arquivo. Ou seja, a configuração inteira do Apache é **um arquivo grande**, montado a partir de vários pedaços:

![Como o apache2.conf inclui os outros arquivos](includes.svg)
_O apache2.conf inclui só as pastas *-enabled, que por sua vez são links para as *-available_

Repare em dois detalhes:

- O Apache só lê as pastas **`*-enabled`**. O que está em `*-available` existe, mas fica ignorado até ser habilitado.
- Os arquivos de cada pasta são lidos em **ordem alfabética**. É por isso que o site padrão se chama `000-default.conf`: os zeros garantem que ele seja carregado primeiro. Isso vai ser importante no próximo post.

Para ver a lista completa de arquivos incluídos, na ordem em que o Apache lê, existe um comando:

```bash
sudo apache2ctl -t -D DUMP_INCLUDES
```

```text
Included configuration files:
  (*) /etc/apache2/apache2.conf
    (146) /etc/apache2/mods-enabled/access_compat.load
    (146) /etc/apache2/mods-enabled/alias.load
    ...
    (147) /etc/apache2/mods-enabled/status.conf
    (150) /etc/apache2/ports.conf
    (222) /etc/apache2/conf-enabled/charset.conf
    (222) /etc/apache2/conf-enabled/localized-error-pages.conf
    (222) /etc/apache2/conf-enabled/other-vhosts-access-log.conf
    (222) /etc/apache2/conf-enabled/security.conf
    (222) /etc/apache2/conf-enabled/serve-cgi-bin.conf
    (225) /etc/apache2/sites-enabled/000-default.conf
```

O número entre parênteses é a **linha do `apache2.conf`** que mandou incluir aquele arquivo. Dá para ver direitinho a ordem: primeiro os módulos (linhas 146 e 147), depois as portas (150), as configurações globais (222) e, por último, os sites (225).

### available, enabled e os comandos a2*

Como vimos no post anterior, o conteúdo das pastas `*-enabled` são apenas **links simbólicos** para os arquivos de `*-available`:

```bash
ls -l /etc/apache2/sites-enabled/
```

```text
lrwxrwxrwx 1 root root 35 nov 29 14:02 000-default.conf -> ../sites-available/000-default.conf
```

Dá para criar e apagar esses links na mão com o `ln -s`, mas o Ubuntu vem com comandos que fazem isso por você:

| Tipo | Habilitar | Desabilitar |
| --- | --- | --- |
| Sites | `a2ensite` | `a2dissite` |
| Configurações | `a2enconf` | `a2disconf` |
| Módulos | `a2enmod` | `a2dismod` |

O nome é uma abreviação de "**a**pache**2** **en**able **site**", e por aí vai. A grande vantagem desse esquema é que, para tirar um site do ar, você não precisa apagar a configuração dele: um `a2dissite` remove o link, e um `a2ensite` traz ele de volta quando quiser.

> **E no Fedora ou no RHEL?** Lá não existem as pastas `*-available`/`*-enabled` nem os comandos `a2*`. O `httpd.conf` inclui todos os arquivos `*.conf` da pasta `/etc/httpd/conf.d/`. Para desativar um deles, o jeito é mover para fora da pasta ou renomear, por exemplo para `site.conf.desativado`.

### Resolvendo o AH00558

Hora de juntar tudo! O aviso `AH00558` pede um `ServerName` **global**, ou seja, fora de qualquer `<VirtualHost>`. Daria para colocar essa linha direto no `apache2.conf`, mas uma boa prática é **não mexer nos arquivos que vêm com o pacote**. Assim, quando o Ubuntu atualizar o Apache, não tem conflito com as suas alterações.

O lugar certo para uma configuração global é o `conf-available`. Crie um arquivo novo lá:

```bash
echo 'ServerName localhost' | sudo tee /etc/apache2/conf-available/servername.conf
```

Habilite com o `a2enconf` (repare que vai sem o `.conf` no final):

```bash
sudo a2enconf servername
```

```text
Enabling conf servername.
To activate the new configuration, you need to run:
  systemctl reload apache2
```

E, antes de seguir a sugestão dele, o teste:

```bash
sudo apache2ctl configtest
```

```text
Syntax OK
```

Sem aviso nenhum! Agora sim:

```bash
sudo systemctl reload apache2
```

> Usei `localhost` porque esse é só o nome "de reserva" do servidor. Cada site vai ter o seu próprio `ServerName` dentro do `<VirtualHost>`, como a gente vai ver no próximo post.

## Considerações Finais

Recapitulando: a configuração do Apache é feita de **diretivas**, uma por linha, como `Listen`, `DocumentRoot` e `ServerName`. Os **contextos** limitam onde elas valem: `<Directory>` para pastas, `<Files>` para nomes de arquivos e `<Location>` para URLs, aplicados sempre nessa ordem, com o último ganhando. E o `apache2.conf` monta tudo com `Include`, lendo só o que está nas pastas `*-enabled`, que você controla com os comandos `a2en*` e `a2dis*`.

Com isso, aquela pasta `/etc/apache2` deixa de ser uma caixa-preta. E o aviso `AH00558`, que aparecia desde o primeiro `configtest`, finalmente sumiu.

No próximo post, a gente usa tudo isso para fazer algo muito útil: hospedar **vários sites no mesmo servidor** com os **Virtual Hosts**. Lembra do cabeçalho `Host` do primeiro post? É ali que ele volta para a história.

Até lá, experimenta abrir o `apache2.conf` e os arquivos de `mods-enabled` e tenta identificar o contexto de cada diretiva. Agora você já sabe ler eles!
