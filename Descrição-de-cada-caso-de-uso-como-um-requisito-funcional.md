# Casos de Uso

## Caso de Uso 1: Iniciar Aplicativo
- **Nome:** Iniciar Aplicativo
- **Ator Principal:** Usuário
- **Objetivo:** Permitir ao usuário iniciar o aplicativo e acessar a tela inicial.
- **Pré-condições:** O aplicativo está instalado no dispositivo e o usuário tem permissão para usá-lo.
- **Fluxo Principal:**
  1. O usuário abre o aplicativo.
  2. O sistema carrega a tela inicial.
  3. O sistema exibe opções de navegação (Serviços, Colaboradores, Agendamentos, etc.).
- **Pós-condições:** O usuário visualiza a tela inicial com as opções de navegação disponíveis.

## Caso de Uso 2: Visualizar Agendamentos
- **Nome:** Visualizar Agendamentos
- **Ator Principal:** Usuário
- **Objetivo:** Exibir ao usuário a lista de agendamentos disponíveis.
- **Pré-condições:** O usuário está na tela inicial e escolhe a opção "Agendamentos".
- **Fluxo Principal:**
  1. O usuário seleciona a opção "Agendamentos".
  2. O sistema consulta o banco de dados através da API para obter os agendamentos.
  3. O sistema exibe os agendamentos na tela.
- **Pós-condições:** O usuário visualiza a lista de agendamentos e pode escolher um para editar ou visualizar detalhes.

## Caso de Uso 3: Criar Novo Agendamento
- **Nome:** Criar Novo Agendamento
- **Ator Principal:** Usuário
- **Objetivo:** Permitir ao usuário criar um novo agendamento selecionando o serviço e o colaborador.
- **Pré-condições:** O usuário está na tela de agendamentos.
- **Fluxo Principal:**
  1. O usuário clica no botão "Novo Agendamento".
  2. O sistema redireciona o usuário para a tela de serviços.
  3. O usuário seleciona um serviço.
  4. O sistema redireciona o usuário para a tela de colaboradores.
  5. O usuário seleciona um colaborador.
  6. O sistema permite ao usuário confirmar a criação do agendamento.
  7. O sistema armazena o agendamento no banco de dados.
- **Pós-condições:** O agendamento é criado e salvo no banco de dados, e o usuário recebe uma confirmação.

## Caso de Uso 4: Visualizar Serviços
- **Nome:** Visualizar Serviços
- **Ator Principal:** Usuário
- **Objetivo:** Exibir ao usuário a lista de serviços disponíveis.
- **Pré-condições:** O usuário está na tela inicial ou acessando durante o processo de criação de um novo agendamento.
- **Fluxo Principal:**
  1. O usuário seleciona a opção "Serviços" na tela inicial ou durante o fluxo de agendamento.
  2. O sistema consulta o banco de dados através da API para obter os serviços disponíveis.
  3. O sistema exibe os serviços na tela.
- **Pós-condições:** O usuário visualiza a lista de serviços disponíveis.

## Caso de Uso 5: Visualizar Colaboradores
- **Nome:** Visualizar Colaboradores
- **Ator Principal:** Usuário
- **Objetivo:** Exibir ao usuário a lista de colaboradores disponíveis.
- **Pré-condições:** O usuário está na tela inicial ou acessando durante o processo de criação de um novo agendamento.
- **Fluxo Principal:**
  1. O usuário seleciona a opção "Colaboradores" na tela inicial ou durante o fluxo de agendamento.
  2. O sistema consulta o banco de dados através da API para obter os colaboradores disponíveis.
  3. O sistema exibe os colaboradores na tela.
- **Pós-condições:** O usuário visualiza a lista de colaboradores disponíveis.

## Caso de Uso 6: Editar Agendamento
- **Nome:** Editar Agendamento
- **Ator Principal:** Usuário
- **Objetivo:** Permitir ao usuário modificar um agendamento existente.
- **Pré-condições:** O usuário visualizou a lista de agendamentos e selecionou um.
- **Fluxo Principal:**
  1. O usuário seleciona um agendamento da lista.
  2. O sistema exibe os detalhes do agendamento.
  3. O usuário altera os campos necessários (serviço, colaborador, data, hora, etc.).
  4. O sistema salva as alterações no banco de dados.
- **Pós-condições:** O agendamento é atualizado com as novas informações.

## Caso de Uso 7: Excluir Agendamento
- **Nome:** Excluir Agendamento
- **Ator Principal:** Usuário
- **Objetivo:** Permitir ao usuário excluir um agendamento existente.
- **Pré-condições:** O usuário visualizou a lista de agendamentos e selecionou um.
- **Fluxo Principal:**
  1. O usuário seleciona um agendamento da lista.
  2. O sistema exibe uma opção para excluir o agendamento.
  3. O usuário confirma a exclusão.
  4. O sistema remove o agendamento do banco de dados.
- **Pós-condições:** O agendamento é excluído do banco de dados.
