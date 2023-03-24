# Ferramentas necessárias

* Java JDK versão 17 +
* IDE IntelliJ Idea
* Docker
* Scene builder Gluon
* DBeaver

# 1. Configuração 

### 1.1 Configuração da IDE
Baixe e Instale o arquivo do [Google Style Guide](https://github.com/google/styleguide/blob/gh-pages/intellij-java-google-style.xml)

No menu do IntelliJ vá em: Files > Settings e navegue até na opção apresentada na imagem:

Importe o arquivo baixado

![Configuração](https://user-images.githubusercontent.com/5041033/227407186-b93acec1-a685-4588-8ef4-82df901696fe.png)

Após importar o estilo clique em OK.

### 1.2 Instalação do plugin Scene Builder na IDE
No menu do IntelliJ vá em: Files > Settings e navegue até a opção plugins:

No campo de busca, pesquise por "Gluon" e instale o plugin.

![Captura de tela de 2023-03-23 23-23-22](https://user-images.githubusercontent.com/5041033/227408354-32811c53-21c2-41de-b635-f2d9edca1611.png)

### 1.3 Scene Builder
No site do Gluon, baixe e instale o aplicativo [Scene Builder](https://gluonhq.com/products/scene-builder/#download)

![Scene Builder](https://user-images.githubusercontent.com/5041033/227409553-96f32a85-f75c-4941-b398-8dd4ef490b63.png)


### 1.4 Docker
No site do Docker, baixe e instale o [Docker Desktop](https://www.docker.com/)

![docker](https://user-images.githubusercontent.com/5041033/227410208-a7b57c60-f4d1-4e5c-96e6-102c61f5f8ed.png)

# 2. Pós instalação

### 2.1 Configurando o Scene Builder no IntelliJ Idea

Com o projeto iniciado, navegue até o arquivo .fxml no diretório de resources:

![fxml](https://user-images.githubusercontent.com/5041033/227411165-80c1298b-85e8-4550-bcee-912eb07fac40.png)

Clique com botão direito no arquivo e vá até opção "Open in SceneBuilder", procure o executável do Scene Builder na pasta onde foi feita a instalação. Após encontrar, o Scene Builder deverá abrir com os componentes utilizados para criar a tela.

### 2.2 Configurando o Docker

Após instalar o Docker Desktop, abra-o para ativar a execução.

No [repositório do projeto](https://github.com/Api2SemestreFatec/apifatec0123/tree/fase1), faça o clone para o seu PC.

Dentro da pasta clonada, existe um arquivo docker-compose.yml que contém as configurações para a instalação do banco de dados PostgreSQL e configuração de uma base de dados por meio do arquivo .env.

![docker-compose](https://user-images.githubusercontent.com/5041033/227412458-af4e8c6c-1b75-4ba7-8619-e57f225ca17e.png)

![arquivo](https://user-images.githubusercontent.com/5041033/227412584-11e57ad1-8434-469c-8a10-0688610e1aba.png)

A configuração padrão de acesso é: host: localhost e a porta: 15432

O gerenciador de base de dados [DBeaver](https://dbeaver.io/download/) pode utilizado para testar e navegar pela base de dados.








