### AUTENTIFICAÇÃO DE USUÁRIOS
***


**RF01 O sistema deve permitir que administradores criem contas de acesso para professores e outros usuários.**
   
**Regras de negócios**

* A conta deve estar vinculada a um usuário/professor previamente cadastrado
* O e-mail/login informado deve ser único e válido na plataforma.
* O perfil de acesso (ex.: Administrador, Professor, Coordenação) deve ser definido no momento da criação.
* O sistema deve informar se o cadastro foi realizado com sucesso ou se ocorreu algum erro.

**RF02 O sistema deve permitir a autenticação de usuários por meio de login e senha.**

**Regras de negócios**

* O acesso só será liberado mediante combinação correta de login e senha válidos.
* O sistema deve controlar as permissões e funcionalidades visíveis de acordo com o perfil do usuário logado.
* A senha deve corresponder ao usuário informado.
* O sistema deve permitir o acesso somente a usuários previamente cadastrados.

**RF03 O sistema deve gerenciar credenciais temporárias para novos usuários.**

**Regras de negócios**

* A senha inicial criada pelo administrador deve atender aos critérios de segurança e ser marcada como temporária.
* O sistema deve enviar as credenciais de acesso ao e-mail cadastrado do usuário.
* O sistema deve exigir obrigatoriamente a troca de senha no primeiro acesso antes de liberar as demais funcionalidades. 
* Alterações de dados devem ser aplicadas somente após confirmação.

**RF04 O sistema deve permitir a atualização de dados cadastrais e redefinição de senha.**

**Regras de negócios**

* O usuário pode alterar seus dados pessoais e redefinir sua senha.
* A nova senha deve ser diferente da anterior e confirmada pelo usuário.
* Alterações de e-mail devem garantir que o novo endereço permaneça único.
* A desativação deve alterar o status da conta para inativo.

**RF05 O sistema deve permitir que o administrador altere o status de acesso de uma conta.**

* Contas desativadas ficam impedidas de realizar novos logins, e sessões ativas podem ser encerradas.
* A desativação não remove os dados históricos do usuário no banco de dados.
* Contas desativadas podem ser reativadas posteriormente por um administrador.
* As permissões devem determinar quais funcionalidades o usuário pode acessar.

***
### INSTITUIÇÕES E SISTEMA DE ENSINO

**RF06 O sistema deve permitir o cadastro de instituições de ensino.**

**Regras de negócios**

* A instituição deve possuir nome e dados obrigatórios.
* Não devem existir instituições com o mesmo cadastro.
* Os dados informados devem ser validados.
* Apenas usuários autorizados podem realizar o cadastro.

**RF07 O sistema deve permitir a edição de instituições de ensino.**

**Regras de negócios**

* Apenas usuários autorizados podem editar instituições.
* Os dados alterados devem ser validados.
* A instituição deve estar previamente cadastrada.
* As alterações devem ser salvas no sistema.

**RF08 O sistema deve permitir a associação de instituições a um sistema educacional.**

**Regras de negócios**

* Uma instituição pode ser associada a um sistema educacional.
* A instituição deve estar previamente cadastrada.
* O sistema educacional deve estar previamente cadastrado.
* A associação deve ser registrada no sistema.

**RF09 O sistema deve permitir o cadastro de diretrizes pedagógicas.**

**Regras de negócios**

* A diretriz deve possuir nome e descrição.
* Não devem existir diretrizes duplicadas.
* Os dados devem ser validados.
* Apenas usuários autorizados podem realizar o cadastro.

**RF10 O sistema deve permitir a comunicação e troca de dados com sistemas educacionais externos compatíveis.**

**Regras de negócios**

* A integração deve utilizar protocolos padrão de comunicação, como APIs REST.
* Falhas ou indisponibilidades na comunicação com sistemas externos devem ser registradas em log.
* Falhas de comunicação com sistemas externos não devem travar a execução local do SIPE.
* Falhas na integração devem ser registradas.


***
### ESTRUTURA ACADÊMICA

**RF11 O sistema deve permitir o cadastro de turmas.**

**Regras de negócios**

