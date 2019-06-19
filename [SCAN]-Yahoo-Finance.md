## Buscando a cotação
Para buscar a cotação no Yahoo finance basta fazer uma chamada para a seguinte URL https://finance.yahoo.com/quote/ENBR3.SA?p=ENBR3.SA&.tsrc=fin-srch. O HTML retornado contém o preço da cotação em um elemento que tem o atributo **data-reactid** que tem como valor **34** (`data-reactid="34"`).

Até então, notou-se que será sempre o quarto encontrado. O `data-reactid="35"` sendo o segundo encontrado, contém a variação.