---
title: "Apache #1: O que é um servidor web e onde o Apache entra"
date: 2026-11-22 18:00
categoria: Série Apache
tags: [linux, apache, servidores, HTTP, httpd]
capa: assets/img/posts/2026-11-22-apache-01-o-que-e-um-servidor-web/capa.svg
resumo: "No primeiro post da série sobre Apache, a gente entende o que um servidor web faz de verdade: o modelo cliente-servidor, as quatro etapas de uma requisição (DNS, TCP, TLS e HTTP) e como espiar tudo isso com o curl. No final, um pouco da história do Apache e uma comparação com o Nginx e o Caddy."
---

> Este post faz parte da [Série sobre Apache](/categorias/serie-apache)

## Introdução

Sejam bem-vindos ao primeiro post da série sobre Apache! Antes de instalar qualquer coisa, quero dar um passo para trás e responder uma pergunta que parece simples, mas que muita gente pula: **o que, exatamente, um servidor web faz?**

No [post sobre DNS](/posts/o-que-e-e-como-funciona-o-dns), a gente parou no momento em que o navegador descobre o IP do site. Hoje a história continua dali: como o navegador conversa com o servidor, o que acontece do outro lado e onde o Apache se encaixa nisso tudo. No final, ainda tem um pouco de história e uma comparação com os "concorrentes" mais famosos, o Nginx e o Caddy.

## O que é um servidor web

A palavra "servidor" é usada para duas coisas diferentes, e vale separar logo de cara:

- **o computador** (físico ou virtual) que fica ligado em algum lugar, esperando conexões;
- **o programa** que roda nesse computador e atende essas conexões.

Nesta série, quando eu falar em "servidor web", estou falando do **programa**. O Apache é um desses programas, assim como o Nginx, o Caddy, o IIS da Microsoft e vários outros.

O trabalho dele é, no fundo, bem simples de descrever: ficar **ouvindo** em uma porta de rede (a `80` para HTTP e a `443` para HTTPS), **receber pedidos** de clientes e **devolver respostas**. Esse modelo se chama **cliente-servidor**:

![Cliente e servidor trocando requisição e resposta](https://apiblog.vinicgobbi.dev.br/storage/media/2026/11/tLzAYGs8IpaarPFVLp9FGhxNellm78iVeOZsqHY9.svg)
_O modelo cliente-servidor: o cliente pede, o servidor responde_

- O **cliente** é quem faz o pedido. Normalmente é o seu navegador, mas pode ser o `curl` no terminal, um app no celular ou até outro servidor.
- O pedido se chama **requisição** (*request*), e diz algo como "me dá o arquivo `/index.html`".
- O **servidor** recebe a requisição, decide o que fazer com ela e devolve uma **resposta** (*response*): o conteúdo pedido, um erro, um redirecionamento...

Um detalhe importante: quem começa a conversa é **sempre o cliente**. O servidor nunca manda uma página para você "do nada", ele só responde ao que foi pedido.

### Conteúdo estático e dinâmico

O que o servidor faz para montar a resposta depende do que foi pedido:

- **Conteúdo estático:** arquivos que já existem prontos no disco, como HTML, CSS, imagens e JavaScript. O servidor só precisa encontrar o arquivo e mandar do jeito que ele está. Este blog, por exemplo, já foi 100% estático: até pouco tempo atrás, ele era gerado com o Jekyll e publicado como um monte de arquivos HTML prontos.
- **Conteúdo dinâmico:** páginas geradas na hora, como o seu feed numa rede social ou o carrinho de uma loja virtual. Aqui o servidor web normalmente não gera a página sozinho: ele repassa a requisição para uma aplicação (em PHP, Python, Node...) e devolve o que ela produzir. É o caso da versão atual deste blog, em que os posts vêm de uma API.

O Apache sabe fazer as duas coisas, e a gente vai ver ambas na série: arquivos estáticos já no próximo post, e PHP e proxy reverso mais para frente.

## O caminho de uma requisição HTTP

Agora vamos juntar as peças. Imagina que você digitou `https://www.exemplo.com.br` no navegador e apertou Enter. Até a página aparecer na tela, acontecem basicamente quatro etapas:

![Caminho de uma requisição HTTP: DNS, TCP, TLS e HTTP](https://apiblog.vinicgobbi.dev.br/storage/media/2026/11/vt4VmzOdiBd8lR4R3mbOrHK4w9D5vECpWZMOA8ri.svg)
_Do Enter até a resposta: as quatro etapas de uma requisição HTTPS_

**1. DNS: descobrir o IP.** Essa é a parte que vimos em detalhes no [post sobre DNS](/posts/o-que-e-e-como-funciona-o-dns). O navegador pergunta ao resolvedor qual é o IP de `www.exemplo.com.br` e recebe algo como `203.0.113.10`.

**2. TCP: abrir a conexão.** Com o IP em mãos, o navegador abre uma conexão **TCP** com o servidor, na porta `443` (ou `80`, se for HTTP sem o "S"). Isso acontece com o famoso *three-way handshake*, uma troca de três mensagens (`SYN`, `SYN-ACK` e `ACK`) que é basicamente um "oi, tá me ouvindo?", "tô sim, e você?", "tô, bora".

**3. TLS: criptografar a conversa.** Se o endereço é HTTPS, antes de falar qualquer coisa útil, os dois lados negociam uma conexão criptografada usando o **TLS**. É aqui que o servidor apresenta o seu **certificado**, provando que é mesmo o `www.exemplo.com.br` e não um impostor no meio do caminho. Esse assunto ganha um post só para ele mais à frente na série.

**4. HTTP: pedir a página.** Só agora vem a requisição de verdade. E é **aqui que o Apache entra**: ele lê o pedido, descobre qual arquivo ou aplicação deve responder, e devolve a resposta.

Depois disso, o navegador lê o HTML recebido, percebe que a página precisa de um CSS, dois scripts e meia dúzia de imagens, e faz uma nova requisição HTTP para cada um deles. A boa notícia é que ele reaproveita a conexão já aberta, então as etapas 1 a 3 não precisam se repetir toda vez.

### Como é uma requisição por dentro

No HTTP/1.1, a requisição é só **texto**, o que deixa bem fácil de entender. Ela tem uma primeira linha com o **método**, o **caminho** e a **versão** do protocolo, seguida de **cabeçalhos** (*headers*) com informações extras:

```http
GET /index.html HTTP/1.1
Host: www.exemplo.com.br
User-Agent: Mozilla/5.0 (X11; Linux x86_64) ...
Accept: text/html
Accept-Language: pt-BR,pt;q=0.9
```

O cabeçalho `Host` merece atenção: é por ele que o servidor sabe **qual site** você quer, já que um mesmo IP pode hospedar dezenas de domínios diferentes. Guarda essa informação, porque ela é a base dos **Virtual Hosts**, assunto do quarto post da série.

A resposta segue o mesmo formato: uma linha de **status**, os **cabeçalhos** e, depois de uma linha em branco, o **corpo**, que é o conteúdo em si:

```http
HTTP/1.1 200 OK
Date: Sun, 22 Nov 2026 14:00:00 GMT
Server: Apache/2.4.58 (Ubuntu)
Content-Type: text/html; charset=UTF-8
Content-Length: 1234

<!DOCTYPE html>
<html lang="pt-BR">
...
```

Repara no cabeçalho `Server`: ele entrega qual servidor web está rodando, a versão e até o sistema operacional. Isso é útil para quem está estudando, mas também para quem está procurando uma versão vulnerável para atacar. No post de segurança a gente vai esconder essa informação.

> O HTTP/2 e o HTTP/3, usados pela maioria dos sites hoje, trocam essas mesmas informações em formato **binário** e de um jeito bem mais eficiente. Mas os conceitos (método, caminho, cabeçalhos, status e corpo) continuam exatamente os mesmos, então entender o HTTP/1.1 já resolve.

### Os códigos de status

O número na primeira linha da resposta é o **código de status**, e ele diz em poucos dígitos o que aconteceu com o pedido. O primeiro dígito indica a "família" da resposta:

| Família | Significado          | Exemplos mais comuns                                                    |
| ------- | -------------------- | ----------------------------------------------------------------------- |
| **2xx** | Deu certo            | `200 OK`                                                                |
| **3xx** | Vá para outro lugar  | `301 Moved Permanently`, `302 Found`, `304 Not Modified`                |
| **4xx** | Erro do cliente      | `403 Forbidden`, `404 Not Found`                                        |
| **5xx** | Erro do servidor     | `500 Internal Server Error`, `502 Bad Gateway`, `503 Service Unavailable` |

Vários desses vão aparecer ao longo da série. O `403` e o `500`, em especial, vão ter um post só sobre como descobrir a causa deles pelos logs.

## Vendo na prática

Assim como o `dig` no post de DNS, existe uma ferramenta perfeita para espiar essa conversa pelo terminal: o `curl`. Com a opção `-v` (*verbose*), ele mostra tudo que acontece por baixo dos panos:

```bash
curl -v https://www.exemplo.com.br
```

Teste com qualquer site que você conheça. A saída é longa, mas tem uma lógica simples, que dá para identificar pelo primeiro caractere de cada linha:

```text
* Connected to www.exemplo.com.br (203.0.113.10) port 443
* SSL connection using TLSv1.3 ...
> GET / HTTP/1.1
> Host: www.exemplo.com.br
> User-Agent: curl/8.5.0
> Accept: */*
>
< HTTP/1.1 200 OK
< Server: Apache/2.4.58 (Ubuntu)
< Content-Type: text/html; charset=UTF-8
<
<!DOCTYPE html>
...
```

- linhas com `*` mostram o que o próprio `curl` está fazendo, como a conexão TCP e a negociação TLS;
- linhas com `>` são a **requisição** que ele enviou;
- linhas com `<` são a **resposta** que chegou do servidor.

Ou seja, as etapas 2, 3 e 4 da imagem lá de cima, uma depois da outra!

```bash
# Mostrar só os cabeçalhos da resposta
curl -I https://www.exemplo.com.br

# Descobrir qual servidor web um site usa (quando ele não esconde)
curl -sI https://www.exemplo.com.br | grep -i '^server'
```

> Faça o teste do `Server` em alguns sites que você usa. Muitos vão mostrar `nginx`, `cloudflare` ou nada, e isso não quer dizer necessariamente que o servidor final não seja um Apache: é bem comum ter outro servidor ou uma CDN na frente.

## Um pouco de história

Para entender por que o Apache é do jeito que é, vale voltar para o começo dos anos 90.

O primeiro servidor web foi criado por **Tim Berners-Lee** no CERN, em 1990, junto com o próprio HTTP e o primeiro navegador. Pouco depois, em 1993, **Rob McCool** desenvolveu no NCSA (o centro de supercomputação da Universidade de Illinois, nos EUA) o **NCSA HTTPd**, que rapidamente virou o servidor web mais popular da época.

O problema veio em 1994, quando o McCool saiu do NCSA e o desenvolvimento praticamente parou. Só que muita gente já dependia dele, e os administradores de sites começaram a criar suas próprias correções e melhorias, os chamados **patches**, e a trocá-los entre si por e-mail.

Em 1995, um grupo desses administradores resolveu se organizar: juntaram os melhores patches em cima do código do NCSA HTTPd e lançaram uma nova versão. Tinha nascido o **Apache**, que chegou na versão 1.0 em dezembro daquele ano.

> Existe uma história famosa de que o nome viria de "**a patchy server**" (um servidor "remendado"), justamente por ter sido montado a partir de vários patches. É um trocadilho tão bom que até chegou a aparecer no FAQ oficial do projeto, mas os próprios fundadores dizem que o nome foi escolhido como uma homenagem ao povo **Apache**, nativo da América do Norte, e que o trocadilho veio depois.

O crescimento foi rápido: já em **1996** o Apache passou a ser o servidor web mais usado do mundo, posição que manteve por **mais de 20 anos**. Em 1999, o grupo que mantinha o projeto criou a **Apache Software Foundation** (ASF), uma organização sem fins lucrativos que hoje cuida de centenas de projetos open source, muitos deles sem nenhuma relação com servidores web, como o Kafka, o Cassandra, o Maven e o NetBeans.

Por isso, o nome oficial do software que a gente vai estudar é **Apache HTTP Server**, e o pacote dele costuma se chamar `httpd` ou `apache2`, dependendo da distro. A versão atual é a série **2.4**, lançada em 2012 e que continua recebendo atualizações até hoje.

## Apache, Nginx e Caddy

Hoje o Apache não está sozinho. Os dois nomes que mais aparecem quando o assunto é servidor web no Linux são o **Nginx** e o **Caddy**, e a maior diferença entre eles está em **como cada um lida com as conexões**.

### O modelo do Apache

O Apache nasceu numa época em que um site com algumas centenas de visitas simultâneas já era muita coisa. O modelo clássico dele é simples: **cada conexão é atendida por um processo ou thread** dedicado.

Na verdade, o Apache tem um sistema plugável para isso, chamado **MPM** (*Multi-Processing Module*), com três opções principais:

- **prefork:** um **processo** por conexão. É o mais antigo e o mais isolado: se um processo der problema, não derruba os outros.
- **worker:** vários processos, cada um com várias **threads**, e cada thread atende uma conexão. Gasta bem menos memória que o prefork.
- **event:** parecido com o `worker`, mas mais esperto com conexões que ficam abertas sem fazer nada. É o padrão no Ubuntu hoje.

Esse modelo é simples e previsível, mas tem um custo: uma conexão que está só esperando continua ocupando um processo ou thread, e cada um deles consome memória.

### O Nginx e o problema das 10 mil conexões

No fim dos anos 90, começou a se falar muito no **problema C10K**: como fazer um único servidor atender **10 mil conexões simultâneas**? Com um processo ou thread por conexão, a memória acaba muito antes disso.

Foi pensando nesse problema que o russo **Igor Sysoev** lançou o **Nginx** em 2004. Em vez de um processo por conexão, o Nginx usa poucos processos (normalmente um por núcleo da CPU), e cada um deles roda um **loop de eventos**: fica de olho em milhares de conexões ao mesmo tempo e atende apenas as que têm alguma coisa pronta para ser feita, pulando as que estão esperando.

![Modelo de conexões do Apache comparado ao do Nginx](https://apiblog.vinicgobbi.dev.br/storage/media/2026/11/SEmrJe2s0tKKUfoYkc9y3Q6gLSq4ptxjgJzUQn44.svg)
_Apache com prefork/worker de um lado, Nginx com seu loop de eventos do outro_

Uma analogia que eu gosto é a de um restaurante. O modelo clássico do Apache é ter **um garçom exclusivo para cada mesa**: o atendimento é ótimo, mas o garçom fica parado enquanto o cliente lê o cardápio, e o restaurante só comporta tantas mesas quanto tiver garçons. Já o Nginx tem **poucos garçons circulando pelo salão todo**, atendendo quem levanta a mão.

Essa arquitetura deu ao Nginx uma fama enorme de leve e rápido, principalmente para servir arquivos estáticos e para ficar **na frente** de outras aplicações, como proxy reverso. Por volta de 2020, ele passou o Apache na maioria das pesquisas de uso.

> O MPM `event` do Apache existe justamente para diminuir essa diferença, então a briga hoje é bem mais equilibrada do que era em 2004. No último post da série a gente vai comparar os MPMs na prática.

### O Caddy e o HTTPS automático

O **Caddy** é o caçula, lançado em 2015 e escrito em **Go**. O grande diferencial dele é que o **HTTPS vem ligado por padrão**: você coloca o domínio no arquivo de configuração, e ele mesmo emite e renova o certificado com o Let's Encrypt, sem você precisar fazer nada. A configuração também é bem mais enxuta que a dos outros dois.

### Lado a lado

|                     | **Apache**                                   | **Nginx**                                 | **Caddy**                                 |
| ------------------- | -------------------------------------------- | ----------------------------------------- | ----------------------------------------- |
| **Lançamento**      | 1995                                         | 2004                                      | 2015                                      |
| **Linguagem**       | C                                            | C                                         | Go                                        |
| **Conexões**        | Processos/threads (MPMs prefork, worker, event) | Loop de eventos                         | Goroutines                                |
| **Configuração**    | Arquivos centrais + `.htaccess` por pasta    | Só arquivos centrais                      | `Caddyfile`, bem simples                  |
| **HTTPS**           | Manual (Certbot ou `mod_md`)                 | Manual (Certbot)                          | Automático por padrão                     |
| **Ponto forte**     | Flexibilidade, módulos e compatibilidade     | Desempenho com muitas conexões e proxy    | Simplicidade                              |

### Qual escolher?

Não existe um vencedor absoluto, e sinceramente essa é uma das discussões mais inúteis da internet. Na prática:

- O **Apache** brilha quando você precisa de **flexibilidade**: módulos para quase tudo, configuração por diretório com o `.htaccess` (que é o que faz ele ser o queridinho das hospedagens compartilhadas) e uma integração muito madura com PHP. Também tem uma montanha de documentação e respostas prontas por aí, afinal são 30 anos de estrada.
- O **Nginx** é a escolha comum quando o foco é **alto volume de conexões**, arquivos estáticos e **proxy reverso** na frente de aplicações.
- O **Caddy** é ótimo para quem quer **subir algo rápido**, com HTTPS, sem gastar tempo com configuração, o que faz dele uma escolha muito boa em homelabs.

E nada impede de usar mais de um: uma arquitetura bem comum é ter um **Nginx na frente**, recebendo as conexões e servindo arquivos estáticos, e um **Apache atrás**, cuidando da aplicação PHP.

Eu escolhi o Apache para a série justamente porque ele **obriga** a entender os conceitos. Os MPMs, os módulos, os contextos de configuração... Tudo isso existe de alguma forma nos outros servidores também, mas no Apache fica muito mais explícito. Quem entende bem o Apache não tem dificuldade nenhuma para aprender o Nginx ou o Caddy depois.

## Considerações Finais

Recapitulando: um servidor web é um programa que fica ouvindo uma porta, recebe **requisições** HTTP e devolve **respostas**. Antes disso, o navegador já resolveu o **DNS**, abriu uma conexão **TCP** e, no caso do HTTPS, negociou o **TLS**. O Apache entra justamente nessa última etapa, decidindo o que responder para cada pedido.

Vimos também que o Apache nasceu de uma coleção de patches em 1995, dominou a web por mais de duas décadas e hoje divide espaço com o Nginx e o Caddy, cada um com a sua filosofia.

Chega de teoria por enquanto! No próximo post a gente coloca a mão na massa: instalação no Ubuntu Server, a estrutura de diretórios do Apache, os comandos para gerenciar o serviço e o nosso primeiro "Hello World". Se ainda não separou um servidor ou uma VM para acompanhar, agora é uma boa hora.

Até lá, experimenta rodar o `curl -v` em alguns sites que você usa e tenta identificar cada uma das etapas que vimos aqui!
