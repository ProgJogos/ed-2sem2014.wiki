Nesta aula, vamos discutir e praticar um primeiro tipo de padrão de projeto, ou **pattern**,  da disciplina: *comandos*.

### O que são padrões de projetos (*patterns*)?

Apesar de se originarem no estudo de arquitetura e urbanismo, patterns são muito adotados no desenvolvimento de software.

![A Pattern Language](https://dl.dropboxusercontent.com/u/18325132/IMGS/landscape.jpg)

> Em engenharia de software, um padrão de projeto ou padrão de desenho (do inglês design pattern) é uma solução geral reutilizável para um problema que ocorre com frequência dentro de um determinado contexto no projeto de software. Um padrão de projeto não é um projeto finalizado que pode ser diretamente transformado em código fonte ou de máquina, ele é uma descrição ou modelo (template) de como resolver um problema que pode ser usado em muitas situações diferentes. Padrões são melhores práticas formalizadas que o programador pode usar para resolver problemas comuns quando projetar uma aplicação ou sistema. Padrões de projeto orientados a objeto normalmente mostram relacionamentos e interações entre classes ou objetos, sem especificar as classes ou objetos da aplicação final que estão envolvidas. (Wikipédia)

Ufa! Como podemos usar isso em jogos? Essa pergunta foi respondida pelo autor Bob Nystrom, em seu livro [Game Programming Patterns](http://gameprogrammingpatterns.com/). Vamos trabalhar alguns desses padrões práticos para jogos a partir de alguns capítulos de seu livro (disponível gratuitamente online).

## Comandos

> Um comando é uma chamada de método reificada.

Queeê? Reificar significar tornar algo não-concreto em concreto: basicamente, *tornar coisa*. Um comando é uma forma de tornar uma **ação** mais parecida com uma **coisa**, para ganhar a flexibilidade e facilidade de armazenamento de uma coisa. Basicamente, transformar uma função em um objeto.

Um exemplo clássico é a configuração de inputs. O objetivo de usar esse padrão nesse caso é desvincular o código que detecta inputs (teclas e botões apertados) da implementação de lógicas e sua execução. Para aplicar o pattern nesse caso, criamos uma classe-base `Comando` e depois herdamos todos os outros comandos a partir dessa classe.

```c#
public abstract class Comando
{
  public Comando () {}
  
  public virtual void Executar () {
    // lógica aqui dentro
  }
}
```

As subclasses estariam implementadas da seguinte maneira: 

```c#
public class ComandoPular : Comando
{
  public override void Executar () {
    // supondo um singleton para pers.
    Personagem.i.Pular(); 
  }
}
```

E depois, no código que trata dos inputs, teríamos algo assim:


```c#
public Comando botaoX;

// ...

public Start () 
{
  botaoX = new ComandoPular();
}


public void Update ()
{
  if (Input.GetButtonDown("Pulo")) {
    botaoX.Executar ();
  }
}
``` 

Qual a utilidade de criar essa camada intermediária? Flexibilidade. Com essa separação entre as classes, podemos criar novas relações. Podemos alterar o que cada botão faz em momentos diferentes do jogo sem alterar a lógica básica de como tratamos inputs, por exemplo. Também fica bastante mais fácil armazenar, comunicar e manipular ações, o que nos permite criar sistemas como: turnos, saves e fazer-desfazer.

## Saiba mais

+ [Padrões de projeto de software](http://pt.wikipedia.org/wiki/Padr%C3%A3o_de_projeto_de_software)
+ [Comandos (PT-BR)](http://pt.wikipedia.org/wiki/Command)
+ [Comandos (EN)](http://gameprogrammingpatterns.com/command.html)
+ [Comandos em jogos](http://abrindoojogo.com.br/padroes-de-projeto-em-games-%E2%80%93-command)
