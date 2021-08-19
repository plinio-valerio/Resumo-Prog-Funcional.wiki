Neste trabalho disserta-se sobre a palestra *"Learning Functional Programming with JavaScript"*, realizada por Anjana Vakil na edição de 2016 da conferência JSConf. A palestra aborda o uso do paradigma funcional de programação na linguagem javascript, introduzindo o conceito para uma audiência com experiência em programação orientada a objetos e expondo as principais particularidades e vantagens do paradigma funcional em alguns casos de uso. A experiência (então) limitada da palestrante em programação funcional, restrita a aproximadamente 6 meses no momento da conferência, torna o evento significativamente mais acessível e o tema é exposto em um âmbito de aprendizado e introdução, facilitando a assimilação de conteúdo e das principais ideias importantes.

# 1. Participação dos Membros do Grupo

O trabalho foi feito colaborativamente durante chamada em tempo real, com ambos os autores participando ativamente da edição de todo o texto, sem divisão específica de tarefas.

# 2. A Palestra

## 2.1. O que é programação funcional?

A *programação funcional* é um paradigma de programação que se contrasta a, por exemplo, programação imperativa e programação orientada a objetos. No paradigma funcional, atribui-se importância central a *funções* no processo de escrita e organização de código, funções essas que se aproximam do significado matemático de tal nome.

Nesse sentido, o paradigma funcional corresponde a um *estilo de código* próprio, e uma *mentalidade* de como abordar o ato de programar e como resolver problemas e tarefas.

## 2.2. Por que JavaScript funcional?

O uso do paradigma funcional em JS é motivado pela complexidade introduzida pela programação orientada a objetos na linguagem -- com fatores de confusão incluindo o uso de protótipos e a palavra reservada `this`, infame por ser de uso difícil e gerar bugs ocultos --, mesmo para programadores que vêm de um cenário de programação orientada a objetos.

Nesse contexto, a escolha pelo paradigma funcional facilita a escrita de código mais seguro e fácil de debugar e manter. Além disso, a linguagem JavaScript possui uma comunidade bem estabelecida de programação funcional

## 2.3. Como programar funcionalmente

A principal ideia do paradigma é o uso extensivo de funções, que recebem um conjunto de parâmetros, executam computações sobre eles e retornam novos valores. O foco se encontra no fluxo de dados e informação, ao invés de em objetos concretos e suas propriedades (caso do paradigma orientado a objetos) ou da sequência específica e explícita de comandos que geram um resultado desejado (caso do paradigma imperativo).

Como um exemplo simples introdutório, apresenta-se o seguinte trecho de código imperativo (traduzido para o português, da palestra), que define um nome e faz um cumprimento:

`var nome = "Anjana";`\
`var cumprimento = "Olá, me chamo ";`\
`console.log(cumprimento + nome);`\
`=> "Olá, me chamo Anjana"`

Convertido para o paradigma funcional, o trecho pode ser escrito como:

`function cumprimentar(nome) {`\
`    return "Olá, me chamo " + nome;`\
`}`\
`cumprimentar("Anjana");`\
`=> "Olá, me chamo Anjana"`

### 2.3.1. Efeitos colaterais e funções puras

Um dos principais princípios da programação funcional é o de que funções devem ser *puras*, aproximando-as do conceito matemático de função. Funções puras calculam resultados baseadas *apenas* em seus parâmetros, sem utilizar outras fontes -- como, por exemplo, acesso a variáveis globais não passadas para a função como parâmetro --, e seu código não causa efeitos colaterais. Ou seja, funções puras retornam valores novos baseados nos parâmetros passados para a função, e o cálculo desses valores **não altera** nenhum dos parâmetros ou modifica o estado do programa em qualquer outra forma.

