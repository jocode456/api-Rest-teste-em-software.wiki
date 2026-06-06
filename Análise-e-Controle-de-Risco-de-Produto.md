## Escalas Utilizadas
 
Severidade (S): 1 = baixa até 10 = crítica    
Ocorrência (O): 1 = rara até 10 = frequente   
Detecção (D): 1 = fácil detectar até 10 = difícil detectar   
 
RPN = S × O × D 
 
## Tabela FMEA 

| # | Função | Modo de Falha | Efeito | Causa | S | O | D | RPN | Ação |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Login | Falha de autenticação | Usuário não acessa o sistema | Senha incorreta não tratada | 7 | 5 | 4 | 140 | Validação de credenciais |
| 2 | Login | Token inválido | Sessão interrompida | Erro no backend | 8 | 4 | 5 | 160 | Teste de geração de token |
| 3 | Cadastro | Dados incompletos | Erro no sistema | Validação ausente | 6 | 6 | 3 | 108 | Validação no frontend |
| 4 | Cadastro | Duplicidade de usuário | Dados inconsistentes | Falta de verificação | 7 | 5 | 5 | 175 | Constraint no banco |
| 5 | API | Timeout | Serviço indisponível | Alta latência | 9 | 4 | 6 | 216 | Teste de carga |
| 6 | API | Erro 500 | Falha geral do sistema | Exceção não tratada | 9 | 5 | 5 | 225 | Tratamento de erros |
| 7 | Banco de Dados | Perda de dados | Impacto crítico | Falha de backup | 10 | 3 | 7 | 210 | Backup automatizado |
| 8 | Banco de Dados | Dados inconsistentes | Erro lógico | Concorrência | 8 | 4 | 6 | 192 | Uso de transações |
| 9 | Busca | Resultado incorreto | Usuário confuso | Query errada | 6 | 5 | 5 | 150 | Teste de consulta |
| 10 | Busca | Sem retorno | Experiência ruim | Filtro incorreto | 5 | 6 | 4 | 120 | Teste funcional |
| 11 | Upload | Arquivo corrompido | Perda de informações | Falha no envio | 7 | 4 | 6 | 168 | Validação de arquivo |
| 12 | Upload | Arquivo muito grande | Erro no sistema | Limite não tratado | 6 | 5 | 4 | 120 | Restrição de tamanho |
| 13 | Segurança | SQL Injection | Comprometimento do sistema | Falta de sanitização | 10 | 3 | 8 | 240 | Teste de segurança |
| 14 | Segurança | XSS | Roubo de sessão | Entrada insegura | 9 | 4 | 7 | 252 | Sanitização de entradas |
| 15 | API | Resposta lenta | Experiência ruim | Processamento pesado | 6 | 6 | 5 | 180 | Otimização |
| 16 | API | Dados incorretos | Erro de negócio | Mapping incorreto | 7 | 4 | 6 | 168 | Teste de integração |
| 17 | Cache | Cache inválido | Dados desatualizados | Falha na atualização | 6 | 5 | 6 | 180 | Invalidar cache |
| 18 | Cache | Ausência de cache | Baixa performance | Configuração incorreta | 5 | 6 | 4 | 120 | Ajuste de configuração |
| 19 | Pagamento | Falha no pagamento | Perda de receita | Erro no gateway | 10 | 3 | 6 | 180 | Teste de integração |
| 20 | Pagamento | Cobrança duplicada | Impacto ao usuário | Retry incorreto | 9 | 3 | 7 | 189 | Idempotência |
| 21 | Sessão | Expiração precoce | Logout indevido | Configuração incorreta | 6 | 5 | 5 | 150 | Teste de sessão |
| 22 | Sessão | Sessão infinita | Risco de segurança | Falta de expiração | 8 | 3 | 7 | 168 | Controle de timeout |
| 23 | Notificação | Notificação não enviada | Falta de informação | Falha na fila | 5 | 5 | 6 | 150 | Teste de fila |
| 24 | Notificação | Notificação duplicada | Spam | Retry incorreto | 4 | 6 | 5 | 120 | Controle de envio |
| 25 | Logs | Ausência de logs | Dificuldade de depuração | Log não implementado | 6 | 5 | 7 | 210 | Implementar logs |
| 26 | Logs | Logs excessivos | Queda de performance | Verbosidade elevada | 4 | 6 | 5 | 120 | Ajuste de nível |
| 27 | Deploy | Falha no deploy | Sistema indisponível | Configuração incorreta | 9 | 3 | 6 | 162 | Pipeline CI/CD |
| 28 | Deploy | Falha no rollback | Sistema instável | Falta de versionamento | 8 | 3 | 7 | 168 | Versionamento |
| 29 | Permissão | Acesso indevido | Risco de segurança | Controle falho | 10 | 3 | 8 | 240 | Teste de autorização |
| 30 | Permissão | Acesso negado indevidamente | Experiência ruim | Regra incorreta | 6 | 5 | 5 | 150 | Teste de regras |
| 31 | API | Endpoint inexistente | Erro do cliente | Rota incorreta | 5 | 5 | 4 | 100 | Teste de rotas |
| 32 | API | Versão incompatível | Falha de integração | Versionamento incorreto | 7 | 4 | 6 | 168 | Controle de versão |
| 33 | Rede | Queda de conexão | Interrupção do sistema | Falha de infraestrutura | 8 | 4 | 6 | 192 | Teste de resiliência |
| 34 | Rede | Alta latência | Lentidão | Problemas de rede | 6 | 5 | 5 | 150 | Monitoramento |
| 35 | Sistema | Crash do sistema | Indisponibilidade | Bug crítico | 10 | 3 | 7 | 210 | Teste de stress |
| 36 | Recuperação de Senha | Link expirado sem aviso | Usuário bloqueado | Falta de feedback | 7 | 5 | 5 | 175 | Mensagem de expiração |
| 37 | Convite de Cuidador | Convite não entregue | Cuidador sem acesso | Falha no envio de e-mail | 8 | 4 | 6 | 192 | Teste de envio |
| 38 | Medicamentos | Registro duplicado | Erro de dosagem | Falha de validação | 9 | 4 | 5 | 180 | Constraint + validação |
| 39 | Edição de Registro | Alteração sem confirmação | Perda acidental de dados | Ausência de confirmação | 6 | 6 | 4 | 144 | Modal de confirmação |
| 40 | Exclusão de Registro | Exclusão sem confirmação | Perda irreversível de dados | Ausência de confirmação | 9 | 4 | 6 | 216 | Passo de confirmação |
---
## Matriz FMEA

