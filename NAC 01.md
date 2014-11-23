Os exercícios abaixo devem ser feitos em `C#`, de forma que sejam executados com sucesso dentro do editor da Unity. A entrega da resolução dos exercícios é **obrigatória** e vale pontos para a parte de avaliação continuada da disciplina. Esta atividade é **individual**.

#### Instruções de entrega

1. Preparar **um arquivo .zip contendo um projeto da Unity com uma cena para cada exercício**. As cenas devem ser nomeadas: *Cena_Ex1*, *Cena_Ex2* e assim sucessivamente. 
2. Nomear o arquivo da seguinte maneira: **NOME_NAC01.zip**. Ex. *Enric Llagostera_NAC01.zip*
3. Enviar o arquivo como anexo para o email [profenric.llagostera@fiap.com.br](mailto:profenric.llagostera@fiap.com.br);

#### Prazo para entrega

Terça-feira, dia 25/11, às 18h00.

---

### Ex. 1

Crie uma classe `Carta` e uma classe `Baralho`, com os construtores e atributos adequados. Use, na classe `Baralho`, uma lista para guardar as cartas. O baralho deve ter os métodos `Embaralhar`, `ComprarCarta` (que tira uma carta do baralho) e `Descarte` (que adiciona uma carta ao baralho).

### Ex. 2

Crie um sistema, usando o pattern de comandos, para guardar e assistir uma partida de jogo da velha. O jogo é em 2D, com cada casa sendo um sprite. Se o jogador 1 clicar no sprite, ele fica vermelho. Se for o jogador 2, fica amarelo. Se a tecla `R` for apertada, é mostrado um replay da partida até o momento atual. Não é necessário checar se alguém ganhou: o jogo só termina quando todas as casas ficaram coloridas.