# Fonts & Typography


## Best Sites about typography:

1. [Book Design](https://en.wikipedia.org/wiki/Book_design)
2. [A modern Beamer theme](https://bloerg.net/posts/a-modern-beamer-theme/)
3. [Typography in 10 minutes](https://practicaltypography.com/)
   - [Fonts Recomendations](https://practicaltypography.com/font-recommendations.html) 
   - [Fonts for Websites](https://practicaltypography.com/websites.html)
4. [About Jan Tschichicholt in Wikipedia](https://en.wikipedia.org/wiki/Jan_Tschichold)
5. [The Elements of Typographic Style Applied to the Web](https://webtypography.net)
6. [Google Fonts](https://m3.material.io/styles/typography/overview)


## Fonts used in presentations:

|     Font Name      | Seen at                                                                                                      |                                                                   Font Availability                                                                   |                      Onlne Availability                       |
| :----------------: | ------------------------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------: | :-----------------------------------------------------------: |
|   `Merriweather`   | [Utrecht University Beamer Slides Theme](https://github.com/joszuijderwijk/beamer-uu)                        |                                            [Google Fonts](https://fonts.google.com/specimen/Merriweather)                                             | [Google embed code](https://fonts.google.com/selection/embed) |
| `adobe-caslon-pro` | [Foreign Affais Magazine](https://www.foreignaffairs.com/united-states/perils-isolationism-condoleezza-rice) |     [Google Fonts](https://fonts.google.com/specimen/Libre+Caslon+Text?preview.text=The%20quick%20brown%20fox%20jumps%20over%20the%20lazy%20dog)      |   [CDFonts](https://www.cdnfonts.com/adobe-caslon-pro.font)   |
|   `gentium plus`   | [ESV.org](https://www.esv.org/Matthew+1/)                                                                    | [Google Fonts](https://fonts.google.com/specimen/Gentium+Plus?preview.text=The%20quick%20brown%20fox%20jumps%20over%20the%20lazy%20dog&query=Gentium) |                                                               |
|     `sentinel`     | [ESV.org](https://www.esv.org/Matthew+1/)                                                                    |                                                                      Downloaded                                                                       |                                                               |
|    `Fira Sans`     | [A modern Beamer theme](https://bloerg.net/posts/a-modern-beamer-theme/)                                     |                                                                                                                                                       |                                                               |
|  `Sabon typeface`  | [Jan Tschichold](https://en.wikipedia.org/wiki/Jan_Tschichold)                                               |                                                                                                                                                       |                                                               |

## Other Fonts:

| Font              | Obs                           | Link                                                                     |
| :---------------- | :---------------------------- | :----------------------------------------------------------------------- |
| `Cascadia Mono`   | Monospaced font used in IDE´s | [CDN Fonts](https://www.cdnfonts.com/cascadia-code.font)                 |
| `Fira Mono`       | Monospaced font used in IDE´s | [CDN Fonts](https://www.cdnfonts.com/fira-mono.font)                     |
| `Fira Sans`       | Nice font                     | [CDN Fonts](https://www.cdnfonts.com/fira-sans.font)                     |
| `Open Sans`       |                               | [CDN Fonts](https://www.cdnfonts.com/open-sans.font)                     |
| `PT Sans`         | Used in Hume                  | [CDN Fonts](https://www.cdnfonts.com/pt-sans-2.font)                     |
| `Source Sans Pro` | Used in Universität Zürich    | [Zürich](https://www.uzh.ch/de/researchinnovation/ethics/integrity.html) |

## Code editing monospaced fonts:

|    Font Name     | Source | Observations        | Seen at | Font Availability |
| :--------------: | :----: | :------------------ | :-----: | :---------------: |
|   `Fira Mono`    |        | Font used in VSCode | VSCode  |                   |
| `Cascadia Mono`  |        | Font used in Typst  |  Typst  |                   |
| `Jetbrains Mono` |        | Font used in VSCode |         |                   |
| `Julia Mono`     |        | Font used in VSCode |         |                   |

## LaTeX fonts:

|                 Font                  | Description    | Usage                                                                                                                             |
| :-----------------------------------: | :------------- | :-------------------------------------------------------------------------------------------------------------------------------- |
|        `\usepackage{mathpazo}`        | Palatino font  | ![image](https://github.com/user-attachments/assets/83a29ecf-e5e9-46a1-a842-a19edbd33700)                                         |
| `\usepackage[default]{sourcesanspro}` | Helvetica font | <img width="352" height="59" alt="image" src="https://github.com/user-attachments/assets/1ed7a1ea-5fca-4c4c-9a61-a224ebac21dd" /> |


### PT Sans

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

### Open Sans:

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
### LaTeX fonts

```latex

%-- [FONT SELECTION:] ----------------------------------------------------------------
\usepackage[default]{sourcesanspro}
\usepackage{amsmath}             %-- Times New Roman
\usepackage{tgpagella}           %-- 
\usepackage{palatino}            %-- Fonte cursiva de ótima aparência
\usepackage{libertine}           %--
%-------------------------------------------------------------------------------------
%--  Best:
%--        lmodern - Knuths original font
%--        libertine, mathpazo, kpfonts, palatino,
%--         mathptmx (from Times Roman)
%--
%--  Others:
%--       stix, arial, tgpagella, newcent, bookman, 
%--       fourier, fouriernc, avantgarde, chancery, 
%--       helvet, ncs, times, beraserif, tgschola, 
%--       cmbright, utopia
%-- 
%-------------------------------------------------------------------------------------

```

# Colors


## Front Colors in Dark Background

| Use                                               |  Shade   | Code                         | Color                                                                                        |
| :------------------------------------------------ | :------: | ---------------------------- | :------------------------------------------------------------------------------------------- |
|                                                   | `Green`  | `oklch(0.92 0.2653 125)`     | <div style="width: 50px; height: 20px; background-color: oklch(0.92 0.2653 125);"></div>     |
|                                                   | `Violet` | `oklch(0.8327 0.0764 298.3)` | <div style="width: 50px; height: 20px; background-color: oklch(0.8327 0.0764 298.3);"></div> |
|                                                   |  `Gray`  | `oklch(0.43 0 0 )`           | <div style="width: 50px; height: 20px; background-color: oklch(0.43 0 0 );"></div>           |
|                                                   |  `Blue`  | `oklch(0.74 0.16 232.661)`   | <div style="width: 50px; height: 20px; background-color: oklch(0.74 0.16 232.661);"></div>   |
| [link](https://oklch.com/#0.848,0.1962,84.63,100) | `Orange` | `oklch(0.848 0.1962 84.62)`  | <div style="width: 50px; height: 20px; background-color: oklch(0.848 0.1962 84.62);"></div>  |
|                                                   |  `Red`   | `oklch(0.65 0.1985 24.22)`   | <div style="width: 50px; height: 20px; background-color: oklch(0.65 0.1985 24.22);"></div>   |
|                                                   | `yellow` | `#FFC91A`                    | <div style="width: 50px; height: 20px; background-color: #FFC91A;"></div>                    |


## Link Colors

| Use                                       | Shade  | Code      | Color                                                                     |
| :---------------------------------------- | :----: | --------- | :------------------------------------------------------------------------ |
| [Universität Zürich])(https://www.uzh.ch) | `blue` | `#0028A5` | <div style="width: 50px; height: 20px; background-color: #0028A5;"></div> |


### MARP Backgound Colors:

| Use                                                                                                                               |     Shade     |    Code    | Color                                                                     |
| :-------------------------------------------------------------------------------------------------------------------------------- | :-----------: | :--------: | :------------------------------------------------------------------------ |
| PostIt                                                                                                                            |   `Yellow`    | `#d8ff00;` | <div style="width: 50px; height: 25px; background-color: #d8ff00;"></div> |
| Utrecht University Slides                                                                                                         |   `Yellow`    | `#FFCD00;` | <div style="width: 50px; height: 25px; background-color: #FFCD00;"></div> |
| Penguin Books                                                                                                                     | `--khaki-800` | `#ffb600;` | <div style="width: 50px; height: 25px; background-color: #ffb600;"></div> |
| NEPE Brasil                                                                                                                       |    `blue`     | `#8CA3D1;` | <div style="width: 50px; height: 25px; background-color: #8CA3D1;"></div> |
| Aemelia - Canivalslides.                                                                                                          |    `blue`     | `#C9DAF8;` | <div style="width: 50px; height: 25px; background-color: #C9DAF8;"></div> |
| Aemelia - Canivalslides.                                                                                                          |    `blue`     | `#A4C2F4;` | <div style="width: 50px; height: 25px; background-color: #A4C2F4;"></div> |
| Aemelia - Canivalslides.                                                                                                          |    `blue`     | `#9FC5E8;` | <div style="width: 50px; height: 25px; background-color: #9FC5E8;"></div> |
| Aemelia - Canivalslides.                                                                                                          | `light blue`  | `#CFE2F3;` | <div style="width: 50px; height: 25px; background-color: #CFE2F3;"></div> |
| Used in Hume.                                                                                                                     |               | `#f3f1ec;` | <div style="width: 50px; height: 25px; background-color: #f3f1ec;"></div> |
| Used in Oxford website.                                                                                                           |    `gray`     | `#f3f1ec;` | <div style="width: 50px; height: 25px; background-color: #f3f1ec;"></div> |
| Used in Orwell TRANSITION.                                                                                                        |    `blue`     | `#7389c4;` | <div style="width: 50px; height: 25px; background-color: #7389c4;"></div> |
| Used in Orwell CITE.                                                                                                              |    `blue`     | `#8aa1e2;` | <div style="width: 50px; height: 25px; background-color: #8aa1e2;"></div> |
| Used in [De Gruyter site](https://www.degruyterbrill.com/)                                                                        |    `blue`     | `#d4d9ff;` | <div style="width: 50px; height: 25px; background-color: #b4b9ff;"></div> |
| Used in Orwell BIBLIO.                                                                                                            |    `blue`     | `#b8c2f9;` | <div style="width: 50px; height: 25px; background-color: #b8c2f9;"></div> |
| Used in Copernicus slides                                                                                                         |    `blue`     | `#bbc7e7;` | <div style="width: 50px; height: 25px; background-color: #bbc7e7;"></div> |
| Used in [Schiller site](https://www.friedrich-schiller-archiv.de/inhaltsangaben/inhaltsangaben-zusammenfassung-kabale-und-liebe/) |    `blue`     | `#d8e2ec;` | <div style="width: 50px; height: 25px; background-color: #d8e2ec;"></div> |
| Used in [Schiller site](https://www.friedrich-schiller-archiv.de/inhaltsangaben/inhaltsangaben-zusammenfassung-kabale-und-liebe/) |    `blue`     | `#ebf0fc;` | <div style="width: 50px; height: 25px; background-color: #ebf0fc;"></div> |

<img width="548" height="716" alt="image" src="https://github.com/user-attachments/assets/74fae446-491b-4dd8-ac24-82d00e3b639b" />

