# Perfil de acesso: ADM

![](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/blob/main/docs/prototipo_futadm/Perfil%20de%20Acesso:%20ADM/Nova%20Partida.png)

| Nome na tela          | id    |Faixa de valores|
| ------------- | ------------- |----------------|
| Voltar        |voltar_partidas|
| Data          |data_partida   |
| Árbitro       |arbitro_partida|String [50]
| Local         |local_partida  |String [50]
| Time A        |time_A         |String[50]
| [Gols do time A]              |gols_time_A    |Numeric: 0-99
| Time B        |time_B         |String[50]
| [Gols do Time B]           |gols_time_B    |Numeric: 0-99
|   Jogador     |jogador_A      |String[50]
|    Gols       |gols_jogador_A |Numeric: 0-99
|    Jogador    |jogador_B      |String[50]
|    Gols       |gols_jogador_B |Numeric: 0-99
|    + [A]      |adiciona_jogador_A|
|    + [B]      |adiciona_jogador_B|
|  Salvar       | salva_partida |
|  Cancelar   | cancela_partida |

[Casos de Teste de Aceitação - Editar e Adicionar Partida](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/blob/main/src/front-end/cypress/integration/alterar_partidas.feature)