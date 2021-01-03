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

* components/
* reducer-factory.js
* store.js
* utils.js


**Motivações:**
1. Promover a divisão de responsabilidades de forma a não sobrecarregar os componentes da aplicação;
2. Facilitar a localização dos códigos em correspondência com as suas responsabilidades a partir da divisão dos módulos de acordo com suas responsabilidades;
2. Adequar e padronizar a localização dos arquivos;
4. Padronizar os métodos que as classes Slices possuirão de forma a manter a semelhança entre as funcionalidades que elas possuem e prevenir a repetição de código desnecessária.


## **Diagrama de Componentes da arquitetura sugerida**
![](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/blob/main/docs/Component_Diagram_to_be.png)

[- Diagrama de componentes to-be em alta resolução](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/blob/main/docs/Component_Diagram_to_be.png)