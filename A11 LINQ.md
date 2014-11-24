Nesta aula, vamos tratar da ferramenta LINQ, que permite a realização de consultas elaboradas a coleções de dados.

### O que é LINQ?

LINQ significa *consulta integrada à linguagem*. É uma sintaxe para a criação de perguntas, filtros e consultas em coleções ou bancos de dados de forma padronizada. Ok, mas qual é a utilidade disso exatamente?

Procurar elementos de uma coleção que satisfazem um conjunto de condições é um problema bastante comum em jogos. Por exemplo, posso querer encontrar na minha fase todos os inimigos com mais da metade da saúde e com um arco para mandá-los atacar meu herói. Em outro momento, quero mostrar na interface de inventário apenas os itens mágicos. Uma forma bastante comum de implementar essas funcionalidades seria percorrer toda a minha coleção buscando por cada um dos elementos que satisfazem essas condições, retornando então uma lista de resultados. 

Como usamos esse recurso várias vezes no jogo, separamos essas buscas em funções específicas, que são chamadas quando necessário. No entanto, logo acabamos tendo um grande conjunto de funções bastante parecidas: `BuscarItemMagico()`, `BuscarArcoEFlecha()`, `BuscarPedrasPreciosas()` e por aí vai. Seria bastante prático ter uma forma resumida e fácil de usar para abreviar essas buscas, não? Esse é o objetivo do LINQ.

Existem duas formas de criar consultas Linq. A primeira é chamada de sintaxe de consulta e a outra sintaxe de método.

#### Sintaxe de consulta

Essa forma segue um estilo parecido com o utilizado em linguagens de consulta a bancos de dados como SQL. A ideia é selecionar elementos a partir de (**from**) uma coleção onde (**where**) algumas condições forem satisfeitas, retornando (**select**) algumas informações como resultado. Outras operações possíveis são ordenação (**orderby**), média (**average**) e agrupamentos (**group**).

```c#
// SINTAXE DE CONSULTA
// guarda o resultado da consulta em um conjunto "baratos"
var baratos = from item in inventario // de cada item do inventario
    where item.preco <= 20            // quando seu preco for menor que 20
    select item.nome;                 // retorne apenas seu nome
```

#### Sintaxe de método

É, na verdade, uma série de atalhos, ou extensões, para a sintaxe de consulta. Algumas operações, no entanto, são mais facilmente expressas como metodo, como é o caso de `Average()` para expressões numéricas.

```c#
// SINTAXE DE METODO
var baratos = inventario
    .Where (item => item.preco <= 20)
    .Select (item => item.nome);
```

## Saiba mais

+ Docs: [LINQ](http://msdn.microsoft.com/pt-br/library/bb397926.aspx)
+ Tutorial: [LINQ passo-a-passo](http://msdn.microsoft.com/pt-br/library/bb397900.aspx)
+ Docs: [Exemplos de LINQ (EN)](http://code.msdn.microsoft.com/101-LINQ-Samples-3fb9811b)

