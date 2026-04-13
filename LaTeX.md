## PDF Metadata


## LaTeX Software Tools:
- [Detexify](https://detexify.kirelabs.org/classify.html): Find your symbol bydrawing it.
- Booktabs: Creating Tables in LaTeX
  - [Inserting Tables With The booktabs Package In LaTeX](https://www.youtube.com/watch?v=6BJHPo3TbHs)
  - [Creating A Professional Table in LaTeX with booktabs](https://jdhao.github.io/2019/08/27/latex_table_with_booktabs/)
  - [Better LaTeX Tables with Booktabs](https://nhigham.com/2019/11/19/better-latex-tables-with-booktabs/)

## Ferramentas LaTeX

### 1. Slides with two columns:

#### 1.1 New commands for `columns` and `column`
```latex
%-------------------------------------------------------------------
%! COLUMNS MACROS
%-------------------------------------------------------------------
\renewcommand{\(}{\begin{columns}}
\renewcommand{\)}{\end{columns}}

\newcommand{\<}[1]{\begin{column}{#1}}
\renewcommand{\>}{\end{column}}

```

**Uses**:

```latex
\(
    \<{Título 1}
      Text in column #1
    \>

    \<{título 2}
      Text in column #2
    \>
\)
```

**Instead of**:

```latex
\begin{columns}
    \begin{column}{Título 1}
      Text in column #1
    \end{column}

    \begin{column}{Título 2}
      Text in column #2      
    \end{column}
\end{columns}
```

#### 1.2 New `environment` for columns (using package `environ`)

- Pay special attention to the command `\BODY`
```latex
\RequirePackage{environ} % <--- REQUIRED FIX for the "File ended" error

% -- Column environement -----------------------------------------[NEW]

% --- 3a. Full Page Content Frame ---
% This is the standard \begin{frame} behavior in Beamer. 
% No special command needed, just use \begin{frame}.

% --- 3b. Two Column with Orange Line ---
% We use \NewEnviron to capture the body before the frame starts.
\NewEnviron{SplitFrame}[1]{%
    \begin{frame}{#1}
        \begin{columns}[T]
            % Open the left column
            \begin{column}{0.47\textwidth}
                \BODY   % Insert the content (including \nextcolumn)
            \end{column}% Close the right column (opened by \nextcolumn)
        \end{columns}
    \end{frame}
}

% The logic here is: 
% 1. SplitFrame starts the first column.
% 2. \nextcolumn closes the first, draws the line, and opens the second.
% 3. SplitFrame closes the second column (via \end{column} implicitly).
\newcommand{\nextcolumn}{%
        \end{column}
        \begin{column}{0.05\textwidth}
            \centering
            \tikz\draw[UUmidgray, line width=0.5pt] (0,0) -- (0,0.7\textheight);
        \end{column}
        \begin{column}{0.47\textwidth}%
}
```

**Exemplo de uso**:

```latex
% ----------------------------------------------------------------------------

\begin{SplitFrame}{Comparison Analysis}

    \textbf{Left Side}
    \vskip 3pt
    
      Pair figures with text using \texttt{columns}:
      \begin{itemize}
        \item Left column carries the narrative
        \item Right column holds the figure
        \item Caption is numbered automatically
      \end{itemize}

      \vskip 8pt
      Use \texttt{[T]} on \texttt{columns} to top-align both sides,
      and \texttt{\textbackslash centering} inside the figure.
    
\nextcolumn % This command inserts the orange line and switches columns
    
    \textbf{Right Side}
    \vskip 3pt
    
    Here is the text on the right side. The orange line separates these two columns perfectly.

      \begin{figure}
        \centering
        \begin{tikzpicture}[scale=0.82]
         % bars
          \foreach \x/\h/\col in {
            0.4/1.2/UUblue,
            1.1/2.4/UUblue,
            1.8/1.8/UUblue,
            2.5/2.9/UUyellow,
            3.2/2.1/UUyellow,
            3.9/3.0/UUyellow}{
            \fill[\col!80] (\x,0) rectangle (\x+0.55,\h);
          }
          % axes
          \draw[UUdarkgray, thin] (0,0) -- (4.5,0) node[right,font=\tiny\sffamily]{$x$};
          \draw[UUdarkgray, thin] (0,0) -- (0,3.2) node[above,font=\tiny\sffamily]{$y$};
          % legend
          \fill[UUblue!80]  (0.3,3.05) rectangle (0.65,3.25);
          \node[right,font=\tiny\sffamily] at (0.7,3.15) {Group A};
          \fill[UUyellow!80] (2.0,3.05) rectangle (2.35,3.25);
          \node[right,font=\tiny\sffamily] at (2.4,3.15) {Group B};
        \end{tikzpicture}
        \caption{Sample bar chart with UU colours.}
      \end{figure}
      
\end{SplitFrame}
```
### Result:
<img width="842" height="478" alt="image" src="https://github.com/user-attachments/assets/60596d8b-8e70-4290-ba00-b44d2f6bcdf9" />

```latex
%------------------------------------------------------------------------------------
% Inserts informations about the document into de PDF file
%------------------------------------------------------------------------------------
%                1       2       3         4
%  \setPDFdata{TITLE}{AUTHOR}{KEYWORDS}{SUBJECT}
%------------------------------------------------------------------------------------	
\newcommand{\setPDFdata}[4]
{
	\hypersetup{
		pdftitle={#1},
		pdfauthor={#2},
		pdfsubject={#4},
		pdfkeywords={#3},
		bookmarksnumbered,
		pdfstartview={FitH},
		colorlinks,
		citecolor=citeColor, % black,
		filecolor=black,
		linkcolor=black,
		urlcolor=linkColor,
		breaklinks=true,
	}
	
}

```

## Numbered lists ajustments

```latex
%------------------------------------------------------------------------------------
%-- Definição de parâmetros gerais para listas numeradas.
%------------------------------------------------------------------------------------
\newlength{\wideitemsep}
\setlength{\wideitemsep}{.75\itemsep}
\addtolength{\wideitemsep}{-4pt}
\let\olditem\item
\renewcommand{\item}{\setlength{\itemsep}{\wideitemsep}\olditem}

```

## Improve Latex Fonts

```latex
\usepackage[LGR, T1]{fontenc}
```


## LaTeX Workshop:
Link para a origem: [https://github.com/James-Yu/LaTeX-Workshop/wiki/Snippets#Sectioning](LaTeX-Workshop)

### Shortcuts for usual commands:
Prefix | Shortcut | Command
:--: | :--: | :--:
fontsize |   | Opens font size select
FNO | ctrl+l, ctrl+n | \textnormal{${1}}
FRM | ctrl+l, ctrl+r | \textrm{${1}}
FEM | ctrl+l, ctrl+e | \emph{${1}}
FSF |   | \textsf{${1}}
FTT | ctrl+l, ctrl+t | \texttt{${1}}
FIT | ctrl+l, ctrl+i | \textit{${1}}
FSL | ctrl+l, ctrl+s | \textsl{${1}}
FSC | ctrl+l, ctrl+c | \textsc{${1}}
FUL | ctrl+l, ctrl+u | \underline{${1}}
FUC |   | \uppercase{${1}}
FLC |   | \lowercase{${1}}
FBF | ctrl+l, ctrl+b | \textbf{${1}}
FSS | ctrl+l, ctrl+6 | \textsuperscript{${1}}
FBS | ctrl+l, ctrl+minus | \textsubscript{${1}}

## Shortcuts for usual environments:
Some environments have a dedicated snippet in the form `BXY` where `XY` are the two first letters of the environment name. The starred versions use the prefix `BSXY`.

Prefix | Environment name
:--: | :--:
BEQ | equation
BSEQ | equation*
BAL | align
BSAL | align*
BGA | gather
BSGA | gather*
BMU | multline
BSMU | multline*
BIT | itemize
BEN | enumerate
BSPL | split
BCAS | cases
BFR | frame
BFI | figure
BTA | table


## Math:

### TeX e LaTeX mode in math:

TeX commands usually used to write math (unsafe):

```latex
%
% TeX mode
%

$E^{2}=m.c$

$$E^{2}=m.c$$

%
%LaTeX mode
%

\(E^{2}=m.c\)

\[E^{2}=m.c\]
```


### Uso de parênteses maiores e do pacote 'align':

```latex
%
% Uso simples do comando \left(
%

$$
\sum_{i=1}^n i = \left(\sum_{i=1}^{n-1} i\right) + n =
\frac{(n-1)(n)}{2} + n = \frac{n(n+1)}{2}
$$

%
% Uso simples do comando environment 
% 'align' (com o uso do & para alinhar)
%

$$
\begin{align*}
y  = 1 + &  \left(  \frac{1}{x} + \frac{1}{x^2} + \frac{1}{x^3} + \ldots \right.\\
         &  \left. \quad + \frac{1}{x^{n-1}} + \frac{1}{x^n} \right)
\end{align*}
$$

%
% Uso de diferentes tipos de tamanho de parenteses 
%

$$
( \big( \Big( \bigg( \Bigg(
$$
```

Resultado:

![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/d1e6a575-bb37-4dcb-bc39-ea6c4345fefc)


## Special Characters

### Aspas em alemão:
- (abre aspas) `»` — tecla `ALT + 175`;
- (fecha aspas) `«` — tecla `ALT + 174`;

> Ex.: »Dies ist ein gutes Beispiel für die Verwendung von Anführungszeichen!«

- `‹` — tecla `ALT + 0139`;
- `›` — tecla `ALT + 0155`;

## Formatação de Tabelas

### Dividindo Celulas no LaTeX

- Origem: [Baeldung em Bucareste.](https://www.baeldung.com/cs/latex-split-table-cell)


Um dos principais problemas em tabelas ocorre com textos grandes em uma célula, os quais precisam ocupar várias linhas.
Seguem algumas sugestões de solução para os casos em questão:

### Wrapping Text in LaTeX Tables
- Origem: [Baeldung](https://www.baeldung.com/cs/latex-tables-wrap-text)

1. Exemplo de tabela com texto muito largo
 ```latex
 \documentclass[12pt]{article}
 \begin{document}
    \begin{tabular}{|l|l|}\hline
       Persian Cat & Dachsund Dog\\\hline
       A long-haired domestic cat, with a broad round head. &
       A short-legged, long-bodied, hound-type dog breed.\\\hline
    \end{tabular}
 \end{document}
 ```

Resultado: 

![image](https://user-images.githubusercontent.com/28146759/230908597-8cd4c1ff-bf07-4431-a135-46e2a1635522.png)

### É possível controlar a largura da coluna:

- `\begin{tabular}{|p{1.5in}|p{1.5in}|}\hline`

Resultado:

![image](https://user-images.githubusercontent.com/28146759/230908857-1eaa428f-419d-453b-9a37-be3c31081651.png)

### Utilizando o pacote `ragged2e`

 ```latex
 \usepackage[raggedrightboxes]{ragged2e}
 ```

Um exemplo de controle fino sobre a justificação pode ser obtido neste fragmento:

Observe:
- `\Centering{}`
- `\RaggedRight{}`
- `\RaggedLeft{}`

 ```latex
 \documentclass[12pt]{article}
 
\usepackage{ragged2e}

\begin{document}
   \begin{tabular}{|p{1.5in}|p{1.5in}|}\hline
       \Centering{Persian Cat} & \RaggedRight{Dachsund Dog}\\\hline
       \RaggedRight{A long-haired domestic cat, with a broad round head.} &
      \RaggedLeft{A short-legged, long-bodied, hound-type dog breed.}\\\hline
   \end{tabular}
\end{document}
 ```

Resultado em:

![image](https://user-images.githubusercontent.com/28146759/230909693-6e3fcb46-787f-4e4f-b7b0-af4ceca9e5b3.png)

### Quebras de linha manuais

Podem ser obtidas com o comndo `\newline`, como no exemplo abaixo:

Observe:
- `\newline`

```latex
\begin{tabular}{|p{1.5in}|p{1.5in}|}\hline 
   Persian Cat     & Dachsund Dog\\\hline
   A long-haired\newline domestic cat,\newline with a broad\newline round head. &
   A short-legged, long-bodied, hound-type dog breed.\\\hline
\end{tabular}
```
Resultando em:

![image](https://user-images.githubusercontent.com/28146759/230910431-469df2e0-c27d-4d60-9bdb-0aecb03f88cc.png)

Outro exemplo:

```latex
\begin{tabular}{|p{1.6in}|p{1.6in}|}\hline
   John Smith        &     Jane Smith\\\hline
   \RaggedRight{A seventy-three-year-old grandfather:\newline {\em loves golf}} &
   \RaggedRight{A sixty-five-year-old grandmother:\newline {\em suffers from diabetes.}}\\\hline
\end{tabular}
```

Resultado:

![image](https://user-images.githubusercontent.com/28146759/230910904-90390b6d-7c91-4b17-b955-c4cea1634ced.png)

## O ambiente `tabular*`

Características principais:

- Usado quando a largura das colunas da tabela tem de ter dimensões específicas, independentemente do texto dentro das celulas;

Exemplo:

```latex
\begin{tabular*}{5in}{@{\extracolsep{\fill}}|p{1.2in}p{1.2in}p{1.2in}|}\hline
    Persian Cat & Dachsund Dog & Holstein Cow\\\hline
    \RaggedRight{A long-haired domestic cat, with a broad round head.}&
    \RaggedRight{A short-legged, long-bodied, hound-type dog breed.}&
    \RaggedRight{A breed of large dairy cattle originating in northern Holland.}\\\hline
\end{tabular*}
```

Características principais:

- Designa a largura da tabela exatamente em 5in;
- Designa a largura de cada coluna em 1.2in;
- Designa um espaço entre colunas de 1.2in também, o que somando tudo perfaz as 5in.

![image](https://user-images.githubusercontent.com/28146759/230913062-77fe86c5-4e9c-4397-9390-b7a8835f7f66.png)

## O ambiente `tabularx`

Este ambiente permite a criação de tabelas com colunas unifomemente espaçadas que se somam à largura especificada. Ela utiliza um novo tipo de coluna chamado de `X` exatamente para esse propósito:

```latex
\usepackage{ragged2e}
\usepackage{tabularx}

\begin{document}

\begin{tabularx}{5in}{|X|X|X|}\hline
    Persian Cat & Dachsund Dog & Holstein Cow\\\hline
    \RaggedRight{A long-haired domestic cat, with a broad round head.}&
    \RaggedRight{A short-legged, long-bodied, hound-type dog breed.}&
    \RaggedRight{A breed of large dairy cattle originating in northern Holland.}\\\hline
\end{tabularx}

\end{document}
```

Resultado:

![image](https://user-images.githubusercontent.com/28146759/230913705-ee2f46e9-ce64-49ab-9e64-d1cf431aea70.png)




## Pacotes importantes:

### Pgfplots:
- [How I make beautiful GRAPHS and PLOTS using LaTeX](https://www.youtube.com/watch?v=5jmIHOWpEg0&t=31s)

### paragraph spacing

```latex
\setlength{\parindent}{horizontal len}
\setlength{\parskip}{vertical len}

```
### Setas com texto sobre e sob

```latex
\usepackage{amsmath}

**$1857$** $\xRightarrow[\text{anos}]{\text{100}}$ **$1957$** $\xrightarrow[\text{anos}]{\text{100}}$ **$2057$**
```
**$1857$** $\xRightarrow[\text{anos}]{\text{100}}$ **$1957$** $\xrightarrow[\text{anos}]{\text{100}}$ **$2057$**

Uma tabela com mais exemplos pode ser encontrada em:

- https://www.ptep-online.com/ctan/symbols.pdf;
- https://math.uoregon.edu/wp-content/uploads/2014/12/compsymb-1qyb3zd.pdf.

![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/ed749e19-ca59-4111-8314-cdb0e0f8e475)

## Comandos usuais:

### Referência no footnote

Neste caso, a referência completa é inserida no rodapé.

- `\footciteref{Thompson1998}`

Resultado: 

![image](https://user-images.githubusercontent.com/28146759/230481711-a3d555b3-ce3e-4d50-a8bc-33a12ab281ab.png)

### Apud

**`Apud`** é um termo latino que significa **"citado por"**. É usado quando um fragmento de texto de uma obra é citada por um documento sob pesquisa, e não é possível acessar a obra original. Neste caso, cita-se a obra como tendo sido citada pelo autor do documento. Por exemplo:

> No livro **Educação e Emancipação**, Adorno cita o texto "O que é o Iluminismo" de Kant que não está disponível em português e nem acessível. Neste caso cita-se Kant, citado por Adorno. Assim utiliza-se um dos dois comandos:
> - `\apud[p.~2--3]{Kant1784}{Adorno2020}`
> - `\apudonline[p.~2--3]{Kant1784}{Adorno2020}`

```latex
   Adorno, em sua obra, cita Kant\footciteref{Kant1784} ao dizer que ``AUFKLÄRUNG ist der Ausgang des 
   Menschen aus seiner selbstverschuldeten Unmündigkeit.'' \apud[p.~2--3]{Kant1784}{Adorno2020}.

   Como afirma \apudonline[p.~2--3]{Kant1784}{Adorno2020} ``AUFKLÄRUNG ist der Ausgang des Menschen aus 
   seiner selbstverschuldeten Unmündigkeit.''
```

Resultado:

![image](https://user-images.githubusercontent.com/28146759/230495187-612cfdfc-a16c-4496-8b55-76461d76ccc2.png)


## Caixa com texto e um frame ao redor (citação)

```latex

%------------------------------------------------------------------------------------
% Inserts a highlight graybox to feature some information with a title
%------------------------------------------------------------------------------------
%                1     2
%  \highlight{TITLE}{TEXT}
%------------------------------------------------------------------------------------	

    \usepackage{contour}
    \usepackage{ulem}
    
    \renewcommand{\ULdepth}{1.8pt}
    \contourlength{0.8pt}
    
    \newcommand{\myuline}[1]{%
        \uline{\phantom{#1}}%
        \llap{\contour{white}{#1}}%
    }
    
    \newcommand{\highlight}[2]{
        %define here the required width of the highlight box
        \def \boxwidth {\textwidth} %{.85\textwidth}
        \begin{center}
            \noindent
            \parbox{\boxwidth}{%
                    \begin{shaded}
                        %\rule{\textwidth}{0.4pt}
                        $\triangleright$ \textbf{\sffamily #1}:\nl
                        %\rule[3mm]{\textwidth}{0.4pt}
                        \begin{center}
                        \begin{minipage}{.9\textwidth}
                            {\sffamily #2}
                        \end{minipage}
                        \end{center}
                    \end{shaded}
            }            
        \end{center}
    }

    
```

### Result

```latex
    \highlight{Trecho da CRP \cite[p.~72 ou KPV p.~47]{Kant2017}}{Porém, algo 
               diferente e totalmente paradoxal entra no lugar dessa dedução 
               do princípio moral, buscada inutilmente, }
```

Result:
![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/2285fa07-ccfc-478a-8527-8a8d81f08e2e)



### Mode #1:

```latex
\global\mdfdefinestyle{comentarios}{% 
	linecolor=white,%
	linewidth=1pt,% 
	backgroundcolor=black!8!white,%
	innerleftmargin=50,innerrightmargin=50,%
	innertopmargin=30,innerbottommargin=20,%
	leftmargin=0.5cm,%
	rightmargin=0.5cm
}

\def \destaque#1#2{
	\begin{center}
		\begin{minipage}{0.9\textwidth}
			\begin{mdframed}[style=comentarios]
				\begin{center}
					{
						\begin{spacing}{0.9}
							\large \textrm{``#1''}
						\end{spacing}
					}
					\vspace{1.5mm}
					% \begin{flushright}
					{\footnotesize #2}
					% \end{flushright}
				\end{center}
			\end{mdframed}
		\end{minipage}
	\end{center}
	\vspace{2mm}
}
```

Ou então, sem centralização:

```latex
\def \destaqueSimples#1#2{
	\vspace{2mm}
	\begin{center}
		\begin{minipage}{0.8\textwidth}
			\begin{mdframed}[style=comentarios]
				{
					\begin{spacing}{0.9}
						\large \textrm{``#1''}
					\end{spacing}
				}
				% \vspace{1mm}
				\begin{center}
					% \begin{flushright}
					{\footnotesize #2}
					% \end{flushright}
				\end{center}
			\end{mdframed}
		\end{minipage}
	\end{center}
	\vspace{2mm}
}
```

Resultado:

![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/78280f54-4599-4b16-a857-a8bafff16959)




```latex

\usepackage{framed}

\newcommand{\ficha}[1]{
\begin{framed}
\noindent #1
\end{framed}
}

% ---------------------------------------------------------------------------
% Fichamento Capítulo 1
% ---------------------------------------------------------------------------
\ficha{
SILVEIRA, Cláudia Regina. Capítulo 1 - Pesquisa, Ciência e
Conhecimento Científico. In:~\textbf{Metodologia da Pesquisa}. 2.~ed. Florianópolis: Publicações do IF-SC, 2011.}
}

```
![image](https://user-images.githubusercontent.com/28146759/225490387-73127e4e-0445-492f-a985-f3c7ae128b40.png)

### Ficha Bibliográfica

```latex
% ----------------------------------------------
%
% ----------------------------------------------
\def \cardlmargin {8mm}
\def \cardwidth   {.9\textwidth}
\def \cardvspace  {3mm}
\newcommand{\ficha}[7]{
\begin{center}
    %\singlespacing
    \begin{tabular}{| p{16cm} |}
        \hline
        \textbf{\textsf{ASSUNTO:}} \ #1 \\ \hline
        \textbf{\textsf{TEMA:}} \ #2  \hfill \textbf{\textsf{PÁGINA(S):}} #3\\ \hline
		\textbf{\textsf{REFERÊNCIA DA OBRA PESQUISADA:}} \ #4 %\newline 
            % \hspace{\cardlmargin}
            % \begin{minipage}{\cardwidth}
            % \singlespacing
            % #4 
            % \end{minipage}
        \vspace{\cardvspace}\\ \hline
		\vspace{-2mm}
        \textbf{\textsf{RESUMO:}} \\
		\vspace{-6mm}
            \hspace{\cardlmargin}
            \begin{minipage}{\cardwidth}
                \singlespacing
                #5
                \end{minipage} 
        \\ \\ %\hline
        \textbf{\textsf{COMENTÁRIOS E CRÍTICAS:}} \\ 
		\vspace{-6mm}
            \hspace{\cardlmargin}
            \begin{minipage}{\cardwidth}
                \singlespacing
                #6
                \end{minipage}        
        \\ \\ %\hline
        \textbf{\textsf{CITAÇÕES:}} \\ 
		\vspace{-6mm}
            \hspace{\cardlmargin}
            \begin{minipage}{\cardwidth}
                \singlespacing
                #7
                \end{minipage}
        \\ \\ \hline  
    \end{tabular} 
\end{center}    
}

%============================================================================
%       ___                     ___           ___           ___     
%      /  /\      ___          /  /\         /__/\         /  /\    
%     /  /:/_    /  /\        /  /:/         \  \:\       /  /::\   
%    /  /:/ /\  /  /:/       /  /:/           \__\:\     /  /:/\:\  
%   /  /:/ /:/ /__/::\      /  /:/  ___   ___ /  /::\   /  /:/~/::\ 
%  /__/:/ /:/  \__\/\:\__  /__/:/  /  /\ /__/\  /:/\:\ /__/:/ /:/\:\
%  \  \:\/:/      \  \:\/\ \  \:\ /  /:/ \  \:\/:/__\/ \  \:\/:/__\/
%   \  \::/        \__\::/  \  \:\  /:/   \  \::/       \  \::/     
%    \  \:\        /__/:/    \  \:\/:/     \  \:\        \  \:\     
%     \  \:\       \__\/      \  \::/       \  \:\        \  \:\    
%      \__\/                   \__\/         \__\/         \__\/    
%
%============================================================================
\ficha
{} % ASSUNTO
% TEMA
{} 
% PAGINA
{} 
% REFERÊNCIA DA OBRA
{} 
% RESUMO
{} 
% COMENTARIOS E CRITICAS
{} 
% CITACOES
{}
```

![image](https://user-images.githubusercontent.com/28146759/229544908-73ef6942-fba7-4240-939d-b7005ec172c7.png)


### Todos os caracteres em maiúsculo:

- `\MakeUppercase`


## Ampliando o LaTeX:

### Acessar o arquivo BibTeX do Mendeley:

- `\bibliography{C:/Users/paulo.cunha/OneDrive/__MARKDOWN/bibtex/library.bib}{}`


### Lista ordenada inline:
```latex
\begin{enumerate*}[label=(\roman*)]
    \item as \textit{representações coletivas}
    \item \textit{ritos} e \textit{práticas cerimoniais} 
    \item a característica εκκλεσια (ekklesia){coletividade}.
\end{enumerate*}
```

```latex
  \begin{enumerate}[label=\Alph*.]
        \item \textbf{Formatação:} A4; 12pt; margens esq.+sup.: 3cm; margens dir.+inf.: 2cm; espaçamento 1,5; citação longa (> 3 linhas): margem de 4cm, 10pt, itálico e alinhado à esquerda. 
        \item \textbf{Elementos Pré-textuais:} Capa; Folha de Rosto; Sumário.
        \item \textbf{Elementos Textuais:}
            \begin{enumerate}[label=\arabic*]
                \item \textbf{INTRODUÇÃO} (p.~91)
                    \begin{enumerate}[label*=.\arabic*]
                        \item Justificativa (p.~92)
                        \item Definição do Problema
                        \item Objetivo Geral
                        \item Objetivos Específicos
                    \end{enumerate}
                \item \textbf{REVISÃO DE LITERATURA}
                \item \textbf{METODOLOGIA}
                \item \textbf{RECURSOS UTILIZADOS}
                    \begin{enumerate}[label*=.\arabic*]
                        \item Recursos Humanos
                        \item Recursos Materiais
                        \item Recursos Financeiros
                    \end{enumerate}
                \item \textbf{CRONOGRAMA DE UTILIZAÇÃO} (p.~93)
                \item \textbf{RESULTADOS ESPERADOS}
                \item \textbf{REFERÊNCIAS}
                \item \textbf{ANEXOS} (se houver)
            \end{enumerate}
    \end{enumerate}
```
Resultado:

![image](https://user-images.githubusercontent.com/28146759/230179603-071c3d8b-160e-4755-963b-314ffe8a7029.png)

### Importante observar os parâmetros de configuração:
- `\begin{enumerate}[label=\arabic*]`    % Especifica o tipo de numeração;
- `\begin{enumerate*}[label*=.\arabic*]` % Segue o padrão de numeração do nível anterior, mantendo tudo na mesma linha;
- `\begin{enumerate}[label*=.\arabic*]`  % Segue o padrão de numeração do nível anterior.

## TABELAS

Criar uma tabela na vertical usando `\begin{landscape}` e `\end{landscape}`:

```latex
\begin{landscape}
    
% Table generated by Excel2LaTeX from sheet 'Planilha1 (2)'
\begin{table}[htbp]
    \centering
    \caption{Modelos de referência de documentos para trabalhos acadêmicos.}
      \begin{tabular}{p{5em}p{17em}p{17em}p{8em}p{8em}}
      \toprule
      \textbf{Tipo} & \textbf{Modelo} & \textbf{Exemplo} & \textbf{Citação Direta} & \textbf{Citação Indireta} \\
      \midrule
      \textbf{Livros} & ÚLTIMO NOME, Primeiro nome do autor. Título. Tradução: Primeiro nome Último nome.  Número .ed. Local de publicação: Editora, ano de publicação. (Série). & KANT, Immanuel. Metafísica dos Costumes. Tradução: Bruno Nadai; Diego Kosbiau; Monique Hulshof. 1. ed. Petrópolis, RJ: Editora Vozes, 2003. (Pensamento Humano). & " ... " (KANT, 2003, p. 43) & Segundo Kant (2003, p. 43) \\
      \midrule
      \textbf{Capítulo\newline{} de Livro} & ÚLTIMO NOME, Primeiro Nome do autor do capítulo. Título do capítulo. In: ÚLTIMO NOME, Primeiro nome do autor. Título da obra. Local de publicação: Editora, ano de publicação.p.(página inicial do capítulo)- (página final do capítulo). & CHAUÍ, Marilena. Aristóteles: A Filosofia como Totalidade do Saber. In: INTRODUÇÃO À HISTÓRIA DA FILOSOFIA. 2. ed. São Paulo: Companhia das Letras, 2002. v. 1, p. 328–380. & " ... " (CHAUÍ, 2002, p. 54) & Segundo Chauí (2003, p. 43) \\
      \midrule
      \textbf{Autor\newline{}Entidade} & NOME DA ENTIDADE POR EXTENSO. Título. Local de publicação, ano de publicação. & ASSOCIAÇÃO BRASILEIRA DE MARKETING DIRETO. Anuário brasileiro de marketing direto. São Paulo, 2010. Disponível em: https:integrada.minhabiblioteca.com.br/\#/books/ 9788522477289. Acesso em: 12 set. 2016. & "[...] riqueza jamais vivida." (ASSOCIAÇÃO BRASILEIRA DE MARKETING DIRETO, 2010, p. 82). & De acordo com a Associação Brasileira de Marketing Direto (2010, p. 82) [ ] no Brasil. \\
      \midrule
      \textbf{Artigo \newline{}de Revista} & ÚLTIMO NOME, Primeiro nome do autor do artigo. Título do artigo. Título da Revista, local de publicação, volume do exemplar, número do exemplar, p. (página inicial e final do artigo), mês, ano de publicação. Disponível em: link. Acesso em: data de acesso. & AMARAL, Sueli Angélica do. Marketing da informação: abordagem inovadora para entender o mercado e o negócio da informação. Ciência da Informação, Brasília, v. 40, n. 1, p. 85-98, jan./abr. 2011. Disponível em: http:www.scielo.br/scielo.php?script=sci\_arttext\&pid=S0100-19652011000100007. Acesso em: 20 jan. 2016. & \multicolumn{1}{l}{} & \multicolumn{1}{l}{} \\
      \bottomrule
      \end{tabular}%
    \label{tab:addlabel}%
  \end{table}%
  
\end{landscape} 
```
Resultado:

![image](https://user-images.githubusercontent.com/28146759/230458639-7609456e-686c-42f0-85b6-a0557eb8f01c.png)



### Escrever novos comandos:

- `\newcommand{\NAME}[NUMBER] { COMMANDS }`


### Símbolo de desvio (Donald Knuth):

|     Command     |     Symbol       |
|:--------------- | :--------------: |
|   - `\dband`, <br> - `\textdbend` | ![](https://upload.wikimedia.org/wikipedia/commons/thumb/0/0b/Knuth%27s_dangerous_bend_symbol.svg/90px-Knuth%27s_dangerous_bend_symbol.svg.png?20120422203721)|


  ```latex
  \usepackage{manfnt}
  \usepackage{array}

  \newcommand{\dnote}[1]{%
    % \noindent % I guess this is intended...
    \begin{tabular}{@{}m{0.13\textwidth}@{}m{0.87\textwidth}@{}}%
        \huge\textdbend &#1%
    \end{tabular}%
    \par % ... and this too.
   }
  ```

### Definições:
  ```latex
  \def \askesis {\textit{áskesis}\xspace}
  ```
### Definições de cores:
  ```latex
    % Colors
    \colorlet{darkgreen}{green!50!black}
    \colorlet{lightgreen}{green!80!black}
    \colorlet{darkred}{red!90!black}
    \colorlet{lightred}{red!80!black}
  ```

## Escrever em mais de um idioma (`Multilingual text`)
```latex
%--------------------------------------------------
% IMPORTANTE: Para usar caracteres estrangeiros 
%             use o PDFLATEX e não o XELATEX
%--------------------------------------------------
\usepackage[english, german, greek, main=brazilian]{babel}
\babelprovide[import]{greek}	   % To write in foreing languages (like greek)
\usepackage[LGR, T1]{fontenc}
\usepackage{alphabeta}
\babelprovide[import]{greek}
%--------------------------------------------------

% Uso no corpo do texto:
\foreignlanguage{greek}{αλέθεια}

% macros criadas para simplificar:
\newcommand{\grego}[2] {\foreignlanguage{greek}{#1}, \textit{#2}\xspace }
\def \aleteia     {\grego{αλέθεια}{alétheia}}
```
## Duas figuras em uma mesma linha
```latex
\begin{figure}[h]
\begin{subfigure}[b]{0.385\textwidth}
      \centering
      \includegraphics[width=5cm]{./img/tetraktys.jpg}
      $1+2+3+4=10$
      \caption{Exemplo de tetraktys.} \label{fig:1a}
\end{subfigure}
\begin{subfigure}[b]{0.615\textwidth}
      \centering
      \includegraphics[width=8cm]{./img/tetraktys_geometria.png}
      \caption{Geração a partir da unidade.} \label{fig:1b}
\end{subfigure}
\caption{Representações pitagoricas geometrico-numericas das quantidades.}
\label{fig:1}
\end{figure}
```
Resultado:

![image](https://user-images.githubusercontent.com/28146759/174351910-3f46df1d-f96e-40e5-86cb-cfe672d395c0.png)


## Comandos importantes
- `\xspace` acrescenta, de forma inteligente, espaços ao final de um texto definido através de um `\def`.
- `\def \name {definition}`

## Argumentos no Cabeçalho YAML

- `aspectratio=169:` muda a razão de proporção.
- `header-includes: |` usado para inserir pacotes.

## Diagrama
```latex
\begin{figure}[h]
	$$
		\text{Filosofia}
		\begin{cases}
			{\text{Teoria da Ciência}}
			\begin{cases}
				{\text{Formal: \textit{Lógica}}} \\ \\
				{\text{Material: \textbf{\color{blue} \textit{Teoria do Conhecimento}}}}
				\begin{cases}
					{\text{\textit{Geral}}}    \\
					{\text{\textit{Especial}}} \\
				\end{cases}        \\
			\end{cases} \\ \\

			{\text{Teoria dos Valores}}
			\begin{cases}
				{\text{Éticos}: \textit{Ética}}                     \\
				{\text{Estéticos}: \textit{Estética}}               \\
				{\text{Religiosos}: \textit{Filosofia da Religião}} \\
			\end{cases} \\ \\

			{\text{Concepção do Universo}}
			\begin{cases}
				{\text{Metafísica}}
				\begin{cases}
					{\text{\textit{Metafísica da Natureza}}} \\
					{\text{\textit{Metafísica do Espírito}}} \\
				\end{cases} \\ \\
				{\text{\textit{Teoria} do Universo}}
				\begin{cases}
					{Deus}         \\
					{Liberdade}    \\
					{Imortalidade} \\
				\end{cases} \\
			\end{cases} \\
		\end{cases}
	$$
	\\
	\caption{Divisão da Filosofia segundo \citeonline{Hessen1980}.}
	\label{fig::filosofia}
\end{figure}
```
Resultado:

![image](https://user-images.githubusercontent.com/28146759/174417375-264886ac-718d-4818-bcc8-1b10f6d61117.png)



## CÓDIGO LATEX NO TEXTO MARKDOWN:

1. Inserir no cabeçalho YAML a sessão para incluir no cabeçalho **header-includes**:

    ``` latex
    ---
    # YAML Header
    #
    header-includes: |
        \usepackage{tikz,pgfplots}
    ---
    ```
2. Inserir o **código LaTeX** no texto **Markdown**:

   ```latex
   \begin{center}
       \begin{tikzpicture}[->,>=stealth',shorten >=1pt,auto,node distance=3.5cm,
       thick,main node/.style={circle,fill=blue!20,draw,font=\sffamily\Large\bfseries}]

       \node[main node] (1) {1};
       \node[main node] (2) [below left of=1] {2};

       (8) edge node [left] {0.2} (7)
           edge [loop right] node {0.6} (8)
           edge [bend right] node[right] {0.2} (5);

   \end{tikzpicture}
   \end{center}
   ```

## LaTeX Fonts

### Source Sans Pro

```latex
\usepackage[default]{sourcesanspro}
```

Resultado: |
:---: |
![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/53ee0f40-27f9-478e-aab6-783e7f29de2e)|


### Times New Roman

```latex
\usepackage{newtxtext}       % 
\usepackage[varvw]{newtxmath}       % selects Times Roman as basic font
```

### TEX Gyre Pagella

Link: [Font Catalog](https://tug.org/FontCatalogue/texgyrepagella/)

The `TEX Gyre Pagella` family of fonts is based on the [URW Palladio](https://tug.org/FontCatalogue/urwpalladio/) family, but heavily extended. Math support is available in OpenType format.

![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/23979e6e-16ea-412e-a3e3-70da4593b677)
![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/aeae52c0-c9bd-4af0-916b-7e0442ea92be)



### Fonte True Type »Source Sans Pro«

Fonte muito especial semelhante ao arial:

- `\usepackage[default]{sourcesanspro}`

### Outros Estilos de Fonte:

```latex
%-- FONT SELECTION:   ----------------------------------------------------------------
 \usepackage{tgpagella}             %-- FONT SELECTION:   
 \usepackage[default]{sourcesanspro}
 \usepackage{xspace}                %--Times New Roman
 \usepackage{mathpazo}              %--Times New Roman
 \usepackage{palatino}              %--Times New Roman
 \usepackage{libertine}             %--
%--
%--  Best:
%--        libertine, mathpazo, kpfonts, palatino,
%--         mathptmx (from Times Roman)
%--
%--  Others:
%--       stix, arial, tgpagella, newcent, bookman, 
%--       fourier, fouriernc, avantgarde, chancery, 
%--       helvet, ncs, times, beraserif, tgschola, 
%--       cmbright, utopia
%-- 
%-- FONT SELECTION:   ----------------------------------------------------------------
```

### Estilos de Fontes:

Command | Output
-- | --
\tiny |  
\scriptsize |  
\footnotesize |  
\small |  
\normalsize |  
\large |  
\Large |  
\LARGE |  
\huge |  
\Huge |  

![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/93052825-47c7-4195-880a-d62482a617a2)

- **XeLaTeX command to use fonts**:
  ```latex
  \setmainfont[Ligatures=TeX]{Linux Libertine O}
  ```
- **Localização**: 
  - `C:\Program Files (x86)\TeXmacs\fonts\truetype`
  - `C:\Users\paulo.cunha.TJ.PA.GOV.BR\AppData\Local\Microsoft\Windows\Fonts`
  - `C:\Users\paulo.cunha.TJ.PA.GOV.BR\AppData\Roaming\MiKTeX\fonts\opentype`
  - `C:\Users\paulo.cunha.TJ.PA.GOV.BR\OneDrive\_LaTeX\_TYPEFACES\`
.
- **Antiqua**
.
- **Palatino**
.
- **Charter**
  ``` latex
  \usefonttheme{serif} % change font to allow \textbf{}
  \usepackage{charter} % Nicer fonts
  ```
.
- **Fira** 
  > Uso: (`Metropolis`)
  > - Fonte utilizada no estilo [METROPOLIS](https://github.com/matze/mtheme). Está disponível na forma de um um _package_ do LaTeX, sob o nome `Fira` em `\Fonts\Outline fonts`no MiKTeX.

.
- **Flama** 
  > Uso: (`HSRM`) 
  > - Fonte utilizada pelo estilo [HSRM`(Hochschule RheinMain)` ](https://github.com/benjamin-weiss/hsrmbeamertheme) para slides `Beamer`, criado por _Benjamin Weiss_.
  > - Download: [Font Geek](https://fontsgeek.com/flama-font?ref=readme).

.
- **Biolinum** e **Libertine** 
  > Uso: (`ACM`)
  > - Fonte utilizada nos modelos de artigos da `ACM`.
  > - Download: [Font Squirrel - Biolinum](https://www.fontsquirrel.com/fonts/linux-biolinum)  e [DaFont - Libertine](https://www.dafont.com/pt/linux-libertine.font?text=Haskell+is+a+Functional+Programming+Language)
  > - [Site da ACM](https://www.acm.org/publications/taps/accepted-latex-packages)

.
- **Linux Libertine O**
  ``` latex
  \setmainfont[Ligatures=TeX]{Linux Libertine O}
  ```
.
## ESTILOS E THEMAS IMPORTANTES
- **EISVOGEL**
    Template para documentos
    Site: https://github.com/Wandmalfarbe/pandoc-latex-template
- **Metropolis** 
    Site: [https://github.com/matze/mtheme](https://github.com/matze/mtheme)
- **HSRM** 
Site da universidade: [https://www.hs-rm.de](https://www.hs-rm.de/de/hochschule/personen/hofmann-karl-heinrich/service-latex/beamer-latex)
    Site: [Hochschule RheinMain Beamer Thema](https://github.com/benjamin-weiss/hsrmbeamertheme)

.
## CONTRIBUIÇÕES INTERESSANTES

- Impressão na forma de _handout_
  ``` latex
    $if(handout)$
    \usepackage{pgfpages}
    %\pgfpagesuselayout{2 on 1}[a4paper,border shrink=3mm]
    \pgfpagesuselayout{4 on 1}[a4paper,border shrink=4mm,landscape]
    $endif$
  ```
- Estilos de Fontes para o LaTeX
  > \usepackage[tt=false]{**antiqua**}
  > \usepackage[tt=false]{**palatino}**
  > \usepackage[tt=false]{**libertine**}

- Penn State University

    ```latex
    \definecolor{mpigreen}{HTML}{007977}
    \setbeamercolor{frametitle}{bg=mpigreen}
    ```

- Código **LaTeX** para diferenciar números menores que 10:
  ``` latex  
  \def\artnum#1{\ifnum#1<10 #1º\else #1\fi}

  \artnum{12}

  \newcommand{\arti}[2][]{(art.~\bold{\artnum{#2}}#1)}
  \newcommand{\artii}[3][]{(art.~\bold{\artnum{#2}},~\bold{#3}#1)}
  \newcommand{\artiii}[4][]{(art.~\bold{\artnum{#2}},~\bold{#3}~``\bold{#4}''#1)}
  ```

- Numeração diferente nos Anexos (Appendix) em LaTeX
  ```latex
  <!-- 
  ******************************** A P E N D I C E S ******************************** 
  \renewcommand{\thesection}{\arabic{section}}
  -->

  \appendix

  \newcounter{iSECTION}
  \newcounter{iSUBSECTION}
  \newcounter{iSUBSUBSECTION}

  \def \beginNewChapter{\beginNewSection}
  \def \beginNewSection{\setcounter{iSECTION}{0}}
  \def \beginNewSubsection{\setcounter{iSUBSECTION}{0}}
  \def \beginNewSubsubsection{\setcounter{iSUBSUBSECTION}{0}}


  \renewcommand{\thechapter}{\Alph{chapter}}

  \renewcommand{\section}[1]{
          \refstepcounter{iSECTION}
          \beginNewSubsection
          \vspace{.75cm}
          \textbf{\Large{\theiSECTION \hspace{.1cm} #1}}
          \vspace{.4cm}}

  \renewcommand{\subsection}[1]{
          \refstepcounter{iSUBSECTION}
          \beginNewSubsubsection
          \textbf{\theiSECTION.\theiSUBSECTION} \hspace{.1cm} #1}

  \renewcommand{\subsubsection}[1]{
          \refstepcounter{iSUBSUBSECTION}
          \begin{quote}
          \textbf{\theiSECTION.\theiSUBSECTION.\theiSUBSUBSECTION} \hspace{.1cm} #1
          \end{quote}
  }

  ```


- Resolving the problem with {.standout} slides corrupting the following ones **(Metropolis)**:
  ```markdown
  header-includes: 
      - \usepackage[portuges]{babel}
      # - \usepackage[tt=false]{antiqua}
      # - \usepackage[tt=false]{palatino}
      # - \usepackage[tt=false]{libertine}
      # - \usepackage{multicol}
      # - \usepackage{tabularx}
      # - \usepackage{array}
      # - \usepackage{longtable}
      - '\usetheme{metropolis}'
      - '\makeatletter'
      - '\beamer@ignorenonframefalse'
      - '\makeatother'
  
  ```

-  Usar fontes do modelo **ACM**
   ```latex
      \usepackage{tikz,pgfplots}
      \usepackage[T1]{fontenc} 
      \usepackage[tt=false]{libertine} 
      \setmonofont{inconsolata} 
      \usepackage[varqu]{zi4} 
      \usepackage[libertine]{newtxmath}
    ```
  
  - Modificações feitas por Paulo Cunha:
  
    ``` latex
    %---- begin(paulo.cunha)------------------------------------------------

    %---------------------------------------------------------------------
    % Colors
    %---------------------------------------------------------------------
    \definecolor{red}{rgb}{0.75,0.10,0.20}
    \definecolor{red2}{RGB}{150,0,0}
    \definecolor{blue}{rgb}{0.00,0.25,0.71}
    \definecolor{blue2}{RGB}{36, 25, 200}
    \definecolor{orange}{RGB}{255, 69, 0}
    \definecolor{orange2}{RGB}{255, 94, 14}
    \definecolor{black}{RGB}{100, 100, 100}

    \newcommand{\laranja}[1]{\textcolor{orange}{#1}}
    \newcommand{\azul}[1]{\textcolor{blue2}{#1}}
    \newcommand{\vermelho}[1]{\textcolor{red2}{#1}}
    \newcommand{\negro}[1]{\textcolor{black}{#1}}

    %---------------------------------------------------------------------
    % Markers \sout and \emph
    %---------------------------------------------------------------------
    %\setbeamerfont{negrito}{family=\Medium}
    %\renewcommand{\textbf}[1]{{\usebeamerfont{negrito}\negro{#1}}}
    \renewcommand{\textbf}[1]{{\Medium \negro{#1}}}
    \renewcommand{\emph}[1]{\laranja{#1}}

    \newcommand{\sout}[1]{\azul{#1}}
    \newcommand{\tightlist}{}

    \setbeamercolor{progress bar}{fg=orange,bg=orange2}

    $if(handout)$
    \usepackage{pgfpages}
    %\pgfpagesuselayout{2 on 1}[a4paper,border shrink=3mm]
    \pgfpagesuselayout{4 on 1}[a4paper,border shrink=4mm,landscape]
    $endif$

    %---- end(paulo.cunha)-------------------------------------------
    ```

## Page

![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/348b14b0-5d88-4374-9b4e-bafb5af04509)
