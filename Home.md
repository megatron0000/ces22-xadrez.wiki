# Projeto de CES-22: Xadrez

## Introdução

Esse projeto é uma atividade da disciplina CES-22 do ITA (Instituto Tecnológico de Aeronáutica) realizado pelos alunos Fábio Moreira, Gustavo Oliveira e Vitor Pimenta.

Nesse projeto, objetivou-se a criação de um jogo de xadrez a partir de engines implementadas pelos próprios alunos.

## Metodologia
### Gui Engine

Utiliza uma metodologia de hierarquia de classe, onde as classes de hierarquia menor são responsáveis por se desenharem na tela e as de hierarquia maior agregam filhos e fazem chamadas para que eles se desenhem.

Quanto à hierarquia de classes:

![](https://github.com/megatron0000/ces22-xadrez/blob/master/Super%20e%20subclasses.jpg)
![](https://github.com/megatron0000/ces22-xadrez/blob/master/Display.jpg)

### Chess Engine

Primeiramente, para representar o tabuleiro do jogo, utilizou-se as classes:
* Square: para representar as posições (casas) no tabuleiro.
* Boardlike: para representar um tabuleiro generalizado 15x15 (com 255 casas), onde as casas válidas são aquelas entre as linhas 4 a 12 e colunas 4 a 12.
* Board: para representar o tabuleiro 8x8 e guardar que peça está em cada casa.

Para representar as peças, utilizou-se uma superclasse Piece, que tem como subclasses tanto classes que representam as peças do jogo (peão, rei, rainha, etc) e portanto têm suas informações como classes para sinalizar casas vazias ou fora dos limites. Ainda, utilizou-se classes também para realizar os diversos tipos específicos de movimentos do jogo (movimento, movimento com captura, movimento com promoção, etc).

Por fim, há a classe Game, que maneja os elementos supracitados a fim realizar o jogo.

### IA




