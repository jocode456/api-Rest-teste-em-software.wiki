# Casos de Teste — Boundary Value Analysis (BVA)

## BVA-001 – Janela de Antecipação de Medicamento

### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Muito antecipado | Mais de 30 min antes do horário agendado | Inválida |
| P2 | Dentro da janela permitida | De 0 a 30 min antes do horário agendado | Válida |
| P3 | No horário ou após | Igual ou posterior ao horário agendado | Válida |

### Pontos de Borda

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | 30 min antes — confirmação às 13:30 | Válida | ✅ Sistema permite marcar "Tomado" |
| Máximo aceito (P2/P3) | No exato horário — confirmação às 14:00 | Válida | ✅ Sistema permite marcar "Tomado" |
| Abaixo do mínimo (P1) | 31 min antes — confirmação às 13:29 | Inválida | ❌ Sistema bloqueia com alerta de segurança |
| Acima do máximo | Após o horário — confirmação às 14:01 | Válida (P3) | ✅ Sistema permite marcar "Tomado" |

**Nome do Teste:** Validação da janela de antecipação de confirmação de medicamento  
**Técnica Aplicada:** Boundary Value Analysis (BVA)  
**Rastreabilidade:** RdN04  
**Pré-condições:** Medicamento agendado para 14:00; usuário logado como cuidador.  

### Passos para Execução:
1. Logar no sistema como cuidador.
2. Acessar a tela de medicamentos do assistido.
3. No horário indicado pelo ponto de borda, tentar marcar o medicamento como "Tomado".
4. Observar resposta do sistema.

**Resultado Esperado:** Confirmações dentro da janela de 30 min ou após o horário devem ser aceitas; antecipações acima de 30 min devem ser bloqueadas com alerta de segurança.  
**Status da Execução:** [ ] Pendente / [ ] Passou / [ ] Falhou

---

## BVA-002 – Prazo de Imutabilidade de Notas de Evolução

### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Dentro do prazo de exclusão | 0 a 59 min após criação | Válida (exclusão permitida) |
| P2 | No limite exato | Exatamente 60 min após criação | Inválida (bloqueio já ativo) |
| P3 | Fora do prazo | Mais de 60 min após criação | Inválida (exclusão bloqueada) |

### Pontos de Borda

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P1) | Nota criada há 0 min (agora mesmo) | Válida | ✅ Botão "Excluir" disponível; exclusão concluída |
| Máximo aceito (P1) | Nota criada há 59 min | Válida | ✅ Botão "Excluir" disponível; exclusão concluída |
| Abaixo do mínimo inválido | Nota criada há 60 min (limite exato) | Inválida (P2) | ❌ Sistema bloqueia exclusão; exige Nota de Retificação |
| Acima do máximo inválido | Nota criada há 61 min | Inválida (P3) | ❌ Sistema bloqueia exclusão; exige Nota de Retificação |

**Nome do Teste:** Validação do prazo de imutabilidade de notas de evolução  
**Técnica Aplicada:** Boundary Value Analysis (BVA)  
**Rastreabilidade:** RdN07, RF07  
**Pré-condições:** Nota de evolução cadastrada; usuário logado tenta excluir.  

### Passos para Execução:
1. Logar no sistema.
2. Acessar o histórico de notas de evolução do assistido.
3. Tentar excluir a nota no tempo indicado pelo ponto de borda.
4. Observar se o botão de exclusão está disponível e se a ação é concluída ou bloqueada.

**Resultado Esperado:** Notas com menos de 60 min devem permitir exclusão; a partir de 60 min exatos o sistema deve bloquear e exigir Nota de Retificação.  
**Status da Execução:** [ ] Pendente / [ ] Passou / [ ] Falhou

---

## BVA-003 – Janela de Segurança — Valores Adjacentes ao Limite de 30 min

### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Muito antecipado | Mais de 30 min de antecedência | Inválida |
| P2 | Dentro da janela | De 0 a 30 min de antecedência | Válida |

