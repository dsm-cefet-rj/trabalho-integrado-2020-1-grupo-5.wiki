# Perfil de acesso: ADM

![](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/blob/main/docs/prototipo_futadm/Perfil%20de%20Acesso:%20ADM/Nova%20Partida.png)

| Nome na tela          | id    |Faixa de valores              |Obrigatório|
| ------------- | ------------- |------------------------------|-----------|
| Voltar        |voltar_partidas|
| Data          |data_partida   |Data: 01/01/2018-data atual   |Obrigatório
| Árbitro       |arbitro_partida|String: 1-50 caracteres       |Obrigatório
| Local         |local_partida  |String: 1-50 caracteres       |Obrigatório
| Time A        |time_A         |String: 1-50 caracteres       |Obrigatório
| [Gols do time A]              |gols_time_A    |Numeric: 0-99 |Obrigatório
| Time B        |time_B         |String: 1-50 caracteres       |Obrigatório
| [Gols do Time B]           |gols_time_B    |Numeric: 0-99    |Obrigatório
|   Jogador     |jogador_A      |String: 1-50 caracteres       |Obrigatório
|    Gols       |gols_jogador_A |Numeric: 0-99                 |Obrigatório
|    Jogador    |jogador_B      |String: 1-50 caracteres       |Obrigatório
|    Gols       |gols_jogador_B |Numeric: 0-99                 |Obrigatório
|    + [A]      |adiciona_jogador_A|
|    + [B]      |adiciona_jogador_B|
|  Salvar       | salva_partida |
|  Cancelar   | cancela_partida |

[Casos de Teste de Aceitação - Editar e Adicionar Partida](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/blob/main/src/front-end/cypress/integration/alterar_partidas.feature)