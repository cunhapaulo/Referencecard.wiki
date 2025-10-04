## Referência 
- [biblate-abnt 3.4](https://github.com/cunhapaulo/biblatex-abnt/blob/dev/doc/biblatex-abnt.pdf)
- [ESPM - Normas para Apresentação de Trabalhos Acadêmicos](https://normas-abnt.espm.br/index.php?title=Normas_para_Apresenta%C3%A7%C3%A3o_de_Trabalhos_Acad%C3%AAmicos)
- [Programação Popular](https://www.youtube.com/watch?v=QILVex4VMz8) - Bom tutorial sobre o uso do BibLaTeX com ABNT.
  - [GitHub](https://github.com/progpopular/programacaopopular)
  - [Primeiro Doc em LaTeX](https://www.youtube.com/watch?v=YbFxi6Z_J4A)


# Como Usar
O pacote de citação `biblatex`é uma alternativa ao `bibtex` com algumas vantagens.
Para complitar o arquivo de referência usa-se o programa `biber`.
Todas as vezes em que um programa LaTeX é compilado, ele gera os arquivos de referencia que precisam ser também copilados pelo `biber`, tal qual no exemplo abaixo:

```msdos
C:\> xelatax main.tex
C:\> biber main
C:\> xelatax main.tex
```

## Comandos:

> **ATENÇÃO**: o comando para carregar o arquivo contendo as referencias (ex.: `\addbibresource{arquivo.bib}`) tem de ser localizado junto ao carregamento do package do biblatex (`\usepackage[style=abnt]{biblatex}`) no preâmbulo, e não perto do local de impressão das referências, onde fica o comando `\printbibliography`.

```latex
\usepackage[
style = abnt, % Sistema alfabético
% style = abnt-numeric, % Sistema numérico
% style = abnt-ibid, % Notas de referência
]{biblatex}

\addbibresource{arquivo.bib}      % Seus arquivos de
\addbibresource{outroarquivo.bib} % bibliografia vão aqui.

\begin{document}
    .
    .
    .
  \printbibliography                % para imprimir a bibliografia.

\end{document}
``` 
## Exemplo prático:
- `\usepackage[backend=biber, style=abnt, indent, sccite, backref, repeatfields]{biblatex}`
- `\addbibresource{C:/Users/paulo.cunha/OneDrive/__MARKDOWN/bibtex/library.bib}`
- `\printbibliography`

## Comandos para citação `abnt`:

| **Comando**| **Resultado**|
|------------|--------------|
| `\cite{amaral15}`     | (AMARAL, 2015) |
| `\textcite{bosi08}`   | Bosi (2008)    |
| `\apud{assis08}{bosi08}` | (ASSIS, 2008c apud BOSI, 2008) |
| `\cites{moretti09}{mann09}{amaral15}` | (MORETTI, 2009c; MANN, 2009; AMARAL, 2015) |
| `\textcites{moretti09}{mann09}{amaral15}` | Moretti (2009c), Mann (2009) e Amaral (2015) |

Exemplos de uso:

| **Comando**| **Resultado**|
|------------|--------------|
| Como sabemos`\footcite[Cf., e.g.,][]{assis08}` | ![image](https://user-images.githubusercontent.com/28146759/231919813-d49057db-4527-40fa-bb22-d2538b622146.png) |
| `\citetitle{bosi08}`                       | Uma figura machadiana (2008) |
| `\citeauthor{bosi08}`                      | (BOSI) |
| `\citeyear{bosi08}`                        | (2008) |
| `\cites{mann09}{moretti09:1, moretti09}`   | (MANN, 2009; MORETTI, 2009a,c) |
| `\apud[p.~12]{assis08}[p.~200]{bosi08}`    | (ASSIS, 2008c, p. 12 apud BOSI, 2008, p. 200) |
| `\textapud[p.~200]{assis08}[p.~12]{bosi08}`| Assis (2008, p. 200 apud BOSI, 2008, p. 12)
| `\apud[batman][]{bosi08}`                  | (BATMAN apud BOSI, 2008) |
| Assis `\cite[apud][p.~200]{bosi08}`        | Assis (apud BOSI, 2008, p. 200) |


## Entradas Comuns:

### @mvbook

Um obra que abrange múltiplos volumes:

```latex
@mvbook{assis08,
author = {Machado de Assis},
title = {Obra completa em quatro volumes},
year = {2008},
editor = {Aluizio Leite and
Ana Lima Cecilio and Heloisa Jahn},
editortype = {organizer},
edition = {2},
volumes = {4},
publisher = {Nova Fronteira},
location = {Rio de Janeiro},
series = {Biblioteca luso-brasileira.
Série brasileira},
}
```

- ASSIS, M. de. **Obra completa em quatro volumes**. Organização: Aluizio Leite, Ana Lima Cecilio e Heloisa Jahn. 2. ed. Rio de Janeiro: Nova Fronteira, 2008. 4 v. (Biblioteca luso-brasileira. Série brasileira).

### @book

Um único livro. Pode ser um dos volumes de uma obra que abrange múltiplos volumes (`@mvbook`):

```latex
@book{assis08:1,
volume = {1},
title = {Fortuna crítica/Romance},
pagetotal = {1340},
author = {Machado de Assis},
maintitle = {Obra completa em quatro volumes},
year = {2008},
editor = {Aluizio Leite and
Ana Lima Cecilio and Heloisa Jahn},
editortype = {organizer},
edition = {2},
publisher = {Nova Fronteira},
location = {Rio de Janeiro},
series = {Biblioteca luso-brasileira.
Série brasileira},
}
```

Também é possível usar o campo crossref para herdar as informações de outra entrada:

```latex
@book{assis08:1,
crossref = {assis08},
volume = {1},
title = {Fortuna crítica/Romance},
pagetotal = {1340},
}
```

- ASSIS, M. de. Fortuna crítica/Romance. In: ________. **Obra completa em** **quatro volumes**. Organização: Aluizio Leite, Ana Lima Cecilio e Heloisa Jahn. 2. ed. Rio de Janeiro: Nova Fronteira, 2008. v. 1. 1340 p. (Biblioteca luso-brasileira. Série brasileira).

###  @inbook

Uma parte de um livro que forma uma unidade independente, com seu próprio título:

```latex
@inbook{bosi08,
title = {Uma figura machadiana},
author = {Alfredo Bosi},
pages = {179-189},
volume = {1},
booktitle = {Fortuna crítica/Romance},
pagetotal = {1340},
bookauthor = {Machado de Assis},
maintitle = {Obra completa em quatro volumes},
year = {2008},
editor = {Aluizio Leite and
Ana Lima Cecilio and Heloisa Jahn},
editortype = {organizer},
edition = {2},
publisher = {Nova Fronteira},
location = {Rio de Janeiro},
series = {Biblioteca luso-brasileira.
Série brasileira},
}
```

Ou:

```latex
@inbook{bosi08,
crossref = {assis08:1},
title = {Uma figura machadiana},
author = {Alfredo Bosi},
pages = {179-189},
}
```

- BOSI, A. Uma figura machadiana. In: ASSIS, M. de. **Obra completa em quatro volumes**. Organização: Aluizio Leite, Ana Lima Cecilio e Heloisa Jahn. 2. ed. Rio de Janeiro: Nova Fronteira, 2008. v. 1, p. 179–189. (Biblioteca luso-brasileira. Série brasileira).

### @article

Um artigo científico/acadêmico:

```latex
@article{negrão14,
title = {Brazilian Portuguese as a
transatlantic language},
subtitle = {agents of linguistic contact},
author = {Esmeralda Vailati Negrão and Evani Viotti},
journal = {Interdisciplinary Journal of
Portuguese Diaspora Studies},
volume = {3},
pages = {135-154},
year = {2014},
}
```

- NEGRÃO, E. V.; VIOTTI, E. Brazilian Portuguese as a transatlantic language: agents of linguistic contact. **Interdisciplinary Journal of Portuguese Diaspora Studies**, v. 3, p. 135–154, 2014.

### @thesis

Uma dissertação de mestrado:

```latex
@thesis{eliseu84,
title = {Verbos ergativos do Português},
subtitle = {descrição e análise},
author = {André Manuel Godinho Simões Eliseu},
type = {Dissertação (Mestrado em Linguística)},
institution = {Universidade de Lisboa},
location = {Lisboa},
eventyear = {1985},
}
```

- ELISEU, A. M. G. S. **Verbos ergativos do Português**: descrição e análise. Dissertação (Mestrado em Linguística) – Universidade de Lisboa, Lisboa, 1985.

Uma tese de doutorado:

```latex
@thesis{amaral15,
title = {A alternância transitivo-intransitiva
no português brasileiro},
subtitle = {fenômenos semânticos},
author = {Luana Lopes Amaral},
type = {Tese (Doutorado em Linguística)},
institution = {Universidade Federal de Minas Gerais},
location = {Belo Horizonte},
eventyear = {2015},
}
```

- AMARAL, L. L. **A alternância transitivo-intransitiva no português brasileiro**: fenômenos semânticos. Tese (Doutorado em Linguística) – Universidade Federal de Minas Gerais, Belo Horizonte, 2015.

### @inproceedings

Trabalhos publicados em resumos ou anais de eventos:

```latex
@inproceedings{negrão13,
title = {A emergência da sintaxe do
português brasileiro},
subtitle = {absolutas, alçamento do
possuidor e passivas},
author = {Esmeralda Vailati Negrão and Evani Viotti},
eventtitle = {Encontro nacional do gt de
teoria da gramática da ANPOLL},
number = {28},
venue = {Florianópolis},
eventyear = {2013},
booktitle = {Caderno de Resumos},
publisher = {ANPOLL},
location = {Campinas},
year = {2013},
}
``` 

- NEGRÃO, E. V.; VIOTTI, E. A emergência da sintaxe do português brasileiro: absolutas, alçamento do possuidor e passivas. In: ENCONTRO NACIONAL DO
GT DE TEORIA DA GRAMÁTICA DA ANPOLL, 28., 2013, Florianópolis. **Caderno de Resumos**. Campinas: ANPOLL, 2013.

