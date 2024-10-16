#Diagrama de classe

![Diagrama](https://raw.githubusercontent.com/cesar1014/APPAgendamento/main/assets/Untitled%20diagram-2024-10-15-231328.png)

![Untitled diagram-2024-10-15-231328](https://github.com/user-attachments/assets/f6617414-d81a-4969-b06d-4cba320de740)



| Classe               | Atributos                                             | Métodos                                               | Descrição                                      |
|---------------------|------------------------------------------------------|------------------------------------------------------|------------------------------------------------|
| **Agendamento**     | `int id`                                            |                                                      | Representa um agendamento com suas propriedades. |
|                     | `string nome`                                       |                                                      | Nome do cliente.                              |
|                     | `string telefone`                                   |                                                      | Telefone do cliente.                          |
|                     | `string data`                                       |                                                      | Data do agendamento.                          |
|                     | `string hora`                                       |                                                      | Hora do agendamento.                          |
|                     | `string descricaoServico`                            |                                                      | Descrição do serviço agendado.               |
|                     | `string colaboradorNome`                            |                                                      | Nome do colaborador associado ao agendamento. |

| Classe               | Atributos                                             | Métodos                                               | Descrição                                      |
|---------------------|------------------------------------------------------|------------------------------------------------------|------------------------------------------------|
| **TelaInicial**     | `list<Agendamento> agendamentos`                    | `carregarAgendamentos()`                             | Controla a lógica da tela inicial.            |
|                     | `list<Agendamento> agendamentosFiltrados`          | `manipularMudancaData(event, data)`                 | Gerencia os agendamentos a serem exibidos.   |
|                     | `Date dataSelecionada`                               | `manipularExclusao(agendamento)`                    | Armazena a data selecionada para o filtro.   |
|                     | `boolean mostrarSelecionadorData`                    | `manipularEdicao(agendamento)`                      | Controla a exibição do seletor de data.      |
|                     |                                                      | `iniciarAtendimento(agendamento)`                   | Inicia o atendimento para o agendamento.      |
|                     |                                                      | `limparFiltro()`                                     | Limpa o filtro aplicado.                      |

| Classe               | Atributos                                             | Métodos                                               | Descrição                                      |
|---------------------|------------------------------------------------------|------------------------------------------------------|------------------------------------------------|
| **CartaoAgendamento**| `Agendamento agendamento`                           | `obterIconePeriodo(hora)`                            | Exibe um único agendamento e suas ações.      |
|                     | `boolean mostrarAcoes`                               | `renderizar()`                                       | Controla a exibição das ações disponíveis.    |

| Classe               | Atributos                                             | Métodos                                               | Descrição                                      |
|---------------------|------------------------------------------------------|------------------------------------------------------|------------------------------------------------|
| **ContextoTema**    | `string tema`                                        |                                                      | Contém informações sobre o tema do aplicativo. |
|                     | `boolean modoEscuro`                                |                                                      | Indica se o aplicativo está no modo escuro.   |

| Classe               | Atributos                                             | Métodos                                               | Descrição                                      |
|---------------------|------------------------------------------------------|------------------------------------------------------|------------------------------------------------|
| **SeletorDataHora** | `Date valor`                                         | `aoMudar(event, data)`                               | Representa o seletor de data no aplicativo.    |
|                     | `modo`                                              |                                                      | Indica o modo de exibição do seletor.         |
|                     | `exibir`                                            |                                                      | Indica como o seletor é exibido.              |
