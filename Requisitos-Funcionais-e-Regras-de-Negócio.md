## AUTENTICAÇÃO E GESTÃO DE ACESSOS

### RF01 O sistema deve permitir que administradores criem contas de acesso para usuários vinculados a uma instituição
- [ ] A conta deve estar associada a uma identidade única previamente cadastrada ou criada durante o processo autorizado.
- [ ] O sistema deve validar os campos obrigatórios e o formato do e-mail informado.
- [ ] O administrador deve selecionar um perfil institucional permitido, como Administrador, Coordenador ou Professor.
- [ ] O sistema deve informar o resultado da operação sem expor dados sensíveis.

**Regras de negócio relacionadas**
- [ ] **RN01:** Cada pessoa deve possuir uma única identidade principal no SIPE.
- [ ] **RN02:** O identificador principal de autenticação deve ser único no SIPE.
- [ ] **RN03:** A conta e o vínculo institucional devem ser registrados separadamente, mesmo quando forem criados no mesmo fluxo.

### RF02 O sistema deve permitir o cadastro individual de usuários
- [ ] O usuário deve poder criar uma conta sem precisar estar vinculado a uma instituição.
- [ ] O sistema deve solicitar os dados mínimos necessários para a criação da conta.
- [ ] O sistema deve solicitar a verificação do e-mail principal antes de habilitar operações que dependam da confirmação da identidade.

**Regras de negócio relacionadas**
- [ ] **RN01:** Cada pessoa deve possuir uma única identidade principal no SIPE.
- [ ] **RN04:** O usuário pode manter um espaço individual sem possuir vínculo institucional ativo.
- [ ] **RN05:** A conta individual deve iniciar no plano gratuito, conforme as condições definidas para o MVP.

### RF03 O sistema deve permitir que usuários autenticados acessem a plataforma
- [ ] O usuário deve informar seu identificador principal e credencial de autenticação.
- [ ] O sistema deve validar as credenciais antes de conceder acesso.
- [ ] O sistema deve verificar se a conta está em situação que permita autenticação.
- [ ] Após a autenticação, o sistema deve disponibilizar os contextos e recursos autorizados para o usuário.
- [ ] O sistema não deve revelar se uma tentativa falhou por conta inexistente ou por senha incorreta.

**Regras de negócio relacionadas**
- [ ] **RN06:** Uma conta suspensa não pode autenticar-se enquanto a suspensão estiver vigente.
- [ ] **RN07:** O acesso a cada recurso depende do perfil, do vínculo e do contexto aplicáveis.

### RF04 O sistema deve permitir que usuários aceitem convites para participar de instituições
- [ ] O convite deve identificar a instituição de destino, o perfil proposto e o prazo de validade.
- [ ] O destinatário deve poder aceitar ou recusar o convite.
- [ ] Se o destinatário já possuir uma conta no SIPE, o convite deve ser associado à conta existente, sem criar uma identidade duplicada.
- [ ] Se o destinatário ainda não possuir uma conta, o sistema deve permitir o cadastro e associar o vínculo após a validação necessária.
- [ ] O sistema deve impedir o uso de convites expirados, revogados ou já consumidos.

**Regras de negócio relacionadas**
- [ ] **RN01:** Cada pessoa deve possuir uma única identidade principal no SIPE.
- [ ] **RN08:** Cada convite deve estar associado a uma instituição e a um perfil proposto.
- [ ] **RN09:** Convites expirados, revogados ou já utilizados não podem criar novos vínculos institucionais.

### RF05 O sistema deve permitir que usuários alterem seus dados de conta
- [ ] O usuário deve poder editar os dados pessoais permitidos.
- [ ] A alteração do e-mail principal deve exigir verificação do novo endereço antes de sua efetivação.
- [ ] O sistema deve informar a conclusão ou a falha da alteração.

**Regras de negócio relacionadas**
- [ ] **RN02:** O identificador principal de autenticação deve ser único no SIPE.
- [ ] **RN10:** A alteração do e-mail principal não deve criar uma nova identidade nem desvincular os dados existentes.
- [ ] **RN11:** O novo e-mail principal deve ser verificado antes de substituir o endereço principal atual.

