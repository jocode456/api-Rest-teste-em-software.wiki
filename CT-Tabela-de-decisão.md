# Casos de Teste - Tabela de Decisão

DT-001
Nome do Teste: Cadastro de Pessoa Assistida — Combinações de Condições
Técnica Aplicada: Tabela de Decisão
Rastreabilidade: RF01

Pré-condições: Usuário logado e na tela de cadastro de assistido.

Tabela de Decisão:

| Condições                       | R1 | R2 | R3 |
| ------------------------------- | -- | -- | -- |
| Campos obrigatórios preenchidos | S  | N  | S  |
| Dados válidos                   | S  | -  | N  |
| **Ações**                       |    |    |    |
| Cadastrar assistido             | X  | -  | -  |
| Exibir erro                     | -  | X  | X  |

Passos para Execução:
1. Acessar a tela de cadastro de assistido.
2. Preencher os campos conforme a regra testada (R1, R2 ou R3).
3. Confirmar o cadastro.

Resultado Esperado: Somente a regra R1 (campos preenchidos e dados válidos) deve concluir o cadastro com sucesso. As demais regras devem exibir erro.

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou

---

DT-002
Nome do Teste: Registro de Informações do Assistido — Combinações de Condições
Técnica Aplicada: Tabela de Decisão
Rastreabilidade: RF02

Pré-condições: Usuário com sessão ativa no sistema.

Tabela de Decisão:

| Condições             | R1 | R2 | R3 |
| --------------------- | -- | -- | -- |
| Usuário logado        | S  | N  | S  |
| Assistido selecionado | S  | -  | N  |
| Data/hora válidas     | S  | -  | N  |
| **Ações**             |    |    |    |
| Salvar informações    | X  | -  | -  |
| Bloquear operação     | -  | X  | X  |
| Exibir erro           | -  | -  | X  |

Passos para Execução:
1. Simular cada regra (R1, R2, R3) de acordo com as condições da tabela.
2. Tentar salvar as informações do assistido.

Resultado Esperado: Apenas R1 deve permitir o salvamento. R2 deve bloquear a operação silenciosamente; R3 deve bloquear e exibir mensagem de erro.

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou

---

DT-003
Nome do Teste: Notificação de Eventos — Combinações de Condições
Técnica Aplicada: Tabela de Decisão
Rastreabilidade: RF03

Pré-condições: Evento cadastrado com data e hora definidas.

Tabela de Decisão:

| Condições               | R1 | R2 | R3 |
| ----------------------- | -- | -- | -- |
| Evento possui data/hora | S  | S  | N  |
| Falta 1 dia             | S  | N  | -  |
| Falta 1 hora            | N  | S  | -  |
| **Ações**               |    |    |    |
| Enviar notificação      | X  | X  | -  |
| Não notificar           | -  | -  | X  |

Passos para Execução:
1. Cadastrar evento e simular cada regra ajustando o tempo restante.
2. Verificar se a notificação é disparada conforme a tabela.

Resultado Esperado: R1 e R2 devem disparar notificação (1 dia e 1 hora antes, respectivamente). R3 não deve disparar notificação por ausência de data/hora.

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou

---

DT-004
Nome do Teste: Gerenciamento de Cuidadores — Combinações de Condições
Técnica Aplicada: Tabela de Decisão
Rastreabilidade: RF04

Pré-condições: Usuário na tela de convite de cuidadores.

Tabela de Decisão:

| Condições               | R1 | R2 | R3 |
| ----------------------- | -- | -- | -- |
| Usuário é administrador | S  | N  | S  |
| E-mail válido           | S  | -  | N  |
| **Ações**               |    |    |    |
| Conceder acesso         | X  | -  | -  |
| Bloquear ação           | -  | X  | -  |
| Exibir erro             | -  | -  | X  |

Passos para Execução:
1. Acessar a tela de gerenciamento de cuidadores.
2. Testar cada regra conforme a combinação de condições.
3. Verificar a ação resultante.

Resultado Esperado: Somente R1 deve conceder acesso. R2 deve bloquear a ação por falta de permissão; R3 deve exibir erro de e-mail inválido.

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou

---

DT-005
Nome do Teste: Visualização de Informações — Combinações de Condições
Técnica Aplicada: Tabela de Decisão
Rastreabilidade: RF05

Pré-condições: Usuário com ou sem sessão ativa e assistido selecionado.

Tabela de Decisão:

| Condições             | R1 | R2 |
| --------------------- | -- | -- |
| Usuário logado        | S  | N  |
| Assistido selecionado | S  | S  |
| **Ações**             |    |    |
| Exibir informações    | X  | -  |
| Bloquear acesso       | -  | X  |

Passos para Execução:
1. Simular R1 (usuário logado) e R2 (usuário não logado).
2. Tentar visualizar as informações do assistido.

Resultado Esperado: R1 deve exibir as informações. R2 deve bloquear o acesso e redirecionar para o login.

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou

---

DT-006
Nome do Teste: Edição de Informações — Combinações de Condições
Técnica Aplicada: Tabela de Decisão
Rastreabilidade: RF06

Pré-condições: Usuário logado e acessando dados de um assistido.

Tabela de Decisão:

| Condições                | R1 | R2 | R3 |
| ------------------------ | -- | -- | -- |
| Usuário possui permissão | S  | N  | S  |
| Dados válidos            | S  | -  | N  |
| **Ações**                |    |    |    |
| Atualizar informações    | X  | -  | -  |
| Bloquear edição          | -  | X  | -  |
| Exibir erro              | -  | -  | X  |

Passos para Execução:
1. Acessar a tela de edição de informações.
2. Simular cada regra de acordo com a permissão e validade dos dados.
3. Confirmar a edição.

Resultado Esperado: Apenas R1 deve atualizar as informações. R2 deve bloquear por falta de permissão; R3 deve exibir erro de dados inválidos.

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou

---

DT-007
Nome do Teste: Exclusão de Registros — Combinações de Condições
Técnica Aplicada: Tabela de Decisão
Rastreabilidade: RF07

Pré-condições: Usuário logado com acesso à lista de registros do assistido.

Tabela de Decisão:

| Condições                  | R1 | R2 | R3 |
| -------------------------- | -- | -- | -- |
| Registro existe            | S  | S  | N  |
| Usuário confirmou exclusão | S  | N  | -  |
| **Ações**                  |    |    |    |
| Excluir registro           | X  | -  | -  |
| Cancelar exclusão          | -  | X  | -  |
| Exibir erro                | -  | -  | X  |

Passos para Execução:
1. Localizar o registro conforme a regra a ser testada.
2. Clicar em "Excluir" e confirmar ou cancelar conforme a regra.

Resultado Esperado: R1 deve excluir o registro. R2 deve cancelar. R3 deve exibir erro por ausência do registro.

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou

---

DT-008
Nome do Teste: Recuperação de Senha — Combinações de Condições
Técnica Aplicada: Tabela de Decisão
Rastreabilidade: RF08

Pré-condições: Usuário na tela de recuperação de senha.

Tabela de Decisão:

| Condições                  | R1 | R2 | R3 |
| -------------------------- | -- | -- | -- |
| E-mail cadastrado          | S  | N  | S  |
| Nova senha válida          | -  | -  | S  |
| **Ações**                  |    |    |    |
| Enviar link de recuperação | X  | -  | -  |
| Exibir erro                | -  | X  | X  |
| Atualizar senha            | -  | -  | X  |

Passos para Execução:
1. Informar o e-mail conforme a regra testada.
2. Verificar se o link é enviado ou se erro é exibido.
3. Para R3, acessar o link e informar nova senha válida.

Resultado Esperado: R1 envia o link. R2 exibe erro por e-mail não cadastrado. R3 exibe erro de validação e atualiza a senha apenas se válida.

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou

---

DT-009
Nome do Teste: Autenticação de Usuário — Combinações de Condições
Técnica Aplicada: Tabela de Decisão
Rastreabilidade: RF09

Pré-condições: Usuário na tela de login.

Tabela de Decisão:

| Condições               | R1 | R2 | R3 |
| ----------------------- | -- | -- | -- |
| E-mail correto          | S  | S  | N  |
| Senha correta           | S  | N  | -  |
| **Ações**               |    |    |    |
| Permitir login          | X  | -  | -  |
| Negar acesso            | -  | X  | X  |
| Exibir mensagem de erro | -  | X  | X  |

Passos para Execução:
1. Inserir e-mail e senha conforme a regra testada.
2. Clicar em "Entrar".

Resultado Esperado: R1 deve redirecionar ao painel. R2 e R3 devem negar o acesso e exibir mensagem de erro.

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou

---

DT-010
Nome do Teste: Gerenciamento de Múltiplos Assistidos — Combinações de Condições
Técnica Aplicada: Tabela de Decisão
Rastreabilidade: RF10

Pré-condições: Sistema com mais de um assistido cadastrado.

Tabela de Decisão:

| Condições                                | R1 | R2 |
| ---------------------------------------- | -- | -- |
| Usuário logado                           | S  | N  |
| Existem múltiplos assistidos cadastrados | S  | S  |
| **Ações**                                |    |    |
| Exibir lista de assistidos               | X  | -  |
| Bloquear acesso                          | -  | X  |

Passos para Execução:
1. Simular R1 (logado) e R2 (não logado).
2. Tentar acessar a lista de assistidos.

Resultado Esperado: R1 exibe a lista. R2 bloqueia o acesso e redireciona para login.

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou

---

DT-011
Nome do Teste: Compartilhamento de Informações do Assistido — Combinações de Condições
Técnica Aplicada: Tabela de Decisão
Rastreabilidade: RF11

Pré-condições: Usuário logado na tela de compartilhamento.

Tabela de Decisão:

| Condições                 | R1 | R2 | R3 |
| ------------------------- | -- | -- | -- |
| Usuário possui permissão  | S  | N  | S  |
| Destinatário válido       | S  | -  | N  |
| **Ações**                 |    |    |    |
| Compartilhar informações  | X  | -  | -  |
| Bloquear compartilhamento | -  | X  | -  |
| Exibir erro               | -  | -  | X  |

Passos para Execução:
1. Acessar a função de compartilhamento.
2. Simular cada regra com as condições correspondentes.
3. Confirmar o compartilhamento.

Resultado Esperado: R1 compartilha com sucesso. R2 bloqueia por falta de permissão; R3 exibe erro de destinatário inválido.

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou

---

DT-012
Nome do Teste: Agendamento de Eventos — Combinações de Condições
Técnica Aplicada: Tabela de Decisão
Rastreabilidade: RF12

Pré-condições: Usuário logado e na tela de agendamento.

Tabela de Decisão:

| Condições          | R1 | R2 | R3 |
| ------------------ | -- | -- | -- |
| Data válida        | S  | N  | S  |
| Horário disponível | S  | -  | N  |
| **Ações**          |    |    |    |
| Agendar evento     | X  | -  | -  |
| Exibir erro        | -  | X  | X  |

Passos para Execução:
1. Preencher os dados do evento conforme a regra testada.
2. Confirmar o agendamento.

Resultado Esperado: R1 agenda o evento com sucesso. R2 exibe erro de data inválida; R3 exibe erro de horário indisponível.

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou

---

DT-013
Nome do Teste: Upload de Documentos do Assistido — Combinações de Condições
Técnica Aplicada: Tabela de Decisão
Rastreabilidade: RF13

Pré-condições: Usuário logado na tela de upload de documentos.

Tabela de Decisão:

| Condições           | R1 | R2 | R3 |
| ------------------- | -- | -- | -- |
| Arquivo selecionado | S  | N  | S  |
| Formato permitido   | S  | -  | N  |
| **Ações**           |    |    |    |
| Realizar upload     | X  | -  | -  |
| Exibir erro         | -  | X  | X  |

Passos para Execução:
1. Clicar em "Adicionar Documento".
2. Selecionar arquivo conforme a regra testada.
3. Enviar.

Resultado Esperado: R1 realiza o upload com sucesso. R2 exibe erro por ausência de arquivo; R3 exibe erro de formato não permitido.

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou

---

DT-014
Nome do Teste: Histórico de Atividades — Combinações de Condições
Técnica Aplicada: Tabela de Decisão
Rastreabilidade: RF14

Pré-condições: Sistema com histórico de atividades gerado.

Tabela de Decisão:

| Condições            | R1 | R2 | R3 |
| -------------------- | -- | -- | -- |
| Usuário logado       | S  | N  | S  |
| Histórico disponível | S  | -  | N  |
| **Ações**            |    |    |    |
| Exibir histórico     | X  | -  | -  |
| Bloquear acesso      | -  | X  | -  |
| Exibir erro          | -  | -  | X  |

Passos para Execução:
1. Acessar a seção de histórico conforme a regra testada.
2. Verificar o comportamento do sistema.

Resultado Esperado: R1 exibe o histórico. R2 bloqueia por usuário não autenticado; R3 exibe erro de histórico indisponível.

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou

---

DT-015
Nome do Teste: Cadastro de Medicações — Combinações de Condições
Técnica Aplicada: Tabela de Decisão
Rastreabilidade: RF15

Pré-condições: Usuário logado na tela de cadastro de medicações do assistido.

Tabela de Decisão:

| Condições                    | R1 | R2 | R3 |
| ---------------------------- | -- | -- | -- |
| Nome da medicação preenchido | S  | N  | S  |
| Dosagem válida               | S  | -  | N  |
| **Ações**                    |    |    |    |
| Salvar medicação             | X  | -  | -  |
| Exibir erro                  | -  | X  | X  |

Passos para Execução:
1. Preencher os dados da medicação conforme a regra testada.
2. Salvar.

Resultado Esperado: R1 salva a medicação com sucesso. R2 exibe erro por nome ausente; R3 exibe erro por dosagem inválida.

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou

---

DT-016
Nome do Teste: Exportação de Relatórios — Combinações de Condições
Técnica Aplicada: Tabela de Decisão
Rastreabilidade: RF16

Pré-condições: Usuário logado na tela de relatórios.

Tabela de Decisão:

| Condições                | R1 | R2 | R3 |
| ------------------------ | -- | -- | -- |
| Usuário possui permissão | S  | N  | S  |
| Relatório disponível     | S  | -  | N  |
| **Ações**                |    |    |    |
| Exportar relatório       | X  | -  | -  |
| Bloquear exportação      | -  | X  | -  |
| Exibir erro              | -  | -  | X  |

Passos para Execução:
1. Acessar a tela de exportação de relatórios.
2. Simular cada regra conforme permissão e disponibilidade do relatório.
3. Confirmar a exportação.

Resultado Esperado: R1 exporta com sucesso. R2 bloqueia por falta de permissão; R3 exibe erro de relatório indisponível.

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou