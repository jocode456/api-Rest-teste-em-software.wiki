# CT – Tabela de Decisão

## RF01 – Cadastro de pessoa assistida

| Condições | R1 | R2 | R3 |
|---|---|---|---|
| Campos obrigatórios preenchidos | S | N | S |
| Dados válidos | S | - | N |
| **Ações** |  |  |  |
| Cadastrar assistido | X | - | - |
| Exibir erro | - | X | X |

---

## RF02 – Registro de informações do assistido

| Condições | R1 | R2 | R3 |
|---|---|---|---|
| Usuário logado | S | N | S |
| Assistido selecionado | S | - | N |
| Data/hora válidas | S | - | N |
| **Ações** |  |  |  |
| Salvar informações | X | - | - |
| Bloquear operação | - | X | X |
| Exibir erro | - | - | X |

---

## RF03 – Notificação de eventos

| Condições | R1 | R2 | R3 |
|---|---|---|---|
| Evento possui data/hora | S | S | N |
| Falta 1 dia | S | N | - |
| Falta 1 hora | N | S | - |
| **Ações** |  |  |  |
| Enviar notificação | X | X | - |
| Não notificar | - | - | X |

---

## RF04 – Gerenciamento de cuidadores

| Condições | R1 | R2 | R3 |
|---|---|---|---|
| Usuário é administrador | S | N | S |
| E-mail válido | S | - | N |
| **Ações** |  |  |  |
| Conceder acesso | X | - | - |
| Bloquear ação | - | X | - |
| Exibir erro | - | - | X |

---

## RF05 – Visualização de informações

| Condições | R1 | R2 |
|---|---|---|
| Usuário logado | S | N |
| Assistido selecionado | S | S |
| **Ações** |  |  |
| Exibir informações | X | - |
| Bloquear acesso | - | X |

---

## RF06 – Edição de informações

| Condições | R1 | R2 | R3 |
|---|---|---|---|
| Usuário possui permissão | S | N | S |
| Dados válidos | S | - | N |
| **Ações** |  |  |  |
| Atualizar informações | X | - | - |
| Bloquear edição | - | X | - |
| Exibir erro | - | - | X |

---

## RF07 – Exclusão de registros

| Condições | R1 | R2 | R3 |
|---|---|---|---|
| Registro existe | S | S | N |
| Usuário confirmou exclusão | S | N | - |
| **Ações** |  |  |  |
| Excluir registro | X | - | - |
| Cancelar exclusão | - | X | - |
| Exibir erro | - | - | X |

---

## RF08 – Recuperação de senha

| Condições | R1 | R2 | R3 |
|---|---|---|---|
| E-mail cadastrado | S | N | S |
| Nova senha válida | - | - | S |
| **Ações** |  |  |  |
| Enviar link de recuperação | X | - | - |
| Exibir erro | - | X | X |
| Atualizar senha | - | - | X |

---

## RF09 – Autenticação de usuário

| Condições | R1 | R2 | R3 |
|---|---|---|---|
| E-mail correto | S | S | N |
| Senha correta | S | N | - |
| **Ações** |  |  |  |
| Permitir login | X | - | - |
| Negar acesso | - | X | X |
| Exibir mensagem de erro | - | X | X |

---

## RF10 – Gerenciamento de múltiplos assistidos

| Condições | R1 | R2 |
|---|---|---|
| Usuário logado | S | N |
| Existem múltiplos assistidos cadastrados | S | S |
| **Ações** |  |  |
| Exibir lista de assistidos | X | - |
| Bloquear acesso | - | X |