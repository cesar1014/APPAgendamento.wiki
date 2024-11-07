# Diagrama de sequência


![Untitled diagram-2024-11-07-002856](https://github.com/user-attachments/assets/4b84f33e-1dcb-4901-b135-bf3683f32642)


## 1. Inicialização do Aplicativo
1. O usuário abre o aplicativo.
2. O aplicativo inicializa o banco de dados, verificando ou criando as tabelas necessárias (Ex.: agendamentos, serviços, colaboradores).
3. A **Tela Inicial** é renderizada, oferecendo opções de navegação ao usuário, como "Agendamentos", "Novo Agendamento", "Gerenciar Dados".

---

## 2. Visualização de Agendamentos
1. O usuário seleciona a opção **"Agendamentos"** na Tela Inicial.
2. A **Tela de Agendamentos** solicita, através da **API**, a lista de agendamentos armazenados no banco de dados.
   - A API consulta o banco de dados e retorna os agendamentos.
3. A Tela de Agendamentos exibe os dados recebidos da API ao usuário, apresentando a lista de agendamentos armazenados.

---

## 3. Criação de Novo Agendamento
1. O usuário decide criar um **novo agendamento** e seleciona a opção "Novo Agendamento" na Tela Inicial.
2. O usuário é redirecionado para a **Tela de Serviços**.
   - A API solicita a lista de **serviços** disponíveis no banco de dados.
   - A API retorna os serviços, que são exibidos na tela para o usuário escolher.
3. O usuário escolhe um **serviço** da lista apresentada.
4. O usuário é redirecionado para a **Tela de Colaboradores**.
   - A API solicita a lista de **colaboradores** disponíveis no banco de dados.
   - A API retorna os colaboradores, que são exibidos na tela para o usuário escolher.
5. O usuário seleciona um **colaborador**.
6. O usuário confirma o agendamento.
   - A API insere o novo agendamento no banco de dados.
   - A API retorna uma confirmação de sucesso para a tela.
7. A **Tela de Agendamentos** é atualizada para incluir o novo agendamento na lista exibida ao usuário.

---

## 4. Gerenciamento de Dados
1. O usuário pode acessar a **Tela de Gerenciamento** para gerenciar serviços, colaboradores ou agendamentos.
   - O usuário pode acessar as opções "Serviços", "Colaboradores" ou "Agendamentos" dentro da Tela de Gerenciamento.
2. Para cada uma dessas operações, a tela correspondente exibe os dados obtidos através da **API**.
3. O usuário pode **adicionar**, **editar** ou **excluir** itens (serviços, colaboradores ou agendamentos).
   - Ao adicionar ou editar, os dados são inseridos ou atualizados no banco de dados.
   - A API realiza essas operações de acordo com as solicitações do usuário.
4. As mudanças feitas (adições, edições ou exclusões) são refletidas no banco de dados através de chamadas à **API**.
5. A tela é atualizada para refletir as alterações feitas no banco de dados.

---



