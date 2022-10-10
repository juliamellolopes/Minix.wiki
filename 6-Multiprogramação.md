# Chaveamento de Processos ou Troca de Contexto

Para entender melhor o chaveamento de processos é preciso entender o que é escalonamento. 

## O que é?

Chaveamento de um processo ou como conhecido também como mudança/troca de contexto é o processo computacional de armazenar e restaurar as informações necessárias do estado de uma CPU para que mais de um processo possa utilizar a CPU em uma única instância a partir do ponto que o processo foi interrompido. 

Normalmente, o chaveamento de processo ocorre sempre que um novo processo é selecionado para ser executado. 

## Quando Chavear um Processo? 

 - Quando o tempo (Quantum) de posse da CPU expirou - principalmente quando usa o escalonador Roud-Robin;
 - Quando há interrupção de Entrada e Saída;

## Interrupções do lado do núcleo do Minix

O Byte de dado é usado como índice numa tabela de handlers, onde cada handler implementa um tratamento a ser chamado utilizando alguns parâmetros:

 - Um ponteiro para uma área na memória;
 - Registradores;
 - Método mixto;

Ao ser executado, o handler efetua a troca de texto.

## Ações no Chaveamento



Primeiro precisamos salvar o contexto do processador, incluindo o PC e outros registradores. Assim pode-se alterar o BCP (Bloco de controle de processo) do processo que está no estado “em-execução” e movê-lo para uma fila apropriada e selecionar outro processo para execução. Logo após altera-se o BCP do processo selecionado e as tabelas de gerência de memória e por fim restauramos o contexto do processo anterior selecionado.

