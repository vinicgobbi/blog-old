---
title: "Apache #2: Instalação e primeiro contato"
date: 2026-11-30 18:00
categoria: Série Apache
tags: [linux, apache, servidores, ubuntu]
capa: assets/img/posts/2026-11-30-apache-02-instalacao/capa.svg
resumo: "Segundo post da série sobre Apache, agora com mão na massa: instalação no Ubuntu Server, liberação do firewall, um passeio pela estrutura de diretórios em /etc/apache2, os comandos para gerenciar o serviço (e a diferença entre restart e graceful) e o nosso primeiro Hello World."
---

> Este post faz parte da [Série sobre Apache](/categorias/serie-apache)

## Introdução

Sejam bem-vindos ao segundo post da série sobre Apache! No [primeiro post](/posts/apache-1-o-que-e-um-servidor-web-e-onde-o-apache-entra), a gente viu o que um servidor web faz e onde o Apache entra no caminho de uma requisição. Foi bastante teoria, então hoje a ideia é o contrário: **instalar o Apache e começar a mexer nele**.

Vamos sair daqui com o Apache rodando no Ubuntu Server, entendendo onde fica cada arquivo importante, sabendo ligar, desligar e recarregar o serviço do jeito certo e, claro, com o nosso primeiro "Hello World" no ar.

## Instalando no Ubuntu Server

Como eu comentei no anúncio da série, os exemplos rodam no **Ubuntu Server 26.04 LTS** do meu homelab. No Ubuntu (e no Debian), o pacote do Apache se chama `apache2` e está no repositório oficial, então a instalação são dois comandos:

```bash
sudo apt update
sudo apt install apache2
```

No Ubuntu, o serviço já é **iniciado e habilitado** automaticamente no final da instalação, ou seja, ele já está rodando e vai subir sozinho sempre que o servidor ligar. Dá para conferir com o `systemctl`:

```bash
systemctl status apache2
```

```text
● apache2.service - The Apache HTTP Server
     Loaded: loaded (/usr/lib/systemd/system/apache2.service; enabled; preset: enabled)
     Active: active (running) since Sun 2026-11-29 14:02:11 -03; 1min 3s ago
 Invocation: 59b072f5b9ee444886bc06eb837add1c
       Docs: https://httpd.apache.org/docs/2.4/
   Main PID: 2154 (apache2)
     Status: "Total requests: 0; Idle/Busy workers 100/0;Requests/sec: 0; Bytes served/sec:   0 B/sec"
      Tasks: 11 (limit: 1607)
     ...
```

O que importa aqui é o `enabled` (sobe junto com o sistema) e o `active (running)` (está rodando agora). A linha `Status` é um bônus: o próprio Apache informa ao systemd quantas requisições já atendeu, então dá para ver o movimento do servidor sem abrir nenhum log. Aperte `q` para sair.

### Liberando o firewall

Se o seu servidor usa o **UFW**, o firewall padrão do Ubuntu, ele vai bloquear as conexões na porta 80 até você liberar. A boa notícia é que o pacote do Apache já registra uns "perfis" no UFW para facilitar:

```bash
sudo ufw app list
```

```text
Available applications:
  Apache
  Apache Full
  Apache Secure
  OpenSSH
```

- **Apache:** só a porta `80` (HTTP);
- **Apache Secure:** só a porta `443` (HTTPS);
- **Apache Full:** as duas.

Por enquanto só precisamos do HTTP. O HTTPS fica para o quinto post, quando a gente tiver um certificado:

```bash
sudo ufw allow 'Apache'
sudo ufw status
```

> Se o `ufw status` disser `Status: inactive`, o firewall está desligado e nada está sendo bloqueado. Se quiser ligar, libere o SSH **antes** com `sudo ufw allow OpenSSH`. Senão, no momento do `sudo ufw enable`, você perde o acesso ao servidor que está administrando remotamente.

### Testando

Agora é só descobrir o IP do servidor:

```bash
hostname -I
```

Se aparecer mais de um endereço, como no meu servidor, que também roda Docker e uma VPN, o que interessa é o da sua rede local, normalmente o primeiro da lista. No meu caso, o servidor está em `192.168.15.150`, e esse é o IP que vou usar nos exemplos. Abrindo `http://192.168.15.150` no navegador de qualquer máquina da rede, aparece a famosa **"Apache2 Default Page"**, com um grande **"It works!"** no topo. É a página de boas-vindas que vem com o pacote do Ubuntu.

Pelo terminal, com o `curl` que a gente usou no post anterior, dá para ver a resposta direto do servidor:

```bash
curl -I http://192.168.15.150
```

```http
HTTP/1.1 200 OK
Date: Sun, 29 Nov 2026 17:05:42 GMT
Server: Apache/2.4.66 (Ubuntu)
Last-Modified: Sun, 29 Nov 2026 17:02:10 GMT
ETag: "29b0-655ef296ce235"
Accept-Ranges: bytes
Content-Length: 10672
Vary: Accept-Encoding
Content-Type: text/html
```

Um `200 OK` e o cabeçalho `Server` dizendo que é um Apache. Instalação concluída!

## Estrutura de diretórios

Antes de sair editando qualquer coisa, vale entender onde o Apache guarda tudo. São basicamente três lugares: a **configuração** fica em `/etc/apache2`, os **sites** ficam em `/var/www` e os **logs** ficam em `/var/log/apache2`.

