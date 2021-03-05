# INTEGRANDO HEROKU E GITHUB
Heroku oferece um serviço de plataforma como serviço (PaaS) para, entre outras coisas, hospedagem de aplicações web. O serviço suporta diferentes linguagens e é amplamente utilizado por desenvolvedor.
Neste tutorial é apresentada uma forma simples de realizar a integração do Github ao Heroku de forma que um projeto existente em um repositório possa ser implantado de forma simples e eficiente.
## Passo 1
Antes de iniciarmos o processo de integração vamos preparar nosso repositório para que uma aplicação estática (HTML, CSS e JS) possa ser hospedada no Heroku.
Por padrão, o Heroku não suporta a implantação de projetos Web estáticos sem alguns procedimentos. Dessa forma, realizaremos um procedimento de forma que o projeto implantado seja classificado como uma aplicação PHP. Para isso, na pasta raiz (a mesma onde fica o index.html) faremos a inserção dos arquivos da tabela abaixo com seus respectivos conteúdos.

| Nome do arquivo | Conteúdo do arquivo |
| ------------- | ------------- |
| composer.json  | `{}`|
| index.php | `<?php include_once("index.html"); ?>` |

## Passo 2
A primeira coisa a ser feita no Heroku é a criação de uma aplicação. Para isso, selecione “new” e “Create new app”
 
Após isso, escolha o nome da aplicação e a região de hospedagem.
 
## Passo 3
Configure o acesso ao GitHub. Para isso, dentro da aba “deploy”, clique em “Github”. 
 
Será apresentada a opção para realizar a conexão com o Github. Clique em “Connect to Github”
 
Nesse momento será aberta uma janela para a realização da autenticação e autorização de acesso. Assume-se que o usuário já está autenticado ao Github (o usuário já fez login  no www.github.com em outra aba). Sendo assim, basta clicar em “Authorize Heroku”.
 

## Passo 4
Faça a busca do repositório ao qual deseja se conectar. Para isso, (1) informe o nome do repositório, (2) realize a busca e (3) solicite a conexão.
 

## Passo 5
Nesse momento o ambiente já está pronto para realizar o deploy da aplicação. Para isso, escolha a “branch” a ser implantada e clique em “Deploy Branch”
 
## Passo 6
Agora a aplicação já está hospedada e você pode acessá-la clicando em “view”
 
 