### Pontos de Borda

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | 30 min antes — 13:30 | Válida | ✅ Sistema aceita marcação como "Tomado" |
| Valor adjacente interior | 29 min antes — 13:31 | Válida | ✅ Sistema aceita marcação como "Tomado" |
| Valor adjacente exterior | 31 min antes — 13:29 | Inválida (P1) | ❌ Sistema bloqueia marcação |
| Valor claramente inválido | 60 min antes — 13:00 | Inválida (P1) | ❌ Sistema bloqueia marcação |

**Nome do Teste:** Confirmação de medicamento com 29 e 31 minutos de antecedência (valores adjacentes ao limite)  
**Técnica Aplicada:** Boundary Value Analysis (BVA)  
**Rastreabilidade:** RdN04  
**Pré-condições:** Medicamento agendado para 14:00; usuário logado como cuidador.  

### Passos para Execução:
1. Logar no sistema como cuidador.
2. Acessar a tela de medicamentos do assistido.
3. Nos horários indicados por cada ponto de borda, tentar marcar o medicamento como "Tomado".
4. Observar a resposta do sistema para cada valor adjacente.

**Resultado Esperado:** Confirmações com 29 e 30 min de antecedência devem ser aceitas; com 31 min ou mais devem ser bloqueadas.  
**Status da Execução:** [ ] Pendente / [ ] Passou / [ ] Falhou

---

## BVA-004 – Antecedência de Notificação de Eventos

### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Muito distante | Mais de 24h antes do evento | Sem notificação |
| P2 | Momento de alerta 1 dia | Exatamente 1440 min (24h) antes | Válida — notificação disparada |
| P3 | Entre os dois alertas | Entre 61 e 1439 min antes | Sem notificação |
| P4 | Momento de alerta 1 hora | Exatamente 60 min antes | Válida — notificação disparada |
| P5 | Muito próximo | Menos de 60 min antes | Sem nova notificação |

### Pontos de Borda

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (alerta 1h) | Exatamente 60 min antes do evento | Válida (P4) | ✅ Notificação enviada a todos os cuidadores |
| Máximo aceito (alerta 1d) | Exatamente 1440 min (24h) antes | Válida (P2) | ✅ Notificação enviada a todos os cuidadores |
| Abaixo do mínimo | 59 min antes | Sem notificação (P5) | ❌ Nenhuma notificação disparada |
| Acima do máximo | 1441 min (25h) antes | Sem notificação (P1) | ❌ Nenhuma notificação disparada |

**Nome do Teste:** Validação dos momentos exatos de disparo de notificação de evento  
**Técnica Aplicada:** Boundary Value Analysis (BVA)  
**Rastreabilidade:** RF03, RdN05  
**Pré-condições:** Evento cadastrado com data/hora definidos; cuidadores com acesso ativo.  

### Passos para Execução:
1. Logar no sistema como administrador.
2. Cadastrar um evento com data/hora futura.
3. Simular ou aguardar os momentos exatos de 60 min e 1440 min antes do evento.
4. Verificar se o sistema disparou notificação para os cuidadores nos momentos corretos.
5. Verificar ausência de notificação em 59 min e 1441 min.

**Resultado Esperado:** Notificações devem ser disparadas apenas nos instantes exatos de 60 min e 1440 min antes do evento; nos demais momentos nenhuma notificação deve ser gerada.  
**Status da Execução:** [ ] Pendente / [ ] Passou / [ ] Falhou

---

## BVA-005 – Registro de Autoria e Timestamp

### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Timestamp futuro | Posterior à data/hora atual | Inválida |
| P2 | Timestamp presente | Igual à data/hora atual (momento da ação) | Válida |
| P3 | Timestamp passado | Anterior à data/hora atual | Inválida (adulteração de histórico) |

### Pontos de Borda

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | Timestamp = data/hora atual do servidor | Válida | ✅ Ação salva com timestamp correto e ID do usuário |
| Máximo aceito (P2) | Timestamp = data/hora atual do servidor | Válida | ✅ Mesma validação — campo tem ponto único de borda |
| Valor inválido inferior | Timestamp anterior à data atual (ex: ontem) | Inválida (P3) | ❌ Sistema rejeita ou ignora timestamp manipulado |
| Valor inválido superior | Timestamp posterior à data atual (ex: amanhã) | Inválida (P1) | ❌ Sistema rejeita ou ignora timestamp futuro |

