## Regras de Negócio

### 1. Gestão de Acessos e Perfis  

• RdN01 – Unicidade do Assistido: Cada "Célula de Cuidado" deve ser centrada em apenas um indivíduo assistido (pessoa que recebe os cuidados).

• RdN02 – Hierarquia de Usuário: Deve haver pelo menos um usuário com perfil "Administrador Responsável" por assistido, sendo este o único capaz de convidar ou remover outros cuidadores.

• RdN03 – Registro de Autoria: Toda e qualquer alteração, inserção de nota ou marcação de medicamento deve registrar automaticamente o ID do usuário que realizou a ação e o timestamp (data/hora).

### 2. Controle de Medicamentos e Alertas

• RdN04 – Janela de Segurança de Medicamentos: O sistema não deve permitir a marcação de "Medicamento Tomado" com uma antecedência maior que 30 minutos do horário agendado, para evitar overdoses acidentais.

• RdN05 – Persistência do Alarme: Um alerta de medicamento ou consulta só será considerado "Resolvido" após a confirmação manual de um dos cuidadores no sistema.

• RdN06 – Obrigatoriedade de Dosagem: Não é permitido cadastrar um medicamento sem especificar a unidade de medida (ex: mg, ml, gotas, comprimido) e a via de administração.

### 3. Integridade das Informações de Saúde

• RdN07 – Imutabilidade do Histórico: Notas de evolução e registros de sinais vitais (pressão, glicose, etc.) não podem ser excluídos após 1 hora de sua criação. Caso haja erro, o cuidador deve realizar uma "Nota de Retificação".

• RdN08 – Alerta de Parâmetros Críticos: Ao registrar sinais vitais fora da faixa de normalidade pré-configurada pelo administrador, o sistema deve disparar uma notificação visual de destaque para todos os membros da família.

### 4. Comunicação e Facilidade

• RdN09 – Visibilidade Compartilhada: Todas as informações inseridas por um cuidador devem ficar imediatamente disponíveis para todos os outros membros vinculados àquele assistido.

• RdN10 – Interface Adaptativa: Elementos críticos (botão de pânico, alarmes de remédio e contatos de emergência) devem estar sempre a no máximo dois cliques de distância da tela inicial, visando o uso por pessoas de idade avançada.
