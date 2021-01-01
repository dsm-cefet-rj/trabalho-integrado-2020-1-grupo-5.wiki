**Táticas escolhidas para atendimento aos requisitos não-funcionais:

Perspectiva de Segurança:
O sistema está realizando a autenticação por meio de JWT (JSON Web Token), entretanto não existe uma página de login e o sistema não está sendo bloqueado de ser acessado por usuários não logados justamente por essa ausência de uma forma de realizar o login, consequentemente, os recursos e as telas não possuem definição de nível de acesso de usuários (qualquer usuário pode realizar qualquer ação no sistema).

Tática de segurança:
Criar uma classe com a função de State e definir atributos de estado para essa classe de forma a armazenar se o usuário está logado no sistema ou não, as demais telas irão consultar um objeto dessa classe e exibir suas funcionalidades de acordo com o estado do objeto: permitir o uso das funcionalidades quando o usuário está logado ou impedir a exibição exigindo que a autenticação seja realizada.

Perspectiva de Performance e Escalabilidade:
O sistema usa como base de dados um banco local MongoDB e muitas das suas telas não estão preparadas para uma possível escalabilidade, caixas de seleção simples que ficarão difíceis de usar com muitas opções, ausência de paginação na listagem de elementos, por exemplo.

Tática de Performance e Escalabilidade:
Preparar as páginas de listagem para exibirem um número finito de elementos e quando este número for ultrapassado, dividir a exibição com o uso de paginação.