### RF06 O sistema deve permitir que usuários mantenham um e-mail profissional por vínculo institucional
- [ ] O usuário deve poder informar um e-mail profissional para cada vínculo institucional, quando aplicável.
- [ ] O sistema deve validar o formato do e-mail profissional.
- [ ] O usuário deve poder atualizar o e-mail profissional conforme as permissões e políticas da instituição.

**Regras de negócio relacionadas**
- [ ] **RN12:** O e-mail profissional pertence ao vínculo institucional e não constitui uma nova identidade.
- [ ] **RN13:** Alterar o e-mail profissional de um vínculo não deve alterar o e-mail principal da conta.
- [ ] **RN14:** Um usuário pode possuir e-mails profissionais diferentes em vínculos institucionais distintos.

### RF07 O sistema deve permitir que usuários alterem e recuperem suas senhas
- [ ] O usuário autenticado deve poder alterar sua senha após comprovar a identidade.
- [ ] O usuário deve poder solicitar a recuperação de acesso por um canal verificado.
- [ ] Após a redefinição, o sistema deve informar que a operação foi concluída.

**Regras de negócio relacionadas**
- [ ] **RN15:** O link ou token de recuperação deve ter validade limitada e não pode ser reutilizado.
- [ ] **RN16:** Após a redefinição, o token de recuperação utilizado deve ser invalidado.

### RF08 O sistema deve permitir a gestão do estado das contas
- [ ] O administrador autorizado deve poder suspender ou reativar uma conta conforme as permissões administrativas definidas.
- [ ] O sistema deve informar o resultado da alteração de estado.
- [ ] O sistema deve permitir o encerramento da conta conforme a política de dados aprovada pelo projeto.

**Regras de negócio relacionadas**
- [ ] **RN06:** Uma conta suspensa não pode autenticar-se enquanto a suspensão estiver vigente.
- [ ] **RN17:** O estado da conta é independente do estado de cada vínculo institucional.
- [ ] **RN18:** O encerramento da conta deve respeitar a política de retenção, exportação, exclusão ou anonimização de dados.

### RF09 O sistema deve permitir a gestão dos vínculos institucionais dos usuários
- [ ] O administrador autorizado deve poder consultar os vínculos institucionais de usuários sob sua responsabilidade.
- [ ] O sistema deve permitir a criação, alteração de perfil, encerramento e consulta de vínculos conforme as permissões concedidas.
- [ ] O sistema deve apresentar a instituição e o perfil associados a cada vínculo.

**Regras de negócio relacionadas**
- [ ] **RN17:** O estado da conta é independente do estado de cada vínculo institucional.
- [ ] **RN19:** Encerrar um vínculo deve retirar as permissões daquela instituição sem encerrar automaticamente a conta individual.
- [ ] **RN20:** Encerrar um vínculo não deve retirar o acesso a outros vínculos ativos.
- [ ] **RN21:** O acesso institucional depende de vínculo ativo e de permissões adequadas.

### RF10 O sistema deve controlar o acesso aos recursos conforme o perfil e o contexto selecionado
- [ ] O sistema deve permitir somente operações autorizadas ao perfil e ao contexto ativos.
- [ ] O sistema deve negar operações para as quais o usuário não possua autorização.
- [ ] O sistema deve disponibilizar os recursos conforme o perfil institucional e as permissões do espaço individual.

**Regras de negócio relacionadas**
- [ ] **RN07:** O acesso a cada recurso depende do perfil, do vínculo e do contexto aplicáveis.
- [ ] **RN22:** As permissões institucionais e as permissões do espaço individual devem ser independentes.
- [ ] **RN23:** O plano individual pago não concede automaticamente permissões institucionais de Administrador ou Coordenador.
- [ ] **RN24:** O usuário não pode acessar dados de instituições às quais não tenha vínculo e autorização.

