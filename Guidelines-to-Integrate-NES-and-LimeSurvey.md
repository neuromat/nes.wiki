(v0.2 - Maio / 2015) 

#### Guidelines related to questionnaires structure:

Para que um questionário criado no LimeSurvey possa ser usado no sistema NES, é preciso que esse questionário tenha duas propriedades descritas a seguir: 

1. Ter persistência de respostas baseada em códigos de acesso
Para atribuir essa propriedade a um questionário faça:
* Abra o questionário para edição
* Entrar no menu `Configurações Gerais` e depois na aba `Códigos de acesso (Tokens)` 
* Escolher `sim` para a opção `Habilitar a persistência das respostas baseadas em códigos de acesso?`
* Apertar o botão `Salvar` na parte inferior da página

2. Ter um grupo de questões ocultas chamado `NESIdentification`
Esse grupo deve conter três questões, com os mesmos códigos e tipos definidos a seguir: 
* Número identificador do participante do estudo → código do campo: `subjectid`
* Número identificador do avaliador → código do campo: `responsibleid`
* Data do preenchimento → código do campo: `acquisitiondate`

É possível incluir facilmente esse grupo de questões em um questionário por meio da funcionalidade de *importação de grupo* disponível no LimeSurvey. Para importar o grupo `NESIdentification` para um questionário, siga os seguintes passos:
* Faça o download do arquivo `NESIdentification.lsg` disponível em [ttps://github.com/neuromat/nes/](ttps://github.com/neuromat/nes/)
* Abra o questionário para edição
* Entrar no menu `Adicionar novo grupo ao questionário` e depois na aba `Importar grupo de questões` 
* No campo `Arquivo de grupo de questões (*.lsg/*.csv):`, selecionar o arquivo `NESIdentification.lsg` baixado baixado na máquina
* Clicar no botão `Importar grupo de questões` na parte inferior da página

#### Guidelines related to questionnaires fill:

Deve-se usar “Códigos de acesso” (Tokens) para controlar as permissões de preenchimento. Para todo novo preenchimento de um questionário, é necessário ter um código de acesso. Para os questionários que serão utilizados pelo sistema, os códigos de acesso serão gerados automaticamente no momento do preenchimento. Para os outros questionários, os códigos de acesso devem ser gerados pelo administrador do questionário. O administrador deve distribuir os códigos para os pesquisadores responsáveis pelo preenchimento do questionário.
* Antes de gerar os códigos de acesso, é necessário criar uma tabela de tokens para o questionário. Para isso, o administrador deve acessar o menu “Gerenciamento de códigos de acesso” e depois clicar no botão “Inicializar códigos de acesso”. 
* Para gerar códigos de acesso, o administrador do questionário deve acessar o menu “Gerenciamento de códigos de acesso” e depois entrar na aba “Criar tokens fantasmas (dummy)” . 

***
### Naming Conventions for Question Codes

Para facilitar o entendimento e a manipulação dos dados coletados por meio dos questionários, aconselha-se usar um prefixo no código (identificador) de cada questão que caracterize o tipo de dado da resposta que é dada à questão. Por exemplo, para uma questão do tipo "Qual é a sua idade?", *intIdade* seria um bom código; o prefixo *int* pode designar que o valor para a idade é um número inteiro.
 
A lista a seguir contém uma sugestão de prefixos para os tipos de respostas mais frequentes:
* Campos para a digitação de números inteiros → prefixo “int”
* Campos para a digitação de números decimais → prefixo “dec”
* Campos para a digitação de texto → prefixo “tex”
* Campos para a digitação ou seleção de datas → prefixo “dat”
* Campos com resposta do tipo “sim” ou “não” → prefixo “sn”
* Campos para a seleção de uma única opção dentre várias → prefixo “opc”
* Campos para a seleção de uma ou mais opções dentre várias → prefixo “lis”
* Campos calculados a partir das respostas dadas a outras perguntas (ou seja, campos do tipo “fórmula” → prefixo “for”
* Para números identificadores → prefixo “id”. 
