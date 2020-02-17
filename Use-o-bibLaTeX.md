Use o bibLaTeX para referências com várias vantagens.

## Use a opção natbib
Muito melhor que usar \cite é usar o pacote bibLaTeX com a opção **natbib ** que inclui os comandos:
* \citet - citação no texto , como em José (1992)
* \citep - citação em parágrafo, como em (José, 1992)
* \citeauthor e \citetext, que mostram só esses campos

Minha configuração atual é:

    \usepackage[ citestyle=authoryear,
                 articlein=false,
                 style=ext-authoryear-comp,
                 natbib=true]{biblatex}
    % fix: trocar o default "acedido" do incollection por algo mais razoável
    \DefineBibliographyStrings{portuguese}{%
      urlseen={Disponível em}}

## Configurações
* No Overleaf as dicas estão aqui: https://www.overleaf.com/learn/latex/Bibliography_management_in_LaTeX
* No TeXStudio: Configurar em Options->Build->Default Bibliography Tool em Biber