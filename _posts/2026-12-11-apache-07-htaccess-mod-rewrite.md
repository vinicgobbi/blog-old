---
title: "Apache #7: .htaccess e mod_rewrite"
date: 2026-12-11 18:00
categoria: Série Apache
tags: [linux, apache, servidores]
capa: assets/img/posts/2026-12-11-apache-07-htaccess-mod-rewrite/capa.svg
resumo: "No sétimo post da série sobre Apache, a gente entende o .htaccess (o que ele é, quando usar e por que ele custa caro) e coloca o mod_rewrite para trabalhar: RewriteRule, RewriteCond e flags, com exemplos de URLs amigáveis, redirecionamento de www e front controller."
---

> Este post faz parte da [Série sobre Apache](/categorias/serie-apache)

## Introdução

Sejam bem-vindos a mais um post da série sobre Apache! No [post anterior](/posts/apache-6-modulos-o-que-sao-e-como-usar), vimos o que são os módulos e prometi que um deles ia ganhar um post só para ele: o **`mod_rewrite`**.

Ele vem quase sempre acompanhado de outro personagem famoso, o arquivo **`.htaccess`**. Se você já instalou um WordPress ou um Laravel, provavelmente já esbarrou nos dois. Hoje vamos entender o que o `.htaccess` faz, por que ele pode deixar o servidor mais lento e como escrever regras de reescrita sem copiar e colar a primeira resposta que aparecer num fórum.

## O que é o .htaccess

Até aqui, toda a configuração ficou nos arquivos de `/etc/apache2`, que só o `root` pode editar e que só valem depois de um `reload`. O **`.htaccess`** é diferente: é um arquivo de configuração que fica **dentro da pasta do site**, junto com os arquivos servidos, e que o Apache lê **a cada requisição**.

Ele funciona como um `<Directory>` escrito dentro da própria pasta. Estas duas formas fazem a mesma coisa:

```apache
# Em /etc/apache2/sites-available/wiki.vinicgobbi.dev.br.conf
<Directory /var/www/wiki.vinicgobbi.dev.br/public/arquivos>
	Options -Indexes
</Directory>
```

```apache
# Em /var/www/wiki.vinicgobbi.dev.br/public/arquivos/.htaccess
Options -Indexes
```

Foi isso que fez a fama do Apache nas **hospedagens compartilhadas**: o cliente não tem acesso ao servidor, mas consegue ajustar o comportamento do próprio site só subindo um arquivo pelo FTP. E é por isso que tanto software PHP (WordPress, Laravel, Drupal...) já vem com um `.htaccess` pronto.

### AllowOverride

Só que, por padrão, o Apache do Ubuntu **ignora** qualquer `.htaccess`. Lembra deste bloco do `apache2.conf`, no terceiro post?

```apache
<Directory /var/www/>
	Options Indexes FollowSymLinks
	AllowOverride None
	Require all granted
</Directory>
```

A diretiva **`AllowOverride`** diz o que um `.htaccess` pode mudar naquela pasta. Com `None`, o Apache nem procura o arquivo. Para liberar, você escolhe o que permitir:

- **`All`:** qualquer diretiva permitida em `.htaccess`;
- **`FileInfo`:** inclui as diretivas do `mod_rewrite`, redirecionamentos e tipos de arquivo;
- **`AuthConfig`:** autenticação (usuário e senha);
- **`Indexes`:** listagem de diretórios e `DirectoryIndex`;
- **`Options`:** a diretiva `Options`.

O mais seguro é liberar só o necessário, e só na pasta que precisa:

```apache
<Directory /var/www/wiki.vinicgobbi.dev.br/public>
	AllowOverride FileInfo
</Directory>
```

> Se você colocar no `.htaccess` uma diretiva que o `AllowOverride` não permite, o Apache responde com **`500 Internal Server Error`** para qualquer página daquela pasta, e o motivo aparece no `error.log`. E, se o `AllowOverride` estiver como `None`, o arquivo é simplesmente ignorado, sem nenhum aviso.

### Quando usar

A recomendação da própria documentação do Apache é direta: **se você tem acesso à configuração principal, não use `.htaccess`**. Ele existe para quem não tem esse acesso. No seu servidor, as mesmas regras podem ir num `<Directory>` do Virtual Host. E o motivo principal é o assunto da próxima seção.

## O custo de performance

