## 1. Configurar o VSCode para usar `ctrl+shift+B`

Para executar esse comando no VS Code usando o atalho <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd>, você precisa configurar uma tarefa padrão de compilação (Default Build Task) no arquivo tasks.json.
Abaixo está o passo a passo completo para configurar e tornar o comando dinâmico para qualquer arquivo Markdown que você estiver editando.

Passo a passo para configurar o arquivo **tasks.json**

1. Abra a Paleta de Comandos: Pressione `Ctrl+Shift+P` no VS Code.
2. Crie o arquivo de tarefas: Digite `Tasks: Configure Default Build Task` e pressione Enter.
3. Escolha o modelo: Selecione `Create tasks.json file from template` e, em seguida, escolha `Others`.
4. Cole a configuração: Substitua todo o conteúdo do arquivo `.vscode/tasks.json` gerado pelo código abaixo e salve.


```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "Compilar Markdown para PDF com Pandoc",
            "type": "shell",
            "command": "pandoc",
            "args": [
                "${file}",
                "-o",
                "${fileDirname}/${fileBasenameNoExtension}.pdf",
                "--pdf-engine=pdflatex",
                // "-V",
                // "documentclass=article",
                // "-V",
                // "papersize=a4",
                // "-V",
                // "fontsize=11pt",
                // "-V",
                // "geometry:margin=3.0cm",
                // "-V",
                // "lang=pt-BR",
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "problemMatcher": []
        }
    ]
}
```

### Detalhes importantes da configuração:

- **Execução dinâmica**: As variáveis `${file}` e `${fileBasenameNoExtension}` substituem o nome fixo `reuniao01.md`. Assim, o atalho funciona para qualquer arquivo aberto na aba ativa do editor.
- **Atalho direto**: A propriedade `"isDefault": true` dentro de `"group"` garante que o <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> dispare a conversão imediatamente sem abrir menus de seleção.

## 2. Opções para uso no comando de linha do `PANDOC`

| Opção / Variável           | Exemplo de Uso               | Descrição                                                                                                                         |
|----------------------------|------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| --pdf-engine               | --pdf-engine=xelatex         | Define o motor que compila o PDF (pdflatex, xelatex ou lualatex). O xelatex oferece suporte nativo a fontes do sistema e Unicode. |
| --template                 | --template=meu_modelo.tex    | Usa um arquivo .tex personalizado em vez do modelo padrão do Pandoc.                                                              |
| --toc / --toc-depth        | --toc --toc-depth=2          | Gera o sumário automático (--toc) e limita até qual nível de título ele exibe (--toc-depth).                                      |
| --number-sections          | --number-sections            | Numera automaticamente todas as seções e subseções (ex: 1, 1.1, 1.2).                                                             |
| --top-level-division       | --top-level-division=chapter | Define como o título principal (#) será tratado no LaTeX (section, chapter ou part).                                              |
| -H (--include-in-header)   | -H preambulo.tex             | Insere código LaTeX extra (como pacotes \usepackage) diretamente no cabeçalho do documento.                                       |
| -B (--include-before-body) | -B capa.tex                  | Adiciona o conteúdo de um arquivo logo após o início do corpo (\begin{document}).                                                 |
| -A (--include-after-body)  | -A anexos.tex                | Adiciona o conteúdo de um arquivo logo antes do fim do documento (\end{document}).                                                |
| -V documentclass           | -V documentclass=report      | Define a classe do documento LaTeX (article, report, book, scrartcl, etc.).                                                       |
| -V classoption             | -V classoption=twocolumn     | Passa opções extras para a classe, como texto em duas colunas (twocolumn) ou modo paisagem (landscape).                           |
| -V geometry                | -V geometry:margin=2.5cm     | Controla as margens e dimensões da página usando o pacote geometry do LaTeX.                                                      |
| -V papersize               | -V papersize=a4              | Define o tamanho do papel (a4, letter, a5, etc.).                                                                                 |
| -V fontsize                | -V fontsize=12pt             | Altera o tamanho da fonte base (geralmente 10pt, 11pt ou 12pt nas classes padrão).                                                |
| -V mainfont                | -V mainfont="Arial"          | Define a fonte principal do texto (requer xelatex ou lualatex).                                                                   |
| -V lang                    | -V lang=pt-BR                | Ajusta o idioma para hifenização e traduz termos automáticos (como "Capítulo" e "Sumário").                                       |
| -V linestretch             | -V linestretch=1.5           | Controla o espaçamento entre linhas (ex: 1.5 para espaçamento 1,5).                                                               |
| -V colorlinks              | -V colorlinks=true           | Colore os links e referências internas em vez de colocar caixas retangulares ao redor deles.                                      |

## 3. Modelo de cabeçalho JSON para arquivo (Markdown \> LaTeX \> PDF)

```Markdown
---
documentclass: article
papersize: a4
fontsize: 11pt
geometry: margin=3.25cm
lang: pt-BR
---