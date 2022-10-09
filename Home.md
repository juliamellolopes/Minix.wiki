# MINIX 
<div align="center">

![image](https://user-images.githubusercontent.com/84408875/194785058-c7206718-5301-4ccf-b587-1d49c6b09aae.png)

</div>

> Esta documentação tem como objetivo explicar sobre o sistema operacional MINIX 3, mostraremos dês da sua instalação a sua estrutura de funcionamento.

## Introdução.

O Minix é um sistema operacional gratuito desenvolvido por Andrew Tanenbaum para compensar a proibição da AT&T contra o estudo de SO baseado no código UNIX e prover uma ferramenta de ensino para seus alunos. Originalmente foi projetado para ser compatível com a versão 7 do UNIX e em seguida passou a ser desenvolvido baseado no padrão POSIX. O Minix foi escrito a partir do zero e mesmo sendo compatível com UNIX, não contém código AT&T possibilitando sua distribuição livremente.

## Versões

O Minix 1 e 2 são entendidos como ferramentas de ensino. A versão 3 tem por objetivo se tornar usável em computadores com recursos limitados, sistemas embarcados e aplicações que demandam grande confiabilidade.

O Minix 3 é um novo sistema operacional open-source projetado para ser altamente confiável, flexível e seguro. Esta nova versão é, de certa forma, baseada nas anteriores mas é fundamentalmente diferente em muitos aspectos. Entre as novas funcionalidades pode-se citar:

 - adição de suporte a rede via TCP/IP
 - X Window System
 - kernel reescrito e reduzido em 4000 linhas de código
 - suporte completo a multiprogramação e multiusuário
 - drivers de dispositivos executam como processos de usuário
 - linguagens: cc, gcc, g++, perl, python, etc.
 - inclusão de vários novos programas

A versão 3 do Minix é descrito na terceira edição do livro "Operating Systems: Design and Implementation 3nd Edition" (OSDI 3) de Andrew S. Tanenbaum e Albert S. Woodhull.