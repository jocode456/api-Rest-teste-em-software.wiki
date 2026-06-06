## **Joaquim Campos**  

**ID do Teste: CT01**   
Funcionalidade: Cadastro de Usuário (POST /cadastro)  
Técnica Aplicada: Partição de Equivalência (Dados Válidos)  
### Partições de Equivalência

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | E-mail bem formatado | Contém "@" e domínio válido (ex: membro1@email.com) | **Válida** |
| P2 | Senha forte | Mais de 8 caracteres não repetidos | **Válida** |
| P3 | Data de nascimento válida | Data no passado, formato correto | **Válida** |  

Objetivo: Verificar se a API registra um usuário corretamente quando todos os dados enviados seguem as regras de negócio.  
Pré-condições: Servidor rodando; E-mail não pode existir previamente no banco de dados.  
Passos para Execução:

Enviar requisição POST para /cadastro.

Inserir no formato JSON um e-mail válido, senha com mais de 8 caracteres não repetidos e data de nascimento válida.

Resultado Esperado: A API deve retornar o Status Code 201 Created e a mensagem "Registrado com sucesso".  
Resultado Obtido: A API retornou 201 Created e passou em todas as asserções de teste automatizado.

Evidência:    
<img width="1087" height="870" alt="image" src="https://github.com/user-attachments/assets/a1628aaf-9bc0-4d5a-8c7c-8b4155e60394" />



**ID do Teste: CT02**
Funcionalidade: Cadastro de Usuário (POST /cadastro)
Técnica Aplicada: Partição de Equivalência (Dados Inválidos - Formato de E-mail)   
| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | E-mail sem "@" | String sem o caractere "@" (ex: membro1email.com) | **Inválida** |
| P2 | Senha válida | Mais de 8 caracteres não repetidos | **Válida** |
| P3 | Data de nascimento válida | Data no passado, formato correto | **Válida** |  ## 

Objetivo: Verificar se a API rejeita o cadastro e retorna erro quando um e-mail com formato inválido (sem o caractere "@") é enviado.
Pré-condições: Servidor rodando.

Passos para Execução:

Enviar requisição POST para /cadastro.

Inserir no formato JSON um e-mail em formato inválido (ex: membro1email.com), juntamente com uma senha e data de nascimento válidas.

Resultado Esperado: A API deve retornar o Status Code 400 Bad Request e a mensagem "Email inválido".  
Resultado Obtido: A API retornou 400 Bad Request e passou em todas as asserções de teste automatizado.

Evidência:   
<img width="1087" height="677" alt="image" src="https://github.com/user-attachments/assets/a7cecc42-6132-4e01-b5fd-53090186d4ed" />


## **Abraão Dias**  
**ID do Teste: CT03**  
Funcionalidade: Cadastro de Usuário (POST /cadastro)    
Técnica Aplicada: Análise de Valor Limite (Dados Inválidos - Tamanho da Senha)  
| # | Valor de Borda | Valor Testado | Classificação |
|---|---|---|---|
| VB1 | Abaixo do limite inferior | 3 caracteres (ex: 123) — muito abaixo do mínimo | **Inválida** |
| VB2 | Limite inferior inválido | 7 caracteres — um abaixo do mínimo exigido | **Inválida** |
| VB3 | Limite inferior válido | 8 caracteres — exatamente no mínimo exigido | **Válida** |
| VB4 | Acima do limite inferior | 9 caracteres — um acima do mínimo | **Válida** |  

Objetivo: Verificar se a API rejeita o cadastro e retorna erro quando uma senha inferior ao limite mínimo exigido (8 caracteres) é enviada.  
Pré-condições: Servidor rodando.  

Passos para Execução:  

Enviar requisição POST para /cadastro.  

Inserir no formato JSON um e-mail válido, uma data de nascimento válida, mas uma senha com menos de 8 caracteres (ex: 123).  

Resultado Esperado: A API deve retornar o Status Code 400 Bad Request e a mensagem "Senha inválida".      
Resultado Obtido: A API retornou 400 Bad Request e passou em todas as asserções de teste automatizado.  

Evidência:   
<img width="1092" height="649" alt="image" src="https://github.com/user-attachments/assets/d23fe98d-b996-44f8-abd5-081832ffaa04" />

**ID do Teste: CT04** 
Funcionalidade: Cadastro de Usuário (POST /cadastro)  
Técnica Aplicada: Teste de Regra de Negócio / Validação de Integridade (Dado duplicado) 

| Condição / Regra | CT04a (e-mail novo) | CT04b (e-mail duplicado) |
|---|:---:|:---:|
| R1 — E-mail preenchido e válido | S | S |
| R2 — E-mail inexistente no banco | S | N |
| R3 — Senha com mais de 8 caracteres | S | S |
| R4 — Data de nascimento válida | S | S |
| **Resultado esperado** | **201 Created** | **400 — "Email já cadastrado"** |
 
Objetivo: Verificar se a API impede o cadastro de um novo usuário utilizando um e-mail que já existe no banco de dados.   
Pré-condições: Servidor rodando; O e-mail "membro1@email.com" já deve estar cadastrado no banco de dados (ação realizada no CT01).  

Passos para Execução:

Enviar requisição POST para /cadastro.

Inserir no formato JSON o e-mail exato utilizado no CT01 (membro1@email.com), juntamente com uma senha e data válidas.

Resultado Esperado: A API deve retornar o Status Code 400 Bad Request e a mensagem "Email já cadastrado".  
Resultado Obtido: A API retornou 400 Bad Request e passou em todas as asserções de teste automatizado.

Evidência:   
<img width="1091" height="678" alt="image" src="https://github.com/user-attachments/assets/b9198084-29cf-4dd6-b070-5ab558eb3c55" />


## **Emanuele Santos Felix**  
**ID do Teste: CT05**
Funcionalidade: Cadastro de Usuário (POST /cadastro)  
Técnica Aplicada: Partição de Equivalência (Dados Inválidos - Regra de Negócio de Idade)  

**Técnica: Partição de Equivalência**

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Data válida | Data no passado dentro do intervalo permitido pelo sistema | **Válida** |
| P2 | Data bloqueada por regra de negócio | Ano fora do intervalo permitido (ex: 1940) | **Inválida** |
| P3 | String não parseável como data | Valor que não representa uma data válida | **Inválida** |  
    
Objetivo: Verificar se a API rejeita o cadastro e retorna erro quando uma data de nascimento com padrão inválido/bloqueado pelo sistema é enviada.  
Pré-condições: Servidor rodando.  

Passos para Execução:

Enviar requisição POST para /cadastro.

Inserir no formato JSON um e-mail válido, uma senha válida, mas uma data de nascimento simulando o erro da regra de negócio (ex: contendo o ano '1940' ou string inválida).

Resultado Esperado: A API deve retornar o Status Code 400 Bad Request e a mensagem "Data de nascimento inválida".    
Resultado Obtido: A API retornou 400 Bad Request e passou em todas as asserções de teste automatizado.  

Evidência:  
<img width="1096" height="746" alt="image" src="https://github.com/user-attachments/assets/60db739c-c15a-46e4-b4bb-f77f84e721e2" />


**ID do Teste: CT06** 
Funcionalidade: Login de Usuário (POST /login)    
Técnica Aplicada: Tabela de Decisão (Cenário: Credenciais Válidas) 

| Condição / Regra | CT06 |
|---|:---:|
| R1 — E-mail preenchido | S |
| R2 — E-mail existe no banco | S |
| R3 — Senha correta | S |
| **Resultado esperado** | **200 OK — "Login efetuado com sucesso"** |  
 
Objetivo: Verificar se a API autentica corretamente um usuário quando o e-mail e a senha informados correspondem a um registro existente no banco de dados.  
Pré-condições: Servidor rodando; O usuário membro1@email.com com a senha senhaforte123 deve estar cadastrado (criado no CT01).  

Passos para Execução:

Enviar requisição POST para /login.

Inserir no formato JSON o e-mail e a senha corretos do usuário.

Resultado Esperado: A API deve retornar o Status Code 200 OK e a mensagem "Login efetuado com sucesso".    
Resultado Obtido: A API retornou 200 OK e passou em todas as asserções de teste automatizado.

Evidência:   
<img width="1081" height="654" alt="image" src="https://github.com/user-attachments/assets/a9c747fc-ddd6-4c1b-8c21-8169f016490d" />

## **Alice Freire**  

**ID do Teste: CT07**
Funcionalidade: Login de Usuário (POST /login)  
Técnica Aplicada: Tabela de Decisão (Cenário: E-mail Correto, Senha Incorreta)  

| Condição / Regra | CT07 |
|---|:---:|
| R1 — E-mail preenchido | S |
| R2 — E-mail existe no banco | S |
| R3 — Senha correta | N |
| **Resultado esperado** | **400 Bad Request — "Credenciais incorretas"** |  

Objetivo: Verificar se a API bloqueia o acesso e retorna erro de credenciais quando o usuário informa um e-mail cadastrado, porém erra a senha.  
Pré-condições: Servidor rodando; O e-mail membro1@email.com deve estar previamente cadastrado no banco de dados.  

Passos para Execução:

Enviar requisição POST para /login.

Inserir no formato JSON o e-mail correto do usuário, mas digitar uma senha incorreta (ex: senhaerrada123).

Resultado Esperado: A API deve retornar o Status Code 400 Bad Request e a mensagem "Credenciais incorretas".    
Resultado Obtido: A API retornou 400 Bad Request e passou em todas as asserções de teste automatizado.  

Evidência:   
<img width="1197" height="734" alt="image" src="https://github.com/user-attachments/assets/e0f6cd05-9b8f-488d-b953-5e52a15244ff" />

**ID do Teste: CT08** 
Funcionalidade: Login de Usuário (POST /login)  
Técnica Aplicada: Tabela de Decisão (Cenário: E-mail Não Cadastrado)  

| Condição / Regra | CT08 |
|---|:---:|
| R1 — E-mail preenchido | S |
| R2 — E-mail existe no banco | N |
| R3 — Senha correta | — |
| **Resultado esperado** | **400 Bad Request — "Credenciais incorretas"** |  

Objetivo: Verificar se a API bloqueia o acesso e retorna erro genérico de credenciais quando o usuário tenta realizar login com um e-mail que não existe no banco de dados.  
Pré-condições: Servidor rodando.  

Passos para Execução:

Enviar requisição POST para /login.

Inserir no formato JSON um e-mail aleatório não cadastrado (ex: usuariofantasma@email.com) e qualquer senha.

Resultado Esperado: A API deve retornar o Status Code 400 Bad Request e a mensagem "Credenciais incorretas" (para não revelar se o erro foi no e-mail ou na senha, como boa prática de segurança).    
Resultado Obtido: A API retornou 400 Bad Request e passou em todas as asserções de teste automatizado.

Evidência:   
<img width="1088" height="673" alt="image" src="https://github.com/user-attachments/assets/d5a87fc3-83f1-454d-a6dc-6d9efe38d908" />


## **Joao Vitor da Silva**  
**ID do Teste: CT09**  
Funcionalidade: Login de Usuário (POST /login)  
Técnica Aplicada: Tabela de Decisão (Cenário: Campos em Branco/Obrigatórios)  

| Condição / Regra | CT09a | CT09b | CT09c |
|---|:---:|:---:|:---:|
| R1 — E-mail preenchido | N | S | N |
| R2 — Senha preenchida | S | N | N |
| **Resultado esperado** | **400 — obrigatório** | **400 — obrigatório** | **400 — obrigatório** |  

Objetivo: Verificar se a API impede a tentativa de login e retorna erro de validação quando o usuário tenta enviar a requisição com campos obrigatórios vazios.  
Pré-condições: Servidor rodando.  

Passos para Execução:

Enviar requisição POST para /login.

Inserir no formato JSON o campo de e-mail e senha, porém deixando um ou ambos em branco (ex: "").

Resultado Esperado: A API deve retornar o Status Code 400 Bad Request e a mensagem "Email e senha são obrigatórios".  
Resultado Obtido: A API retornou 400 Bad Request e passou em todas as asserções de teste automatizado.

Evidência:   
<img width="1087" height="669" alt="image" src="https://github.com/user-attachments/assets/f14c5738-9a00-4612-8bf2-7bdcba952a11" />

**ID do Teste: CT10** 
Funcionalidade: Cadastro de Assistido (POST /assistido)  
Técnica Aplicada: Análise de Valor de Borda (Cenário: Valor Válido / Caminho Feliz)   

| # | Valor de Borda | Valor Testado | Classificação |
|---|---|---|---|
| VB1 | Acima do limite inferior válido | Peso = 0,1 kg — mínimo acima de zero | **Válida** |
| VB2 | Valor típico válido | Peso = 75,5 kg — valor representativo dentro do intervalo | **Válida** |  
 
Objetivo: Verificar se a API registra um assistido corretamente quando os dados informados são válidos e o peso está dentro do limite aceitável (maior que zero).  
Pré-condições: Servidor rodando.  

Passos para Execução:

Enviar requisição POST para /assistido.

Inserir no formato JSON um nome válido, uma data de nascimento e um peso válido acima de zero (ex: 75.5).

Resultado Esperado: A API deve retornar o Status Code 201 Created e a mensagem "Assistido cadastrado com sucesso".    
Resultado Obtido: A API retornou 201 Created e passou em todas as asserções de teste automatizado.

Evidência:   
<img width="1088" height="635" alt="image" src="https://github.com/user-attachments/assets/c321493d-5dc9-4b73-b718-5892366b6e22" />


## **Pedro Ramos**  
**ID do Teste: CT11** 
Funcionalidade: Cadastro de Assistido (POST /assistido)  
Técnica Aplicada: Análise de Valor de Borda (Cenário: Limite Inválido / Peso Zero)  

| # | Valor de Borda | Valor Testado | Classificação |
|---|---|---|---|
| VB1 | Abaixo do limite inferior | Peso = -1 — valor negativo | **Inválida** |
| VB2 | Limite inferior inválido | Peso = 0 — exatamente no limite inferior não permitido | **Inválida** |
| VB3 | Limite inferior válido | Peso = 0,1 — primeiro valor acima de zero | **Válida** |  

Objetivo: Verificar se a API rejeita o cadastro e retorna erro quando o peso informado atinge o limite inferior inválido (zero).   
Pré-condições: Servidor rodando.  

Passos para Execução:

Enviar requisição POST para /assistido.

Inserir no formato JSON um nome e data de nascimento válidos, mas definir o valor do peso exatamente como 0.

Resultado Esperado: A API deve retornar o Status Code 400 Bad Request e a mensagem "Peso deve ser maior que zero".    
Resultado Obtido: A API retornou 400 Bad Request e passou em todas as asserções de teste automatizado.

Evidência:   
<img width="1083" height="680" alt="image" src="https://github.com/user-attachments/assets/67dab067-56c2-4732-b362-5e22bad94aa3" />


**ID do Teste: CT12**  
Funcionalidade: Cadastro de Assistido (POST /assistido)  
Técnica Aplicada: Análise de Valor de Borda (Cenário: Valor Abaixo do Limite / Peso Negativo)  

| # | Valor de Borda | Valor Testado | Classificação |
|---|---|---|---|
| VB1 | Bem abaixo do limite | Peso = -5,5 — valor negativo representativo | **Inválida** |
| VB2 | Um abaixo do limite inferior | Peso = -0,1 — imediatamente abaixo de zero | **Inválida** |
| VB3 | Limite inferior inválido | Peso = 0 — no limite, porém não aceito | **Inválida** |
| VB4 | Limite inferior válido | Peso = 0,1 — primeiro valor aceito | **Válida** |  

Objetivo: Verificar se a API rejeita o cadastro e retorna erro quando um peso com valor estritamente negativo é enviado.  
Pré-condições: Servidor rodando.  

Passos para Execução:

Enviar requisição POST para /assistido.

Inserir no formato JSON um nome e data de nascimento válidos, mas definir o valor do peso como um número negativo (ex: -5.5).

Resultado Esperado: A API deve retornar o Status Code 400 Bad Request e a mensagem "Peso deve ser maior que zero".    
Resultado Obtido: A API retornou 400 Bad Request e passou em todas as asserções de teste automatizado.

Evidência:  
<img width="1091" height="679" alt="image" src="https://github.com/user-attachments/assets/f6bae978-8e76-4d3c-941a-61d6698bd89e" />

## **Pedro Henrique Gerhein**  
**ID do Teste: CT13**
Funcionalidade: Cadastro de Assistido (POST /assistido)  
Técnica Aplicada: Partição de Equivalência (Dados Inválidos - Campos Obrigatórios)  

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Nome em branco | Campo vazio ("") | **Inválida** |
| P2 | Nome muito curto | Apenas 1 caractere (ex: "A") | **Inválida** |
| P3 | Nome válido | Somente letras, entre 2 e 100 caracteres | **Válida** |  

Objetivo: Verificar se a API rejeita o cadastro e retorna erro de validação quando o usuário tenta cadastrar um assistido com o campo "nome" em branco.  
Pré-condições: Servidor rodando.  

Passos para Execução:

Enviar requisição POST para /assistido.

Inserir no formato JSON um peso e data de nascimento válidos, mas deixar o campo nome vazio (ex: "").

Resultado Esperado: A API deve retornar o Status Code 400 Bad Request e a mensagem "Nome muito curto".   
Resultado Obtido: A API retornou 400 Bad Request e passou em todas as asserções de teste automatizado.

Evidência:   
<img width="1089" height="653" alt="image" src="https://github.com/user-attachments/assets/013f0ddd-fe11-4947-9e78-98242b36a806" />


**ID do Teste: CT14**
Funcionalidade: Painel Administrativo (POST /admin)  
Técnica Aplicada: Tabela de Decisão / Controle de Acesso (Cenário: Acesso Permitido)  

| Condição / Regra | CT14 |
|---|:---:|
| R1 — Campo perfil preenchido | S |
| R2 — Perfil é "Administrador" | S |
| **Resultado esperado** | **200 OK — "Acesso Liberado"** |
  
 
Objetivo: Verificar se a API concede acesso aos recursos restritos quando a requisição é feita por um usuário com o perfil de "Administrador".  
Pré-condições: Servidor rodando.  

Passos para Execução:

Enviar requisição POST para /admin.

Inserir no formato JSON o campo de perfil definido exatamente como "Administrador".

Resultado Esperado: A API deve retornar o Status Code 200 OK e a mensagem "Acesso Liberado" (ou equivalente de sucesso).    
Resultado Obtido: A API retornou 200 OK e passou em todas as asserções de teste automatizado.

Evidência:   
<img width="1086" height="690" alt="image" src="https://github.com/user-attachments/assets/4bbfcc61-26a7-48fb-bfeb-3917581412c3" />


## **Samuel Vinente**  
**ID do Teste: CT15**
Funcionalidade: Painel Administrativo (POST /admin)  
Técnica Aplicada: Tabela de Decisão / Controle de Acesso (Cenário: Acesso Negado - Perfil Sem Privilégio)   

| Condição / Regra | CT15 |
|---|:---:|
| R1 — Campo perfil preenchido | S |
| R2 — Perfil é "Administrador" | N |
| **Resultado esperado** | **403 Forbidden — "Acesso Proibido: Permissão insuficiente"** |  

Objetivo: Verificar se a API bloqueia o acesso a recursos restritos e retorna erro de permissão quando a requisição é feita por um perfil que não possui privilégios administrativos (ex: "Convidado").    
Pré-condições: Servidor rodando.  

Passos para Execução:

Enviar requisição POST para /admin.

Inserir no formato JSON o campo de perfil definido como "Convidado".

Resultado Esperado: A API deve retornar o Status Code 403 Forbidden (ou 401 Unauthorized) e a mensagem "Acesso Proibido: Permissão insuficiente".    
Resultado Obtido: A API retornou 403 Forbidden e passou em todas as asserções de teste automatizado.

Evidência:  
<img width="1086" height="675" alt="image" src="https://github.com/user-attachments/assets/dfbc60d1-8739-45d7-a584-e39042f9a43f" />


**ID do Teste: CT16**
Funcionalidade: Painel Administrativo (POST /admin)  
Técnica Aplicada: Partição de Equivalência (Cenário: Dados Inválidos / Campo Vazio)  

| # | Partição | Intervalo | Classificação |
|---|---|---|---|
| P1 | Perfil em branco | Campo vazio ("") | **Inválida** |
| P2 | Perfil sem privilégio | Valor não vazio sem acesso admin (ex: "Convidado") | **Inválida** |
| P3 | Perfil Administrador | Valor exato "Administrador" | **Válida** |
  
  
Objetivo: Verificar se a API bloqueia o acesso e retorna erro de validação quando o usuário tenta acessar a rota restrita enviando o campo de perfil em branco.   
Pré-condições: Servidor rodando.

Passos para Execução:

Enviar requisição POST para /admin.

Inserir no formato JSON o campo de perfil, porém deixando o valor em branco (ex: "").

Resultado Esperado: A API deve retornar o Status Code 400 Bad Request (ou 403 Forbidden) e a mensagem "Acesso proibido: permissão insuficiente".      
Resultado Obtido: A API retornou o erro esperado e passou em todas as asserções de teste automatizado.

Evidência:     
<img width="1090" height="673" alt="image" src="https://github.com/user-attachments/assets/32ac19f9-4de0-4ae4-9ff7-51f72e9722b3" />



