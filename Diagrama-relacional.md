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


### Tabela: TEMA
Nesta tabela ficará registrado todos os atendimentos salvos pelo usuário, estando concluídos ou não.
| Campo               | Tipo       |   Nulo?  | Chave Estrangeira |  Descrição                                      |
|---------------------|------------|----------|-------------------|-------------------------------------------------|
| Id                  | PK INTEGER | NOT NULL |       Não         | Identificador único do atendimento              |
| appointmentId       | INTEGER    | NOT NULL |  appointments(id) | Identificador estrangeiro da tabela appointments|
| serviceDescription  | Text       | NOT NULL |       Não         | Descrição do serviço a ser feito                |
| colabororId         | INTEGER    | NOT NULL | colaboradores(id) | Identificador estrangeiro da tabela colaborares |