# Diagrama Relacional

![](https://lucid.app/publicSegments/view/3b51b40e-0de5-4b54-8b72-f6f9b5fadab8/image.png)

### Tabela: APPOINTMENTS
Nesta tabela é armazenado cada agendamento feito pelo usuário.
| Campo               | Tipo       |   Nulo?  | Descrição                                      |
|---------------------|------------|----------|------------------------------------------------|
| id                  | PK INTEGER | NOT NULL | Identificador único do agendamento             |
| date                | Text       | NOT NULL | Data do agendamento                            |
| time                | Text       | NOT NULL | Hora do agendamento                            |
| name                | Text       | NOT NULL | Nome do cliente                                |
| phone               | Text       | NOT NULL | Número de telefone do cliente                  |
| serviceDescription  | Text       | NOT NULL | Descrição do serviço a ser realizado           |


### Tabela: SERVICES
Nesta tabela será armazenado os serviços oferecidos, onde eventualmente serão escolhidos pelo usuário.
| Campo               | Tipo       |   Nulo?  | Descrição                                      |
|---------------------|------------|----------|------------------------------------------------|
| id                  | PK INTEGER | NOT NULL | Identificador único do serviço                 |
| serviceName         | Text       | NOT NULL | Nome do serviço                                |
| isFavorite          | INTEGER    | NOT NULL | Serviço favorito                               |


### Tabela: COLABORADORES
Onde será cadastrado os colaboradores que efetuaram determinados serviços.
| Campo               | Tipo       |   Nulo?  | Descrição                                      |
|---------------------|------------|----------|------------------------------------------------|
| id                  | PK INTEGER | NOT NULL | Identificador único do colaborador             |
| Nome                | Text       | NOT NULL | Nome do serviço                                |


### Tabela: SERVICE_COLABORADORES
Tabela responsável por ligar um colaboradores a seus respectivos serviços oferecidos.
| Campo               | Tipo       |   Nulo?  | Chave Estrangeira |  Descrição                                     |
|---------------------|------------|----------|-------------------|------------------------------------------------|
| serviceId           | PK INTEGER | NOT NULL | services(id)      | Identificador estrangeiro da tabela services   |
| colabororId         | PK INTEGER | NOT NULL | colaboradores(id) | Identificador estrangeiro da tabela colaborares|


### Tabela: ATENDIMENTOS
Nesta tabela ficará registrado todos os atendimentos salvos pelo usuário, estando concluídos ou não.
| Campo               | Tipo       |   Nulo?  | Chave Estrangeira |  Descrição                                      |
|---------------------|------------|----------|-------------------|-------------------------------------------------|
| Id                  | PK INTEGER | NOT NULL |       Não         | Identificador único do atendimento              |
| appointmentId       | INTEGER    | NOT NULL |  appointments(id) | Identificador estrangeiro da tabela appointments|
| serviceDescription  | Text       | NOT NULL |       Não         | Descrição do serviço a ser feito                |
| colabororId         | INTEGER    | NOT NULL | colaboradores(id) | Identificador estrangeiro da tabela colaborares |


### Tema
O código armazena a preferência de tema (claro ou escuro) do usuário no AsyncStorage. Quando o usuário alterna o tema, a função toggleTheme altera o estado isDarkMode, que define o tema atual (claro ou escuro). Em seguida, essa preferência é salva no AsyncStorage usando o método setItem, com o valor 'dark' ou 'light'. Ao iniciar o aplicativo, a função loadTheme é chamada para verificar a preferência salva, utilizando o método getItem do AsyncStorage. Com base no valor recuperado (se for 'dark' ou 'light'), o estado isDarkMode é ajustado, garantindo que o aplicativo carregue o tema preferido do usuário, mesmo após o fechamento e reabertura.

### Importação de Serviços
A importação de serviços na TelaServicos é realizada através de um processo interativo onde o usuário seleciona um ramo de atividade (setor) de um Picker exibido dentro de um modal. Ao selecionar um setor, a aplicação busca e exibe os serviços associados a esse ramo de atividade. Quando o usuário escolhe o setor e clica no botão "Importar", o sistema chama a função handleImportServices(), que busca os serviços do setor selecionado e os adiciona ao banco de dados. Caso a importação seja bem-sucedida, o sistema exibe uma mensagem de sucesso, recarrega a lista de serviços, e o usuário pode visualizar os serviços importados diretamente na interface. Esse processo oferece a flexibilidade de trazer serviços de diferentes setores para o sistema, facilitando o gerenciamento de diversos tipos de serviços.

### Atualização de Dados
A atualização de dados no sistema ocorre quando o usuário deseja editar um serviço existente. Quando um serviço é selecionado para edição, os campos de nome e descrição são preenchidos com os dados atuais, permitindo que o usuário faça modificações. Antes de salvar as alterações, o sistema valida os campos para garantir que os dados atendem aos critérios (por exemplo, comprimento máximo de caracteres). Se os dados estiverem corretos, a função handleUpdateService() é chamada, que utiliza a função updateService() para atualizar as informações do serviço no banco de dados. Após a atualização, uma mensagem de sucesso é exibida e a lista de serviços é recarregada para refletir as mudanças, garantindo que o sistema esteja sempre atualizado com os dados mais recentes inseridos pelo usuário.

### Primeiro Acesso
A tela de introdução no primeiro acesso, implementada no componente QuickTourScreen, oferece uma tour guiada pelos principais recursos do aplicativo. Ao ser carregada, ela exibe uma sequência de etapas (tourSteps), com títulos e descrições explicativas de funcionalidades como Agendamentos, Serviços, Colaboradores e Configurações. O usuário pode navegar entre as etapas usando o botão "Próximo" ou pular a tour com o botão "Pular". Quando a última etapa é alcançada, o botão "Concluir" direciona o usuário para a tela de configuração inicial. O design é adaptável ao tema do aplicativo, com cores e fontes ajustadas conforme a escolha do usuário, garantindo uma experiência visual personalizada e fluída.