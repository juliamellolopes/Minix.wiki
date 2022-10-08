# Visão Geral
<p align="justify">

O [**MINIX 3**](https://www.minix3.org/) é um **sistema micronúcleo**, compatível com o formato [**POSIX**](https://pt.wikipedia.org/wiki/POSIX). 

Neste sistema, o **núcleo oferece funcionalidades básicas** de **gestão de interrupções**, **configuração da [CPU](https://en.wikipedia.org/wiki/Central_processing_unit) e da [MMU](https://en.wikipedia.org/wiki/Memory_management_unit)**, acesso às portas de **entrada/saída [(E/S)](https://pt.wikipedia.org/wiki/E/S_mapeada_em_mem%C3%B3ria)** e primitivas de **troca de mensagens entre aplicações**.

Todas as demais funcionalidades, como a **gestão de arquivos** **e** **de memória**, **protocolos de rede**, **políticas de escalonamento**, etc., **são providas por processos.**

</p>

<div align="center">
<img src="https://user-images.githubusercontent.com/84411392/194185519-07db16dd-fb74-42a9-8f15-0f4f1538caee.png" width="800px"/>

**Figura 1: Visão geral da arquitetura do [MINIX 3](https://www.minix3.org/) (adaptado de [Herder et al., 2006]).**
</div>

# Estrutura Interna (Camadas)

<div align="center">
<img src="https://user-images.githubusercontent.com/84411392/194047368-b3e28659-003f-4653-a2a6-635e0a928282.png" width="800px"/>

**Figura 2: Estrutra interna do [MINIX 3](https://www.minix3.org/) (adaptado de Tanenbaum, Andrew S; Woodhull, Albert S. Sistemas operacionais: projeto e implementação. Tradução de Edson Furmankiewics. 2. ed. Porto Alegre: Bookman, 2000).**
</div>

- **Camada 1 (Kernel Mode):**
    - **Captura** as **interrupções** e **traps**;
    - **Faz o escalonamento** e **fornece** o modelo de **processos sequenciais independentes** que comunicam por mensagens;
- **Camada 2:**
    - Contém os **processos de [(E/S)](https://pt.wikipedia.org/wiki/E/S_mapeada_em_mem%C3%B3ria)** (Entrada e Saída), chamados de tarefas ou drives de dispositivos;
    - Observação: todas as tarefas na camada 2 e todo código na camada 1 formam o **Kernel**;
- **Camada 3:**
    - Contém **processos** que fornecem serviços úteis para os **processos de usuário**;
    - Realiza a **interpretação** das ***system calls***;
    - Observação: os processos de servidor executam em um nível menos privilegiado que o **kernel** e as tarefas não podem acessar E/S diretamente;
- **Camada 4:**
    - Contém **todos os processos à nível de usuário**;
        - Exemplos: *shells*, editores, compiladores e programas escritos pelos usuários;
# Micro-Kernel
<p align="justify">

O **Micro-kernel** é o **núcleo (Core) do Minix**, lida com funcionalidades de baixo nível, como:

- Interrupções;
- Agendamentos;
- Forma primitiva de processos;
- Comunicação entre processos (IPC);

É o único componente do minix que roda no **modo kernel**, portanto, somente o **Micro-kernel** tem acesso total ao [***BareMetal***](https://en.wikipedia.org/wiki/BareMetal) (periféricos de hardware, unidade de gerenciamento de memória, espaço de endereço físico).

</p>

## Troca de Mensagens
<p align="justify">

O **Micro-kernel** fornece uma forma de comunicação entre processos chamada [***message passing***](https://wiki.minix3.org/doku.php?id=developersguide:messagepassing) (passagem de mensagens), na qual as mensagens são trocadas para se comunicar com o resto do sistema, ou seja, oferece uma comunicação primitiva de **troca de mensagens entre aplicações**.

</p>

## Consessões de Memória
<p align="justify">

As [***Memory grants***](https://wiki.minix3.org/doku.php?id=developersguide:memorygrants) (concessões de memória), a fim de transferir grandes quantidades de dados, permitem processos concedam à demais processos, o acesso indireto de [*read/write*](https://en.wikipedia.org/wiki/Read/write) a regiões de memória bem definidas de seu espaço de endereço virtual.

Essas concessões são gerenciadas pelo processo que as emitiu e o kernel realiza o ato de [*read/write*](https://en.wikipedia.org/wiki/Read/write) mediante solicitação. As credenciais dessa concessão de memória são trocadas pelas, anteriormente citadas, **passagens de memória** [***(message passing)***](https://wiki.minix3.org/doku.php?id=developersguide:messagepassing).

</p>

## Chamadas de Sistema do Kernel
<p align="justify">

As [***Kernel system calls***](https://wiki.minix3.org/doku.php?id=developersguide:kernelapi) **(chamadas de sistema do Kernel)** são fornecidos pelo **Micro-kernel** e são específicos do Minix. 

- Servem para permitir o acesso à [***message passing***](https://wiki.minix3.org/doku.php?id=developersguide:messagepassing), [***memory grants***](https://wiki.minix3.org/doku.php?id=developersguide:memorygrants) e **hardware** para todo o restando do sistema.

Observação: Não devem ser confundidos com chamadas de sistema [POSIX](https://pt.wikipedia.org/wiki/POSIX), que são implementadas em um nível de abstração mais alto.

As [***Kernel system calls***](https://wiki.minix3.org/doku.php?id=developersguide:kernelapi) estão sujeiras a uma verificação rigorosa de permissões.

- Um processo é limitado por:
    - Quais chamadas de sistema ele pode fazer;
    - Para quem ele pode enviar mensagens;
    - Qual memória ele concede acesso;

<u>Observação:</u> Qualquer ação não autorizada é recebida com um código de erro afirmando que não há permissão.

</p>

# ****Processos de Servidor em Modo Usuário****
<p align="justify">

Acima do **Micro-kernel** é rodada uma coleção de processos de servidor que oferecem serviços para o restante do sistema.

Esses processos são executados no *User mode* (modo usuário) e, portanto, não possuem permissão para acessar diretamente à memória ou hardware que não lhes pertence.

Utilizam *chamadas de sistema* através do **Micro-kernel** para interagir com os demais processos e hardware do sistema.

No [**MINIX 3**](https://www.minix3.org/) é um **sistema micronúcleo** tudo menos o **Micro-kernel** é um processo à nível de usuário, porem os processos de servidor são divididos em **duas camadas**:

- Drivers
- Servers

</p>

## Drivers
<p align="justify">

Os [***drivers***](https://wiki.minix3.org/doku.php?id=developersguide:overviewofminixservers) são processos que lidam com um componente de hardware específico.

- Cada um desses processos, por meio do **Micro-kernel** tem acesso à recursos de hardware ([(E/S)](https://pt.wikipedia.org/wiki/E/S_mapeada_em_mem%C3%B3ria), interrupções).
- Exemplos de [***drivers***](https://wiki.minix3.org/doku.php?id=developersguide:overviewofminixservers):
    - Memória de massa (disco rígido, unidade CD/DVD);
    - Placas de rede;
    - Impressoras;

</p>

## Servers
<p align="justify">

Os [***servers***](https://wiki.minix3.org/doku.php?id=developersguide:overviewofminixservers) são processos que oferecem serviços ao restante do sistema, para fazer isso:

- Utilizam de processos de ***drivers***, do **Micro-kernel** ou outros [***servers***](https://wiki.minix3.org/doku.php?id=developersguide:overviewofminixservers) para realizar as solicitações recebidas.

<u>Observação:</u> Os ***servers*** não tem acesso a recursos de hardware como os [***drivers***](https://wiki.minix3.org/doku.php?id=developersguide:overviewofminixservers)

</p>

# ****User-land****
<p align="justify">

O [***User-land***](https://wiki.minix3.org/doku.php?id=developersguide:overviewofminixuserland) (terra do usuário) é a coleção de processos, bibliotecas, arquivos e componentes que os usuários do sistema operacional usam para realizar o trabalho. 

- Os ***User-land Processes*** são processos assim como ***drivers*** e ***servers***, mas, diferentemente deles, não possuem privilégios específicos.
- Para acessar recursos como o sistema de arquivos ou a rede, eles realizam solicitações aos servidores.

<u>Observação:</u>  A interface de programação de aplicativos [**(API)**](https://en.wikipedia.org/wiki/API) fornecida na camada mais baixa é em padrão [POSIX](https://pt.wikipedia.org/wiki/POSIX).

O [**MINIX 3**](https://www.minix3.org/) é um **sistema micronúcleo** é fornecido com um sistema básico praticamente idêntico ao do [NetBSD](https://pt.wikipedia.org/wiki/POSIX) (Definição). O software e utilitários extras geralmente são instalados via [pkgin](https://pkgin.net), que é um gerenciador de pacotes binários para [pkgsrc](https://www.pkgsrc.org/), a enorme coleção de portas de programas e bibliotecas disponíveis no [NetBSD](https://www.netbsd.org) e outros sistemas operacionais.

</p>