### RF11 O sistema deve permitir que o usuário selecione o contexto de utilização
- [ ] O usuário com espaço individual e um ou mais vínculos institucionais deve poder selecionar um dos contextos disponíveis.
- [ ] O sistema deve identificar visualmente o contexto ativo.
- [ ] A troca de contexto deve atualizar os recursos apresentados conforme as permissões correspondentes.
- [ ] O sistema deve impedir a seleção de um contexto cujo acesso tenha sido encerrado ou revogado.

**Regras de negócio relacionadas**
- [ ] **RN22:** As permissões institucionais e as permissões do espaço individual devem ser independentes.
- [ ] **RN25:** A troca de contexto não transfere automaticamente materiais ou planejamentos entre espaços.
- [ ] **RN26:** O contexto selecionado não substitui a validação de autorização para cada operação protegida.

### RF12 O sistema deve permitir que administradores visualizem planejamentos institucionais já aprovados e comentem sobre eles
- [ ] O administrador pode visualizar os planejamentos já aprovados pelo coordenador e aos quais tenha acesso autorizado.
- [ ] O administrador pode registrar comentários ou observações destinados ao coordenador.
- [ ] O sistema deve preservar a autoria e a data dos comentários.

**Regras de negócio relacionadas**
- [ ] **RN27:** O administrador não pode editar planejamentos.
- [ ] **RN28:** O administrador não pode aprovar nem reprovar planejamentos.
- [ ] **RN29:** A aprovação ou reprovação de planejamentos é responsabilidade do coordenador.
- [ ] **RN30:** A permissão de visualização do administrador limita-se aos planejamentos já aprovados e autorizados.

### RF13 O sistema deve permitir que usuários utilizem o espaço individual sem vínculo institucional
- [ ] O usuário deve poder acessar seu espaço individual sem estar associado a uma instituição.
- [ ] O usuário deve poder consultar e gerenciar os dados individuais disponibilizados pelo plano contratado.
- [ ] O sistema deve distinguir os recursos individuais dos recursos institucionais.

**Regras de negócio relacionadas**
- [ ] **RN04:** O usuário pode manter um espaço individual sem possuir vínculo institucional ativo.
- [ ] **RN22:** As permissões institucionais e as permissões do espaço individual devem ser independentes.
- [ ] **RN31:** Os dados individuais não são disponibilizados automaticamente às instituições das quais o usuário participa.

### RF14 O sistema deve permitir a aplicação dos limites do plano individual gratuito e do plano individual pago
- [ ] O sistema deve apresentar o plano individual ativo e seus limites.
- [ ] O sistema deve permitir o acesso às funcionalidades previstas para o plano contratado.
- [ ] O sistema deve informar quando uma operação não puder ser realizada por exceder um limite do plano.
- [ ] O sistema deve permitir a atualização do plano após a confirmação válida da alteração da assinatura.

**Regras de negócio relacionadas**
- [ ] **RN05:** A conta individual deve iniciar no plano gratuito, conforme as condições definidas para o MVP.
- [ ] **RN32:** O plano gratuito possui limites de armazenamento e funcionalidades definidos pela equipe.
- [ ] **RN33:** O plano pago pode oferecer maior armazenamento, gerenciamento de modelos e materiais, configuração do contexto da IA e geração de planejamentos e avaliações, conforme o escopo comercial aprovado.
- [ ] **RN34:** A mudança de plano não altera os perfis ou as permissões institucionais.
- [ ] **RN35:** A redução de plano não deve apagar automaticamente dados existentes acima do novo limite; o tratamento desses dados deve ser definido pela equipe.

### RF15 O sistema deve permitir que usuários solicitem o encerramento da conta
- [ ] O sistema deve informar ao usuário as consequências do encerramento antes da confirmação.
- [ ] O sistema deve registrar a solicitação e o resultado do processo.
- [ ] O sistema deve aplicar o procedimento de encerramento aprovado pelo projeto.

**Regras de negócio relacionadas**
- [ ] **RN18:** O encerramento da conta deve respeitar a política de retenção, exportação, exclusão ou anonimização de dados.
- [ ] **RN36:** O encerramento do espaço individual não deve excluir ou modificar indevidamente registros institucionais que precisem ser mantidos.

