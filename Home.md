
***
# Projeto de CES-22: Xadrez

## Introdução

Esse projeto é uma atividade da disciplina CES-22 do ITA (Instituto Tecnológico de Aeronáutica) realizado pelos alunos Fábio Moreira, Gustavo Oliveira e Vitor Pimenta.

Nesse projeto, objetivou-se a criação de um jogo de xadrez a partir de engines implementadas pelos próprios alunos.

## Metodologia
### Gui Engine

Utiliza uma metodologia de superclasses e subclasses, onde as subclasses são responsáveis por se desenharem na tela e as superclasses agregam as classes filhas e fazem chamadas para que elas se desenhem.

Quanto à hierarquia de classes:

![](https://github.com/megatron0000/ces22-xadrez/blob/master/Super%20e%20subclasses.jpg)
![](https://github.com/megatron0000/ces22-xadrez/blob/master/Contexts.jpg)

### Chess Engine

Primeiramente, para representar o tabuleiro do jogo, utilizou-se as classes:
* Square: para representar as posições (casas) no tabuleiro.
* Boardlike: para representar um tabuleiro generalizado 15x15 (com 255 casas), onde as casas válidas são aquelas entre as linhas 4 a 12 e colunas 4 a 12.
* Board: para representar o tabuleiro 8x8 e guardar que peça está em cada casa.

Para representar as peças, utilizou-se uma superclasse Piece, que tem como subclasses tanto classes que representam as peças do jogo (peão, rei, rainha, etc) e portanto têm suas informações como classes para sinalizar casas vazias ou fora dos limites. Ainda, utilizou-se classes também para realizar os diversos tipos específicos de movimentos do jogo (movimento, movimento com captura, movimento com promoção, etc).

Por fim, há a classe Game, que maneja os elementos supracitados a fim realizar o jogo.

### Inteligência Artificial

Com as engines prontas, o próximo passo consistiu em implementar um algoritmo de Inteligência Artificial (IA) ao jogo. Para tal, adotou-se uma estratégia que se encontra disponível em: https://medium.freecodecamp.org/simple-chess-ai-step-by-step-1d55a9266977, com último acesso feito em 26/04/18. A estratégia consiste basicamente na aplicação de dois passos: avaliação do tabuleiro e escolha da melhor jogada.

**Avaliação do Tabuleiro**

Primeiramente, a cada tipo de peça é atribuído um valor (positivo para as brancas e negativo para as pretas), cujo módulo podemos considerar proporcional à sua importância. É razoável esperar que o maior valor pertença ao rei, bem como o menor pertença ao peão. Além disso, sabemos que para cada peça há regiões do tabuleiro que são preferíveis em relação a outras. Por exemplo, é melhor o rei estar protegido nas primeiras casas do que estar no centro do tabuleiro, onde fica mais vulnerável.
De posse dessas informações, o algoritmo percorre todas as casas ocupadas do tabuleiro e calcula a situação atual do jogo. Quanto mais positiva, mais favorável às brancas, e o contrário para as pretas.

**Escolha da Melhor Jogada**

Para escolher a “melhor” jogada, a classe Minimax recebe todas as jogadas possíveis e monta recursivamente uma árvore de decisão minimax. De acordo com o lado que está jogando, retorna a jogada de maior de ou menor valor.
Um possível problema decorrente dessa implantação seria a quantidade elevada de possibilidades, que tornariam o jogo lento e demandaria uma grande quantidade de memória durante sua execução. Para reduzir esse efeito usou-se o alfa beta prunning, um algoritmo que elimina jogadas que não trarão o melhor resultado assim que as identifica, reduzindo consideravelmente a quantidade de jogadas possíveis.

**Implementação da IA**

A implementação foi feita tendo como base o código disponibilizado no seguinte repositório: https://github.com/lhartikk/simple-chess-ai, no arquivo script.js.

A cópia da licença está presente neste repositório, e as modificações feitas no código consistiram basicamente em sua adaptação ao python 3 e à engine usada para o jogo.





***
