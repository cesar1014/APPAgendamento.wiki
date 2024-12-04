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