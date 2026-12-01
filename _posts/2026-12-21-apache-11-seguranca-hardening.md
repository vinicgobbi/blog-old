---
title: "Apache #11: Segurança e hardening"
date: 2026-12-21 18:00
categoria: Série Apache
tags: [linux, apache, servidores, segurança, apparmor]
capa: assets/img/posts/2026-12-21-apache-11-seguranca-hardening/capa.svg
resumo: "No décimo primeiro post da série sobre Apache, a gente endurece o servidor em camadas: esconde a versão com ServerTokens e ServerSignature, adiciona cabeçalhos de segurança como HSTS e CSP, revisa permissões e arquivos expostos, entende o papel do AppArmor (e do SELinux) e coloca um WAF com mod_security e o OWASP CRS."
---

> Este post faz parte da [Série sobre Apache](/categorias/serie-apache)

## Introdução

Sejam bem-vindos a mais um post da série sobre Apache! No [post anterior](/posts/apache-10-logs-e-troubleshooting), vimos que qualquer servidor exposto na internet recebe visitas de robôs procurando `/.env`, `/wp-login.php` e versões vulneráveis de tudo que você puder imaginar. Hoje é dia de dificultar a vida deles.

**Hardening** é o nome que se dá ao processo de "endurecer" um sistema: tirar o que não precisa, fechar o que está aberto sem necessidade e adicionar proteções extras. Não existe uma configuração mágica que deixa o servidor 100% seguro. O que existe é **defesa em camadas**: cada medida fecha uma porta, e um atacante precisa passar por todas.

![Camadas de segurança de um servidor web](camadas-seguranca.svg)
_Nenhuma camada é perfeita sozinha; juntas, elas tornam o ataque muito mais difícil_

Já fizemos várias delas ao longo da série: HTTPS no quinto post, `Options -Indexes` no terceiro, aplicações escutando só no `127.0.0.1` no nono. Agora vamos às que faltam.

## Escondendo informações

Lembra do cabeçalho `Server`, do primeiro post? Olha o que o meu servidor responde:

```bash
curl -sI http://192.168.15.150 | grep -i '^server'
```

```text
Server: Apache/2.4.66 (Ubuntu)
```

Ele entrega o servidor, a **versão exata** e o sistema operacional. Para um atacante, isso é um atalho: basta procurar vulnerabilidades conhecidas daquela versão. E as páginas de erro geradas pelo Apache ainda mostram a mesma informação no rodapé.

Quem controla isso são duas diretivas, que no Ubuntu ficam em `/etc/apache2/conf-available/security.conf`. Os valores padrão são estes:

```apache
ServerTokens OS
ServerSignature On
TraceEnable Off
```

- **`ServerTokens`:** quanto o cabeçalho `Server` revela. O `OS` mostra a versão e o sistema; o **`Prod`** mostra só `Apache`;
- **`ServerSignature`:** se as páginas de erro geradas pelo Apache mostram a assinatura no rodapé;
- **`TraceEnable`:** desliga o método HTTP `TRACE`, que só serve para depuração. O Ubuntu já vem com ele desligado.

Edite o arquivo e troque para:

```apache
ServerTokens Prod
ServerSignature Off
TraceEnable Off
```

Depois do `configtest` e do `reload`:

```text
Server: Apache
```

Sem versão e sem sistema operacional.

> Esconder a versão é **segurança por obscuridade**: atrapalha a varredura automática, mas não protege uma versão vulnerável. A proteção de verdade é manter o Apache **atualizado**, e no Ubuntu o pacote `unattended-upgrades` instala as atualizações de segurança automaticamente.

O mesmo vale para o PHP, que por padrão adiciona um `X-Powered-By: PHP/8.5.4` em todas as respostas. Para tirar, coloque `expose_php = Off` no `/etc/php/8.5/fpm/php.ini` e reinicie o FPM.

## Headers de segurança

Os navegadores modernos têm várias proteções que só são ativadas quando o servidor **pede**, por meio de cabeçalhos HTTP. Com o `mod_headers` (do post de módulos), dá para adicionar todos eles. Crie o arquivo `/etc/apache2/conf-available/headers-seguranca.conf`:

