---
title: "Apache #12: Performance"
date: 2026-12-23 18:00
categoria: Série Apache
tags: [linux, apache, servidores, performance]
capa: assets/img/posts/2026-12-23-apache-12-performance/capa.svg
resumo: "No último post da série sobre Apache, a gente fala de performance: como escolher e ajustar o MPM (prefork, worker ou event), comprimir as respostas com mod_deflate e mod_brotli, configurar cache com mod_expires e mod_cache e, para não ficar no achismo, medir tudo com o ab num benchmark real no homelab."
---

> Este post faz parte da [Série sobre Apache](/categorias/serie-apache)

## Introdução

Sejam bem-vindos ao último post da série sobre Apache! Ao longo de onze posts, o nosso servidor saiu de um "It works!" para sites com HTTPS, PHP, aplicações atrás de um proxy reverso, logs organizados e várias camadas de segurança. Falta uma coisa: fazer tudo isso **rápido**.

Hoje vamos voltar a um assunto do [primeiro post](/posts/apache-1-o-que-e-um-servidor-web-e-onde-o-apache-entra), os **MPMs**, agora com a mão na massa. Depois, vamos **comprimir** as respostas, ensinar o navegador a fazer **cache** e, o mais importante, **medir**. Otimização sem medição é só palpite, então todos os números deste post vêm de testes reais no meu homelab.

## MPMs

Lembrando o primeiro post: o **MPM** (*Multi-Processing Module*) é o módulo que decide **como o Apache atende as conexões**. Só pode ter um ativo, e existem três:

- **prefork:** um **processo** por conexão. O mais isolado, e o que mais gasta memória;
- **worker:** alguns processos, cada um com várias **threads**, e cada thread atende uma conexão;
- **event:** parecido com o `worker`, mas uma thread não fica presa a uma conexão que está só esperando (como no *keep-alive*, que vamos ver no benchmark). É o padrão do Ubuntu e a melhor escolha na grande maioria dos casos.

Para saber qual está ativo:

```bash
apache2ctl -V | grep -i mpm
```

```text
Server MPM:     prefork
```

Pois é, no meu servidor é o `prefork`. Como vimos no post de PHP, o `mod_php` está instalado e exige o `prefork`. E dá para ver o custo disso na memória:

```bash
ps -C apache2 -o rss= | awk '{s+=$1; n++} END {printf "%d processos, média %.1f MB\n", n, s/n/1024}'
```

```text
11 processos, média 31.0 MB
```

Cada processo carrega o interpretador PHP inteiro, mesmo os que só estão servindo uma imagem. Com o PHP-FPM e o `event`, os processos do Apache ficam bem mais leves, e cada um atende dezenas de conexões com as suas threads.

> Essa conta superestima um pouco o uso real, porque parte da memória é compartilhada entre os processos. Mas serve muito bem para comparar antes e depois.

### O prefork também desliga o HTTP/2

Outro efeito colateral do `prefork`: o **HTTP/2**, que permite ao navegador baixar vários arquivos ao mesmo tempo pela mesma conexão, **não funciona** com ele. O `mod_http2` até carrega, mas o Apache avisa no `error.log`:

```text
AH10034: The mpm module (prefork.c) is not supported by mod_http2. The mpm determines how things are processed in your server. HTTP/2 has more demands in this regard and the currently selected mpm will just not do. This is an advisory warning. Your server will continue to work, but the HTTP/2 protocol will be inactive.
```

Com o `event`, basta habilitar o módulo (`sudo a2enmod http2`), e a configuração padrão do Ubuntu já liga o protocolo:

```apache
Protocols h2 h2c http/1.1
```

Mais um motivo para trocar o `mod_php` pelo PHP-FPM.

### Ajustando o MPM

Cada MPM tem o seu arquivo em `mods-available`. Esta é a configuração padrão do `event` no Ubuntu:

```apache
StartServers            2
MinSpareThreads         25
MaxSpareThreads         75
ThreadLimit             64
ThreadsPerChild         25
MaxRequestWorkers       150
MaxConnectionsPerChild  0
```

A diretiva que mais importa é a **`MaxRequestWorkers`**: o número máximo de requisições atendidas **ao mesmo tempo**. Quando ela é atingida, as novas conexões esperam numa fila, e o `error.log` avisa com um `AH00484: server reached MaxRequestWorkers setting`.

A tentação é colocar um número enorme, mas cada *worker* gasta memória, e se ela acabar, o sistema começa a usar o **swap** e tudo fica muito mais lento do que se as conexões esperassem na fila. A conta básica é:

```text
MaxRequestWorkers ≈ memória reservada para o Apache ÷ memória por processo (ou thread)
```

No meu servidor, com o `prefork` e 31 MB por processo, reservar 1,5 GB para o Apache dá algo perto de 48 processos. O padrão de 150 seria arriscado aqui. Com o `event` e o PHP no FPM, a conta muda completamente, porque as threads são muito mais leves que processos com PHP dentro.

> Mudou o MPM ou os valores dele? É `restart`, e não `reload`. E acompanhe a memória com o `free -h` depois.

## Compressão

HTML, CSS, JavaScript e SVG são **texto**, e texto comprime muito bem. O Apache pode comprimir as respostas na hora, e o navegador descomprime antes de mostrar. Menos bytes trafegando significa páginas mais rápidas, principalmente no celular.

### mod_deflate

O **`mod_deflate`** comprime com **gzip** e já vem habilitado no Ubuntu, com uma configuração que cobre os tipos mais comuns. Ele só comprime quando o navegador avisa que aceita, pelo cabeçalho `Accept-Encoding`, e responde com o `Content-Encoding`:

```bash
curl -sI -H 'Accept-Encoding: gzip' http://192.168.15.150/
```

```http
HTTP/1.1 200 OK
Server: Apache/2.4.66 (Ubuntu)
ETag: "29b0-655ef296ce235-gzip"
Vary: Accept-Encoding
Content-Encoding: gzip
Content-Length: 3115
Content-Type: text/html
```

A página padrão do Ubuntu tem 10.672 bytes e chegou com **3.115**, menos de um terço. O cabeçalho `Vary: Accept-Encoding` avisa caches no meio do caminho que a resposta muda conforme o navegador.

A configuração padrão deixa de fora alguns tipos que valem a pena, como JSON (para APIs) e SVG. Dá para completar num arquivo em `conf-available`:

```apache
<IfModule mod_deflate.c>
	AddOutputFilterByType DEFLATE application/json image/svg+xml
</IfModule>
```

> Não comprima **imagens** (PNG, JPG, WebP), vídeos ou arquivos `.zip`: eles já são comprimidos, e o Apache gastaria CPU para quase nenhum ganho.

### mod_brotli

O **Brotli** é um algoritmo mais novo, criado pelo Google, que costuma comprimir texto um pouco **melhor** que o gzip. Todos os navegadores modernos aceitam, mas **só em HTTPS**. O módulo já vem no pacote do Apache:

```bash
sudo a2enmod brotli
```

E a configuração recomendada pela documentação usa os dois juntos, com o Brotli tendo prioridade e o gzip como reserva para quem não aceita Brotli:

```apache
<IfModule mod_brotli.c>
	AddOutputFilterByType BROTLI_COMPRESS;DEFLATE text/html text/plain text/xml text/css text/javascript application/javascript application/json image/svg+xml
</IfModule>
```

## Cache

A requisição mais rápida é a que **nem acontece**. Se o navegador já baixou o CSS do seu site, não tem por que baixar de novo em cada página.

### mod_expires

O **`mod_expires`** diz ao navegador **por quanto tempo** ele pode reaproveitar cada tipo de arquivo, com os cabeçalhos `Cache-Control` e `Expires`:

```bash
sudo a2enmod expires
```

```apache
<IfModule mod_expires.c>
	ExpiresActive On
	ExpiresDefault "access plus 5 minutes"

	ExpiresByType text/css "access plus 1 month"
	ExpiresByType text/javascript "access plus 1 month"
	ExpiresByType image/png "access plus 1 month"
	ExpiresByType image/svg+xml "access plus 1 month"
	ExpiresByType font/woff2 "access plus 1 year"

	ExpiresByType text/html "access plus 0 seconds"
</IfModule>
```

O HTML fica com `0 seconds` de propósito: ele é o que muda quando você atualiza o site, e é ele que aponta para os outros arquivos.

E se você mudar o CSS antes de um mês? O navegador continuaria usando o antigo. É por isso que ferramentas de build (como o Vite ou o Angular CLI) colocam um **hash no nome** dos arquivos, como `app.3f9a1c.css`. Mudou o conteúdo, muda o nome, e o navegador baixa o novo. Para esses arquivos, dá para ir além e avisar que eles **nunca** mudam:

```apache
<FilesMatch "\.[0-9a-f]{8,}\.(css|js)$">
	Header set Cache-Control "public, max-age=31536000, immutable"
</FilesMatch>
```

### mod_cache

O `mod_expires` cuida do cache **no navegador**. O **`mod_cache`** é um cache **no próprio servidor**: ele guarda as respostas e, nos pedidos seguintes, entrega a cópia sem nem consultar a aplicação. É útil principalmente na frente de uma aplicação lenta, atrás do proxy reverso:

```bash
sudo a2enmod cache cache_disk
```

```apache
<VirtualHost *:443>
	ServerName app.vinicgobbi.dev.br
	...
	CacheEnable disk /
	CacheIgnoreNoLastMod On
	CacheDefaultExpire 60
</VirtualHost>
```

