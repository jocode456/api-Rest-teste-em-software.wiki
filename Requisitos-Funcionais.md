-> A seguir são apresentados os requisitos funcionais do sistema, descrevendo as funcionalidades que devem ser implementadas para atender às necessidades dos usuários.


### RF01 – Cadastro de pessoa assistida

O sistema deve permitir que o usuário adicione uma pessoa que necessita de cuidados, armazenando suas informações básicas.

Prioridade: Alta  
Classificação: requisito funcional  
Referências: HU2, RDN01  

Critério de aceitação:  
Dado que o usuário esteja na tela de cadastro  
Quando enviar as informações da pessoa  
Então o sistema deve registrar o indivíduo assistido.  


### RF02 – Registro de informações do assistido

O sistema deve permitir que o usuário adicione datas, horários, notas importantes, imagens e medicamentos relacionados ao indivíduo assistido.

Prioridade: Alta  
Classificação: requisito funcional  
Referências: HU6, HU7  

Critério de aceitação:  
Dado que o usuário esteja logado e tenha selecionado um indivíduo assistido  
Quando ele adicionar data, horário, notas, imagens ou medicamentos  
Então o sistema deve salvar essas informações vinculadas ao assistido.  


### RF03 – Notificação de eventos

O sistema deve alertar o usuário sobre os eventos cadastrados com data e horário.

Prioridade: Alta  
Classificação: requisito funcional  
Referências: RDN05, HU1  

Critérios de aceitação:  
Dado que exista um evento com data e horário  
Quando chegar 1 dia antes desse evento  
Então o sistema deve notificar os cuidadores.  

Dado que exista um evento com data e horário  
Quando chegar 1 hora antes desse evento  
Então o sistema deve notificar os cuidadores.  


### RF04 – Gerenciamento de cuidadores

O sistema deve permitir que o indivíduo assistido tenha mais de um cuidador.

Prioridade: Média  
Classificação: requisito funcional  
Referências: HU8, RDN02  

Critérios de aceitação:  
Dado que o administrador esteja gerenciando uma pessoa assistida  
Quando o administrador convidar outro cuidador  
Então o sistema deve permitir que o convidado tenha acesso às informações da pessoa assistida.  


### RF05 – Visualização de informações do assistido

O sistema deve permitir que o usuário visualize todas as informações cadastradas de um indivíduo assistido.

Prioridade: Alta  
Classificação: requisito funcional  
Referências: HU3  

Critérios de aceitação:  
Dado que o usuário esteja logado no sistema  
Quando ele selecionar um indivíduo assistido  
Então o sistema deve exibir todas as informações cadastradas relacionadas a esse indivíduo.  

Dado que existam registros de eventos, medicamentos ou notas  
Quando o usuário acessar o perfil do assistido  
Então o sistema deve apresentar esses registros organizados cronologicamente.  


### RF06 – Edição de informações

O sistema deve permitir que o usuário edite informações previamente cadastradas relacionadas ao indivíduo assistido.

Prioridade: Média  
Classificação: requisito funcional  
Referências: HU4  

Critérios de aceitação:  
Dado que o usuário esteja visualizando as informações de um indivíduo assistido  
Quando ele selecionar a opção de editar uma informação  
Então o sistema deve permitir a alteração dos dados.  

Dado que o usuário tenha modificado as informações  
Quando ele confirmar a edição  
Então o sistema deve atualizar os dados no sistema.  


### RF07 – Exclusão de registros

O sistema deve permitir que o usuário exclua registros cadastrados relacionados ao indivíduo assistido.  

Prioridade: Média  
Classificação: requisito funcional  
Referências: HU5  

Critérios de aceitação:  
Dado que o usuário esteja visualizando um registro (evento, nota, medicamento ou imagem)  
Quando ele selecionar a opção de excluir  
Então o sistema deve solicitar confirmação da exclusão.  

Dado que o usuário confirme a exclusão
Quando o sistema processar a solicitação
Então o sistema deve remover o registro.


### RF08 – Recuperação de senha

O sistema deve permitir que o usuário recupere a senha de acesso por meio do e-mail cadastrado.

Prioridade: Alta
Classificação: requisito funcional
Referências: HU4, RDN01

Critérios de aceitação:
Dado que o usuário tenha esquecido sua senha
Quando ele solicitar a recuperação de senha informando o e-mail cadastrado
Então o sistema deve enviar um link de redefinição de senha para o e-mail informado.

Dado que o usuário receba o link de redefinição  
Quando ele acessar o link e cadastrar uma nova senha  
Então o sistema deve atualizar a senha do usuário no sistema.  


### RF09 – Autenticação de usuário

O sistema deve permitir que o usuário realize login utilizando suas credenciais cadastradas.

Prioridade: Alta  
Classificação: requisito funcional  
Referências: HU5, HU ADM1  

Critérios de aceitação:  
Dado que o usuário possua uma conta cadastrada  
Quando ele informar corretamente seu e-mail e senha  
Então o sistema deve permitir o acesso às funcionalidades do sistema.  

Dado que o usuário informe credenciais inválidas  
Quando tentar realizar login  
Então o sistema deve impedir o acesso e informar que os dados estão incorretos.  


### RF10 – Gerenciamento de múltiplos assistidos

O sistema deve permitir que um cuidador gerencie mais de um indivíduo assistido.

Prioridade: Média  
Classificação: requisito funcional  
Referências: HU2, RDN01  

Critérios de aceitação:  
Dado que o usuário esteja logado no sistema  
Quando ele cadastrar mais de um indivíduo assistido  
Então o sistema deve permitir que todos os assistidos fiquem vinculados à conta do cuidador.  

Dado que o usuário possua múltiplos assistidos cadastrados  
Quando ele acessar a lista de assistidos  
Então o sistema deve exibir todos os indivíduos vinculados à sua conta.  