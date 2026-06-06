# Casos de Teste - Partição de Equivalência

### TC-001 – Validação de formato de E-mail no Login

| # | Partição | Intervalo | Classificação | Exemplos de Teste |
|---|---|---|---|---|
| P1 | E-mail válido | Contém usuário, @ e domínio | Válida | usuario@email.com |
| P2 | E-mail sem @ | Endereço sem @ | Inválida | usuarioemail.com |
| P3 | E-mail sem domínio | Domínio ausente | Inválida | usuario@ |
| P4 | Campo vazio | Nenhum valor informado | Inválida | "" |  

Nome do Teste: Validação de formato de E-mail no Login  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF09 (Autenticação), F1, F2  

Pré-condições: Usuário na tela de login.  

Passos para Execução:   
1. Inserir e-mail da classe testada.  
2. Inserir senha.   
3. Clicar em "Entrar".  

Resultado Esperado: Apenas e-mails da classe válida devem permitir a tentativa de login.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-002  

| # | Partição | Intervalo | Classificação | Exemplos de Teste |
|---|---|---|---|---|
| P1 | Dosagem preenchida | Valor e unidade informados | Válida | 500 mg |
| P2 | Sem dosagem | Campo vazio | Inválida | "" |
| P3 | Sem unidade | Apenas valor numérico | Inválida | 500 |  

Nome do Teste: Validação de Dosagem de Medicamento   
Técnica Aplicada: Partição de Equivalência   
Rastreabilidade: RF02 (Registro de informações), RdN06   

Pré-condições: Usuário logado e na tela de adicionar medicamento.  

Passos para Execução:   
1. Preencher nome do remédio. 
2. Inserir o valor testado.   
3. Salvar.  

Resultado Esperado: O sistema bloqueia classes inválidas e exige dosagem positiva.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-003  

| # | Partição | Intervalo | Classificação | Exemplos de Teste |
|---|---|---|---|---|
| P1 | Data passada | Menor que a data atual | Válida | 10/05/1950 |
| P2 | Data atual | Igual à data atual | Válida | Hoje |
| P3 | Data futura | Maior que a data atual | Inválida | 01/01/2050 |    

Nome do Teste: Cadastro de Data de Nascimento do Assistido  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF01 (Cadastro de pessoa assistida)  

Pré-condições: Usuário na tela de cadastro de dependente.  

Passos para Execução:   
1. Preencher dados.   
2. Inserir a data de nascimento testada.  
3. Confirmar.  

Resultado Esperado: O sistema deve recusar qualquer data da classe inválida (futuro).  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-004  

| # | Partição | Intervalo | Classificação | Exemplos de Teste |
|---|---|---|---|---|
| P1 | Formato permitido | JPG, PNG ou PDF | Válida | exame.png |
| P2 | Formato executável | EXE, BAT, MSI | Inválida | virus.exe |
| P3 | Arquivo corrompido | Arquivo ilegível | Inválida | imagem_corrompida.jpg |    

Nome do Teste: Formato de Imagem de Exames (Upload)  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF02 (Registro de informações), F11  

Pré-condições: Usuário adicionando imagem de um exame.  

Passos para Execução:   
1. Clicar em "Adicionar Imagem".   
2. Selecionar arquivo testado.   
3. Enviar.  

Resultado Esperado: Classes inválidas disparam erro de "formato não suportado".  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-005  

| Intervalo | Classificação | Exemplos de Teste |
|---|---|---|---|---|
| P1 | Senha forte | Atende aos requisitos | Válida | Senha@123 |
| P2 | Senha fraca | Menos de 8 caracteres | Inválida | 12345 |
| P3 | Campo vazio | Sem senha | Inválida | "" |    

Nome do Teste: Validação de Senha Forte no Cadastro  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF08 (Recuperação de senha), F3  

Pré-condições: Usuário definindo nova senha.  

Passos para Execução:   
1. Digitar a senha testada.   
2. Confirmar.   
3. Salvar.  

Resultado Esperado: Classes inválidas são rejeitadas por motivos de segurança.   

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  
 
### TC-006  

| # | Partição | Intervalo | Classificação | Exemplos de Teste |
|---|---|---|---|---|
| P1 | Horário válido | Entre 00:00 e 23:59 | Válida | 14:30 |
| P2 | Horário inválido | Acima de 23:59 | Inválida | 25:99 |
| P3 | Campo vazio | Sem horário informado | Inválida | "" |   

