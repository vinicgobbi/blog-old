---
title: "Apache #9: Proxy reverso"
date: 2026-12-16 18:00
categoria: Série Apache
tags: [linux, apache, servidores, docker, redes]
capa: assets/img/posts/2026-12-16-apache-09-proxy-reverso/capa.svg
resumo: "No nono post da série sobre Apache, o servidor vira a porta de entrada de outras aplicações: o que é um proxy reverso, como usar o mod_proxy com ProxyPass e ProxyPassReverse, exemplos com uma app Python e com um container Docker, os cabeçalhos X-Forwarded-* e o suporte a WebSocket."
---

> Este post faz parte da [Série sobre Apache](/categorias/serie-apache)

## Introdução

Sejam bem-vindos a mais um post da série sobre Apache! No [post anterior](/posts/apache-8-apache-com-php), o Apache passou a repassar os pedidos de arquivos `.php` para o PHP-FPM, que é um serviço separado. Hoje vamos generalizar essa ideia: colocar o Apache **na frente de qualquer aplicação**, seja ela em Node, Python, Go ou rodando num container Docker.

É o que se chama de **proxy reverso**, e é provavelmente o uso mais comum de um servidor web num homelab. No meu, o Apache fica na frente de tudo: o painel do servidor, o monitoramento, as automações, o Pi-hole... Cada serviço roda numa porta diferente, e o Apache recebe tudo pela 443, com HTTPS, e entrega para o serviço certo.

## O que é um proxy reverso

Um **proxy** é um intermediário: alguém que faz um pedido em nome de outro. O "proxy normal" (ou *forward proxy*) fica do lado do **cliente**, como o proxy de uma empresa que controla o acesso dos funcionários à internet. O **proxy reverso** fica do lado do **servidor**: ele recebe os pedidos de fora e repassa para as aplicações que estão atrás dele.

![Apache como proxy reverso na frente de várias aplicações](proxy-reverso.svg)
_O visitante só fala com o Apache; as aplicações ficam escondidas na rede interna_

Para o visitante, tudo parece um site só. Ele não sabe (nem precisa saber) que existe uma aplicação Python na porta 8000 e um container na porta 3001. E isso traz várias vantagens:

- **Um único ponto de entrada:** só as portas 80 e 443 ficam abertas. As aplicações escutam apenas no `127.0.0.1`, inacessíveis de fora;
- **HTTPS num lugar só:** o certificado e o TLS ficam no Apache, e as aplicações falam HTTP simples internamente. Isso se chama **terminação TLS**;
- **Vários serviços no mesmo IP:** cada um com o seu domínio, usando os Virtual Hosts do quarto post;
- **Tudo o que o Apache já sabe fazer:** logs, compressão, cabeçalhos de segurança, autenticação, servindo de camada extra na frente de aplicações que não fazem isso tão bem.

## mod_proxy e mod_proxy_http

O proxy reverso do Apache é feito pelo **`mod_proxy`**, com a ajuda de módulos específicos para cada protocolo. Para HTTP, é o **`mod_proxy_http`**. Como vimos no post de módulos, o `a2enmod` resolve a dependência:

```bash
sudo a2enmod proxy_http headers
sudo systemctl restart apache2
```

O `headers` não é obrigatório, mas vamos usar daqui a pouco.

### ProxyPass e ProxyPassReverse

A diretiva principal é a **`ProxyPass`**, que diz: "pedidos para este caminho vão para este endereço":

```apache
ProxyPass / http://127.0.0.1:8000/
```

Com isso, `https://app.vinicgobbi.dev.br/usuarios/42` vira um pedido para `http://127.0.0.1:8000/usuarios/42`. O Apache espera a resposta da aplicação e devolve para o visitante.

A companheira dela é a **`ProxyPassReverse`**:

```apache
ProxyPassReverse / http://127.0.0.1:8000/
```

Ela resolve um problema sutil. Quando a aplicação faz um **redirecionamento**, ela responde com um cabeçalho `Location` apontando para o endereço que ela conhece: `http://127.0.0.1:8000/login`. Se esse cabeçalho chegasse assim no navegador, o visitante seria mandado para o **próprio computador** dele. A `ProxyPassReverse` reescreve esse endereço de volta para `https://app.vinicgobbi.dev.br/login`. Use sempre as duas juntas, com os mesmos caminhos.

