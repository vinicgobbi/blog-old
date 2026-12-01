---
title: "Apache #4: Virtual Hosts, vários sites no mesmo servidor"
date: 2026-12-04 18:00
categoria: Série Apache
tags: [linux, apache, servidores, dns]
capa: assets/img/posts/2026-12-04-apache-04-virtual-hosts/capa.svg
resumo: "No quarto post da série sobre Apache, a gente coloca dois sites no mesmo servidor com os Virtual Hosts: como o cabeçalho Host decide quem responde, como criar e habilitar um VirtualHost com ServerName, ServerAlias e DocumentRoot, como testar sem ter um domínio e o que acontece quando nenhum site combina com o pedido."
---

> Este post faz parte da [Série sobre Apache](/categorias/serie-apache)

## Introdução

Sejam bem-vindos a mais um post da série sobre Apache! Até aqui, o nosso servidor tem um único site: o Hello World que criamos no [segundo post](/posts/apache-2-instalacao-e-primeiro-contato), em `/var/www/html`. Mas, na vida real, é muito comum um mesmo servidor hospedar **vários sites**: o blog, o portfólio, uma wiki, a API de um projeto...

Hoje vamos ver como o Apache faz isso com os **Virtual Hosts**. A gente vai criar dois sites no mesmo servidor, testar os dois **sem precisar comprar domínio nenhum** e entender o que acontece quando chega um pedido que não combina com nenhum deles.

Se você acompanhou o [post anterior](/posts/apache-3-entendendo-a-configuracao), já conhece todas as peças que vamos usar: diretivas, contextos e o esquema de `sites-available` e `sites-enabled`. Agora é só juntar.

## Por que Virtual Hosts

Um servidor normalmente tem **um único IP**. Se cada site precisasse de um IP próprio, hospedar dez sites exigiria dez IPs, e IPv4 é um recurso caro e cada vez mais escasso. Então como o Apache sabe se você quer o blog ou a wiki, se os dois chegam no mesmo endereço e na mesma porta?

A resposta está num detalhe que apareceu lá no [primeiro post](/posts/apache-1-o-que-e-um-servidor-web-e-onde-o-apache-entra): o cabeçalho **`Host`**. Toda requisição HTTP diz, nesse cabeçalho, **qual nome** o navegador usou para chegar até ali:

```http
GET / HTTP/1.1
Host: blog.homelab.test
```

O Apache lê esse cabeçalho, compara com os nomes que conhece e entrega o site certo. Cada site configurado dessa forma é um **Virtual Host**, ou "servidor virtual": para quem acessa, parece que cada site tem um servidor só para ele.

![Vários sites no mesmo IP, separados pelo cabeçalho Host](vhosts.svg)
_O mesmo IP e a mesma porta, mas cada nome no cabeçalho Host leva a uma pasta diferente_

> Esse modelo se chama **Virtual Host por nome** (*name-based*), e é o que praticamente todo mundo usa hoje. Também existe o Virtual Host **por IP**, em que cada site responde em um IP diferente do servidor, mas ele só faz sentido em casos bem específicos.

## Criando o primeiro VirtualHost

Vamos criar dois sites: um **blog** em `blog.homelab.test` e uma **wiki** em `wiki.homelab.test`. Uso o final `.test` de propósito: ele é **reservado para testes** e nunca vai existir como domínio de verdade na internet, então não tem risco de conflitar com o site de ninguém.

### Os arquivos do site

O padrão mais comum é ter uma pasta por site dentro de `/var/www`, com o nome do domínio. Dentro dela, uma subpasta `public` com o que vai ser servido. Assim, sobra espaço para guardar coisas do site que **não** devem ficar acessíveis, como scripts e backups.

```bash
sudo mkdir -p /var/www/blog.homelab.test/public
sudo chown -R $USER:$USER /var/www/blog.homelab.test
```

O `chown` deixa o seu usuário como dono da pasta, para você poder editar os arquivos sem `sudo`. O Apache, que roda como `www-data`, só precisa **ler** esses arquivos, e as permissões padrão já permitem isso.

Agora a página inicial:

```bash
cat > /var/www/blog.homelab.test/public/index.html <<'EOF'
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Blog</title>
</head>
<body>
  <h1>Este é o blog!</h1>
</body>
</html>
EOF
```

### O arquivo de configuração

Cada site ganha o seu próprio arquivo em `sites-available`. Usar o domínio como nome do arquivo facilita muito a vida quando a lista crescer:

```bash
sudo nano /etc/apache2/sites-available/blog.homelab.test.conf
```

```apache
<VirtualHost *:80>
	ServerName blog.homelab.test
	ServerAlias www.blog.homelab.test
	DocumentRoot /var/www/blog.homelab.test/public

	<Directory /var/www/blog.homelab.test/public>
		Options -Indexes
		AllowOverride None
		Require all granted
	</Directory>

	ErrorLog ${APACHE_LOG_DIR}/blog.homelab.test-error.log
	CustomLog ${APACHE_LOG_DIR}/blog.homelab.test-access.log combined
</VirtualHost>
```