Nome do Teste: Agendamento de Horário de Medicamento  
Técnica Aplicada: Partição de Equivalência   
Rastreabilidade: RF03 (Notificação de eventos)  

Pré-condições: Cuidador cadastrando horário de remédio.  

Passos para Execução:   
1. Selecionar medicamento.   
2. Digitar o horário testado.   
3. Salvar.  

Resultado Esperado: O sistema só agenda horários correspondentes a relógios válidos.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-007  

| # | Partição | Intervalo | Classificação | Exemplos de Teste |
|---|---|---|---|---|
| P1 | Nota válida | Dentro do limite permitido | Válida | "Paciente está bem." |
| P2 | Nota vazia | Sem conteúdo | Inválida | "" |
| P3 | Nota excessiva | Acima do limite permitido | Inválida | Texto com milhares de caracteres |    

Nome do Teste: Limite de Tamanho de Notas do Diário  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF02 (Registro de informações)  

Pré-condições: Usuário escrevendo uma nota no diário de cuidados.  

Passos para Execução:   
1. Abrir nova nota.   
2. Inserir texto testado.   
3. Adicionar Nota.  

Resultado Esperado: O sistema impede a criação de notas vazias (inválidas).  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-008  

| # | Partição | Intervalo | Classificação | Exemplos de Teste |
|---|---|---|---|---|
| P1 | Nome válido | Entre 2 e 100 caracteres | Válida | Maria Silva |
| P2 | Nome curto | Menos de 2 caracteres | Inválida | A |
| P3 | Nome longo | Mais de 100 caracteres | Inválida | Nome com mais de 100 caracteres |   

Nome do Teste: Validação de Tamanho do Nome do Assistido  
Técnica Aplicada: Partição de Equivalência   
Rastreabilidade: RF01 (Cadastro de pessoa assistida)  

Pré-condições: Usuário cadastrando um novo dependente.  

Passos para Execução:   
1. Inserir o nome testado.   
2. Preencher os demais dados.   
3. Salvar.  

Resultado Esperado: O sistema deve exigir nomes reais, rejeitando a classe inválida.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-009  

| # | Partição | Intervalo | Classificação | Exemplos de Teste |
|---|---|---|---|---|
| P1 | Perfil selecionado | Administrador ou Cuidador | Válida | Administrador |
| P2 | Sem perfil | Nenhuma opção selecionada | Inválida | "" |    

Nome do Teste: Atribuição de Perfil de Usuário   
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF04 (Gerenciamento de cuidadores), RdN02  

Pré-condições: Administrador convidando novo cuidador.  

Passos para Execução:   
1. Inserir e-mail do convidado.   
2. Selecionar perfil testado.   
3. Enviar convite.  

Resultado Esperado: O sistema barra o convite se o perfil pertencer à classe inválida (vazia).  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-010  

| # | Partição | Intervalo | Classificação | Exemplos de Teste |
|---|---|---|---|---|
| P1 | Unidade informada | mg, ml, gotas ou comprimido | Válida | 10 ml |
| P2 | Unidade ausente | Campo vazio | Inválida | 10 |   

Nome do Teste: Obrigatoriedade de Unidade de Medida   
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF02, RdN06  

Pré-condições: Adicionando medicação ao assistido.   

Passos para Execução:   
1. Informar o remédio.   
2. Informar a unidade testada.   
3. Salvar.  

Resultado Esperado: Conforme a RdN06, o sistema não aceita medicamentos sem unidade (classe inválida).  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-011  

| # | Partição | Intervalo | Classificação | Exemplos de Teste |
|---|---|---|---|---|
| P1 | Muito antecipado | Mais de 30 min antes do horário | Inválida | Agendado 10:00 → Confirmado 09:20 |
| P2 | Dentro da janela permitida | Até 30 min antes | Válida | Agendado 10:00 → Confirmado 09:35 |
| P3 | No horário ou após | Igual ou posterior ao horário | Válida | Agendado 10:00 → Confirmado 10:00 |   

Nome do Teste: Restrição de Tempo para Antecipar Medicamento  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RdN04 (Janela de Segurança)  

