
![Untitled diagram-2024-10-16-004708](https://github.com/user-attachments/assets/9860a2f6-fe75-440c-962e-f641676fd3f5)

# Diagrama de Sequência

O diagrama de sequência representa a interação entre os componentes do aplicativo durante o processo de agendamento. Ele ilustra as seguintes etapas principais:

1. **Abertura da Tela Inicial**:
   - O usuário acessa a tela inicial do aplicativo.
   - A tela inicial faz uma chamada ao banco de dados para obter a lista de agendamentos existentes.

2. **Exibição dos Agendamentos**:
   - O banco de dados retorna a lista de agendamentos para a tela inicial.
   - A tela inicial exibe a lista de agendamentos ao usuário.

3. **Seleção de Data**:
   - O usuário clica para selecionar uma data.
   - A tela inicial exibe um seletor de data.
   - O usuário escolhe uma data e a tela filtra os agendamentos de acordo com a data selecionada.
   - A lista filtrada de agendamentos é exibida ao usuário.

4. **Início do Atendimento**:
   - O usuário clica no botão "Iniciar Atendimento" em um dos agendamentos.
   - O sistema navega para a tela de atendimento, que é exibida ao usuário.

5. **Edição do Agendamento**:
   - O usuário clica em "Alterar" em um agendamento.
   - O sistema navega para a tela de edição, exibindo os dados do agendamento.
   - O usuário edita os dados e confirma as alterações.
   - O sistema atualiza os dados no banco de dados e busca a lista atualizada de agendamentos.
   - A lista atualizada é exibida ao usuário.

6. **Exclusão de Agendamento**:
   - O usuário clica em "Excluir" em um agendamento.
   - O sistema exibe um alerta de confirmação.
   - O usuário confirma a exclusão.
   - O sistema exclui o agendamento do banco de dados e busca a lista atualizada de agendamentos.
   - A lista atualizada é exibida ao usuário.

Essas etapas destacam a interação fluida entre o usuário e o aplicativo, bem como a comunicação eficaz com o banco de dados para garantir que as informações sejam atualizadas e exibidas corretamente.