## INSTITUIÇÕES E SISTEMA DE ENSINO
### RF06 O sistema deve permitir o cadastro de instituições de ensino
- [ ] A instituição deve possuir nome e dados obrigatórios.
- [ ] Não devem existir instituições com o mesmo cadastro.
- [ ] Os dados informados devem ser validados.

### RF07 O sistema deve permitir a edição de instituições de ensino
- [ ] Apenas usuários autorizados podem editar instituições.
- [ ] Os dados alterados devem ser validados.
- [ ] A instituição deve estar previamente cadastrada.
- [ ] As alterações devem ser salvas no sistema.

### RF08 O sistema deve permitir a associação de instituições a um sistema educacional
- [ ] Uma instituição pode ser associada a um sistema educacional.
- [ ] A instituição deve estar previamente cadastrada.
- [ ] O sistema educacional deve estar previamente cadastrado.
- [ ] A associação deve ser registrada no sistema.

### RF09 O sistema deve permitir o cadastro de diretrizes pedagógicas
- [ ] A diretriz deve possuir nome e descrição.
- [ ] Não devem existir diretrizes duplicadas.

### RF10 O sistema deve permitir a comunicação e troca de dados com sistemas educacionais externos compatíveis
- [ ] A integração deve utilizar protocolos padrão de comunicação, como APIs REST.
- [ ] Falhas ou indisponibilidades na comunicação com sistemas externos devem ser registradas em log.
- [ ] Falhas de comunicação com sistemas externos não devem travar a execução local do SIPE.
- [ ] Falhas na integração devem ser registradas.

## ESTRUTURA ACADÊMICA
### RF11 O sistema deve permitir o cadastro de turmas
- [ ] A turma deve possuir identificação e dados obrigatórios.
- [ ] A turma deve estar vinculada a uma série.
- [ ] Não devem existir turmas duplicadas.

### RF12 O sistema deve permitir o cadastro de disciplinas
- [ ] A disciplina deve possuir nome e identificação.
- [ ] Não devem existir disciplinas duplicadas.
- [ ] A disciplina deve estar vinculada a uma série ou etapa.

### RF13 O sistema deve permitir o cadastro de séries
- [ ] A série deve possuir nome ou identificação.
- [ ] A série deve indicar seu nível de ensino.
- [ ] A série deve possuir uma ordem dentro da etapa educacional.
- [ ] A mesma série não pode ser cadastrada duas vezes na instituição.

### RF14 O sistema deve permitir a associação de professores às turmas
- [ ] O professor deve estar vinculado à instituição.
- [ ] A turma deve pertencer à mesma instituição do professor.
- [ ] Um professor pode atuar em várias turmas.
- [ ] A associação deve indicar o período letivo.

### RF15 O sistema deve permitir a associação de professores às disciplinas
- [ ] O professor deve estar cadastrado.
- [ ] A disciplina deve estar disponível na instituição.
- [ ] A associação pode ser encerrada sem excluir o professor.
- [ ] Um professor pode lecionar várias disciplinas.

## PLANEJAMENTO DE AULAS
### RF16 O sistema deve permitir a criação de planos de aula
- [ ] O plano deve possuir título.
- [ ] O plano deve indicar a duração da aula.
- [ ] O plano deve estar relacionado a uma disciplina.
- [ ] Um novo plano deve iniciar como rascunho.

### RF17 O sistema deve permitir a edição de planos de aula
- [ ] O professor pode alterar o conteúdo do plano.
- [ ] O professor pode modificar a duração da aula.
- [ ] O professor pode incluir novos objetivos.
- [ ] A edição não deve criar um novo plano.

### RF18 O sistema deve permitir a exclusão de planos de aula
- [ ] O sistema deve solicitar confirmação antes da exclusão.
- [ ] Planos vinculados a registros importantes podem ter a exclusão impedida.
- [ ] A exclusão deve remover o plano da listagem principal.
- [ ] Um plano excluído não deve aparecer nas sugestões futuras.