**Nome do Teste:** Validação do timestamp gerado automaticamente no registro de ações  
**Técnica Aplicada:** Boundary Value Analysis (BVA)  
**Rastreabilidade:** RdN03  
**Pré-condições:** Usuário logado; ambiente com possibilidade de manipular o timestamp da requisição para fins de teste.  

### Passos para Execução:
1. Logar no sistema.
2. Realizar uma ação qualquer (inserção de nota, medicamento ou marcação).
3. Verificar o timestamp registrado automaticamente pelo sistema.
4. Repetir o teste com timestamps manipulados (passado e futuro) e observar a resposta do sistema.

**Resultado Esperado:** O sistema deve registrar apenas o timestamp gerado automaticamente pelo servidor; timestamps manipulados (passado ou futuro) devem ser rejeitados ou ignorados.  
**Status da Execução:** [ ] Pendente / [ ] Passou / [ ] Falhou

---

## BVA-006 – Alerta de Parâmetros Críticos de Sinais Vitais

### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Abaixo da faixa normal | Menos de 60 bpm | Válida para salvar + dispara alerta crítico |
| P2 | Dentro da faixa normal | 60 a 100 bpm | Válida — sem alerta |
| P3 | Acima da faixa normal | Mais de 100 bpm | Válida para salvar + dispara alerta crítico |
| P4 | Valor impossível | 0 bpm ou negativo | Inválida — rejeitada pelo sistema |

### Pontos de Borda

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo da faixa normal | 60 bpm | P2 (normal) | ✅ Registro salvo; sem alerta disparado |
| Máximo da faixa normal | 100 bpm | P2 (normal) | ✅ Registro salvo; sem alerta disparado |
| Abaixo do mínimo (alerta) | 59 bpm | P1 (crítico baixo) | ✅ Registro salvo + ❗ Alerta crítico enviado a todos |
| Acima do máximo (alerta) | 101 bpm | P3 (crítico alto) | ✅ Registro salvo + ❗ Alerta crítico enviado a todos |

**Nome do Teste:** Validação dos limites de alerta de frequência cardíaca  
**Técnica Aplicada:** Boundary Value Analysis (BVA)  
**Rastreabilidade:** RdN08, RF02  
**Pré-condições:** Faixa de normalidade configurada como 60–100 bpm; cuidador na tela de sinais vitais.  

### Passos para Execução:
1. Logar no sistema como cuidador.
2. Acessar a tela de registro de sinais vitais do assistido.
3. Inserir o valor de frequência cardíaca indicado por cada ponto de borda.
4. Confirmar o registro e verificar se o alerta foi ou não disparado conforme esperado.

**Resultado Esperado:** Valores entre 60 e 100 bpm devem ser salvos sem alerta; valores fora dessa faixa devem ser salvos e gerar alerta crítico para todos os cuidadores.  
**Status da Execução:** [ ] Pendente / [ ] Passou / [ ] Falhou

---

## BVA-007 – Visibilidade de Elementos Críticos

### Partições de Equivalência

| # | Partição | Número de cliques | Classificação |
|---|---|---|---|
| P1 | Acesso direto | 1 clique a partir da tela inicial | Válida |
| P2 | Acesso no limite | 2 cliques a partir da tela inicial | Válida |
| P3 | Acesso além do limite | 3 ou mais cliques | Inválida |

### Pontos de Borda

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P1) | 1 clique para acessar botão de pânico/alarme | Válida | ✅ Elemento acessível |
| Máximo aceito (P2) | 2 cliques para acessar contato de emergência | Válida | ✅ Elemento acessível dentro do limite |
| Abaixo do mínimo | 0 cliques (elemento na própria tela inicial) | Válida (supera P1) | ✅ Aceitável — supera o requisito |
| Acima do máximo (P3) | 3 cliques para acessar alarme de remédio | Inválida | ❌ Viola RdN10; elemento deve ser reposicionado |

