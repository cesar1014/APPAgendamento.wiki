# Requisitos Funcionais e Funcionalidades

## 1. Tela Bem-Vindo
**Requisito Funcional:**
- A tela de boas-vindas será exibida assim que o aplicativo for iniciado. O usuário deve ser saudado com uma mensagem e, ao pressionar o botão "Iniciar", o aplicativo deve navegar para a tela principal.

**Funcionalidade:**
- Exibir uma mensagem de boas-vindas.
- Permitir navegação para a tela principal do aplicativo.

---

## 2. Tela de Inicialização
**Requisito Funcional:**
- Ao iniciar o aplicativo, a tela de inicialização deve carregar as configurações iniciais do sistema, incluindo a configuração de temas e dados persistentes. O usuário deve visualizar uma tela de carregamento até que o processo de inicialização esteja completo.

**Funcionalidade:**
- Inicializar as configurações do aplicativo, incluindo persistência de dados.
- Exibir uma tela de carregamento durante o processo de inicialização.

---

## 3. Tela de Introdução
**Requisito Funcional:**
- O aplicativo deve exibir uma introdução interativa ou tutorial para o usuário, com a opção de pular a introdução. Caso o usuário não queira assistir ao tutorial, ele pode pular e ser direcionado para a tela principal.

**Funcionalidade:**
- Iniciar um tutorial de introdução.
- Permitir que o usuário pule a introdução e vá diretamente para a tela inicial.

---

## 4. Tela Gerenciar
**Requisito Funcional:**
- A tela de gerenciamento deve centralizar as funções de navegação do aplicativo, permitindo que o usuário gerencie serviços, colaboradores e atendimentos concluídos. O usuário poderá navegar para as respectivas telas para gerenciar esses itens.

**Funcionalidade:**
- Navegar para a tela de serviços.
- Navegar para a tela de colaboradores.
- Navegar para a tela de atendimentos concluídos.

---

## 5. Tela Inicial
**Requisito Funcional:**
- A tela inicial deve exibir uma lista de agendamentos do usuário e permitir que ele realize ações como aplicar filtros por data, editar, excluir ou iniciar atendimentos. O sistema deve carregar os agendamentos ao iniciar e permitir que o usuário realize essas ações de forma intuitiva.

**Funcionalidade:**
- Carregar e exibir agendamentos do usuário.
- Aplicar filtro por data nos agendamentos.
- Editar, excluir ou iniciar atendimento para um agendamento.

---

## 6. ThemeContext
**Requisito Funcional:**
- O aplicativo deve permitir a alternância entre temas claro e escuro. O tema preferido deve ser persistido, para que a escolha do usuário seja mantida em sessões subsequentes.

**Funcionalidade:**
- Alternar entre tema claro e escuro.
- Persistir a escolha do tema no armazenamento local.

---

## 7. AsyncStorage
**Requisito Funcional:**
- O aplicativo deve permitir a persistência de dados, como preferências do usuário. O AsyncStorage será utilizado para salvar e recuperar valores persistentes, como configurações de tema ou preferências do usuário.

**Funcionalidade:**
- Salvar e recuperar dados no armazenamento local.

---

## 8. SQLite
**Requisito Funcional:**
- O sistema deve utilizar um banco de dados SQLite para armazenar e gerenciar as informações do aplicativo, como agendamentos, serviços, colaboradores e atendimentos. O banco de dados deve permitir operações de CRUD (criar, ler, atualizar, excluir) para essas informações.

**Funcionalidade:**
- Criar e gerenciar tabelas do banco de dados.
- Realizar operações de CRUD nos dados do banco, como agendamentos, serviços, colaboradores, etc.

---

## 9. Tela Agendamento
**Requisito Funcional:**
- A tela de agendamento deve permitir que o usuário crie, edite e valide agendamentos. O sistema deve carregar serviços e colaboradores disponíveis para agendar, além de validar os campos do formulário antes de salvar ou editar um agendamento.

**Funcionalidade:**
- Criar e editar agendamentos.
- Validar campos de entrada.
- Exibir notificações de sucesso ou erro.

---

## 10. Tela Colaboradores
**Requisito Funcional:**
- O usuário deve ser capaz de adicionar, editar e excluir colaboradores na tela de colaboradores. O sistema também deve permitir carregar e exibir a lista de colaboradores disponíveis.

**Funcionalidade:**
- Adicionar, editar e excluir colaboradores.
- Carregar a lista de colaboradores.

---

## 11. Tela Atendimento
**Requisito Funcional:**
- A tela de atendimento deve permitir que o usuário inicie um atendimento para um agendamento. O sistema deve exibir detalhes do agendamento e permitir edições antes do início do atendimento.

**Funcionalidade:**
- Iniciar atendimento para um agendamento.
- Editar agendamento antes de iniciar o atendimento.
- Exibir detalhes do agendamento.

---

## 12. Tela Atendimentos Concluídos
**Requisito Funcional:**
- O sistema deve permitir que o usuário visualize, filtre e gerencie atendimentos já concluídos. O usuário poderá editar ou excluir atendimentos concluídos e aplicar filtros para buscar atendimentos por data.

**Funcionalidade:**
- Exibir atendimentos concluídos.
- Aplicar filtros de data para encontrar atendimentos concluídos.
- Editar ou excluir atendimentos concluídos.

---

## 13. Tela Serviços
**Requisito Funcional:**
- A tela de serviços deve permitir ao usuário adicionar, editar e excluir serviços oferecidos pelo estabelecimento. O sistema também deve carregar e exibir os serviços disponíveis.

**Funcionalidade:**
- Adicionar, editar e excluir serviços.
- Carregar e exibir serviços disponíveis.

---

## 14. Tela Clientes Atendidos
**Requisito Funcional:**
- O usuário deve ser capaz de visualizar e filtrar clientes atendidos, bem como acessar informações detalhadas sobre cada cliente e os atendimentos realizados.

**Funcionalidade:**
- Listar clientes atendidos.
- Aplicar filtros por data e outros critérios.
- Exibir informações detalhadas de cada cliente.

---

## 15. SettingsScreen
**Requisito Funcional:**
- A tela de configurações do estabelecimento deve permitir ao usuário atualizar as informações do estabelecimento, como nome, telefone, endereço e logotipo. O sistema deve validar as entradas e permitir a atualização das informações.

**Funcionalidade:**
- Atualizar dados do estabelecimento, como nome e logotipo.
- Validar entradas de dados.
- Exibir notificações de sucesso ou erro.

---

