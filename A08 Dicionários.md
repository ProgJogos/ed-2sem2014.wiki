Nesta aula, vamos conhecer uma nova estrutura de dados, bastante usada e prática para buscas rápidas: o *dicionário*.

## Dicionário (`Dictionary`)

Dicionários guardam informações através de pares chave-valor (*key-value paris*), numa estrutura que lembra a de um dicionário ou enciclopédia: palavra - verbete, por exemplo.  Internamente, dicionários são implementados usando uma tabela hash, o que torna o acesso a qualquer membro da coleção extremamente rápido. É importante que cada chave seja única, ou seja, não podem haver entradas com chaves repetidas. 

Outro ponto bastante importante no uso de dicionários é que eles não reconhecem posições de denhuma maneira. Por isso, não são adequados para qualquer operação que dependa diretamente de relações entre índices de uma coleção ou posicionamento (anterior-posterior, vizinhos, sequencia de entrada na coleção, etc).

Assim como listas, dicionários são um tipo de coleção genérico, ou seja, que aceita qualquer tipo de dado, contanto que esteja detalhado em sua declaração. A principal diferença é que tanto a chave quanto o valor podem ser de quaisquer tipos de dado.

Para criar um dicionário, usamos a classe `Dictionary`, que é parte da biblioteca `System.Collections.Generic`, que deve ser incluída no arquivo. `Dictionary` não aparecem no `Inspector` da Unity.

```c#
// importacao da biblioteca Generics
using System.Collections.Generic;

// ...
// declaracao de um dicionario de strings como
// chave e Vector3 como valores
Dictionary<string, Vector3> posicoes;

// inicialização
posicoes = new Dictionary<string, Vector3>();

// criacao de uma entrada coma  chave "inicio" e 
// um Vector3 zerado
posicoes.Add("inicio", Vector3.zero);
```  

Para acessar algum dado, ele pode ser buscado por chave diretamente, através de colchetes.

```c#
Debug.Log (posicoes["inicio"]); // 0, 0, 0
```

É a opção mais rápida, mas pode acontecer da coleção não conter a chave, o que pode ser checado através da função `ContainsKey`. outra alternativa, rápida e segura, é a função `TryGetValue`, que retorna verdadeiro se encontrar a chave e altera um parâmetro com o valor.

```c#
posicoes.Add("fim", new Vector3(10, 10, 10));

Vector3 comeco;
if (d.TryGetValue("inicio", out comeco))
{
   Debug.Log(comeco); // 0, 0, 0
}
```

Para adicionar e remover elementos, as funções são bem parecidas com as de lista: `Add` e `Remove`. No entanto, aqui não existe a ideia de posições dentro da coleção, como com índices em listas ou vetores.

```c#
posicoes.Add("meio", new Vector3(5, 5, 5));
posicoes.Remove("fim");
Debug.Log( posicoes.ConstainsKey("fim") ); // false
```

Para iterar, ou seja, percorrer, um `Dictionary`, usamos a estrutura de repetição `foreach`. Cada uma das entradas será devolvida como um par `KeyValuePair`, com um campo `Key` com sua chave e outro `Value` com o valor da entrada. É bastante fácil de usar. Para saber o total de elementos em um dicionário, usamos a propriedade `Count`.

```c#
foreach (var entrada in  posicoes) 
{
  Debug.Log ( entrada.Key ); // "inicio", etc
  Debug.Log ( entrada.Value ); // 0, 0, 0, etc
}

Debug.Log ( posicoes.Count ); // 2
```

## Saiba mais

+ Docs: [Dictionary](http://msdn.microsoft.com/pt-br/library/xfhwa508(v=vs.110).aspx)
+ Artigo: [Dictionary (EN)](http://www.dotnetperls.com/dictionary)
+ Artigo: [Diferenças entre arrays, dicionários e hashtables (EN)](http://robotduck.wordpress.com/2009/11/04/88/)
+ Vídeo: [Listas e dicionários (EN)](https://unity3d.com/pt/learn/tutorials/modules/intermediate/scripting/lists-and-dictionaries)