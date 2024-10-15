# Requisitos Funcionais do Sistema de Agendamentos

## 1. Cadastro de Agendamentos
- **RF1:** O sistema deve permitir que o usuário crie um novo agendamento, informando nome, telefone, descrição do serviço, data e hora.
- **RF2:** O sistema deve validar os dados do agendamento, garantindo que o nome e o telefone sejam preenchidos e que o telefone siga o formato específico (11 dígitos).

## 2. Edição de Agendamentos
- **RF3:** O sistema deve permitir que o usuário edite um agendamento existente, atualizando nome, telefone, descrição do serviço, data e hora.
- **RF4:** Ao editar um agendamento, o sistema deve ignorar a verificação de conflito de horários para o próprio agendamento em edição.

## 3. Exclusão de Agendamentos
- **RF5:** O sistema deve permitir que o usuário exclua um agendamento existente, removendo-o do banco de dados.
- **RF6:** O sistema deve exibir uma confirmação ao usuário antes de realizar a exclusão de um agendamento.

## 4. Listagem de Agendamentos
- **RF7:** O sistema deve exibir uma lista de todos os agendamentos cadastrados, ordenados por data e hora.
- **RF8:** O sistema deve permitir que o usuário visualize detalhes de um agendamento ao tocar em sua linha na lista.

## 5. Navegação
- **RF9:** O sistema deve permitir a navegação entre a tela inicial (listagem de agendamentos) e a tela de agendamento (para criar ou editar agendamentos).
- **RF10:** O sistema deve permitir que o usuário retorne à tela anterior a partir da tela de agendamentos.

## 6. Feedback ao Usuário
- **RF11:** O sistema deve exibir mensagens de feedback (como alertas) após operações de sucesso ou erro, como ao salvar ou excluir um agendamento.
- **RF12:** O sistema deve informar ao usuário se o horário selecionado já está ocupado por outro agendamento.

## 7. Persistência de Dados
- **RF13:** O sistema deve armazenar todos os agendamentos em um banco de dados SQLite, permitindo acesso persistente mesmo após o fechamento do aplicativo.
- **RF14:** O sistema deve carregar os agendamentos do banco de dados ao iniciar a aplicação, exibindo-os na tela inicial.

## 8. Data e Hora
- **RF15:** O sistema deve permitir que o usuário selecione uma data futura para o agendamento, rejeitando datas passadas.
- **RF16:** O sistema deve permitir que o usuário selecione um horário para o agendamento a partir de uma lista pré-definida (por exemplo, das 08:00 às 20:00).

