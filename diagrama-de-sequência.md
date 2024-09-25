![image](https://github.com/user-attachments/assets/1c1a0631-ba7a-493f-a65e-6f3eba1b7e3a)
# Diagrama de Sequência

O diagrama de sequência representa a interação entre os componentes do aplicativo durante o processo de agendamento. Ele ilustra as seguintes etapas principais:

1. **Usuário Interage com a Tela de Agendamento**
   - O usuário seleciona uma data no calendário e insere um título para o agendamento.

2. **Validação dos Dados**
   - O sistema valida se todos os campos obrigatórios estão preenchidos.

3. **Armazenamento do Agendamento**
   - Caso os dados sejam válidos, o agendamento é salvo no banco de dados SQLite.

4. **Atualização da Lista de Agendamentos**
   - Após a inserção, o sistema atualiza a lista de agendamentos exibida ao usuário.

Este fluxo simplificado destaca a funcionalidade principal do aplicativo, garantindo uma experiência de agendamento intuitiva e eficaz.
