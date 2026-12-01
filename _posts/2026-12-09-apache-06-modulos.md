---
title: "Apache #6: Módulos, o que são e como usar"
date: 2026-12-09 18:00
categoria: Série Apache
tags: [linux, apache, servidores]
capa: assets/img/posts/2026-12-09-apache-06-modulos/capa.svg
resumo: "No sexto post da série sobre Apache, a gente entende os módulos: a diferença entre módulos estáticos e dinâmicos, o que faz a diretiva LoadModule, como habilitar e desabilitar com a2enmod e a2dismod, como ver o que está carregado e quais são os módulos mais usados no dia a dia."
---

> Este post faz parte da [Série sobre Apache](/categorias/serie-apache)

## Introdução

Sejam bem-vindos a mais um post da série sobre Apache! No [post anterior](/posts/apache-5-https-com-lets-encrypt), o Certbot configurou o HTTPS e, no meio do caminho, habilitou um tal de `mod_ssl`. E esse não é o primeiro módulo que aparece na série: já esbarramos no `mod_status`, que gera a página `/server-status`, e nos `mods-available` e `mods-enabled`, lá no segundo post.

Hoje é dia de entender de vez o que são esses **módulos**, como o Apache carrega cada um, como ligar e desligar o que você precisa e quais são os mais usados no dia a dia.

## O que são módulos

O Apache foi pensado para ser **modular** desde o começo. O "núcleo" dele faz muito pouco: abrir as portas, receber as conexões, ler a configuração e coordenar o resto. Praticamente todo o resto (HTTPS, compressão, reescrita de URLs, autenticação, proxy, PHP...) é implementado em **módulos**, pedaços de código que se encaixam no núcleo.

Isso tem duas vantagens grandes:

- **Você só carrega o que usa.** Menos código rodando significa menos memória e menos superfície de ataque;
- **Qualquer um pode criar um módulo.** É assim que surgiram o `mod_php`, o `mod_security` e centenas de outros, mantidos fora do projeto Apache.

### Estáticos e dinâmicos

Os módulos podem entrar no Apache de dois jeitos:

- **Estáticos:** são compilados **dentro** do executável do Apache. Estão sempre ativos e não dá para desligar sem recompilar;
- **Dinâmicos** (ou compartilhados): ficam em arquivos `.so` separados e são carregados **quando a configuração pede**. Dá para ligar e desligar à vontade.

Para ver os estáticos, pergunte ao próprio executável. Esta é a saída do meu servidor:

```bash
apache2 -l
```

```text
Compiled in modules:
  core.c
  mod_so.c
  mod_watchdog.c
  http_core.c
  mod_log_config.c
  mod_logio.c
  mod_version.c
  mod_unixd.c
  mod_systemd.c
```

São poucos, e todos essenciais: o núcleo, os logs, a integração com o systemd e um muito especial, o **`mod_so`**. É ele que permite carregar todos os outros módulos dinamicamente. Todo o resto, no Ubuntu, é dinâmico.

### LoadModule

Quem carrega um módulo dinâmico é a diretiva **`LoadModule`**, que recebe o nome do módulo e o caminho do arquivo `.so`:

```apache
LoadModule rewrite_module /usr/lib/apache2/modules/mod_rewrite.so
```

No Ubuntu, você praticamente nunca escreve essa linha na mão. Cada módulo tem até **dois arquivos** em `/etc/apache2/mods-available`:

- **`nome.load`:** só a linha do `LoadModule`;
- **`nome.conf`** (opcional): a configuração padrão do módulo.

Por exemplo, o `mod_deflate`, que comprime as respostas, tem os dois:

```bash
cat /etc/apache2/mods-available/deflate.load
```

```apache
LoadModule deflate_module /usr/lib/apache2/modules/mod_deflate.so
```

E é aqui que as peças do terceiro post se encaixam: o `apache2.conf` inclui primeiro todos os `mods-enabled/*.load` e depois todos os `mods-enabled/*.conf`. Ou seja, **todos os módulos são carregados antes** de qualquer configuração que dependa deles.

![Como um módulo é habilitado e carregado](modulos.svg)
_O a2enmod cria os links em mods-enabled, e o apache2.conf carrega o .load e o .conf_

## Habilitando e desabilitando

Assim como os sites e as configurações, os módulos seguem o esquema de `available` e `enabled`, com os comandos `a2enmod` e `a2dismod`. Para habilitar o `mod_headers`, por exemplo:

```bash
sudo a2enmod headers
```

```text
Enabling module headers.
To activate the new configuration, you need to run:
  systemctl restart apache2
```

Repare que, diferente do `a2ensite`, ele sugere um **`restart`**, e não um `reload`. Mudanças de módulos mexem no que está carregado na memória do Apache, e o restart garante que tudo comece do zero. Como sempre, teste antes:

```bash
sudo apache2ctl configtest
sudo systemctl restart apache2
```

Para desabilitar, o caminho inverso:

```bash
sudo a2dismod headers
```

### Dependências e conflitos

O `a2enmod` é mais esperto do que parece. Alguns módulos dependem de outros, e ele cuida disso sozinho:

```bash
sudo a2enmod proxy_http
```

```text
Considering dependency proxy for proxy_http:
Enabling module proxy.
Enabling module proxy_http.
To activate the new configuration, you need to run:
  systemctl restart apache2
```

O `mod_proxy_http` precisa do `mod_proxy`, então os dois foram habilitados. O mesmo vale para **conflitos**: só pode existir **um MPM** ativo por vez (o `prefork`, o `worker` ou o `event`, que vimos no primeiro post), e o `a2enmod` se recusa a habilitar um segundo. Esse assunto volta no post de PHP e no de performance.

