---
title: "Apache #10: Logs e troubleshooting"
date: 2026-12-18 18:00
categoria: Série Apache
tags: [linux, apache, servidores, logs]
capa: assets/img/posts/2026-12-18-apache-10-logs-troubleshooting/capa.svg
resumo: "No décimo post da série sobre Apache, a gente aprende a investigar problemas: onde ficam os logs e como o logrotate cuida deles, como ler cada campo do access.log, como criar formatos personalizados com o tempo de resposta e como descobrir a causa dos erros 403, 404, 500, 502 e 503."
---

> Este post faz parte da [Série sobre Apache](/categorias/serie-apache)

## Introdução

Sejam bem-vindos a mais um post da série sobre Apache! Desde o segundo post, venho repetindo a mesma frase: **quando der erro, a resposta quase sempre está no `error.log`**. Já espiamos os logs algumas vezes ao longo da série, mas hoje eles são o assunto principal.

Vamos ver onde ficam os logs e como eles são organizados, entender cada campo de uma linha do `access.log`, criar um formato personalizado que mostra quanto tempo cada requisição levou e, por fim, montar um roteiro para investigar os erros que mais aparecem no dia a dia.

## Onde ficam os logs

Como vimos no segundo post, os logs do Apache ficam em `/var/log/apache2`. Esta é a pasta do meu servidor:

```bash
sudo ls -lh /var/log/apache2/
```

```text
-rw-r----- 1 root adm    0 Nov 28 02:59 access.log
-rw-r----- 1 root adm 3.8K Jul  6 10:14 access.log.1
-rw-r----- 1 root adm    0 Nov 28 02:59 error.log
-rw-r----- 1 root adm  14K Nov 30 08:45 error.log.1
-rw-r----- 1 root adm  630 Nov 26 00:08 error.log.2.gz
-rw-r----- 1 root adm  729 Nov 25 00:57 error.log.3.gz
...
-rw-r----- 1 root adm 1.4K Nov 14 00:57 error.log.14.gz
-rw-r----- 1 root adm    0 Nov 28 02:59 other_vhosts_access.log
-rw-r----- 1 root adm 1.4M Nov 30 19:36 other_vhosts_access.log.1
-rw-r----- 1 root adm  21K Nov 26 00:08 other_vhosts_access.log.2.gz
...
```

São vários arquivos para cada log, com números e alguns comprimidos. Quem faz isso é o **logrotate**.

### O logrotate

Se ninguém mexesse nos logs, eles cresceriam para sempre, até lotar o disco. O **logrotate** é um utilitário do sistema que, de tempos em tempos, "gira" os arquivos: o log atual vira `.1`, o `.1` vira `.2` (e é comprimido), e assim por diante, até um limite. A configuração para o Apache fica em `/etc/logrotate.d/apache2`:

```text
/var/log/apache2/*.log {
	daily
	missingok
	rotate 14
	compress
	delaycompress
	notifempty
	create 640 root adm
	sharedscripts
	...
	postrotate
		if pgrep -f ^/usr/sbin/apache2 > /dev/null; then
			invoke-rc.d apache2 reload 2>&1 | logger -t apache2.logrotate
		fi
	endscript
}
```

- **`daily`** e **`rotate 14`:** gira todo dia e guarda 14 arquivos, ou seja, duas semanas de histórico;
- **`compress`** e **`delaycompress`:** comprime os antigos, mas deixa o `.1` sem comprimir, porque ele ainda é consultado com frequência;
- **`postrotate`:** depois de girar, dá um `reload` no Apache, para ele começar a escrever no arquivo novo.

Na prática, isso significa duas coisas: o log de **ontem** está no `.1`, e para ler os mais antigos, use as versões com `z` dos comandos, que leem arquivos comprimidos direto:

```bash
sudo zcat /var/log/apache2/error.log.3.gz
sudo zgrep ' 500 ' /var/log/apache2/access.log.*.gz
```

### Logs de cada site

Desde o post de Virtual Hosts, cada site tem os seus próprios logs, definidos com `ErrorLog` e `CustomLog`. E o `other_vhosts_access.log` guarda os acessos dos Virtual Hosts que **não** definiram um `CustomLog` próprio. No meu servidor, ele é de longe o maior arquivo, porque os sites que estão atrás do proxy não têm log separado.

### Quando o Apache nem sobe

Se o Apache não consegue iniciar, ele às vezes não chega nem a abrir o `error.log`. Nesse caso, as mensagens vão para o **journal** do systemd:

```bash
sudo journalctl -u apache2 -n 50 --no-pager
```

O `-n 50` mostra as últimas 50 linhas. Erros de sintaxe na configuração, portas já em uso por outro programa e certificados que não existem aparecem aqui.

## Lendo o access.log

