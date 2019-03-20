# Informações acerca do site Clube FII

## Busca de comentários geral
Informações sobre como é feita a listagem de comentários. O TrendFII analisará por dia, portanto será filtrado. A URL para busca de comentários por período é:

- https://www.clubefii.com.br/comentarios_monitor?modo_filtro=true&cod=&cod_gru=0&des=&ape=&dat_ini=03/03/2019&dat_fim=03/03/2019&cod_ase=0&_=1551668607941
- https://www.clubefii.com.br/comentarios_monitor?modo_filtro=true&cod=&cod_gru=0&des=&ape=&dat_ini=03/03/2019&dat_fim=04/03/2019&cod_ase=0&_=1551669148418


## Nova URL para a busca de comentário em GERAL

- https://www.clubefii.com.br/comentarios_monitor?cod_gru=0&num_ase=2&cod_ase=0&id_msg=&cod_main_com=&_=1553010429593
O último parâmetro é um `timestamp JavaScript` .

- https://www.clubefii.com.br/comentarios_monitor?monitor=true&id_msg=&cod_main_com=&_=1553093717719


## Resposta de comentários
Para listar as respostas em um comentário basta requisitar em: https://www.clubefii.com.br/comentario_add_realtime_ajx?add_respostas=true

Passando no Formdata os valores

- codigo_comentario_pai: 101880 (id do comentário o qual se esta buscando as respostas)
- adiciona_resposta_a_cod_com: -1