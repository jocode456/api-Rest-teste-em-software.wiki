<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Teste Automatizado de Interface — Cadastro de Usuário</h1>
<h2>Modelagem do Teste — Tabela de Decisão</h2>
<p><strong>Interface:</strong> Cadastro de Usuário (<code>/cadastro.html</code>)</p>
<h3>Tabela de Decisão</h3>


| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|---|---|---|---|---|---|
| R1 — Email preenchido | S | N | S | S | S |
| R2 — Email válido (contém @) | S | — | S | S | N |
| R3 — Senha preenchida | S | S | N | S | S |
| R4 — Senha >= 8 caracteres | S | S | — | N | S |
| **Resultado esperado** | Registrado com sucesso | Campo obrigatório (email) | Campo obrigatório (senha) | Senha inválida | Email inválido (validação nativa) |

### Casos de Teste Derivados da Tabela de Decisão

### Alice Freire <hr>

#### CT01 — Cadastro com dados válidos
| Campo | Valor |
|---|---|
| Email | teste123@gmail.com |
| Senha | 12345678 |
| Data de Nascimento | 20/01/0125 |

**Resultado esperado:** Registrado com sucesso.

![Registrado com sucesso](https://github.com/jocode456/api-Rest-teste-em-software/blob/7bd94a8bfc25bc5a5b088d6618d55cedd35b13f7/testes/interface/cadastro/evidencia_ct01_cadastro_sucesso.png)

#### CT02 — Email obrigatório
| Campo | Valor |
|---|---|
| Email | (vazio) |
| Senha | 12345678 |
| Data de Nascimento | 20/01/0125 |

**Resultado esperado:** Validação nativa do browser exige preenchimento do campo email.

![alt](https://github.com/jocode456/api-Rest-teste-em-software/blob/7bd94a8bfc25bc5a5b088d6618d55cedd35b13f7/testes/interface/cadastro/evidencia_ct02_email_obrigatorio.png)

### Joaquim Campos <hr>

#### CT03 — Senha obrigatória
| Campo | Valor |
|---|---|
| Email | dias@gmail.com |
| Senha | (vazio) |
| Data de Nascimento | 20/01/0125 |

**Resultado esperado:** Validação nativa do browser exige preenchimento do campo senha.

![alt](https://github.com/jocode456/api-Rest-teste-em-software/blob/7bd94a8bfc25bc5a5b088d6618d55cedd35b13f7/testes/interface/cadastro/evidencia_ct03_senha_obrigatoria.png)

#### CT04 — Senha inválida (menos de 8 caracteres)
| Campo | Valor |
|---|---|
| Email | dias@gmail.com |
| Senha | 123 |
| Data de Nascimento | 20/01/0125 |

**Resultado esperado:** Senha inválida.

![alt](https://github.com/jocode456/api-Rest-teste-em-software/blob/7bd94a8bfc25bc5a5b088d6618d55cedd35b13f7/testes/interface/cadastro/evidencia_ct04_senha_invalida.png)

### Emanuele Santos <hr>

#### CT05 — Email inválido
| Campo | Valor |
|---|---|
| Email | diasgmail.com |
| Senha | 12345678 |
| Data de Nascimento | 20/01/0125 |

**Resultado esperado:** Validação nativa do browser indica email inválido (ausência de @).

![alt](https://github.com/jocode456/api-Rest-teste-em-software/blob/7bd94a8bfc25bc5a5b088d6618d55cedd35b13f7/testes/interface/cadastro/evidencia_ct05_email_invalido.png)

---

## Implementação — Robot Framework com SeleniumLibrary

**Suite de Teste:** `cadastro.robot`

```robot
*** Settings ***
Library    SeleniumLibrary

*** Test Cases ***
CT01 - Deve realizar cadastro com dados válidos
    Open Browser    http://localhost:8080/cadastro.html    chrome
    Sleep    1s
    Input Text        id=cadEmail    teste123@gmail.com
    Input Password    id=cadSenha    12345678
    Input Text        id=cadData     0125-01-20
    Click Element     id=btnCadastrar
    Sleep    2s
    Element Text Should Be    id=msgCadastro    Registrado com sucesso
    Capture Page Screenshot    evidencia_ct01_cadastro_sucesso.png
    Close Browser

CT02 - Deve validar email obrigatório
    Open Browser    http://localhost:8080/cadastro.html    chrome
    Sleep    1s
    Input Password    id=cadSenha    12345678
    Input Text        id=cadData     0125-01-20
    Click Element     id=btnCadastrar
    Sleep    1s
    Element Should Be Focused    id=cadEmail
    Capture Page Screenshot    evidencia_ct02_email_obrigatorio.png
    Close Browser

CT03 - Deve validar senha obrigatória
    Open Browser    http://localhost:8080/cadastro.html    chrome
    Sleep    1s
    Input Text        id=cadEmail    dias@gmail.com
    Input Text        id=cadData     0125-01-20
    Click Element     id=btnCadastrar
    Sleep    1s
    Element Should Be Focused    id=cadSenha
    Capture Page Screenshot    evidencia_ct03_senha_obrigatoria.png
    Close Browser

CT04 - Deve validar senha inválida (menos de 8 caracteres)
    Open Browser    http://localhost:8080/cadastro.html    chrome
    Sleep    1s
    Input Text        id=cadEmail    dias@gmail.com
    Input Password    id=cadSenha    123
    Input Text        id=cadData     0125-01-20
    Click Element     id=btnCadastrar
    Sleep    2s
    Element Text Should Be    id=msgCadastro    Senha inválida
    Capture Page Screenshot    evidencia_ct04_senha_invalida.png
    Close Browser

CT05 - Deve validar email inválido
    Open Browser    http://localhost:8080/cadastro.html    chrome
    Sleep    1s
    Input Text        id=cadEmail    diasgmail.com
    Input Password    id=cadSenha    12345678
    Input Text        id=cadData     0125-01-20
    Click Element     id=btnCadastrar
    Sleep    1s
    Element Should Be Focused    id=cadEmail
    Capture Page Screenshot    evidencia_ct05_email_invalido.png
    Close Browser
```

**Comando de execução:**
```
python -m robot cadastro.robot
```

---

## Resultados da Execução

### Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:8080/cadastro.html |
| Data de execução | 04/06/2026 |

### Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---|---|---|---|
| CT01 — Cadastro válido | Registrado com sucesso | Registrado com sucesso | ✅ Aprovado |
| CT02 — Email obrigatório | Validação nativa do browser | Validação nativa do browser | ✅ Aprovado |
| CT03 — Senha obrigatória | Validação nativa do browser | Validação nativa do browser | ✅ Aprovado |
| CT04 — Senha inválida | Senha inválida | Senha inválida | ✅ Aprovado |
| CT05 — Email inválido | Validação nativa do browser | Validação nativa do browser | ✅ Aprovado |

### Arquivos de Evidência da Execução

| Arquivo | Descrição | Link |
|---|---|---|
| report.html | Resumo executivo da execução dos testes | [[Abrir report.html](https://github.com/jocode456/api-Rest-teste-em-software/blob/7bd94a8bfc25bc5a5b088d6618d55cedd35b13f7/testes/interface/cadastro/report.html)] |
| log.html | Log detalhado da execução dos testes | [[Abrir log.html](https://github.com/jocode456/api-Rest-teste-em-software/blob/7bd94a8bfc25bc5a5b088d6618d55cedd35b13f7/testes/interface/cadastro/log.html)] |
| output.xml | Resultado bruto da execução dos testes | [[Abrir output.xml](https://github.com/jocode456/api-Rest-teste-em-software/blob/7bd94a8bfc25bc5a5b088d6618d55cedd35b13f7/testes/interface/cadastro/output.xml)] |

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 5 | 5 | 0 |

### Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de Cadastro de Usuário, sem divergências entre os resultados esperados e os resultados obtidos.<html>
<body>

<html>
<body>
<!--StartFragment--><h1>Teste Automatizado de Interface — Login de Usuário</h1><h2>Modelagem do Teste — Tabela de Decisão</h2><!--EndFragment-->
</body>
</html>

### 

Interface:** Login de Usuário (`/login.html`)

### Tabela de Decisão

| Condição / Regra             | CT01                       | CT02                      | CT03                      | CT04                              | CT05                   |
| ---------------------------- | -------------------------- | ------------------------- | ------------------------- | --------------------------------- | ---------------------- |
| R1 — Email preenchido        | S                          | N                         | S                         | S                                 | S                      |
| R2 — Email válido (contém @) | S                          | —                         | S                         | N                                 | S                      |
| R3 — Senha preenchida        | S                          | S                         | N                         | S                                 | S                      |
| R4 — Credenciais corretas    | S                          | —                         | —                         | —                                 | N                      |
| **Resultado esperado**       | Login efetuado com sucesso | Campo obrigatório (email) | Campo obrigatório (senha) | Email inválido (validação nativa) | Credenciais incorretas |

### Casos de Teste Derivados da Tabela de Decisão

#### CT01 — Login com credenciais válidas

| Campo | Valor                                   |
| ----- | --------------------------------------- |
| Email | dias@gmail.com                          |
| Senha | 12345678                                |

**Resultado esperado:** Login efetuado com sucesso.

![alt](https://github.com/jocode456/api-Rest-teste-em-software/blob/7bd94a8bfc25bc5a5b088d6618d55cedd35b13f7/testes/interface/login/evidencia_ct01_login_sucesso.png)

### Samuel Vinente <hr>

#### CT02 — Email obrigatório

| Campo | Valor    |
| ----- | -------- |
| Email | (vazio)  |
| Senha | 12345678 |

**Resultado esperado:** Validação nativa do navegador exige preenchimento do campo email.

![alt](https://github.com/jocode456/api-Rest-teste-em-software/blob/7bd94a8bfc25bc5a5b088d6618d55cedd35b13f7/testes/interface/login/evidencia_ct02_email_obrigatorio.png)

#### CT03 — Senha obrigatória

| Campo | Valor                                   |
| ----- | --------------------------------------- |
| Email | dias@gmail.com                          |
| Senha | (vazio)                                 |

**Resultado esperado:** Validação nativa do navegador exige preenchimento do campo senha.

![alt](https://github.com/jocode456/api-Rest-teste-em-software/blob/7bd94a8bfc25bc5a5b088d6618d55cedd35b13f7/testes/interface/login/evidencia_ct03_senha_obrigatoria.png)

### Abraão Dias <hr>

#### CT04 — Email inválido

| Campo | Valor         |
| ----- | ------------- |
| Email | diasgmail.com |
| Senha | 12345678      |

**Resultado esperado:** Validação nativa do navegador indica email inválido.

![alt](https://github.com/jocode456/api-Rest-teste-em-software/blob/7bd94a8bfc25bc5a5b088d6618d55cedd35b13f7/testes/interface/login/evidencia_ct04_email_invalido.png)

#### CT05 — Credenciais incorretas

| Campo | Valor                                   |
| ----- | --------------------------------------- |
| Email | dias@gmail.com |
| Senha | senhaerrada                             |

**Resultado esperado:** Exibição da mensagem "Credenciais incorretas".

![alt](https://github.com/jocode456/api-Rest-teste-em-software/blob/7bd94a8bfc25bc5a5b088d6618d55cedd35b13f7/testes/interface/login/evidencia_ct05_credenciais_incorretas.png)

---

## Implementação — Robot Framework com SeleniumLibrary

**Suite de Teste:** `login.robot`

```robot
*** Settings ***
Library    SeleniumLibrary

*** Test Cases ***
CT01 - Deve realizar login com credenciais válidas
    Open Browser    http://localhost:8080/login.html    chrome
    Sleep    1s
    Input Text        id=logEmail    dias@gmail.com
    Input Password    id=logSenha    12345678
    Click Element     id=btnLogin
    Sleep    2s
    Element Text Should Be    id=msgLogin    Login efetuado com sucesso
    Capture Page Screenshot    evidencia_ct01_login_sucesso.png
    Close Browser

CT02 - Deve validar email obrigatório
    Open Browser    http://localhost:8080/login.html    chrome
    Sleep    1s
    Input Password    id=logSenha    12345678
    Click Element     id=btnLogin
    Sleep    1s
    Element Should Be Focused    id=logEmail
    Capture Page Screenshot    evidencia_ct02_email_obrigatorio.png
    Close Browser

CT03 - Deve validar senha obrigatória
    Open Browser    http://localhost:8080/login.html    chrome
    Sleep    1s
    Input Text        id=logEmail    dias@gmail.com
    Click Element     id=btnLogin
    Sleep    1s
    Element Should Be Focused    id=logSenha
    Capture Page Screenshot    evidencia_ct03_senha_obrigatoria.png
    Close Browser

CT04 - Deve validar email inválido
    Open Browser    http://localhost:8080/login.html    chrome
    Sleep    1s
    Input Text        id=logEmail    diasgmail.com
    Input Password    id=logSenha    12345678
    Click Element     id=btnLogin
    Sleep    1s
    Element Should Be Focused    id=logEmail
    Capture Page Screenshot    evidencia_ct04_email_invalido.png
    Close Browser

CT05 - Deve validar credenciais incorretas
    Open Browser    http://localhost:8080/login.html    chrome
    Sleep    1s
    Input Text        id=logEmail    dias@gmail.com
    Input Password    id=logSenha    senhaerrada
    Click Element     id=btnLogin
    Sleep    2s
    Element Text Should Be    id=msgLogin    Credenciais incorretas
    Capture Page Screenshot    evidencia_ct05_credenciais_incorretas.png
    Close Browser
```

**Comando de execução:**

```bash
python -m robot login.robot
```

---

## Resultados da Execução

### Ambiente de Testes

| Item             | Valor                            |
| ---------------- | -------------------------------- |
| Ferramenta       | Robot Framework                  |
| Biblioteca       | SeleniumLibrary                  |
| Navegador        | Google Chrome                    |
| Ambiente         | Localhost                        |
| URL              | http://localhost:8080/login.html |
| Data de execução | 04/06/2026                       |

### Evidências dos Casos de Teste

| Caso de Teste                 | Resultado Esperado            | Resultado Obtido              | Status     |
| ----------------------------- | ----------------------------- | ----------------------------- | ---------- |
| CT01 — Login válido           | Login efetuado com sucesso    | Login efetuado com sucesso    | ✅ Aprovado |
| CT02 — Email obrigatório      | Validação nativa do navegador | Validação nativa do navegador | ✅ Aprovado |
| CT03 — Senha obrigatória      | Validação nativa do navegador | Validação nativa do navegador | ✅ Aprovado |
| CT04 — Email inválido         | Validação nativa do navegador | Validação nativa do navegador | ✅ Aprovado |
| CT05 — Credenciais incorretas | Credenciais incorretas        | Credenciais incorretas        | ✅ Aprovado |

### Arquivos de Evidência da Execução

| Arquivo     | Descrição                               |
| ----------- | --------------------------------------- |
| report.html | Resumo executivo da execução dos testes [Abrir report.html](https://github.com/jocode456/api-Rest-teste-em-software/blob/7bd94a8bfc25bc5a5b088d6618d55cedd35b13f7/testes/interface/login/report.html) |
| log.html    | Log detalhado da execução dos testes [Abrir log.html](https://github.com/jocode456/api-Rest-teste-em-software/blob/7bd94a8bfc25bc5a5b088d6618d55cedd35b13f7/testes/interface/login/log.html)   |
| output.xml  | Resultado bruto da execução dos testes [Abrir output.xml](https://github.com/jocode456/api-Rest-teste-em-software/blob/7bd94a8bfc25bc5a5b088d6618d55cedd35b13f7/testes/interface/login/output.xml) |

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 5               | 5         | 0          |

### Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de Login de Usuário. Todos os casos de teste foram aprovados, validando os cenários de sucesso, obrigatoriedade de campos, validação de formato de email e tratamento de credenciais incorretas.

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Teste Automatizado de Interface — Cadastro de Assistido</h1><h2>Modelagem do Teste — Tabela de Decisão</h2><p><strong>Interface:</strong> Cadastro de Assistido (<code inline="">/cadastro_assistido.html</code>)</p><h3>Tabela de Decisão</h3>
Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 | CT06
-- | -- | -- | -- | -- | -- | --
R1 — Nome preenchido | S | N | S | S | S | S
R2 — Nome com pelo menos 2 caracteres | S | — | S | S | S | N
R3 — Peso preenchido | S | S | N | S | S | S
R4 — Data preenchida | S | S | S | N | S | S
R5 — Data não é futura | S | S | S | S | N | S
Resultado esperado | Cadastro realizado | Campo obrigatório (nome) | Campo obrigatório (peso) | Campo obrigatório (data) | Data futura inválida | Nome muito curto

<h3>Conclusão</h3><p>Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de Cadastro de Assistido. Todos os casos de teste foram aprovados, validando o preenchimento obrigatório dos campos, a restrição para datas futuras, a validação de tamanho mínimo do nome e o fluxo de cadastro bem-sucedido.</p></body></html><!--EndFragment-->
</body>
</html># Teste Automatizado de Interface — Cadastro de Assistido

## Modelagem do Teste — Tabela de Decisão

**Interface:** Cadastro de Assistido (`/cadastro_assistido.html`)

### Tabela de Decisão

| Condição / Regra                      | CT01               | CT02                     | CT03                     | CT04                     | CT05                 | CT06             |
| ------------------------------------- | ------------------ | ------------------------ | ------------------------ | ------------------------ | -------------------- | ---------------- |
| R1 — Nome preenchido                  | S                  | N                        | S                        | S                        | S                    | S                |
| R2 — Nome com pelo menos 2 caracteres | S                  | —                        | S                        | S                        | S                    | N                |
| R3 — Peso preenchido                  | S                  | S                        | N                        | S                        | S                    | S                |
| R4 — Data preenchida                  | S                  | S                        | S                        | N                        | S                    | S                |
| R5 — Data não é futura                | S                  | S                        | S                        | S                        | N                    | S                |
| **Resultado esperado**                | Cadastro realizado | Campo obrigatório (nome) | Campo obrigatório (peso) | Campo obrigatório (data) | Data futura inválida | Nome muito curto |

### Casos de Teste Derivados da Tabela de Decisão

### Pedro Ramos Motta <hr>

#### CT01 — Cadastro com dados válidos

| Campo              | Valor         |
| ------------------ | ------------- |
| Nome               | João da Silva |
| Peso               | 70.5          |
| Data de Nascimento | 15/05/1990    |

**Resultado esperado:** Assistido cadastrado com sucesso.

![alt](https://github.com/jocode456/api-Rest-teste-em-software/blob/37e5ea637035f5b0537e473eab700c22b622165a/testes/interface/assistido/evidencia_ct01_sucesso.png)

#### CT02 — Nome obrigatório

| Campo              | Valor      |
| ------------------ | ---------- |
| Nome               | (vazio)    |
| Peso               | 70.5       |
| Data de Nascimento | 15/05/1990 |

**Resultado esperado:** Validação nativa do navegador exige preenchimento do campo nome.

![alt](https://github.com/jocode456/api-Rest-teste-em-software/blob/37e5ea637035f5b0537e473eab700c22b622165a/testes/interface/assistido/evidencia_ct02_nome_obrigatorio.png)

### Pedro Henrique Gerheim <hr>

#### CT03 — Peso obrigatório

| Campo              | Valor         |
| ------------------ | ------------- |
| Nome               | João da Silva |
| Peso               | (vazio)       |
| Data de Nascimento | 15/05/1990    |

**Resultado esperado:** Validação nativa do navegador exige preenchimento do campo peso.

![alt](https://github.com/jocode456/api-Rest-teste-em-software/blob/37e5ea637035f5b0537e473eab700c22b622165a/testes/interface/assistido/evidencia_ct03_peso_obrigatorio.png)

#### CT04 — Data obrigatória

| Campo              | Valor         |
| ------------------ | ------------- |
| Nome               | João da Silva |
| Peso               | 70.5          |
| Data de Nascimento | (vazio)       |

**Resultado esperado:** Validação nativa do navegador exige preenchimento do campo data.

![alt](https://github.com/jocode456/api-Rest-teste-em-software/blob/37e5ea637035f5b0537e473eab700c22b622165a/testes/interface/assistido/evidencia_ct04_data_obrigatoria.png)

### João Victor da Silva <hr>

#### CT05 — Data futura

| Campo              | Valor         |
| ------------------ | ------------- |
| Nome               | João da Silva |
| Peso               | 70.5          |
| Data de Nascimento | 01/01/2099    |

**Resultado esperado:** Data de nascimento não pode ser futura.

![alt](https://github.com/jocode456/api-Rest-teste-em-software/blob/37e5ea637035f5b0537e473eab700c22b622165a/testes/interface/assistido/evidencia_ct05_data_futura.png)

#### CT06 — Nome muito curto

| Campo              | Valor      |
| ------------------ | ---------- |
| Nome               | A          |
| Peso               | 70.5       |
| Data de Nascimento | 15/05/1990 |

**Resultado esperado:** Nome muito curto.

![alt](https://github.com/jocode456/api-Rest-teste-em-software/blob/37e5ea637035f5b0537e473eab700c22b622165a/testes/interface/assistido/evidencia_ct06_nome_curto.png)

---

## Implementação — Robot Framework com SeleniumLibrary

**Suite de Teste:** `assistido.robot`

```robot
*** Settings ***
Library    SeleniumLibrary

*** Test Cases ***

ASSISTIDO_CT01 - Deve cadastrar assistido com dados válidos
    Open Browser    http://localhost:8080/assistido.html    chrome
    Sleep    1s
    Input Text        id=assNome    João da Silva
    Input Text        id=assPeso    70.5
    Input Text        id=assData    1990-05-15
    Click Element     id=btnAssistido
    Sleep    2s
    Element Text Should Be    id=msgAssistido    Assistido cadastrado com sucesso
    Capture Page Screenshot    evidencia_ct01_sucesso.png
    Close Browser

ASSISTIDO_CT02 - Deve validar nome obrigatório
    Open Browser    http://localhost:8080/assistido.html    chrome
    Sleep    1s
    Input Text        id=assPeso    70.5
    Input Text        id=assData    15-05-1990
    Click Element     id=btnAssistido
    Sleep    1s
    Element Should Be Focused    id=assNome
    Capture Page Screenshot    evidencia_ct02_nome_obrigatorio.png
    Close Browser

ASSISTIDO_CT03 - Deve validar peso obrigatório
    Open Browser    http://localhost:8080/assistido.html    chrome
    Sleep    1s
    Input Text        id=assNome    João da Silva
    Input Text        id=assData    15-05-1990
    Click Element     id=btnAssistido
    Sleep    1s
    Element Should Be Focused    id=assPeso
    Capture Page Screenshot    evidencia_ct03_peso_obrigatorio.png
    Close Browser

ASSISTIDO_CT04 - Deve validar data obrigatória
    Open Browser    http://localhost:8080/assistido.html    chrome
    Sleep    1s
    Input Text        id=assNome    João da Silva
    Input Text        id=assPeso    70.5
    Click Element     id=btnAssistido
    Sleep    1s
    Element Should Be Focused    id=assData
    Capture Page Screenshot    evidencia_ct04_data_obrigatoria.png
    Close Browser

ASSISTIDO_CT05 - Deve validar data futura
    Open Browser    http://localhost:8080/assistido.html    chrome
    Sleep    1s
    Input Text        id=assNome    João da Silva
    Input Text        id=assPeso    70.5
    Input Text        id=assData    01-01-2099
    Click Element     id=btnAssistido
    Sleep    2s
    Element Text Should Be    id=msgAssistido    Data de nascimento não pode ser futura
    Capture Page Screenshot    evidencia_ct05_data_futura.png
    Close Browser

ASSISTIDO_CT06 - Deve validar nome muito curto
    Open Browser    http://localhost:8080/assistido.html    chrome
    Sleep    1s
    Input Text        id=assNome    A
    Input Text        id=assPeso    70.5
    Input Text        id=assData    15-05-1990
    Click Element     id=btnAssistido
    Sleep    2s
    Element Text Should Be    id=msgAssistido    Nome muito curto
    Capture Page Screenshot    evidencia_ct06_nome_curto.png
    Close Browser
```

### Resultados da Execução

| Caso de Teste           | Resultado Esperado                     | Resultado Obtido                       | Status     |
| ----------------------- | -------------------------------------- | -------------------------------------- | ---------- |
| CT01 — Cadastro válido  | Assistido cadastrado com sucesso       | Assistido cadastrado com sucesso       | ✅ Aprovado |
| CT02 — Nome obrigatório | Validação nativa do navegador          | Validação nativa do navegador          | ✅ Aprovado |
| CT03 — Peso obrigatório | Validação nativa do navegador          | Validação nativa do navegador          | ✅ Aprovado |
| CT04 — Data obrigatória | Validação nativa do navegador          | Validação nativa do navegador          | ✅ Aprovado |
| CT05 — Data futura      | Data de nascimento não pode ser futura | Data de nascimento não pode ser futura | ✅ Aprovado |
| CT06 — Nome muito curto | Nome muito curto                       | Nome muito curto                       | ✅ Aprovado |

### Arquivos de Evidência da Execução

| Arquivo     | Descrição                               | Link                             |
| ----------- | --------------------------------------- | -------------------------------- |
| report.html | Resumo executivo da execução dos testes | [[Abrir report.html](https://github.com/jocode456/api-Rest-teste-em-software/blob/37e5ea637035f5b0537e473eab700c22b622165a/testes/interface/assistido/report.html)] |
| log.html    | Log detalhado da execução dos testes    | [[Abrir log.html](https://github.com/jocode456/api-Rest-teste-em-software/blob/37e5ea637035f5b0537e473eab700c22b622165a/testes/interface/assistido/log.html)]       |
| output.xml  | Resultado bruto da execução dos testes  | [[Abrir output.xml](https://github.com/jocode456/api-Rest-teste-em-software/blob/37e5ea637035f5b0537e473eab700c22b622165a/testes/interface/assistido/output.xml)]  |

### Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 6               | 6         | 0          |

### Conclusão

Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de Cadastro de Assistido. Todos os casos de teste foram aprovados, validando o preenchimento obrigatório dos campos, a restrição para datas futuras, a validação de tamanho mínimo do nome e o fluxo de cadastro bem-sucedido.