### RF19 O sistema deve permitir a duplicação de planos de aula
- [ ] A duplicação deve copiar as informações do plano original.
- [ ] O plano duplicado pode receber uma nova turma.
- [ ] O novo plano deve possuir identificação própria.
- [ ] O plano original não pode ser modificado durante a duplicação.

### RF20 O sistema deve permitir a associação de conteúdos ao plano de aula
- [ ] Um plano pode possuir mais de um conteúdo.
- [ ] Os conteúdos devem estar relacionados à disciplina.
- [ ] O professor pode remover conteúdos associados.
- [ ] A ordem dos conteúdos pode ser definida pelo professor.

### RF21 O sistema deve permitir a associação de objetivos ao plano de aula
- [ ] Um plano pode possuir diversos objetivos.
- [ ] Os objetivos devem estar relacionados à aula.
- [ ] O professor pode alterar a ordem dos objetivos.
- [ ] Objetivos podem ser removidos sem excluir o plano.

### RF22 O sistema deve permitir o anexo de materiais ao plano de aula
- [ ] O professor pode anexar mais de um material.
- [ ] O material deve permanecer disponível junto ao plano.
- [ ] Cada arquivo deve possuir um nome identificável.
- [ ] O professor pode substituir um material anexado.

## INTELIGÊNCIA ARTIFICIAL
### RF23 O sistema deve sugerir conteúdos automaticamente
- [ ] As sugestões devem considerar a disciplina selecionada.
- [ ] O sistema pode considerar conteúdos ainda não utilizados.
- [ ] Os conteúdos podem ser apresentados por ordem de relevância.
- [ ] O professor deve visualizar a justificativa da sugestão quando disponível.

### RF24 O sistema deve sugerir estratégias de aula automaticamente
- [ ] As estratégias devem considerar o conteúdo planejado.
- [ ] O sistema pode considerar características da turma.
- [ ] Mais de uma estratégia pode ser sugerida.
- [ ] As sugestões devem apresentar uma breve descrição.

### RF25 O sistema deve permitir a aceitação de sugestões pelo usuário
- [ ] O usuário pode aceitar uma sugestão individualmente.
- [ ] O usuário pode aceitar várias sugestões.
- [ ] A sugestão aceita deve aparecer no planejamento correspondente.
- [ ] O usuário pode editar a sugestão após aceitá-la.

### RF26 O sistema deve permitir a rejeição de sugestões pelo usuário
- [ ] O usuário pode rejeitar uma sugestão individualmente.
- [ ] Uma sugestão rejeitada não deve entrar no planejamento.
- [ ] O usuário pode rejeitar várias sugestões.
- [ ] Sugestões rejeitadas podem ser substituídas por novas opções.

### RF27 O sistema deve adaptar sugestões com base no histórico de uso
- [ ] O sistema deve considerar escolhas anteriores do usuário.
- [ ] Sugestões frequentemente aceitas podem receber maior prioridade.
- [ ] Sugestões frequentemente rejeitadas podem receber menor prioridade.
- [ ] O histórico deve ser associado ao perfil do usuário.

## ESTRATÉGIAS PEDAGÓGICAS
### RF28 O sistema deve permitir o cadastro de estratégias de ensino
- [ ] A estratégia deve possuir nome.
- [ ] A estratégia pode indicar o público recomendado.
- [ ] A estratégia deve possuir descrição.
- [ ] A estratégia pode possuir uma categoria pedagógica.

### RF29 O sistema deve permitir a associação de estratégias ao plano de aula
- [ ] Um plano pode utilizar várias estratégias.
- [ ] O professor pode definir a ordem das estratégias.
- [ ] A estratégia deve estar cadastrada previamente.
- [ ] Uma estratégia pode ser utilizada em diferentes planos.

## AVALIAÇÕES
### RF30 O sistema deve permitir a criação de avaliações
- [ ] A avaliação deve possuir título.
- [ ] A avaliação deve indicar a disciplina.
- [ ] A avaliação deve possuir uma data prevista.
- [ ] A avaliação pode conter diferentes tipos de questões.

