R1 - Cadastrar usuário
R2 - Listar usuários
R3 - Buscar usuário por ID
R4 - Atualizar usuário
R5 - Deletar usuário

F1 - Usuário não encontrado
F2 - Dados inválidos no cadastro
F3 - Falha na conexão com o servidor
F4 - Erro ao atualizar usuário
F5 - Erro ao deletar usuário

T1 - Cadastro de usuário com dados válidos
T2 - Listagem de usuários cadastrados
T3 - Busca de usuário por ID válido
T4 - Atualização de usuário existente
T5 - Remoção de usuário existente

| Teste | R1 | R2 | R3 | R4 | R5 | F1 | F2 | F3 | F4 | F5 |
|------|----|----|----|----|----|----|----|----|----|----|
| T1   | A  | -  | -  | -  | -  | -  | C  | -  | -  | -  |
| T2   | -  | I  | -  | -  | -  | -  | -  | -  | -  | -  |
| T3   | -  | -  | A  | -  | -  | C  | -  | -  | -  | -  |
| T4   | -  | -  | -  | C  | -  | -  | -  | -  | C  | -  |
| T5   | -  | -  | -  | -  | P  | -  | -  | -  | -  | C  |
| TF1  | -  | -  | -  | -  | -  | A  | -  | -  | -  | -  |
| TF2  | -  | -  | -  | -  | -  | -  | A  | -  | -  | -  |
| TF3  | -  | -  | -  | -  | -  | -  | -  | P  | -  | -  |
| TF4  | -  | -  | -  | -  | -  | -  | -  | -  | C  | -  |
| TF5  | -  | -  | -  | -  | -  | -  | -  | -  | -  | R  |