Quando o `AllowOverride` está liberado, o Apache precisa procurar um `.htaccess` **em cada pasta do caminho**, **a cada requisição**. Imagine um pedido para `/blog/2026/11/foto.png`, num site com o `DocumentRoot` em `/var/www/site/public`:

![Arquivos .htaccess que o Apache procura em uma única requisição](htaccess-custo.svg)
_Uma imagem, cinco tentativas de abrir um .htaccess, e tudo isso se repete no próximo pedido_

Para servir **uma única imagem**, o Apache tentou abrir até cinco arquivos `.htaccess`, um em cada nível. Os que existirem são lidos e interpretados **de novo**, mesmo que não tenham mudado desde o último pedido. Uma página com 50 recursos (CSS, JavaScript, imagens) multiplica isso por 50.

Já as regras na configuração principal são lidas **uma vez só**, quando o Apache sobe ou recarrega, e ficam prontas na memória.

Existe também uma questão de **segurança**: o `.htaccess` fica na mesma pasta dos arquivos do site. Se a aplicação tiver uma falha que permita escrever arquivos (o que é mais comum do que parece em plugins de CMS), o atacante pode criar um `.htaccess` e mudar o comportamento do servidor.

Então, a regra prática:

- **Servidor seu?** `AllowOverride None` e as regras no Virtual Host;
- **A aplicação depende do `.htaccess` dela?** Libere só naquela pasta, e de preferência só o tipo de diretiva que ela usa.

## mod_rewrite na prática

O **`mod_rewrite`** reescreve a URL pedida antes de o Apache decidir qual arquivo servir. Com ele dá para fazer redirecionamentos, URLs amigáveis, bloquear acessos e até repassar pedidos para outras aplicações. Primeiro, habilite o módulo:

```bash
sudo a2enmod rewrite
sudo systemctl restart apache2
```

Em qualquer contexto onde for usar, as regras começam com:

```apache
RewriteEngine On
```

### RewriteRule

A diretiva principal é a **`RewriteRule`**, que tem três partes:

```apache
RewriteRule PADRÃO SUBSTITUIÇÃO [FLAGS]
```

- **Padrão:** uma expressão regular comparada com o caminho da URL;
- **Substituição:** o novo caminho (ou uma URL completa, para redirecionar);
- **Flags:** opções entre colchetes que mudam o comportamento da regra.

Um exemplo:

```apache
RewriteRule ^/produto/([0-9]+)$ /produto.php?id=$1 [L]
```

Quando alguém pedir `/produto/42`, o padrão casa, o `([0-9]+)` captura o `42` e o `$1` coloca esse valor na substituição. O Apache passa a servir `/produto.php?id=42`, mas o **navegador continua vendo** `/produto/42` na barra de endereço. Isso é uma **reescrita interna**.

> Atenção a um detalhe que confunde muita gente: **no Virtual Host**, o caminho comparado começa com `/` (`^/produto/...`). **No `.htaccess` e no `<Directory>`**, o Apache remove o caminho da pasta antes de comparar, e a barra inicial some (`^produto/...`). Uma regra copiada de um lugar para o outro sem esse ajuste simplesmente nunca casa.

### Flags

As flags mais usadas são:

| Flag | O que faz |
| --- | --- |
| `[L]` | *Last*: para de processar as regras seguintes |
| `[R=301]` | Redireciona o navegador (externo), em vez de reescrever internamente |
| `[NC]` | *No case*: ignora maiúsculas e minúsculas no padrão |
| `[QSA]` | *Query string append*: mantém os parâmetros originais (`?a=1`) junto com os novos |
| `[F]` | *Forbidden*: responde `403` |
| `[P]` | *Proxy*: repassa o pedido para outro servidor (veremos no post de proxy reverso) |

Dá para combinar várias, separadas por vírgula: `[R=301,L]`.

### RewriteCond

A **`RewriteCond`** adiciona uma **condição** à regra logo abaixo dela. A regra só é aplicada se todas as condições forem verdadeiras:

```apache
RewriteCond %{HTTP_USER_AGENT} "BadBot" [NC]
RewriteRule ^ - [F]
```

A condição testa uma **variável** (aqui, o cabeçalho `User-Agent`) contra uma expressão regular. Se o navegador se identificar como `BadBot`, a regra responde `403`. O `^` casa com qualquer caminho, e o `-` significa "não mude a URL".

Algumas variáveis que aparecem o tempo todo:

