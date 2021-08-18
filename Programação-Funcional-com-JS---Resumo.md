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

Como um exemplo simples introdutório, apresenta-se o seguinte trecho de código imperativo (traduzido para o português), que define um nome e o cumprimenta:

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

Um dos principais princípios da programação funcional é o de que funções devem ser *puras*, aproximando-as do conceito matemático de função.
