(v0.2 - Maio / 2015) 

## Guidelines to Questionnaire Creation and Activation

Para que um questionário criado no LimeSurvey possa ser usado no sistema NES, é preciso que esse questionário tenha determinadas propriedades definidas no momento da criação e da ativação do questionário. Essas propriedades são:
* Ter persistência de respostas baseada em códigos de acesso
* Ter um grupo de questões ocultas chamado `NESIdentification`
* Usar códigos de acesso para controlar as permissões de preenchimento

Para atribuir essas três propriedades a um questionário, siga as instruções apresentadas nas seções a seguir.

#### Persistência de respostas baseada em códigos de acesso

* Abra o questionário para edição no LimeSurvey
* Entrar no menu `Configurações Gerais` e depois na aba `Códigos de acesso (Tokens)` 
* Escolher `sim` para a opção `Habilitar a persistência das respostas baseadas em códigos de acesso?`
* Apertar o botão `Salvar` na parte inferior da página

#### Grupo de questões ocultas chamado `NESIdentification`
Esse grupo deve conter três questões, com os mesmos códigos e tipos definidos a seguir: 
* Número identificador do participante do estudo → código do campo: `subjectid`
* Número identificador do avaliador → código do campo: `responsibleid`
* Data do preenchimento → código do campo: `acquisitiondate`

É possível incluir facilmente esse grupo de questões em um questionário por meio da funcionalidade de *importação de grupo* disponível no LimeSurvey. Para importar o grupo `NESIdentification` para um questionário, siga os seguintes passos:
* Faça o download do arquivo `NESIdentification.lsg` disponível em [https://github.com/neuromat/nes/](https://github.com/neuromat/nes/)
* Abra o questionário para edição no LimeSurvey
* Entrar no menu `Adicionar novo grupo ao questionário` e depois na aba `Importar grupo de questões` 
* No campo `Arquivo de grupo de questões (*.lsg/*.csv):`, selecionar o arquivo `NESIdentification.lsg` baixado na máquina
* Clicar no botão `Importar grupo de questões` na parte inferior da página

#### Códigos de acesso para controlar as permissões de preenchimento

Para um questionário que joi ativado:
* Abra o questionário para edição no LimeSurvey
* Entrar no menu “Gerenciamento de códigos de acesso” e depois clicar no botão “Inicializar códigos de acesso”

Para um questionário que ainda não foi ativado, o uso de códigos de acesso para controlar as permissões de preenchimento pode ser habilitado no momento da ativação do questionário:
* Depois que o questionário estiver pronto para uso, entrar no menu `Ativar questionário` e depois clicar no botão `Salvar / Ativar pesquisa`
* Na tela seguinte, clicar no botão `Mudar para modo de acesso restrito`
* Na tela seguinte, clicar no botão `Inicializar códigos de acesso`
* Na tela seguinte, clicar no botão `Continuar`

***
## Naming Conventions for Question Codes

Para facilitar o entendimento e a manipulação dos dados coletados por meio dos questionários, aconselha-se usar um prefixo no código (identificador) de cada questão. O intuito desse prefixo é caracterizar o tipo do dado da(s) resposta(s) associada à questão. Por exemplo, para uma questão do tipo "Qual é a sua idade?", `intIdade` seria um bom código; o prefixo `int` pode designar que o valor para a idade é um número inteiro.
 
A lista a seguir contém uma sugestão de prefixos para os tipos de respostas mais frequentes:
* Questões para a digitação de números inteiros (tipo `Entrada numérica`) → prefixo `int`
* Questões para a digitação de números decimais (tipo `Entrada numérica`) → prefixo `dec`
* Questões para a digitação de texto (tipo `Texto livre`) → prefixo `tex`
* Questões para a digitação ou seleção de datas (tipo `Data/Hora`) → prefixo `dat`
* Questões com resposta do tipo `sim` ou `não` (tipo `Sim/Não`) → prefixo `sn`
* Questões para a seleção de uma única opção dentre várias (tipo `Lista`) → prefixo `opc`
* Questões para a seleção de uma ou mais opções dentre várias (tipo `Múltipla escolha`) → prefixo `lis`
* Questões calculados a partir das respostas dadas a outras perguntas (tipo `Fórmula`) → prefixo `for`
