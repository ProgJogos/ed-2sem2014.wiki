Nesta aula, vamos discutir e estudar um tipo de coleção de dados bastante utilizado e flexíxel, apesar de simples: listas.

## Coleções

Uma coleção de dados é uma variável capaz de armazenar várias instâncias dentro dela. De certa forma, é uma maneira de nomear um grupo ou conjunto de dados para facilitar a criação de algoritmos. Por exemplo, pense em cardumes de peixes ou manadas de elefantes: tanto cardumes quanto manadas são formas de nomear conjuntos. Existe uma grande variedade de formas de armazenar coleções, no sentido de sua organização interna e funcionalidades, e vamos conhecer duas formas básicas mas bastante poderosas.

Tanto uma `List` quanto um *array* guardam apenas um tipo de dado. A principal diferença entre os dois tipos de coleção é sua flexibilidade: uma `List` pode aumentar e diminuir de tamanho com facilidade, enquanto um array tem uma capacidade máxima fixa. Ao mesmo tempo, arrays permitem elementos vazios, o que não é o caso com listas.

### Lista (`List`)

A classe `List`, que usamos para definir listas em C#, é parte da biblioteca `System.Collections.Generic`. Logo, para usar listas em um script, temos que importar essa bilbioteca (veja no exemplo abaixo). Uma coleção (assim como uma função) genérica significa que ela pode funcionar com qualquer classe, basta o seu tipo ser declarado usando a estrutura `<tipo>`.

A classe também contém uma série de propriedades e funções para auxiliar a manipulação dos elementos da lista e diversas operações coomo busca e contagem.

```c#
// para usar listas, é necessário
// importar a biblioteca Generic
// no topo do script
using System.Collections.Generic;

// declaração de lista de strings
List<string> palavras;

// inicialização de lista
palavras = new List<string>();

// acrescentar elementos
palavras.Add("banana");
palavras.Add("mesa");

// acesso de elemento atraves de colchetes
print(palavras[0]); // banana
print(palavras[1]); // mesa

// acessar numero de elementos
print (palavras.Count); // 2

// remover elementos
palavras.Remove("mesa");
print (palavras.Count); // 1
```

## Saiba mais

+ Docs: [List<T>](http://msdn.microsoft.com/pt-br/library/6sh2ey19(v=vs.110).aspx)
+ Docs: [List<T> na MSDN (EN)](http://msdn.microsoft.com/en-us/library/6sh2ey19(v=vs.110).aspx)
+ Vídeo: [Listas e dicionários (EN)](https://unity3d.com/pt/learn/tutorials/modules/intermediate/scripting/lists-and-dictionaries)