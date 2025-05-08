## Dicas

### Figuras

Inserir figuras com legenda e com tamanho bem definido.

```markdown
![Exemplo de legenda para a  figura](./_assests/cover.jpg){height=200}
```

### Boxes

Inserir uma caixa de Nota.

```markdown
::: {.callout-note}
Este é um exemplo de caixa de Nota em um documento gerado pelo Quatro.
:::
```

#### Exemplos:

| HTML |  PDF | 
| :--: | :--: |
| ![image](https://github.com/user-attachments/assets/b788b33f-541a-4fb8-9890-09683ca12c51) | ![image](https://github.com/user-attachments/assets/9b73b3d2-af59-4208-a4bf-516220f59e2d) |

### Colunas

#### Exemplo 1:
[Link para o código](https://github.com/mine-cetinkaya-rundel/tidyperspective/blob/main/talks/dagstat-2022.qmd)

```markdown
## setting the scene

::: columns
::: {.column width="50%" style="text-align: center;"}
![](images/icons8-code-64.png)

**Assumption 1:**

Teach authentic tools
:::

::: {.column width="50%" style="text-align: center;"}
![](images/icons8-code-R-64.png)

**Assumption 2:**

Teach R as the authentic tool
:::
:::

```

#### Resultado:
[Link para os slides](https://mine-cetinkaya-rundel.github.io/tidyperspective/talks/dagstat-2022.html#/setting-the-scene)

| ![image](https://github.com/user-attachments/assets/74156bfb-be58-4f80-a6da-e4d66fc4b4a0)|
|---- |

#### Exemplo 2
[Link para o código](https://github.com/mine-cetinkaya-rundel/tidyperspective/blob/main/talks/dagstat-2022.qmd)

```markdown
## tidyverse

::: columns
::: {.column width="80%"}
-   meta R package that loads eight core packages when invoked and also bundles numerous other packages upon installation
-   tidyverse packages share a design philosophy, common grammar, and data structures
:::

::: {.column width="20%"}
![](images/tidyverse.png){fig-align="center"}
:::
:::

![](images/data-science.png){fig-align="center"}
```

#### Resultado:
[Link para os slides](https://mine-cetinkaya-rundel.github.io/tidyperspective/talks/dagstat-2022.html#/tidyverse)

| ![image](https://github.com/user-attachments/assets/0b29b7b6-ef31-4663-ae94-fe8caf24dfb9) |
| ---- |