* A turma deve possuir identificação e dados obrigatórios.
* A turma deve estar vinculada a uma série.
* Não devem existir turmas duplicadas.
* Apenas usuários autorizados podem realizar o cadastro.

**RF12 O sistema deve permitir o cadastro de disciplinas.**

**Regras de negócios**

* A disciplina deve possuir nome e identificação.
* Não devem existir disciplinas duplicadas.
* A disciplina deve estar vinculada a uma série ou etapa.
* Apenas usuários autorizados podem realizar o cadastro.

**RF13 O sistema deve permitir o cadastro de séries.**

**Regras de negócios**

* A série deve possuir nome ou identificação.
* A série deve indicar seu nível de ensino.
* A série deve possuir uma ordem dentro da etapa educacional.
* A mesma série não pode ser cadastrada duas vezes na instituição.

**RF14 O sistema deve permitir a associação de professores às turmas.**

**Regras de negócios**

* O professor deve estar vinculado à instituição.
* A turma deve pertencer à mesma instituição do professor.
* Um professor pode atuar em várias turmas.
* A associação deve indicar o período letivo.

**RF15 O sistema deve permitir a associação de professores às disciplinas.**

**Regras de negócios**


* O professor deve estar cadastrado.
* A disciplina deve estar disponível na instituição.
* A associação pode ser encerrada sem excluir o professor.
* Um professor pode lecionar várias disciplinas.

***
### PLANEJAMENTO DE AULAS

**RF16 O sistema deve permitir a criação de planos de aula.**

**Regras de negócios**

* O plano deve possuir título.
* O plano deve indicar a duração da aula.
* O plano deve estar relacionado a uma disciplina.
* Um novo plano deve iniciar como rascunho.

**RF17 O sistema deve permitir a edição de planos de aula.**

**Regras de negócios**

* O professor pode alterar o conteúdo do plano.
* O professor pode modificar a duração da aula.
* O professor pode incluir novos objetivos.
* A edição não deve criar um novo plano.

**RF18 O sistema deve permitir a exclusão de planos de aula.**

**Regras de negócios**

* O sistema deve solicitar confirmação antes da exclusão.
* Planos vinculados a registros importantes podem ter a exclusão impedida.
* A exclusão deve remover o plano da listagem principal.
* Um plano excluído não deve aparecer nas sugestões futuras.

**RF19 O sistema deve permitir a duplicação de planos de aula.**

**Regras de negócios**

* A duplicação deve copiar as informações do plano original.
* O plano duplicado pode receber uma nova turma.
* O novo plano deve possuir identificação própria.
* O plano original não pode ser modificado durante a duplicação.

**RF20 O sistema deve permitir a associação de conteúdos ao plano deaula.**

**Regras de negócios**

* Um plano pode possuir mais de um conteúdo.
* Os conteúdos devem estar relacionados à disciplina.
* O professor pode remover conteúdos associados.
* A ordem dos conteúdos pode ser definida pelo professor.

**RF21 O sistema deve permitir a associação de objetivos ao plano deaula.**

**Regras de negócios**

* Um plano pode possuir diversos objetivos.
* Os objetivos devem estar relacionados à aula.
* O professor pode alterar a ordem dos objetivos.
* Objetivos podem ser removidos sem excluir o plano.

**RF22 O sistema deve permitir o anexo de materiais ao plano de aula.**

**Regras de negócios**

* O professor pode anexar mais de um material.
* O material deve permanecer disponível junto ao plano.
* Cada arquivo deve possuir um nome identificável.
* O professor pode substituir um material anexado.

***
### INTELIGÊNCIA ARTIFICIAL

**RF23 O sistema deve sugerir conteúdos automaticamente.**

**Regras de negócios**

* As sugestões devem considerar a disciplina selecionada.
* O sistema pode considerar conteúdos ainda não utilizados.
* Os conteúdos podem ser apresentados por ordem de relevância.
* O professor deve visualizar a justificativa da sugestão quando disponível.

**RF24 O sistema deve sugerir estratégias de aula automaticamente.**

**Regras de negócios**

* As estratégias devem considerar o conteúdo planejado.
* O sistema pode considerar características da turma.
* Mais de uma estratégia pode ser sugerida.
* As sugestões devem apresentar uma breve descrição.

**RF25 O sistema deve permitir a aceitação de sugestões pelo usuário.**

**Regras de negócios**

* O usuário pode aceitar uma sugestão individualmente.
* O usuário pode aceitar várias sugestões.
* A sugestão aceita deve aparecer no planejamento correspondente.
* O usuário pode editar a sugestão após aceitá-la.

**RF26 O sistema deve permitir a rejeição de sugestões pelo usuário.**

**Regras de negócios**

* O usuário pode rejeitar uma sugestão individualmente.
* Uma sugestão rejeitada não deve entrar no planejamento.
* O usuário pode rejeitar várias sugestões.
* Sugestões rejeitadas podem ser substituídas por novas opções.

**RF27 O sistema deve adaptar sugestões com base no histórico de uso.**

**Regras de negócios**

* O sistema deve considerar escolhas anteriores do usuário.
* Sugestões frequentemente aceitas podem receber maior prioridade.
* Sugestões frequentemente rejeitadas podem receber menor prioridade.
* O histórico deve ser associado ao perfil do usuário.

***
### ESTRATÉGIAS PEDAGÓGICAS

**RF28 O sistema deve permitir o cadastro de estratégias de ensino.**

**Regras de negócios**

* A estratégia deve possuir nome.
* A estratégia pode indicar o público recomendado.
* A estratégia deve possuir descrição.
* A estratégia pode possuir uma categoria pedagógica.

**RF29 O sistema deve permitir a associação de estratégias ao plano deaula.**

**Regras de negócios**

* Um plano pode utilizar várias estratégias.
* O professor pode definir a ordem das estratégias.
* A estratégia deve estar cadastrada previamente.
* Uma estratégia pode ser utilizada em diferentes planos.

***
### AVALIAÇÕES

**RF30 O sistema deve permitir a criação de avaliações.**

**Regras de negócios**

* A avaliação deve possuir título.
* A avaliação deve indicar a disciplina.
* A avaliação deve possuir uma data prevista.
* A avaliação pode conter diferentes tipos de questões.

**RF31 O sistema deve permitir a edição de avaliações.**

**Regras de negócios**

* O título da avaliação pode ser alterado.
* As questões podem ser modificadas.
* A data prevista pode ser atualizada.
* Alterações não devem apagar questões não modificadas.

**RF32 O sistema deve permitir a exclusão de avaliações.**

**Regras de negócios**

* O sistema deve solicitar confirmação da exclusão.
* Avaliações já realizadas devem ter sua exclusão restringida.
* A avaliação excluída não deve aparecer no cronograma.
* Questões vinculadas exclusivamente à avaliação devem deixar de ser utilizadas nela.

**RF33 O sistema deve sugerir questões automaticamente.**

**Regras de negócios**

* As questões devem considerar o conteúdo selecionado.
* O sistema pode variar o nível de dificuldade.
* O professor pode escolher entre diferentes questões.
* Questões sugeridas devem possuir indicação do conteúdo relacionado.

**RF34 O sistema deve permitir a associação de avaliações ao cronograma.**

**Regras de negócios**

* A avaliação deve possuir uma data definida.
* A avaliação deve ser vinculada à turma correspondente.
* O cronograma deve exibir a avaliação na data escolhida.
* Alterações na data devem atualizar o cronograma.

***
### CRONOGRAMA

**RF35 O sistema deve permitir o cadastro de cronogramas.**

**Regras de negócios**

* O cronograma deve possuir período letivo.
* O cronograma deve estar vinculado a uma turma.
* Deve ser possível definir uma data inicial e final.
* Um cronograma pode conter várias atividades.

**RF36 O sistema deve permitir a associação de conteúdos ao cronograma.**

**Regras de negócios**

* Cada conteúdo deve possuir uma data planejada.
* Um conteúdo pode ocupar mais de uma aula.
* O conteúdo deve estar relacionado à disciplina.
* O professor pode alterar sua posição no cronograma.