### RF31 O sistema deve permitir a edição de avaliações
- [ ] O título da avaliação pode ser alterado.
- [ ] As questões podem ser modificadas.
- [ ] A data prevista pode ser atualizada.
- [ ] Alterações não devem apagar questões não modificadas.

### RF32 O sistema deve permitir a exclusão de avaliações
- [ ] O sistema deve solicitar confirmação da exclusão.
- [ ] Avaliações já realizadas devem ter sua exclusão restringida.
- [ ] A avaliação excluída não deve aparecer no cronograma.
- [ ] Questões vinculadas exclusivamente à avaliação devem deixar de ser utilizadas nela.

### RF33 O sistema deve sugerir questões automaticamente
- [ ] As questões devem considerar o conteúdo selecionado.
- [ ] O sistema pode variar o nível de dificuldade.
- [ ] O professor pode escolher entre diferentes questões.
- [ ] Questões sugeridas devem possuir indicação do conteúdo relacionado.

### RF34 O sistema deve permitir a associação de avaliações ao cronograma
- [ ] A avaliação deve possuir uma data definida.
- [ ] A avaliação deve ser vinculada à turma correspondente.
- [ ] O cronograma deve exibir a avaliação na data escolhida.
- [ ] Alterações na data devem atualizar o cronograma.

## CRONOGRAMA
### RF35 O sistema deve permitir o cadastro de cronogramas
- [ ] O cronograma deve possuir período letivo.
- [ ] O cronograma deve estar vinculado a uma turma.
- [ ] Deve ser possível definir uma data inicial e final.
- [ ] Um cronograma pode conter várias atividades.

### RF36 O sistema deve permitir a associação de conteúdos ao cronograma
- [ ] Cada conteúdo deve possuir uma data planejada.
- [ ] Um conteúdo pode ocupar mais de uma aula.
- [ ] O conteúdo deve estar relacionado à disciplina.
- [ ] O professor pode alterar sua posição no cronograma.

### RF37 O sistema deve permitir a visualização do cronograma por turma
- [ ] As atividades devem aparecer em ordem cronológica.
- [ ] O usuário pode selecionar uma turma para consulta.
- [ ] O usuário pode selecionar um período para visualização.
- [ ] O cronograma deve mostrar as disciplinas envolvidas.

### RF38 O sistema deve permitir a visualização do cronograma por disciplina
- [ ] O usuário pode selecionar uma disciplina.
- [ ] Os conteúdos devem aparecer nas respectivas datas.
- [ ] Devem ser exibidas as turmas relacionadas à disciplina.
- [ ] O usuário pode consultar diferentes períodos letivos.

~~## REPOSIÇÃO DE AULAS~~
### RF39 O sistema deve permitir o registro de faltas de professores
- [ ] A falta deve indicar o professor ausente.
- [ ] A data da falta deve ser informada.
- [ ] A turma afetada deve ser identificada.
- [ ] O motivo da falta pode ser registrado.

### RF40 O sistema deve permitir o registro de atrasos de professores
- [ ] O atraso deve indicar o professor.
- [ ] O horário de chegada deve ser informado.
- [ ] A turma afetada deve ser identificada.
- [ ] A duração do atraso pode ser registrada.

### RF41 O sistema deve permitir o registro de eventos excepcionais
- [ ] O evento deve possuir uma descrição.
- [ ] A data do evento deve ser informada.
- [ ] A turma afetada deve ser identificada.
- [ ] O evento pode possuir uma justificativa.

### RF42 O sistema deve sugerir datas para reposição de aulas
- [ ] O sistema deve verificar horários disponíveis.
- [ ] Datas com outras atividades devem ser evitadas.
- [ ] O sistema deve considerar o calendário escolar.
- [ ] As opções devem ser apresentadas para escolha do usuário.

