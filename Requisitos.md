# Requisitos Funcionais e Não Funcionais

## Requisitos Funcionais

1. **Autenticação do Usuário**
   - O usuário deve ser capaz de acessar o aplicativo sem a necessidade de autenticação.
     - *Alinhamento com o Código*: O código não inclui funcionalidades de autenticação, permitindo acesso direto às telas.

2. **Navegação entre Telas**
   - O usuário deve ser capaz de navegar entre a Tela Inicial e a Tela de Agendamentos.
     - *Alinhamento com o Código*: O componente `TelaInicial` possui um botão que utiliza a navegação para a `TelaAgendamento`.

3. **Exibição de Agendamentos**
   - O aplicativo deve exibir uma lista de agendamentos na Tela Inicial, puxando dados do banco de dados.
     - *Alinhamento com o Código*: A `TelaAgendamento` busca e exibe agendamentos da base de dados SQLite.

4. **Criação de Agendamentos**
   - O usuário deve ser capaz de criar um novo agendamento preenchendo um título e selecionando uma data.
     - *Alinhamento com o Código*: O componente `TelaAgendamento` contém um `TextInput` para o título e um calendário para selecionar a data.

5. **Armazenamento de Agendamentos**
   - O aplicativo deve armazenar os agendamentos em um banco de dados SQLite.
     - *Alinhamento com o Código*: O uso de `SQLite` no `db.js` para a criação e manipulação de tabelas.

6. **Atualização da Lista de Agendamentos**
   - Após a criação de um novo agendamento, a lista de agendamentos exibida deve ser atualizada automaticamente.
     - *Alinhamento com o Código*: A função `loadEvents` é chamada após adicionar um novo evento, atualizando a lista.

7. **Seleção de Data**
   - O usuário deve poder selecionar uma data usando um calendário na Tela de Agendamentos.
     - *Alinhamento com o Código*: A biblioteca `react-native-calendars` é usada para seleção de data.

8. **Validação de Dados**
   - O aplicativo deve validar se os campos obrigatórios (título e data) estão preenchidos antes de adicionar um agendamento.
     - *Alinhamento com o Código*: A função `adicionarAgendamento` verifica se o título e a data estão preenchidos.

## Requisitos Não Funcionais

1. **Usabilidade**
   - A interface do usuário deve ser intuitiva e fácil de usar.
     - *Alinhamento com o Código*: O layout simples e os componentes utilizados visam a facilidade de uso.

2. **Performance**
   - O aplicativo deve ser responsivo, com tempo de carregamento mínimo.
     - *Alinhamento com o Código*: A utilização do SQLite garante operações eficientes para buscar e armazenar dados.

3. **Compatibilidade**
   - O aplicativo deve ser compatível com dispositivos Android, utilizando o Expo.
     - *Alinhamento com o Código*: O projeto é construído utilizando o Expo, garantindo compatibilidade.

4. **Segurança**
   - O aplicativo deve garantir que os dados do usuário sejam armazenados de forma segura.
     - *Alinhamento com o Código*: O SQLite é usado de forma básica; considerações adicionais podem ser necessárias para segurança em produção.

5. **Manutenibilidade**
   - O código deve ser escrito de forma modular, facilitando a manutenção.
     - *Alinhamento com o Código*: A estrutura modular do código permite fácil manutenção e adição de novas funcionalidades.

6. **Acessibilidade**
   - O aplicativo deve ser acessível para pessoas com deficiências.
     - *Alinhamento com o Código*: Não foram implementadas funcionalidades específicas de acessibilidade, mas deve-se considerar ao desenvolver.

7. **Documentação**
   - O código e a arquitetura do aplicativo devem ser bem documentados.
     - *Alinhamento com o Código*: Instruções básicas e comentários estão presentes, mas pode ser necessário aumentar a documentação para melhorar a compreensão.