Pré-condições: Medicamento agendado pendente de confirmação.  

Passos para Execução:   
1. Localizar remédio futuro.   
2. Tentar marcar como "Tomado".  

Resultado Esperado: Classes inválidas disparam bloqueio visando evitar overdoses acidentais.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-012  

| # | Partição | Intervalo | Classificação | Exemplos de Teste |
|---|---|---|---|---|
| P1 | Registro recente | Até 1 hora após criação | Válida | Nota criada há 30 min |
| P2 | Registro protegido | Mais de 1 hora após criação | Inválida | Nota criada há 2 horas |  

Nome do Teste: Bloqueio de Imutabilidade do Histórico  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF07, RdN07 (Imutabilidade)  

Pré-condições: Usuário tentando excluir uma nota de evolução existente.    

Passos para Execução:   
1. Acessar uma nota de acordo com a classe testada.   
2. Clicar em excluir.  

Resultado Esperado: O sistema oculta ou desabilita o botão de exclusão para a classe inválida.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-013  

| # | Partição | Intervalo | Classificação | Exemplos de Teste |
|---|---|---|---|---|
| P1 | Telefone válido | Formato nacional válido | Válida | (61) 99999-9999 |
| P2 | Telefone incompleto | Menos dígitos que o esperado | Inválida | 99999 |
| P3 | Telefone vazio | Sem valor informado | Inválida | "" |    

Nome do Teste: Formato de Telefone para Cuidador  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF04 (Gerenciamento de cuidadores)  

Pré-condições: Atualizando cadastro de contato do cuidador.  

Passos para Execução:   
1. Digitar o telefone testado.   
2. Salvar configurações.  

Resultado Esperado: O sistema higieniza ou rejeita as classes inválidas, exigindo apenas números.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-014  

| # | Partição | Intervalo | Classificação | Exemplos de Teste |
|---|---|---|---|---|
| P1 | E-mail cadastrado | Existe no banco | Válida | joao@email.com |
| P2 | E-mail inexistente | Não encontrado no sistema | Inválida | inexistente@email.com |   

Nome do Teste: Tratamento de E-mail de Recuperação Inexistente  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF08 (Recuperação de senha)  

Pré-condições: Usuário na tela "Esqueci minha senha".  

Passos para Execução:   
1. Inserir e-mail testado.   
2. Solicitar link.  

Resultado Esperado: O sistema exibe mensagem genérica ou erro avisando que a classe inválida não possui cadastro.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  


### TC-015  

| # | Partição | Intervalo | Classificação | Exemplos de Teste |
|---|---|---|---|---|
| P1 | Peso positivo | Maior que 0 kg | Válida | 70 kg |
| P2 | Peso igual a zero | Igual a 0 kg | Inválida | 0 kg |
| P3 | Peso negativo | Menor que 0 kg | Inválida | -10 kg |  

Nome do Teste: Validação do Campo de Peso do Assistido  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF01 (Cadastro de pessoa assistida)  

Pré-condições: Usuário logado e na tela de registro de informações físicas do assistido.  

Passos para Execução:   
1. Acessar o formulário do assistido.  
2. Preencher o campo de peso com o valor testado.  
3. Clicar em "Salvar".  

Resultado Esperado: O sistema deve salvar com sucesso os pesos válidos e rejeitar valores da classe inválida, exibindo erro de preenchimento.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-016  

| # | Partição | Intervalo | Classificação | Exemplos de Teste |
|---|---|---|---|---|
| P1 | Frequência válida | Dentro da faixa normal | Válida | 80 bpm |
| P2 | Frequência negativa | Menor que 0 | Inválida | -20 bpm |
| P3 | Frequência extremamente alta | Acima da faixa aceitável | Inválida | 300 bpm |  

Nome do Teste: Registro de Frequência Cardíaca (Sinais Vitais)    
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF02 (Registro de informações), RdN08  

Pré-condições: Cuidador acessando a tela de registro de sinais vitais do paciente.  

Passos para Execução:   
1. Selecionar a opção "Frequência Cardíaca".  
2. Inserir o dado testado no campo de valor.  
3. Confirmar o registro.  

Resultado Esperado: O sistema aceita a classe válida. Para a classe inválida, o sistema bloqueia a ação e informa que apenas números positivos são permitidos.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou