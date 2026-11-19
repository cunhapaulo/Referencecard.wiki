## Comandos Pandoc para conversão 

### Markdown -> LaTeX -> PDF:

Comando para converter arquivos Markdown em PDF, usando LaTeX como intermediário.

```
pandoc reuniao01.md -o reuniao01.pdf --pdf-engine=xelatex -V papersize=a4 -V fontsize=12pt -V geometry:margin=3.0cm
```

### Markdown -> HTML:

Comando para converter arquivo Markdown em HTML, usando um estilo CSS e incorporando tudo em um único volume.

```
pandoc arquivo.md -s --css=estilo.css --embed-resources -o arquivo.html
```
