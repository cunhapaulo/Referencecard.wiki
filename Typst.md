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

## Cabeçalho de Página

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

## Duas Colunas

```typst
#grid(
  columns: (1fr, 1fr),
  align(center)[
    Therese Tungsten \
    Artos Institute \
    #link("mailto:tung@artos.edu")
  ],
  align(center)[
    Dr. John Doe \
    Artos Institute \
    #link("mailto:doe@artos.edu")
  ]
)
```

Resultado:

![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/0eab1b27-5bd2-4182-a990-cc77f57b2376)

## Multiplas Colunas

```typst
  #show: rest => columns(2, rest)
```
