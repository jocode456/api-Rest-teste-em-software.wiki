# Casos de Teste - Partição de Equivalência
### TC-001  
Nome do Teste: Validação de formato de E-mail no Login  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF09 (Autenticação), F1, F2  

Pré-condições: Usuário na tela de login.  

Dados de Entrada: * Classe Válida: E-mails bem formatados (ex: usuario@email.com)  

Classe Inválida: E-mails sem domínio ou sem "@" (ex: usuario.com)  

Passos para Execução:   
1. Inserir e-mail da classe testada.  
2. Inserir senha.   
3. Clicar em "Entrar".  

Resultado Esperado: Apenas e-mails da classe válida devem permitir a tentativa de login.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-002  
Nome do Teste: Validação de Dosagem de Medicamento   
Técnica Aplicada: Partição de Equivalência   
Rastreabilidade: RF02 (Registro de informações), RdN06   

Pré-condições: Usuário logado e na tela de adicionar medicamento.  

Dados de Entrada: * Classe Válida: Valores maiores que zero (ex: 500)  

Classe Inválida: Valores iguais ou menores que zero (ex: 0 ou -10)  

Passos para Execução:   
1. Preencher nome do remédio. 
2. Inserir o valor testado.   
3. Salvar.  

Resultado Esperado: O sistema bloqueia classes inválidas e exige dosagem positiva.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-003  
Nome do Teste: Cadastro de Data de Nascimento do Assistido  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF01 (Cadastro de pessoa assistida)  

Pré-condições: Usuário na tela de cadastro de dependente.  

Dados de Entrada: * Classe Válida: Datas no passado (ex: 15/05/1980)  

Classe Inválida: Datas no futuro (ex: 15/05/2050)  

Passos para Execução:   
1. Preencher dados.   
2. Inserir a data de nascimento testada.  
3. Confirmar.  

Resultado Esperado: O sistema deve recusar qualquer data da classe inválida (futuro).  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-004  
Nome do Teste: Formato de Imagem de Exames (Upload)  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF02 (Registro de informações), F11  

Pré-condições: Usuário adicionando imagem de um exame.  

Dados de Entrada: * Classe Válida: Arquivos de imagem (.jpg, .png)  

Classe Inválida: Executáveis ou scripts (.exe, .bat)  

Passos para Execução:   
1. Clicar em "Adicionar Imagem".   
2. Selecionar arquivo testado.   
3. Enviar.  

Resultado Esperado: Classes inválidas disparam erro de "formato não suportado".  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-005  
Nome do Teste: Validação de Senha Forte no Cadastro  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF08 (Recuperação de senha), F3  

Pré-condições: Usuário definindo nova senha.  

Dados de Entrada: * Classe Válida: Senhas com caracteres alfanuméricos (ex: Senha123!)  

Classe Inválida: Senhas apenas com espaços em branco.  

Passos para Execução:   
1. Digitar a senha testada.   
2. Confirmar.   
3. Salvar.  

Resultado Esperado: Classes inválidas são rejeitadas por motivos de segurança.   

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  
 
### TC-006  
Nome do Teste: Agendamento de Horário de Medicamento  
Técnica Aplicada: Partição de Equivalência   
Rastreabilidade: RF03 (Notificação de eventos)  

Pré-condições: Cuidador cadastrando horário de remédio.  

Dados de Entrada: * Classe Válida: Horários reais de 24h (ex: 14:30)  

Classe Inválida: Horários inexistentes (ex: 25:99)  

Passos para Execução:   
1. Selecionar medicamento.   
2. Digitar o horário testado.   
3. Salvar.  

Resultado Esperado: O sistema só agenda horários correspondentes a relógios válidos.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-007  
Nome do Teste: Limite de Tamanho de Notas do Diário  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF02 (Registro de informações)  

Pré-condições: Usuário escrevendo uma nota no diário de cuidados.  

Dados de Entrada: * Classe Válida: Textos entre 1 e 500 caracteres.  

Classe Inválida: Caixa de texto completamente vazia.  

Passos para Execução:   
1. Abrir nova nota.   
2. Inserir texto testado.   
3. Adicionar Nota.  

Resultado Esperado: O sistema impede a criação de notas vazias (inválidas).  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-008  
Nome do Teste: Validação de Tamanho do Nome do Assistido  
Técnica Aplicada: Partição de Equivalência   
Rastreabilidade: RF01 (Cadastro de pessoa assistida)  

Pré-condições: Usuário cadastrando um novo dependente.  

Dados de Entrada: * Classe Válida: Nomes contendo de 2 a 100 letras.  

Classe Inválida: Nomes contendo apenas 1 letra ou números (ex: A ou 1234).  

Passos para Execução:   
1. Inserir o nome testado.   
2. Preencher os demais dados.   
3. Salvar.  

Resultado Esperado: O sistema deve exigir nomes reais, rejeitando a classe inválida.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-009  
Nome do Teste: Atribuição de Perfil de Usuário   
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF04 (Gerenciamento de cuidadores), RdN02  

Pré-condições: Administrador convidando novo cuidador.  

Dados de Entrada: * Classe Válida: Perfis existentes no sistema (ex: "Cuidador", "Administrador").  

Classe Inválida: Nenhum perfil selecionado (opção em branco).  

Passos para Execução:   
1. Inserir e-mail do convidado.   
2. Selecionar perfil testado.   
3. Enviar convite.  

Resultado Esperado: O sistema barra o convite se o perfil pertencer à classe inválida (vazia).  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-010  
Nome do Teste: Obrigatoriedade de Unidade de Medida   
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF02, RdN06  

Pré-condições: Adicionando medicação ao assistido.  

Dados de Entrada: * Classe Válida: Unidades da lista suspensa (mg, ml, gotas, comprimido).  

Classe Inválida: Campo de unidade deixado em branco.  

Passos para Execução:   
1. Informar o remédio.   
2. Informar a unidade testada.   
3. Salvar.  

Resultado Esperado: Conforme a RdN06, o sistema não aceita medicamentos sem unidade (classe inválida).  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-011  
Nome do Teste: Restrição de Tempo para Antecipar Medicamento  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RdN04 (Janela de Segurança)  

Pré-condições: Medicamento agendado pendente de confirmação.  

Dados de Entrada: * Classe Válida: Confirmação feita com antecedência igual ou menor a 30 minutos.  
 
Classe Inválida: Confirmação feita com mais de 30 minutos de antecedência.  

Passos para Execução:   
1. Localizar remédio futuro.   
2. Tentar marcar como "Tomado".  

Resultado Esperado: Classes inválidas disparam bloqueio visando evitar overdoses acidentais.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-012  
Nome do Teste: Bloqueio de Imutabilidade do Histórico  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF07, RdN07 (Imutabilidade)  

Pré-condições: Usuário tentando excluir uma nota de evolução existente.    

Dados de Entrada: * Classe Válida: Notas criadas há menos de 1 hora.  

Classe Inválida: Notas criadas há mais de 1 hora.  

Passos para Execução:   
1. Acessar uma nota de acordo com a classe testada.   
2. Clicar em excluir.  

Resultado Esperado: O sistema oculta ou desabilita o botão de exclusão para a classe inválida.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-013  
Nome do Teste: Formato de Telefone para Cuidador  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF04 (Gerenciamento de cuidadores)  

Pré-condições: Atualizando cadastro de contato do cuidador.  

Dados de Entrada: * Classe Válida: Strings contendo de 10 a 11 dígitos numéricos.  

Classe Inválida: Strings contendo letras ou caracteres especiais (ex: 119999AAAA).  

Passos para Execução:   
1. Digitar o telefone testado.   
2. Salvar configurações.  

Resultado Esperado: O sistema higieniza ou rejeita as classes inválidas, exigindo apenas números.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-014  
Nome do Teste: Tratamento de E-mail de Recuperação Inexistente  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF08 (Recuperação de senha)  

Pré-condições: Usuário na tela "Esqueci minha senha".  

Dados de Entrada: * Classe Válida: E-mail que existe no banco de dados.  

Classe Inválida: E-mail válido na formatação, mas inexistente no banco.  

Passos para Execução:   
1. Inserir e-mail testado.   
2. Solicitar link.  

Resultado Esperado: O sistema exibe mensagem genérica ou erro avisando que a classe inválida não possui cadastro.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  


### TC-015  
Nome do Teste: Validação do Campo de Peso do Assistido  
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF01 (Cadastro de pessoa assistida)  

Pré-condições: Usuário logado e na tela de registro de informações físicas do assistido.  

Dados de Entrada: * Classe Válida: Valores numéricos positivos (ex: 75.5).  

Classe Inválida: Valores negativos ou zero (ex: -10 ou 0).  

Passos para Execução:   
1. Acessar o formulário do assistido.  
2. Preencher o campo de peso com o valor testado.  
3. Clicar em "Salvar".  

Resultado Esperado: O sistema deve salvar com sucesso os pesos válidos e rejeitar valores da classe inválida, exibindo erro de preenchimento.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou  

### TC-016  
Nome do Teste: Registro de Frequência Cardíaca (Sinais Vitais)    
Técnica Aplicada: Partição de Equivalência  
Rastreabilidade: RF02 (Registro de informações), RdN08  

Pré-condições: Cuidador acessando a tela de registro de sinais vitais do paciente.  

Dados de Entrada: * Classe Válida: Valores inteiros positivos correspondentes a batimentos por minuto (ex: 80).  

Classe Inválida: Valores alfabéticos ou negativos (ex: oitenta ou -5).  

Passos para Execução:   
1. Selecionar a opção "Frequência Cardíaca".  
2. Inserir o dado testado no campo de valor.  
3. Confirmar o registro.  

Resultado Esperado: O sistema aceita a classe válida. Para a classe inválida, o sistema bloqueia a ação e informa que apenas números positivos são permitidos.  

Status da Execução: [ ] Pendente / [ ] Passou / [ ] Falhou