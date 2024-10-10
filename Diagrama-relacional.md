# Diagrama Relacional
Imagem ainda está errada
![image](blob:https://web.whatsapp.com/5260970f-433f-4ecd-ae6e-316793760f5e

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