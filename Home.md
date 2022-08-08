# FlexBox

Utilities:
* [Guia](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
* [Praticar](https://flexboxfroggy.com/)

`display: flex;` -> permite com que seja remanejado os elementos dentro dele.

### Altera a posição na horizontal

`justify-content: center` -> deixa todos elementos no meio.

`justify-content: space-around` -> deixa um espaço igual entre os elementos -> soma os espaços entre os elementos.

`justify-content: space-evenly` -> os espaços entre cada elemento e as bordas são iguais.

`justify-content: space-between` -> deixa as pontas coladas na borda.

### Altera a posição na vertical

`align-items: center` -> deixa no meio do container. / não ocupa  a altura máxima do container

`align-items: stretch` -> os elementos ocupam a altura máxima do container / Padrão

## Flex:

### Wrap

`flex-wrap: wrap;` -> faz com que quebre a linha quando não tem mais espaço em tela -> evita o scroll lateral

### Direction

Qual a direção o container vai seguir

`flex-direction: column` -> elementos ficam embaixo um do outro

## Grid -> Grid Container
`display: grid` -> fica um em baixo da outra
`grid-template-columns: 100px 100px` -> duas colunas de 100px
`grid-template-columns: 50% 50%` -> duas colunas ocupando 50% do espaço
`grid-template-columns: 1fr 1fr 1fr` -> três colunas com valores iguais -> fr ajuda no valores quebrados.

_`overflow: hidden;` -> quando queremos esconder elemento que for maior q o desejado_

