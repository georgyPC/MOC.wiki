Thank you for sifting through this 😄 

``` mermaid
graph TD;
    A[Заглавие 1] --> B[Подзаглавие 1];
    A --> C[Подзаглавие 2];
    B --> D[Подподзаглавие 1];
    C --> E[Подподзаглавие 2];
    E --> F[Списък];
    E --> G[Таблица];
    F --> H[Елемент 1];
    F --> I[Елемент 2];
    G --> J[Ред 1];
    G --> K[Ред 2];
    J --> L[Колона 1];
    J --> M[Колона 2];
    K --> N[Колона 1];
    K --> O[Колона 2];
    A --> P[Изборна част];
    B --> P;
    C --> P;
```

see [how to change output](https://github.com/markdown-it/markdown-it-emoji#change-output) with twemoji.

### [Subscript](https://github.com/markdown-it/markdown-it-sub) / [Superscript](https://github.com/markdown-it/markdown-it-sup)

- 19^th^
- H~2~O


### [\<ins>](https://github.com/markdown-it/markdown-it-ins)

++Inserted text++


### [\<mark>](https://github.com/markdown-it/markdown-it-mark)

==Marked text==


### [Footnotes](https://github.com/markdown-it/markdown-it-footnote)

Footnote 1 link[^first].

Footnote 2 link[^second].

Inline footnote^[Text of inline footnote] definition.

Duplicated footnote reference[^second].

[^first]: Footnote **can have markup**

    and multiple paragraphs.

[^second]: Footnote text.


### [Definition lists](https://github.com/markdown-it/markdown-it-deflist)

Term 1

:   Definition 1
with lazy continuation.

Term 2 with *inline markup*

:   Definition 2

        { some code, part of Definition 2 }

    Third paragraph of definition 2.

_Compact style:_

Term 1
  ~ Definition 1

Term 2
  ~ Definition 2a
  ~ Definition 2b


### [Abbreviations](https://github.com/markdown-it/markdown-it-abbr)

This is HTML abbreviation example.

It converts "HTML", but keep intact partial entries like "xxxHTMLyyy" and so on.

*[HTML]: Hyper Text Markup Language

### [Custom containers](https://github.com/markdown-it/markdown-it-container)

::: warning
*here be dragons*
:::