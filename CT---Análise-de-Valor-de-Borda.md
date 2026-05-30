### BVA-001  
Nome do Teste: Nome do Assistido — Comprimento Mínimo Válido (2 caracteres)  
Técnica Aplicada: Análise de Valor de Borda  
Rastreabilidade: RF01, TC-008  

Pré-condições: Usuário na tela de cadastro de assistido.  
Dados de Entrada: Nome com exatamente 2 letras (ex: "Li").  
Passos para Execução:  
1. Inserir "Li" no campo Nome.  
2. Preencher demais campos obrigatórios.  
3. Salvar.  

Resultado Esperado: O sistema deve aceitar o cadastro, pois 2 é o limite mínimo válido.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### BVA-002  
Nome do Teste: Nome do Assistido — Abaixo do Mínimo (1 caractere)  
Técnica Aplicada: Análise de Valor de Borda  
Rastreabilidade: RF01, TC-008  

Pré-condições: Usuário na tela de cadastro de assistido.  
Dados de Entrada: Nome com exatamente 1 letra (ex: "A").  
Passos para Execução:  
1. Inserir "A" no campo Nome.  
2. Tentar salvar.  

Resultado Esperado: O sistema deve rejeitar o cadastro por estar abaixo do mínimo permitido.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### BVA-003  
Nome do Teste: Nome do Assistido — Comprimento Máximo Válido (100 caracteres)  
Técnica Aplicada: Análise de Valor de Borda  
Rastreabilidade: RF01, TC-008  

Pré-condições: Usuário na tela de cadastro de assistido.  
Dados de Entrada: Nome com exatamente 100 letras.  
Passos para Execução:  
1. Inserir nome de 100 caracteres no campo Nome.  
2. Salvar.  

Resultado Esperado: O sistema deve aceitar o cadastro, pois 100 é o limite máximo válido.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### BVA-004  
Nome do Teste: Nome do Assistido — Acima do Máximo (101 caracteres)  
Técnica Aplicada: Análise de Valor de Borda  
Rastreabilidade: RF01, TC-008  

Pré-condições: Usuário na tela de cadastro de assistido.  
Dados de Entrada: Nome com 101 letras.  
Passos para Execução:   
1. Inserir nome de 101 caracteres no campo Nome.  
2. Tentar salvar.  

Resultado Esperado: O sistema deve rejeitar o cadastro por exceder o limite máximo.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### BVA-005  
Nome do Teste: Nota do Diário — Comprimento Mínimo Válido (1 caractere)  
Técnica Aplicada: Análise de Valor de Borda  
Rastreabilidade: RF02, TC-007  

Pré-condições: Usuário na tela de criação de nota.  
Dados de Entrada: Nota com exatamente 1 caractere (ex: "X").  
Passos para Execução:  
1. Inserir "X" no campo de nota.  
2. Clicar em "Adicionar Nota".  

Resultado Esperado: O sistema deve aceitar a nota com 1 caractere (limite mínimo válido).  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### BVA-006  
Nome do Teste: Nota do Diário — Abaixo do Mínimo (0 caracteres / vazio)  
Técnica Aplicada: Análise de Valor de Borda  
Rastreabilidade: RF02, TC-007  

Pré-condições: Usuário na tela de criação de nota.    
Dados de Entrada: Campo de nota completamente vazio.  
Passos para Execução:  
1. Deixar o campo em branco.  
2. Clicar em "Adicionar Nota".  

Resultado Esperado: O sistema deve bloquear a criação e exibir mensagem de campo obrigatório.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### BVA-007  
Nome do Teste: Nota do Diário — Comprimento Máximo Válido (500 caracteres)  
Técnica Aplicada: Análise de Valor de Borda  
Rastreabilidade: RF02, TC-007  

Pré-condições: Usuário na tela de criação de nota.  
Dados de Entrada: Nota com exatamente 500 caracteres.  
Passos para Execução:  
1. Inserir texto de 500 caracteres.  
2. Clicar em "Adicionar Nota".  

Resultado Esperado: O sistema deve aceitar a nota de 500 caracteres (limite máximo válido).  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### BVA-008  
Nome do Teste: Nota do Diário — Acima do Máximo (501 caracteres)  
Técnica Aplicada: Análise de Valor de Borda  
Rastreabilidade: RF02, TC-007  

Pré-condições: Usuário na tela de criação de nota.  
Dados de Entrada: Nota com 501 caracteres.  
Passos para Execução:  
1. Inserir texto de 501 caracteres.  
2. Clicar em "Adicionar Nota".  

