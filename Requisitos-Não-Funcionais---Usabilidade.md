## **10 Heurísticas de Usabilidade para Design de Interface de Usuário**

#### _São chamadas de heurísticas porque abordam regras de ouro, que são princípios ou critérios amplamente utilizados derivados da experiência, embora carente de fundamento científico e não necessariamente preciso._

***

### 1. Visibilidade do Status do Sistema

| Definição  |
|:-----------|
|Manter usuário informado sobre o que está acontecendo. Essa informação é passada por meio de feedbacks pelos quais os usuários aprenderam os resultados das suas interações e determinarão seus pŕoximos passos.|

|Pontos que já foram implementados|Propostas de implementação|Links úteis |
|:------------    |:-----------|:-----------:|
| Animação ao clicar nos botões |Incluir Tooltips nos botões |[React Tooltip](https://wwayne.github.io/react-tooltip/)|
| |Animação de carregamento/recarregamento da página|[Bootstrap Overlays](https://react-bootstrap.github.io/components/overlays/)|
| |Dialog box para cada ação realizada (Ex: Jogador removido com sucesso!)|[Material-UI Tooltips](https://material-ui.com/components/tooltips/)|

***

### 2. Combinação entre sistema e mundo real

| Definição  |
|:-----------|
|Falar a "língua do usuário", com palavras e frases familiares, ao invés de termos técnicos. Quando o design da aplicação segue convenções do mundo real e corresponde aos mapeamento natural, que visa reduzir a necessidade de qualquer informação da memória de um usuário para executar uma tarefa, é mais fácil para que os usuários aprendam e lembrem de como a interface funciona. Essa construção ajuda a experiência ser intuitiva.|

|Pontos que já foram implementados|
|:------------    |
|Nomes e ícones intuitivos associados às funções/botões
Nomes e ícones intuitivos associados às páginas.|

***

### 3. Controle do usuário e liberdade

| Definição  |
|:-----------|
|Usuários frequentemente fazem ações por engano. É necessário uma "saída de emergência" para que saiam dessas ações indesejadas sem que passem por um extenso processo.|

|Pontos que já foram implementados|Propostas de implementação|
|:------------    |:-----------|
|Botões Cancelar em todas as operações de cadastro|Possibilidade de desfazer a ação executada (Undo)|
|Botão de Sair está visível o tempo inteiro|
|Botões de exclusão de itens (jogadores, times, etc) de fácil visibilidade|

***

### 4. Consistência e padrões

| Definição  |
|:-----------|
|Evitar dúvidas sobre consistência dos termos e ações seguindo padrões da indústria e da plataforma. Falhar em manter a consistência pode aumentar o esforço cognitivo, que se refere ao nível de utilização de recursos psicológicos como memória, atenção, percepção, representação de conhecimento, raciocínio e criatividade na resolução de problemas, forçando o usuário a aprender algo novo.|

|Pontos que já foram implementados|Propostas de implementação|
|:------------    |:-----------|
|Botão de Sanduíche de Menu lateral padrão e intuitivo|Página inicial ser a de Perfil|
|Contraste de cores entre contraste de operações ex: Salvar/Cancelar|

***

### 5. Prevenção de erros

| Definição  |
|:-----------|
|Implementar um bom design para prevenir que problemas ocorram
Erro do tipo _Slip_: Inconscientemente causado por falta de atenção
Erro do tipo _Mistake_: Ocorre conscientemente baseado no modelo mental do usuário e no design da interface|

|Pontos que já foram implementados|
|:------------    |
|Campos obrigatórios e instruções de preenchimento de formulário
Só é possível cadastrar itens com datas anteriores a do dia atual
Caixa de confirmação de exclusão de itens|

***

### 6. Reconhecer no lugar de relembrar

| Definição  |
|:-----------|
|O usuário não deve ter que lembrar informações de uma parte da interface para utilizar outra. As informações para utilizar a aplicação deve estar visível ou de fácil acesso qual necessário.|

|Pontos que já foram implementados|
|:------------    |
|Os menus são interligados, por exemplo, para adicionar uma partida, aparece todos os jogadores e times cadastrados.|

***

### 7. Flexibilidade e eficiência de uso

| Definição  |
|:-----------|
|Atalhos e customizações podem aumentar a velocidade de interação entre a aplicação e o usuário(experiente ou não) que possibilita a flexibilização do seu método de usabilidade.|

|Pontos que já foram implementados|Propostas de implementação|
|:------------    |:-----------|
|Dois tipos de usuários: Adms e “usuários comuns” e uma visualização para cada|Atalhos no teclado para adicionar rapidamente um item independente da tela atual.|

***

### 8. Design estético e minimalista

| Definição  |
|:-----------|
|A interface não deve conter informações irrelevantes ou que raramente são utilizadas. Priorize o conteúdo e as funções principais da aplicação.|

|Pontos que já foram implementados|
|:------------    |
|Bem direto e objetivo, não há informações irrelevantes.
Design limpo, utilizando bem as cores e os elementos CSS.|

***

### 9. Ajudar usuários a reconhecer, diagnosticar e recuperar de erros

| Definição  |
|:-----------|
|As mensagens de erro devem explicitar claramente o problema e sugerir uma solução.|

|Pontos que já foram implementados| Exemplo da implementação|
|:------------    |:----------- |
|Quando não há itens cadastrados um texto claro é exibido.|“Não existem ____ a serem exibidos.”|
|Quando os itens estão carregando um texto é exibido.|“Carregando os ______…”|

***

### 10. Ajuda e documentação

| Definição  |
|:-----------|
|O melhor é que um sistema não precisa de explicações adicionais. Entretanto, caso seja necessário um documento para ajudar os usuário a entender como completar as tarefas, o seu conteúdo deve ser fácil de entender, pesquisar e ser focado nas tarefas do usuário.|

|Propostas de implementação|
|:------------    |
|Página de ajuda com pequena descrição da aplicação no geral e de cada funcionalidade.
Na fase de desenvolvimento, uma documentação de como preparar o sistema e rodar na própria máquina para facilitar essa etapa para os integrantes do projeto de outras áreas.|