**Nome do Teste:** Validação da profundidade de navegação até elementos críticos  
**Técnica Aplicada:** Boundary Value Analysis (BVA)  
**Rastreabilidade:** RdN10  
**Pré-condições:** Usuário na tela inicial do aplicativo.  

### Passos para Execução:
1. Abrir o aplicativo e permanecer na tela inicial.
2. Tentar acessar cada elemento crítico (botão de pânico, contato de emergência, alarme de remédio) contando o número de cliques necessários.
3. Registrar a profundidade de navegação de cada elemento.

**Resultado Esperado:** Todos os elementos críticos devem ser acessíveis em no máximo 2 cliques a partir da tela inicial; elementos que exijam 3 ou mais cliques violam o requisito RdN10.  
**Status da Execução:** [ ] Pendente / [ ] Passou / [ ] Falhou

---

## BVA-008 – Resolução de Alerta

### Partições de Equivalência

| # | Partição | Qtd. confirmações | Classificação |
|---|---|---|---|
| P1 | Sem confirmação | 0 confirmações | Inválida — alerta permanece ativo |
| P2 | Com ao menos uma confirmação | 1 ou mais confirmações | Válida — alerta resolvido |

### Pontos de Borda

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | 1 confirmação manual de cuidador | Válida | ✅ Sistema marca alerta como "Resolvido" |
| Máximo aceito (P2) | 2 confirmações (todos os cuidadores confirmam) | Válida | ✅ Sistema mantém status "Resolvido" |
| Abaixo do mínimo (P1) | 0 confirmações | Inválida | ❌ Alerta permanece ativo; status não muda |
| Resolução automática indevida | Sistema resolve sem ação manual | Inválida | ❌ Sistema não deve resolver sem confirmação humana |

**Nome do Teste:** Validação do número mínimo de confirmações para resolution de alerta  
**Técnica Aplicada:** Boundary Value Analysis (BVA)  
**Rastreabilidade:** RdN05  
**Pré-condições:** Alerta de medicamento ou consulta ativo no sistema.  

### Passos para Execução:
1. Logar no sistema com um alerta ativo.
2. Verificar o status do alerta sem nenhuma confirmação (deve permanecer ativo).
3. Realizar 1 confirmação manual como cuidador e verificar se o status muda para "Resolvido".
4. Repetir o teste com 2 confirmações e verificar que o status se mantém "Resolvido".
5. Verificar que o sistema não resolve o alerta de forma automática sem ação humana.

**Resultado Esperado:** Apenas 1 confirmação manual já deve ser suficiente para resolver o alerta; sem confirmação, o alerta deve permanecer ativo indefinidamente.  
**Status da Execução:** [ ] Pendente / [ ] Passou / [ ] Falhou

---

## BVA-009 – Comprimento do Nome do Assistido

### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Muito curto | Menos de 2 caracteres | Inválida |
| P2 | Válido | 2 a 100 caracteres | Válida |
| P3 | Muito longo | Mais de 100 caracteres | Inválida |

### Pontos de Borda

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | Nome com 2 caracteres (ex: "Li") | Válida | ✅ Cadastro realizado com sucesso |
| Máximo aceito (P2) | Nome com 100 caracteres | Válida | ✅ Cadastro realizado com sucesso |
| Abaixo do mínimo (P1) | Nome com 1 caractere (ex: "A") | Inválida | ❌ Sistema exibe "Nome muito curto" |
| Acima do máximo (P3) | Nome com 101 caracteres | Inválida | ❌ Sistema exibe "Nome excede o limite permitido" |

**Nome do Teste:** Validação dos limites de comprimento do nome do assistido  
**Técnica Aplicada:** Boundary Value Analysis (BVA)  
**Rastreabilidade:** RF01  
**Pré-condições:** Usuário logado na tela de cadastro de assistido.  

### Passos para Execução:
1. Logar no sistema e acessar a tela de cadastro de assistido.
2. Preencher o campo "Nome" com cada valor indicado pelos pontos de borda.
3. Submeter o formulário e observar a resposta do sistema para cada entrada.

