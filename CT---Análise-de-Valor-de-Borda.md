# Casos de Teste — Análise de Valor de Borda (BVA)
## Sistema: HealthTrack — Organização de Cuidados Compartilhados

## PARTE 1 — Requisitos de Sistema (Regras de Negócio)

---

### BVA-001 — Janela de Antecipação de Medicamento

**Rastreabilidade:** RdN04 — Janela de Segurança de Medicamentos
**Requisito:** Não é permitido marcar "Medicamento Tomado" com antecedência **maior que 30 minutos** do horário agendado.

#### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Muito antecipado | Mais de 30 min antes do horário agendado | **Inválida** |
| P2 | Dentro da janela permitida | De 0 a 30 min antes do horário agendado | **Válida** |
| P3 | No horário ou após | Igual ou posterior ao horário agendado | **Válida** |

#### Caso de Teste

| Campo | Detalhe |
|---|---|
| **ID** | BVA-001 |
| **Nome** | Validação da janela de antecipação de confirmação de medicamento |
| **Técnica** | Boundary Value Analysis (BVA) |
| **Rastreabilidade** | RdN04 |
| **Pré-condição** | Medicamento agendado para 14:00; usuário logado como cuidador |

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | 30 min antes — confirmação às 13:30 | Válida | ✅ Sistema permite marcar "Tomado" |
| Máximo aceito (P2/P3) | No exato horário — confirmação às 14:00 | Válida | ✅ Sistema permite marcar "Tomado" |
| Abaixo do mínimo (P1) | 31 min antes — confirmação às 13:29 | Inválida | ❌ Sistema bloqueia com alerta de segurança |
| Acima do máximo | Após o horário — confirmação às 14:01 | Válida (P3) | ✅ Sistema permite marcar "Tomado" |

| **Status** | ☐ Pendente / ☐ Passou / ☐ Falhou |
|---|---|

---

### BVA-002 — Prazo de Imutabilidade de Notas de Evolução

**Rastreabilidade:** RdN07 — Imutabilidade do Histórico
**Requisito:** Notas de evolução **não podem ser excluídas após 1 hora (60 min)** de sua criação.

#### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Dentro do prazo de exclusão | 0 a 59 min após criação | **Válida** (exclusão permitida) |
| P2 | No limite exato | Exatamente 60 min após criação | **Inválida** (bloqueio já ativo) |
| P3 | Fora do prazo | Mais de 60 min após criação | **Inválida** (exclusão bloqueada) |

#### Caso de Teste

| Campo | Detalhe |
|---|---|
| **ID** | BVA-002 |
| **Nome** | Validação do prazo de imutabilidade de notas de evolução |
| **Técnica** | BVA |
| **Rastreabilidade** | RdN07, RF07 |
| **Pré-condição** | Nota de evolução cadastrada; usuário logado tenta excluir |

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P1) | Nota criada há 0 min (agora mesmo) | Válida | ✅ Botão "Excluir" disponível; exclusão concluída |
| Máximo aceito (P1) | Nota criada há 59 min | Válida | ✅ Botão "Excluir" disponível; exclusão concluída |
| Abaixo do mínimo inválido | Nota criada há 60 min (limite exato) | Inválida (P2) | ❌ Sistema bloqueia exclusão; exige Nota de Retificação |
| Acima do máximo inválido | Nota criada há 61 min | Inválida (P3) | ❌ Sistema bloqueia exclusão; exige Nota de Retificação |

| **Status** | ☐ Pendente / ☐ Passou / ☐ Falhou |
|---|---|

---

### BVA-003 — Janela de Segurança — Valor Adjacente Inferior (29 min)

**Rastreabilidade:** RdN04
**Requisito:** Confirmação com 29 min de antecedência deve ser aceita (está dentro da janela de 30 min).

#### Partições de Equivalência

*(Mesmas de BVA-001 — este CT foca nos valores adjacentes ao limite de 30 min)*

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Muito antecipado | > 30 min de antecedência | **Inválida** |
| P2 | Dentro da janela | 0 a 30 min de antecedência | **Válida** |

#### Caso de Teste

| Campo | Detalhe |
|---|---|
| **ID** | BVA-003 |
| **Nome** | Confirmação de medicamento com 29 e 31 minutos de antecedência (valores adjacentes ao limite) |
| **Técnica** | BVA |
| **Rastreabilidade** | RdN04 |
| **Pré-condição** | Medicamento agendado para 14:00; usuário logado como cuidador |

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | 30 min antes (13:30) | Válida | ✅ Sistema aceita marcação como "Tomado" |
| Valor adjacente interior | 29 min antes (13:31) | Válida | ✅ Sistema aceita marcação como "Tomado" |
| Valor adjacente exterior | 31 min antes (13:29) | Inválida (P1) | ❌ Sistema bloqueia marcação |
| Valor claramente inválido | 60 min antes (13:00) | Inválida (P1) | ❌ Sistema bloqueia marcação |

| **Status** | ☐ Pendente / ☐ Passou / ☐ Falhou |
|---|---|

---

### BVA-004 — Antecedência de Notificação de Eventos (RF03)

**Rastreabilidade:** RF03 — Notificação de eventos
**Requisito:** O sistema deve disparar notificação exatamente **1 hora antes** e **1 dia (24h) antes** do evento.

#### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Muito distante | > 24 h antes do evento | Sem notificação |
| P2 | Momento de alerta 1 dia | Exatamente 24 h (1440 min) antes | **Válida** — notificação disparada |
| P3 | Entre os dois alertas | Entre 61 e 1439 min antes | Sem notificação |
| P4 | Momento de alerta 1 hora | Exatamente 60 min antes | **Válida** — notificação disparada |
| P5 | Muito próximo | < 60 min antes | Sem nova notificação |

#### Caso de Teste

| Campo | Detalhe |
|---|---|
| **ID** | BVA-004 |
| **Nome** | Validação dos momentos exatos de disparo de notificação de evento |
| **Técnica** | BVA |
| **Rastreabilidade** | RF03, RdN05 |
| **Pré-condição** | Evento cadastrado com data/hora definidos; cuidadores com acesso ativo |

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (alerta 1h) | Exatamente 60 min antes do evento | Válida (P4) | ✅ Notificação enviada a todos os cuidadores |
| Máximo aceito (alerta 1d) | Exatamente 1440 min (24h) antes | Válida (P2) | ✅ Notificação enviada a todos os cuidadores |
| Abaixo do mínimo | 59 min antes | Sem notificação (P5) | ❌ Nenhuma notificação disparada |
| Acima do máximo | 1441 min (25h) antes | Sem notificação (P1) | ❌ Nenhuma notificação disparada |

| **Status** | ☐ Pendente / ☐ Passou / ☐ Falhou |
|---|---|

---

### BVA-005 — Registro de Autoria e Timestamp (RdN03)

**Rastreabilidade:** RdN03 — Registro de Autoria
**Requisito:** Toda ação deve registrar automaticamente o ID do usuário e o timestamp. O timestamp deve ser um momento **presente ou passado** (nunca futuro).

#### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Timestamp futuro | > data/hora atual | **Inválida** |
| P2 | Timestamp presente | = data/hora atual (momento da ação) | **Válida** |
| P3 | Timestamp passado | < data/hora atual | **Inválida** (adulteração de histórico) |

#### Caso de Teste

| Campo | Detalhe |
|---|---|
| **ID** | BVA-005 |
| **Nome** | Validação do timestamp gerado automaticamente no registro de ações |
| **Técnica** | BVA |
| **Rastreabilidade** | RdN03 |
| **Pré-condição** | Usuário logado realiza qualquer ação (inserção de nota, medicamento ou marcação) |

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | Timestamp = data/hora atual do servidor | Válida | ✅ Ação salva com timestamp correto e ID do usuário |
| Máximo aceito (P2) | Timestamp = data/hora atual do servidor | Válida | ✅ Mesma validação — campo tem ponto único de borda |
| Valor inválido inferior | Timestamp anterior à data atual (ex: ontem) | Inválida (P3) | ❌ Sistema rejeita ou ignora timestamp manipulado |
| Valor inválido superior | Timestamp posterior à data atual (ex: amanhã) | Inválida (P1) | ❌ Sistema rejeita ou ignora timestamp futuro |

| **Status** | ☐ Pendente / ☐ Passou / ☐ Falhou |
|---|---|

---

### BVA-006 — Alerta de Parâmetros Críticos de Sinais Vitais (RdN08)

**Rastreabilidade:** RdN08 — Alerta de Parâmetros Críticos; RF02 — Registro de informações
**Requisito:** Ao registrar frequência cardíaca fora da faixa de normalidade pré-configurada pelo administrador (exemplo: 60–100 bpm), o sistema deve disparar notificação de alerta.

#### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Abaixo da faixa normal | < 60 bpm | **Válida para salvar** + dispara alerta crítico |
| P2 | Dentro da faixa normal | 60 a 100 bpm | **Válida** — sem alerta |
| P3 | Acima da faixa normal | > 100 bpm | **Válida para salvar** + dispara alerta crítico |
| P4 | Valor impossível | ≤ 0 bpm | **Inválida** — rejeitada pelo sistema |

#### Caso de Teste

| Campo | Detalhe |
|---|---|
| **ID** | BVA-006 |
| **Nome** | Validação dos limites de alerta de frequência cardíaca |
| **Técnica** | BVA |
| **Rastreabilidade** | RdN08, RF02 |
| **Pré-condição** | Faixa de normalidade configurada como 60–100 bpm; cuidador na tela de sinais vitais |

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo da faixa normal | 60 bpm | P2 (normal) | ✅ Registro salvo; sem alerta disparado |
| Máximo da faixa normal | 100 bpm | P2 (normal) | ✅ Registro salvo; sem alerta disparado |
| Abaixo do mínimo (alerta) | 59 bpm | P1 (crítico baixo) | ✅ Registro salvo + ❗ Alerta crítico enviado a todos |
| Acima do máximo (alerta) | 101 bpm | P3 (crítico alto) | ✅ Registro salvo + ❗ Alerta crítico enviado a todos |

| **Status** | ☐ Pendente / ☐ Passou / ☐ Falhou |
|---|---|

---

### BVA-007 — Visibilidade de Elementos Críticos (RdN10)

**Rastreabilidade:** RdN10 — Interface Adaptativa
**Requisito:** Elementos críticos devem estar a **no máximo 2 cliques** da tela inicial.

#### Partições de Equivalência

| # | Partição | Número de cliques | Classificação |
|---|---|---|---|
| P1 | Acesso direto | 1 clique a partir da tela inicial | **Válida** |
| P2 | Acesso no limite | 2 cliques a partir da tela inicial | **Válida** |
| P3 | Acesso além do limite | 3 ou mais cliques | **Inválida** |

#### Caso de Teste

| Campo | Detalhe |
|---|---|
| **ID** | BVA-007 |
| **Nome** | Validação da profundidade de navegação até elementos críticos |
| **Técnica** | BVA |
| **Rastreabilidade** | RdN10 |
| **Pré-condição** | Usuário na tela inicial do aplicativo |

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P1) | 1 clique para acessar botão de pânico/alarme | Válida | ✅ Elemento acessível |
| Máximo aceito (P2) | 2 cliques para acessar contato de emergência | Válida | ✅ Elemento acessível dentro do limite |
| Abaixo do mínimo | 0 cliques (elemento na própria tela inicial) | Válida (melhor que P1) | ✅ Aceitável — supera o requisito |
| Acima do máximo (P3) | 3 cliques para acessar alarme de remédio | Inválida | ❌ Viola RdN10; elemento deve ser reposicionado |

| **Status** | ☐ Pendente / ☐ Passou / ☐ Falhou |
|---|---|

---

### BVA-008 — Resolução de Alerta (RdN05)

**Rastreabilidade:** RdN05 — Persistência do Alarme
**Requisito:** Um alerta só é considerado "Resolvido" após confirmação manual de **pelo menos 1** cuidador. O número mínimo de confirmações é 1; não há limite máximo definido.

#### Partições de Equivalência

| # | Partição | Qtd. confirmações | Classificação |
|---|---|---|---|
| P1 | Sem confirmação | 0 confirmações | **Inválida** — alerta permanece ativo |
| P2 | Com ao menos uma confirmação | ≥ 1 confirmação | **Válida** — alerta resolvido |

#### Caso de Teste

| Campo | Detalhe |
|---|---|
| **ID** | BVA-008 |
| **Nome** | Validação do número mínimo de confirmações para resolução de alerta |
| **Técnica** | BVA |
| **Rastreabilidade** | RdN05 |
| **Pré-condição** | Alerta de medicamento ou consulta ativo no sistema |

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | 1 confirmação manual de cuidador | Válida | ✅ Sistema marca alerta como "Resolvido" |
| Máximo aceito (P2) | 2 confirmações (todos os cuidadores confirmam) | Válida | ✅ Sistema mantém status "Resolvido" |
| Abaixo do mínimo (P1) | 0 confirmações | Inválida | ❌ Alerta permanece ativo; status não muda |
| Tentativa de resolução automática | Sistema resolve sem ação manual | Inválida | ❌ Sistema não deve resolver sem confirmação humana |

| **Status** | ☐ Pendente / ☐ Passou / ☐ Falhou |
|---|---|

---

## PARTE 2 — Requisitos Funcionais

---

### BVA-009 — Comprimento do Nome do Assistido

**Rastreabilidade:** RF01 — Cadastro de pessoa assistida
**Requisito:** O nome do assistido deve ter entre **2 e 100 caracteres** alfabéticos.

#### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Muito curto | < 2 caracteres | **Inválida** |
| P2 | Válido | 2 a 100 caracteres | **Válida** |
| P3 | Muito longo | > 100 caracteres | **Inválida** |

#### Caso de Teste

| Campo | Detalhe |
|---|---|
| **ID** | BVA-009 |
| **Nome** | Validação dos limites de comprimento do nome do assistido |
| **Técnica** | BVA |
| **Rastreabilidade** | RF01 |
| **Pré-condição** | Usuário logado na tela de cadastro de assistido |

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | Nome com 2 caracteres (ex: "Li") | Válida | ✅ Cadastro realizado com sucesso |
| Máximo aceito (P2) | Nome com 100 caracteres | Válida | ✅ Cadastro realizado com sucesso |
| Abaixo do mínimo (P1) | Nome com 1 caractere (ex: "A") | Inválida | ❌ Sistema exibe "Nome muito curto" |
| Acima do máximo (P3) | Nome com 101 caracteres | Inválida | ❌ Sistema exibe "Nome excede o limite permitido" |

| **Status** | ☐ Pendente / ☐ Passou / ☐ Falhou |
|---|---|

---

### BVA-010 — Comprimento de Notas do Diário de Cuidados

**Rastreabilidade:** RF02 — Registro de informações do assistido
**Requisito:** Notas devem ter entre **1 e 500 caracteres**.

#### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Vazia | 0 caracteres | **Inválida** |
| P2 | Válida | 1 a 500 caracteres | **Válida** |
| P3 | Muito longa | > 500 caracteres | **Inválida** |

#### Caso de Teste

| Campo | Detalhe |
|---|---|
| **ID** | BVA-010 |
| **Nome** | Validação dos limites de comprimento das notas do diário |
| **Técnica** | BVA |
| **Rastreabilidade** | RF02 |
| **Pré-condição** | Usuário logado; assistido selecionado; tela de nova nota aberta |

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | Nota com 1 caractere (ex: "X") | Válida | ✅ Nota salva com sucesso |
| Máximo aceito (P2) | Nota com 500 caracteres | Válida | ✅ Nota salva com sucesso |
| Abaixo do mínimo (P1) | Campo vazio — 0 caracteres | Inválida | ❌ Sistema exibe "O campo não pode estar vazio" |
| Acima do máximo (P3) | Nota com 501 caracteres | Inválida | ❌ Sistema impede digitação ou exibe erro de limite |

| **Status** | ☐ Pendente / ☐ Passou / ☐ Falhou |
|---|---|

---

### BVA-011 — Horário de Medicamento (Formato 24h)

**Rastreabilidade:** RF02, RF03 — Registro de informações / Notificação de eventos
**Requisito:** O horário de medicamento deve ser um horário válido no formato 24h: **00:00 a 23:59**.

#### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Abaixo do mínimo | Horário negativo ou inválido (ex: -01:00) | **Inválida** |
| P2 | Válido | 00:00 a 23:59 | **Válida** |
| P3 | Acima do máximo | 24:00 ou superior | **Inválida** |

#### Caso de Teste

| Campo | Detalhe |
|---|---|
| **ID** | BVA-011 |
| **Nome** | Validação dos limites de horário de medicamento no formato 24h |
| **Técnica** | BVA |
| **Rastreabilidade** | RF02, RF03 |
| **Pré-condição** | Cuidador logado na tela de cadastro de medicamento |

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | Horário "00:00" | Válida | ✅ Horário salvo com sucesso |
| Máximo aceito (P2) | Horário "23:59" | Válida | ✅ Horário salvo com sucesso |
| Abaixo do mínimo (P1) | Horário "-01:00" ou "23:60" | Inválida | ❌ Sistema rejeita com "Horário inválido" |
| Acima do máximo (P3) | Horário "24:00" | Inválida | ❌ Sistema rejeita com "Horário inválido" |

| **Status** | ☐ Pendente / ☐ Passou / ☐ Falhou |
|---|---|

---

### BVA-012 — Dosagem de Medicamento (Valor Numérico)

**Rastreabilidade:** RF02, RdN06 — Obrigatoriedade de Dosagem
**Requisito:** A dosagem deve ser um valor numérico **positivo** maior que zero. Limite máximo de referência: 9999 unidades.

#### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Zero ou negativo | ≤ 0 | **Inválida** |
| P2 | Válido | 0,01 a 9999 | **Válida** |
| P3 | Excessivo | > 9999 | **Inválida** |

#### Caso de Teste

| Campo | Detalhe |
|---|---|
| **ID** | BVA-012 |
| **Nome** | Validação dos limites numéricos da dosagem de medicamento |
| **Técnica** | BVA |
| **Rastreabilidade** | RF02, RdN06 |
| **Pré-condição** | Cuidador logado; assistido selecionado; unidade de medida preenchida |

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | Dosagem = 0,01 | Válida | ✅ Medicamento registrado com sucesso |
| Máximo aceito (P2) | Dosagem = 9999 | Válida | ✅ Medicamento registrado com sucesso |
| Abaixo do mínimo (P1) | Dosagem = 0 | Inválida | ❌ Sistema exibe "Dosagem deve ser maior que zero" |
| Acima do máximo (P3) | Dosagem = 10000 | Inválida | ❌ Sistema exibe erro de valor fora do intervalo |

| **Status** | ☐ Pendente / ☐ Passou / ☐ Falhou |
|---|---|

---

### BVA-013 — Data de Nascimento do Assistido

**Rastreabilidade:** RF01 — Cadastro de pessoa assistida
**Requisito:** A data de nascimento deve ser uma data **no passado**, no intervalo de **01/01/1900 até o dia anterior à data atual**.

#### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Anterior ao limite histórico | < 01/01/1900 | **Inválida** |
| P2 | Válida | 01/01/1900 a 05/06/2026 (D-1) | **Válida** |
| P3 | Data atual ou futura | ≥ 06/06/2026 (data de hoje) | **Inválida** |

#### Caso de Teste

| Campo | Detalhe |
|---|---|
| **ID** | BVA-013 |
| **Nome** | Validação dos limites da data de nascimento do assistido |
| **Técnica** | BVA |
| **Rastreabilidade** | RF01 |
| **Pré-condição** | Usuário logado na tela de cadastro de assistido |

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | 01/01/1900 | Válida | ✅ Cadastro realizado com sucesso |
| Máximo aceito (P2) | 05/06/2026 (ontem) | Válida | ✅ Cadastro realizado com sucesso |
| Abaixo do mínimo (P1) | 31/12/1899 | Inválida | ❌ Sistema exibe "Data de nascimento inválida" |
| Acima do máximo (P3) | 06/06/2026 (hoje) | Inválida | ❌ Sistema exibe "Data não pode ser hoje ou futura" |

| **Status** | ☐ Pendente / ☐ Passou / ☐ Falhou |
|---|---|

---

### BVA-014 — Peso do Assistido

**Rastreabilidade:** RF01, RF02 — Cadastro e registro de informações
**Requisito:** O peso deve ser um valor numérico positivo dentro de um intervalo fisiológico realista: **0,5 kg a 300 kg**.

#### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Inválido baixo | ≤ 0 kg | **Inválida** |
| P2 | Válido | 0,5 a 300 kg | **Válida** |
| P3 | Inválido alto | > 300 kg | **Inválida** |

#### Caso de Teste

| Campo | Detalhe |
|---|---|
| **ID** | BVA-014 |
| **Nome** | Validação dos limites do campo de peso do assistido |
| **Técnica** | BVA |
| **Rastreabilidade** | RF01, RF02 |
| **Pré-condição** | Usuário logado; tela de informações físicas do assistido aberta |

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | Peso = 0,5 kg | Válida | ✅ Registro salvo com sucesso |
| Máximo aceito (P2) | Peso = 300 kg | Válida | ✅ Registro salvo com sucesso |
| Abaixo do mínimo (P1) | Peso = 0 kg | Inválida | ❌ Sistema exibe "Peso deve ser maior que zero" |
| Acima do máximo (P3) | Peso = 300,1 kg | Inválida | ❌ Sistema exibe "Peso fora do intervalo permitido" |

| **Status** | ☐ Pendente / ☐ Passou / ☐ Falhou |
|---|---|

---

### BVA-015 — Comprimento do Telefone do Cuidador

**Rastreabilidade:** RF04 — Gerenciamento de cuidadores
**Requisito:** O telefone deve conter de **10 a 11 dígitos numéricos** (formato brasileiro).

#### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Muito curto | < 10 dígitos | **Inválida** |
| P2 | Válido | 10 a 11 dígitos | **Válida** |
| P3 | Muito longo | > 11 dígitos | **Inválida** |

#### Caso de Teste

| Campo | Detalhe |
|---|---|
| **ID** | BVA-015 |
| **Nome** | Validação dos limites de dígitos do telefone do cuidador |
| **Técnica** | BVA |
| **Rastreabilidade** | RF04 |
| **Pré-condição** | Usuário administrador logado; tela de gerenciamento de cuidadores aberta |

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | Telefone com 10 dígitos (ex: "1133334444") | Válida | ✅ Telefone salvo com sucesso |
| Máximo aceito (P2) | Telefone com 11 dígitos (ex: "11933334444") | Válida | ✅ Telefone salvo com sucesso |
| Abaixo do mínimo (P1) | Telefone com 9 dígitos (ex: "113333444") | Inválida | ❌ Sistema exibe "Número de telefone inválido" |
| Acima do máximo (P3) | Telefone com 12 dígitos (ex: "119333344445") | Inválida | ❌ Sistema exibe "Número de telefone inválido" |

