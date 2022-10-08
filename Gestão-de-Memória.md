# Visão Geral

<p align="justify">

A gestão de memória do [**MINIX 3**](https://www.minix3.org/) faz uso de um gerenciamento simples, não utilizando de paginação ou swap, sendo também mesclado com a gestão de processos. Essas são algumas das características que o difere de outros sistemas operacionais.

Contando com um sistema de lacunas, a medida que decorrerem as system call's `fork` ou `exec`, a lista percorrerá até encontrar a primeira lacuna que tenha espaço suficiente para receber, denominada como **first-fit**.

Esse tipo de gerenciamento foi implementado por três motivos principais:
- Manter o Minix como ferramenta de estudo, de fácil compreensão;
- Minix funcionando em todos os IBM PC: alguns sistemas simples dessa família (8088) na arquitetura de gerenciamento de memória não suportam memória   virtual nem detecta estouro de pilha. Usando isso ele consegue ampliar a área de atuação do sistema operacional cobrindo essa categoria primitiva que ainda são aproveitadas e estão em uso.
- Portabilidade: implementação simples e direta em computadores pequenos, ou seja, quanto menor for a gama de suposições de hardware maior será o número de máquinas para poder portá-lo.

Além desses motivos, há outros, por exemplo o fato do Minix ser destinado a computadores pessoais, que implica que a média de processos em execução será pequena, havendo assim memória disponível para armazenar todos os processos correntes.

Dessa forma, o Minix passou a ser utilizado em unidades de sistemas embarcados e de baixo poder computacional, à exemplo de: câmeras digitais, DVD Players, equipamentos de som, entre outros.

</p>


# Alocação de memória

<p align="justify">

Considere o seguinte:
- `I` = Instruções / Código.
- `D` = Dados e Pilha.

Os programas do MINIX 3 podem ser compilados para usar os espaços `I` e `D` de duas formas:
- Espaços `I` e `D` combinados = todas as partes do processo (texto, dados e pilha) compartilham um bloco de memória alocado e liberado como uma unidade (Minix 1/2).
- Espaços `I` e `D` separados = Padrão Minix 3. Podem usar a memória mais eficientemente, mas tirar proveito desse recurso é mais complicado.

Os programas com espaços `I` e `D` **separados** tiram proveito de um modo de gerenciamento de memória melhorado, chamado **texto compartilhado**. 

Quando tal processo executa uma operação `fork`, é alocada apenas a quantidade de memória necessária para uma cópia dos dados e da pilha `(D)` do novo processo. 
Tanto o pai como o filho compartilham o código executável que já está sendo usado pelo pai. 

Quando um novo processo utiliza da operação `exec`, será pesquisado se existe outro processo com um código compartilhável. Sendo a resposta positiva, apenas será alocado seus dados e pilhas `(D)` na memória. Quando o processo termina, libera `D`, porém precisa varrer a tabela de processos para saber se alguém ainda está usando a área de Instruções `(I)`.

</p>

## Exemplo de alocação

<div align="center">
<img src="https://user-images.githubusercontent.com/84406892/194348158-15941fdb-e58d-40e5-bdf6-25b32e8bdc1b.png" width="800px"/>

**Figura 1: Alocação de memória.**
</div>

<p align="justify">

- (a) Originalmente.

- (b) Após uma operação `fork`.

- (c) Após o filho executar uma operação `exec`.

As regiões sombreadas representam memória não utilizada.

O processo é um `I`&`D` comum.

</p>

# Processos na memória

<p align="justify">

[*Bytes*](https://pt.wikipedia.org/wiki/Byte) são usados com frequência para especificar o tamanho ou quantidade da [memória](https://pt.wikipedia.org/wiki/Mem%C3%B3ria) ou da [capacidade de armazenamento](https://pt.wikipedia.org/wiki/Capacidade_de_armazenamento) de um certo dispositivo, independentemente do tipo de dados.

Ao invés de utilizar *bytes*, a <u>estrutura de um processo</u> é medida em **clicks**. O tamanho de um **click** depende da implementação. Para o Minix 3 ele tem 1024 *bytes*. Nas primeiras versões do Minix ele era de 256 bytes.

Cada entrada é uma estrutura contendo o **endereço `virtual`**, o **endereço `físico`** e o **`tamanho` do segmento**. Em uma <u>estrutura de um processo</u> são todos medidos em **clicks**, em vez de *bytes*. Todos os segmentos devem começar em um limite de click e ocupar um número inteiro de clicks.

</p>

<div align="center">
<img src="https://user-images.githubusercontent.com/84406892/194365109-08a00fb9-c979-4d05-af3f-c520a966aa79.png" width="800px"/>

**Figura 2: Processos na memória.**
</div>

<p align="justify">

Caso o processo não tenha espaços `I` e `D` separados, os campos de **endereço virtual**, **endereço físico** e de **tamanho do segmento** de cada um dos três segmentos será representado como está na `letra (b)` da Figura 2.

Dessa forma, o `segmento de texto` está sempre vazio e o `segmento de dados` contém tanto `texto` como `dados`.

O endereço virtual em que a `pilha` começa depende inicialmente da quantidade total de memória alocada para o processo, e que o crescimento da pilha por um click reduziria a lacuna a nada, caso não houvesse nenhum aumento da alocação de memória total.


Com isso, o `descritor de segmento de dados` e o `descritor de segmento de pilha` são **sempre** `idênticos`. Esses segmentos (apenas um ou ambos) usam parte desse espaço afim de se expandir na lacuna entre eles. A lacuna, acerca do hardware, é uma parte válida da área de dados e da área de pilha. 

Posto isso, a `CPU` não tem como detectar erros quanto à lacuna. Por outro lado, o `hardware` pode conseguir detectar erros. 

> Um exemplo de detecção de erro por hardware é numa tentativa de acessar memória fora da área de dados, lacuna e pilha combinadas. Isso permitirá que um processo se proteja de erros de um outro processo, mas não garante que será suficiente para se proteger.

A `letra (c)` da Figura 2 mostra as entradas de segmento para o layout de memória da `letra (a)`, para espaços `(I)` e `(D)` separados. Os segmentos de texto e de dados têm tamanho diferente de zero.
 
O `array mp_seg` mostrado na `(b)` ou `(c)` é **usado** principalmente para **fazer** o `mapeamento de endereços virtuais` em `endereços de memória físicos`. 
Dado um endereço virtual e o espaço ao qual ele pertence, é simples ver se o endereço virtual é válido ou se cai dentro de um segmento e, se for válido, qual é o endereço físico correspondente. 
A função de núcleo `umap_local` realiza esse mapeamento para as tarefas de E/S e de cópia em espaço de usuário (e dele), por exemplo.

</p>

<div align="center">
<img src="https://user-images.githubusercontent.com/84406892/194378211-ab231d26-378f-44ab-a81d-d697a10b092e.png" width="800px"/>

**Figura 3: Processos na memória (2).**
</div>

<p align="justify">

Para cada `entrada de mproc` é feita uma pesquisa dos campos `mp_dev`, `mp_ino` e `mp_ctime`, isso se o processo usa espaços `(I)` e `(D)` separados.

`mproc` contém:
- Informações de segmento.
- Informações adicionais sobre o processo (incluindo a ID do processo e de seu pai, os UIDs e GIDs - reais e afetivos). 
- Informações sobre sinais.
- Status de saída, caso o processo já tenha terminado, mas seu pai ainda não executou uma operação wait para ele.

</p>



# Lacunas

<p align="justify">

Os espaços entre os segmentos de dados e de pilha não são considerados lacunas.

- Já foram alocados para processos.
- Não estão contidos na lista de lacunas livres. 

Cada entrada da lista de lacunas tem três campos: 

- O endereço de base da lacuna, em clicks. 
- O tamanho da lacuna, também em clicks.
- Um ponteiro para a próxima entrada na lista. 

A lista é de encadeada simples, de modo que é fácil encontrar a próxima lacuna a partir de qualquer lacuna dada, mas para encontrar a lacuna anterior, você precisa pesquisar a lista inteira desde o início, até chegar à lacuna dada. As principais operações na lista de lacunas são a alocação de uma parte da memória de determinado tamanho e o retorno de uma alocação existente.

A struct que representa uma lacuna (hole) tem seu código representado abaixo:

</p>

```
struct hole{ 
      struct hole *h_next; 
      phys_clicks h_base; 
      phys_clicks h_len; 
} hole[NR_HOLES]; 
```

A lista ligada é composta por structs “hole” nas quais os atributos são:
- `h_next`: Ponteiro para o próximo struct hole da lista.
- `h_base`: O valor da base da lacuna.
- `h_len`: Tamanho do bloco de lacuna.

Quando um processo termina sua limpeza, sua memória de dados e de pilha é retornada para a lista de lacunas livres.

- Caso utilize `(I)` e `(D)` combinados, isso libera toda a sua memória, pois esses programas nunca têm uma alocação de memória separada para texto.

- Caso o programa utilize `(I)` e `(D)` separados, e uma pesquisa da tabela de processos identificar que nenhum outro processo está compartilhando o texto, a área de memória do texto também será liberada.

> Uma vez que, com **texto compartilhado**, as regiões de texto e dados não são necessariamente adjacentes, duas regiões de memória podem ser liberadas. Para cada região retornada, se um dos vizinhos dessa região, ou ambos, forem lacunas, eles serão fusionados, de modo que nunca ocorrem lacunas adjacentes. Assim, o número, a localização e os tamanhos das lacunas variam continuamente durante a operação do sistema.