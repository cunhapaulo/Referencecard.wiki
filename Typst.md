## Oficial Tutorials and Documentation
- [Typst universe](https://typst.app/universe)
- [Documentação Oficial](https://typst.app/docs)
- [Tutorial Oficial](https://typst.app/docs/tutorial/)
- [Reference](https://typst.app/docs/reference/)

### Presentation in Typst
- [Touying (excelente)](https://github.com/touying-typ/touying]

## Coding

### Equivalent

```typst
  // The following syntaxes are equivalent
  #let f = (name) => "Hello, " + name
  #let f(name) = "Hello, " + name
```

### Functions

```typst

#let enfase(objeto, fill: color.yellow) = {
  set text(style: "normal", weight: 600, fill: black)
  // rect(emph(objeto), fill: color.linear-rgb(250, 220, 55, 90), stroke: none, radius: (left:5pt, right:5pt))

  highlight(objeto,
      stroke: fill,
      radius: (left:5pt, right:5pt), 
      fill: fill,
      extent: 3pt
    )
}

#show cite: set text(blue)
// #show heading: set text(blue)

#show "mídias sociais" : enfase("mídias sociais", fill: color.yellow.lighten(50%))
#show "democracias liberais" : enfase("democracias liberais", fill: color.blue.lighten(80%))

```

### Basic Page Styling

| Command | Description |
|:------ |-------------|
| `#set page(paper: "a4, width: 15cm, margin: (left: 4cm, right: 4cm), numbering: "1")` | Defines page characteristics. |
| `#set heading(numbering: "1.1")` | Defines section enumeration style. |
| `#set par(first-line-indent: 1.5cm, justify: true)` | Defines paragraph characteristics. |
| `#set list(indent: 1em)`| |
| `#set enum(indent: 1em)`| |

### Some Interesting Functions

Here you can find the official list of Typst functions: [Typst Official Reference](https://typst.app/docs/reference/)

In Typst functions are called with the sign `#`.

| Function Syntax | Description | Example |
| :--- | :-------- | :-------- |
| `#outline()` | Generates a table of contents (like LaTeX) | |
| `#highlight[important]` | Highlights text with a background color | ![image](https://github.com/user-attachments/assets/b7bd570e-af06-438d-92b0-5ac192331863) |
| `#loren(50)` | Generates example text|![image](https://github.com/user-attachments/assets/e3dc4e81-1844-43ec-bff3-53dcba5370c3) |
| `#link("https://typst.app/")[Typst]` | Link to something | https://typst.app/ |
| `#[This is a content type]` | Creates a `content` type object and takes you out of `code` sections | |
| `#set ...` | Defines a rule for some other functions | `#set page(width: 15cm, margin: (left: 4cm, right: 4cm))` <br> `#set par(justify: true)` |


### Listas e letras

```typst

#set enum(numbering: "a)")

+ A vulnerabilidade das instituições democráticas aos ataques digitais, [...]
+ A lógica algorítmica das plataformas, que favorece conteúdos polarizadores, [...]
+ A concentração de poder nas mãos de um número reduzido de corporações tecnológicas globais, [...]

```
![image](https://github.com/user-attachments/assets/90164fcb-9474-4650-bf83-a59ade61d989)

### Citação

```typst
#cite(<Mounk2019>, form: "normal", supplement: "p.57");
@Mounk2019[p. 47];
```

| Typst                                                     | Result                                                                                    |
| --------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| `#cite(<Mounk2019>, form: "normal", supplement: "p.57");` | ![image](https://github.com/user-attachments/assets/89275346-1f94-4ccc-9520-b2cb72ba4ab5) |
| `@Mounk2019[p. 47]`                                       | ![image](https://github.com/user-attachments/assets/2530ef24-21b5-48d3-9506-6281cbfcccd5) |

## Conversões LaTeX - Typst
|      LaTeX       |                            Typst                             |
| :--------------: | :----------------------------------------------------------: |
|     `\vfill`     |                          `#v(1fr)`                           |
| `\section*{...}` |            `#heading(numbering: none)[somehting]`            |
|                  |       `#let nonumhead = heading.with(numbering: none)`       |
|                  | ` #let nonumhead(..args) = heading(numbering: none, ..args)` |
| `\onehalfspace`  |             `set par(leading: 1.55em - 0.65em)`              |
|  `\simplespace`  |                  `#set par(leading: 0.5em)`                  |


### Medidas

```typst
#let thing(body) = style(styles => {
  let size = measure(body, styles)
  [Width of "#body" is #size.width]
})

#thing[Hey] \
#thing[Welcome]
```

#### Resultado:

![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/38cd962b-5c6d-482d-b048-f410241a2660)

### Figuras

```typst

@tiger shows a tiger. Tigers
are animals.

#figure(
  image("../tiger.jpg", width: 80%),
  caption: [A tiger.],
) <tiger>

```
#### Resultado:

![image](https://github.com/user-attachments/assets/67b55d33-be75-4c59-a1b9-9bf1a2c87996)


### Inserir uma figura com legenda

```typst
#figure(
  image("finish.jpg", width: 70%),
  caption: [
   Linha de _chegada_.
  ],
)
```

#### Resultado:

![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/2c434a5d-a481-4299-a636-1940c0cf3366)

### Inserir um texto como figura

```typst

They told me to write a letter to you. Here it is:

#figure(
  text(size: 5em)[I],
  caption: [I'm cool, right?],
) 

```

#### Resultado:

![image](https://github.com/user-attachments/assets/cd46ccd1-d996-4de2-869a-128b834c1196)

### Tabela

```typst
#set text(10pt, style: "italic")
#let cell = rect.with(
  inset: 8pt,
  fill: rgb("e4e5ea"),
  width: 100%,
  radius: 6pt
)
#grid(
  columns: (60pt, 1fr, 60pt),
  rows: (60pt, auto),
  gutter: 3pt,
  cell(height: 100%)[Easy to learn],
  cell(height: 100%)[Great output],
  cell(height: 100%)[Intuitive],
  cell[Our best Typst yet],
  cell[
    Responsive design in print
    for everyone
  ],
  cell[One more thing...],
)
```

#### Resultado:

![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/c566266d-0693-4b26-ab51-7134d0be6008)

### Cabeçalho da Página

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

#### Resultado:

![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/acf84dba-e10f-49b7-ba1c-199696fb7687)

### DUAS COLUNAS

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

#### Resultado:

![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/0eab1b27-5bd2-4182-a990-cc77f57b2376)

### Multiplas Colunas

```typst
  #show: rest => columns(2, rest)
```
