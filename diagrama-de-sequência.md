# Diagrama de sequência

![Diagramly_2024-12-04T00_49_47 207Z](https://github.com/user-attachments/assets/5d664cee-75c1-429a-8d2c-e74c7ba03228)


# Funções no ThemeContext:

- **useEffect**: Carrega o tema ao iniciar o aplicativo.
- **getItem('theme')**: Recupera o tema armazenado no AsyncStorage.
- **setIsDarkMode**: Altera o estado do tema (claro ou escuro) no componente.
- **defineTema**: Aplica o tema definido pelo usuário.

# Funções na TelaAgendamento:

- **getAppointments()**: Consulta os agendamentos no banco de dados SQLite.
- **getServices()**: Consulta os serviços no banco de dados SQLite.
- **getCollaborators()**: Consulta os colaboradores no banco de dados SQLite.
- **getItem('theme')**: Verifica as preferências de tema armazenadas.

# Funções na TelaColaboradores:

- **getCollaborators()**: Consulta os colaboradores no banco de dados SQLite.
- **addCollaborator()**: Adiciona um novo colaborador no banco de dados.
- **updateCollaborator()**: Atualiza os dados de um colaborador.
- **deleteCollaborator()**: Exclui um colaborador do banco de dados.

# Funções na TelaAtendimento:

- **getAppointments()**: Recupera os detalhes do agendamento para iniciar o atendimento.
- **getItem('theme')**: Verifica as preferências de tema armazenadas.

# Funções na TelaAtendimentosConcluidos:

- **getCompletedAppointments()**: Recupera a lista de atendimentos concluídos do banco de dados.
- **getItem('theme')**: Verifica as preferências de tema armazenadas.

# Funções na TelaServicos:

- **getServices()**: Consulta os serviços no banco de dados SQLite.
- **addService()**: Adiciona um novo serviço no banco de dados.
- **updateService()**: Atualiza as informações de um serviço.
- **deleteService()**: Exclui um serviço do banco de dados.

# Funções na TelaClientesAtendidos:

- **getClients()**: Consulta os clientes atendidos no banco de dados SQLite.
- **getItem('theme')**: Verifica as preferências de tema armazenadas.

# Funções na SettingsScreen:

- **getItem('storeData')**: Recupera os dados de configuração do estabelecimento.
- **updateStoreData()**: Atualiza as informações do estabelecimento no banco de dados SQLite.
- **setItem('storeData')**: Atualiza os dados do estabelecimento no AsyncStorage.




