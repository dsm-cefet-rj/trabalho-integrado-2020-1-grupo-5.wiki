Sugestões de arquitetura:

- Implementar um MVC respeitando as divisões de classes por suas responsabilidades.
- Dividir a pasta /src/front-end/components em 3 sub-pastas, mesclando com a pasta /src/back-end criando as pastas models, controllers, views:
  * src/
     * models/
     * controllers/
     * views/

 Models:
* /src/back-end/models/Adms.js
* /src/back-end/models/Jogadores.js
* /src/back-end/models/Partidas.js
* /src/back-end/models/Times.js

 Controllers:
* src/front-end/components/adms/AdmSchema.js e AdmsSlice.js
* src/front-end/components/jogadores/JogadorSchema.js e JogadoresSlice.js
* src/front-end/components/partidas/PartidaSchema.js e PartidasSlice.js
* src/front-end/components/times/TimeSchema.js e TimesSlice.js

 Views:
* src/front-end/components/adms/FormAdm.js, TabelaAdms.js, LinhaAdn.js, VisualizarAdm.js, ListagemAdm.js
* src/front-end/components/jogadores/FormJogador.js, TabelaJogadores.js, LinhaJogador.js, VisualizarJogador.js, ListagemJogador.js
* src/front-end/components/partidas/FormPartida.js,TabelaPartidas.js, LinhaPartida.js, VisualizarPartida.js, ListagemPartida.js
* src/front-end/components/times/FormTime.js, TabelaTimes.js, LinhaTime.js, VisualizarTime.js, ListagemTime.js



