## Sugestões de arquitetura

* Criar fábrica de reducers, usando o Strategy pattern, evitando, assim, a repetição desnecessária de código. Com isso, para criar os múltiplos reducers para lidar com os diferentes _state slices_, pode ser criada uma fábrica de reducers usando um mapa de strategies.
* Concentrar as rotas em um único arquivo e separar as responsabilidades de controle em um módulo controllers separado.
* Criar um módulo middleware para validações e para servir de fallback para possíveis erros nas requisições.


***
## Estrutura do Projeto

A estrutura adotada é adequada para um projeto do tipo _Single Page Application_; contudo, as routes no back-end estão carregadas de responsabilidades. Assim, nossa sugestão é de manter a configuração das routes em um único arquivo e criar um módulo controllers e outro módulo middleware, conforme abaixo: 

**src/back-end:**

* models/
* controllers/
* middlewares/
* routes.js


**src/front-end:**

1. Implementar um MVC respeitando as divisões de classes por suas responsabilidades.

2. Dividir a pasta /src/front-end/components em 3 sub-pastas, mesclando com a pasta /src/back-end criando as pastas models, controllers, views:
  * src/
     * models/
     * controllers/
     * views/


 Models:
* adms.js
* jogadores.js
* partidas.js
* times.js

 Controllers:
* adms.js(pasta routes), AdmsSlice.js
* jogadores.js(pasta routes), JogadoresSlice.js
* partidas.js(pasta routes), PartidasSlice.js
* times.js(pasta routes), TimesSlice.js

 Views:
* FormAdm.js, TabelaAdms.js, LinhaAdm.js, VisualizarAdm.js, ListagemAdm.js
* FormJogador.js, TabelaJogadores.js, LinhaJogador.js, VisualizarJogador.js, ListagemJogador.js
* FormPartida.js,TabelaPartidas.js, LinhaPartida.js, VisualizarPartida.js, ListagemPartida.js
* FormTime.js, TabelaTimes.js, LinhaTime.js, VisualizarTime.js, ListagemTime.js


3. Incorporar as classes Linha*.js e Tabela*.js nas classes Listagem*.js.

4. Definir uma super classe que será uma interface para as classes Slices.


Motivações:
1. Facilitar a localização dos códigos em correspondência com as suas responsabilidades;
2. Adequar e padronizar a localização dos arquivos;
3. A classe Listagem contém a Tabela, que contém uma coleção de Linhas, toda a listagem de elementos deve ser feita em uma só classe para facilitar a manutenção e evolução do sistema.
4. Padronizar os métodos que as classes Slices possuirão de forma a manter a semelhança entre as funcionalidades que elas possuem e prevenir a repetição de código desnecessária.


* Diagrama de Componentes da arquitetura sugerida:
![](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/blob/main/docs/Component_Diagram_to_be.png)

[- Diagrama de componentes to-be em alta resolução](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/blob/main/docs/Component_Diagram_to_be.png)