# Requisitos Funcionais para Sistema de Agendamentos

## 1. Cadastro de Agendamentos
- **RF1**: O sistema deve permitir que o usuário crie um novo agendamento, informando nome, telefone, descrição do serviço, data e hora.
  - Implementação: O componente de criação de agendamento deve incluir campos para entrada de nome, telefone, descrição do serviço, e seleção de data e hora.

- **RF2**: O sistema deve validar os dados do agendamento, garantindo que o nome e o telefone sejam preenchidos e que o telefone siga o formato específico (11 dígitos).
  - Implementação: Adicionar validações antes de salvar o agendamento, exibindo mensagens de erro em caso de dados inválidos.

## 2. Edição de Agendamentos
- **RF3**: O sistema deve permitir que o usuário edite um agendamento existente, atualizando nome, telefone, descrição do serviço, data e hora.
  - Implementação: A tela de edição deve carregar os dados existentes e permitir a atualização.

- **RF4**: Ao editar um agendamento, o sistema deve ignorar a verificação de conflito de horários para o próprio agendamento em edição.
  - Implementação: Adicionar lógica para permitir que o agendamento em edição possa ser salvo, mesmo que coincida com outro.

## 3. Exclusão de Agendamentos
- **RF5**: O sistema deve permitir que o usuário exclua um agendamento existente, removendo-o do banco de dados.
  - Implementação: O botão de excluir deve chamar a função que remove o agendamento do banco de dados.

- **RF6**: O sistema deve exibir uma confirmação ao usuário antes de realizar a exclusão de um agendamento.
  - Implementação: Usar `Alert.alert` para confirmar a exclusão, como já está presente no código.

## 4. Listagem de Agendamentos
- **RF7**: O sistema deve exibir uma lista de todos os agendamentos cadastrados, ordenados por data e hora.
  - Implementação: A lista deve ser alimentada pelos agendamentos obtidos do banco de dados, ordenados corretamente.

- **RF8**: O sistema deve permitir que o usuário visualize detalhes de um agendamento ao tocar em sua linha na lista.
  - Implementação: Adicionar uma função que navega para uma tela de detalhes ao tocar em um agendamento.

## 5. Navegação
- **RF9**: O sistema deve permitir a navegação entre a tela inicial (listagem de agendamentos) e a tela de agendamento (para criar ou editar agendamentos).
  - Implementação: O componente de navegação deve incluir as rotas adequadas para cada tela.

- **RF10**: O sistema deve permitir que o usuário retorne à tela anterior a partir da tela de agendamentos.
  - Implementação: Incluir um botão "Voltar" nas telas de agendamento.

## 6. Feedback ao Usuário
- **RF11**: O sistema deve exibir mensagens de feedback (como alertas) após operações de sucesso ou erro, como ao salvar ou excluir um agendamento.
  - Implementação: Usar a biblioteca `Toast` para exibir mensagens de sucesso ou erro, como já implementado no código.

- **RF12**: O sistema deve informar ao usuário se o horário selecionado já está ocupado por outro agendamento.
  - Implementação: Antes de salvar um agendamento, verificar se o horário já está ocupado e exibir uma mensagem de erro.

## 7. Persistência de Dados
- **RF13**: O sistema deve armazenar todos os agendamentos em um banco de dados SQLite, permitindo acesso persistente mesmo após o fechamento do aplicativo.
  - Implementação: Usar a função `getAppointments` para carregar os dados do banco de dados na inicialização.

- **RF14**: O sistema deve carregar os agendamentos do banco de dados ao iniciar a aplicação, exibindo-os na tela inicial.
  - Implementação: A lógica para carregar agendamentos já está implementada no `useEffect`.

## 8. Data e Hora
- **RF15**: O sistema deve permitir que o usuário selecione uma data futura para o agendamento, rejeitando datas passadas.
  - Implementação: Adicionar validação ao selecionar a data.

- **RF16**: O sistema deve permitir que o usuário selecione um horário para o agendamento a partir de uma lista pré-definida (por exemplo, das 08:00 às 20:00).
  - Implementação: Criar uma lista de horários disponíveis para o usuário escolher ao agendar.
