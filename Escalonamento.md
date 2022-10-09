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


</p>
