# Diagrama Relacional
![image](https://github.com/user-attachments/assets/f9fa231c-4751-408f-a793-4b5cfe9cbc7c)

### Tabela: APPOINTMENTS

| Campo               | Tipo       | Descrição                                      |
|---------------------|------------|------------------------------------------------|
| id                   Primary Key   Identificador único do agendamento             |
|                     |  INTEGER   |                                                |
| date                | Date       | Data do agendamento                            |
| time                | Time       | Hora do agendamento                            |
| name                | String     | Nome do cliente                                |
| phone               | String     | Número de telefone do cliente                  |
| serviceDescription  | String     | Descrição do serviço a ser realizado           |
| userId              | String     | Identificador único do usuário associado       |

### Tabela: USERS

| Campo   | Tipo   | Descrição                                 |
|---------|--------|-------------------------------------------|
| id      | String | Identificador único do usuário            |
| name    | String | Nome do usuário                           |
| email   | String | Endereço de e-mail do usuário             |
| password| String | Senha do usuário (armazenada de forma segura) |
