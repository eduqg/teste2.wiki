
== Docker ==
[[Ficheiro:Docker (container engine) logo.png|centro|semmoldura|682x682px|Logo Docker]]
'''Docker''' é um projeto de código aberto que automatiza a implantação de aplicativos dentro de recipientes de software, fornecendo uma camada adicional de abstração e automação de virtualização de sistemas.

<span data-ve-clipboard-key="0.37798200245015323-1">“Docker é uma ferramenta que permite '''empacotar uma aplicação com todas as suas dependências''' em uma unidade padronizada para desenvolvimento de software.” [1]</span>

== '''Instalação''' ==

* [https://docs.docker.com/engine/installation/ Instale o Docker]

== '''Utilização''' ==

Faz uma listagem das imagens em seu computador
<source lang="sh">
$ docker images

</source>

Baixa uma imagem em sua máquina
<source lang="sh">
$ docker pull nome_imagem

</source>

Envia a imagem para repositório remoto do Docker Hub
<source lang="sh">
$ docker push nome_imagem

</source>

Cria um container utilizando uma imagem existente ou se ela não estiver adicionada a sua listagem de imagens, ele procurará no docker hub.
<source lang="sh">
$ docker run -it nome_imagem

</source>

Lista os containers em execução
<source lang="sh">
$ docker ps

</source>

Lista os containers em execução e os desligados
<source lang="sh">
$ docker ps -a 

</source>

Para o container ou inicia o containers
<source lang="sh">
$ docker stop/start nome_container

</source>

Exclui container ou imagem
<source lang="sh">
$ docker rm/rmi nome_container/nome_imagem


</source>
=== Vantagens ===
* '''Containers fácilmente portáveis:''' você pode criar uma imagem de toda a configuração e aplicativos instalados em seu container, transferir e instalar em outro host com Docker previamente instalado.
* '''Versionamento:''' Docker permite que você versione as alterações de um container de uma forma muito semelhante ao git. Permitindo portanto verificar as diferenças entre versões, commitar novas versões e voltar (rollback) versões.
* '''Reutilização de componentes:''' como citado anteriormente as imagens criadas podem ser reutilizadas, vamos supor que diversas de suas aplicações utilizem um stack com Apache e MySQL, desta maneira você instala e configura ambos e cria uma imagem base, contendo estes itens, que representará a sua instalação e configuração, desta maneira esta imagem poderá ser reutilizada em quantos forem os containers que a necessite
* '''Compartilhamento:''' o Docker Hub, citado no incício, já está povoado de milhares de containers com as mais diversas aplicações instaladas e configurações aplicadas, desta maneira você pode rápidamente criar sua aplicação com uma base desenvolvida por outra pessoa, ou ainda criar sua base e compartilhá-la.

=== Desvantagens ===
* Pelo fato de compartilhar o kernel, seus containers '''não terão completo isolamento.'''
* Não tem garantia de recursos a '''nível de hardware'''.
* Enquanto a instalação é fácil no Linux, outros sistemas precisam de Máquina Virtual.

== Quando utilizar ==

=== Vagrant ===
* Para executar em seu computador a aplicação com o '''mesmo ambiente do servidor''' em que a mesma encontra-se em '''produção'''
* Sempre que sua aplicação necessite de '''várias etapas de desenvolvimento''' (desenvolvimento, testes, qualidade, produção)
* Quando você ou sua equipe trabalham com '''poucas aplicações/projetos simultâneos'''

=== Docker ===
* Como '''sistema de controle de versão do SO''' de sua aplicação
* Quando você deseja '''distribuir''' (ou colaborar) o '''SO de sua aplicação com uma equipe'''
* Para executar em seu computador a aplicação com o '''mesmo ambiente do servidor''' em que a mesma encontra-se em '''produção'''
* Sempre que sua aplicação necessite de '''várias etapas de desenvolvimento''' (desenvolvimento, testes, qualidade, produção)
