## Site de REGEXP para Python
[Site de RegExp para Phyton](https://pythex.org/)

## Modelos de Expressões Regulares

| Item | REGEXP | Exemplo(s) | Parte(s) |
| :------ | :------- |:-----: | :-----: |
|Endereço de e-mail | `([\w\-.]+)@([\w\-]+\.\w+\.?\w*)` | `paulo.cunha.doc@gmail.com` |`(paulo.cunha.doc)`, `(gmail.com)`|
| CEP brasileiro | `(\d{2})[.]*(\d{3})-(\d{3}\b)` | `66050-520` ou `66.050-520` | `(66050)`, `(520)` ou `(66.050)`, `(520)` |
| Telefone brasileiro | `([\(\d{2}\)]*) (\d{5})-(\d{4}\b)` | `(91) 98113-5678` ou `98113-5678`| `((91))`, `(98113)`, `(5678)` ou `(empty)` `(98113)`, `(5678)` |


