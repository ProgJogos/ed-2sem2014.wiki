Nesta aula, vamos trabalhar com [orientação a objetos](#orientação-a-objetos), arquitetura em [componentes](#componentes-e-unity) e outros tópicos importantes para a análise e modelagem de programação para jogos. Vamos aproveitar para conhecer melhor a linguagem C#.

## Orientação a objetos

Para mais detalhes, leia o [guia de programação orientada a objetos da MSDN](http://msdn.microsoft.com/pt-br/library/dd460654.aspx).

### Classes

> Uma classe é uma construção que permite que você crie seus próprios tipos personalizados, agrupando variáveis de outros tipos, métodos e eventos. Uma classe é como um modelo. Define os dados e comportamento de um tipo. Se a classe não é declarada como estática (STATIC), o código do cliente pode ser usado por meio da criação de objetos de ou de instâncias de que são atribuídas a uma variável. [MSDN](http://msdn.microsoft.com/pt-br/library/x9afc042.aspx)

Classes podem também ser [estáticas](http://msdn.microsoft.com/pt-br/library/79b3xss3.aspx), ou seja, não podem ser instanciadas. Você acessa os membros (atributos e métodos) através da própria classe. É bastante comum para a criação de classes de utilidades (*ex. Input, Mathf, Application*).

### Objetos

> Uma definição de classe ou de estrutura é como um modelo que especifica o que o tipo pode fazer. Um objeto é basicamente um bloco de memória que foi atribuído e configurado de acordo com o modelo. Um programa pode criar vários objetos da mesma classe. Os objetos são chamados também instâncias, e podem ser armazenados em uma variável chamada ou matriz ou na coleção. O código do cliente é o código que usa essas variáveis para chamar os métodos e para acessar as propriedades públicas do objeto. Em uma linguagem orientada a objeto como C#, um programa típico consiste em vários objetos que interagem dinamicamente. [MSDN](http://msdn.microsoft.com/pt-br/library/ms173110.aspx)

#### Encapsulamento

> De acordo com o princípio de encapsulamento, uma classe ou estrutura pode especificar qual a capacidade de acesso de cada um dos seus membros para codificar fora da classe ou estrutura. Os métodos e variáveis que não são destinados ao uso fora da classe ou do assembly podem estar ocultos para limitar o potencial para erros de codificação ou explorações maliciosas. [MSDN](http://msdn.microsoft.com/pt-br/library/ms173109.aspx)

Para definir encapsulamento, usamos os modificadores de acesso `public`, `private` e `protected`.

#### Herança

> A herança permite a você criar novas classes que reutilizam, estendem e modificam o comportamento que está definido em outras classes. As classe cujos membros são herdados é chamada de classe base, e a classe que herda a esses membros é chamado de classe a derivada. Uma classe derivada pode ter somente uma classe base direta. [MSDN](http://msdn.microsoft.com/pt-br/library/ms173149.aspx)

Exemplo de herança abaixo.

```c#
// classe que não herda de ninguém
public class Item
{
    public float peso;
    public int preco;
    
    public Item (float peso, int preco)
    {
        this.peso = peso;
        this.preco = preco;
    }
}

// sub-classe com construtor
public class Arma : Item
{
    public float ataque;
    public int durabilidade;
    
    public Arma (float peso, int preco, float ataque)
        : base (peso, preco)
    {
        this._ataque
        this._durabilidade = 100;
    }
}

// exemplos de uso
Arma espada = new Arma (5, 200, 10);
print (espada.ataque); // 10
print (espada.peso); // 5

Item livro = new Item (1, 500);
print (livro.peso); // 1
print (livro.ataque); // ERRO!
```

## Componentes e Unity

Para solucionar o problema de realizar a comunicação entre sistemas independentes (como física e som, por exemplo), a Unity adotou a estratégia de criar componentes. Cada sistema está ligado a uma classe de componente, que pode ser acessada e alterada em scripts externos sem alterar sua forma interna de executar sua funcionalidade. De forma resumida:

> Uma única entidade atravessa vários domínios. Para manter os domínios isolados, o código para cada é mantido em sua própria classe componente. A entidade em si é reduzida a um simples container de componentes. ([Game Programming Patterns](http://gameprogrammingpatterns.com/component.html))

Na Unity, essa entidade composta formada de componentes é o `GameObject`. O principal benefício da arquitetura em componentes, além de sua organização, é a maior facilidade em separar sub-domínios para re-utilização posterior. Assim como a Unity usa essa arquitetura para organizar seus diferentes sistemas, podemos usar essa abordagem para separar partes reutilizáveis de nosso código (*ex. pares motores-controladores para mover múltiplos personagens jogáveis, NPCs, etc*).

### [`GameObject`](http://docs.unity3d.com/ScriptReference/GameObject.html)

É a classe-base de todos os objetos em cenas da Unity. Tudo que você vê na tela é uma derivação desta classe. `GameObject` podem ter referências a vários **componentes**, incluindo todos descritos mais adiante. Abaixo estão alguns exemplos de variáveis e funções.

```c#

GameObject gObj = new GameObject("meuGO"); // cria um GO chamado meuObj 
print (gObj.name); // meuGO, o nome do GameObject gObj 
Transform trans = gObj.GetComponent<Transform >(); 
// trans será uma referência ao componente Transform do gObj
Transform trans2 = gObj.transform; // um atalho para o mesmo Transform
gObj.SetActive(false); // Desliga gObj, deixando-o invisível

// funções de classe / estaticas
GameObject.Find("meuGO"); // procura um GO pror nome e retorna uma referencia

```

O método `GetComponent<>()` é muito importante. Através dele, podemos acessar qualquer componente, inclusive os criados por nós, que estejam atrelados a esta instância de `GameObject`. O tipo do componente que queremos acessar é colocado entre a `<____>`, como no exemplo acima.

### Componentes e `MonoBehaviour`

Cada script e componente na Unity deriva de uma classe-base chamada [`MonoBehaviour`](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html). É essa classe que define funções-evento como `Start`, `Update` ou `OnCollisionEnter`. Qualquer script que será anexado a um `GameObject` deve derivar dessa classe.

## Saiba mais

+ Artigo: [Guia de programação orientada a objetos da MSDN](http://msdn.microsoft.com/pt-br/library/dd460654.aspx)
+ Artigo: [MSDN - Classes](http://msdn.microsoft.com/pt-br/library/x9afc042.aspx)
+ Artigo: [MSDN - Classes estáticas](http://msdn.microsoft.com/pt-br/library/79b3xss3.aspx)
+ Artigo: [MSDN - Objetos](http://msdn.microsoft.com/pt-br/library/ms173110.aspx)
+ Artigo: [MSDN - Herança](http://msdn.microsoft.com/pt-br/library/ms173149.aspx)
+ Artigo: [Usando construtores em heranças (EN)](http://www.dotnetperls.com/base)
+ Docs: [GameObject (EN)](http://docs.unity3d.com/ScriptReference/GameObject.html)
+ Docs: [MonoBehaviour (EN)](http://docs.unity3d.com/ScriptReference/MonoBehaviour.html)
+ Vídeo: [C# vs JS na Unity (EN)](http://unity3d.com/learn/tutorials/modules/beginner/scripting/c-sharp-vs-javascript-syntax)
+ Gibson, Jeremy. Introduction to Game Design, Prototyping, and Development: From Concept to Playable Game with Unity and C# (p. 379). Pearson Education. Capítulo 25.