### Vendo o que está carregado

Para listar **todos** os módulos carregados, estáticos e dinâmicos, use o `-M`:

```bash
sudo apache2ctl -M
```

```text
Loaded Modules:
 core_module (static)
 so_module (static)
 watchdog_module (static)
 http_module (static)
 log_config_module (static)
 ...
 deflate_module (shared)
 dir_module (shared)
 mime_module (shared)
 mpm_event_module (shared)
 rewrite_module (shared)
 ssl_module (shared)
 status_module (shared)
```

O `(static)` e o `(shared)` dizem de que tipo é cada um. Esse comando é o primeiro a rodar quando aparece um erro como este no `configtest`:

```text
AH00526: Syntax error on line 12 of /etc/apache2/sites-enabled/wiki.vinicgobbi.dev.br.conf:
Invalid command 'Header', perhaps misspelled or defined by a module not included in the server configuration
```

O Apache está dizendo que não conhece a diretiva `Header`. Ela não está errada: só pertence ao `mod_headers`, que não está habilitado. Na [página de cada diretiva](https://httpd.apache.org/docs/2.4/mod/directives.html) da documentação, o campo **Module** diz de qual módulo ela é.

### `<IfModule>`

Lembra do `<IfModule ssl_module>` no `ports.conf`? Esse contexto só aplica o que está dentro dele **se o módulo estiver carregado**. É útil em configurações que precisam funcionar com e sem um módulo:

```apache
<IfModule mod_headers.c>
	Header always set X-Content-Type-Options "nosniff"
</IfModule>
```

Ele aceita tanto o nome do módulo (`headers_module`) quanto o do arquivo-fonte (`mod_headers.c`). Mas use com moderação: se o módulo for **obrigatório** para o site funcionar, é melhor o Apache reclamar na hora do que ignorar a configuração em silêncio.

## Módulos mais usados

O Ubuntu traz mais de 140 arquivos em `mods-available`, e alguns já vêm habilitados, como o `deflate`, o `dir`, o `mime`, o `status` e o `autoindex`. Estes são os que você mais vai encontrar por aí:

| Módulo | Para que serve | Post da série |
| --- | --- | --- |
| `mod_ssl` | HTTPS | #5 |
| `mod_rewrite` | Reescrever e redirecionar URLs com regras | #7 |
| `mod_headers` | Adicionar, alterar ou remover cabeçalhos HTTP | #9 e #11 |
| `mod_deflate` | Comprimir as respostas com gzip | #12 |
| `mod_expires` | Dizer ao navegador por quanto tempo guardar cada arquivo | #12 |
| `mod_proxy` e `mod_proxy_http` | Proxy reverso para outras aplicações | #9 |
| `mod_proxy_fcgi` | Conversar com o PHP-FPM | #8 |
| `mod_http2` | Suporte ao HTTP/2 | #12 |

Alguns deles, rapidinho, só para dar o gosto:

**`mod_rewrite`**, o canivete suíço das URLs. Ganha o próximo post inteiro:

```apache
RewriteEngine On
RewriteRule ^/blog/(.*)$ /posts/$1 [R=301,L]
```

**`mod_headers`**, para mexer nos cabeçalhos da resposta. Ótimo para segurança:

```apache
Header always set X-Frame-Options "DENY"
```

**`mod_deflate`**, que já vem habilitado e comprime HTML, CSS e JavaScript automaticamente. Esta é a configuração padrão dele no Ubuntu:

```apache
<IfModule mod_filter.c>
	AddOutputFilterByType DEFLATE text/html text/plain text/xml text/css text/javascript
	AddOutputFilterByType DEFLATE application/x-javascript application/javascript application/ecmascript
	AddOutputFilterByType DEFLATE application/rss+xml
	AddOutputFilterByType DEFLATE application/wasm
	AddOutputFilterByType DEFLATE application/xml
</IfModule>
```

**`mod_expires`**, que diz ao navegador por quanto tempo ele pode reaproveitar um arquivo sem pedir de novo:

```apache
ExpiresActive On
ExpiresByType image/png "access plus 1 month"
```

### Menos é mais

Do mesmo jeito que é fácil habilitar, vale desabilitar o que você **não usa**. Um bom exemplo é o `autoindex`, responsável por aquela listagem de arquivos do terceiro post. Se nenhum site seu precisa dela, desligue de vez:

```bash
sudo a2dismod --force autoindex
sudo systemctl restart apache2
```

O `--force` é necessário porque o Ubuntu considera o `autoindex` um módulo "essencial" e pede confirmação. Menos módulos carregados significa menos memória por processo e menos código que pode ter alguma vulnerabilidade.

## Considerações Finais

Recapitulando: quase tudo no Apache é um **módulo**. Os **estáticos** vêm compilados no executável (o `apache2 -l` mostra quais), e os **dinâmicos** são carregados pela diretiva **`LoadModule`**, que no Ubuntu fica nos arquivos `.load` de `mods-available`. O **`a2enmod`** e o **`a2dismod`** cuidam dos links, das dependências e dos conflitos, e o **`apache2ctl -M`** mostra tudo que está carregado.

No próximo post, vamos mergulhar em um dos módulos mais famosos (e mais temidos): o **`mod_rewrite`**, junto com o **`.htaccess`**, aquele arquivo que fez a fama do Apache nas hospedagens compartilhadas e que pode deixar o servidor mais lento sem você perceber.

Até lá, rode um `sudo apache2ctl -M` no seu servidor e tente descobrir para que serve cada módulo da lista. Aposto que tem pelo menos um que você nem sabia que estava ali!
