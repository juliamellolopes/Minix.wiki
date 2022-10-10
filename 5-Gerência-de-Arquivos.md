# Visão geral
<p align="justify">

>Nessa página será apresentado sobre o gerenciamento de arquivos no sistema operacional Minix.

Os arquivos, no geral, são uma forma de armazenar informações em disco. Ou seja, quando um processo está sendo executado, ele armazena informações e, quando esse mesmo processo é finalizado, toda a informação acaba sendo perdida. Porém, se as informações forem gravadas em formato de arquivo, elas poderão ser lidas e utilizadas por outros processos novamente.

Como em qualquer sistema de arquivos, o sistema de arquivos do `MINIX` deve alocar e desalocar o espaço para os arquivos, monitorar blocos de disco e liberar espaço, oferecer alguma maneira de proteger arquivos contra uso não-autorizado.

<h3> Alguns conceitos sobre o gerenciamento de arquivo: </h3>

- Arquivos comuns contém informações do usuário.
- Arquivos especiais de caracteres relacionam-se com a `E/S`, que acabam sendo utilizados para modelar dispositivos de `E/S` seriais como terminais, impressoras e redes.
- No sistema operacional `Minix`, o sistema de arquivos funciona como um servidor de arquivos que é executado na própria máquina do usuário.
- Os arquivos mais comuns são ASCII e binários.
- Pode ser armazenado em qualquer dispositivo de bloco, como um disco rígido ou um pendrive.

</p>

# Arquivos 
<p align="justify">

No sistema operacional `Minix`, a estrutura utilizada para definir o sistema de arquivos é o `nó-i` ou `nó de índice`. Essa estrutura de dados `(inode)`, armazena os atributos e as localizações de bloco de disco dos dados dos objetos. Esses atributos de objeto podem incluir metadados, bem como dados de proprietário e permissão, como por exemplo id de grupo, id de usuário e permissões.

No próprio `nó-i(inode)`, ficam armazenados os primeiros endereços de discos. Se houver um arquivo pequeno, todas as informações dele estarão diretamente no `inode`. Se o arquivo for um pouco maior, é necessário utilizar um dos endereços do `inode` para endereçar um "bloco indireto simples". Se o arquivo for muito grande, ele será endereçado um "bloco indireto duplo" e um "bloco indireto triplo", assim como é mostrado na Figura 1 logo abaixo.

<div align="center">
<img src="https://deinfo.uepg.br/~alunoso/2019/SO/MINIX/ARQUIVO/images/no-i.png" width="500px"/>
</div>

A estrutura de dados do arquivo, representado na Figura 2, começa com um bloco de inicialização, que contém o código executável. Quando o computador é ligado, o hardware faz a leitura do bloco de dispositivo de inicialização para memória, salta para novamente para o bloco de inicialização e começa a executar o código. 

O super bloco contém as informações que descrevem o arranjo do sistema de arquivos. Sua principal função é armazenar as informações que descrevem a organização do sistema de arquivos. O `Minix` monitora quais `inode` e quais zonas estão livres usando dois mapas de bits, representados pelos blocos três e quatro. 

Uma vez que o bloco é localizado, o bit correspondente ao `inode` liberado, é configurado como 0. Logo ao meio da estrutura, é apresentado os `nós-i`, que sua principal função é informar aonde estão os blocos de dados. 

Os blocos de dados são os blocos finais, que são usados um cache de blocos para o melhor desempenho do sistema de arquivos

<div align="center">
<img src="https://deinfo.uepg.br/~alunoso/2019/SO/MINIX/ARQUIVO/images/org-disco.png" width="500px"/>
</div>

</p>

# Bloqueio de Arquivos
<p align="justify">

- O `Minix` suporta um mecanismo de comunicação inter-processo do POSIX. Ele permite que qualquer parte de um arquivo seja marcada como bloqueada. 

- Um único processo pode ter mais de um bloqueio ativo e diferentes partes de arquivos podem ser bloqueadas por mais de um processo

</p>

