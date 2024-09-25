### 1: Visualizar lista de agendamentos

**Descrição**: O sistema deve permitir que o usuário visualize uma lista de todos os agendamentos armazenados.

**Entrada**: Nenhuma.

**Processo**: O sistema carrega e exibe os agendamentos ordenados por data e hora.

**Saída**: Lista de agendamentos exibida na interface do usuário.

---

### 2: Criar um novo agendamento

**Descrição**: O sistema deve permitir que o usuário crie um novo agendamento.

**Entrada**: Nome, telefone, data, hora, descrição do serviço.

**Processo**: O usuário preenche os dados solicitados e confirma. O sistema salva o novo agendamento no banco de dados.

**Saída**: Novo agendamento criado e mensagem de confirmação exibida.

---

### 3: Editar um agendamento existente

**Descrição**: O sistema deve permitir que o usuário edite as informações de um agendamento existente.

**Entrada**: Dados do agendamento a ser editado (nome, telefone, data, hora, descrição).

**Processo**: O sistema exibe as informações atuais, permite a edição e salva as mudanças.

**Saída**: Agendamento atualizado e mensagem de confirmação exibida.

---

### 4: Excluir um agendamento

**Descrição**: O sistema deve permitir que o usuário exclua um agendamento existente.

**Entrada**: Identificação do agendamento a ser excluído.

**Processo**: O sistema solicita confirmação do usuário antes de excluir o agendamento.

**Saída**: Agendamento excluído e mensagem de confirmação exibida.

---

### 5: Filtrar agendamentos por período (manhã, tarde, noite)

**Descrição**: O sistema deve permitir que o usuário filtre os agendamentos por período do dia.

**Entrada**: Seleção de período (manhã, tarde, noite).

**Processo**: O sistema filtra os agendamentos com base no horário e exibe os resultados filtrados.

**Saída**: Lista de agendamentos filtrada por período do dia.

---

### 6: Exibir detalhes de um agendamento

**Descrição**: O sistema deve permitir que o usuário visualize os detalhes de um agendamento ao selecioná-lo na lista.

**Entrada**: Identificação do agendamento.

**Processo**: O sistema exibe uma nova tela com os detalhes completos do agendamento.

**Saída**: Detalhes completos do agendamento exibidos.

---

### 7: Ordenar agendamentos cronologicamente

**Descrição**: O sistema deve ordenar os agendamentos automaticamente pela data e hora.

**Entrada**: Nenhuma.

**Processo**: O sistema ordena os agendamentos com base na data e hora ao carregá-los.

**Saída**: Lista de agendamentos ordenada do mais próximo para o mais distante.

---

### 8: Receber notificações de lembrete

**Descrição**: O sistema deve enviar notificações de lembrete para os agendamentos futuros.

**Entrada**: Agendamentos futuros.

**Processo**: O sistema verifica os agendamentos e envia notificações com antecedência configurável.

**Saída**: Notificações de lembrete enviadas ao usuário.

---

### 9: Confirmar operações de edição e exclusão

**Descrição**: O sistema deve solicitar confirmação do usuário antes de realizar operações de edição ou exclusão.

**Entrada**: Solicitação de edição ou exclusão de um agendamento.

**Processo**: O sistema exibe uma mensagem de confirmação antes de executar a operação.

**Saída**: Operação de edição ou exclusão confirmada ou cancelada pelo usuário.
