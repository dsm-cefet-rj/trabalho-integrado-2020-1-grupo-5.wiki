## [**Tela 1 - Partidas**](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/wiki/Partidas)

#### **Cenário: Usuário busca uma partida em uma data que há partidas**
* Dado que o usuário está na "Tela 1 - Partidas" e busca uma partida em uma data que há partidas
* Quando o usuário selecionar o botão “📆“ 
* Então as partidas na data especificada são mostradas.

#### **Cenário: Usuário busca uma partida em uma data que não há partidas**
* Dado que o usuário está na "Tela 1 - Partidas" e busca uma partida em uma data que não há partidas
* Quando o usuário selecionar o botão “📆“ 
* Então não haverá partidas para serem mostradas.

#### **Cenário: Usuário clica para visualizar uma partida**
* Dado que o usuário está na "Tela 1 - Partidas"
* Quando o usuário selecionar uma partida
* Então será redirecionado  a “Tela 1.2 - Visualizar Partida” com os dados da partida especificada.

#### **Cenário: Usuário clica para modificar dados da partida**
* Dado que o usuário está na "Tela 1 - Partidas"
* Quando o usuário clica para modificar dados da partida
* Então será redirecionado a “Tela 1.1 - Nova Partida” com os dados da partida especificada já preenchidos.

#### **Cenário: Usuário clica para excluir uma partida**
* Dado que o usuário está na "Tela 1 - Partidas"
* Quando o usuário clica para excluir uma partida
* Então a partida será excluída.

#### **Cenário: Usuário clica para modificar dados da partida**
* Dado que o usuário está na "Tela 1 - Partidas"
* Quando o usuário clica para modificar dados da partida
* Então será redirecionado a “Tela 1.1 - Nova Partida” com os dados da partida especificada já preenchidos.

## [**Tela 1.1 - Nova Partida**](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/wiki/Nova-Partida)

#### **Cenário: Usuário acessa a tela de Nova Partida**
* Dado que o usuário está na "Tela 1 - Partidas"
* Quando o usuário clica em “Nova Partida”
* Então será redirecionado para “Tela 1.1 - Nova Partida”.

#### **Cenário: Usuário preenche os dropdowns**
* Dado que o usuário está na “Tela 1.1 - Nova Partida”
* Quando o usuário clica em nos menus dropdowns
* Então aparecerá apenas os dados correspondentes disponíveis no banco de dados.

#### **Cenário: Usuário clica para adicionar mais um jogador que participou da partida**

* Dado que o usuário está na “Tela 1.1 - Nova Partida”
* Quando o usuário clica em “➕”
* Então poderá adicionar um jogador que participou da partida.

#### **Cenário: Usuário preenche por completo o formulário e clica em Salvar**
* Dado que o usuário está na “Tela 1.1 - Nova Partida” e preencheu por completo o formulário
* Quando o usuário clica em “Salvar”
* Então a partida será salva no banco de dados e o usuário será redirecionado para “Tela 1 - Partidas”.
 
#### **Cenário: Usuário preenche ou não o formulário e clica em Cancelar**
* Dado que o usuário está na “Tela 1.1 - Nova Partida” e preencheu ou não o formulário
* Quando o usuário clica em “Cancelar”
* Então a partida não será salva no banco de dados e o usuário será redirecionado para “Tela 1 - Partidas”.

## [**Tela 1.2 - Visualizar Partida**](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/wiki/Visualizar-Partida)

#### **Cenário: Usuário clica em “Voltar” para retornar para a “Tela 1 - Partidas”**
* Dado que o usuário está na “Tela 1.2 - Visualizar Partida”
* Quando o usuário clica em “Voltar”
* Então será redirecionado para tela de “Tela 1 - Partidas”.

## [**Tela 2 - Ranking dos Jogadores**](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/wiki/Ranking)

#### **Cenário: Usuário acessa a Tela 2 - Ranking**
* Dado que o usuário está na “Tela 1 - Partidas” ou “Tela 3 - Cadastros”
* Quando o usuário clica em “Rankings”
* Então será redirecionado para “Tela 2 - Ranking”.

