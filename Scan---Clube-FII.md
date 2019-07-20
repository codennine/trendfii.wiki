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


# NOVO SCAN
Novidades acerca dos comentários 

Nos comentários é possível ver que um timestamp JS é enviado (1563589048805)

[https://clubefii.com.br/comentarios_monitor?monitor=true&id_msg=&cod_main_com=&_=1563589546920]

Ao rolar a página é feita uma chamada ao endpoint

	https://clubefii.com.br/comentario_add_realtime_ajx?carrega_mais_comentarios=true&monitor=true&discussao_geral=&cod=NU1&cod_gru=&id_msg=


Gerenciamento de estado acontece no window

- window.data_ultima_msg_exibida



- BUSCANDO RESPOSTAS DE UM COMENTÁRIO


        function  adiciona_respostas_de_comentario_especifico_ajax(cod_com,op_e_vincular_cod_res) {
           
            if ( $('#btn_exibir_res_'  + cod_com).css('cursor') == 'wait') return false;

            $('#btn_exibir_res_'  + cod_com).css('cursor',"wait"); 

            $('#btn_exibir_res_'  + cod_com).css('background-image','url(/jquery/css/imagens_clube_fii/buff_circular_branco_g.gif)');
            $.post("/comentario_add_realtime_ajx?add_respostas=true", {
                codigo_comentario_pai: cod_com,
                adiciona_resposta_a_cod_com: -1
            },

    function (data, status) {
        //  alert(data);
        //$('#container_todos_comentarios').prepend(data);

        $('#container_respostas_com_' + cod_com).html('');

        $('#btn_exibir_res_'  + cod_com).css('cursor',"pointer");
     
        $('#btn_exibir_res_' + cod_com).hide(); 
        $('#container_respostas_com_' + cod_com).slideDown(1000);
        $('#container_respostas_com_' + cod_com).append(data);
        
        if (hasValue(op_e_vincular_cod_res)) { ir_para_comentario(op_e_vincular_cod_res); }

       
    });