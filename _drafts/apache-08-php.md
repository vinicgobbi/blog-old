---
title: "Apache #8: Apache com PHP"
categoria: Série Apache
tags: [linux, apache, servidores, php, laravel]
capa: assets/img/posts/apache-08-php/capa.svg
resumo: "No oitavo post da série sobre Apache, o servidor começa a rodar PHP: as diferenças entre mod_php, CGI e PHP-FPM, a configuração do PHP-FPM com proxy_fcgi e o MPM event, como testar com phpinfo() sem se expor e, de bônus, o deploy de uma aplicação Laravel."
---

> Este post faz parte da [Série sobre Apache](/categorias/serie-apache)

## Introdução

Sejam bem-vindos a mais um post da série sobre Apache! Até aqui, o nosso servidor só entregou **arquivos estáticos**: HTML, CSS, imagens. Lá no [primeiro post](/posts/apache-1-o-que-e-um-servidor-web-e-onde-o-apache-entra), vimos que o conteúdo **dinâmico** é gerado na hora por uma aplicação, e que o servidor web normalmente só repassa o pedido para ela.

Hoje vamos fazer isso com a linguagem que tem a relação mais antiga com o Apache: o **PHP**. Vamos ver as formas de juntar os dois, configurar a mais recomendada hoje (o **PHP-FPM**) e, de bônus, colocar uma aplicação **Laravel** no ar. Aliás, a API que entrega os posts deste blog é justamente uma aplicação Laravel.

## Como o Apache executa PHP

O Apache não sabe executar PHP sozinho. Ele precisa de alguém que entenda a linguagem, e existem três formas de fazer essa ponte.

![mod_php, CGI e PHP-FPM lado a lado](php-modelos.svg)
_No mod_php, o PHP mora dentro do Apache; no PHP-FPM, ele é um serviço separado_

### CGI

O jeito mais antigo. Para cada pedido de um arquivo `.php`, o Apache **inicia um processo novo** do interpretador PHP, passa os dados da requisição, espera a resposta e encerra o processo. É simples e bem isolado, mas abrir e fechar um processo inteiro a cada pedido é **muito lento**. Hoje, praticamente ninguém usa CGI puro para PHP.

### mod_php

O `mod_php` é um **módulo** (como os do post anterior) que coloca o interpretador PHP **dentro** de cada processo do Apache. Não tem processo novo nem comunicação entre processos: o próprio Apache executa o código. Por muitos anos, foi o padrão.

O problema é que o PHP **não é seguro para rodar em threads** na maioria das instalações. Por isso, o `mod_php` exige o MPM **`prefork`**, aquele com um processo por conexão que vimos no primeiro post. E aí:

- **todos** os processos do Apache carregam o PHP na memória, até os que estão servindo uma imagem ou um CSS;
- você fica preso ao `prefork`, o MPM que mais gasta memória;
- o código PHP roda com o mesmo usuário do Apache (`www-data`) em todos os sites.

Um exemplo real: o meu servidor tem o `mod_php` 8.5 instalado, e por causa dele o MPM ativo é o `prefork`:

```bash
ls /etc/apache2/mods-enabled/ | grep -E 'mpm|php'
```

```text
mpm_prefork.conf
mpm_prefork.load
php8.5.conf
php8.5.load
```

> Fica a dica: no Ubuntu, um simples `sudo apt install php` instala o `libapache2-mod-php` e troca o MPM para o `prefork` **sem avisar**. Foi exatamente o que aconteceu aqui.

### PHP-FPM

O **PHP-FPM** (*FastCGI Process Manager*) roda o PHP como um **serviço separado**, com um conjunto (*pool*) de processos sempre prontos. O Apache conversa com ele pelo protocolo **FastCGI**, normalmente por um *socket* Unix, e só manda para lá os pedidos de arquivos `.php`.

As vantagens:

- o Apache fica **leve**: imagens, CSS e JavaScript são servidos sem passar perto do PHP;
- o Apache fica livre para usar o MPM **`event`**, o mais eficiente;
- cada site pode ter o **seu próprio pool**, rodando com um usuário diferente e com limites próprios;
- dá para reiniciar o PHP sem reiniciar o Apache, e vice-versa.

É a forma recomendada hoje, e é a que vamos configurar.

## Configurando o PHP-FPM

### Instalando

O Ubuntu 26.04 vem com o PHP 8.5. Instale o FPM:

```bash
sudo apt install php8.5-fpm
```

O serviço já sobe sozinho:

```bash
systemctl status php8.5-fpm
```

```text
● php8.5-fpm.service - The PHP 8.5 FastCGI Process Manager
     Loaded: loaded (/usr/lib/systemd/system/php8.5-fpm.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-11-30 15:20:44 -03; 8s ago
     Status: "Ready to handle connections"
     ...
```

E ele fica esperando conexões no socket `/run/php/php8.5-fpm.sock`.

### Trocando o mod_php pelo PHP-FPM

Se o `mod_php` estiver instalado, como no meu caso, desabilite ele e o `prefork`, e habilite o `event` e os módulos que o FPM precisa:

```bash
sudo a2dismod php8.5 mpm_prefork
sudo a2enmod mpm_event proxy_fcgi setenvif
sudo a2enconf php8.5-fpm
```

- **`mpm_event`:** o MPM mais eficiente, agora que o PHP não está mais dentro do Apache;
- **`proxy_fcgi`:** permite ao Apache conversar com o FPM via FastCGI. Ele depende do `mod_proxy`, que o `a2enmod` habilita junto;
- **`php8.5-fpm`:** uma configuração pronta, que vem com o pacote do FPM.

Como estamos trocando o MPM, aqui é obrigatório um **`restart`**:

```bash
sudo apache2ctl configtest
sudo systemctl restart apache2
```

### O que o php8.5-fpm.conf faz

O coração dessa configuração são estas linhas:

```apache
<FilesMatch ".+\.ph(?:ar|p|tml)$">
	SetHandler "proxy:unix:/run/php/php8.5-fpm.sock|fcgi://localhost"
</FilesMatch>
```

É um `<FilesMatch>`, que vimos no terceiro post: para qualquer arquivo terminado em `.php` (ou `.phar`, `.phtml`), o **`SetHandler`** diz ao Apache para não entregar o arquivo, e sim repassar o pedido para o socket do FPM. O resto do arquivo bloqueia arquivos com nomes perigosos, como um `.php` sem nome antes do ponto.

Como ele foi habilitado com o `a2enconf`, vale para **todos os sites**. Se quiser que só um site rode PHP, ou que cada site use um pool diferente, desabilite a configuração global e coloque o `<FilesMatch>` dentro do Virtual Host:

```apache
<VirtualHost *:443>
	ServerName app.vinicgobbi.dev.br
	...
	<FilesMatch "\.php$">
		SetHandler "proxy:unix:/run/php/php8.5-fpm-app.sock|fcgi://localhost"
	</FilesMatch>
</VirtualHost>
```

### Pools

Os pools ficam em `/etc/php/8.5/fpm/pool.d/`. O padrão, `www.conf`, tem estas configurações principais:

```ini
[www]
user = www-data
group = www-data
listen = /run/php/php8.5-fpm.sock
pm = dynamic
pm.max_children = 5
pm.start_servers = 2
pm.min_spare_servers = 1
pm.max_spare_servers = 3
```

O `pm.max_children` é o número máximo de processos PHP ao mesmo tempo, ou seja, quantos pedidos PHP podem ser atendidos simultaneamente. O padrão, 5, é bem conservador. A conta para ajustar é parecida com a do Apache, que vamos ver no post de performance: memória disponível dividida pela memória de cada processo.

Para criar um pool separado para um site, copie o `www.conf` com outro nome, troque o `[www]`, o `user`, o `group` e o `listen`, e reinicie o FPM com `sudo systemctl restart php8.5-fpm`.

## Testando

O teste clássico é o `phpinfo()`, uma função que gera uma página com **todas** as informações do PHP:

```bash
echo '<?php phpinfo();' | sudo tee /var/www/wiki.vinicgobbi.dev.br/public/info.php
```

Abrindo `https://wiki.vinicgobbi.dev.br/info.php`, procure a linha **Server API** logo no topo:

- **`FPM/FastCGI`:** o PHP-FPM está funcionando;
- **`Apache 2.0 Handler`:** ainda é o `mod_php`.

Se em vez da página aparecer o **código-fonte** ou o navegador oferecer o arquivo para **download**, o `SetHandler` não está valendo para aquele site. Se aparecer **`503 Service Unavailable`**, o Apache não conseguiu falar com o FPM: confira se o serviço está rodando e se o caminho do socket está certo. Os detalhes estão no `error.log`.

> **Apague o `info.php` assim que terminar o teste:** `sudo rm /var/www/wiki.vinicgobbi.dev.br/public/info.php`. Ele mostra versões, caminhos do servidor, módulos e variáveis de ambiente, ou seja, tudo o que um atacante gostaria de saber. É impressionante a quantidade de sites em produção com um `phpinfo()` esquecido.

## Bônus: deploy de uma app Laravel

Para fechar, vamos juntar quase tudo o que vimos na série para colocar uma aplicação **Laravel** no ar. Vou supor que o código já está em `/var/www/app`, com as dependências instaladas pelo `composer install --no-dev` e o `.env` configurado.

### O DocumentRoot é a pasta public

O erro mais comum (e mais perigoso) é apontar o `DocumentRoot` para a **raiz** do projeto. Aí, qualquer um pode tentar baixar o `.env`, com a senha do banco e as chaves da aplicação. No Laravel, a única pasta que deve ficar acessível é a **`public`**:

```apache
<VirtualHost *:443>
	ServerName app.vinicgobbi.dev.br
	DocumentRoot /var/www/app/public

	<Directory /var/www/app/public>
		Options -Indexes
		AllowOverride None
		Require all granted
		FallbackResource /index.php
	</Directory>

	ErrorLog ${APACHE_LOG_DIR}/app.vinicgobbi.dev.br-error.log
	CustomLog ${APACHE_LOG_DIR}/app.vinicgobbi.dev.br-access.log combined

	SSLCertificateFile /etc/letsencrypt/live/app.vinicgobbi.dev.br/fullchain.pem
	SSLCertificateKeyFile /etc/letsencrypt/live/app.vinicgobbi.dev.br/privkey.pem
	Include /etc/letsencrypt/options-ssl-apache.conf
</VirtualHost>
```

Repare no **`FallbackResource /index.php`** do post anterior: ele faz o papel do front controller, mandando para o `index.php` tudo que não for arquivo de verdade. O Laravel até traz um `.htaccess` com as regras de reescrita equivalentes, mas, como vimos, no seu próprio servidor é melhor deixar o `AllowOverride None` e resolver no Virtual Host.

### Permissões

O código deve pertencer ao **seu usuário** (o que faz o deploy), e não ao `www-data`. O PHP só precisa **escrever** em duas pastas: a `storage` (logs, cache, sessões, uploads) e a `bootstrap/cache`:

```bash
sudo chown -R $USER:www-data /var/www/app
sudo find /var/www/app -type d -exec chmod 755 {} \;
sudo find /var/www/app -type f -exec chmod 644 {} \;
sudo chmod -R ug+rwX /var/www/app/storage /var/www/app/bootstrap/cache
```

Assim, se a aplicação tiver alguma falha, o PHP não consegue alterar o próprio código. E nada de `chmod 777`: ele resolve o erro de permissão na hora, mas deixa qualquer usuário do sistema escrever nos arquivos.

### Otimizações do Laravel

Por fim, os comandos que o Laravel recomenda para produção, que geram caches da configuração, das rotas e das views:

```bash
cd /var/www/app
php artisan config:cache
php artisan route:cache
php artisan view:cache
```

Com o `configtest`, o `reload` e um `a2ensite`, a aplicação está no ar, servida pelo Apache, com o PHP rodando no FPM e o HTTPS do Let's Encrypt.

## Considerações Finais

Recapitulando: o Apache pode rodar PHP de três formas. O **CGI** cria um processo por pedido e é lento. O **`mod_php`** coloca o PHP dentro do Apache, mas prende o servidor ao `prefork`. E o **PHP-FPM** roda o PHP como um serviço separado, que o Apache acessa pelo **`proxy_fcgi`** e um **`SetHandler`**, liberando o MPM **`event`**. Para testar, o `phpinfo()` mostra a **Server API**, mas não pode ficar esquecido no servidor. E, no Laravel, o `DocumentRoot` é sempre a pasta **`public`**.

Repare que o PHP-FPM é, no fundo, uma aplicação separada para a qual o Apache **repassa** os pedidos. No próximo post, vamos levar essa ideia para qualquer aplicação: com o **proxy reverso**, o Apache fica na frente de apps em Node, Python ou containers Docker.

Até lá, se você tem o `mod_php` instalado, experimenta fazer a troca pelo PHP-FPM e comparar o uso de memória do Apache antes e depois. A diferença costuma ser bem grande!
