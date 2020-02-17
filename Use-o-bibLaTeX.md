Use o bibLaTeX para referências com várias vantagens.

* \citeauthor e \citetext, que mostram só esses campos
* \cite - cita sem nada ao redor
* \parencite - cita com parenteses em volta
* \footcite - cita como footnote
* \textcite - cita para fazer parte do texto, com natbib é o \citet

e outros


## Use a opção natbib
Muito melhor que usar \cite é usar o pacote bibLaTeX com a opção **natbib ** que inclui os comandos:
* \citet - citação no texto , como em José (1992)
* \citep - citação em parágrafo, como em (José, 1992)
Esses comandos tem a vantagens de serem mais curtos do que os comandos originais do bibLaTeX e serem compatíveis com os comandos de quem já usava o natbib.

Minha configuração atual é:

    \usepackage[ citestyle=authoryear,
                 articlein=false,
                 style=ext-authoryear-comp,
                 natbib=true]{biblatex}
    % fix: trocar o default "acedido" do incollection por algo mais razoável
    \DefineBibliographyStrings{portuguese}{%
      urlseen={Disponível em}}

## para o formato da Coppe



## Configurações
* No Overleaf as dicas estão aqui: https://www.overleaf.com/learn/latex/Bibliography_management_in_LaTeX
* No TeXStudio: Configurar em Options->Build->Default Bibliography Tool em Biber