### RF43 O sistema deve atualizar o planejamento após reposição
- [ ] A nova data deve substituir a data planejada da aula.
- [ ] O cronograma deve refletir a reposição.
- [ ] O conteúdo pendente deve permanecer vinculado à aula.
- [ ] A reposição deve alterar o status da aula correspondente.

## CHATBOT
### RF44 O sistema deve disponibilizar um chatbot integrado
- [ ] O chatbot deve estar disponível dentro do sistema.
- [ ] O usuário deve iniciar uma conversa pelo campo de mensagens.
- [ ] O chatbot deve manter o contexto da conversa.
- [ ] A conversa deve poder ser encerrada pelo usuário.

### RF45 O sistema deve responder dúvidas sobre uso do sistema
- [ ] O chatbot deve explicar funcionalidades disponíveis.
- [ ] O chatbot deve orientar sobre procedimentos de uso.
- [ ] As respostas devem considerar o perfil do usuário.
- [ ] O chatbot deve indicar quando uma solicitação não for suportada.

### RF46 O sistema deve auxiliar na criação de planejamentos
- [ ] O professor pode informar o tema da aula.
- [ ] O chatbot pode sugerir objetivos.
- [ ] O chatbot pode sugerir conteúdos relacionados.
- [ ] O professor deve decidir quais sugestões serão utilizadas.

### RF47 O sistema deve sugerir atividades pedagógicas
- [ ] As atividades devem estar relacionadas ao conteúdo.
- [ ] O sistema pode sugerir atividades individuais ou coletivas.
- [ ] Cada atividade deve possuir uma breve descrição.
- [ ] O professor pode adaptar a atividade sugerida.

## RELATÓRIOS
### RF48 O sistema deve gerar relatórios de planejamento
- [ ] O relatório deve apresentar os planos selecionados.
- [ ] Deve ser possível filtrar por professor.
- [ ] Deve ser possível filtrar por período.
- [ ] O relatório deve apresentar o status dos planos.

### RF49 O sistema deve gerar relatórios de progresso de conteúdo
- [ ] O relatório deve indicar conteúdos concluídos.
- [ ] Deve destacar conteúdos pendentes.
- [ ] Deve permitir comparação entre períodos.
- [ ] Deve apresentar o percentual de progresso.

### RF50 O sistema deve gerar indicadores de desempenho
- [ ] Os indicadores devem apresentar valores mensuráveis.
- [ ] Deve ser possível consultar o desempenho por turma.
- [ ] Deve ser possível consultar o desempenho por disciplina.
- [ ] Os resultados podem ser apresentados por gráficos.

## NOTIFICAÇÕES
### RF51 O sistema deve enviar notificações de prazos
- [ ] O sistema deve identificar tarefas próximas do vencimento.
- [ ] A notificação deve apresentar a data limite.
- [ ] O usuário deve poder visualizar a tarefa relacionada.
- [ ] O sistema pode enviar lembretes antecipados.

### RF52 O sistema deve enviar notificações das avaliações
- [ ] A notificação deve informar a disciplina.
- [ ] A notificação deve informar a data da avaliação.
- [ ] O usuário deve poder acessar a avaliação relacionada.
- [ ] O sistema pode enviar lembretes antes da avaliação.

### RF53 O sistema deve enviar notificações de reposição de aula/falta
- [ ] A notificação deve identificar a aula afetada.
- [ ] A data da reposição deve ser apresentada quando definida.
- [ ] O professor envolvido deve receber a informação.
- [ ] Alterações na reposição devem gerar nova notificação.

## ACESSO
### RF54 O sistema deve permitir acesso via navegador web
- [ ] O sistema deve funcionar em navegadores compatíveis.
- [ ] A interface deve se adaptar ao tamanho da tela.
- [ ]  sistema deve encerrar sessões expiradas.

~~RF55 O sistema deve permitir acesso via aplicativo móvel~~
- [ ] O aplicativo deve sincronizar dados com o sistema.
- [ ] As funcionalidades disponíveis devem respeitar o perfil.
- [ ] O aplicativo deve permitir o recebimento de notificações.

