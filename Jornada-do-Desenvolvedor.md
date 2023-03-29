# Jornada do Desenvolvedor

## Linux

### Saber instalar pacotes

Exemplo: Instalar o pacote "wget"

`sudo apt-get update`
`sudo apt-get install wget`

### Conhecer para que serve cada pasta no Linux

Exemplo: /etc: Armazena arquivos de configuração do sistema.

### Saber usar os comandos sudo, chown e chmod

Exemplo: Mudar a propriedade e permissão de um arquivo

`sudo chown usuario:grupo arquivo.txt`
`sudo chmod 755 arquivo.txt`

### Conectar em uma máquina remota via SSH

Exemplo: Conectar-se a um servidor remoto

`ssh usuario@servidor`

### Remover, criar e listar diretórios

Exemplo: Criar um diretório chamado "exemplo"

`mkdir exemplo`

### Edição básica de arquivos com nano

Exemplo: Editar o arquivo "arquivo.txt"

`nano arquivo.txt`

## Docker

### Como instalar Docker

Exemplo: [Instalar Docker no Ubuntu](https://docs.docker.com/engine/install/ubuntu/)

### Listar imagens

`docker images`

### Listar containers

`docker ps -a`

### Criar uma imagem através de Dockerfile (hello-world)

`FROM alpine:latest`
`CMD ["echo", "Hello, World!"]`

### Construir a imagem

`docker build -t hello-world .`

### Rodar um container

`docker run --name meu-container hello-world`

### Inspecionar, parar e iniciar o container

`docker inspect meu-container`
`docker stop meu-container`
`docker start meu-container`

### Remover containers e imagens

`docker rm meu-container`
`docker rmi hello-world`

### Objetivo final

Criar uma imagem nova que servirá para os testes posteriores com banco de dados, git, etc.
	
## Postgres

	- Usar o docker para instalar o postgres
	- saber os diretórios que o postgres é instalado
	- conectar ao postgres via psql
	- trocar senha do usuário postgres
 	- criar usuário novo
	- criar banco de dados para o usuário
	- criar tabelas  e entender primary key, foreign key, index;
	- Fazer inserção, atualização e exclusão de registros nesta tabela.
	- listar tabelas, usuários via psql
	
Git e Github:
	
	- Saber clonar repositórios
	- O que é fork?
	- Comandos básicos, (init, add, commit, pull, checkout)
	- Remotes
 	- Criar branchs e Pull Request
	- Conhecer a ferramenta ungit.
	
Python:

	- para que serve o comando pip
	- criando virtualenv
	- criar e rodas scripts básicos.
	- desafio: criar um script que faz conexão com um servidor via ssh e instala o nginx no mesmo.
	- desafio: criar um script que insere dados no banco de dados instalado 
	  dentro do docker. (ex: cadastrar cliente)
	- desafio: criar um script que lê um arquivo csv e mostre quantidade colunas, 
	  linhas, e gera um outro csv apenas com as linhas de número par.
	
	
Odoo:
	- TODO

Ansible:
	- TODO