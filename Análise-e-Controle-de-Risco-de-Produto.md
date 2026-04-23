Tabela FMEA

Escalas utilizadas:

Severidade (S): 1 (baixa) até 10 (crítica)
Ocorrência (O): 1 (raro) até 10 (frequente)
Detecção (D): 1 (fácil detectar) até 10 (difícil detectar)
RPN = S × O × D

# | Função     | Modo de Falha              | Efeito                  | Causa                         | S | O | D | RPN | Ação
1 | Login      | Falha de autenticação      | Usuário não acessa      | Senha incorreta não tratada   | 7 | 5 | 4 | 140 | Validação de credenciais
2 | Login      | Token inválido             | Sessão quebrada         | Erro no backend               | 8 | 4 | 5 | 160 | Teste de geração de token
3 | Cadastro   | Dados incompletos          | Erro no sistema         | Validação ausente             | 6 | 6 | 3 | 108 | Validação frontend
4 | Cadastro   | Duplicidade de usuário     | Dados inconsistentes    | Falta de verificação          | 7 | 5 | 5 | 175 | Constraint no banco
5 | API        | Timeout                    | Serviço indisponível    | Alta latência                 | 9 | 4 | 6 | 216 | Teste de carga
6 | API        | Erro 500                   | Falha geral             | Exceção não tratada           | 9 | 5 | 5 | 225 | Tratamento de erros
7 | Banco      | Perda de dados             | Impacto crítico         | Falha de backup               |10 | 3 | 7 | 210 | Backup automatizado
8 | Banco      | Dados inconsistentes       | Erro lógico             | Concorrência                  | 8 | 4 | 6 | 192 | Transações
9 | Busca      | Resultado incorreto        | Usuário confuso         | Query errada                  | 6 | 5 | 5 | 150 | Teste de consulta
10| Busca      | Sem retorno                | Experiência ruim        | Filtro errado                 | 5 | 6 | 4 | 120 | Teste funcional
11| Upload     | Arquivo corrompido         | Perda de info           | Falha no envio                | 7 | 4 | 6 | 168 | Validação arquivo
12| Upload     | Arquivo grande             | Erro sistema            | Limite não tratado            | 6 | 5 | 4 | 120 | Restrição tamanho
13| Segurança  | SQL Injection              | Comprometimento         | Falta sanitização             |10 | 3 | 8 | 240 | Teste segurança
14| Segurança  | XSS                        | Roubo de sessão         | Input inseguro                | 9 | 4 | 7 | 252 | Sanitização
15| API        | Resposta lenta             | UX ruim                 | Processamento pesado          | 6 | 6 | 5 | 180 | Otimização
16| API        | Dados incorretos           | Erro negócio            | Mapping errado                | 7 | 4 | 6 | 168 | Teste integração
17| Cache      | Cache inválido             | Dados antigos           | Atualização falha             | 6 | 5 | 6 | 180 | Invalidar cache
18| Cache      | Sem cache                  | Performance ruim        | Config incorreta              | 5 | 6 | 4 | 120 | Configuração
19| Pagamento  | Falha pagamento            | Perda receita           | Gateway erro                  |10 | 3 | 6 | 180 | Teste integração
20| Pagamento  | Cobrança duplicada         | Impacto usuário         | Retry mal feito               | 9 | 3 | 7 | 189 | Idempotência
21| Sessão     | Expiração precoce          | Logout indevido         | Config errada                 | 6 | 5 | 5 | 150 | Teste sessão
22| Sessão     | Sessão infinita            | Risco segurança         | Sem expiração                | 8 | 3 | 7 | 168 | Controle timeout
23| Notificação| Não enviada                | Falta info              | Fila falha                    | 5 | 5 | 6 | 150 | Teste fila
24| Notificação| Duplicada                  | Spam                    | Retry incorreto               | 4 | 6 | 5 | 120 | Controle envio
25| Log        | Sem registro               | Dificuldade debug       | Log ausente                   | 6 | 5 | 7 | 210 | Implementar logs
26| Log        | Log excessivo              | Performance             | Verbose demais                | 4 | 6 | 5 | 120 | Ajuste nível
27| Deploy     | Falha deploy               | Sistema fora            | Config erro                   | 9 | 3 | 6 | 162 | Pipeline CI/CD
28| Deploy     | Rollback falha             | Sistema instável        | Falta versionamento           | 8 | 3 | 7 | 168 | Versionamento
29| Permissão  | Acesso indevido            | Risco segurança         | Controle falho                |10 | 3 | 8 | 240 | Teste autorização
30| Permissão  | Acesso negado indevido     | UX ruim                 | Regra errada                  | 6 | 5 | 5 | 150 | Teste regras
31| API        | Endpoint inexistente       | Erro cliente            | Rota errada                   | 5 | 5 | 4 | 100 | Teste rotas
32| API        | Versão incompatível        | Erro integração         | Versionamento falho           | 7 | 4 | 6 | 168 | Controle versão
33| Rede       | Queda conexão              | Interrupção             | Infraestrutura                | 8 | 4 | 6 | 192 | Teste resiliência
34| Rede       | Latência alta              | Lentidão                | Rede ruim                     | 6 | 5 | 5 | 150 | Monitoramento
35| Sistema    | Crash                      | Indisponibilidade       | Bug crítico                   |10 | 3 | 7 | 210 | Teste stress

Matriz FMEA (Severidade × Ocorrência)

Zona Crítica (Alta Severidade e Ocorrência)

SQL Injection (13)
XSS (14)
Acesso indevido (29)

Zona Alta Prioridade (RPN maior que 200)

Erro 500 (6)
Timeout da API (5)
Falha de logs (25)
Crash do sistema (35)

Zona Moderada

Cache inválido (17)
Sessão insegura (22)
Pagamento duplicado (20)

Zona Baixa

Logs excessivos (26)
Endpoint inexistente (31)

Interpretação:
Quanto mais próximo de severidade 10 e ocorrência 10, maior o risco.
A prioridade deve focar nos maiores valores de RPN.