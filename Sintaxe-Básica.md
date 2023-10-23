# A sintaxe básica do Markdown

isto vai fazer um titulo nivrl 1...

## Tintulo de nível 2

usando 2 # criamos um titulo de nível 2

### Titulo de nível 3

tem um maximo de nivel 6 (######).

## Paragrafos

uma linha
outra linha 
uma terceira linha

uma quarta linha, separada com uma linha branca das anteriores

## Lista

As listas são criadas utilizando +, -, *

* item 1
* item 2
+ item 3
- item 4

Na pratica utiliza-se simbolos diferentes para níveis diferentes.

* item 1
  + sub-item 1.1
  + sub-item 1.2
    - sub-item 1.1
  + sub-item 1.3
* item 2

### Listas numeradas

1. batatas
2. cebolas
3. alface

1. polvo
2. choco
3. lulas 

para criar sub-nivel

1. item 1
   1. item 1.1
   2. item 1.2
2. item 2

## Realces

_italico_ pode ser obtido metendo a palavra/frase pretendida entre um _ no inicio e outro _ no fim, utilizando um * no inicio e outro * no fim. _isto é italico_, *e *isto tambem*

__negrito__ pode ser obtido metendo a palavra/frase pretendida entre dois _ no inicio e outros dois _ no fim, utilizando dois * no inicio e outros dois * no fim. _isto é __negrito__ , e **isto tambem**

~~texto rasurado~~ está rasturado porque tem dois ~ no iniciomemoutros dois ~~ no fim

``texto de espaçamento fixo`` consegue-se metendo dois ` no inicio e dois ` no fim.

## Links

Para criar Links

* Link para um site: [GitHub](https://github.com)
* Link para uma secção na mesma página: [voltar para o inicio](#a-sintaxe-básica-do-markdown)
* Link para um ficheiro para o repositório [README](../blob/main/README.md)
* Link para outra página do wiki: [página da sintaxe da pagina extendida](Sintax-Extendida)

Utilizando links de referencia:

[GitHub]: http://github.com
[Google]: http://google.com
[Ualg]: http://ualg.com

Podem utilizar o [Site do Google][Google] para ober a informação sobre o [UALG][Ualg] e o [GitHub]

Inserir uma imagem é como um link, mas precedido de um ponto de exclamação !

![Ualg](https://eduportugal.eu/wp-content/uploads/2020/05/logo_ualg-institucional-263x263.png)

## Código

Para inserir código numa linha mete-se o código entre `print("hello world")` ...

Para inserir blocos de código de código mete-se entre ```(três)

```Python
if __name__ == '__name__':
    print("Hello World!")
```

## Citação de texto 

Para 'citar' um texto deve-se iniciar a linha com >

> era uma vez
> uma turma de TI
> que queria um intervalo
>
> deixei esta linha em branco
> antes desta