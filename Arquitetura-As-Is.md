## **Arquitetura identificada**
Utilização da arquitetura Redux:
* Todo o estado da aplicação armazenado em [store.js](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/blob/main/src/front-end/src/Store.js), em atenção ao princípio do Single source of truth.
* Alterações nos estados iniciadas pela emissão de _actions_ 
* Mudanças nos estados devolvidas pelos _reducers_

***

## **Design patterns identificados**
* **Stateless Components**: componentes sempre renderizam a mesma coisa ou apenas o que é passado para eles via props.
* **Render Props**: utilização dos props para compartilhar estados entre componente.
* **Controlled Components**: utilização dos componentes controlados para lidar com os estados dos formulários.
* **Observer**: os observers são os componentes que guardam o estado, assim, sempre que o slice do estado que o componente está observando muda, o componente é renderizado novamente. O observer observa apenas o slice relevante do estado da aplicação e é atualizado apenas quando necessário. 
* **Singleton**: utilização de apenas um store para a aplicação. Como foi utilizado o redux, só pode haver uma state tree, o que também é uma implementação do singleton.
* **Command**: o store atua como receiver, as actions como commands e os dispatchers como executors.
* **Adapter**: utilização de adapters para fazer a interface com os modelos de dados dos componentes da aplicação.
* **Decorator**: reutilização da lógica dos componentes renderizados. 
* **State**: componentes mudam de comportamento de acordo com seu estado.

***

## Estrutura do Projeto

Classes de modelo separadas (src/back-end/models) e classes de controle e de visualização juntas (src/front-end/components);

**Classes de modelo:**
* /src/back-end/models/adms.js
* /src/back-end/models/jogadores.js
* /src/back-end/models/partidas.js
* /src/back-end/models/times.js

**Classes de controle:**
* src/front-end/components/adms/AdmsSlice.js
* src/front-end/components/jogadores/JogadoresSlice.js
* src/front-end/components/partidas/PartidasSlice.js
* src/front-end/components/times/TimesSlice.js

**Classes de visão:**
* src/front-end/components/adms/FormAdm.js, TabelaAdms.js, LinhaAdm.js, VisualizarAdm.js, ListagemAdm.js e AdmSchema.js
* src/front-end/components/jogadores/FormJogador.js, TabelaJogadores.js, LinhaJogador.js, VisualizarJogador.js, ListagemJogador.js e JogadorSchema.js
* src/front-end/components/partidas/FormPartida.js,TabelaPartidas.js, LinhaPartida.js, VisualizarPartida.js, ListagemPartida.js e PartidaSchema.js
* src/front-end/components/times/FormTime.js, TabelaTimes.js, LinhaTime.js, VisualizarTime.js, ListagemTime.js e TimeSchema.js

**Testes de aceitação:**
* src/front-end/cypress/integration

***


### Descrição da Arquitetura

**Back-end:** model do projeto

|Componente | Responsabilidade|
|:------------:    |:-----------|
|Models| onde são definidos todos os atributos das models, ou seja, todas as informações de uma determinada tabela do banco de dados|
|Routes| onde estão definidas as rotas do projeto, que permitem a conexão do front-end com o back-end|

**Front-end:** view e control do projeto

|Arquivo/Componente | Responsabilidade|
|:------------:    |:-----------|
|App.js| arquivo raiz, que chama o restante do aplicativo na parte do front-end. Nele há o provider que recebe a store|
| Store.js| armazena o estado da aplicação, os reducers do slice lidam com as diferentes partes do estado|
|utils.js| onde ficam configurações que podem ser úteis e utilizáveis em várias partes do projeto (strings, rotas,etc)|
|components| onde estão os componentes funcionais e componentes de classe da aplicação separadas por funcionalidade|
| index.js|ponto de entrada da aplicação|

***

## **Diagrama de Componentes**

![](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/blob/main/docs/Component-Diagram.png)
[Diagrama de Componentes em alta resolução](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/blob/main/docs/Component-Diagram.png)