**RF37 O sistema deve permitir a visualização do cronograma por turma.**

**Regras de negócios**

* As atividades devem aparecer em ordem cronológica.
* O usuário pode selecionar uma turma para consulta.
* O usuário pode selecionar um período para visualização.
* O cronograma deve mostrar as disciplinas envolvidas.

**RF38 O sistema deve permitir a visualização do cronograma por disciplina.**

**Regras de negócios**

* O usuário pode selecionar uma disciplina.
* Os conteúdos devem aparecer nas respectivas datas.
* Devem ser exibidas as turmas relacionadas à disciplina.
* O usuário pode consultar diferentes períodos letivos.

***
### REPOSIÇÃO DE AULAS

**RF39 O sistema deve permitir o registro de faltas de professores.**

**Regras de negócios**

* A falta deve indicar o professor ausente.
* A data da falta deve ser informada.
* A turma afetada deve ser identificada.
* O motivo da falta pode ser registrado.

**RF40 O sistema deve permitir o registro de atrasos de professores.**

**Regras de negócios**

* O atraso deve indicar o professor.
* O horário de chegada deve ser informado.
* A turma afetada deve ser identificada.
* A duração do atraso pode ser registrada.

**RF41 O sistema deve permitir o registro de eventos excepcionais.**

**Regras de negócios**

* O evento deve possuir uma descrição.
* A data do evento deve ser informada.
* A turma afetada deve ser identificada.
* O evento pode possuir uma justificativa.

**RF42 O sistema deve sugerir datas para reposição de aulas.**

**Regras de negócios**

* O sistema deve verificar horários disponíveis.
* Datas com outras atividades devem ser evitadas.
* O sistema deve considerar o calendário escolar.
* As opções devem ser apresentadas para escolha do usuário.

**RF43 O sistema deve atualizar o planejamento após reposição.**

**Regras de negócios**

* A nova data deve substituir a data planejada da aula.
* O cronograma deve refletir a reposição.
* O conteúdo pendente deve permanecer vinculado à aula.
* A reposição deve alterar o status da aula correspondente.

***
### CHATBOT

**RF44 O sistema deve disponibilizar um chatbot integrado.**

**Regras de negócios**

* O chatbot deve estar disponível dentro do sistema.
* O usuário deve iniciar uma conversa pelo campo de mensagens.
* O chatbot deve manter o contexto da conversa.
* A conversa deve poder ser encerrada pelo usuário.

**RF45 O sistema deve responder dúvidas sobre uso do sistema.**

**Regras de negócios**

* O chatbot deve explicar funcionalidades disponíveis.
* O chatbot deve orientar sobre procedimentos de uso.
* As respostas devem considerar o perfil do usuário.
* O chatbot deve indicar quando uma solicitação não for suportada.

**RF46 O sistema deve auxiliar na criação de planejamentos.**

**Regras de negócios**

* O professor pode informar o tema da aula.
* O chatbot pode sugerir objetivos.
* O chatbot pode sugerir conteúdos relacionados.
* O professor deve decidir quais sugestões serão utilizadas.

**RF47 O sistema deve sugerir atividades pedagógicas.**

**Regras de negócios**

* As atividades devem estar relacionadas ao conteúdo.
* O sistema pode sugerir atividades individuais ou coletivas.
* Cada atividade deve possuir uma breve descrição.
* O professor pode adaptar a atividade sugerida.

***
### RELATÓRIOS

**RF48 O sistema deve gerar relatórios de planejamento.**

**Regras de negócios**

* O relatório deve apresentar os planos selecionados.
* Deve ser possível filtrar por professor.
* Deve ser possível filtrar por período.
* O relatório deve apresentar o status dos planos.

**RF49 O sistema deve gerar relatórios de progresso de conteúdo.**

**Regras de negócios**

* O relatório deve indicar conteúdos concluídos.
* Deve destacar conteúdos pendentes.
* Deve permitir comparação entre períodos.
* Deve apresentar o percentual de progresso.

**RF50 O sistema deve gerar indicadores de desempenho.**

**Regras de negócios**

