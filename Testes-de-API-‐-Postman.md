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

