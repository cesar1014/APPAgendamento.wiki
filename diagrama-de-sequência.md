# Diagrama de sequência


![Diagramly_2024-12-04T03_59_35 752Z](https://github.com/user-attachments/assets/202be84d-afe5-4900-9bb4-dca77706c0e0)

## Funções no **ThemeContext**

- **`useEffect()`**:  
  Executa ao iniciar o aplicativo para carregar o tema salvo no `AsyncStorage` e definir o tema atual.

- **`getItem('theme')`**:  
  Recupera o tema armazenado no `AsyncStorage` (valor pode ser `'light'` ou `'dark'`).

- **`setIsDarkMode()`**:  
  Atualiza o estado do tema no contexto, permitindo alternar entre o modo claro e escuro.

- **`defineTema()`**:  
  Aplica o tema definido pelo usuário (modo claro ou escuro).


---

## Funções na **TelaAgendamento**

- **`getAppointments()`**:  
  Consulta todos os agendamentos no banco de dados SQLite.

- **`getServices()`**:  
  Consulta todos os serviços no banco de dados SQLite.

- **`getCollaborators()`**:  
  Consulta todos os colaboradores no banco de dados SQLite.

- **`getItem('theme')`**:  
  Recupera a preferência de tema do usuário armazenada no `AsyncStorage`.


---

## Funções na **TelaColaboradores**

- **`getCollaborators()`**:  
  Recupera todos os colaboradores do banco de dados SQLite.

- **`addCollaborator()`**:  
  Adiciona um novo colaborador no banco de dados SQLite.

- **`updateCollaborator()`**:  
  Atualiza os dados de um colaborador existente no banco de dados SQLite.

- **`deleteCollaborator()`**:  
  Exclui um colaborador do banco de dados SQLite.


---

## Funções na **TelaAtendimento**

- **`getAppointments()`**:  
  Recupera os detalhes do agendamento necessário para iniciar o atendimento no banco de dados SQLite.

- **`getItem('theme')`**:  
  Recupera a preferência de tema do usuário armazenada no `AsyncStorage`.


---

## Funções na **TelaAtendimentosConcluidos**

- **`getCompletedAppointments()`**:  
  Recupera a lista de atendimentos concluídos do banco de dados SQLite.

- **`getItem('theme')`**:  
  Recupera a preferência de tema do usuário armazenada no `AsyncStorage`.


---

## Funções na **TelaServicos**

- **`getServices()`**:  
  Consulta todos os serviços no banco de dados SQLite.

- **`addService()`**:  
  Adiciona um novo serviço no banco de dados SQLite.

- **`updateService()`**:  
  Atualiza as informações de um serviço no banco de dados SQLite.

- **`deleteService()`**:  
  Exclui um serviço do banco de dados SQLite.


---

## Funções na **TelaClientesAtendidos**

- **`getClients()`**:  
  Consulta os clientes atendidos no banco de dados SQLite.

- **`getItem('theme')`**:  
  Recupera a preferência de tema do usuário armazenada no `AsyncStorage`.


---

## Funções na **SettingsScreen**

- **`getItem('storeData')`**:  
  Recupera os dados de configuração do estabelecimento (como nome, telefone, etc.) armazenados no `AsyncStorage`.

- **`updateStoreData()`**:  
  Atualiza as informações do estabelecimento no banco de dados SQLite.

- **`setItem('storeData')`**:  
  Atualiza as informações do estabelecimento no `AsyncStorage`.


---

## Funções na **TelaBemVindo**, **TelaInicializacao**, **TelaIntroducao**, **TelaGerenciar** e **TelaInicial**

- **`ExibeTelaBemVindo()`**:  
  Exibe a tela de boas-vindas ao iniciar o aplicativo.

- **`carregarConfiguracoesIniciais()`**:  
  Carrega as configurações iniciais, como tema e dados essenciais, do `AsyncStorage`.

- **`ExibeTelaIntroducao()`**:  
  Exibe a tela de introdução, geralmente usada para guiar o usuário nas primeiras interações.

- **`PularIntroducao()`**:  
  Pula a tela de introdução e vai diretamente para a tela de navegação principal.

- **`NavegaParaTelaGerenciar()`**:  
  Navega para a tela de gerenciamento de dados, onde o usuário pode gerenciar colaboradores, serviços e outras informações.

- **`NavegaParaTelaServicos()`**:  
  Navega para a tela de gerenciamento de serviços.

- **`FiltrarClientesAtendidos()`**:  
  Filtra e exibe os clientes atendidos de acordo com critérios definidos (como data).


---

## Funções de **Alteração de Tema**

- **`AlternarTema()`**:  
  Alterna entre os temas (modo claro e escuro).

- **`setIsDarkMode()`**:  
  Atualiza o estado do tema para refletir a alteração feita pelo usuário.



