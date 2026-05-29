# Monitoramento: Rastreabilidade

## Índices

### Requisitos

R1 = RF01 – Cadastro de assistido  
R2 = RF02 – Registro de informações  
R3 = RF03 – Notificação de eventos  
R4 = RF04 – Gerenciamento de cuidadores  
R5 = RF05 – Visualização de informações  
R6 = RF06 – Edição de informações  
R7 = RF07 – Exclusão de registros  
R8 = RF08 – Recuperação de senha  
R9 = RF09 – Autenticação  
R10 = RF10 – Gerenciamento de múltiplos assistidos  

---

## Modos de Falha

F1 = Login inválido ou credenciais incorretas  
F2 = Dados inválidos no cadastro  
F3 = Falha de conexão com o servidor  
F4 = Erro ao atualizar informações  
F5 = Erro ao deletar registros  
F6 = Overdose acidental de medicamento  
F7 = Perda de dados  
F8 = Concorrência simultânea  
F9 = SQL Injection / XSS  
F10 = Acesso indevido  

---

## Estados dos Testes

A = Aprovado  
I = Implementado  
C = Em construção  
P = Pendente  
R = Reprovado  
- = Não se aplica  

---

# Matriz de Rastreabilidade — Requisitos

| Teste | Descrição | R1 | R2 | R3 | R4 | R5 | R6 | R7 | R8 | R9 | R10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| T1 | Cadastro de pessoa assistida com dados válidos | A | - | - | - | - | - | - | - | - | - |
| T2 | Cadastro de assistido com campos obrigatórios vazios | I | - | - | - | - | - | - | - | - | - |
| T3 | Cadastro de data de nascimento no futuro | I | - | - | - | - | - | - | - | - | - |
| T4 | Validação do tamanho do nome do assistido | C | - | - | - | - | - | - | - | - | - |
| T5 | Cadastro de peso inválido | P | - | - | - | - | - | - | - | - | - |
| T6 | Registro de medicamento com dados válidos | - | A | - | - | - | - | - | - | - | - |
| T7 | Registro de medicamento sem unidade de medida | - | I | - | - | - | - | - | - | - | - |
| T8 | Upload de imagem inválida | - | C | - | - | - | - | - | - | - | - |
| T9 | Adição de nota vazia | - | C | - | - | - | - | - | - | - | - |
| T10 | Registro de frequência cardíaca inválida | - | P | - | - | - | - | - | - | - | - |
| T11 | Notificação 1 dia antes do evento | - | - | A | - | - | - | - | - | - | - |
| T12 | Notificação 1 hora antes do evento | - | - | I | - | - | - | - | - | - | - |
| T13 | Evento sem data/hora cadastrada | - | - | C | - | - | - | - | - | - | - |
| T14 | Horário inválido de medicamento | - | - | P | - | - | - | - | - | - | - |
| T15 | Persistência do alarme antes de confirmação | - | - | P | - | - | - | - | - | - | - |
| T16 | Convite de cuidador pelo administrador | - | - | - | A | - | - | - | - | - | - |
| T17 | Convite sem permissão administrativa | - | - | - | I | - | - | - | - | - | - |
| T18 | Convite com e-mail inválido | - | - | - | C | - | - | - | - | - | - |
| T19 | Perfil de usuário sem seleção | - | - | - | C | - | - | - | - | - | - |
| T20 | Compartilhamento entre cuidadores | - | - | - | P | - | - | - | - | - | - |
| T21 | Visualização das informações do assistido | - | - | - | - | A | - | - | - | - | - |
| T22 | Visualização cronológica das informações | - | - | - | - | I | - | - | - | - | - |
| T23 | Bloqueio de acesso sem login | - | - | - | - | C | - | - | - | - | - |
| T24 | Visualização sem assistido selecionado | - | - | - | - | P | - | - | - | - | - |
| T25 | Visibilidade imediata de dados | - | - | - | - | P | - | - | - | - | - |
| T26 | Edição com permissão válida | - | - | - | - | - | A | - | - | - | - |
| T27 | Edição sem permissão | - | - | - | - | - | I | - | - | - | - |
| T28 | Edição com dados inválidos | - | - | - | - | - | C | - | - | - | - |
| T29 | Imutabilidade de nota após 1 hora | - | - | - | - | - | A | - | - | - | - |
| T30 | Exclusão de nota antes de 1 hora | - | - | - | - | - | I | - | - | - | - |
| T31 | Exclusão com confirmação | - | - | - | - | - | C | - | - | - | - |
| T32 | Cancelamento da exclusão | - | - | - | - | - | P | - | - | - | - |
| T33 | Recuperação de senha válida | - | - | - | - | - | - | A | - | - | - |
| T34 | Recuperação de senha inválida | - | - | - | - | - | - | I | - | - | - |
| T35 | Redefinição de senha inválida | - | - | - | - | - | - | C | - | - | - |
| T36 | Login com credenciais válidas | - | - | - | - | - | - | - | A | - | - |
| T37 | Login com senha incorreta | - | - | - | - | - | - | - | I | - | - |
| T38 | Login com CAPS LOCK | - | - | - | - | - | - | - | C | - | - |
| T39 | Gerenciamento de múltiplos assistidos | - | - | - | - | - | - | - | - | A | - |
| T40 | Listagem de assistidos vinculados | - | - | - | - | - | - | - | - | I | - |

---

# Matriz de Rastreabilidade — Modos de Falha

| Teste | Descrição | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 | F9 | F10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| TF1 | Login com credenciais inválidas | A | - | - | - | - | - | - | - | - | - |
| TF2 | Login com e-mail sem @ ou domínio | I | - | - | - | - | - | - | - | - | - |
| TF3 | Cadastro com campos obrigatórios faltando | - | A | - | - | - | - | - | - | - | - |
| TF4 | Cadastro com e-mail já existente | - | I | - | - | - | - | - | - | - | - |
| TF5 | Senha composta apenas de espaços | - | C | - | - | - | - | - | - | - | - |
| TF6 | Falha de conexão durante cadastro | - | - | A | - | - | - | - | - | - | - |
| TF7 | Timeout da API | - | - | I | - | - | - | - | - | - | - |
| TF8 | Perda de conexão durante edição | - | - | C | C | - | - | - | - | - | - |
| TF9 | Falha de rede no envio de notificação | - | - | P | - | - | - | - | - | - | - |
| TF10 | Servidor indisponível (Erro 500) | - | - | R | - | - | - | - | - | - | - |
| TF11 | Erro ao atualizar dados do assistido | - | - | - | A | - | - | - | - | - | - |
| TF12 | Atualização com dados inválidos | - | - | - | I | - | - | - | - | - | - |
| TF13 | Atualização simultânea por dois cuidadores | - | - | - | C | - | - | - | C | - | - |
| TF14 | Falha ao salvar medicamento | - | - | - | P | - | - | - | - | - | - |
| TF15 | Erro ao atualizar sinal vital | - | - | - | P | - | - | - | - | - | - |
| TF16 | Erro ao deletar registro existente | - | - | - | - | A | - | - | - | - | - |
| TF17 | Tentativa de deletar registro inexistente | - | - | - | - | I | - | - | - | - | - |
| TF18 | Tentativa de deletar nota protegida | - | - | - | - | C | - | - | - | - | - |
| TF19 | Exclusão sem confirmação do usuário | - | - | - | - | P | - | - | - | - | - |
| TF20 | Exclusão concorrente do mesmo registro | - | - | - | - | P | - | - | P | - | - |
| TF21 | Medicamento confirmado >30 min antes | - | - | - | - | - | A | - | - | - | - |
| TF22 | Medicamento confirmado exatamente 30 min antes | - | - | - | - | - | I | - | - | - | - |
| TF23 | Medicamento confirmado 31 min antes | - | - | - | - | - | C | - | - | - | - |
| TF24 | Alerta vital fora da faixa | - | - | - | - | - | P | - | - | - | - |
| TF25 | Duplo disparo de notificação | - | - | - | - | - | P | - | - | - | - |
| TF26 | Simulação de perda de dados | - | - | - | - | - | - | A | - | - | - |
| TF27 | Crash durante gravação de nota | - | - | - | - | - | - | I | - | - | - |
| TF28 | Registro vital não salvo | - | - | - | - | - | - | C | - | - | - |
| TF29 | Histórico de acesso perdido | - | - | - | - | - | - | P | - | - | - |
| TF30 | Perda de sessão ativa | - | - | - | - | - | - | P | - | - | - |
| TF31 | Múltiplos acessos simultâneos | - | - | - | - | - | - | - | A | - | - |
| TF32 | Edição simultânea do mesmo assistido | - | - | - | - | - | - | - | I | - | - |
| TF33 | Confirmação simultânea de medicamento | - | - | - | - | - | - | - | C | - | - |
| TF34 | Teste de stress com 50+ usuários | - | - | - | - | - | - | - | P | - | - |
| TF35 | Cache inválido após atualização | - | - | - | - | - | - | - | P | - | - |
| TF36 | SQL Injection no login | - | - | - | - | - | - | - | - | A | - |
| TF37 | XSS em campo de notas | - | - | - | - | - | - | - | - | I | - |
| TF38 | SQL Injection no cadastro | - | - | - | - | - | - | - | - | C | - |
| TF39 | Sessão expirada sem reautenticação | - | - | - | - | - | - | - | P | P | - |
| TF40 | Acesso indevido a dados de outro assistido | - | - | - | - | - | - | - | - | - | A |

---

# Legenda

| Símbolo | Significado |
|---|---|
| P | Pendente |
| C | Em construção |
| I | Implementado |
| A | Aprovado |
| R | Reprovado |
| - | Não se aplica |