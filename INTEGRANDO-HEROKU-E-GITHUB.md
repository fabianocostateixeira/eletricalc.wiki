Heroku oferece um serviço de plataforma como serviço (PaaS) para, entre outras coisas, hospedagem de aplicações web. O serviço suporta diferentes linguagens, sendo amplamente utilizado por desenvolvedores de softwares.
Neste tutorial é apresentada uma forma simples de realizar a integração do Github ao Heroku de forma que um projeto existente em um repositório possa ser implantado de forma simples e eficiente.
## Passo 1
Antes de iniciar o processo de integração é necessário preparar o repositório do Github para que uma aplicação estática (HTML, CSS e JS) possa ser hospedada no Heroku.
Por padrão, o Heroku não suporta a implantação de projetos Web estáticos sem alguns ajustes. Dessa forma, realizaremos um procedimento de forma que o projeto implantado seja classificado como uma aplicação PHP. Para isso, na pasta raiz (a mesma onde fica o index.html) é preciso realizar a inserção dos arquivos da tabela abaixo com seus respectivos conteúdos.

| Nome do arquivo | Conteúdo do arquivo |
| ------------- | ------------- |
| composer.json  | `{}`|
| index.php | `<?php include_once("index.html"); ?>` |

## Passo 2
A primeira coisa a ser feita no Heroku é a criação de uma aplicação. Para isso, selecione “new” e “Create new app”

![Imagem demonstrando que o usuário deve clicar em "Create new app"](https://github.com/fabianocostateixeira/eletricalc/blob/main/images/imagem1.png  )
 
Após isso, escolha o nome da aplicação e a região de hospedagem.

![Imagem demonstrando que o usuário deve informar o nome da aplicação e a região de hospedagem](https://github.com/fabianocostateixeira/eletricalc/blob/main/images/imagem2.png  )
 
## Passo 3
Configure o acesso ao GitHub. Para isso, dentro da aba “deploy”, clique em “Github”. 

![Imagem demonstrando que o usuário deve clicar "deploy", depois em "Github"](https://github.com/fabianocostateixeira/eletricalc/blob/main/images/imagem3.png  )

Será apresentada a opção para realizar a conexão com o Github. Clique em “Connect to Github”

![Imagem demonstrando que o usuário deve clicar em "Connect to Github""](https://github.com/fabianocostateixeira/eletricalc/blob/main/images/imagem4.png  )

Nesse momento será aberta uma janela para a realização da autenticação e autorização de acesso. Assume-se que o usuário já está autenticado ao Github (o usuário já fez login  no www.github.com em outra aba). Sendo assim, basta clicar em “Authorize Heroku”.

![Imagem demonstrando que o usuário deve clicar em "Authorize Heroku"](https://github.com/fabianocostateixeira/eletricalc/blob/main/images/imagem5.png  )


## Passo 4
Faça a busca do repositório ao qual deseja se conectar. Para isso, (1) informe o nome do repositório, (2) realize a busca e (3) solicite a conexão.
 
![Imagem demonstrando que o usuário deve informar o nome do repositório, realizar a busca e solicitar conexão](https://github.com/fabianocostateixeira/eletricalc/blob/main/images/imagem6.png  )


## Passo 5
Nesse momento o ambiente já está pronto para realizar o deploy da aplicação. Para isso, escolha a “branch” a ser implantada e clique em “Deploy Branch”

![Imagem demonstrando que o usuário deve escolher a "branch" e depois clicar em "Deploy Branch"](https://github.com/fabianocostateixeira/eletricalc/blob/main/images/imagem7.png  )


## Passo 6
Agora a aplicação já está hospedada e você pode acessá-la clicando em “view”
 
![Imagem demonstrando que o usuário deve clicar em "View" para abrir a aplicação em uma nova aba do navegador](https://github.com/fabianocostateixeira/eletricalc/blob/main/images/imagem8.png  )

![Imagem demonstrando a aplicação](https://github.com/fabianocostateixeira/eletricalc/blob/main/images/imagem9.png  )