```apache
<IfModule mod_headers.c>
	Header always set X-Content-Type-Options "nosniff"
	Header always set Referrer-Policy "strict-origin-when-cross-origin"
	Header always set X-Frame-Options "SAMEORIGIN"
	Header always set Permissions-Policy "camera=(), microphone=(), geolocation=()"
</IfModule>
```

- **`X-Content-Type-Options: nosniff`:** impede o navegador de "adivinhar" o tipo de um arquivo. Sem ele, um arquivo de texto enviado por um usuário poderia ser executado como JavaScript;
- **`Referrer-Policy`:** controla quanto da URL atual é enviado para outros sites quando o visitante clica num link;
- **`X-Frame-Options`:** impede que outros sites coloquem o seu dentro de um `<iframe>`, a base do ataque de *clickjacking*;
- **`Permissions-Policy`:** desliga recursos do navegador que o site não usa, como câmera e microfone.

O `always` faz o cabeçalho ser enviado também nas respostas de erro e de redirecionamento. Habilite com `sudo a2enmod headers` e `sudo a2enconf headers-seguranca`, e confira:

```bash
curl -sI https://wiki.vinicgobbi.dev.br | grep -iE 'x-content|referrer|x-frame|permissions'
```

### HSTS

O **HSTS** (*HTTP Strict Transport Security*) diz ao navegador: "nos próximos X segundos, **só** acesse este domínio por HTTPS, mesmo que o usuário digite `http://`". Isso fecha a pequena janela que o redirecionamento do quinto post deixa aberta: o primeiro acesso por HTTP, antes do redirecionamento, que pode ser interceptado. Ele vai **no Virtual Host da porta 443**:

```apache
Header always set Strict-Transport-Security "max-age=31536000"
```

O `max-age=31536000` é um ano, em segundos.

> O HSTS é difícil de desfazer: o navegador guarda a informação pelo tempo do `max-age`, e se o HTTPS do site quebrar, os visitantes **não conseguem** mais entrar. Comece com um valor baixo, como `max-age=300` (5 minutos), e aumente quando tiver certeza. E só adicione o `includeSubDomains` se **todos** os subdomínios tiverem HTTPS.

### Content-Security-Policy

O **CSP** é o mais poderoso de todos: ele diz de onde a página pode carregar scripts, estilos, imagens e fontes. Se um atacante conseguir injetar um `<script>` no seu site (um ataque de **XSS**), o navegador se recusa a executar, porque ele não está na lista permitida. Uma política bem restritiva para um site que só usa recursos próprios:

```apache
Header always set Content-Security-Policy "default-src 'self'; img-src 'self' data:; object-src 'none'; frame-ancestors 'self'"
```

O problema é que um CSP mal ajustado **quebra o site**: scripts de analytics, fontes do Google, vídeos incorporados... tudo que vem de outro domínio precisa ser liberado. Para descobrir o que o seu site usa sem quebrar nada, comece com o modo de **só relatar**:

```apache
Header always set Content-Security-Policy-Report-Only "default-src 'self'"
```

O navegador não bloqueia nada, mas mostra no console (F12) tudo que **teria** bloqueado. Ajuste a política até o console ficar limpo e, aí sim, troque para o `Content-Security-Policy`.

