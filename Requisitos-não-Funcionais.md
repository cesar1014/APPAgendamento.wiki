

## 1. Desempenho
- **Tempo de Resposta:** O aplicativo deve carregar a lista de agendamentos na tela inicial em menos de 2 segundos após a solicitação do usuário.
- **Tempo de Salvar Agendamento:** O tempo necessário para salvar ou atualizar um agendamento deve ser inferior a 1 segundo, considerando a interação do usuário.

## 2. Usabilidade
- **Facilidade de Uso:** Um usuário deve ser capaz de agendar um atendimento (navegando da tela inicial até a tela de agendamento) em no máximo 3 toques.
- **Feedback Visual:** O aplicativo deve fornecer feedback visual (como um alerta de "sucesso" ou "erro") em até 1 segundo após a realização de uma ação, como salvar um agendamento.

## 3. Responsividade
- **Compatibilidade com Dispositivos:** O aplicativo deve ser responsivo e funcionar adequadamente em dispositivos com tamanhos de tela entre 4,7 polegadas (como smartphones pequenos) e 12,9 polegadas (como tablets), sem comprometer a legibilidade ou a funcionalidade.
- **Adaptabilidade a Orientação:** O aplicativo deve funcionar corretamente tanto em modo retrato quanto paisagem, mantendo a funcionalidade em ambas as orientações.

## 4. Segurança
- **Proteção de Dados Sensíveis:** Os dados do usuário, como nome e telefone, devem ser armazenados de forma segura, utilizando criptografia adequada (por exemplo, AES-256).
- **Controle de Acesso:** O aplicativo deve garantir que apenas usuários autenticados possam acessar as funcionalidades de edição e exclusão de agendamentos.

## 5. Manutenção e Atualizações
- **Versão Mínima do Expo:** O aplicativo deve ser desenvolvido utilizando pelo menos a versão SDK 41 do Expo, garantindo suporte a recursos atualizados e melhorias de segurança.
- **Documentação do Código:** O código deve incluir documentação clara para pelo menos 90% das funções principais, facilitando a manutenção e compreensão por novos desenvolvedores.

## 6. Confiabilidade
- **Taxa de Erros:** O aplicativo deve ter uma taxa de falhas inferior a 1% em operações críticas, como salvar ou deletar agendamentos.
- **Recuperação de Falhas:** O aplicativo deve ser capaz de lidar com falhas de conexão e permitir que o usuário reenvie dados com um clique em até 5 segundos após a recuperação da conexão.

## 7. Testabilidade
- **Cobertura de Testes:** O código deve incluir testes automatizados que cubram pelo menos 80% das funcionalidades, garantindo a estabilidade durante futuras alterações.

## 8. Acessibilidade
- **Compatibilidade com Leitores de Tela:** O aplicativo deve ser acessível para usuários com deficiências visuais, funcionando adequadamente com leitores de tela e seguindo as diretrizes WCAG 2.1 (nível AA).
- **Contraste e Legibilidade:** Os textos devem ter contraste adequado (pelo menos 4.5:1) em relação ao fundo, garantindo legibilidade.

# Tecnologias, Versões, Módulos e Bibliotecas

- **React Native**
  - **Versão:** 0.64 ou superior
  - **Descrição:** Framework para desenvolvimento de aplicativos móveis usando JavaScript e React.

- **Expo**
  - **Versão:** SDK 41 ou superior
  - **Descrição:** Plataforma que fornece um conjunto de ferramentas para desenvolvimento de aplicativos React Native, facilitando o processo de configuração e implementação.

- **@react-navigation/native**
  - **Versão:** 6.x
  - **Descrição:** Biblioteca que fornece componentes e utilitários para gerenciar a navegação entre telas em aplicativos React Native.

- **@react-navigation/stack**
  - **Versão:** 6.x
  - **Descrição:** Biblioteca que implementa a navegação em pilha, permitindo transições suaves entre telas.

- **expo-sqlite**
  - **Versão:** 11.x
  - **Descrição:** Biblioteca para armazenamento local usando SQLite, adequada para persistência de dados.

- **@react-native-community/datetimepicker**
  - **Versão:** 6.x
  - **Descrição:** Componente que fornece um seletor de data e hora, funcionando em iOS e Android.

- **@react-native-picker/picker**
  - **Versão:** 2.x
  - **Descrição:** Componente que permite a seleção de opções em um formato de dropdown.

- **date-fns**
  - **Versão:** 2.x
  - **Descrição:** Biblioteca para manipulação e formatação de datas, oferecendo uma API moderna e modular.
