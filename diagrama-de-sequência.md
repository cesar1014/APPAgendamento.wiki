
![Untitled diagram-2024-10-16-220550](https://github.com/user-attachments/assets/ccdfce58-1363-4102-819e-7c70bdbc3fbc)


# Inicialização do Aplicativo:

1. O usuário abre o aplicativo.
2. O aplicativo inicializa o banco de dados, verificando ou criando as tabelas necessárias.
3. A Tela Inicial é renderizada, oferecendo opções de navegação ao usuário.

# Visualização de Agendamentos:

1. O usuário seleciona a opção "Agendamentos" na Tela Inicial.
2. A Tela de Agendamentos solicita, através da API, a lista de agendamentos armazenados no banco de dados.
3. A API consulta o banco e retorna os agendamentos para a tela, que os exibe ao usuário.

# Criação de Novo Agendamento:

1. O usuário decide criar um novo agendamento.
2. Navega para a **Tela de Serviços**, onde a API busca a lista de serviços disponíveis no banco de dados.
3. O usuário escolhe um serviço e, em seguida, navega para a **Tela de Colaboradores**, que solicita a lista de colaboradores da API.
4. Após selecionar um colaborador, o usuário confirma o agendamento.
5. A API insere o novo agendamento no banco de dados e retorna uma confirmação para a tela.

# Gerenciamento de Dados:

1. O usuário pode acessar a tela de gerenciamento para gerenciar serviços, colaboradores ou agendamentos.
2. Para cada uma dessas operações, a tela correspondente exibe os dados obtidos através da API.
3. O usuário pode adicionar, editar ou excluir itens, e essas ações são refletidas no banco de dados através de chamadas à API.

Essas etapas cobrem o processo de interação entre o usuário, as telas do aplicativo, a API e o banco de dados