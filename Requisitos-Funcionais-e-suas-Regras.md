## AUTENTICAÇÃO E GESTÃO DE ACESSOS
### RF01 — Gerenciar contas de acesso

O sistema deve permitir que administradores autorizados criem e gerenciem contas de acesso para usuários vinculados à instituição sob sua responsabilidade.

**Regras ou critérios de aceitação:**
- A criação deve registrar a identidade do usuário e o vínculo institucional correspondente.
- O sistema deve validar os campos obrigatórios e a unicidade do identificador principal de autenticação.
- O administrador só pode gerenciar usuários dentro do escopo institucional autorizado.
- O sistema deve informar o resultado da operação sem expor dados pessoais desnecessários.
- Criar um vínculo para uma pessoa que já possui conta não deve gerar uma segunda identidade.

### RF02 — Permitir cadastro individual

O sistema deve permitir que professores criem uma conta para utilizar a modalidade individual sem depender de vínculo prévio com uma instituição.

**Regras ou critérios de aceitação:**
- O cadastro deve validar os campos obrigatórios e a unicidade do identificador principal de autenticação.
- O processo deve incluir a confirmação do e-mail conforme a política de ativação definida.
- O usuário deve definir sua própria senha.
- A conta individual não deve conceder permissões administrativas sobre instituições ou outros usuários.
- A conta deve poder receber vínculos institucionais posteriormente, sem duplicação da identidade.

### RF03 — Autenticar usuários

O sistema deve permitir que usuários elegíveis iniciem uma sessão mediante apresentação de credenciais válidas.

**Regras ou critérios de aceitação:**
- A autenticação deve validar as credenciais e o estado da conta.
- Contas pendentes de ativação, suspensas ou desativadas não devem acessar funcionalidades protegidas.
- Mensagens de erro não devem revelar desnecessariamente se uma conta existe.
- Após a autenticação, o sistema deve disponibilizar somente os contextos aos quais o usuário tem acesso.
- A autenticação identifica o usuário, mas não concede acesso automático a todas as instituições ou dados associados à plataforma.

### RF04 — Ativar contas por convite

O sistema deve permitir que contas institucionais sejam ativadas por meio de convite seguro enviado ao endereço de e-mail indicado para o usuário.

**Regras ou critérios de aceitação:**
- O convite deve estar associado ao destinatário e à instituição correspondente.
- O convite deve possuir validade limitada e ser utilizável uma única vez.
- O usuário deve definir sua própria senha durante a ativação, quando esse for o método adotado.
- Convites expirados ou já utilizados devem ser recusados.
- Um administrador autorizado deve poder solicitar um novo convite.
- O sistema não deve enviar senhas em texto puro por e-mail.
- Se o destinatário já possuir conta, deve poder autenticar-se com a identidade existente e aceitar o vínculo institucional.

### RF05 — Atualizar dados cadastrais

O sistema deve permitir que o usuário consulte e atualize os dados cadastrais que estiver autorizado a modificar.

**Regras ou critérios de aceitação:**
- O sistema deve validar os campos obrigatórios e os formatos informados.
- A alteração do e-mail principal de autenticação deve exigir confirmação do novo endereço antes de sua efetivação.
- O novo endereço deve atender às regras de unicidade aplicáveis ao identificador principal.
- A atualização não deve criar outra identidade nem desvincular planejamentos, materiais, uploads, modelos, históricos ou vínculos existentes.
- Operações sensíveis podem exigir nova autenticação.
- O sistema deve comunicar a alteração ao endereço anterior quando tecnicamente possível e conforme a política de segurança.
- O sistema pode manter um e-mail profissional associado a um vínculo institucional, sem exigir que ele substitua o e-mail principal da conta.

### RF06 — Alterar senha

O sistema deve permitir que o usuário autenticado altere sua senha mediante validação dos requisitos de segurança definidos para a plataforma.

**Regras ou critérios de aceitação:**
- A operação deve exigir verificação da identidade conforme a política de segurança.
- A senha deve ser armazenada de forma segura.
- Após a alteração, o sistema deve aplicar a política definida para revogação das demais sessões.
- O sistema deve notificar o usuário por um canal apropriado, quando aplicável.

### RF07 — Recuperar acesso

O sistema deve permitir que o usuário recupere o acesso à conta por meio de um fluxo seguro de redefinição de senha.

**Regras ou critérios de aceitação:**
- O processo deve utilizar um token temporário, de uso único e validade limitada.
- O token deve ser invalidado após o uso ou a expiração.
- O processo não deve revelar desnecessariamente se o endereço informado está cadastrado.
- Após a redefinição, o sistema deve aplicar a política de invalidação das sessões existentes.
- A recuperação não deve criar uma nova identidade nem alterar os vínculos ou dados associados à conta.

### RF08 — Gerenciar o estado das contas

O sistema deve permitir que administradores autorizados alterem o estado de acesso das contas sob sua responsabilidade, conforme as permissões definidas.

