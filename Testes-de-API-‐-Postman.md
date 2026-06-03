ID do Teste: CT01
Funcionalidade: Cadastro de Usuário (POST /cadastro)
Técnica Aplicada: Partição de Equivalência (Dados Válidos)
Objetivo: Verificar se a API registra um usuário corretamente quando todos os dados enviados seguem as regras de negócio.
Pré-condições: Servidor rodando; E-mail não pode existir previamente no banco de dados.

Passos para Execução:

Enviar requisição POST para /cadastro.

Inserir no formato JSON um e-mail válido, senha com mais de 8 caracteres não repetidos e data de nascimento válida.

Resultado Esperado: A API deve retornar o Status Code 201 Created e a mensagem "Registrado com sucesso".
Resultado Obtido: A API retornou 201 Created e passou em todas as asserções de teste automatizado.

Evidência: 
<img width="1087" height="870" alt="image" src="https://github.com/user-attachments/assets/a1628aaf-9bc0-4d5a-8c7c-8b4155e60394" />



ID do Teste: CT02
Funcionalidade: Cadastro de Usuário (POST /cadastro)
Técnica Aplicada: Partição de Equivalência (Dados Inválidos - Formato de E-mail)
Objetivo: Verificar se a API rejeita o cadastro e retorna erro quando um e-mail com formato inválido (sem o caractere "@") é enviado.
Pré-condições: Servidor rodando.

Passos para Execução:

Enviar requisição POST para /cadastro.

Inserir no formato JSON um e-mail em formato inválido (ex: membro1email.com), juntamente com uma senha e data de nascimento válidas.

Resultado Esperado: A API deve retornar o Status Code 400 Bad Request e a mensagem "Email inválido".
Resultado Obtido: A API retornou 400 Bad Request e passou em todas as asserções de teste automatizado.

Evidência: 
<img width="1087" height="677" alt="image" src="https://github.com/user-attachments/assets/a7cecc42-6132-4e01-b5fd-53090186d4ed" />


ID do Teste: CT03
Funcionalidade: Cadastro de Usuário (POST /cadastro)
Técnica Aplicada: Análise de Valor Limite (Dados Inválidos - Tamanho da Senha)
Objetivo: Verificar se a API rejeita o cadastro e retorna erro quando uma senha inferior ao limite mínimo exigido (8 caracteres) é enviada.
Pré-condições: Servidor rodando.

Passos para Execução:

Enviar requisição POST para /cadastro.

Inserir no formato JSON um e-mail válido, uma data de nascimento válida, mas uma senha com menos de 8 caracteres (ex: 123).

Resultado Esperado: A API deve retornar o Status Code 400 Bad Request e a mensagem "Senha inválida".
Resultado Obtido: A API retornou 400 Bad Request e passou em todas as asserções de teste automatizado.

Evidência: 
<img width="1092" height="649" alt="image" src="https://github.com/user-attachments/assets/d23fe98d-b996-44f8-abd5-081832ffaa04" />