O Apache respeita os cabeçalhos de cache que a aplicação envia: se ela disser que uma resposta é privada (como a página de um usuário logado), ela não é guardada. O `CacheDefaultExpire` vale para as respostas que não dizem nada. O cache fica em disco, e o próprio pacote instala o `htcacheclean`, que limpa os arquivos antigos para ele não crescer para sempre.

> Cache no servidor é poderoso, mas é também a fonte mais clássica de "por que a página não atualiza?". Comece com tempos curtos e só nos caminhos que realmente se beneficiam.

## Medindo

Agora, a parte mais importante: medir. O Apache vem com uma ferramenta de benchmark, o **`ab`** (*ApacheBench*), no pacote `apache2-utils`. Ele dispara várias requisições para uma URL e mostra quantas o servidor conseguiu atender por segundo e quanto cada uma levou.

```bash
ab -n 500 -c 10 http://192.168.15.150/
```

- **`-n 500`:** 500 requisições no total;
- **`-c 10`:** 10 de cada vez (concorrência).

Rodei três testes do meu computador, pela rede local, contra a página padrão do Ubuntu no homelab:

1. **Sem compressão:** o `ab`, por padrão, não pede compressão, então recebe os 10.672 bytes completos;
2. **Com gzip:** adicionando `-H 'Accept-Encoding: gzip'`, como um navegador faria;
3. **Com gzip e keep-alive:** adicionando o `-k`, que reaproveita a conexão TCP entre as requisições, em vez de abrir uma nova para cada uma.

| Teste | Requisições/s | Tempo médio | Bytes transferidos |
| --- | ---: | ---: | ---: |
| Sem compressão | 521 | 19,2 ms | 5.473.000 |
| Com gzip | 704 | 14,2 ms | 1.708.500 |
| Com gzip e keep-alive | 1.758 | 5,7 ms | 1.726.510 |

![Resultado do benchmark com o ab](benchmark.svg)
_A compressão cortou mais de dois terços dos bytes; o keep-alive mais que dobrou as requisições por segundo_

Dá para tirar duas lições desses números:

- **A compressão** reduziu os bytes transferidos em **69%** e aumentou as requisições por segundo em **35%**. Mesmo gastando CPU para comprimir, sobrou tempo, porque menos dados passaram pela rede;
- **O keep-alive** teve o maior impacto: **2,5 vezes** mais requisições por segundo. Abrir uma conexão TCP (o *three-way handshake* do primeiro post) custa caro, e reaproveitar a conexão economiza isso em cada pedido. É exatamente o cenário em que o MPM `event` brilha, porque ele não deixa uma thread presa a uma conexão parada, esperando o próximo pedido.

Para ler a saída do `ab`, as linhas mais importantes são estas:

```text
Failed requests:        0
Requests per second:    1758.05 [#/sec] (mean)
Time per request:       5.688 [ms] (mean)
Percentage of the requests served within a certain time (ms)
  50%      5
  95%     10
 100%     16 (longest request)
```

Os **percentis** contam mais que a média: o `95%` diz que 95% das requisições levaram até 10 ms. E fique de olho no **`Failed requests`**: um servidor que responde rápido com erro não está sendo rápido, está quebrado.

> Alguns cuidados com benchmarks: **nunca** rode contra um servidor de produção sem avisar (para ele, um benchmark é indistinguível de um ataque), rode cada teste várias vezes, mude **uma coisa por vez** e meça do jeito mais parecido possível com o uso real. O `ab` testa uma URL só, e para cenários mais completos existem ferramentas como o `wrk`, o `oha` e o `k6`.

O roteiro para qualquer ajuste de performance é sempre o mesmo: **mede, muda uma coisa, mede de novo**. Se o número não melhorou, desfaça.

## Considerações Finais

Recapitulando: o **MPM** define como o Apache atende as conexões, e o **`event`** é a melhor escolha, desde que o PHP rode no FPM. A **`MaxRequestWorkers`** deve caber na memória. A **compressão** com o `mod_deflate` e o `mod_brotli` corta boa parte dos bytes, o **`mod_expires`** evita requisições repetidas e o **`mod_cache`** alivia aplicações lentas. E o **`ab`** mostra, com números, o que cada mudança realmente fez.

E com isso, a série chega ao fim! Começamos com uma pergunta simples, **o que um servidor web faz?**, e terminamos com um Apache servindo vários sites com HTTPS, PHP no FPM, aplicações atrás de um proxy reverso, logs que explicam cada erro, várias camadas de segurança e números para provar que está rápido.

O objetivo, lá do anúncio da série, era que você conseguisse abrir um arquivo de configuração do Apache e entender o que cada linha faz. Espero que tenha chegado lá! E, de quebra, quase tudo que vimos (Virtual Hosts, TLS, proxy reverso, logs, cabeçalhos, cache) vale para o Nginx, o Caddy e qualquer outro servidor web.

Obrigado por acompanhar até aqui. Se ficou alguma dúvida, ou se tem algum assunto sobre Apache que ficou de fora e merece um post extra, deixa nos comentários!
