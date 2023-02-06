## Special commands

```markdown
![bg contain](https://example.com/background.jpg)
```


Keyword | Description | Example
--: | -- | :--
`cover` | Scale image to fill the slide. (Default) | `![bg cover](image.jpg)`
`contain` | Scale image to fit the slide. | `![bg contain](image.jpg)`
`fit` | Alias to contain, compatible with Deckset. | `![bg fit](image.jpg)`
`auto` | Not scale image, and use the original size. | `![bg auto](image.jpg)`
`x%` | Specify the scaling factor by percentage value. | `![bg 150%](image.jpg)`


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











