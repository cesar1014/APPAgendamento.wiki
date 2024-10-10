#Diagrama de classe

![image](https://github.com/caueshadow/Trabalho/blob/master/Diagrama%20de%20Classe.PNG)


# Dicionário de Dados

| Classe             | Atributo          | Tipo           | Descrição                                                             |
|--------------------|-------------------|----------------|----------------------------------------------------------------------|
| AppointmentCard     | appointment       | Object         | Objeto que representa um agendamento com detalhes como data, hora, nome, etc. |
|                    | onEdit            | Function       | Função chamada para editar o agendamento.                            |
|                    | onDelete          | Function       | Função chamada para excluir o agendamento.                          |
|                    | showActions       | Boolean        | Controla a exibição dos botões de ação (Alterar, Excluir).         |
| TelaInicial        | appointments       | Array          | Lista de agendamentos.                                              |
|                    | setAppointments    | Function       | Função para atualizar o estado da lista de agendamentos.            |
|                    | navigation         | Object         | Objeto de navegação para transições entre telas.                   |
| TelaAgendamentos   | appointment       | Object (opcional) | Objeto que representa o agendamento a ser editado (se houver).     |
|                    | date              | Date           | Data do agendamento selecionada.                                    |
|                    | showDatePicker    | Boolean        | Controla a exibição do seletor de data.                             |
|                    | selectedTime      | String         | Hora do agendamento selecionada.                                    |
|                    | name              | String         | Nome do cliente.                                                   |
|                    | phone             | String         | Número de telefone do cliente.                                      |
|                    | serviceDescription | String         | Descrição do serviço agendado.                                     |