> Cuidado com as **barras no final**. `ProxyPass /app http://127.0.0.1:8000/` (com barra só de um lado) transforma `/app/teste` em `//teste`. A regra é simples: se um lado termina com `/`, o outro também deve terminar.

### ProxyPreserveHost

Por padrão, o Apache repassa o pedido com o cabeçalho `Host: 127.0.0.1:8000`. Muitas aplicações usam o `Host` para gerar links ou para decidir qual site responder, então é comum querer repassar o **nome original**:

```apache
ProxyPreserveHost On
```

### Repassando só um caminho

Dá para usar o proxy só em parte do site. Um exemplo comum: o site é estático, servido pelo próprio Apache, e só o `/api` vai para a aplicação:

```apache
DocumentRoot /var/www/site/public

ProxyPass /api/ http://127.0.0.1:8000/api/
ProxyPassReverse /api/ http://127.0.0.1:8000/api/
```

E também dá para **excluir** um caminho do proxy, com um `!`. As exclusões precisam vir **antes** da regra geral:

```apache
ProxyPass /static/ !
ProxyPass / http://127.0.0.1:8000/
ProxyPassReverse / http://127.0.0.1:8000/
```

## Exemplo: app Python

Para testar sem precisar escrever uma aplicação, o Python já vem com um servidor HTTP embutido. No servidor, crie uma pasta com uma página e suba o servidor na porta 8000, ouvindo **só** no `127.0.0.1`:

```bash
mkdir -p ~/app-teste && cd ~/app-teste
echo '<h1>Olá do Python!</h1>' > index.html
python3 -m http.server 8000 --bind 127.0.0.1
```

Em outro terminal, confira que ele responde localmente:

```bash
curl http://127.0.0.1:8000/
```

Agora o Virtual Host. Vou usar o subdomínio `app`, com o certificado curinga do post de HTTPS:

```apache
<VirtualHost *:443>
	ServerName app.vinicgobbi.dev.br

	ProxyPreserveHost On
	ProxyPass / http://127.0.0.1:8000/
	ProxyPassReverse / http://127.0.0.1:8000/

	ErrorLog ${APACHE_LOG_DIR}/app.vinicgobbi.dev.br-error.log
	CustomLog ${APACHE_LOG_DIR}/app.vinicgobbi.dev.br-access.log combined

	SSLCertificateFile /etc/letsencrypt/live/vinicgobbi.dev.br/fullchain.pem
	SSLCertificateKeyFile /etc/letsencrypt/live/vinicgobbi.dev.br/privkey.pem
	Include /etc/letsencrypt/options-ssl-apache.conf
</VirtualHost>
```

Repare que **não tem `DocumentRoot`**: esse site não serve nenhum arquivo do disco, tudo vem da aplicação. Depois do `a2ensite`, do `configtest` e do `reload`, `https://app.vinicgobbi.dev.br` mostra o "Olá do Python!", com HTTPS, mesmo a aplicação não sabendo nada sobre certificados.

E se você parar o servidor do Python com `Ctrl + C`? O Apache responde **`503 Service Unavailable`**, e o `error.log` do site explica:

```text
[proxy:error] [pid 3120] (111)Connection refused: AH00957: http: attempt to connect to 127.0.0.1:8000 (127.0.0.1:8000) failed
[proxy_http:error] [pid 3120] [client 192.168.15.10:50412] AH01114: HTTP: failed to make connection to backend: 127.0.0.1
```

Esse é **o** erro clássico de proxy reverso, e ele aparece de novo no próximo post. O mesmo exemplo vale para uma aplicação em Node (`localhost:3000`), Go, Java... O Apache não se importa com a linguagem, só com a porta.

> Em produção, a aplicação não pode depender de um terminal aberto. O normal é criar um **serviço do systemd** para ela, assim ela sobe junto com o servidor e reinicia sozinha se cair.

## Exemplo: container Docker

Agora um caso bem real: colocar o **Uptime Kuma**, uma ferramenta de monitoramento que eu uso no homelab, atrás do Apache. Ele roda num container Docker, na porta 3001:

```bash
docker run -d --restart unless-stopped \
  --name uptime-kuma \
  -p 127.0.0.1:3001:3001 \
  -v uptime-kuma:/app/data \
  louislam/uptime-kuma:2
```

Repare no **`-p 127.0.0.1:3001:3001`**. É muito comum ver só `-p 3001:3001`, mas aí a porta fica aberta em **todas as interfaces** do servidor.

