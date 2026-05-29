# Metodologia para validação do índice obtido
## 2. Descrição das métricas utilizadas 
Nessa segunda parte do documento, serão descritas as formas que decidimos provar que nossas metas são possíveis, por meio de testes que medirão de forma objetiva se os atributos de qualidade estabelecidos estão sendo atendidos durante os testes do sistema.     

- Usabilidade 
separaremos um grupo de pessoas, divididos em idades distintas, de jovens, adultos e idosos. E verificaremos se obtemos uma taxa de sucesso de 80% de facilidade do uso em cada grupo sendo essa taxa calculada por: 

**Taxa de sucesso em porcentagem = (Usuários do grupo separado / Usuários totais do grupo) * 100**

- Segurança
Faremos testes com logins e senhas errados para verificar se o sistema impede o acesso, mesmo que com diferenças somente em CAPS ou outros erros semelhantes, além de tentar editar ou apagar dados sem ter o devido acesso autorizado

Para cada uma das problemáticas acima realizaremos 20 testes cada, tentando forçar erros e bugs propositalmente em metade deles, e simplesmente errar em pequenas coisas na outra metade, de forma a garantir que o sistema seja completamente seguro a erros sejam propositais ou não. Caso algum teste falhe, consertaremos o erro e repetiremos todos os testes até ter uma taxa de 100% de sucesso

- Desempenho
Vamos escolher um computador e um celular médio de uso, algo que a maioria dos brasileiros têm acesso e utilizaremos estes como métrica para ter neutralidade em nossos testes. Em seguida vamos testar o carregamento de todas nossas páginas sem informações adicionais, até escalarmos pra uma página média de usuário, cheia de informações, notas, datas, etc.

A métrica utilizada para esse atributo será de tempo cronometrado, e todas as páginas independente de quanto conteúdo possuem devem ser carregadas em até 3 segundos, calculados a partir do momento que ocorre a transição de uma página para outra

- Confiabilidade 
Para garantirmos menos de 5% de falhas durante os testes, vamos dividir os testes em dois, um de uso normal, simulando um usuário, e outro ativamente tentando buscar erros e bugs. Vamos separar ações de cada um dos testes e dividi-las por erros e bugs, sendo o resultado esperado, menos de 5% do total de ações feitas

**Falhas durante testes em porcentagem = (Erros durante as ações / Ações totais) * 100**

- Adequação funcional
Devemos conseguir implementar ao menos 80% das funcionalidades pensadas nos requisitos de forma a focar nelas e tê-las 100% funcionais

**Calculo da funcionalidade = (Funcionalidades implementadas / funcionalidades pensadas) * 100**

## 3.Ferramentas ou Procedimentos de Medição

Para verificar se os atributos de qualidade definidos estão sendo atendidos, serão utilizados diferentes procedimentos de medição e ferramentas de avaliação durante os testes do sistema. Cada atributo será analisado por meio de métodos específicos que permitam coletar dados objetivos e mensuráveis.

### Usabilidade

A medição da usabilidade será realizada por meio de testes com usuários reais. Será formado um grupo de participantes dividido em três faixas etárias: jovens, adultos e idosos.

Cada participante deverá executar tarefas básicas dentro do sistema, como acessar informações, registrar dados ou navegar entre páginas. Durante o teste, será observado se o usuário consegue concluir as tarefas sem ajuda externa.

Os resultados serão registrados em uma planilha de controle, contabilizando o número de usuários que conseguiram realizar as tarefas corretamente. A taxa de sucesso será calculada pela fórmula:

Taxa de sucesso em porcentagem = (Usuários que completaram a tarefa / Usuários totais do grupo) × 100

O objetivo é atingir pelo menos 80% de sucesso em cada grupo etário, indicando que o sistema possui uma interface fácil de utilizar para diferentes perfis de usuários.

### Segurança

A segurança será avaliada por meio de testes de autenticação e controle de acesso. Serão realizados testes com logins e senhas incorretos, incluindo variações de letras maiúsculas e minúsculas (CAPS), caracteres errados ou incompletos.

Também serão feitos testes tentando acessar, editar ou excluir informações sem autorização, simulando tentativas de uso indevido do sistema.

Serão realizados 20 testes para cada cenário de segurança, sendo:

10 testes tentando gerar erros ou falhas propositalmente.

10 testes com erros comuns de usuários, como digitação incorreta.

Os resultados serão registrados e analisados. Caso algum teste permita acesso indevido ou apresente falha de segurança, o problema será corrigido e os testes serão repetidos até que se obtenha 100% de sucesso na proteção do sistema.

### Desempenho

O desempenho será medido utilizando ferramentas de medição de tempo de carregamento do sistema.

Os testes serão realizados em:

um computador de configuração média

um celular de uso comum no Brasil

Isso permite simular condições reais de uso da maioria dos usuários.

Durante os testes, será medido o tempo de carregamento das páginas do sistema em diferentes cenários:

páginas vazias ou com poucas informações

páginas com dados completos do usuário (notas, datas, registros etc.)

O tempo será contado a partir do momento em que ocorre a transição de uma página para outra. O requisito estabelecido é que todas as páginas devem carregar em até 3 segundos, independentemente da quantidade de informações exibidas.

### Confiabilidade

A confiabilidade do sistema será medida através da taxa de falhas observadas durante os testes.

Os testes serão divididos em dois tipos:

Uso normal: simulação de um usuário utilizando o sistema de forma comum.

Busca ativa por erros: testes realizados com o objetivo de encontrar bugs ou comportamentos inesperados.

Durante os testes, serão registradas todas as ações realizadas e eventuais erros ou falhas encontrados.

A taxa de falhas será calculada pela fórmula:

Falhas durante testes em porcentagem = (Erros durante as ações / Ações totais) × 100

O objetivo é garantir que menos de 5% das ações realizadas resultem em falhas, demonstrando que o sistema é confiável durante o uso.