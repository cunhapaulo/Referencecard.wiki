## Coding Comments

Header comments to separate slides in a deck:

  ```markdown
  <!-- 
  #~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#
                                [ SECTION ]
  #~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#~#
  -->

  <!-- -:-:-:-:-:-:-:-:-:-:-:-: [ SLIDE ] :-:-:-:-:-:-:-:-:-:-:-:-:- -->
  ```

## Multiple Colunas

Reference: [PANDOC on columns](https://pandoc.org/MANUAL.html#columns)

- Slide with header and two columns:

  ```markdown

  ## Header

  ::: columns
  :::: column
    
  ::::
  :::: column
    
  ::::
  :::
  ```


- Slide with header and two center-aligned columns:
  ```markdown

  ## Simple

  :::::::::::::: {.columns align=center}
  :::: column
  
  \center \Large 

  ::::
  :::: column
  
  ::::
  ::::::::::::::

- **LARGURA DA COLUNA VARIÁVEL**:  

  ```markdown
  ## Largura variável
  ## {.column width="30%"}

  ::: columns
  :::: {.column width="30%"}
    ![](img/.jpg){height="75%" width="75%"}
  ::::
  :::: {.column width="70%"}

  ::::
  :::
  ```

- **ALINHAMENTO VERTICAL**
  ```markdown
  ## Vertical alignment
  ## {.columns align=center}

  :::::::::::::: {.columns align=center}
  :::: {.column width=30%}
    ![](img/.jpg){height="75%" width="75%"}
  ::::
  :::: {.column  width="70%"}

  ::::
  :::::::::::::: 
  ```
- **TAMANHO FIXO DE COLUNA**

  ```markdown
  ## Fixed column width
  ## {.columns align=center totalwidth=8em}

  :::::::::::::: {.columns align=center totalwidth=8em}
  ::: {.column width="40%"}
  contents...
  :::
  ::: {.column width="60%" align=bottom}
  contents...
  :::
  ::::::::::::::
  ```

.
## TABELAS
> **Referência**:[Documentação do PANDOC - TABLES](https://pandoc.org/MANUAL.html#tables)

- **TABELA SIMPLES**:
  ```markdown
  | Name          |    CEP     | Address      |         Salary |
  | :------------ | :--------: | :----------- | -------------: |
  | John Kennedy  | 66.050-520 | Washington   |     $ 1.200,00 |
  | Angela Merkel | 66.050-500 | Berlin, 370  |     $ 3.500,00 |
  | Lula da Silva | 98.000-666 | São Bernardo | $ 1.900.000,00 |
  Table: Legenda da tabela.
  ```

  **Resultado**:

  | Name          |    CEP     | Address      |         Salary |
  | :------------ | :--------: | :----------- | -------------: |
  | John Kennedy  | 66.050-520 | Washington   |     $ 1.200,00 |
  | Angela Merkel | 66.050-500 | Berlin, 370  |     $ 3.500,00 |
  | Lula da Silva | 98.000-666 | São Bernardo | $ 1.900.000,00 |
  Table: Legenda da tabela.

.
- **MODELO 2**
```markdown
-------------------------------------------------------------
 Centered   Default       **Right** Left
  Header    Aligned     **Aligned** Aligned
----------- ------- --------------- -------------------------
   First    row                12.0 Example of a row that
                                    spans multiple lines.

  Second    row                 5.0 Here's another one. Note
                                    the blank line between
                                    rows.

   Third    row                 4.0 Material to think about:

                                    - Item 2

                                    - Item 3              
-------------------------------------------------------------
Table: Here's a multiline table without headers.

```

.   
- **MODELO 3**
```markdown
+---------------+---------------+--------------------+
| Fruit         | Price         | Advantages         |
+===============+===============+====================+
| Bananas       | $1.34         | a. built-in wrapper|
|               |               | b. bright color    |
+---------------+---------------+--------------------+
| Oranges       | $2.10         | a. cures scurvy    |
|               |               |       - Brazil     |
|               |               | b. origin:         |
+---------------+---------------+--------------------+
Table: Sample grid table.  
``` 
.
- **MODELO 4**
```latex
\begin{table}[ht]
\caption{Performance After Post Filtering} % title name of the table 
\centering  % centering table

\begin{tabular}{l c c rrrrrrr}    % creating 10 columns
    \hline\hline    % inserting double-line
    Audio                    & Audibility          & Decision & \multicolumn{7}{c}{Sum of Extracted Bits}
    \\ [0.5ex] \hline    % inserts single-line

    % Entering 1st row 
    & & soft & 1 & $-1$ & 1 & 1 & $-1$ & $-1$ & 1 \\[-1ex]
    \raisebox{1.5ex}{Police} & \raisebox{1.5ex}{5} & hard & 2 & $-4$ & 4 & 4 & $-2$ & $-4$ & 4 \\[1ex]

    % Entering 2nd row 
    & & soft & 1 & $-1$ & 1 & 1 & $-1$ & $-1$ & 1 \\[-1ex] \raisebox{1.5ex}{Beethoven} & \raisebox{1.5ex}{5}& hard &8 & $-8$ & 2 & 8 & $-8$ & $-8$ & 6 \\[1ex]

    % Entering 3rd row 
    & & soft & 1 & $-1$ & 1 & 1 & $-1$ & $-1$ & 1 \\[-1ex] \raisebox{1.5ex}{Metallica} & \raisebox{1.5ex}{5}& hard &4 & $-8$ & 8 & 4 & $-8$ & $-8$ & 8 \\[1ex]

    % [1ex] adds vertical space 
    \hline % inserts single-line
\end{tabular}
\label{tab:PPer}
\end{table}

```

.
## VARIÁVEIS PARA O BEAMER
> **Referência**: [Documentação do PANDOC - Variables for Beamer slides](https://pandoc.org/MANUAL.html#variables-for-beamer-slides)
> 
.
## MODIFICADORES DE APRESENTAÇÃO  
> **Referência**: [Documentação PANDOC - Frame Attributes](https://pandoc.org/MANUAL.html#frame-attributes-in-beamer)

.
- **INCREMENTAL**
  **Referência**: [Documentação do PANDOC - Incremental lists](https://pandoc.org/MANUAL.html#incremental-lists)

  ```markdown
  ## ::: incremental

  ::: incremental
  - Eat spaghetti
  - Drink wine
  :::
  ```

- **SIMPLES**
  ```markdown
  ## {.plain}
  
  .# Agradecimentos {.plain}
  ```

- **RESSALTAR**
  ```markdown
  ## {.standout}

  .# Agradecimentos {.standout}
  ```

- Marcar item para que **NÃO SEJAM NUMERADOS**:
  ```markdown
  ## {.unnumbered}

  .# Referências Bibliográficas {.unnumbered}
  ```
- Marcar o texto para **FRACIONAR** em vários slides.
  ```markdown
  ## {.allowframebreaks}

  .# Conceitos {.allowframebreaks}
  ```
- Marcadores de **MODIFICAÇÃO**:
  ```latex
  {.width="10%"}
  {.height=10%}
  {align=center}
  ```

.  
## FUNCIONALIDADES

- **LINKS**:

    ```markdown
        [Texto de referência](URL)
        Ex.: [Link para o site do Pandoc](https://www.pandoc.org)
    ```
    Resultado:
    - [Link para o site do Pandoc](https://www.pandoc.org)
.
- **IMAGENS**:

  ```markdown
    ![Texto de referência.](URL){dimensões}
    ![Este é o exemplo de hipercubo.](img/cube.png){width=10%}
  ```
  Resultado:
  ![Este é o exemplo de hipercubo.](img/cube.png)

  .

- **REFERÊNCIA BIBLIOGRÁFICA**:
  > **Referência**: [Documentação do PANDOC - Conference Papers, Published vs. Unpublished](https://pandoc.org/MANUAL.html#conference-papers-published-vs.-unpublished)
  ```markdown
    [@Kant2002, p. 22]

    @Kant2002 [p. 22]
  ```
  Resultado:
  [@Kant2002, p22]

  .
- **PLACEMENT OF THE BIBLIOGRAPHY**
If the style calls for a list of works cited, it will be placed in a div with id refs, if one exists:

  ```markdown
  ::: {#refs}

  :::
  ```
  .
- NOTA DE **RODAPÉ**:

  ```markdown
    Na Crítica da Razão Pura[^crp], escrita por Kant [...]

    [^crp]: Primeiro livro da fase crítica de Kant.
  ```

  .
- **DEFINIÇÕES** DE TERMOS:

  ```markdown
    Term 1:
    : Definition 1 text wich can span more
    than one line to complete.

    Term 2:
    : Definition 2 text wich can span more
    than one line to complete.
  ```

.
- **EQUAÇÕES** MATEMÁTICAS (SINTAXE DO LATEX):

  ```latex
  $f(x) = 2sin(x)+2cos(x)$
  $$ s_{N}(x) = \sum_{n=-N}^{N} c_{n} e^{i\frac{2\pi n x}{P}} $$
  
  ```
  Resultado:
  - Equação inserido na mesma linhas$f(x) = 2sin(x)+2cos(x)$ do texto.

  - Neste exemplo, a equação está centralizada:
    $$ s*{N}(x) = \sum*{n=-N}^{N} c\_{n} e^{i\frac{2\pi n x}{P}} $$
    $$\nabla \times \mathbf{E} =-\frac{\partial \mathbf{B}}{\partial t} \ \mathrm{and} \ \nabla \times \mathbf{H} =\mathbf{J} +\frac{\partial \mathbf{D}}{\partial t}$$
  
.
- COMANDO DE **TECLADO**: <kbd> ctrl+c </kbd>
  ```markdown
  <kbd> ctrl+c </kbd>
  ```

.
- CAIXA DE MARCAR (sybol):
```markdown
- [ ] text 1
- [x] text 2
- [ ] text 3
```
Resultado:
  - [ ] text 1
  - [x] text 2
  - [ ] text 3
