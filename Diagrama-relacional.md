# Diagrama Relacional
Imagem ainda está errada
![image](https://github.com/user-attachments/assets/f9fa231c-4751-408f-a793-4b5cfe9cbc7c)

### Tabela: APPOINTMENTS

| Campo               | Tipo       |   Nulo?  | Descrição                                      |
|---------------------|------------|----------|------------------------------------------------|
| id                  | PK INTEGER | NOT NULL | Identificador único do agendamento             |
| date                | Text       | NOT NULL | Data do agendamento                            |
| time                | Text       | NOT NULL | Hora do agendamento                            |
| name                | Text       | NOT NULL | Nome do cliente                                |
| phone               | Text       | NOT NULL | Número de telefone do cliente                  |
| serviceDescription  | Text       | NOT NULL | Descrição do serviço a ser realizado           |