O formato padrão do `access.log` é o **`combined`**, definido no `apache2.conf` com a diretiva `LogFormat`:

```apache
LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combined
```

Cada `%` é uma informação da requisição. Uma linha real fica assim:

![Os campos de uma linha do access.log](anatomia-access-log.svg)
_Cada pedaço da linha corresponde a um código do LogFormat_

| Código | Campo | Exemplo |
| --- | --- | --- |
| `%h` | IP do cliente | `192.168.15.10` |
| `%l` | Identidade (quase sempre `-`) | `-` |
| `%u` | Usuário autenticado, se houver | `-` |
| `%t` | Data e hora | `[30/Nov/2026:14:21:07 -0300]` |
| `%r` | A linha da requisição | `GET /posts/apache HTTP/1.1` |
| `%>s` | Status da resposta | `200` |
| `%O` | Bytes enviados, com cabeçalhos | `5133` |
| `%{Referer}i` | Página de onde o visitante veio | `https://www.google.com/` |
| `%{User-Agent}i` | Navegador ou programa | `Mozilla/5.0 (X11; Linux x86_64) ...` |

### Comandos úteis

Como cada campo fica numa posição fixa, separada por espaços, dá para tirar estatísticas rápidas só com ferramentas do terminal. Quantas respostas de cada status?

```bash
sudo awk '{print $9}' /var/log/apache2/access.log | sort | uniq -c | sort -rn
```

```text
   1874 200
    211 304
     97 404
     12 301
      3 500
```

Quais são os IPs que mais fizeram pedidos?

```bash
sudo awk '{print $1}' /var/log/apache2/access.log | sort | uniq -c | sort -rn | head
```

Quais páginas estão dando `404`?

```bash
sudo awk '$9 == 404 {print $7}' /var/log/apache2/access.log | sort | uniq -c | sort -rn | head
```

Esse último costuma revelar duas coisas: links quebrados no seu site e **robôs** procurando `/wp-login.php`, `/.env` e `/phpmyadmin` em todo servidor que encontram pela frente. Se o seu servidor está na internet, eles vão aparecer, pode apostar.

## Formatos personalizados

O `combined` é bom, mas falta uma informação valiosa: **quanto tempo** cada requisição levou. Com a diretiva `LogFormat`, dá para criar um formato novo. Crie o arquivo `/etc/apache2/conf-available/log-tempo.conf`:

```apache
LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\" %{ms}T ms" combined_tempo
```

É o `combined` com um campo a mais no final: o **`%{ms}T`**, o tempo total da requisição em milissegundos. Habilite com `sudo a2enconf log-tempo` e use o novo formato no Virtual Host, trocando o `combined` do `CustomLog`:

```apache
CustomLog ${APACHE_LOG_DIR}/app.vinicgobbi.dev.br-access.log combined_tempo
```

Depois do `reload`, as linhas ganham o tempo no final:

```text
192.168.15.10 - - [30/Nov/2026:15:02:11 -0300] "GET /api/posts HTTP/1.1" 200 2381 "-" "curl/8.14.1" 184 ms
```

Agora dá para descobrir as **requisições mais lentas**, que normalmente são o melhor ponto de partida para melhorar uma aplicação:

```bash
sudo awk '{print $(NF-1), $7}' /var/log/apache2/app.vinicgobbi.dev.br-access.log | sort -rn | head
```

Outros códigos úteis para formatos personalizados:

- **`%v`:** o `ServerName` do Virtual Host que atendeu (é o que o formato `vhost_combined` do `other_vhosts_access.log` usa);
- **`%D`:** o tempo em microssegundos;
- **`%{X-Forwarded-For}i`:** o IP real do visitante, quando o Apache está atrás de outro proxy ou de uma CDN.

### Deixando coisas de fora

Ferramentas de monitoramento, como o Uptime Kuma do post anterior, fazem um pedido a cada minuto, e isso enche o log de linhas inúteis. Dá para marcar esses pedidos com o `SetEnvIf` e deixar de fora com uma condição no `CustomLog`:

```apache
SetEnvIf User-Agent "Uptime-Kuma" nao_logar
CustomLog ${APACHE_LOG_DIR}/app.vinicgobbi.dev.br-access.log combined_tempo env=!nao_logar
```

O `env=!nao_logar` significa "só registra se a variável `nao_logar` **não** estiver definida".

### Mais detalhes no error.log

O nível de detalhe do `error.log` é controlado pela diretiva **`LogLevel`**, que no Ubuntu vem como `warn`. Dá para aumentar só para um módulo, sem inundar o log com o resto, como fizemos com o `mod_rewrite` no sétimo post:

```apache
LogLevel warn proxy:debug
```

## Erros comuns

Com os logs em mãos, este é o roteiro que eu sigo para cada um dos erros mais comuns.