**Resultado Esperado:** Nomes com 2 a 100 caracteres devem ser aceitos; nomes com 1 caractere devem exibir mensagem de "Nome muito curto"; nomes com 101 ou mais caracteres devem exibir mensagem de limite excedido.  
**Status da Execução:** [ ] Pendente / [ ] Passou / [ ] Falhou

---

## BVA-010 – Comprimento de Notas do Diário de Cuidados

### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Vazia | 0 caracteres | Inválida |
| P2 | Válida | 1 a 500 caracteres | Válida |
| P3 | Muito longa | Mais de 500 caracteres | Inválida |

### Pontos de Borda

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | Nota com 1 caractere (ex: "X") | Válida | ✅ Nota salva com sucesso |
| Máximo aceito (P2) | Nota com 500 caracteres | Válida | ✅ Nota salva com sucesso |
| Abaixo do mínimo (P1) | Campo vazio — 0 caracteres | Inválida | ❌ Sistema exibe "O campo não pode estar vazio" |
| Acima do máximo (P3) | Nota com 501 caracteres | Inválida | ❌ Sistema impede digitação ou exibe erro de limite |

**Nome do Teste:** Validação dos limites de comprimento das notas do diário de cuidados  
**Técnica Aplicada:** Boundary Value Analysis (BVA)  
**Rastreabilidade:** RF02  
**Pré-condições:** Usuário logado; assistido selecionado; tela de nova nota aberta.  

### Passos para Execução:
1. Logar no sistema e selecionar um assistido.
2. Acessar a tela de novo registro no diário de cuidados.
3. Inserir no campo de nota cada valor indicado pelos pontos de borda.
4. Submeter e observar a resposta do sistema para cada entrada.

**Resultado Esperado:** Notas com 1 a 500 caracteres devem ser salvas com sucesso; campo vazio deve ser bloqueado com mensagem de obrigatoriedade; notas com 501 ou mais caracteres devem ser impedidas ou exibir mensagem de limite.  
**Status da Execução:** [ ] Pendente / [ ] Passou / [ ] Falhou

---

## BVA-011 – Horário de Medicamento (Formato 24h)

### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Abaixo do mínimo | Horário negativo ou inválido (ex: -01:00) | Inválida |
| P2 | Válido | 00:00 a 23:59 | Válida |
| P3 | Acima do máximo | 24:00 ou superior | Inválida |

### Pontos de Borda

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | Horário "00:00" | Válida | ✅ Horário salvo com sucesso |
| Máximo aceito (P2) | Horário "23:59" | Válida | ✅ Horário salvo com sucesso |
| Abaixo do mínimo (P1) | Horário "-01:00" ou "23:60" | Inválida | ❌ Sistema rejeita com "Horário inválido" |
| Acima do máximo (P3) | Horário "24:00" | Inválida | ❌ Sistema rejeita com "Horário inválido" |

**Nome do Teste:** Validação dos limites de horário de medicamento no formato 24h  
**Técnica Aplicada:** Boundary Value Analysis (BVA)  
**Rastreabilidade:** RF02, RF03  
**Pré-condições:** Cuidador logado na tela de cadastro de medicamento.  

### Passos para Execução:
1. Logar no sistema como cuidador.
2. Acessar a tela de cadastro de medicamento.
3. Inserir no campo de horário cada valor indicado pelos pontos de borda.
4. Submeter e verificar a resposta do sistema para cada entrada.

**Resultado Esperado:** Horários entre 00:00 e 23:59 devem ser aceitos; valores fora desse intervalo (incluindo 24:00, -01:00 e 23:60) devem ser rejeitados com mensagem "Horário inválido".  
**Status da Execução:** [ ] Pendente / [ ] Passou / [ ] Falhou

---

## BVA-012 – Dosagem de Medicamento (Valor Numérico)

### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Zero ou negativo | 0 ou menor | Inválida |
| P2 | Válido | 0,01 a 9999 | Válida |
| P3 | Excessivo | Maior que 9999 | Inválida |

