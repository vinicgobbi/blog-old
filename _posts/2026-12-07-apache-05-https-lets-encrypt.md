---
title: "Apache #5: HTTPS com Let's Encrypt"
date: 2026-12-07 18:00
categoria: Série Apache
tags: [linux, apache, servidores, https, segurança]
capa: assets/img/posts/2026-12-07-apache-05-https-lets-encrypt/capa.svg
resumo: "No quinto post da série sobre Apache, o nosso servidor ganha HTTPS: um resumo de como o TLS e os certificados funcionam, a emissão de um certificado gratuito com o Let's Encrypt e o Certbot, o redirecionamento de HTTP para HTTPS e a renovação automática. E, para quem tem homelab sem porta aberta, a validação por DNS."
---

> Este post faz parte da [Série sobre Apache](/categorias/serie-apache)

## Introdução

Sejam bem-vindos a mais um post da série sobre Apache! No [post anterior](/posts/apache-4-virtual-hosts-varios-sites-no-mesmo-servidor), colocamos dois sites no mesmo servidor com os Virtual Hosts. Só que tudo ainda trafega por **HTTP**, em texto puro: qualquer um no meio do caminho (o Wi-Fi da cafeteria, o provedor, um roteador comprometido) consegue ler e até alterar o que vai e volta.

Hoje vamos resolver isso com **HTTPS**. Primeiro, um resumo de como ele funciona por baixo dos panos. Depois, vamos emitir um certificado **gratuito** com o **Let's Encrypt**, configurar o Apache para usá-lo, redirecionar todo o tráfego HTTP para HTTPS e garantir que o certificado se renove sozinho.

> A partir deste post, os exemplos usam um **domínio de verdade**: o meu, `vinicgobbi.dev.br`. O site do post anterior passa a ser o `wiki.vinicgobbi.dev.br`, no lugar do `wiki.homelab.test`. Troque pelo seu domínio em todos os comandos.

## Como o HTTPS funciona

O HTTPS é o HTTP de sempre, só que dentro de um "túnel" criptografado pelo **TLS** (*Transport Layer Security*). Lembra das quatro etapas de uma requisição do [primeiro post](/posts/apache-1-o-que-e-um-servidor-web-e-onde-o-apache-entra)? O TLS é a terceira, que acontece logo depois da conexão TCP e antes de qualquer pedido HTTP.

Ele resolve dois problemas ao mesmo tempo:

- **Sigilo:** ninguém no meio do caminho consegue ler o conteúdo, porque tudo é criptografado com uma chave que só o navegador e o servidor conhecem;
- **Autenticidade:** o navegador tem certeza de que está falando com o `wiki.vinicgobbi.dev.br` de verdade, e não com um impostor.

O segundo ponto é o mais interessante, e é aí que entra o **certificado**.

### Certificados e a cadeia de confiança

O certificado é um arquivo que diz, basicamente: "a chave pública X pertence ao domínio `wiki.vinicgobbi.dev.br`". Ele vem acompanhado de uma **chave privada**, que fica guardada no servidor e nunca sai de lá. Durante o *handshake* do TLS, o servidor prova que tem a chave privada correspondente ao certificado, e só quem tem essa chave consegue fazer isso.

Mas qualquer um pode gerar um certificado dizendo que é o `google.com`. Por isso, o certificado precisa ser **assinado** por alguém em quem o navegador confia: uma **Autoridade Certificadora** (CA). Os navegadores e sistemas operacionais já vêm com uma lista dessas autoridades, e o navegador só aceita certificados que levam, por uma cadeia de assinaturas, até uma delas.

![Cadeia de confiança de um certificado](cadeia-de-confianca.svg)
_O navegador confia na raiz, que assina a intermediária, que assina o certificado do seu site_

Dá para ver essa cadeia de qualquer site com o `openssl`. Esta é a do certificado do meu homelab, consultado direto pelo IP dele na rede local:

```bash
openssl s_client -connect 192.168.15.150:443 -servername vinicgobbi.dev.br -showcerts < /dev/null 2>/dev/null | grep -E '^ *[0-9] s:|^ *i:'
```