- `%{HTTP_HOST}`: o cabeçalho `Host` (o nome do site);
- `%{HTTPS}`: `on` ou `off`;
- `%{REQUEST_URI}`: o caminho pedido;
- `%{QUERY_STRING}`: o que vem depois do `?`;
- `%{REQUEST_FILENAME}`: o caminho do arquivo no disco correspondente ao pedido.

![Como o mod_rewrite processa uma regra](rewrite-fluxo.svg)
_Apesar de virem antes no arquivo, as condições só são testadas depois que o padrão da regra casa_

E, assim como o `$1` pega os grupos do padrão da regra, o **`%1`** pega os grupos da última `RewriteCond` que casou.

### Depurando

Quando uma regra não faz o que você espera, o `mod_rewrite` pode explicar passo a passo o que está acontecendo. Coloque no Virtual Host, temporariamente:

```apache
LogLevel alert rewrite:trace3
```

Cada pedido passa a gerar várias linhas no `error.log`, mostrando cada padrão testado e cada reescrita feita. **Lembre de tirar depois**: em produção, isso enche o log rapidinho.

## Exemplos comuns

### Sem www

Muita gente quer que o site funcione com e sem o `www`, mas que exista um endereço "oficial". Para mandar todo mundo para a versão sem `www`, preservando o caminho:

```apache
RewriteEngine On
RewriteCond %{HTTP_HOST} ^www\.(.+)$ [NC]
RewriteRule ^ https://%1%{REQUEST_URI} [R=301,L]
```

A condição captura o domínio depois do `www.` no `%1`, e a regra redireciona para ele com o mesmo caminho. Funciona para qualquer domínio, sem precisar escrever o nome.

> Quando o redirecionamento é **simples**, sem condição nenhuma, prefira o `Redirect` que usamos no post de HTTPS. Ele é mais fácil de ler e mais leve. Uma alternativa sem `mod_rewrite` para o caso do `www` é ter um Virtual Host só com `ServerName www.wiki.vinicgobbi.dev.br` e um `Redirect permanent`.

### URLs amigáveis

Em vez de `/artigo.php?slug=apache-e-legal`, uma URL como `/artigo/apache-e-legal` é mais fácil de ler e de compartilhar:

```apache
RewriteEngine On
RewriteRule ^/artigo/([a-z0-9-]+)/?$ /artigo.php?slug=$1 [L,QSA]
```

O `/?` no final aceita a URL com ou sem barra, e o `QSA` preserva parâmetros extras, como em `/artigo/apache-e-legal?pagina=2`.

### Front controller

Frameworks modernos, como o Laravel, usam o padrão **front controller**: **todo pedido** que não for um arquivo de verdade (CSS, imagem...) vai para um único `index.php`, que decide o que fazer. A regra clássica é esta:

```apache
<Directory /var/www/app/public>
	RewriteEngine On
	RewriteCond %{REQUEST_FILENAME} !-f
	RewriteCond %{REQUEST_FILENAME} !-d
	RewriteRule ^ index.php [L]
</Directory>
```

- `!-f`: o caminho **não** é um arquivo existente;
- `!-d`: o caminho **não** é uma pasta existente;
- se as duas forem verdade, o pedido vai para o `index.php`.

Assim, `/css/app.css` é servido direto pelo Apache, e `/posts/apache-e-legal` vai para o PHP.

Para esse caso específico, o Apache tem uma alternativa ainda mais simples, sem `mod_rewrite`, do `mod_dir`:

```apache
<Directory /var/www/app/public>
	FallbackResource /index.php
</Directory>
```

Uma linha só, fazendo a mesma coisa. A gente vai usar isso no próximo post.

## Considerações Finais

Recapitulando: o **`.htaccess`** é uma configuração por pasta, lida a cada requisição, que só funciona onde o **`AllowOverride`** permite. Ele é ótimo para quem não tem acesso ao servidor, mas tem um custo de performance e de segurança, então no seu próprio servidor prefira o Virtual Host. Já o **`mod_rewrite`** reescreve URLs com **`RewriteRule`** (padrão, substituição e flags) e **`RewriteCond`** (condições), e resolve de redirecionamentos a front controllers.

No próximo post, o Apache finalmente deixa de servir só arquivos estáticos: vamos colocar o **PHP** para rodar, entender a diferença entre o `mod_php` e o **PHP-FPM** e, de bônus, fazer o deploy de uma aplicação Laravel.

Até lá, se você tem algum site com `.htaccess`, tenta mover as regras dele para o Virtual Host e desligar o `AllowOverride`. É um ótimo exercício para fixar o que vimos hoje!