#### **Cenário: Usuário digita o nome de um jogador que está cadastrado**
* Dado que o usuário está na “Tela 2 - Ranking”
* Quando o usuário digita o nome de um jogador que está cadastrado
* Então a tabela retornará apenas o registro do jogador pesquisado.

### **Cenário: Usuário digita o nome de um jogador que não está cadastrado**
* Dado que o usuário está na “Tela 2 - Ranking”
* Quando o usuário digita o nome de um jogador que não está cadastrado
* Então a tabela não retornará nenhum registro.

## [**Tela 3 - Cadastros**](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/wiki/Cadastros)

#### **Cenário: Usuário acessa a Tela 3 - Cadastros**
* Dado que o usuário está na “Tela 1 - Partidas” ou “Tela 2 - Ranking”
* Quando o usuário clica em “Cadastros”
* Então será redirecionado para “Tela 3 - Cadastros”.

#### **Cenário: Usuário tenta acessar a Tela 3.1 - Jogadores**
* Dado que o usuário está na “Tela 3 - Cadastros”
* Quando o usuário clica em “Jogadores”
* Então será redirecionado para Tela 3.1 - Jogadores.

#### **Cenário: Usuário tenta acessar a Tela 3.2 - Times**

* Dado que o usuário está na “Tela 3 - Cadastros”
* Quando o usuário clica em “Times”
* Então será redirecionado para “Tela 3.1 - Times”.

## [**Tela 3.1 - Jogadores**](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/wiki/Jogadores)

#### **Cenário: Usuário clica para editar um jogador**
* Dado que o usuário está na “Tela 3.1 - Jogadores”
* Quando o usuário clicar para editar um jogador
* Então será redirecionado para a “Tela 3.1.1 - Novo Jogador” com os dados do jogador selecionado já preenchidos.

#### **Cenário: Usuário clica para excluir um jogador**
* Dado que o usuário está na “Tela 3.1 - Jogadores”
* Quando o usuário clicar para excluir um jogador
* Então o jogador será excluído.

#### **Cenário: Usuário clica para adicionar um jogador**
* Dado que o usuário está na “Tela 3.1 - Jogadores”
* Quando o usuário clicar em “Novo Jogador”
* Então será redirecionado para a “Tela 3.1.1 - Novo Jogador”

#### **Cenário: Usuário clica em “Voltar” para retornar para a “Tela 3 - Cadastros”**
* Dado que o usuário está na “Tela 3.1 - Jogadores”
* Quando o usuário clica em “Voltar”
* Então será redirecionado para “Tela 3 - Cadastros”

## [**Tela 3.1.1 - Novo Jogador**](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/wiki/Novo-Jogador)

#### **Cenário: Usuário preenche por completo o formulário e clica em Salvar**
* Dado que o usuário está na “Tela 3.1.1 - Novo Jogador” e preencheu por completo o formulário
* Quando o usuário clica em “Salvar”
* Então o jogador será salvo no banco de dados e o usuário será redirecionado para “Tela 3.1 - Jogadores”.

### **Cenário: Usuário preenche ou não o formulário e clica em Cancelar**
* Dado que o usuário está na “Tela 3.1 - Novo Jogador” e preencheu ou não o formulário
* Quando o usuário clica em “Cancelar”
* Então o jogador será salvo no banco de dados e o usuário será redirecionado para “Tela 3.1 - Jogadores”.

#### **Cenário: Usuário clica em “Voltar” para retornar para a “Tela 3.1 - Jogadores”**
* Dado que o usuário está na “Tela 3.1.1 - Novo Jogador”
* Quando o usuário clica em “Voltar”
* Então será redirecionado para “Tela 3.1 - Jogadores”

## [**Tela 3.2 - Times**](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/wiki/Times)

#### **Cenário: Usuário clica para editar um time**
* Dado que o usuário está na “Tela 3.2 - Times”
* Quando o usuário clicar para editar um time
* Então será redirecionado para a “Tela 3.2.1 - Novo Time” com os dados do time selecionado já preenchidos.

#### **Cenário: Usuário clica para excluir um time**
* Dado que o usuário está na “Tela 3.2 - Times”
* Quando o usuário clicar para excluir um time
* Então o time será excluído.

