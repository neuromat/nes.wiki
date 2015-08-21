This page presents a suggestion on how to name codes that identify questions in LimeSurvey. 

To make it easy the understand and manipulate data collected using questionnaires, we recommend to use a prefix in the code (identifier) of each question. The intention of this prefix is to inform the type of the data associated with the question. For example, for a question like "How old are you?", 'intAge' would be a good code. The 'int' prefix indicates that the value for the age is an integer.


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

There is a [[Portuguese version | Convenção de nomes para códigos de questão]] of this page.