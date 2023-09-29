## Figuras

```typst
#figure(
  image("finish.jpg", width: 70%),
  caption: [
   Linha de _chegada_.
  ],
)
```

Resultado:
![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/2c434a5d-a481-4299-a636-1940c0cf3366)

## Cabeçalho de pagina

```typst
#set page(
  paper: "us-letter",
  header: align(right)[
    A fluid dynamic model for
    glacier flow
  ],
  numbering: "1",
)
#set par(justify: true)
#set text(
  font: "Linux Libertine",
  size: 11pt,
)

#lorem(600)
```

Resultado: 

![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/acf84dba-e10f-49b7-ba1c-199696fb7687)