Linha por linha:

- **`<VirtualHost *:80>`:** abre o contexto do site, que vale para conexões em **qualquer IP** do servidor (`*`) na porta **80**.
- **`ServerName`:** o nome principal do site. É ele que o Apache compara com o cabeçalho `Host`.
- **`ServerAlias`:** outros nomes que também levam a esse site. Pode ter vários separados por espaço, e aceita curinga, como `*.blog.homelab.test`.
- **`DocumentRoot`:** a pasta com os arquivos, como no site padrão.
- **`<Directory>`:** as regras da pasta, como vimos no post anterior. O `Require all granted` já viria do `<Directory /var/www/>` do `apache2.conf`, mas deixar explícito torna o arquivo independente. E o `Options -Indexes` já evita a listagem de arquivos desde o início.
- **`ErrorLog` e `CustomLog`:** logs **separados** para o site. Quando der problema no blog, você não precisa garimpar o erro no meio dos logs da wiki.

### Habilitando

Com o arquivo pronto, o caminho já é conhecido:

```bash
sudo a2ensite blog.homelab.test
sudo apache2ctl configtest
sudo systemctl reload apache2
```

### O segundo site

Para a wiki, o processo é o mesmo. Para não digitar tudo de novo, dá para copiar a configuração do blog e trocar o nome com o `sed`:

```bash
sudo mkdir -p /var/www/wiki.homelab.test/public
sudo chown -R $USER:$USER /var/www/wiki.homelab.test
echo '<h1>Esta é a wiki!</h1>' > /var/www/wiki.homelab.test/public/index.html

sed 's/blog\.homelab\.test/wiki.homelab.test/g' \
  /etc/apache2/sites-available/blog.homelab.test.conf \
  | sudo tee /etc/apache2/sites-available/wiki.homelab.test.conf

sudo a2ensite wiki.homelab.test
sudo apache2ctl configtest
sudo systemctl reload apache2
```

### Conferindo o que o Apache entendeu

O `apache2ctl` tem uma opção que mostra todos os Virtual Hosts carregados, e ela é a primeira coisa a rodar quando um site não está respondendo como deveria:

```bash
sudo apache2ctl -S
```

```text
VirtualHost configuration:
*:80                   is a NameVirtualHost
         default server localhost (/etc/apache2/sites-enabled/000-default.conf:1)
         port 80 namevhost localhost (/etc/apache2/sites-enabled/000-default.conf:1)
         port 80 namevhost blog.homelab.test (/etc/apache2/sites-enabled/blog.homelab.test.conf:1)
                 alias www.blog.homelab.test
         port 80 namevhost wiki.homelab.test (/etc/apache2/sites-enabled/wiki.homelab.test.conf:1)
                 alias www.wiki.homelab.test
...
```

Estão lá os três sites na porta 80: o padrão (que herdou o `ServerName localhost` que configuramos no post anterior), o blog e a wiki, cada um com o arquivo e a linha onde foi definido. Guarda essa linha do **`default server`**, porque ela é o assunto da última seção.

## Testando sem domínio

Os sites estão configurados, mas se você digitar `blog.homelab.test` no navegador, nada vai acontecer: esse domínio não existe em nenhum servidor DNS. Para testar, precisamos fazer o pedido chegar no IP do servidor **com o cabeçalho `Host` certo**. Existem algumas formas.

### Com o curl

A mais rápida é com o `curl`, que deixa você escolher o cabeçalho `Host` na mão:

```bash
curl -H "Host: blog.homelab.test" http://192.168.15.150
curl -H "Host: wiki.homelab.test" http://192.168.15.150
```

O mesmo IP, duas respostas diferentes! Também dá para usar o `--resolve`, que diz para o `curl` qual IP usar para um nome sem passar pelo DNS. Ele é mais fiel ao que o navegador faz, e vai ser bem útil quando chegarmos no HTTPS:

```bash
curl --resolve blog.homelab.test:80:192.168.15.150 http://blog.homelab.test
```

### Com o arquivo hosts

