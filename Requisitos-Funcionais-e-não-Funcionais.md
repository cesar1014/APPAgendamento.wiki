# Requisitos Funcionais

| ID   | Requisito Funcional                                | Descrição                                                                                                                                                          |
|------|----------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [RF01](https://github.com/cesar1014/APPAgendamento/wiki/RF01) | Criar Agendamento                                  | O sistema deve permitir que o usuário registre um novo agendamento, informando data, hora, serviço e colaborador. O status inicial deve ser "Pendente".          |
| [RF02](https://github.com/cesar1014/APPAgendamento/wiki/RF02) | Editar Agendamento                                 | O sistema deve permitir a atualização de um agendamento existente, permitindo modificar data, serviço, colaborador e status.                                      |
| [RF03](https://github.com/cesar1014/APPAgendamento/wiki/RF03) | Excluir Agendamento                                | O usuário deve poder excluir um agendamento específico, removendo-o permanentemente do sistema.                                                                   |
| [RF04](https://github.com/cesar1014/APPAgendamento/wiki/RF04) | Filtrar Agendamentos por Data                      | O sistema deve fornecer uma funcionalidade para visualização de agendamentos por uma data específica.                                                             |
| [RF05](https://github.com/cesar1014/APPAgendamento/wiki/RF05) | Adicionar Serviço                                  | O sistema deve permitir o cadastro de um novo serviço, onde o usuário informa nome e preço do serviço.                                                            |
| [RF06](https://github.com/cesar1014/APPAgendamento/wiki/RF06) | Editar Serviço                                     | O sistema deve permitir que o usuário edite as informações de um serviço, incluindo nome e preço.                                                                 |
| [RF07](https://github.com/cesar1014/APPAgendamento/wiki/RF07) | Excluir Serviço                                    | O usuário deve ter a capacidade de remover um serviço do sistema.                                                                                                 |
| [RF08](https://github.com/cesar1014/APPAgendamento/wiki/RF08) | Listar Serviços                                    | O sistema deve exibir uma lista de todos os serviços cadastrados.                                                                                                 |
| [RF09](https://github.com/cesar1014/APPAgendamento/wiki/RF09) | Adicionar Colaborador                              | O sistema deve permitir o registro de novos colaboradores, com informações como nome e cargo.                                                                     |
| [RF10](https://github.com/cesar1014/APPAgendamento/wiki/RF10) | Editar Colaborador                                 | O sistema deve permitir a atualização das informações de um colaborador existente, incluindo o cargo.                                                             |
| [RF11](https://github.com/cesar1014/APPAgendamento/wiki/RF11) | Excluir Colaborador                                | O usuário deve poder remover um colaborador do sistema.                                                                                                           |
| [RF12](https://github.com/cesar1014/APPAgendamento/wiki/RF12) | Listar Colaboradores                               | O sistema deve exibir uma lista de todos os colaboradores cadastrados.                                                                                            |
| [RF13](https://github.com/cesar1014/APPAgendamento/wiki/RF13) | Visualizar Atendimentos Concluídos                 | O sistema deve permitir que o usuário veja todos os agendamentos com o status "Concluído".                                                                        |
| [RF14](https://github.com/cesar1014/APPAgendamento/wiki/RF14) | Excluir Atendimento Concluído                      | O sistema deve permitir que o usuário exclua atendimentos concluídos.                                                                                             |
| [RF15](https://github.com/cesar1014/APPAgendamento/wiki/RF15) | Filtrar Atendimentos Concluídos por Data           | O sistema deve permitir a filtragem dos atendimentos concluídos por data.                                                                                         |
| [RF16](https://github.com/cesar1014/APPAgendamento/wiki/RF16) | Configuração de Tema (Claro/Escuro)                | O sistema deve permitir que o usuário alterne entre tema claro e escuro.                                                                                          |
| [RF17](https://github.com/cesar1014/APPAgendamento/wiki/RF17) | Configuração de Backup de Dados                    | O sistema deve incluir uma opção para realizar o backup e a restauração dos dados localmente ou na nuvem.                                                         |
| [RF18](https://github.com/cesar1014/APPAgendamento/wiki/RF18) | Inicializar Banco de Dados                         | O sistema deve verificar se o banco de dados está pronto para uso e criar as tabelas necessárias caso não existam.                                                |
| [RF19](https://github.com/cesar1014/APPAgendamento/wiki/RF19) | Operações de Leitura e Escrita                     | O sistema deve permitir a inserção, edição e exclusão de dados de agendamentos, serviços, e colaboradores, além da recuperação de dados para exibição.            |
| [RF20](https://github.com/cesar1014/APPAgendamento/wiki/RF20) | Navegação entre Telas                              | O sistema deve permitir que o usuário navegue facilmente entre as telas de Agendamentos, Serviços, Colaboradores, Gerenciar e Atendimentos Concluídos.           |
| [RF21](https://github.com/cesar1014/APPAgendamento/wiki/RF21) | Feedback para o Usuário                            | O sistema deve fornecer feedback visual para o usuário sobre ações bem-sucedidas ou falhas, como a criação e exclusão de um agendamento.                          |
| [RF22](https://github.com/cesar1014/APPAgendamento/wiki/RF22) | Tema Escuro e Claro                            | O aplicativo deve permitir a personalização da interface com base no tema selecionado, ajustando dinamicamente cores e estilos de todos os componentes.                          |
| [RF23](https://github.com/cesar1014/APPAgendamento/wiki/RF23) | Importação de Serviços                            | O aplicativo deve possibilitar a importação de serviços a partir de fontes externas, permitindo ao usuário adicionar e personalizar serviços oferecidos.                          |
| [RF24](https://github.com/cesar1014/APPAgendamento/wiki/RF24) | Atualização de Dados                            | O aplicativo deve atualizar e persistir dados (como serviços e configurações) localmente ou remotamente, mantendo a consistência entre acessos.                          |

---
# Requisitos Não Funcionais

## 1. Desempenho
- **Tempo de Resposta:** As interações com o usuário, como carregar listas de agendamentos, serviços ou colaboradores, devem ser realizadas em no máximo 1,5 segundos, garantindo uma experiência fluida e rápida.
- **Capacidade de Processamento:** O aplicativo deve ser capaz de processar até 1.000 agendamentos sem afetar significativamente o tempo de resposta, mantendo o desempenho ideal.
- **Operações com Banco de Dados:** As operações de leitura e escrita no SQLite (inserir, editar, excluir dados) devem ser executadas em menos de 0,5 segundos.

## 2. Segurança
- **Proteção de Dados Locais:** Os dados armazenados localmente, como agendamentos e colaboradores, devem ser criptografados, utilizando, por exemplo, criptografia AES-256 no AsyncStorage ou SQLite para proteger informações sensíveis.
- **Autenticação:** O sistema deve implementar uma camada de autenticação de usuário para garantir que apenas usuários autorizados possam acessar, modificar ou deletar dados.
- **Backup de Dados:** O sistema deve suportar mecanismos para backup e restauração dos dados localmente ou na nuvem, garantindo que o aplicativo possa ser restaurado em caso de falha.

## 3. Escalabilidade
- **Suporte ao Crescimento de Dados:** O sistema deve ser capaz de suportar um aumento de até 500% no número de agendamentos, serviços e colaboradores sem necessidade de reestruturações significativas no código.
- **Modularidade:** O design modular deve permitir que novas funcionalidades sejam integradas sem afetar o desempenho geral, garantindo que a adição de novas telas ou serviços não degrade a experiência do usuário.

## 4. Compatibilidade
- **Compatibilidade com Expo:** O aplicativo deve ser compatível com a versão 48.0.0 ou superior do Expo SDK.
- **Versão de React Native:** O aplicativo deve rodar na versão 0.71.0 ou superior do React Native.
- **Compatibilidade com Dispositivos:** Suporte para Android a partir da versão 6.0 (Marshmallow) e iOS a partir da versão 11.0. O layout deve ser responsivo em smartphones e tablets.

## 5. Usabilidade
- **Fácil Navegação:** A interface deve ser intuitiva e permitir que qualquer usuário consiga realizar um agendamento em no máximo 3 cliques, com uma navegação limpa e organizada.
- **Acessibilidade:** Suporte a recursos de acessibilidade, como leitores de tela, tamanhos de fontes ajustáveis e contraste adequado, para usuários com deficiências visuais ou auditivas.
- **Experiência do Usuário (UX):** O design deve seguir princípios de UX, como consistência de navegação, feedback imediato ao usuário sobre as ações executadas, e layouts visuais claros.

## 6. Portabilidade
- **Multiplataforma:** O aplicativo deve funcionar igualmente bem em dispositivos Android e iOS, sem exigir ajustes no código para suportar diferentes plataformas.
- **Tamanho do Aplicativo:** O tamanho final do pacote (APK/IPA) não deve exceder 50 MB para garantir uma instalação rápida e eficiente nos dispositivos dos usuários.

## 7. Manutenibilidade
- **Estrutura Modular do Código:** O código deve ser organizado de maneira modular, utilizando práticas recomendadas de Clean Code, separando responsabilidades em componentes reutilizáveis e facilitando futuras manutenções.
- **Documentação:** Toda a aplicação deve ser bem documentada, com comentários no código e documentação técnica para auxiliar novos desenvolvedores a entenderem o sistema rapidamente.

## 8. Confiabilidade
- **Recuperação de Falhas:** O aplicativo deve ser capaz de se recuperar automaticamente de falhas comuns, como perda de conexão, sem travar ou fechar inesperadamente, informando o usuário sobre a situação e permitindo tentativas futuras.
- **Disponibilidade:** O sistema deve estar disponível para uso 99,5% do tempo, garantindo alta confiabilidade, especialmente durante horários comerciais.

## 9. Requisitos de Armazenamento
- **Uso de Banco de Dados:** O SQLite deve ser utilizado como banco de dados local, e deve ser capaz de armazenar até 10.000 registros de forma eficiente sem comprometimento significativo no desempenho.
- **Uso de Memória:** O aplicativo deve utilizar no máximo 100 MB de memória enquanto estiver em execução para garantir que possa rodar em dispositivos com menos recursos de hardware.

## 10. Responsividade
- **Design Responsivo:** A interface deve ser projetada para se ajustar automaticamente a diferentes tamanhos e resoluções de tela, incluindo dispositivos móveis de vários tamanhos e tablets.
- **Adaptabilidade:** O layout e as funções do aplicativo devem se adaptar à orientação da tela (paisagem ou retrato), mantendo uma experiência de usuário coerente e fluida.

## 11. Suporte e Atualizações
- **Suporte a Atualizações:** O aplicativo deve permitir atualizações contínuas, utilizando serviços como OTA (Over-the-Air Updates) via Expo, para corrigir bugs e adicionar novas funcionalidades de forma transparente aos usuários.
- **Suporte Técnico:** Um canal de suporte ao usuário deve ser implementado, garantindo que os usuários possam reportar problemas ou solicitar ajuda diretamente por meio da interface do aplicativo.

## 12. Segurança de API
- **Autenticação via Token:** O aplicativo deve utilizar tokens de autenticação (JWT ou OAuth 2.0) para proteger as interações com a API, garantindo que apenas usuários autenticados possam acessar os endpoints protegidos.
- **SSL/TLS:** Toda comunicação entre o aplicativo e a API deve ser criptografada usando SSL/TLS, para garantir a privacidade e segurança dos dados em trânsito.

---

# Tecnologias, Versões, Módulos e Bibliotecas

## 1. Tecnologias
- **React Native:** Framework principal utilizado para o desenvolvimento do aplicativo móvel.
- **Expo:** Ferramenta e SDK para simplificar o desenvolvimento de aplicativos React Native.
- **SQLite:** Banco de dados local utilizado para armazenar informações de agendamentos, colaboradores e serviços.
- **React Navigation:** Biblioteca utilizada para implementar a navegação entre as telas do aplicativo.
- **React Native Paper:** Biblioteca de componentes UI, utilizada para criar interfaces com design material.
- **DateTimePicker:** Componente usado para selecionar datas e horários.
- **RNPickerSelect:** Biblioteca para selecionar opções em campos de dropdown.
- **AsyncStorage:** Utilizado para armazenamento persistente de pequenos dados locais.
- **ThemeProvider:** Gerenciador de temas escuros e claros para a personalização do aplicativo.

## 2. Versões
- **React Native:** Versão 0.71.0 ou superior.
- **Expo:** Versão 48.0.0 ou superior.
- **SQLite:** Utilizando o módulo `expo-sqlite` para integrar o banco de dados SQLite ao React Native.
- **React Navigation:** Versão 6.x.
- **React Native Paper:** Versão 5.x.
- **AsyncStorage:** Versão 1.15.9 (gerenciado pelo pacote `@react-native-async-storage/async-storage`).

## 3. Módulos e Bibliotecas
- **@react-navigation/native:** Navegação principal entre as telas.
- **@react-navigation/stack:** Navegação empilhada entre as telas do aplicativo.
- **@react-native-community/datetimepicker:** Para a seleção de data e hora nos agendamentos.
- **react-native-paper:** Componentes baseados em Material Design, como botões, checkboxes, modais.
- **react-native-sqlite-storage ou expo-sqlite:** Para a integração com o banco de dados SQLite.
- **RNPickerSelect:** Utilizado para a seleção de serviços e colaboradores em formulários dropdown.
- **expo:** Ambiente e SDK para desenvolvimento simplificado de aplicativos React Native.
- **react-native-async-storage/async-storage:** Biblioteca para persistir dados simples localmente, como configurações de tema ou informações temporárias.
- **expo-status-bar:** Controle da barra de status do aplicativo, permitindo personalizar cores e comportamento.

## 4. Outras Bibliotecas Auxiliares
- **expo-updates:** Para gerenciar atualizações Over-the-Air (OTA) no aplicativo.
- **expo-av:** Possível uso para integração de áudio/vídeo no app (se necessário em futuras versões).
- **expo-font:** Gerenciamento de fontes personalizadas.
- **expo-constants:** Acessa constantes nativas do dispositivo, como IDs ou informações do sistema.
- **react-native-vector-icons:** Conjunto de ícones para uso nos botões e demais partes da UI.
- **expo-secure-store:** Armazenamento seguro de dados sensíveis, como tokens de autenticação.