### Pontos de Borda

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | Dosagem = 0,01 | Válida | ✅ Medicamento registrado com sucesso |
| Máximo aceito (P2) | Dosagem = 9999 | Válida | ✅ Medicamento registrado com sucesso |
| Abaixo do mínimo (P1) | Dosagem = 0 | Inválida | ❌ Sistema exibe "Dosagem deve ser maior que zero" |
| Acima do máximo (P3) | Dosagem = 10000 | Inválida | ❌ Sistema exibe erro de valor fora do intervalo |

**Nome do Teste:** Validação dos limites numéricos da dosagem de medicamento  
**Técnica Aplicada:** Boundary Value Analysis (BVA)  
**Rastreabilidade:** RF02, RdN06  
**Pré-condições:** Cuidador logado; assistido selecionado; unidade de medida preenchida.  

### Passos para Execução:
1. Logar no sistema como cuidador e selecionar o assistido.
2. Acessar a tela de registro de medicamento.
3. Preencher a unidade de medida e inserir no campo de dosagem cada valor indicado pelos pontos de borda.
4. Submeter e verificar a resposta do sistema.

**Resultado Esperado:** Dosagens entre 0,01 e 9999 devem ser registradas com sucesso; dosagem igual a zero deve exibir "Dosagem deve ser maior que zero"; valores acima de 9999 devem exibir mensagem de intervalo inválido.  
**Status da Execução:** [ ] Pendente / [ ] Passou / [ ] Falhou

---

## BVA-013 – Data de Nascimento do Assistido

### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Anterior ao limite histórico | Anterior a 01/01/1900 | Inválida |
| P2 | Válida | 01/01/1900 a 05/06/2026 (D-1) | Válida |
| P3 | Data atual ou futura | A partir de 06/06/2026 | Inválida |

### Pontos de Borda

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | 01/01/1900 | Válida | ✅ Cadastro realizado com sucesso |
| Máximo aceito (P2) | 05/06/2026 (ontem) | Válida | ✅ Cadastro realizado com sucesso |
| Abaixo do mínimo (P1) | 31/12/1899 | Inválida | ❌ Sistema exibe "Data de nascimento inválida" |
| Acima do máximo (P3) | 06/06/2026 (hoje) | Inválida | ❌ Sistema exibe "Data não pode ser hoje ou futura" |

**Nome do Teste:** Validação dos limites da data de nascimento do assistido  
**Técnica Aplicada:** Boundary Value Analysis (BVA)  
**Rastreabilidade:** RF01  
**Pré-condições:** Usuário logado na tela de cadastro de assistido.  

### Passos para Execução:
1. Logar no sistema e acessar a tela de cadastro de assistido.
2. Inserir no campo de data de nascimento cada valor indicado pelos pontos de borda.
3. Submeter o formulário e observar a resposta do sistema para cada entrada.

**Resultado Esperado:** Datas entre 01/01/1900 e o dia anterior à data atual devem ser aceitas; datas anteriores a 01/01/1900 devem exibir "Data de nascimento inválida"; a data de hoje ou datas futuras devem exibir "Data não pode ser hoje ou futura".  
**Status da Execução:** [ ] Pendente / [ ] Passou / [ ] Falhou

---

## BVA-014 – Peso do Assistido

### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Inválido baixo | 0 kg ou menor | Inválida |
| P2 | Válido | 0,5 a 300 kg | Válida |
| P3 | Inválido alto | Maior que 300 kg | Inválida |

### Pontos de Borda

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | Peso = 0,5 kg | Válida | ✅ Registro salvo com sucesso |
| Máximo aceito (P2) | Peso = 300 kg | Válida | ✅ Registro salvo com sucesso |
| Abaixo do mínimo (P1) | Peso = 0 kg | Inválida | ❌ Sistema exibe "Peso deve ser maior que zero" |
| Acima do máximo (P3) | Peso = 300,1 kg | Inválida | ❌ Sistema exibe "Peso fora do intervalo permitido" |

**Nome do Teste:** Validação dos limites do campo de peso do assistido  
**Técnica Aplicada:** Boundary Value Analysis (BVA)  
**Rastreabilidade:** RF01, RF02  
**Pré-condições:** Usuário logado; tela de informações físicas do assistido aberta.  

### Passos para Execução:
1. Logar no sistema e acessar a tela de informações físicas do assistido.
2. Inserir no campo de peso cada valor indicado pelos pontos de borda.
3. Submeter e verificar a resposta do sistema para cada entrada.