Para testar no navegador, a solução é o **arquivo hosts**, que vimos no [bônus do post sobre DNS](/posts/o-que-e-e-como-funciona-o-dns#secao-bonus-o-arquivo-hosts). Ele é consultado antes de qualquer servidor DNS, então basta adicionar os nomes apontando para o IP do servidor.

O detalhe importante: o arquivo a ser editado é o da **máquina onde está o navegador**, e não o do servidor. No Linux e no macOS, é o `/etc/hosts`:

```bash
sudo nano /etc/hosts
```

```text
192.168.15.150  blog.homelab.test www.blog.homelab.test
192.168.15.150  wiki.homelab.test www.wiki.homelab.test
```

No Windows, o arquivo é o `C:\Windows\System32\drivers\etc\hosts`, e precisa ser aberto no Bloco de Notas **como administrador**. O formato é o mesmo.

Agora é só abrir `http://blog.homelab.test` e `http://wiki.homelab.test` no navegador, e cada um mostra o seu site.

> Digite o `http://` no começo do endereço. Vários navegadores hoje tentam o HTTPS primeiro e, como ainda não temos certificado, podem mostrar um erro em vez do site. E evite usar o final `.local` nos seus testes: ele é reservado para o mDNS (o Avahi, no Linux), e o sistema pode tentar resolver esses nomes de outro jeito antes de olhar o arquivo hosts.

Quando os sites forem para um domínio de verdade, o arquivo hosts sai de cena e entra um registro `A` no DNS apontando para o IP do servidor. A configuração do Apache continua **exatamente a mesma**.

## VirtualHost padrão

E se chegar um pedido com um `Host` que não bate com **nenhum** `ServerName` ou `ServerAlias`? Isso acontece mais do que parece: alguém acessando direto pelo IP, um domínio antigo que ainda aponta para o servidor ou os robôs que varrem a internet atrás de servidores mal configurados.

Nesse caso, o Apache **não dá erro**: ele entrega o **primeiro Virtual Host** carregado para aquele IP e porta. É o `default server` que apareceu no `apache2ctl -S`, e no nosso caso é o `000-default.conf`, justamente por causa dos zeros no nome, que fazem ele ser lido primeiro na ordem alfabética.

![Como o Apache escolhe o Virtual Host](vhost-padrao.svg)
_Se nenhum nome combinar, quem responde é o primeiro Virtual Host da lista_

Dá para ver isso acontecendo:

```bash
curl -H "Host: qualquer-coisa.test" http://192.168.15.150
curl http://192.168.15.150
```

Os dois mostram o Hello World do `/var/www/html`, que é o `DocumentRoot` do site padrão.

### Cuidado ao desabilitar o 000-default

Uma tentação comum é rodar `sudo a2dissite 000-default` para "limpar" o servidor. O problema é que alguém **sempre** vai ser o padrão. Sem o `000-default`, o primeiro da lista passa a ser o `blog.homelab.test`, e qualquer pedido desconhecido, inclusive pelo IP, cai no blog. Parece inofensivo, mas imagine que, em vez de um blog, fosse um painel administrativo.

O mais seguro é manter um site padrão que **não entrega nada de útil**. Uma forma simples é editar o `000-default.conf` para negar todos os pedidos, usando o `<Location>` do post anterior:

```apache
<VirtualHost *:80>
	DocumentRoot /var/www/html

	<Location />
		Require all denied
	</Location>

	ErrorLog ${APACHE_LOG_DIR}/error.log
	CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

Depois do `configtest` e do `reload`, qualquer pedido que não seja para um dos nossos sites recebe um `403 Forbidden`, enquanto o blog e a wiki continuam funcionando normalmente. E, como os sites têm logs próprios, o `access.log` principal vira um registro só dos acessos "perdidos", o que é bem interessante de olhar de vez em quando.

> Se o servidor tiver mais de um IP, o Apache primeiro escolhe os Virtual Hosts do **IP e da porta** em que a conexão chegou (um `<VirtualHost 192.168.15.150:80>` ganha de um `<VirtualHost *:80>`) e só depois compara os nomes. Usando sempre `*:80`, como fizemos aqui, você não precisa se preocupar com isso.

## Considerações Finais

Recapitulando: os **Virtual Hosts** permitem hospedar vários sites no mesmo IP, e quem decide qual site responde é o cabeçalho **`Host`** da requisição, comparado com o `ServerName` e o `ServerAlias` de cada `<VirtualHost>`. Cada site tem a sua pasta, o seu arquivo em `sites-available` e os seus próprios logs. Para testar sem domínio, o `curl -H`, o `curl --resolve` e o arquivo hosts resolvem. E quando nenhum nome combina, quem responde é o **primeiro** Virtual Host, por isso vale manter um padrão que não entregue nada.

O nosso servidor agora tem dois sites, mas eles ainda trafegam tudo em **texto puro**, pelo HTTP. No próximo post, vamos resolver isso: **HTTPS com Let's Encrypt**, com um certificado gratuito, redirecionamento automático do HTTP para o HTTPS e renovação sem precisar lembrar de nada. Para esse, vai ser preciso um domínio de verdade apontando para o servidor, então, se ainda não tem um, vale ir providenciando.

Até lá, experimenta criar um terceiro site e brincar com o `ServerAlias`, e use o `apache2ctl -S` para confirmar se o Apache entendeu o que você quis dizer!
