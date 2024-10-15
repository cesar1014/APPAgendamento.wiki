# Diagrama Relacional

![](https://lucid.app/lucidchart/e1df6b5e-a15a-4b55-a6a3-2abf3cf85e93/edit?viewport_loc=340%2C108%2C2994%2C1466%2C0_0&invitationId=inv_58294921-0c15-43cf-acc8-f6a8bbbbf6c2)

### Tabela: APPOINTMENTS

| Campo               | Tipo       |   Nulo?  | Descrição                                      |
|---------------------|------------|----------|------------------------------------------------|
| id                  | PK INTEGER | NOT NULL | Identificador único do agendamento             |
| date                | Text       | NOT NULL | Data do agendamento                            |
| time                | Text       | NOT NULL | Hora do agendamento                            |
| name                | Text       | NOT NULL | Nome do cliente                                |
| phone               | Text       | NOT NULL | Número de telefone do cliente                  |
| serviceDescription  | Text       | NOT NULL | Descrição do serviço a ser realizado           |


### Tabela: SERVICES

| Campo               | Tipo       |   Nulo?  | Descrição                                      |
|---------------------|------------|----------|------------------------------------------------|
| id                  | PK INTEGER | NOT NULL | Identificador único do serviço                 |
| serviceName         | Text       | NOT NULL | Nome do serviço                                |
| isFavorite          | INTEGER    | NOT NULL | Serviço favorito                               |


### Tabela: COLABORADORES

| Campo               | Tipo       |   Nulo?  | Descrição                                      |
|---------------------|------------|----------|------------------------------------------------|
| id                  | PK INTEGER | NOT NULL | Identificador único do colaborador             |
| Nome                | Text       | NOT NULL | Nome do serviço                                |


### Tabela: SERVICE_COLABORADORES

| Campo               | Tipo       |   Nulo?  | Chave Estrangeira |  Descrição                                     |
|---------------------|------------|----------|-------------------|------------------------------------------------|
| serviceId           | PK INTEGER | NOT NULL | services(id)      | Identificador estrangeiro da tabela services   |
| colabororId         | PK INTEGER | NOT NULL | colaboradores(id) | Identificador estrangeiro da tabela colaborares|


### Tabela: ATENDIMENTOS

| Campo               | Tipo       |   Nulo?  | Chave Estrangeira |  Descrição                                      |
|---------------------|------------|----------|-------------------|-------------------------------------------------|
| Id                  | PK INTEGER | NOT NULL |       Não         | Identificador único do atendimento              |
| appointmentId       | INTEGER    | NOT NULL |  appointments(id) | Identificador estrangeiro da tabela appointments|
| serviceDescription  | Text       | NOT NULL |       Não         | Descrição do serviço a ser feito                |
| colabororId         | INTEGER    | NOT NULL | colaboradores(id) | Identificador estrangeiro da tabela colaborares |