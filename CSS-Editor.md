## Um modelo de CSS para o editor Markdown do VSCode

### Pacote VSCode: 

```CSS
/* Please visit the URL below for more information: */
/*   https://shd101wyy.github.io/markdown-preview-enhanced/#/customize-css */

.markdown-preview.markdown-preview {
  // modify your style here
  // eg: background-color: blue;
  // font-family: "Modern";

  // font-family: Arial, "Dejavu Sans";

  // h1 {
  //   font-size: 1.5em;
  // }

  // h2 {
  //   font-size: 1.2em;
  // }

  @import url("https://fonts.googleapis.com/css2?family=Open+Sans:ital,wght@0,300..800;1,300..800&family=Roboto+Serif:ital,opsz,wght@0,8..144,100..900;1,8..144,100..900&display=swap");

  /* Tipografia padrão do sistema usada pelo GitHub */

  font-family:
    "Roboto Serif", "Open Sans", "Dejavu Sans", "Noto Sans", Helvetica, Arial,
    sans-serif, "Apple Color Emoji", "Segoe UI Emoji";
  font-size: 14.5px;
  line-height: 1.6;
  color: #1f2328;
  background-color: #ffffff;
  word-wrap: break-word;
  max-width: 790px;
  margin: 0 auto;
  padding: 32px;
  // margin-top: 24px;
  // margin-bottom: 15px;
  // margin-right: 24px;

  /* Parágrafos e espaçamentos */
  p {
    margin-top: 0;
    margin-left: 0px;
    margin-bottom: 15px;
    line-height: 1.2rem;
    letter-spacing: -0.015em;
    font-size: 1em;
    // text-indent: 2em;
  }

  p + p {
    text-indent: 1.5em;
    margin-top: -10px;
  }

  strong {
    color: #2f323d;
  }

  /* Títulos (H1 a H6) */
  h1,
  h2,
  h3,
  h4,
  h5,
  h6 {
    font-weight: 600;
    line-height: 1.25;
    font-family: "Dejavu Sans Condensed", "Noto Sans", Arial;
    // font-family: "Arial";
    margin-bottom: 10px;
    letter-spacing: -0.5px;
    color: #17007e !important;
  }

  /* Linha divisória abaixo de H1 e H2 */
  h1 {
    font-size: 2em;
    padding-bottom: 1.5em;
    // border-bottom: 1px solid #d1d9e0;
  }

  h2 {
    font-size: 1.3em;
    margin-top: 35px;
    padding-bottom: 0.3em;
    color: #293442;
    border-bottom: 1px solid #d1d9e0;
  }

  h3 {
    color: #222222;
    font-size: 1.2em;
  }

  h4 {
    font-size: 1em;
  }

  em {
    color: rgb(97, 97, 97);
  }

  /* Links */
  a {
    color: #0969da;
    text-decoration: none;
  }

  a:hover {
    text-decoration: underline;
  }

  /* Listas */
  ul,
  ol {
    margin-top: 0;
    margin-bottom: 16px;
    padding-left: 2em;
  }

  li + li {
    margin-top: 0.2em;
  }

  /* Citações (Blockquotes) */
  blockquote {
    /* top | right | bottom | left */
    color: #1c1c1d;
    border-left: 0em solid #3e62c4;
    background-color: #fcfcfc;
    font-style: normal;
    font-size: 1.2em;
    font-family: serif, times;
    padding: 0.25em 1.5em 0.25pt 3em;
    margin-bottom: -5px !important;
  }

  blockquote strong {
    font-weight: 600;
    color: #414f61;
  }

  /* Código em linha (Inline code) */
  code {
    padding: 0.2em 0.4em;
    margin: 0;
    font-size: 85%;
    white-space: break-spaces;
    background-color: rgba(175, 184, 193, 0.2);
    border-radius: 6px;
    font-family:
      ui-monospace, SFMono-Regular, "SF Mono", Menlo, Consolas,
      "Liberation Mono", monospace;
  }

  /* Blocos de código (Pre + Code) */
  pre {
    padding: 16px;
    overflow: auto;
    font-size: 85%;
    line-height: 1.45;
    color: #1f2328;
    background-color: #f6f8fa;
    border-radius: 6px;
    margin-top: 0;
    margin-bottom: 16px;
  }

  pre code {
    padding: 0;
    margin: 0;
    font-size: 100%;
    background-color: transparent;
    border: 0;
  }

  /* Tabelas */
  table {
    border-spacing: 0;
    border-collapse: collapse;
    width: max-content;
    max-width: 100%;
    overflow: auto;
    margin-bottom: 16px;
  }

  table th,
  table td {
    padding: 6px 13px;
    border: 1px solid #d1d9e0;
  }

  table th {
    font-weight: 600;
    background-color: #f6f8fa;
  }

  table tr:nth-child(2n) {
    background-color: #f6f8fa;
  }

  /* Linha horizontal (HR) */
  hr {
    height: 0.25em;
    padding: 0;
    margin: 24px 0;
    background-color: #d1d9e0;
    border: 0;
  }

  // --------------------------------------------------------------

  blockquote ol {
    counter-reset: etapa;
    list-style: none;
    margin: 1rem 0;
    padding: 0;
  }

  blockquote ol > li {
    counter-increment: etapa;
    position: relative;
    padding-left: 3.25rem; /* espaço para o círculo (1.75rem) + respiro */
    padding-bottom: 1.5rem;
    font-family: "Dejavu Sans Condensed", "Noto Sans", Arial;
    font-size: 11pt;
    line-height: 1.23rem;
  }

  blockquote ol > li:last-child {
    padding-bottom: 10;
  }

  /* Círculo com o número centralizado */
  blockquote ol > li::before {
    content: counter(etapa);
    position: absolute;
    left: 0;
    top: -0.13rem;
    width: 1.75rem;
    height: 1.75rem;
    border-radius: 50%;
    border: 1.5px solid currentColor;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 0.875rem;
    font-weight: 600;
    line-height: 1;
    box-sizing: border-box;
  }

  /* Linha vertical pontilhada conectando os círculos */
  blockquote ol > li:not(:last-child)::after {
    content: "";
    position: absolute;
    left: calc(0.875rem - 0.5px); /* centro exato do círculo de 1.75rem */
    top: 2.05rem;
    bottom: 0.2rem;
    border-left: 2.5px dotted currentColor;
    opacity: 0.75;
  }

  /* Hierarquia tipográfica interna do item (título, subtítulo/etiqueta, corpo) */
  blockquote ol > li .etapa-titulo {
    display: block;
    font-weight: 700;
    margin-bottom: 0.2rem;
  }

  blockquote ol > li .etapa-subtitulo {
    display: block;
    font-style: italic;
    opacity: 0.85;
    margin-bottom: 0.45rem;
  }

  blockquote ol > li p {
    margin: 0;
  }
}
```