* Os indicadores devem apresentar valores mensuráveis.
* Deve ser possível consultar o desempenho por turma.
* Deve ser possível consultar o desempenho por disciplina.
* Os resultados podem ser apresentados por gráficos.

***
### NOTIFICAÇÕES

**RF51 O sistema deve enviar notificações de prazos.**

**Regras de negócios**

* O sistema deve identificar tarefas próximas do vencimento.
* A notificação deve apresentar a data limite.
* O usuário deve poder visualizar a tarefa relacionada.
* O sistema pode enviar lembretes antecipados.

**RF52 O sistema deve enviar notificações das avaliações.**

**Regras de negócios**

* A notificação deve informar a disciplina.
* A notificação deve informar a data da avaliação.
* O usuário deve poder acessar a avaliação relacionada.
* O sistema pode enviar lembretes antes da avaliação.

**RF53 O sistema deve enviar notificações de reposição de aula/falta.**

**Regras de negócios**

* A notificação deve identificar a aula afetada.
* A data da reposição deve ser apresentada quando definida.
* O professor envolvido deve receber a informação.
* Alterações na reposição devem gerar nova notificação.

***
### ACESSO

**RF54 O sistema deve permitir acesso via navegador web.**

**Regras de negócios**

* O sistema deve funcionar em navegadores compatíveis.
* O usuário deve realizar login para acessar sua conta.
* A interface deve se adaptar ao tamanho da tela.
* O sistema deve encerrar sessões expiradas.

**RF55 O sistema deve permitir acesso via aplicativo móvel.**


**Regras de negócios**

* O aplicativo deve permitir autenticação do usuário.
* O aplicativo deve sincronizar dados com o sistema.
* As funcionalidades disponíveis devem respeitar o perfil.
* O aplicativo deve permitir o recebimento de notificações.

***
### GESTÃO DE LOGIN DE PROFESSORES

**RF56 O sistema deve permitir que o administrador crie contas de acesso para professores.**

**Regras de negócios**

* A conta deve estar vinculada a um professor cadastrado.
* Cada professor deve possuir uma conta própria.
* O administrador deve definir o perfil da conta.
* A conta deve possuir um status de acesso.

**RF57 O sistema deve permitir que o administrador defina login para professores.**

**Regras de negócios**

* O login deve ser único.
* O administrador pode utilizar o nome ou identificador do professor.
* O login não deve possuir espaços.
* O sistema deve informar quando o login escolhido já estiver em uso.

**RF58 O sistema deve permitir que o administrador defina senha inicial para professores.**

**Regras de negócios**

* A senha inicial deve possuir tamanho mínimo definido.
* A senha deve conter caracteres conforme a política de segurança.
* A senha inicial deve ser diferente de dados públicos do professor.
* A senha deve ser marcada como temporária.

**RF59 O sistema deve permitir que o professores redefina a senha.**

**Regras de negócios**

* O professor deve informar sua identificação para iniciar a redefinição.
* A redefinição deve invalidar a senha anterior.
* A nova senha deve ser diferente da senha anterior.
* O sistema deve solicitar confirmação da nova senha.

**RF60 O sistema deve permitir que o administrador ative contas de professores.**

**Regras de negócios**

* O administrador deve selecionar a conta desejada.
* A conta ativada deve permitir autenticação.
* O professor deve receber a informação da ativação.
* O status deve mudar para ativo.

**RF61 O sistema deve permitir que o administrador desative contas de professores.**

**Regras de negócios**

* O administrador deve selecionar a conta desejada.
* A conta desativada não deve permitir novos logins.
* Sessões ativas podem ser encerradas.
* A conta pode ser reativada posteriormente.

**RF62 O sistema deve exigir alteração de senha no primeiro acesso.**

**Regras de negócios**

* O sistema deve identificar o primeiro acesso.
* A alteração deve ser obrigatória.
* A senha temporária deve deixar de funcionar após a troca.
*O acesso completo deve ser liberado depois da alteração.

**RF63 O sistema deve enviar credenciais de acesso ao professor.**

**Regras de negócios**

