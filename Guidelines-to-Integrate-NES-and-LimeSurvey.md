### Diretrizes para a padronização do uso de questionários do LimeSurvey 
(Dezembro / 2014) 

1. Guidelines related to questionnaires structure:

Propriedades (configurações gerais) que todo questionário deve ter:
* Entrar em: “Configurações Gerais” >> aba “Códigos de acesso (Tokens)” >> colocar “sim” para a opção “Habilitar a persistência das respostas baseadas em códigos de acesso?”

“Cabeçalho” de perguntas que todo questionário deve ter:
* Número identificador do participante do estudo → código do campo: “subjectid”
* Número identificador do avaliador → código do campo: “responsibleid”
* Data do preenchimento → código do campo: “acquisitiondate”

Sobre os códigos usados nas perguntas, convencionaremos o uso de prefixos no nome do código que caracterizem o tipo de dado da resposta:
* Campos para a digitação de números inteiros → prefixo “int”
* Campos para a digitação de números decimais → prefixo “dec”
* Campos para a digitação de texto → prefixo “tex”
* Campos para a digitação ou seleção de datas → prefixo “dat”
* Campos com resposta do tipo “sim” ou “não” → prefixo “sn”
* Campos para a seleção de uma única opção dentre várias → prefixo “opc”
* Campos para a seleção de uma ou mais opções dentre várias → prefixo “lis”
* Campos calculados a partir das respostas dadas a outras perguntas (ou seja, campos do tipo “fórmula” → prefixo “for”
* Para números identificadores → prefixo “id”. 

2. Guidelines related to questionnaires fill:

Deve-se usar “Códigos de acesso” (Tokens) para controlar as permissões de preenchimento. Para todo novo preenchimento de um questionário, é necessário ter um código de acesso. Para os questionários que serão utilizados pelo sistema, os códigos de acesso serão gerados automaticamente no momento do preenchimento. Para os outros questionários, os códigos de acesso devem ser gerados pelo administrador do questionário. O administrador deve distribuir os códigos para os pesquisadores responsáveis pelo preenchimento do questionário.
* Antes de gerar os códigos de acesso, é necessário criar uma tabela de tokens para o questionário. Para isso, o administrador deve acessar o menu “Gerenciamento de códigos de acesso” e depois clicar no botão “Inicializar códigos de acesso”. 
* Para gerar códigos de acesso, o administrador do questionário deve acessar o menu “Gerenciamento de códigos de acesso” e depois entrar na aba “Criar tokens fantasmas (dummy)” . 
* Para ver a lista de códigos já gerados, o administrador do questionário deve acessar o menu “Gerenciamento de códigos de acesso” e depois entrar na aba “Exibir participantes” . 

É possível gravar um preenchimento parcial de um questionário, que pode ser finalizado posteriormente. 
* Para gravar um questionário incompleto, basta clicar no botão “Retomar mais tarde” (que é exibido no canto inferior esquerdo do questionário).
* Para retomar o preenchimento de um questionário incompleto gravado previamente, basta acessar o link do questionário e fornecer o mesmo código de acesso usado para iniciar preenchimento. 

Sempre que um novo preenchimento for iniciado ou para continuar um preenchimento gravado incompleto, abrir o link do preenchimento de questionário em um janela de browser em modo “anônimo” (também chamado de “privativo”). Para abrir uma janela dessas no browser, faça:
* No Chrome: aperte  [CTRL + SHIFT + N]
* No Firefox: aperte [CTRL + SHIFT + P]
* No Internet Explorer: [CTRL + SHIFT + P] 

Instruções para criar campos calculados a partir da resposta de outros:
http://manual.limesurvey.org/Expression_Manager