O `-servername` envia o nome do site já no começo do *handshake*, numa extensão do TLS chamada **SNI**. É o equivalente, no HTTPS, do cabeçalho `Host` do post anterior: como o certificado é apresentado **antes** de qualquer cabeçalho HTTP, é pelo SNI que o Apache sabe qual Virtual Host (e qual certificado) usar.

```text
 0 s:CN=vinicgobbi.dev.br
   i:C=US, O=Let's Encrypt, CN=YE2
 1 s:C=US, O=Let's Encrypt, CN=YE2
   i:C=US, O=ISRG, CN=Root YE
 2 s:C=US, O=ISRG, CN=Root YE
   i:C=US, O=Internet Security Research Group, CN=ISRG Root X2
 3 s:C=US, O=Internet Security Research Group, CN=ISRG Root X2
   i:C=US, O=Internet Security Research Group, CN=ISRG Root X1
```

Cada certificado tem um **sujeito** (`s:`, de quem ele é) e um **emissor** (`i:`, quem assinou). O meu foi assinado pela intermediária **YE2**, que foi assinada pela raiz **Root YE**. As linhas 2 e 3 são **assinaturas cruzadas**: a Root YE é uma raiz nova, que alguns sistemas mais antigos ainda não conhecem, então ela vem também assinada pelas raízes anteriores do Let's Encrypt, a ISRG Root X2 e a X1. Assim, o certificado é aceito tanto por um navegador novo quanto por um celular de dez anos atrás.

> Se você rodar o mesmo comando contra `vinicgobbi.dev.br` pela internet, vai ver outra cadeia, emitida pelo Google Trust Services. É que o acesso público ao meu domínio passa pela **Cloudflare**, que fica na frente como um proxy e apresenta o certificado dela. Quem vê o certificado do Let's Encrypt é só quem fala direto com o servidor.

Antes de 2015, conseguir um certificado assinado custava dinheiro e dava trabalho, e por isso tanto site ficava só no HTTP.

## Let's Encrypt e Certbot

O **Let's Encrypt** é uma Autoridade Certificadora **gratuita** e **automatizada**, mantida por uma organização sem fins lucrativos, que começou a emitir certificados em 2015 e mudou a cara da web: hoje, a imensa maioria das páginas carregadas nos navegadores usa HTTPS.

Os certificados dele têm validade **curta**, de no máximo 90 dias. Parece um problema, mas é proposital: como a renovação é automática, ninguém precisa lembrar de nada, e um certificado vazado deixa de valer rápido.

Para provar que você controla o domínio, o Let's Encrypt usa um protocolo chamado **ACME**. O jeito mais comum é o desafio **HTTP-01**:

![Desafio HTTP-01 do Let's Encrypt](desafio-http-01.svg)
_O Let's Encrypt só emite o certificado se encontrar o arquivo do desafio no seu domínio_

1. O cliente ACME pede um certificado para `wiki.vinicgobbi.dev.br`;
2. O Let's Encrypt responde com um **desafio**: um arquivo com um nome e um conteúdo específicos;
3. O cliente coloca esse arquivo no servidor, em `/.well-known/acme-challenge/`;
4. O Let's Encrypt acessa `http://wiki.vinicgobbi.dev.br/.well-known/acme-challenge/...` **pela internet**. Se o arquivo estiver lá, você provou que controla o domínio, e o certificado é emitido.

O cliente ACME mais usado é o **Certbot**, e ele tem um plugin para o Apache que faz tudo isso sozinho.

### Pré-requisitos

Para o desafio HTTP-01 funcionar, o Let's Encrypt precisa conseguir acessar o seu servidor pela internet:

- o domínio precisa ter um **registro `A`** (ou `AAAA`) apontando para o **IP público** do servidor (vimos os tipos de registro no [post sobre DNS](/posts/o-que-e-e-como-funciona-o-dns));
- a **porta 80** precisa estar acessível de fora. Num homelab, isso significa redirecionar a porta 80 do roteador para o servidor;
- o Virtual Host da porta 80 já precisa existir, com o `ServerName` certo, como fizemos no post anterior.

> **Homelab sem porta aberta?** É o meu caso: vários serviços aqui de casa só são acessíveis pela rede local ou pela VPN, e não quero abrir portas no roteador. Para isso existe o desafio **DNS-01**, que vou mostrar no final do post.

### Emitindo o certificado

Instale o Certbot e o plugin do Apache, que estão no repositório oficial do Ubuntu:

```bash
sudo apt install certbot python3-certbot-apache
```

Libere a porta 443 no firewall. O perfil `Apache Full`, que vimos no segundo post, libera a 80 e a 443 de uma vez:

```bash
sudo ufw allow 'Apache Full'
sudo ufw delete allow 'Apache'
```

E agora a mágica:

```bash
sudo certbot --apache -d wiki.vinicgobbi.dev.br -d www.wiki.vinicgobbi.dev.br
```

Na primeira execução, o Certbot pede um e-mail (para avisos importantes sobre o certificado) e a concordância com os termos de uso. Depois, ele faz o desafio, emite o certificado e **configura o Apache sozinho**:

```text
Successfully received certificate.
Certificate is saved at: /etc/letsencrypt/live/wiki.vinicgobbi.dev.br/fullchain.pem
Key is saved at:         /etc/letsencrypt/live/wiki.vinicgobbi.dev.br/privkey.pem
This certificate expires on 2027-02-28.
These files will be updated when the certificate renews.
Certbot has set up a scheduled task to automatically renew this certificate in the background.

Deploying certificate
Successfully deployed certificate for wiki.vinicgobbi.dev.br to /etc/apache2/sites-available/wiki.vinicgobbi.dev.br-le-ssl.conf
Successfully deployed certificate for www.wiki.vinicgobbi.dev.br to /etc/apache2/sites-available/wiki.vinicgobbi.dev.br-le-ssl.conf
Congratulations! You have successfully enabled HTTPS on https://wiki.vinicgobbi.dev.br and https://www.wiki.vinicgobbi.dev.br
```

Pronto, o site já responde em `https://wiki.vinicgobbi.dev.br`, com o cadeado no navegador.

### O que o Certbot mudou

É fácil sair rodando o Certbot sem entender o que ele fez, mas a gente está nessa série justamente para entender. Ele criou um **Virtual Host novo**, para a porta 443, no arquivo `wiki.vinicgobbi.dev.br-le-ssl.conf`:

```apache
<IfModule mod_ssl.c>
<VirtualHost *:443>
	ServerName wiki.vinicgobbi.dev.br
	ServerAlias www.wiki.vinicgobbi.dev.br
	DocumentRoot /var/www/wiki.vinicgobbi.dev.br/public

	<Directory /var/www/wiki.vinicgobbi.dev.br/public>
		Options -Indexes
		AllowOverride None
		Require all granted
	</Directory>

	ErrorLog ${APACHE_LOG_DIR}/wiki.vinicgobbi.dev.br-error.log
	CustomLog ${APACHE_LOG_DIR}/wiki.vinicgobbi.dev.br-access.log combined

	SSLCertificateFile /etc/letsencrypt/live/wiki.vinicgobbi.dev.br/fullchain.pem
	SSLCertificateKeyFile /etc/letsencrypt/live/wiki.vinicgobbi.dev.br/privkey.pem
	Include /etc/letsencrypt/options-ssl-apache.conf
</VirtualHost>
</IfModule>
```

É uma cópia do Virtual Host da porta 80, com quatro diferenças:

- **`<VirtualHost *:443>`:** agora ele atende na porta do HTTPS;
- **`SSLCertificateFile`:** o certificado. O `fullchain.pem` contém o certificado do site **e** o intermediário, formando a cadeia que vimos lá em cima;
- **`SSLCertificateKeyFile`:** a chave privada. Ela só pode ser lida pelo `root`, e é assim que deve continuar;
- **`Include .../options-ssl-apache.conf`:** um arquivo do Certbot com configurações recomendadas de TLS, como `SSLEngine on` e quais versões do protocolo aceitar.

Além disso, ele habilitou o **`mod_ssl`** (com o `a2enmod ssl`, que vamos ver no próximo post) e habilitou o site novo com o `a2ensite`. Lembra do `<IfModule ssl_module>` no `ports.conf`, do terceiro post? Agora que o módulo está ativo, o `Listen 443` passou a valer.

> Se você preferir escrever o Virtual Host do jeito que quiser, dá para pedir só o certificado, sem que o Certbot mexa na configuração: `sudo certbot certonly --apache -d wiki.vinicgobbi.dev.br`. Os caminhos dos arquivos são os mesmos.

## Redirecionando HTTP para HTTPS

Agora o site responde nos dois protocolos, mas não queremos ninguém usando o HTTP. O ideal é que qualquer acesso pela porta 80 seja **redirecionado** para o HTTPS. Dependendo da versão, o Certbot já faz isso por você, mas é bem simples fazer na mão. No Virtual Host da porta 80, troque o conteúdo por:

```apache
<VirtualHost *:80>
	ServerName wiki.vinicgobbi.dev.br
	ServerAlias www.wiki.vinicgobbi.dev.br

	Redirect permanent / https://wiki.vinicgobbi.dev.br/
</VirtualHost>
```

A diretiva `Redirect permanent` responde a qualquer pedido com um **`301 Moved Permanently`**, apontando para o mesmo caminho no HTTPS. Repare que não precisa mais de `DocumentRoot` nem de logs: esse Virtual Host não serve nada, só manda o visitante para o lugar certo.

```bash
sudo apache2ctl configtest
sudo systemctl reload apache2
curl -I http://wiki.vinicgobbi.dev.br/contato
```

```http
HTTP/1.1 301 Moved Permanently
Date: Mon, 30 Nov 2026 14:12:08 GMT
Server: Apache/2.4.66 (Ubuntu)
Location: https://wiki.vinicgobbi.dev.br/contato
Content-Type: text/html; charset=iso-8859-1
```

O caminho `/contato` foi preservado no `Location`. E não se preocupe com a renovação: o Let's Encrypt segue redirecionamentos no desafio HTTP-01, então ele continua funcionando.

> O `301` é **permanente**, e os navegadores guardam essa informação em cache. Enquanto estiver testando, você pode usar `Redirect temporary` (status `302`) e trocar para `permanent` quando tudo estiver certo.

## Renovação automática

Com validade de 90 dias, o certificado precisa ser renovado com frequência. O pacote do Certbot no Ubuntu já instala um **timer do systemd** que roda a renovação duas vezes por dia:

```bash
systemctl list-timers certbot.timer
```

```text
NEXT                           LEFT LAST                           PASSED UNIT          ACTIVATES
Tue 2026-12-01 07:34:20 -03     11h Mon 2026-11-30 17:15:18 -03 2h 37min ago certbot.timer certbot.service
```

Essa é a saída real do meu servidor. A cada execução, o Certbot verifica todos os certificados e renova só os que vencem nos próximos 30 dias. Os outros ele simplesmente ignora, então rodar duas vezes por dia não gera nenhum problema.

Para ter certeza de que a renovação vai funcionar quando chegar a hora, faça um **teste**, que roda o processo todo contra o ambiente de testes do Let's Encrypt, sem emitir nada de verdade:

```bash
sudo certbot renew --dry-run
```

```text
Processing /etc/letsencrypt/renewal/wiki.vinicgobbi.dev.br.conf
Simulating renewal of an existing certificate for wiki.vinicgobbi.dev.br and www.wiki.vinicgobbi.dev.br

Congratulations, all simulated renewals succeeded:
  /etc/letsencrypt/live/wiki.vinicgobbi.dev.br/fullchain.pem (success)
```

Com o plugin do Apache, o Certbot também recarrega o Apache depois de renovar, para o certificado novo começar a valer. Se você emitiu com `certonly` ou pelo DNS, como no próximo tópico, crie um *hook* para isso:

```bash
sudo tee /etc/letsencrypt/renewal-hooks/deploy/reload-apache.sh <<'EOF'
#!/bin/sh
systemctl reload apache2
EOF
sudo chmod +x /etc/letsencrypt/renewal-hooks/deploy/reload-apache.sh
```

Os scripts dessa pasta rodam **só quando um certificado é renovado de fato**.

## Bônus: homelab sem porta aberta (DNS-01)

No desafio **DNS-01**, em vez de colocar um arquivo no servidor, o Certbot cria um **registro `TXT`** no DNS do domínio, com o valor do desafio. O Let's Encrypt consulta o DNS e, se o registro estiver lá, emite o certificado. Ninguém precisa acessar o servidor, então ele pode estar **só na rede local**.

Para isso, o Certbot precisa ter acesso à API do seu provedor de DNS. Eu uso a Cloudflare, que tem um plugin pronto:

```bash
sudo apt install python3-certbot-dns-cloudflare
```

Crie um **token de API** no painel da Cloudflare, com permissão de editar o DNS (só da zona que você vai usar), e guarde ele num arquivo que só o `root` consegue ler:

```bash
sudo mkdir -p /root/.secrets
sudo tee /root/.secrets/cloudflare.ini > /dev/null <<'EOF'
dns_cloudflare_api_token = SEU_TOKEN_AQUI
EOF
sudo chmod 600 /root/.secrets/cloudflare.ini
```

E emita o certificado:

```bash
sudo certbot certonly \
  --dns-cloudflare \
  --dns-cloudflare-credentials /root/.secrets/cloudflare.ini \
  -d vinicgobbi.dev.br -d '*.vinicgobbi.dev.br'
```

Repare no `*.vinicgobbi.dev.br`: com o DNS-01, dá para emitir um **certificado curinga** (*wildcard*), que vale para qualquer subdomínio de primeiro nível (`wiki.`, `app.`, `status.`...). Esse é exatamente o certificado que uso no homelab, e dá para confirmar os nomes que ele cobre:

```bash
openssl s_client -connect 192.168.15.150:443 -servername vinicgobbi.dev.br < /dev/null 2>/dev/null | openssl x509 -noout -ext subjectAltName -enddate
```

```text
X509v3 Subject Alternative Name: 
    DNS:*.vinicgobbi.dev.br, DNS:vinicgobbi.dev.br
notAfter=Feb  2 01:08:50 2027 GMT
```

Um único certificado serve para todos os serviços do servidor. É só apontar o `SSLCertificateFile` e o `SSLCertificateKeyFile` de cada Virtual Host para `/etc/letsencrypt/live/vinicgobbi.dev.br/`, como vamos fazer no post de proxy reverso (e lembrar do hook de reload). O curinga só cobre **um nível**: `www.wiki.vinicgobbi.dev.br` precisaria de um certificado à parte.

O arquivo de renovação, em `/etc/letsencrypt/renewal/vinicgobbi.dev.br.conf`, guarda como o certificado foi emitido, e é por ele que o `certbot renew` sabe que deve usar o DNS da Cloudflare de novo:

```ini
[renewalparams]
authenticator = dns-cloudflare
server = https://acme-v02.api.letsencrypt.org/directory
key_type = ecdsa
```

O `key_type = ecdsa` é outro detalhe interessante: as versões atuais do Certbot geram chaves **ECDSA** por padrão, menores e mais rápidas que as RSA, com a mesma segurança.

> O token de API dá acesso ao DNS do seu domínio, então trate ele como uma senha: nunca coloque num repositório e dê só a permissão mínima necessária.

## Considerações Finais

Recapitulando: o HTTPS é o HTTP dentro de um túnel **TLS**, que garante sigilo e autenticidade. A autenticidade vem do **certificado**, assinado por uma **Autoridade Certificadora** em que o navegador confia. O **Let's Encrypt** emite esses certificados de graça, e o **Certbot** cuida do desafio, da configuração do Apache e da **renovação automática** pelo timer do systemd. Por fim, um `Redirect permanent` no Virtual Host da porta 80 manda todo mundo para o HTTPS.

No meio do caminho, o Certbot habilitou um tal de `mod_ssl` sem pedir licença. No próximo post, vamos entender o que são os **módulos** do Apache, como habilitar e desabilitar cada um, e quais são os mais usados no dia a dia.

Até lá, faça o teste no [SSL Labs](https://www.ssllabs.com/ssltest/) com o seu domínio. Ele dá uma nota para a configuração de TLS do seu servidor e explica cada detalhe, e é bem satisfatório ver aquele **A** aparecer!
