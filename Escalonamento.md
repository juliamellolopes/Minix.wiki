# Escalonamento 
<p align="justify">

Nessa página será apresentado o funcionamento do Escalonamento no sistema operacional Minix.

O Minix devido ao seu projeto de **Micro-Kernel** tem uma pequena quantidade de processos que são executados em modo de **kernel**, sendo assim com grande parte do sistema sendo executados em modo de usuário. Para o Minix, o escalonador de processos de usuário tem uma importância extra já que terá que lidar com uma quantidade bem maior do que o escalonador de **kernel**.
</p>

<div align="center">

![image](https://user-images.githubusercontent.com/84408875/194776032-ca337215-27a6-4859-8a1f-d9c5d1a27db9.png)

**Figura 1: Minix 3 está estruturado em quatro camadas.
Apenas processos na camada inferior podem usar instruções **(modo de kermel)** privilégiadas.**
</div>

# Politica 

# Aplicabilidade