> **O Docker passa por cima do UFW.** Ele mexe direto nas regras do firewall do kernel, então uma porta publicada com `-p 3001:3001` fica acessível de fora **mesmo com o UFW bloqueando**. Publicar no `127.0.0.1` garante que só o Apache, na própria máquina, consegue acessar o container.

### Cabeçalhos X-Forwarded-*

Do ponto de vista da aplicação, **todos os pedidos vêm do Apache**, do IP `127.0.0.1`. Para que ela saiba quem é o visitante de verdade, o `mod_proxy_http` adiciona automaticamente alguns cabeçalhos:

- **`X-Forwarded-For`:** o IP do visitante;
- **`X-Forwarded-Host`:** o `Host` original;
- **`X-Forwarded-Server`:** o nome do servidor Apache.

Um que **não** é adicionado sozinho, e que faz muita falta, é o **`X-Forwarded-Proto`**: ele diz se o visitante chegou por HTTP ou HTTPS. Sem ele, a aplicação acha que está em HTTP (afinal, a conexão com o Apache é HTTP) e pode gerar links `http://` ou entrar num loop de redirecionamentos. Por isso o `mod_headers`:

```apache
RequestHeader set X-Forwarded-Proto "https"
```

### WebSocket

O Uptime Kuma atualiza a tela em tempo real usando **WebSocket**, uma conexão que começa como HTTP e depois é "promovida" (com o cabeçalho `Upgrade`) para um canal permanente nos dois sentidos. Desde a versão 2.4.47, o Apache suporta isso direto no `ProxyPass`, com o parâmetro **`upgrade=websocket`**:

```apache
<VirtualHost *:443>
	ServerName status.vinicgobbi.dev.br

	ProxyPreserveHost On
	RequestHeader set X-Forwarded-Proto "https"

	ProxyPass / http://127.0.0.1:3001/ upgrade=websocket
	ProxyPassReverse / http://127.0.0.1:3001/

	ErrorLog ${APACHE_LOG_DIR}/status.vinicgobbi.dev.br-error.log
	CustomLog ${APACHE_LOG_DIR}/status.vinicgobbi.dev.br-access.log combined

	SSLCertificateFile /etc/letsencrypt/live/vinicgobbi.dev.br/fullchain.pem
	SSLCertificateKeyFile /etc/letsencrypt/live/vinicgobbi.dev.br/privkey.pem
	Include /etc/letsencrypt/options-ssl-apache.conf
</VirtualHost>
```

Pronto: o Kuma no ar, com HTTPS e atualizações em tempo real.

Muito tutorial por aí (e confesso, o meu próprio servidor até hoje) ainda usa a forma antiga, com o `mod_proxy_wstunnel` e o `mod_rewrite` detectando o cabeçalho `Upgrade`:

```apache
RewriteEngine On
RewriteCond %{HTTP:Upgrade} =websocket [NC]
RewriteRule /(.*) ws://127.0.0.1:3001/$1 [P,L]
```

Funciona, e é um bom exemplo da flag **`[P]`** do post de `mod_rewrite`, mas nas versões atuais o `upgrade=websocket` faz o mesmo com uma linha só.

## Considerações Finais

Recapitulando: o **proxy reverso** coloca o Apache na frente das aplicações, como ponto único de entrada, cuidando do HTTPS e dos Virtual Hosts. Ele é feito pelo **`mod_proxy_http`**, com o **`ProxyPass`** repassando os pedidos e o **`ProxyPassReverse`** corrigindo os redirecionamentos. As aplicações ficam escutando só no **`127.0.0.1`** (inclusive os containers Docker, que passam por cima do UFW), recebem o IP real pelo **`X-Forwarded-For`** e o protocolo pelo **`X-Forwarded-Proto`**. E, para WebSocket, basta um **`upgrade=websocket`**.

A essa altura, o nosso servidor já tem sites estáticos, PHP, aplicações atrás do proxy... e muita coisa que pode dar errado. No próximo post, vamos aprender a **ler os logs** e a investigar os erros mais comuns: o `403`, o `404`, o `500` e os `502` e `503` que acabamos de ver.

Até lá, escolhe um serviço que você roda no homelab, acessado hoje por `IP:porta`, e coloca ele atrás do Apache com um domínio e HTTPS. Fica muito mais fácil de lembrar o endereço!