**Regras ou critérios de aceitação:**
- O sistema deve distinguir, no mínimo, conta pendente de ativação, conta ativa e conta sem acesso.
- A suspensão ou desativação deve impedir novas autenticações e acionar os mecanismos previstos para revogação de sessões.
- A alteração deve ser registrada para auditoria.
- A reativação deve depender de autorização adequada.
- A desativação não deve excluir automaticamente planejamentos, materiais, uploads, modelos, avaliações, feedbacks ou outros registros históricos.

### RF09 — Gerenciar vínculos institucionais

O sistema deve permitir que administradores autorizados criem, consultem, alterem e encerrem vínculos entre usuários e a instituição sob sua responsabilidade.

**Regras ou critérios de aceitação:**
- O vínculo deve registrar instituição, usuário, papel, estado e escopo de atuação.
- O encerramento deve impedir novas operações no contexto institucional encerrado.
- O encerramento não deve desativar automaticamente a identidade, outros vínculos válidos ou o espaço individual.
- As alterações relevantes devem preservar histórico para auditoria.
- O vínculo pode conter um e-mail profissional próprio da instituição, distinto do e-mail principal.
- O vínculo institucional não deve transferir automaticamente à instituição a propriedade de materiais e planejamentos pessoais do usuário.

### RF10 — Aplicar permissões de acesso

O sistema deve verificar as permissões do usuário antes de executar operações protegidas.

**Regras ou critérios de aceitação:**
- A autorização deve considerar papel, contexto, estado do vínculo e escopo do recurso.
- O sistema deve impedir operações não autorizadas mesmo quando solicitadas diretamente ao servidor.
- A autorização deve ser aplicada a consultas, alterações, exclusões, exportações e downloads.
- A interface deve apresentar funcionalidades compatíveis com as permissões do contexto ativo.
- O perfil Professor não concede acesso automático a dados de outros usuários ou instituições.
- A permissão administrativa deve se limitar à instituição ou ao espaço expressamente autorizado.

### RF11 — Gerenciar sessões de acesso

O sistema deve permitir que usuários encerrem suas sessões e deve revogar ou restringir sessões quando eventos de segurança ou mudanças de autorização assim exigirem.

**Regras ou critérios de aceitação:**
- O usuário deve poder encerrar sua própria sessão.
- A suspensão da conta deve impedir a continuidade do acesso conforme a política de segurança.
- O encerramento de um vínculo deve impedir o uso da sessão para acessar o contexto institucional encerrado.
- Sessões ou tokens revogados não devem continuar autorizando operações protegidas.
- A política deve considerar alterações de senha, alterações relevantes de e-mail e outras operações sensíveis.

### RF12 — Registrar eventos de segurança e administração

O sistema deve registrar eventos relevantes de autenticação, alteração de credenciais, mudanças de estado de contas e gestão de vínculos institucionais.

**Regras ou critérios de aceitação:**
- Os registros devem conter informações necessárias à rastreabilidade, incluindo data e hora, resultado e responsável quando aplicável.
- O acesso aos registros deve ser restrito.
- Senhas, tokens completos e segredos de autenticação não devem ser registrados.
- Os registros devem permitir analisar alterações administrativas relevantes.

### RF13 — Gerenciar o espaço individual

O sistema deve permitir que o usuário gerencie os dados, planejamentos, materiais, uploads e modelos associados ao próprio espaço individual.

**Regras ou critérios de aceitação:**
- Os recursos devem estar associados ao espaço individual correspondente.
- O usuário não deve acessar recursos pertencentes a outros espaços individuais.
- As permissões individuais não devem ser interpretadas como permissões administrativas institucionais.
- A troca do e-mail principal não deve quebrar a associação dos recursos à identidade do usuário.
- Eventuais limites de uso ou armazenamento só devem ser aplicados após definição e aprovação das regras da modalidade.

### RF14 — Selecionar contexto de utilização

O sistema deve permitir que usuários com mais de um contexto autorizado selecionem o contexto em que desejam atuar.

**Regras ou critérios de aceitação:**
- A seleção deve apresentar somente o espaço individual e os vínculos institucionais aos quais o usuário possui acesso.
- A troca de contexto não deve ampliar as permissões concedidas.
- Consultas e operações devem ser limitadas ao contexto ativo.
- A mudança de contexto deve ser validada pelo servidor.
- O usuário deve poder alternar entre contextos autorizados sem criar contas duplicadas.

### RF15 — Encerrar conta individual

O sistema deve permitir que o usuário solicite o encerramento de sua conta individual conforme as condições de confirmação, retenção e exclusão de dados definidas para a plataforma.

**Regras ou critérios de aceitação:**
- A operação deve exigir confirmação de identidade adequada.
- O sistema deve informar as consequências do encerramento.
- A exclusão, anonimização e retenção devem respeitar a política aplicável e os requisitos legais.
- Vínculos institucionais devem ser tratados separadamente, sem encerramento automático indevido.
- O sistema deve esclarecer o tratamento dos materiais e planejamentos individuais antes da confirmação final.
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