Resultado Esperado: O sistema deve bloquear ou truncar a nota, impedindo o envio acima de 500 caracteres.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### BVA-009  
Nome do Teste: Horário de Medicamento — Limite Inferior Válido (00:00)  
Técnica Aplicada: Análise de Valor de Borda  
Rastreabilidade: RF02, RF03, TC-006  

Pré-condições: Cuidador cadastrando horário de medicamento.  
Dados de Entrada: Horário "00:00".  
Passos para Execução:  
1. Inserir "00:00" no campo de horário do medicamento.  
2. Salvar.  

Resultado Esperado: O sistema deve aceitar 00:00 como horário válido (limite inferior do dia).  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### BVA-010
Nome do Teste: Horário de Medicamento — Abaixo do Limite Inferior (horário negativo)  
Técnica Aplicada: Análise de Valor de Borda  
Rastreabilidade: RF02, RF03, TC-006  

Pré-condições: Cuidador cadastrando horário de medicamento.  
Dados de Entrada: Horário "-01:00" ou "23:60".  
Passos para Execução:  
1. Tentar inserir horário inválido.  
2. Tentar salvar.  

Resultado Esperado: O sistema deve rejeitar o horário por ser inválido.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### BVA-011  
Nome do Teste: Horário de Medicamento — Limite Superior Válido (23:59)  
Técnica Aplicada: Análise de Valor de Borda  
Rastreabilidade: RF02, RF03, TC-006  

Pré-condições: Cuidador cadastrando horário de medicamento.  
Dados de Entrada: Horário "23:59".  
Passos para Execução:  
1. Inserir "23:59" no campo de horário.  
2. Salvar.  

Resultado Esperado: O sistema deve aceitar 23:59 como horário válido (limite superior do dia).  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### BVA-012
Nome do Teste: Horário de Medicamento — Acima do Limite Superior (24:00)  
Técnica Aplicada: Análise de Valor de Borda  
Rastreabilidade: RF02, RF03, TC-006  

Pré-condições: Cuidador cadastrando horário de medicamento.  
Dados de Entrada: Horário "24:00".  
Passos para Execução:  
1. Inserir "24:00" no campo de horário.  
2. Tentar salvar.  

Resultado Esperado: O sistema deve rejeitar "24:00" por ser fora do intervalo válido de um relógio.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### BVA-013  
Nome do Teste: Janela de Segurança de Medicamento — Exatamente 30 minutos antes  
Técnica Aplicada: Análise de Valor de Borda  
Rastreabilidade: RdN04, TC-011  

Pré-condições: Medicamento agendado para um horário futuro.  
Dados de Entrada: Confirmação feita exatamente 30 minutos antes do horário agendado.  
Passos para Execução:  
1. Com 30 minutos exatos de antecedência, tentar marcar como "Tomado".  

Resultado Esperado: O sistema deve aceitar a marcação, pois 30 minutos é o limite permitido pela RdN04.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### BVA-014
Nome do Teste: Janela de Segurança de Medicamento — 31 minutos antes (bloqueado)  
Técnica Aplicada: Análise de Valor de Borda  
Rastreabilidade: RdN04, TC-011]  

Pré-condições: Medicamento agendado para um horário futuro.  
Dados de Entrada: Confirmação feita com 31 minutos de antecedência.  
Passos para Execução:  
1. Com 31 minutos de antecedência, tentar marcar como "Tomado".  

Resultado Esperado: O sistema deve bloquear a marcação, pois ultrapassa o limite de 30 minutos da RdN04.   

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou     

### BVA-015  
Nome do Teste: Janela de Segurança de Medicamento — 29 minutos antes (aceito)  
Técnica Aplicada: Análise de Valor de Borda  
Rastreabilidade: RdN04, TC-011  

Pré-condições: Medicamento agendado para um horário futuro.  
Dados de Entrada: Confirmação feita com 29 minutos de antecedência.  
Passos para Execução:  
1. Com 29 minutos de antecedência, tentar marcar como "Tomado".  

Resultado Esperado: O sistema deve aceitar, pois 29 minutos está dentro da janela permitida.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### BVA-016
Nome do Teste: Imutabilidade do Histórico — Exatamente 60 minutos após criação (bloqueado)  
Técnica Aplicada: Análise de Valor de Borda  
Rastreabilidade: RdN07, TC-012  

Pré-condições: Nota de evolução criada há exatamente 60 minutos.  
Dados de Entrada: Tentativa de exclusão de nota com 60 minutos de existência.  
Passos para Execução:  
1. Localizar nota criada há exatamente 60 minutos.  
2. Clicar em "Excluir".  

Resultado Esperado: O sistema deve bloquear a exclusão, pois 60 minutos é o limite da RdN07 (não pode ser excluída após 1 hora).   

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  