![Estrutura de diretórios do Apache no Ubuntu](https://apiblog.vinicgobbi.dev.br/storage/media/2026/11/nM9KZYpRw1qUMIODxman00ewTDDCgz5vYmbbZLP6.svg)
_Os três lugares que você vai visitar o tempo todo: configuração, sites e logs_

### /etc/apache2: a configuração

Essa é a pasta mais importante, e à primeira vista ela assusta um pouco:

```text
/etc/apache2/
├── apache2.conf
├── envvars
├── magic
├── ports.conf
├── conf-available/
├── conf-enabled/
├── mods-available/
├── mods-enabled/
├── sites-available/
│   ├── 000-default.conf
│   └── default-ssl.conf
└── sites-enabled/
    └── 000-default.conf -> ../sites-available/000-default.conf
```

- **`apache2.conf`:** o arquivo principal. É o primeiro que o Apache lê, e é ele que manda carregar todos os outros.
- **`ports.conf`:** define em quais portas o Apache fica ouvindo (a `80` e, quando o HTTPS estiver ativo, a `443`).
- **`envvars`:** variáveis usadas pela configuração, como o usuário que roda o Apache (`www-data`) e a pasta dos logs.
- **`magic`:** uma tabela que ajuda o Apache a descobrir o tipo de um arquivo pelo conteúdo. Você praticamente nunca vai mexer nele.
- **`sites-available/` e `sites-enabled/`:** a configuração de cada site. O `000-default.conf` é o site que mostrou o "It works!" agora há pouco.
- **`mods-available/` e `mods-enabled/`:** os **módulos**, que são as funcionalidades extras do Apache (HTTPS, reescrita de URLs, PHP...). Eles ganham um post só deles mais para frente.
- **`conf-available/` e `conf-enabled/`:** trechos de configuração global que não pertencem a nenhum site específico.

Repare nos pares `*-available` e `*-enabled`. A ideia é que tudo o que **existe** fica em `available`, e só o que está **ativo** aparece em `enabled`, na forma de um atalho (um *link simbólico*). É por isso que o `000-default.conf` de `sites-enabled` tem aquela setinha apontando para o arquivo de `sites-available`. Esse esquema é a base do próximo post, então por enquanto basta saber que ele existe.

### /var/www: os sites

É aqui que ficam os arquivos que o Apache entrega para os visitantes. Logo depois da instalação, só existe a pasta `/var/www/html`, com um único arquivo dentro: o `index.html` da página de boas-vindas.

O caminho até essa pasta é definido por uma diretiva chamada `DocumentRoot`, dentro do `000-default.conf`. Quando alguém pede `http://192.168.15.150/foto.png`, o Apache procura o arquivo `/var/www/html/foto.png`.

### /var/log/apache2: os logs

Toda requisição que chega e todo erro que acontece ficam registrados aqui:

- **`access.log`:** uma linha para cada requisição atendida;
- **`error.log`:** erros, avisos e mensagens de inicialização do Apache;
- **`other_vhosts_access.log`:** acessos dos sites que não têm um log próprio configurado. Ele vai fazer mais sentido no post sobre Virtual Hosts.

Esses arquivos só podem ser lidos pelo `root` e pelo grupo `adm`, então use `sudo` para abri-los. Os logs ganham um post inteiro mais à frente, mas a gente já vai espiar o `access.log` daqui a pouco.

> **E no Fedora ou no RHEL?** Lá o pacote se chama `httpd` (`sudo dnf install httpd`) e a organização é diferente: o arquivo principal é o `/etc/httpd/conf/httpd.conf`, os trechos extras ficam em `/etc/httpd/conf.d/` e os logs em `/var/log/httpd/`. Também não existe o esquema de `available` e `enabled`, e o serviço não sobe sozinho depois da instalação: é preciso rodar `sudo systemctl enable --now httpd` e liberar a porta no `firewalld`.

## Gerenciando o serviço

O Apache é um serviço do **systemd**, então o dia a dia dele é feito com o `systemctl`:

| Comando | O que faz |
| --- | --- |
| `sudo systemctl start apache2` | Inicia o serviço |
| `sudo systemctl stop apache2` | Para o serviço |
| `sudo systemctl restart apache2` | Para e inicia de novo |
| `sudo systemctl reload apache2` | Recarrega a configuração **sem derrubar** as conexões |
| `sudo systemctl enable apache2` | Faz o serviço subir junto com o sistema |
| `sudo systemctl disable apache2` | Faz o serviço **não** subir junto com o sistema |
| `systemctl status apache2` | Mostra se está rodando e as últimas mensagens |

Além dele, o Apache tem a sua própria ferramenta de controle, o `apache2ctl` (nas outras distros, `apachectl`). Dela, o comando que você mais vai usar é o que **testa a configuração** sem aplicar nada:

```bash
sudo apache2ctl configtest
```

```text
AH00558: apache2: Could not reliably determine the server's fully qualified domain name, using 127.0.1.1. Set the 'ServerName' directive globally to suppress this message
Syntax OK
```

O que vale é o **`Syntax OK`** no final. Aquele aviso `AH00558` aparece em praticamente toda instalação nova e não impede nada de funcionar: ele só diz que o Apache não sabe qual é o nome do próprio servidor. A gente resolve ele no próximo post, quando entender o que é a diretiva `ServerName`.

> Crie o hábito: **mexeu na configuração, rode o `configtest`** antes de recarregar. Se houver um erro de digitação, ele mostra o arquivo e a linha do problema, e o Apache que está no ar continua funcionando com a configuração antiga.

### restart × reload (graceful)

Os dois comandos aplicam uma configuração nova, mas de um jeito bem diferente, e entender isso evita muita dor de cabeça.

![Diferença entre restart e graceful no Apache](https://apiblog.vinicgobbi.dev.br/storage/media/2026/11/TIFUbQdispnCf3bPouuelmETn6w1rK9bw0UV0f4z.svg)
_O restart corta tudo de uma vez; o graceful deixa cada conexão terminar antes de trocar_

- O **`restart`** para o Apache por completo e inicia de novo. Quem estava no meio de um download tem a conexão cortada, e durante esse intervalo o servidor não atende ninguém. Pior: se a configuração nova tiver um erro, o Apache **não volta**, e o site fica fora do ar até você corrigir.
- O **`reload`** faz o que o Apache chama de **graceful restart**. O processo principal lê a configuração de novo e avisa os processos filhos para terminarem a requisição que estão atendendo antes de sair. Os novos processos já nascem com a configuração atualizada, e ninguém tem a conexão cortada. Se a configuração tiver erro, ele recusa a troca e mantém a antiga.

No Ubuntu, o `systemctl reload apache2` chama por baixo dos panos o `apachectl graceful`, então os dois fazem a mesma coisa. Na prática:

- **Mudou a configuração?** `configtest` e depois `reload`.
- **O `restart` fica para casos específicos**, como depois de trocar o MPM ou quando o Apache está travado.

Por fim, quando o Apache se recusar a subir, o `status` mostra só as últimas linhas. Para ver o histórico completo das mensagens do serviço, use o `journalctl`:

```bash
sudo journalctl -u apache2 --since today
```

## Hello World

Hora de trocar a página padrão pela nossa! O Apache serve o que estiver em `/var/www/html`, então basta substituir o `index.html` que veio com o pacote. Primeiro, guarde o original com outro nome, caso queira consultar depois:

```bash
sudo mv /var/www/html/index.html /var/www/html/index.html.original
```

Agora crie o novo arquivo:

```bash
sudo nano /var/www/html/index.html
```

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Hello World</title>
</head>
<body>
  <h1>Hello World!</h1>
  <p>Servido pelo Apache, direto do meu homelab.</p>
</body>
</html>
```

Salve com `Ctrl + O`, `Enter`, e saia com `Ctrl + X`. Agora atualize a página no navegador ou rode o `curl` de novo:

```bash
curl http://192.168.15.150
```

Repare que **não foi preciso recarregar o Apache**. Ele lê os arquivos do disco a cada requisição, então mudanças no **conteúdo** aparecem na hora. O `reload` só é necessário quando você muda a **configuração**.

### Espiando o log

Para fechar, abra o `access.log` em modo de acompanhamento e atualize a página algumas vezes:

```bash
sudo tail -f /var/log/apache2/access.log
```

```text
192.168.15.10 - - [29/Nov/2026:14:21:07 -0300] "GET / HTTP/1.1" 200 466 "-" "Mozilla/5.0 (X11; Linux x86_64) ..."
```

Cada linha é uma requisição: o **IP** de quem pediu, a **data**, a **linha da requisição** (método, caminho e versão, exatamente como vimos no primeiro post), o **status**, o **tamanho** da resposta em bytes e o **navegador** usado. Aperte `Ctrl + C` para sair.

### O primeiro 403

Só para ver um erro acontecendo de propósito: o Apache roda como o usuário `www-data`, e ele precisa ter permissão de **leitura** nos arquivos que vai servir. O nosso `index.html` pertence ao `root`, mas pode ser lido por todo mundo, por isso funcionou. Agora tire essa permissão:

```bash
sudo chmod 600 /var/www/html/index.html
curl -I http://192.168.15.150
```

```http
HTTP/1.1 403 Forbidden
```

E no `error.log` aparece o motivo, com todas as letras:

```bash
sudo tail -n 1 /var/log/apache2/error.log
```

```text
[core:error] [pid 2301] (13)Permission denied: [client 192.168.15.10:51344] AH00132: file permissions deny server access: /var/www/html/index.html
```

Guarda essa dica, porque ela vale para a série inteira: **quando der erro, a resposta quase sempre está no `error.log`**. Agora devolva a permissão para tudo voltar ao normal:

```bash
sudo chmod 644 /var/www/html/index.html
```

## Considerações Finais

Recapitulando: instalamos o Apache com o `apt`, liberamos a porta 80 no UFW e vimos que a configuração fica em `/etc/apache2`, os sites em `/var/www` e os logs em `/var/log/apache2`. Também aprendemos a gerenciar o serviço, a testar a configuração com o `configtest` e por que o `reload` (graceful) é quase sempre melhor que o `restart`. E, de quebra, colocamos o nosso Hello World no ar e provocamos o primeiro `403`.

Mas a gente ainda está tratando a configuração como uma caixa-preta. No próximo post, vamos abrir os arquivos de `/etc/apache2` e entender o que são as diretivas, o que significam blocos como `<Directory>` e `<Location>`, e como o Apache junta tantos arquivos em uma configuração só. E, finalmente, vamos dar um fim naquele aviso `AH00558`.

Até lá, deixa o `tail -f` do `access.log` aberto por um tempo e acessa o servidor de outros dispositivos da sua rede, como o celular. É bem legal ver cada requisição aparecendo em tempo real!
