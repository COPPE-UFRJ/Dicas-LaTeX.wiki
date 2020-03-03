# O que são viúvas e orfãos?

Sabe aquelas linhas sozinhas perdidas na página?
Elas são chamadas de órfãos (orphans), as que ficam sozinha no topo da página, e viúvas (widows), as que ficam no final da página, sem conexão com o resto do parágrafo na próxima página.

Isso é feio.

A questão é que o LaTeX não consegue achar solução algumas vezes. Existem uns parâmetros que quantificam o tamanho do problema, e dependendo desses valores e do texto propriamente dito, e das regras do estilo, ele pode conseguir ou não.

## Dicas para evitar ao máximo

*  Ler o [FAQ de viúvas (em inglês)](https://texfaq.org/FAQ-widows)
*  Pular a leitura e "partir para a ignorância" e usar os comandos que fazem o LaTeX evitar o máximo possível que elas aconteçam:


`\widowpenalty=10000 `

`\clubpenalty=10000`

`\postdisplaypenalty=10000`


* Ou, se não houver jeito mesmo, controlar na mão com o pacote [nowidows](https://ctan.org/pkg/nowidow), com alguma flexibilidade adicional, como quantas linhas são consideradas widows/orphans.
* Mudar o texto para dar certo