**Resultado Esperado:** Pesos entre 0,5 kg e 300 kg devem ser registrados com sucesso; peso igual a 0 deve exibir "Peso deve ser maior que zero"; pesos acima de 300 kg devem exibir "Peso fora do intervalo permitido".  
**Status da Execução:** [ ] Pendente / [ ] Passou / [ ] Falhou

---

## BVA-015 – Comprimento do Telefone do Cuidador

### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Muito curto | Menos de 10 dígitos | Inválida |
| P2 | Válido | 10 a 11 dígitos | Válida |
| P3 | Muito longo | Mais de 11 dígitos | Inválida |

### Pontos de Borda

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | Telefone com 10 dígitos (ex: "1133334444") | Válida | ✅ Telefone salvo com sucesso |
| Máximo aceito (P2) | Telefone com 11 dígitos (ex: "11933334444") | Válida | ✅ Telefone salvo com sucesso |
| Abaixo do mínimo (P1) | Telefone com 9 dígitos (ex: "113333444") | Inválida | ❌ Sistema exibe "Número de telefone inválido" |
| Acima do máximo (P3) | Telefone com 12 dígitos (ex: "119333344445") | Inválida | ❌ Sistema exibe "Número de telefone inválido" |

**Nome do Teste:** Validação dos limites de dígitos do telefone do cuidador  
**Técnica Aplicada:** Boundary Value Analysis (BVA)  
**Rastreabilidade:** RF04  
**Pré-condições:** Usuário administrador logado; tela de gerenciamento de cuidadores aberta.  

### Passos para Execução:
1. Logar no sistema como administrador.
2. Acessar a tela de gerenciamento de cuidadores.
3. Inserir no campo de telefone cada valor indicado pelos pontos de borda.
4. Submeter e verificar a resposta do sistema para cada entrada.

**Resultado Esperado:** Telefones com 10 ou 11 dígitos devem ser aceitos; telefones com 9 ou menos dígitos e com 12 ou mais dígitos devem exibir "Número de telefone inválido".  
**Status da Execução:** [ ] Pendente / [ ] Passou / [ ] Falhou

---

## BVA-016 – Comprimento da Senha do Usuário

### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Muito curta | Menos de 8 caracteres | Inválida |
| P2 | Válida | 8 a 128 caracteres | Válida |
| P3 | Muito longa | Mais de 128 caracteres | Inválida |

### Pontos de Borda

| Ponto de Borda | Valor de Entrada | Partição | Resultado Esperado |
|---|---|---|---|
| Mínimo aceito (P2) | Senha com 8 caracteres (ex: "Abc1234!") | Válida | ✅ Senha aceita e salva com sucesso |
| Máximo aceito (P2) | Senha com 128 caracteres | Válida | ✅ Senha aceita e salva com sucesso |
| Abaixo do mínimo (P1) | Senha com 7 caracteres (ex: "Abc123!") | Inválida | ❌ Sistema exibe "Senha deve ter no mínimo 8 caracteres" |
| Acima do máximo (P3) | Senha com 129 caracteres | Inválida | ❌ Sistema exibe erro de limite de caracteres excedido |

**Nome do Teste:** Validação dos limites de comprimento da senha no cadastro e redefinição  
**Técnica Aplicada:** Boundary Value Analysis (BVA)  
**Rastreabilidade:** RF08, RF09  
**Pré-condições:** Usuário na tela de definição ou redefinição de senha.  

### Passos para Execução:
1. Acessar a tela de definição ou redefinição de senha.
2. Inserir no campo de senha cada valor indicado pelos pontos de borda.
3. Submeter e verificar a resposta do sistema para cada entrada.

**Resultado Esperado:** Senhas com 8 a 128 caracteres devem ser aceitas; senhas com 7 ou menos caracteres devem exibir "Senha deve ter no mínimo 8 caracteres"; senhas com 129 ou mais caracteres devem exibir erro de limite excedido.  
**Status da Execução:** [ ] Pendente / [ ] Passou / [ ] Falhou