#### **Cenário: Usuário clica para adicionar um time**
* Dado que o usuário está na “Tela 3.2 - Times”
* Quando o usuário clicar em “Novo Time”
* Então será redirecionado para a “Tela 3.2.1 - Novo Time”

#### **Cenário: Usuário clica em “Voltar” para retornar para a “Tela 3 - Cadastros”**
* Dado que o usuário está na “Tela 3.2 - Times”
* Quando o usuário clica em “Voltar”
* Então será redirecionado para “Tela 3 - Cadastros”

## [**Tela 3.2.1 - Novo Time**](https://github.com/dsm-cefet-rj/trabalho-integrado-2020-1-grupo-5/wiki/Novo-Time)

#### **Cenário: Usuário tenta adicionar imagem que será usada como ícone do time**
* Dado que o usuário está na “Tela 3.2.1 - Novo Time”
* Quando o usuário clica em “Adicionar uma imagem”
* Então a imagem será salva e usada como ícone do time na página de partidas.

#### **Cenário: Usuário preenche por completo o formulário e clica em Salvar**
* Dado que o usuário está na “Tela 3.2.1 - Novo Time” e preencheu por completo o formulário
* Quando o usuário clica em “Salvar”
* Então o jogador será salvo no banco de dados e o usuário será redirecionado para “Tela 3.2 - Times”.

#### **Cenário: Usuário preenche ou não o formulário e clica em Cancelar**
* Dado que o usuário está na “Tela 3.2.1 - Novo Time” e preencheu ou não o formulário
* Quando o usuário clica em “Cancelar”
* Então o jogador será salvo no banco de dados e o usuário será redirecionado para “Tela 3.2 - Times”.

#### **Cenário: Usuário clica em “Voltar” para retornar para a “Tela 3.2 - Times”**
* Dado que o usuário está na “Tela 3.2.1 - Novo Time”
* Quando o usuário clica em “Voltar”
* Então será redirecionado para “Tela 3.2 - Times“

## **Requisitos não-funcionais**

#### **Cenário: Usuário clica para acessar uma nova tela**
* Dado que o usuário está em uma tela
* Quando o usuário tenta acessar uma nova tela
* Então deverá ver a nova tela em até 5 segundos

#### **Cenário: Usuário cria ou edita dados da partida**
* Dado que o usuário está na “Tela 1.1 - Nova Partida”
* Quando o usuário clica para modificar dados da partida
* Então será a partida será salva no banco de dados e o usuário será redirecionado para a “Tela 1 - Partidas”, em até 5 segundos

#### **Cenário: Usuário cria ou edita dados de jogadores**
* Dado que o usuário está na “Tela 3.1.1 - Novo Jogador” e preencheu por completo o formulário
* Quando o usuário clica em “Salvar”
* Então o jogador será salvo no banco de dados e o usuário será redirecionado para “Tela 3.1 - Jogadores”, em até 5 segundos 
 
#### **Cenário: Usuário cria novo time**
* Dado que o usuário está na “Tela 3.2.1 - Novo Time”, preencheu por completo o formulário e salvou uma imagem
* Quando o usuário clica em “Salvar”
* Então o time será salvo no banco de dados e o usuário será redirecionado para “Tela 3.2 - Times”, em até 5 segundos

#### **Cenário: Usuário edita dados de times sem alterar a imagem**
* Dado que o usuário está na “Tela 3.1.1 - Novo Jogador” e preencheu por completo o formulário
* Quando o usuário clica em “Salvar”
* Então o jogador será salvo no banco de dados e o usuário será redirecionado para “Tela 3.1 - Jogadores”, em até 5 segundos

#### **Cenário: Usuário tenta adicionar ou modificar imagem que será usada como ícone do time**
* Dado que o usuário está na “Tela 3.2.1 - Novo Time”, para criar ou editar um registro
* Quando o usuário clica em “Adicionar uma imagem”
* Então a imagem será salva no banco de dados, em até 10 segundos, e o usuário permanecerá na “Tela 3.2.1 - Novo Time”











