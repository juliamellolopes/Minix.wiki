# Visão geral
<p align="justify">

>Nessa página será apresentado sobre o gerenciamento de arquivos no sistema operacional Minix.

Os arquivos, no geral, são uma forma de armazenar informações em disco. Ou seja, quando um processo está sendo executado, ele armazena informações e, quando esse mesmo processo é finalizado, toda a informação acaba sendo perdida. Porém, se as informações forem gravadas em formato de arquivo, elas poderão ser lidas e utilizadas por outros processos novamente.

<h3> Alguns conceitos sobre o gerenciamento de arquivo: </h3>

- Arquivos comuns contém informações do usuário.
- Arquivos especiais de caracteres relacionam-se com a `E/S`, que acabam sendo utilizados para modelar dispositivos de `E/S` seriais como terminais, impressoras e redes.
- No sistema operacional Minix, o sistema de arquivos funciona como um servidor de arquivos que é executado na própria máquina do usuário.
- Os arquivos mais comuns são ASCII e binários.

</p>

## Arquivos 
<p align="justify">

No sistema operacional Minix, a estrutura utilizada para definir o sistema de arquivos é o `nó-i` ou `nó de índice`. Essa estrutura de dados(inode), armazena os atributos e as localizações de bloco de disco dos dados dos objetos. Esses atributos de objeto podem incluir metadados, bem como dados de proprietário e permissão, como por exemplo id de grupo, id de usuário e permissões.

No próprio nó-i(inode), ficam armazenados os primeiros endereços de discos. Se houver um arquivo pequeno, todas as informações dele estarão diretamente no inode. Se o arquivo for um pouco maior, é necessário utilizar um dos endereços do inode para endereçar um "bloco indireto simples". Se o arquivo for muito grande, ele será endereçado um "bloco indireto duplo" e um "bloco indireto triplo", assim como é mostrado na Figura 1 logo abaixo.

<div align="center">
<img src="https://deinfo.uepg.br/~alunoso/2019/SO/MINIX/ARQUIVO/images/no-i.png" width="500px"/>

</div>

</p>