# Matriz FMEA (Severidade × Ocorrência)

Distribuição dos modos de falha na matriz de risco.

| S \ O | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|--------|---|---|---|---|---|---|---|---|---|----|
| **10** |   |   | 7, 13,<br>19, 29,<br>35, 36 |   |   |   |   |   |   |   |
| **9**  |   |   | 20 | 5, 14,<br>40 | 6 |   |   |   |   |   |
| **8**  |   |   | 22, 28 | 8, 33 |   |   |   |   |   |   |
| **7**  |   |   |   | 11, 16,<br>32 | 4 |   |   |   |   |   |
| **6**  |   |   |   |   | 9, 21,<br>25, 30,<br>34 | 3, 15,<br>17, 39 |   |   |   |   |
| **5**  |   |   |   |   | 23 | 10, 18 |   |   |   |   |
| **4**  |   |   |   |   |   | 24, 26 |   | 37 | 38 |   |
| **3**  |   |   |   |   |   |   |   |   |   |   |
| **2**  |   |   |   |   |   |   |   |   |   |   |
| **1**  |   |   |   |   |   |   |   |   |   |   |

### Zona Crítica
- SQL Injection  
- XSS (Cross-Site Scripting)  
- Acesso indevido  
- Exclusão sem confirmação  
- Perda de dados  

---

### Zona Alta Prioridade
- Timeout da API  
- Erro 500 (Internal Server Error)  
- Overdose acidental  
- Edição simultânea  
- Crash durante gravação  

---

### Zona Moderada
- Cache inválido  
- Sessão expirada  
- Falha de logs  
- Notificação duplicada  

---

### Zona Baixa
- Endpoint inexistente  
- E-mail duplicado  

---

## Interpretação da Matriz

Quanto maior o valor de **Severidade (S)** e **Ocorrência (O)**, maior deve ser a prioridade de tratamento do risco.

Os modos de falha classificados como **críticos** devem receber prioridade máxima de desenvolvimento e testes, pois representam maior impacto na segurança, integridade e funcionamento do sistema.