> Para testar tudo de uma vez, o [securityheaders.com](https://securityheaders.com) analisa os cabeçalhos do seu site e dá uma nota, no mesmo estilo do SSL Labs do quinto post.

## Permissões de arquivos

O Apache roda como o usuário **`www-data`**, e a regra de ouro é: ele deve conseguir **ler** o que vai servir, e **escrever só onde for estritamente necessário**. Foi o que fizemos no deploy do Laravel, no oitavo post:

- os arquivos pertencem ao **seu usuário**, com o grupo `www-data`;
- pastas com `755`, arquivos com `644`;
- escrita para o `www-data` só nas pastas de upload e cache;
- **nunca** `chmod 777`.

Assim, mesmo que um atacante consiga executar código pela aplicação, ele não consegue alterar o próprio site para, por exemplo, instalar um *backdoor*.

### Desligando a listagem em todo o servidor

No terceiro post, desligamos a listagem de arquivos num site específico. Para garantir que nenhum site novo nasça com ela ligada, desligue no nível global, num arquivo em `conf-available`:

```apache
<Directory /var/www/>
	Options -Indexes
</Directory>
```

Ou, se nenhum site seu usa listagem, desabilite o módulo de vez, como vimos no sexto post: `sudo a2dismod --force autoindex`.

### Bloqueando arquivos ocultos

O Apache já bloqueia os arquivos `.ht*`. Mas e o `.env`, o `.git` e outros arquivos que começam com ponto e que às vezes acabam no `DocumentRoot` por descuido? Uma pasta `.git` exposta, por exemplo, permite baixar **todo o código-fonte** do site, com o histórico. Esta regra responde `404` para qualquer caminho que comece com ponto, com exceção do `.well-known`, que o Let's Encrypt precisa:

```apache
RedirectMatch 404 /\.(?!well-known)
```

O `404`, em vez do `403`, nem confirma para o robô que o arquivo existe.

## AppArmor

As camadas anteriores tentam impedir que um atacante entre. O **AppArmor** pensa no que acontece **se ele entrar**. Ele é um sistema de **controle de acesso obrigatório** (MAC) do kernel Linux, que vem ativo no Ubuntu. Com ele, cada programa ganha um **perfil**: uma lista de quais arquivos ele pode ler, quais pode escrever e o que mais pode fazer. Qualquer coisa fora da lista é bloqueada pelo kernel, **mesmo que as permissões do sistema de arquivos deixem**.

Na prática: se alguém explorar uma falha numa aplicação PHP, o máximo que consegue é o que o perfil do Apache permite. Ler o `/etc/shadow` ou a sua pasta pessoal, por exemplo, fica impossível.

### O Apache não vem confinado

Aqui tem uma pegadinha. Muitos serviços do Ubuntu já vêm com um perfil de AppArmor ativo, mas o Apache **não**. Dá para conferir no próprio processo:

```bash
ps -eZ | grep apache2 | head -3
```

```text
unconfined                      1104499 ?        00:00:24 apache2
unconfined                      1104506 ?        00:00:33 apache2
unconfined                      1104508 ?        00:00:33 apache2
```

Essa é a saída real do meu servidor: **`unconfined`**, ou seja, sem nenhum perfil. O `sudo aa-status` mostra a lista completa de programas confinados, e o Apache não está lá.

### Criando um perfil

Não existe um perfil pronto para o Apache no Ubuntu: nem o pacote `apparmor-profiles`, com os perfis de exemplo, traz um completo (eu conferi). O que o AppArmor oferece é uma **abstração**, a `/etc/apparmor.d/abstractions/apache2-common`, com as regras básicas que todo perfil do Apache precisa. O perfil em si a gente constrói observando o que o Apache faz, com as ferramentas do `apparmor-utils`:

```bash
sudo apt install apparmor-utils
```

O caminho seguro para ativar um perfil é sempre o mesmo:

1. Gere um perfil inicial, bem básico, e carregue em **modo de reclamação** (*complain*), em que nada é bloqueado e as violações só são **registradas**:

```bash
sudo aa-autodep /usr/sbin/apache2
sudo aa-complain /usr/sbin/apache2
sudo systemctl restart apache2
```

O `aa-autodep` cria o arquivo `/etc/apparmor.d/usr.sbin.apache2`, que você pode abrir e completar, por exemplo com um `#include <abstractions/apache2-common>`.

2. Use os sites normalmente por alguns dias. Tudo que o perfil **teria** bloqueado aparece nos logs do kernel:

```bash
sudo journalctl -k | grep -i apparmor
```

3. Ajuste o perfil com o `sudo aa-logprof`, que lê essas violações e pergunta, uma a uma, se devem ser permitidas;

4. Quando os logs ficarem limpos, passe para o **modo de bloqueio** (*enforce*):

```bash
sudo aa-enforce /usr/sbin/apache2
```

Para ir além, o módulo `libapache2-mod-apparmor` permite que **cada Virtual Host** rode com um subperfil (um *hat*) diferente, com a diretiva `AADefaultHatName`. Assim, mesmo que um site seja comprometido, ele não consegue ler os arquivos dos outros.

> Ir direto para o `enforce` é a receita para um site fora do ar sem explicação: o Apache tenta ler um arquivo, o kernel bloqueia, e no `error.log` aparece só um `Permission denied`, mesmo com as permissões certas. **Se as permissões estão certas e mesmo assim dá `Permission denied`, olhe o `journalctl -k`.**

### E o SELinux?

No **Fedora** e no **RHEL**, o equivalente é o **SELinux**, e a grande diferença é que lá o Apache (`httpd`) **já vem confinado** por padrão. Em vez de caminhos de arquivos, o SELinux usa **rótulos**: o Apache só lê arquivos com o rótulo `httpd_sys_content_t`. Por isso, quem vem do Ubuntu costuma esbarrar em dois problemas clássicos:

- um site criado fora de `/var/www` dá `403` até o rótulo ser corrigido (com o `semanage fcontext` e o `restorecon`);
- o proxy reverso do nono post não funciona até liberar a conexão com `sudo setsebool -P httpd_can_network_connect on`.

A tentação de desligar o SELinux é grande, mas ele é justamente o que salva o servidor no dia em que algo dá errado.

## mod_security

A última camada é um **WAF** (*Web Application Firewall*): um filtro que analisa o **conteúdo** de cada requisição e bloqueia as que parecem ataques, como injeção de SQL e XSS, antes de chegarem na aplicação. No Apache, o WAF mais conhecido é o **ModSecurity**, que hoje é mantido pela OWASP.

Sozinho, o ModSecurity é só um motor que executa regras. As regras vêm do **OWASP Core Rule Set** (CRS), um conjunto mantido pela comunidade que cobre os ataques mais comuns. Os dois estão no repositório do Ubuntu:

```bash
sudo apt install libapache2-mod-security2 modsecurity-crs
```

O pacote já habilita o módulo e as regras do CRS, mas vem em modo **só detecção**. Copie o arquivo de configuração recomendado:

```bash
sudo cp /etc/modsecurity/modsecurity.conf-recommended /etc/modsecurity/modsecurity.conf
sudo systemctl restart apache2
```

Nesse arquivo, a diretiva mais importante é a primeira:

```apache
SecRuleEngine DetectionOnly
```

No **`DetectionOnly`**, nada é bloqueado: os ataques detectados só são registrados no `/var/log/apache2/modsec_audit.log`. Faça um teste com uma tentativa de injeção de SQL bem clássica:

```bash
curl -s -o /dev/null -w '%{http_code}\n' "https://wiki.vinicgobbi.dev.br/?id=1'%20OR%20'1'='1"
```

Ainda responde `200`, mas o pedido aparece no log de auditoria, com as regras do CRS que ele disparou.

Assim como no AppArmor, o caminho seguro é deixar em `DetectionOnly` por um tempo, olhar o log em busca de **falsos positivos** (pedidos legítimos que o CRS considerou ataque, o que é comum em painéis administrativos e editores de texto) e só então trocar para:

```apache
SecRuleEngine On
```

A partir daí, o mesmo `curl` recebe um **`403 Forbidden`**, e o ataque nem chega na aplicação.

> Um WAF não substitui código seguro: ele é uma rede de proteção para o que escapar. Mas é uma rede muito boa, principalmente para aplicações de terceiros que você não controla, como plugins de CMS.

## Considerações Finais

Recapitulando: segurança é feita em **camadas**. Com o **`ServerTokens Prod`** e o **`ServerSignature Off`**, o servidor para de anunciar a versão. Os **cabeçalhos de segurança** (com destaque para o **HSTS** e o **CSP**) ativam as proteções dos navegadores. **Permissões** mínimas e o bloqueio de **arquivos ocultos** reduzem o que pode vazar. O **AppArmor** (ou o SELinux) limita o estrago se alguém entrar, lembrando que no Ubuntu o Apache **não vem confinado**. E o **`mod_security`** com o **OWASP CRS** filtra os ataques antes de chegarem na aplicação. Em tudo que pode bloquear tráfego legítimo, o caminho é o mesmo: primeiro **observar**, depois **bloquear**.

Chegamos ao último post da série! No próximo, vamos falar de **performance**: comparar os MPMs na prática, comprimir as respostas, configurar cache e, para não ficar no achismo, **medir** tudo com um benchmark de verdade no meu homelab.

Até lá, passa o seu site no [securityheaders.com](https://securityheaders.com) e no [SSL Labs](https://www.ssllabs.com/ssltest/), e vê quantos pontos dá para ganhar com o que vimos hoje!