| **Status** | ☐ Pendente / ☐ Passou / ☐ Falhou |
|---|---|

---

### BVA-016 — Comprimento da Senha do Usuário

**Rastreabilidade:** RF08 — Recuperação de senha; RF09 — Autenticação de usuário
**Requisito:** A senha deve ter no mínimo **8 caracteres**. Limite máximo de referência: **128 caracteres**.

#### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Muito curta | < 8 caracteres | **Inválida** |
| P2 | Válida | 8 a 128 caracteres | **Válida** |
| P3 | Muito longa | > 128 caracteres | **Inválida** |

#### Caso de Teste

| Campo | Detalhe |
|---|---|
| **ID** | BVA-016 |
| **Nome** | Validação dos limites de comprimento da senha no cadastro e redefinição |
| **Técnica** | BVA |
| **Rastreabilidade** | RF08, RF09 |
| **Pré-condição** | Usuário na tela de definição ou redefinição de senha |

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | Senha com 8 caracteres (ex: "Abc1234!") | Válida | ✅ Senha aceita e salva com sucesso |
| Máximo aceito (P2) | Senha com 128 caracteres | Válida | ✅ Senha aceita e salva com sucesso |
| Abaixo do mínimo (P1) | Senha com 7 caracteres (ex: "Abc123!") | Inválida | ❌ Sistema exibe "Senha deve ter no mínimo 8 caracteres" |
| Acima do máximo (P3) | Senha com 129 caracteres | Inválida | ❌ Sistema exibe erro de limite de caracteres excedido |

| **Status** | ☐ Pendente / ☐ Passou / ☐ Falhou |
|---|---|

---

## Sumário de Rastreabilidade — 16 BVAs

| ID | Tipo | Campo Testado | Requisito | Mín. Aceito | Máx. Aceito |
|---|---|---|---|---|---|
| BVA-001 | Sistema | Antecipação de medicamento | RdN04 | 30 min antes | No horário agendado |
| BVA-002 | Sistema | Prazo de exclusão de nota | RdN07 | 0 min após criação | 59 min após criação |
| BVA-003 | Sistema | Valores adjacentes ao limite de 30 min | RdN04 | 30 min antes | 29 min antes (interior) |
| BVA-004 | Sistema | Momento de disparo de notificação | RF03, RdN05 | 60 min antes (1h) | 1440 min antes (1d) |
| BVA-005 | Sistema | Timestamp de autoria de ações | RdN03 | Data/hora atual | Data/hora atual |
| BVA-006 | Sistema | Frequência cardíaca (alerta crítico) | RdN08, RF02 | 60 bpm (normal mín.) | 100 bpm (normal máx.) |
| BVA-007 | Sistema | Profundidade de navegação até elementos críticos | RdN10 | 1 clique | 2 cliques |
| BVA-008 | Sistema | Confirmações para resolver alerta | RdN05 | 1 confirmação | Sem limite definido |
| BVA-009 | Funcional | Comprimento do nome do assistido | RF01 | 2 caracteres | 100 caracteres |
| BVA-010 | Funcional | Comprimento de notas do diário | RF02 | 1 caractere | 500 caracteres |
| BVA-011 | Funcional | Horário de medicamento (24h) | RF02, RF03 | 00:00 | 23:59 |
| BVA-012 | Funcional | Dosagem de medicamento | RF02, RdN06 | 0,01 unidade | 9999 unidades |
| BVA-013 | Funcional | Data de nascimento do assistido | RF01 | 01/01/1900 | D-1 (05/06/2026) |
| BVA-014 | Funcional | Peso do assistido | RF01, RF02 | 0,5 kg | 300 kg |
| BVA-015 | Funcional | Dígitos do telefone do cuidador | RF04 | 10 dígitos | 11 dígitos |
| BVA-016 | Funcional | Comprimento da senha | RF08, RF09 | 8 caracteres | 128 caracteres |

---