## Beamer no Overleaf

- Instruções originais na Overleaf: https://www.overleaf.com/learn/latex/Beamer

## Template Básico

```latex
\title[About Beamer] %optional
{About the Beamer class in presentation making}

\subtitle{A short story}

\author[Arthur, Doe] % (optional, for multiple authors)
{A.~B.~Arthur\inst{1} \and J.~Doe\inst{2}}

\institute[VFU] % (optional)
{
  \inst{1}%
  Faculty of Physics\\
  Very Famous University
  \and
  \inst{2}%
  Faculty of Chemistry\\
  Very Famous University
}

\date[VLC 2021] % (optional)
{Very Large Conference, April 2021}

\logo{\includegraphics[height=1cm]{overleaf-logo}}
```
Resultado |
:---: |
![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/0b16c046-5a6e-4505-957c-b3d5e5da2859) |


## Alerts and Examples

```latex
\begin{frame}

    \frametitle{Sample frame title}

    In this slide, some important text will be
    \alert{highlighted} because it's important.
    Please, don't abuse it.

    \begin{block}{Remark}
        Sample text
    \end{block}

    \begin{alertblock}{Important theorem}
        Sample text in red box
    \end{alertblock}

    \begin{examples}
        Sample text in green box. The title of the block is ``Examples".
    \end{examples}

\end{frame}
```

Resultado: |
:---: |

![image](https://github.com/cunhapaulo/ReferenceCard/assets/28146759/03f0f9fd-5b9c-442b-bcb3-1423b20eef9e) |