## REGISTRO DE PLANEJAMENTOS
### RF56 O sistema deve permitir o registro de planejamentos em uma aba específica
- [ ] A aba deve reunir os planejamentos do professor.
- [ ] Deve ser possível iniciar um novo planejamento pela aba.
- [ ] Os planejamentos devem aparecer em ordem definida.
- [ ] A aba deve apresentar o status de cada planejamento.

### RF57 O sistema deve permitir o registro da data de entrega do planejamento
- [ ] A data deve corresponder ao momento efetivo do envio.
- [ ] O professor não deve alterar a data após o envio.
- [ ] A data deve ser apresentada no planejamento.
- [ ] Reenvios devem possuir sua própria data.

### RF58 O sistema deve permitir o registro do horário de entrega do planejamento
- [ ] O horário deve ser apresentado junto à data.
- [ ] O horário deve corresponder ao momento do envio.
- [ ] O professor não deve alterar o horário registrado.
- [ ] Reenvios devem possuir seu próprio horário

### RF59 O sistema deve permitir o registro da disciplina no planejamento
- [ ] A disciplina deve ser escolhida durante o cadastro.
- [ ] A disciplina deve estar disponível para o professor.
- [ ] A disciplina selecionada deve aparecer no planejamento.
- [ ] A alteração da disciplina pode exigir novo envio.

### RF60 O sistema deve permitir o registro da turma no planejamento
- [ ] A turma deve ser escolhida durante o cadastro.
- [ ] Um planejamento deve possuir uma turma principal.
- [ ] A turma deve estar vinculada ao professor.
- [ ] A turma selecionada deve aparecer no planejamento.

### RF61 O sistema deve permitir a visualização dos planejamentos cadastrados
- [ ] Os planejamentos devem ser exibidos em uma lista.
- [ ] O usuário pode filtrar os planejamentos por status.
- [ ] A lista deve permitir busca por identificação.
- [ ] O usuário pode abrir um planejamento para consultar seus detalhes.

### RF62 O sistema deve atribuir e exibir o status atual de cada plano de aula(ex: Rascunho, Enviado, Ajuste Necessário, Aprovado)
- [ ] Todo plano deve possuir um status atual.
- [ ] O status inicial deve ser "Rascunho".
- [ ] O envio deve alterar o status para "Enviado".
- [ ] A Coordenação pode alterar o status para "Ajuste Necessário" ou "Aprovado".

### RF63 O sistema deve permitir que o perfil de Coordenação insira comentários e apontamentos técnicos em planejamentos com status "Enviado"
- [ ] Os comentários devem estar vinculados ao planejamento analisado.
- [ ] A Coordenação pode indicar pontos que precisam de alteração.
- [ ] Um planejamento pode possuir vários apontamentos.
- [ ] A Coordenação pode indicar pontos que precisam de alteração.

### RF 64 O sistema deve notificar o professor automaticamente quando um planejamento receber o status "Ajuste Necessário" da coordenação
- [ ] A notificação deve ser gerada após a alteração do status.
- [ ] A mensagem deve indicar que existem ajustes pendentes.
- [ ] O professor deve receber o aviso em seu canal cadastrado.
- [ ] O professor deve poder acessar o planejamento pela notificação.

### RF65 O sistema deve permitir que a IA realize perguntas estratégicas ao professor para identificar causas de baixo desempenho ou dispersão da turma durante a edição de um plano
- [ ] A IA deve analisar o conteúdo do planejamento.
- [ ] As perguntas devem abordar possíveis dificuldades da turma.
- [ ] O professor deve poder responder ou ignorar uma pergunta.
- [ ] As respostas podem gerar recomendações para o planejamento.

### RF66 O sistema deve permitir que o professor reenvie um plano editado, mantendo o histórico de versões e feedbacks anteriores
- [ ] O professor deve poder editar um plano marcado para ajuste.
- [ ] O reenvio deve gerar uma nova versão.
- [ ] As versões anteriores devem permanecer disponíveis.
- [ ] Os feedbacks da Coordenação devem permanecer vinculados às versões anteriores.