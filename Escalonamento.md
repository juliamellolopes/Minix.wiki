# Escalonamento 
<p align="justify">

>Nessa página será apresentado o funcionamento do Escalonamento no sistema operacional Minix.

O Minix devido ao seu projeto de **Micro-Kernel** tem uma pequena quantidade de processos que são executados em modo de **kernel**, sendo assim com grande parte do sistema sendo executados em modo de usuário. Para o Minix, o escalonador de processos de usuário tem uma importância extra já que terá que lidar com uma quantidade bem maior do que o escalonador de **kernel**. Desse modo é vital que o Minix tenho um instalador justo e responsível em espaço de usuário.
</p>

<div align="center">

![image](https://user-images.githubusercontent.com/84408875/194776233-6cd3bdfe-9ea8-439e-806d-b81628a8ec05.png)

**Figura 1: Minix 3 está estruturado em quatro camadas.
Apenas processos na camada inferior podem usar instruções **(modo de kernel)** privilégiadas.**
</div>

## Politica 
<p align="justify">

Os algoritmos de escalonamento servem para implementar politicas que controlam a execução de múltiplos processos uma vez que cada CPU pode ser acessa por apenas um processo por vez, em geral esses algoritmos prezam por:
 - **Justiça:** fazer com que cada processo tenha um tempo justo de CPU;
 - **Equilíbrio:** tentando manter todas as partes do sistema ocupadas.

Fatores importantes mais especificamente para os **sistemas interativos** são O tempo de resposta a proporcionalidade, cumprindo as expectativas do usuário.

> Então para fazer algumas comparações vamos analisar os algoritmos: 
 - **round-robin**
 - **múltiplas filas de prioridade(padrão do MINIX 3)**
 - **loteria**
</p>

## Escalonamento Round-Robin
<p align="justify">

Seu funcionamento se baseia em uma lista de processos aonde a CPU executa sempre a cabeça da lista, ou seja, o primeiro processo. Ao terminar essa execução a CPU coloca esse processo no final da lista. 
</p>

<div align="center">

![image](https://user-images.githubusercontent.com/84408875/194781327-4d637f6c-1b0a-4eb0-8995-90b545490cb1.png)

**Figura 2: Podemos observar como é o funcionamento desse escalonamento. Onde na parte (a) mostra como é o inicio do processo e o (b) como fica depois de finalizado.**
</div>

No **Minix** o **quantun**, que é o tempo de execução que a CPU está disposta a executar um processo, é definido como 200 milissegundo, porém esse valor precisa ainda ser escudado, porque nem sempre quanto mais tempo de quantum melhor. Suponha que temos um quantum pequeno, assim a CPU conseguiria executar mais processos mais vezes, um pouquinho de cada processo, porem o chaveamento começa a ficar mais custoso e começa a perder muito tempo com ele. Agora, se colocar um quantum muito grande na lista os primeiros processos usarem todo ele e o ultimo ser simples, que demandaria pouco tempo, ele iria demorar muito pra ser executado e tal fator não é positivo.

## Escalonamento padrão do MINIX 3
<p align="justify">

Nesse escalonamento utiliza 16 filas de prioridade, de 0 até 15, onde zero é mais importante e quinze menos importante. Dessa maneira, na fila zero, normalmente, então tarefas e processos do sistema, a fila quinze é reservada para processos em IDLE, e as filas de sete a quatorze geralmente possuem os processos de usuário. A implementação desse escalonador é feita tanto no espaço do núcleo quanto no do usuário, onde, o núcleo fica responsável pelo gerenciamento de cada fila individual e enviar mensagem ao escalonador do usuário avisando quando um processo termina, e a parte do escalonador do usuário ela lida com a prioridades, ela que promove ou rebaixa os processos.
</p>


<div align="center">

![image](https://user-images.githubusercontent.com/84408875/194782198-5c21fd38-341d-4791-9e3b-f3222d208665.png)

**Figura 3: O escalonador mantém dezesseis filas, uma por nível de prioridade. Mostrado aqui é o enfileiramento inicial de processos quando o Minix 3 inicia.**
</div>

## Escalonamento por Loteria
<p align="justify">

O algoritmo de escalonamento por loteria é algoritmo probabilístico onde nós atribuímos para cada processo um numero de bilhetes de maneira proporcional á sua prioridade. Objetos que estão na fila zero, a fila de maior prioridade entre todas as dezesseis, recebera dezesseis tíquetes, seguindo na fila um vai receber quinze tíquetes, e eles vão diminuindo dessa maneira até chegar na fila quinze, de menor prioridade, que vai receber apenas um tíquete. No momento da seleção de um novo processo a ser executado fazemos a soma de todo os tíquetes que foram distribuídos, essa soma é dada pelo somatório da função num_bilhetes da fila zero até a quinze, como pode ser observado na imagem a baixo. A partir dessa soma sorteamos um valor de um até o total de tíquetes, para escolher a fila sorteada a partir desse numero aleatório não refazemos a soma até a primeira fila por soma parcial contendo o valor escolhido, a fila sorteada terá o processo na cabeça daquele executável se ele puder ser executado, caso ele não possa ser executado iniciamos o processo de sorteio novamente.
</p>

<div align="center">

![image](https://user-images.githubusercontent.com/84408875/194782973-a64d7c98-b04a-4e0b-b95e-392abf6fcaea.png)

**Figura 2: Podemos observar como é o funcionamento desse escalonamento.**
</div>