* O professor deve possuir um meio de contato cadastrado.
* O sistema deve informar o login criado.
* O envio deve ocorrer após a criação da conta.
* O sistema deve informar se o envio não for concluído.

**REGISTRO DE PLANEJAMENTOS**

**RF64 O sistema deve permitir o registro de planejamentos em uma aba específica.**

**Regras de negócios**

* A aba deve reunir os planejamentos do professor.
* Deve ser possível iniciar um novo planejamento pela aba.
* Os planejamentos devem aparecer em ordem definida.
* A aba deve apresentar o status de cada planejamento.

**RF65 O sistema deve permitir o registro da data de entrega do planejamento.**

**Regras de negócios**

* A data deve corresponder ao momento efetivo do envio.
* O professor não deve alterar a data após o envio.
* A data deve ser apresentada no planejamento.
* Reenvios devem possuir sua própria data.

**RF66 O sistema deve permitir o registro do horário de entrega do planejamento.**

**Regras de negócios**

* O horário deve ser apresentado junto à data.
* O horário deve corresponder ao momento do envio.
* O professor não deve alterar o horário registrado.
* Reenvios devem possuir seu próprio horário

**RF67 O sistema deve permitir o registro da disciplina no planejamento.**

**Regras de negócios**

* A disciplina deve ser escolhida durante o cadastro.
* A disciplina deve estar disponível para o professor.
* A disciplina selecionada deve aparecer no planejamento.
* A alteração da disciplina pode exigir novo envio.

**RF68 O sistema deve permitir o registro da turma no planejamento.**

**Regras de negócios**

* A turma deve ser escolhida durante o cadastro.
* Um planejamento deve possuir uma turma principal.
* A turma deve estar vinculada ao professor.
* A turma selecionada deve aparecer no planejamento.

**RF69 O sistema deve permitir a visualização dos planejamentos cadastrados.**

**Regras de negócios**

* Os planejamentos devem ser exibidos em uma lista.
* O usuário pode filtrar os planejamentos por status.
* A lista deve permitir busca por identificação.
* O usuário pode abrir um planejamento para consultar seus detalhes.

**RF70 O sistema deve atribuir e exibir o status atual de cada plano de aula(ex: Rascunho, Enviado, Ajuste Necessário, Aprovado).**

**Regras de negócios**

* Todo plano deve possuir um status atual.
* O status inicial deve ser "Rascunho".
* O envio deve alterar o status para "Enviado".
* A Coordenação pode alterar o status para "Ajuste Necessário" ou "Aprovado".

**RF71 O sistema deve permitir que o perfil de Coordenação insira comentários e apontamentos técnicos em planejamentos com status "Enviado".**

**Regras de negócios**

* Os comentários devem estar vinculados ao planejamento analisado.
* A Coordenação pode indicar pontos que precisam de alteração.
* Um planejamento pode possuir vários apontamentos.
* A Coordenação pode indicar pontos que precisam de alteração.

**RF 72 O sistema deve notificar o professor automaticamente quandoumplanejamento receber o status "Ajuste Necessário" da coordenação.**

**Regras de negócios**

* A notificação deve ser gerada após a alteração do status.
* A mensagem deve indicar que existem ajustes pendentes.
* O professor deve receber o aviso em seu canal cadastrado.
* O professor deve poder acessar o planejamento pela notificação.

**RF73 O sistema deve permitir que a IA realize perguntas estratégicas aoprofessorpara identificar causas de baixo desempenho ou dispersão da turmadurantea edição de um plano.**

**Regras de negócios**

* A IA deve analisar o conteúdo do planejamento.
* As perguntas devem abordar possíveis dificuldades da turma.
* O professor deve poder responder ou ignorar uma pergunta.
* As respostas podem gerar recomendações para o planejamento.

**RF74 O sistema deve permitir que o professor reenvie umplano editado, mantendoo histórico de versões e feedbacks anteriores.**

**Regras de negócios**

* O professor deve poder editar um plano marcado para ajuste.
* O reenvio deve gerar uma nova versão.
* As versões anteriores devem permanecer disponíveis.
* Os feedbacks da Coordenação devem permanecer vinculados às versões anteriores.