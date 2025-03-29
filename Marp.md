# Important Notes for Development

My `Marpstyle` Github repository
- [Marpstyle](https://github.com/cunhapaulo/marpstyle)


## Backgound Colors

| Element           |   Code   | Use                        | Shade  |
| :---------------- | :------: | :------------------------- | :----: |
| background-color: | #f3f1ec; | Used in Hume.              |        |
| background-color: | #7389c4; | Used in Orwell TRANSITION. | `blue` |
| background-color: | #8aa1e2; | Used in Orwell CITE.       | `blue` |
| background-color: | #b8c2f9; | Used in Orwell BIBLIO.     | `blue` |




## Fonts

| Font            | Obs                           | Link                                                     |
| :-------------- | :---------------------------- | :------------------------------------------------------- |
| `Cascadia Mono` | Monospaced font used in IDE´s | [CDN Fonts](https://www.cdnfonts.com/cascadia-code.font) |
| `Fira Mono`     | Monospaced font used in IDE´s | [CDN Fonts](https://www.cdnfonts.com/fira-mono.font)     |
| `Fira Sans`     | Nice font                     | [CDN Fonts](https://www.cdnfonts.com/fira-sans.font)     |
| `Open Sans`     |                               | [CDN Fonts](https://www.cdnfonts.com/open-sans.font)     |
| `PT Sans`       | Used in Hume                  | [CDN Fonts](https://www.cdnfonts.com/pt-sans-2.font)     |


## PT Sans
@import:
```html
<style>
@import url('https://fonts.cdnfonts.com/css/pt-sans-2');
</style>
```

Usage:

```html
font-family: 'PT Sans', sans-serif;
font-family: 'PT Sans Caption', sans-serif;
font-family: 'PT Sans Narrow', sans-serif;                                                
```

## Open Sans:

@import:
```html
<style>
@import url('https://fonts.cdnfonts.com/css/open-sans');
</style>
```

Usage:

```html
font-family: 'Open Sans', sans-serif;
font-family: 'Open Sans Light', sans-serif;
font-family: 'Open Sans Condensed', sans-serif;                                          
```

## DOIS SLIDES COM LEGENDA

![image](https://github.com/user-attachments/assets/5c2930e3-e2c0-48f0-a8ac-1ca56119eaa3)


```markdown

<!-- _footer: "" -->

<center>
<div class="columns">
<div>

![h:570 drop-shadow:0,5px,10px,rgba(0,0,0,.4) ](./img/italia_etnica.png) 

<figcaption>
<b>Figura 1</b>: Grupos étnicos da Itália em 400 a.C.
</figcaption>

</div>
<div>

![h:570 drop-shadow:0,5px,10px,rgba(0,0,0,.4)](./img/mapa_italia-1494.webp)

<figcaption>
<b>Figura 2</b>: Itália em 1494.
</figcaption>

</div>
</div>

</center>
```


## SLIDES TRANSITIONS

###  Example presentation with transitions

[Example slide](https://cunhapaulo.github.io/marp/transitions.html)

How to use transitions in slides:

![](https://user-images.githubusercontent.com/3993388/171993952-8c9c896b-27fc-41ba-91dd-8eb1463eda48.gif)

### Template
`<!-- transition: cover -->`

```markdown
---
transition: fade
---

# Fade transition

---

<!-- transition: cover -->

Changed the kind of transition to `cover`.

---

<!-- _transition: none -->

Disabled transition for this slide.

---

Got back cover transition.
```

### Buit-in types of transitions

- `clockwise`
- `counterclockwise`
- `cover`
- `coverflow`
- `cube`
- `cylinder`
- `diamond`
- `drop`
- `explode`
- `fade`
- `fade-out`
- `fall`
- `flip`
- `glow`
- `implode`
- `in-out`
- `iris-in`
- `iris-out`
- `melt`
- `overlap`
- `pivot`
- `pull`
- `push`
- `reveal`
- `rotate`
- `slide`
- `star`
- `swap`
- `swipe`
- `swoosh`
- `wipe`
- `wiper`
- `zoom`


### Custom transitions
[How to make custom transitions](https://marp.app/blog/how-to-make-custom-transition)

### All transition effects
[All Transition effects](https://github.com/marp-team/marp-cli/blob/main/docs/bespoke-transitions/README.md#built-in-transitions)

[Slides showcase](https://marp-cli-page-transitions.glitch.me/)

## Font Embeding
Read this page to gain some insight on how to embed fonts in a site ou presentation:

[Embed Fonts](https://www.cdnfonts.com/oak-sans.font)

## Special example in GitHub.

This is an full fledged example of MARP, created by its creator, to ilustrate its use within the GitHub web environement.

[Click here](https://github.dev/marp-team/marp-vscode/blob/main/docs/example.md)


## Special commands

## One special example

![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/55d747bc-9b1c-40f4-9789-731936f4cc26)

```markdown
<!----------------- [ SLIDE ] ------------------->

![bg left:40% vertical saturate:1.2](https://a-z-animals.com/media/2023/01/iStock-509311994-1024x683.jpg)
![bg  saturate:1.2](https://d1csarkz8obe9u.cloudfront.net/posterpreviews/usa-flag-poster-template-design-f2805e015229a0455fb32b3331291440_screen.jpg?ts=1587406538)

# Mecanismos de Controle Social

* **China**: Reforço comportamental pela bonificação social

* **EUA**: Monitoramento radical da internet (Snowden)
---
```

### Image Filters

[Image filters](https://marpit.marp.app/image-syntax?id=image-filters)
You can apply [CSS filters](https://developer.mozilla.org/en-US/docs/Web/CSS/filter) to image through markdown image syntax. Include <filter-name>(:<param>(,<param>...)) to the alternate text of image.

Filters can use in the inline image and [the advanced backgrounds](https://marpit.marp.app/image-syntax?id=advanced-backgrounds).



| Markdown           | w/ arguments                                 |
| ------------------ | -------------------------------------------- |
| `![blur]()`        | `![blur:3px]()`                              |
| `![brightness]()`  | `![brightness:1.3]()`                        |
| `![contrast]()`    | `![contrast:120%]()`                         |
| `![drop-shadow]()` | `![drop-shadow:0,5px,10px,rgba(0,0,0,.4)]()` |
| `![grayscale]()`   | `![grayscale:1]()`                           |
| `![hue-rotate]()`  | `![hue-rotate:180deg]()`                     |
| `![invert]()`      | `![invert:100%]()`                           |
| `![opacity]()`     | `![opacity:.5]()`                            |
| `![saturate]()`    | `![saturate:1.2]()`                          |
| `![sepia]()`       | `![sepia:1.0]()`                             |

## Local Directives

|                 Name | Description                                      |
| -------------------: | ------------------------------------------------ |
|          `paginate ` | Show page number on the slide if you set true.   |
|            `header ` | Specify the content of slide header.             |
|             `footer` | Specify the content of slide footer.             |
|             `class ` | Specify HTML class of slide’s <section> element. |
|    `backgroundColor` | Setting background-color style of slide.         |
|    `backgroundImage` | Setting background-image style of slide.         |
| `backgroundPosition` | Setting background-position style of slide.      |
|   `backgroundRepeat` | Setting background-repeat style of slide.        |
|     `backgroundSize` | Setting background-size style of slide.          |
|              `color` | Setting color style of slide.                    |


## Directives

Stretch text across the line.

`## <!-- fit -->   TEXT TO BE STRETCHED`

![image](https://github.com/user-attachments/assets/aab0301d-6a74-4ee1-b174-cea4f8abc903)


## Background

```markdown
![bg contain](https://example.com/background.jpg)
```


|   Keyword | Description                                     | Example                    |
| --------: | ----------------------------------------------- | :------------------------- |
|   `cover` | Scale image to fill the slide. (Default)        | `![bg cover](image.jpg)`   |
| `contain` | Scale image to fit the slide.                   | `![bg contain](image.jpg)` |
|     `fit` | Alias to contain, compatible with Deckset.      | `![bg fit](image.jpg)`     |
|    `auto` | Not scale image, and use the original size.     | `![bg auto](image.jpg)`    |
|      `x%` | Specify the scaling factor by percentage value. | `![bg 150%](image.jpg)`    |


```markdown
---

<!-- _backgroundImage: "linear-gradient(to bottom, #000010, #00b8f3)" -->

### <!--fit--> :ok_hand:

---
```

## Divisor de Slides

```markdown
<!-- headingDivider: 2 -->

# 1st page

The content of 1st page

## 2nd page

### The content of 2nd page

Hello, world!

# 3rd page
```



## Listas fragmentadas sem marcadores (bullets)

```markdown
<div data-marpit-fragment>

![h:400](https://www.freebsdnews.com/wp-content/uploads/bsdbike-768x890.jpg)

</div>
```

## Colunas
```markdown
---
<!-- 
---- [ ] ----------------------- [ SLIDE ] ------------------------- [ ] ----
-->

# 

<div class="columns">
<div>


</div>
<div>



</div>
</div>

```