Assim, todo o estado de um dado programa que segue o paradigma funcional é exatamente o mesmo antes e depois da chamada de qualquer função pura. Não há modificação de *nenhuma* variável, e *todo* o efeito da função pode ser descrito apenas como o retorno de um valor novo, sem *qualquer* outra interação com o ambiente -- incluindo, por exemplo, a escrita de valores na tela ou a atualização de um banco de dados (tais interações que requerem alterações de estado e/ou interações com o mundo externo devem ser isoladas em partes específicas do código no paradigma funcional). Dessa forma, o fluxo de informação ocorre de forma previsível e a ocorrência de bugs ocultos é dificultada.

### 2.3.2. Funções de ordem superior

No paradigma funcional, funções são vistas como entidades próprias, e não apenas como blocos de código usadas para chegar a algum resultado. Isso leva ao conceito de *funções de ordem superior*, que são funções cujos objetos de trabalho são outras funções. Isto é, funções de ordem superior ou recebem outras funções como parâmetros, ou retornam uma nova função como resultado (ou ambos). Por exemplo (traduzido da palestra para o português):

`function cria_adjetificador(adjetivo) {`\
`    return function(string) {`\
`        return string + " " + adjetivo;`\
`    };`\
`}`\
` `\
`var torna_bacama = cria_adjetificador("bacana");`\
` torna_bacana("conferencia"); `\
`=> "conferencia bacana"`

Funções de ordem superior são muito usadas no paradigma funcional, sendo úteis para substituir conceitos e técnicas de outros paradigmas.

### 2.3.3. Iteração: `map`, `reduce` e `filter`

Ao invés de iterar sobre listas especificando o que fazer sobre seus elementos durante uma computação, o paradigma funcional utiliza uma abordagem mais *declarativa*. Loops explícitos são substituídos pelas funções de ordem superior `map`, `reduce` e `filter`, que permitem especificar, em alto nível (declarativamente), o que se deseja fazer com a lista -- ao passar a essas funções, como argumento, uma outra função a ser aplicada aos elementos da lista.

O comportamento das funções `map` e `reduce` são explicados pela seguinte figura, que faz uma analogia ao processamento de uma lista de ingredientes para se fazer um sanduíche:

![](https://st11.ning.com/topology/rest/1.0/file/get/365409?profile=original)

A função `map` aplica o mesmo procedimento (função) a todos os elementos da lista -- no caso, "fatiar" --, enquanto `reduce` combina os elementos da lista de alguma forma específica para gerar um único resultado -- no caso, é aplicada uma função de "empilhar" sobre a lista de ingredientes fatiados para resultar no sanduíche pronto. Já a função `filter`, não demonstrada na figura, poderia ser utilizada para, por exemplo, remover o ingrediente *pepino* da lista, antes de fazer o sanduíche.

### 2.3.4. Imutabilidade

O paradigma funcional prega a utilização de variáveis imutáveis (ou, pelo menos, a não modificação de variáveis), em acordo ao uso de funções puras. Valores não devem ser modificados *in place*, mas sim deve-se criar novas versões ou cópias. Por exemplo (novamente, traduzido da palestra para o português), o seguinte trecho de código não funcional

`var salas = ["H1", "H2", "H3"];`\
`salas[2] = "H4";`\
`salas;`\
`=> ["H1", "H2", "H4"]`

pode ser convertido para o paradigma funcional ao eliminar a substituição e criar uma nova versão do vetor (esse exemplo também inclui um caso concreto de aplicação da função `map`):

`var salas = ["H1", "H2", "H3"];`\
`var novas_salas = salas.map(function (sala) {`
`    if (sala == "H3") { return "H4"; }`\
`    else { return sala; }`\
`});`\
`novas_salas;`\
`=> ["H1", "H2", "H4"]`\
`salas;`\
`=> ["H1", "H2", "H3"]`

### 2.3.5. Estruturas de dados persistentes

Um problema que surge com o princípio da imutabilidade e o uso de funções puras é uma enorme perda de eficiência ao trabalhar com estruturas de dados grandes. Um vetor de 100 mil elementos, por exemplo, precisaria ser inteiramente copiado para alterar um único valor, e alterações subsequentes se somam rapidamente ao custo computacional (tanto quanto ao tempo quanto à memória).

Para medicar isso, é importante o uso de estruturas de dados *persistentes*.