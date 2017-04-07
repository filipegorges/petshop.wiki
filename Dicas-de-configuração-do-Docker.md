# Docker + Hyper-V (Windows 10) 
 
## Step-by-step 
 
1. Ativar a feature Hyper-V na tela Windows Features (Requer Windows 10 PRO, ou Windows Server com Hyper-V) 
2. Reiniciar 
3. Segue o passo a passo da sessão Example, até o step TRÊS  (https://docs.docker.com/machine/drivers/hyper-v/) 
4. Abra o PowerShell como Administrador, e execute: docker-machine create –d hyperv --hyperv-virtual-switch "Primary Virtual Switch" default 
5. Crie ou mova a pasta do projeto para a pasta C:/Users 
6. Botão direito na pasta, Properties -> Security 
7. Clica em Edit, seleciona Users, marca Full control, clica em Apply 
8. Adiciona teu Dockerfile na pasta do teu projeto  
9. Abre o PowerShell em modo Administrador, e navegue até a pasta do seu projeto 
10. Execute docker build -t nome_da_imagem . 
11. Na sua barra de tarefas (na seta ao lado da sua conexão de rede, no windows), clique com o botão direito na baleia do Docker -> Settings... 
12. Vá em Shared Drives, marque a caixinha ao lado do Drive C, clique em Apply 
13. De volta ao PowerShell, execute: docker run -d -p porta_do_host:porta_do_container -v  ${PWD}:/pasta_do_workdir_do_container nome_da_imagen comando parametros_se_houver 
14. Abra o navegador, acesse localhost:porta_do_container para visualizar o serviço executado 
15: Para parar o serviço, execute docker ps, docker stop id_do_container 

*** 
## Comandos usuais 
 
Na docker engine: 
* docker ps lista quais containers estão ativos 
* docker images lista quais imagens estão presentes no sistema 
* docker stop pára um ou mais containers pelo id 
* docker build constrói a imagem no diretório passado como argumento 
  * -t define a tag (nome) da imagem 
* docker run: 
  * -d roda o container em modo daemon, se quiser rodar dentro do console, basta omitir o parâmetro.  
  * -p define a porta a ser mapeada entre host/container 
  * -v define o volume do host a ser mapeado para o container (pasta X do host para ser acessado na pasta Y do container)  
Exemplo de comando mapeando portas/volumes: 
  `docker run –p 3000:3000 –v ${PWD}/app ruby rails s –b:0.0.0.0 -p 3000 `
Na docker-machine: 
* docker-machine ip retorna o IP da docker-machine 
* docker-machine create 
  *  -d define o driver a ser utilizado pela docker-machine, no caso do Windows, hyperv  
  * --hyperv-virtual-switch define a interface a ser utilizada entre docker-machine/host, no caso do exemplo da documentação do docker: "Primary Virtual Switch" 
Exemplo de comando de criação de docker-machine: 
docker-machine create –d hyperv --hyperv-virtual-switch "Primary Virtual Switch" default 
 ***
## Exemplo de Dockerfile 

\# Official Ubuntu image with Ruby installed 

FROM ruby:2.3.0 
\# Set proxies 

ENV http_proxy http://minha-proxy.com:8088 

ENV https_proxy https://minha-proxy.com:8088 
 
\# Update package lists and install dependencies 

RUN apt-get update && apt-get install -y \ 

    build-essential \ 

    libpq-dev \ 

    nodejs \ 

  && rm -rf /var/lib/apt/lists/* 

  
\# Define where the application will live inside the image 

ENV APP_HOME /app 

\# Create the application folder 

RUN mkdir -p $APP_HOME 

\# Set the workind directory inside the image 

WORKDIR $APP_HOME 

\# Add Gemfile and install dependencies 

COPY Gemfile* $APP_HOME/ 

RUN bundle install 
 ***
## Exemplo de docker-compose.yml 
 
version: '3' 
services:  
db:     
  image: postgres 
web:     
  build: . 
    command: rails s -b 0.0.0.0 -p 3000     
  volumes:       
    - .:/app 
    ports: 
    - "3000:3000"     
  depends_on:       
    - db  

## Sintaxe do comando: 
* docker-compose build: constói imagens a partir de Dockerfiles presentes no path informado em build. 
* docker-compose up: orquestra serviços definidos no docker-compose.yml e suas dependências. 
* docker-compose run serviço: executa somente o serviço selecionado, com suas dependencias (não acessível no navegador) 

O campo command define qual comando será executado por default quando chamado o serviço, podendo passar argumentos para o serviço quando quiser executar um comando diferente a nível de container: 
`docker-compose run web rails console `
 ***
## Resources 
 
* Docker Compose: https://docs.docker.com/compose/ 
* Docker Documentation: https://docs.docker.com/ 
* Docker Forums (suporte): https://forums.docker.com/ 
* Docker images: https://hub.docker.com/ 
* Exemplo Docker Rails: https://docs.docker.com/compose/rails/ 
 