![Roteiro de investigação dos erros mais comuns](erros-comuns.svg)
_Para cada erro, a primeira coisa a olhar_

### 403 Forbidden

O Apache **encontrou** o que foi pedido, mas **não vai entregar**. As causas mais comuns têm mensagens bem diferentes no `error.log`:

```text
AH00132: file permissions deny server access: /var/www/html/index.html
```

O `www-data` não tem permissão de **leitura** no arquivo, ou de **execução** (entrar) em alguma pasta do caminho. Foi o `403` que provocamos de propósito no segundo post. Para conferir as permissões de cada pasta do caminho de uma vez, o `namei` é ótimo:

```bash
namei -l /var/www/wiki.vinicgobbi.dev.br/public/index.html
```

```text
AH01630: client denied by server configuration: /var/www/wiki.vinicgobbi.dev.br/public/
```

Uma regra de configuração está negando o acesso: um `Require all denied`, um `Require local`, um `<Location>` que sobrescreveu um `<Directory>`... Lembre da ordem de aplicação dos contextos, do terceiro post.

```text
AH01276: Cannot serve directory /var/www/wiki.vinicgobbi.dev.br/public/: No matching DirectoryIndex (index.html,index.cgi,index.pl,index.php,index.xhtml,index.htm) found, and server-generated directory index forbidden by Options directive
```

A pasta não tem `index.html` e a listagem de arquivos está desligada (o `Options -Indexes` do terceiro post). Normalmente significa que o arquivo foi parar na pasta errada.

### 404 Not Found

O Apache procurou e **não achou**. Por padrão, o `404` nem aparece no `error.log`, só no `access.log`. O que costuma estar errado:

- o **`DocumentRoot`** aponta para outra pasta. Confira com o `sudo apache2ctl -S` **qual Virtual Host** está atendendo: talvez seja o padrão, e não o seu;
- uma regra de **reescrita** está mandando o pedido para um caminho que não existe. Ative o `rewrite:trace3`;
- maiúsculas e minúsculas: no Linux, `Foto.png` e `foto.png` são arquivos diferentes.

### 500 Internal Server Error

Algo deu errado **ao processar** o pedido. As duas causas mais comuns:

- **Um `.htaccess` inválido** ou com uma diretiva que o `AllowOverride` não permite. O `error.log` mostra o arquivo exato:

```text
[core:alert] /var/www/app/public/.htaccess: Invalid command 'RewriteEngine', perhaps misspelled or defined by a module not included in the server configuration
```

- **Um erro na aplicação**, como uma exceção no PHP. Aqui o `error.log` do Apache ajuda pouco, e o lugar certo é o log **da aplicação**: no Laravel, o `storage/logs/laravel.log`.

### 502 Bad Gateway e 503 Service Unavailable

Esses dois só aparecem quando o Apache está **repassando** o pedido para outra aplicação, seja um proxy reverso ou o PHP-FPM. Eles querem dizer que o problema está **atrás** do Apache:

- **`503`:** o Apache **não conseguiu se conectar** à aplicação. É o `Connection refused` que vimos no post anterior, quando paramos o servidor do Python. A aplicação está parada, escutando em outra porta ou o socket do FPM está num caminho diferente;
- **`502`:** o Apache **conseguiu se conectar**, mas a resposta veio inválida ou não veio. A aplicação travou no meio, fechou a conexão ou demorou mais que o limite.

Para esses, o roteiro é sempre o mesmo: a aplicação está rodando (`systemctl status`, `docker ps`)? Ela responde **direto**, sem o Apache (`curl http://127.0.0.1:8000/`)? Se responder, o problema está na configuração do proxy. Se não responder, está na aplicação, e os logs dela vão dizer o porquê.

## Considerações Finais

Recapitulando: os logs ficam em `/var/log/apache2` e são girados todo dia pelo **logrotate**, que guarda duas semanas de histórico. O **`access.log`** registra cada requisição no formato **`combined`**, que dá para personalizar com o **`LogFormat`** (incluindo o tempo de resposta com o `%{ms}T`). O **`error.log`** explica o porquê de cada erro, e o **`journalctl`** cobre os casos em que o Apache nem sobe. E cada erro tem o seu suspeito principal: permissão ou configuração no **`403`**, o caminho no **`404`**, o `.htaccess` ou a aplicação no **`500`**, e a aplicação por trás do proxy no **`502`** e no **`503`**.

Lembra daqueles robôs procurando `/.env` e `/wp-login.php` no seu `access.log`? No próximo post, vamos dificultar a vida deles: **segurança e hardening**, escondendo informações do servidor, adicionando cabeçalhos de segurança, revisando permissões e conhecendo o AppArmor e o `mod_security`.

Até lá, roda aquele comando dos `404` no seu servidor. Se ele estiver na internet, aposto que vai ter alguém procurando um WordPress que nunca existiu!
