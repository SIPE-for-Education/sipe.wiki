# REQUISITOS FUNCIONAIS E REGRAS DE NEGÓCIO — SIPE

> Escopo deste documento: requisitos funcionais (RFs) e regras de negócio (RNs). Requisitos não funcionais não são revisados nesta versão.
>
> Os identificadores RF são únicos em todo o documento. Reposição de aulas e aplicativo móvel estão fora do MVP. O plano gratuito faz parte do MVP; a estrutura para o plano pago será preparada, mas a cobrança ficará para uma etapa posterior.

## AUTENTICAÇÃO E GESTÃO DE ACESSOS

### RF01 O sistema deve permitir que administradores criem contas para usuários vinculados a uma instituição
- [ ] Um administrador autorizado deve poder cadastrar diretamente uma conta para um usuário.
- [ ] O cadastro deve coletar e validar os dados obrigatórios.
- [ ] O usuário deve ser associado a uma identidade existente ou a uma nova identidade criada no processo, evitando duplicidade.
- [ ] O administrador deve selecionar um perfil institucional permitido: Administrador, Coordenador ou Professor.
- [ ] O sistema deve informar se a operação foi concluída.

**RN01 — Identidade única:** Cada pessoa deve possuir uma única identidade principal no SIPE, mesmo que utilize o espaço individual e participe de várias instituições.

**RN02 — Identificador principal:** O identificador principal de autenticação deve ser único no SIPE.

**RN03 — Separação entre conta e vínculo:** A conta da pessoa e seus vínculos institucionais são registros distintos.

### RF02 O sistema deve permitir o cadastro individual de usuários
- [ ] O usuário deve poder criar uma conta sem vínculo institucional.
- [ ] O cadastro deve solicitar apenas os dados necessários para criar a conta.
- [ ] O sistema deve permitir a verificação do e-mail principal.

**RN04 — Espaço individual:** O usuário pode utilizar o espaço individual sem possuir vínculo institucional ativo.

**RN05 — Plano inicial:** A conta individual deve iniciar no plano gratuito, conforme o escopo aprovado para o MVP.

### RF03 O sistema deve permitir a autenticação de usuários
- [ ] O usuário deve informar seu identificador principal e sua credencial.
- [ ] O sistema deve validar as credenciais antes de conceder acesso.
- [ ] O sistema deve impedir a autenticação de contas suspensas ou encerradas.
- [ ] Após a autenticação, o sistema deve disponibilizar os contextos aos quais o usuário tem acesso.
- [ ] Em caso de falha, a mensagem não deve revelar se a conta existe.

**RN06 — Conta suspensa:** Uma conta suspensa não pode autenticar-se enquanto a suspensão estiver vigente.

### RF04 O sistema deve permitir que administradores enviem convites para ingresso em instituições
- [ ] Um administrador autorizado deve poder enviar um convite a um usuário.
- [ ] O convite deve identificar a instituição, o perfil proposto e o prazo de validade.
- [ ] O destinatário deve poder aceitar ou recusar o convite.
- [ ] Se o destinatário já possuir conta, o convite deve ser associado a ela, sem criar outra identidade.
- [ ] Se o destinatário ainda não possuir conta, deve poder criá-la e, após a validação necessária, aceitar o convite.
- [ ] O sistema deve impedir o uso de convites expirados, revogados ou já utilizados.

**RN07 — Convite institucional:** Cada convite pertence a uma instituição e propõe um perfil específico; convite inválido ou já utilizado não pode criar vínculo. O convite é uma alternativa ao cadastro direto realizado pelo administrador.

### RF05 O sistema deve permitir que usuários alterem seus dados de conta
- [ ] O usuário deve poder alterar os dados pessoais editáveis.
- [ ] A alteração do e-mail principal deve exigir a verificação do novo endereço.
- [ ] O sistema deve informar o resultado da alteração.

**RN08 — Preservação da identidade:** Alterar o e-mail principal não deve criar uma nova conta nem desvincular planejamentos, materiais, avaliações ou outros dados existentes.

### RF06 O sistema deve permitir o registro de um e-mail profissional por vínculo institucional
- [ ] O usuário deve poder informar e atualizar um e-mail profissional para cada vínculo, quando aplicável.
- [ ] O sistema deve validar o formato do e-mail informado.

**RN09 — E-mail por vínculo:** O e-mail profissional pertence ao vínculo institucional e não substitui automaticamente o identificador principal da conta. O mesmo usuário pode ter e-mails profissionais diferentes em instituições distintas.

### RF07 O sistema deve permitir que usuários alterem e recuperem suas senhas
- [ ] O usuário autenticado deve poder alterar a senha após comprovar sua identidade.
- [ ] O usuário deve poder solicitar a recuperação de acesso por um canal verificado.
- [ ] O sistema deve informar a conclusão da redefinição.

**RN10 — Recuperação segura:** O mecanismo de recuperação deve ter validade limitada e uso único; após a redefinição, o token utilizado deve ser invalidado.

### RF08 O sistema deve permitir a suspensão, reativação e solicitação de encerramento de contas
- [ ] Um administrador autorizado deve poder suspender e reativar contas conforme suas permissões.
- [ ] O usuário deve poder solicitar o encerramento da própria conta.
- [ ] Antes da confirmação do encerramento, o sistema deve informar suas consequências.
- [ ] O sistema deve informar o resultado das operações.

**RN11 — Estados da conta:** Os estados iniciais propostos são Ativa, Suspensa e Encerrada. A equipe deve confirmar se cada estado corresponde a um comportamento distinto.

**RN12 — Encerramento e dados:** O encerramento deve respeitar a política aprovada de retenção, exportação, exclusão e anonimização de dados, sem remover indevidamente registros institucionais que precisem ser mantidos.

### RF09 O sistema deve permitir a gestão dos vínculos institucionais dos usuários
- [ ] Usuários autorizados devem poder consultar os vínculos institucionais sob sua responsabilidade.
- [ ] Usuários autorizados devem poder criar vínculos, alterar o perfil institucional e encerrar vínculos.
- [ ] O sistema deve apresentar a instituição, o perfil e o estado de cada vínculo.

**RN13 — Estados do vínculo:** Os estados iniciais propostos são Pendente, Ativo e Encerrado. A equipe deve confirmar se são suficientes e se cada um representa um comportamento distinto.

**RN14 — Independência dos vínculos:** O encerramento de um vínculo retira as permissões daquela instituição, mas não encerra automaticamente a conta nem afeta outros vínculos ativos.

### RF10 O sistema deve controlar o acesso aos recursos conforme as permissões do usuário
- [ ] O sistema deve permitir apenas as operações autorizadas ao perfil e ao contexto em uso.
- [ ] O sistema deve negar operações não autorizadas.
- [ ] O usuário deve acessar dados institucionais somente quando possuir vínculo e permissão para isso.

**RN15 — Escopo de acesso:** As permissões institucionais e as permissões do espaço individual são independentes. O plano individual pago não concede automaticamente perfil institucional de Administrador ou Coordenador.

### RF11 O sistema deve permitir que o usuário selecione seu contexto de trabalho
- [ ] Usuários com espaço individual e/ou vínculos institucionais devem poder selecionar um contexto disponível.
- [ ] O sistema deve indicar o contexto ativo.
- [ ] A troca de contexto deve atualizar os recursos apresentados.
- [ ] O sistema deve impedir o acesso a contextos cujo vínculo tenha sido encerrado ou cuja permissão tenha sido revogada.

**RN16 — Separação de contextos:** A troca de contexto não transfere automaticamente materiais ou planejamentos entre o espaço individual e o institucional, nem entre instituições diferentes.

### RF12 O sistema deve permitir que administradores visualizem planejamentos institucionais aprovados e comentem sobre eles
- [ ] O administrador pode visualizar planejamentos já aprovados pelo coordenador aos quais tenha acesso autorizado.
- [ ] O administrador pode registrar comentários ou observações destinados ao coordenador.
- [ ] Os comentários do administrador devem ser visíveis somente ao próprio administrador e ao coordenador.
- [ ] O sistema deve registrar a autoria e a data dos comentários.

**RN17 — Limites e visibilidade dos comentários do administrador:** O administrador não pode editar, aprovar ou reprovar planejamentos. A aprovação e a reprovação são responsabilidades do Coordenador. Os comentários registrados pelo administrador são visíveis apenas ao administrador autor e ao coordenador, não ao professor responsável pelo planejamento.

### RF13 O sistema deve disponibilizar funcionalidades conforme o plano individual do usuário
- [ ] No MVP, o sistema deve disponibilizar o plano gratuito e aplicar seus limites definidos.
- [ ] A estrutura do sistema deve permitir a inclusão futura de um plano pago, sem exigir cobrança ou processamento de pagamentos no MVP.
- [ ] O sistema deve informar quando uma operação não puder ser realizada por exceder um limite do plano vigente.
- [ ] A cobrança, a assinatura paga e a integração com meios de pagamento ficam fora do MVP.

**RN18 — Planos individuais no MVP:** O plano gratuito será disponibilizado no MVP. A estrutura de planos deve ser preparada para permitir a inclusão futura de um plano pago, que poderá oferecer maior armazenamento, gerenciamento de modelos e materiais, configuração do contexto da IA e geração de planejamentos e avaliações, conforme escopo comercial a definir. A cobrança não faz parte do MVP.

**RN19 — Mudança futura de plano:** A inclusão futura de planos pagos não deve alterar os perfis institucionais. Quando houver mudança ou redução de plano, o sistema não deve apagar automaticamente dados que excedam o novo limite; o tratamento desses dados deverá ser definido antes da implantação dessa funcionalidade.

## INSTITUIÇÕES E SISTEMA DE ENSINO

### RF14 O sistema deve permitir o cadastro de instituições de ensino
- [ ] O cadastro deve conter nome e demais dados obrigatórios definidos pelo SIPE.
- [ ] O sistema deve validar os dados informados.
- [ ] O sistema deve impedir cadastros duplicados conforme os atributos definidos para identificar uma instituição.

**RN21 — Regra de negócio do RF14:** A instituição deve possuir um identificador próprio no SIPE. Os critérios exatos para detectar duplicidade devem ser definidos antes da implementação.
### RF15 O sistema deve permitir a edição dos dados de uma instituição
- [ ] Somente usuários autorizados podem editar os dados institucionais.
- [ ] A instituição deve estar previamente cadastrada.
- [ ] Os dados alterados devem ser validados e salvos.

**RN22 — Regra de negócio do RF15:** Somente usuários com permissão administrativa na instituição podem alterar seus dados cadastrais. Alterações não devem modificar planejamentos ou vínculos associados à instituição.
### RF16 O sistema deve permitir a associação de uma instituição a um sistema educacional
- [ ] A instituição e o sistema educacional devem estar previamente cadastrados.
- [ ] O sistema deve registrar a associação.
- [ ] O sistema deve impedir associações com registros inexistentes.

**RN23 — Regra de negócio do RF16:** Uma associação só pode ser criada quando a instituição e o sistema educacional estiverem ativos e disponíveis para associação. A remoção ou desativação da associação não deve excluir os registros de nenhuma das partes.
### RF17 O sistema deve permitir o cadastro de diretrizes pedagógicas
- [ ] Cada diretriz deve possuir nome e descrição.
- [ ] O sistema deve impedir diretrizes duplicadas conforme os critérios de identificação definidos.

**RN24 — Regra de negócio do RF17:** Cada diretriz pedagógica deve ser identificável dentro do escopo em que será utilizada. A diretriz só pode ser aplicada a instituições ou contextos aos quais esteja vinculada.
### RF18 O sistema deve permitir a troca de dados com sistemas educacionais externos compatíveis
- [ ] O sistema deve permitir a troca de dados prevista para cada integração configurada.
- [ ] O usuário deve ser informado quando uma operação de integração não puder ser concluída.

**RN25 — Regra de negócio do RF18:** A troca de dados deve se limitar aos sistemas, dados e operações previamente configurados e autorizados. Uma falha externa não deve ser interpretada como confirmação de que a operação foi concluída.
## ESTRUTURA ACADÊMICA

### RF19 O sistema deve permitir o cadastro de turmas
- [ ] A turma deve possuir identificação e os dados obrigatórios definidos pela instituição.
- [ ] A turma deve estar vinculada a uma série ou etapa acadêmica.
- [ ] O sistema deve impedir duplicidade de turma dentro do escopo institucional e do período letivo aplicável.

**RN26 — Regra de negócio do RF19:** A turma deve pertencer a uma única instituição e a um período letivo definido. A identificação de turma deve ser única dentro do escopo institucional e do período correspondente.
### RF20 O sistema deve permitir o cadastro de disciplinas
- [ ] A disciplina deve possuir nome e identificação.
- [ ] O sistema deve impedir duplicidade conforme os critérios definidos pela instituição.
- [ ] A disciplina deve estar associada a uma série ou etapa quando aplicável.

**RN27 — Regra de negócio do RF20:** A disciplina deve pertencer à instituição em que será utilizada. A identificação deve evitar duplicidades conforme os critérios adotados pela instituição.
### RF21 O sistema deve permitir o cadastro de séries ou etapas acadêmicas
- [ ] A série ou etapa deve possuir nome ou identificação e nível de ensino.
- [ ] A série ou etapa deve possuir uma ordem quando a organização acadêmica exigir.
- [ ] O sistema deve impedir duplicidade dentro da instituição.

**RN28 — Regra de negócio do RF21:** A série ou etapa acadêmica deve pertencer à instituição que a utiliza. Quando houver ordenação acadêmica, a ordem deve ser consistente dentro do nível de ensino correspondente.
### RF22 O sistema deve permitir a associação de professores às turmas
- [ ] O professor deve possuir vínculo institucional ativo.
- [ ] A turma deve pertencer à mesma instituição do vínculo do professor.
- [ ] Um professor pode estar associado a várias turmas.
- [ ] A associação deve indicar o período letivo correspondente.

**RN29 — Regra de negócio do RF22:** Uma associação entre professor e turma só é válida enquanto o professor possuir vínculo institucional ativo e a turma pertencer à mesma instituição. O encerramento da associação impede novas atribuições por meio desse vínculo, sem excluir o histórico.
### RF23 O sistema deve permitir a associação de professores às disciplinas
- [ ] O professor deve possuir vínculo institucional ativo.
- [ ] A disciplina deve estar disponível na instituição.
- [ ] Um professor pode lecionar várias disciplinas.
- [ ] A associação pode ser encerrada sem excluir a conta do professor.

**RN30 — Regra de negócio do RF23:** Uma associação entre professor e disciplina só é válida enquanto o professor possuir vínculo institucional ativo e a disciplina estiver disponível na instituição. O encerramento da associação não deve excluir planejamentos históricos.
## PLANEJAMENTO DE AULAS

### RF24 O sistema deve permitir a criação de planos de aula
- [ ] O plano deve possuir título e duração prevista.
- [ ] O plano deve estar relacionado a uma disciplina e, quando aplicável, a uma turma.
- [ ] Um novo plano deve iniciar com o estado Rascunho.
- [ ] O plano deve permanecer associado ao contexto em que foi criado.

**RN31 — Regra de negócio do RF24:** Todo plano deve pertencer a um único contexto de criação e ter um responsável identificável. Os campos obrigatórios devem ser preenchidos antes que o plano possa ser enviado para análise.
### RF25 O sistema deve permitir a edição de planos de aula
- [ ] O usuário autorizado deve poder editar o conteúdo do plano.
- [ ] O usuário deve poder alterar a duração prevista e os objetivos.
- [ ] A edição de um plano existente não deve criar outro plano, exceto quando o usuário escolher explicitamente duplicá-lo.

**RN32 — Regra de negócio do RF25:** Somente o proprietário do plano ou um usuário autorizado no contexto correspondente pode editá-lo. Um plano enviado para análise deve seguir as permissões e o fluxo de revisão vigentes.
### RF26 O sistema deve permitir a exclusão de planos de aula
- [ ] O sistema deve solicitar confirmação antes da exclusão.
- [ ] O sistema deve impedir a exclusão quando houver dependências ou registros que precisem ser preservados.
- [ ] Após a exclusão, o plano não deve aparecer nas listagens ativas nem nas sugestões futuras.

**RN33 — Regra de negócio do RF26:** A exclusão não pode eliminar informações que precisem ser mantidas por histórico, auditoria ou dependência de outros registros. Quando a exclusão definitiva não for permitida, o sistema deve aplicar o tratamento de inativação definido para o SIPE.
### RF27 O sistema deve permitir a duplicação de planos de aula
- [ ] A duplicação deve copiar o conteúdo selecionado do plano original.
- [ ] O usuário deve poder definir uma nova turma ou outros dados aplicáveis ao plano duplicado.
- [ ] O plano duplicado deve possuir identificação própria.
- [ ] A duplicação não deve alterar o plano original.

**RN34 — Regra de negócio do RF27:** A cópia deve receber uma identificação própria e não pode herdar automaticamente o estado de aprovação do plano original. A duplicação não altera o conteúdo nem o histórico do original.
### RF28 O sistema deve permitir a associação e organização de conteúdos e objetivos no plano de aula
- [ ] Um plano pode conter vários conteúdos e objetivos.
- [ ] Os conteúdos devem ser compatíveis com a disciplina selecionada.
- [ ] O usuário deve poder adicionar, remover e reordenar conteúdos e objetivos.
- [ ] A remoção de um conteúdo ou objetivo não deve excluir o plano.

**RN35 — Regra de negócio do RF28:** Conteúdos e objetivos devem manter relação com a disciplina do plano. A ordem apresentada deve corresponder à ordem definida pelo usuário e ser preservada ao salvar o plano.
### RF29 O sistema deve permitir anexar e gerenciar materiais em um plano de aula
- [ ] O usuário deve poder anexar mais de um material.
- [ ] Cada material deve possuir nome identificável.
- [ ] O usuário deve poder substituir ou remover um material, conforme suas permissões.
- [ ] O material deve permanecer associado ao plano correto.

**RN36 — Regra de negócio do RF29:** Um material só pode ser acessado por usuários autorizados no contexto ao qual pertence. A remoção de um anexo de um plano não deve excluir o material original da biblioteca, quando houver um registro original separado.
### RF30 O sistema deve permitir consultar e localizar planos de aula
- [ ] O sistema deve listar os planos acessíveis ao usuário no contexto atual.
- [ ] O usuário deve poder filtrar os planos por status e buscar por identificação.
- [ ] O usuário deve poder abrir um plano para consultar seus detalhes.

**RN37 — Regra de negócio do RF30:** As listagens e os resultados de busca devem incluir somente planos acessíveis ao usuário no contexto ativo. Os filtros não podem permitir a descoberta de registros aos quais o usuário não tenha permissão.
### RF31 O sistema deve permitir que um professor vinculado a uma instituição envie um planejamento institucional para análise da Coordenação
- [ ] No contexto institucional, o professor deve poder enviar um planejamento em estado Rascunho.
- [ ] O sistema deve registrar automaticamente a data e o horário do envio.
- [ ] A data e o horário de envio não podem ser alterados pelo professor.
- [ ] Cada reenvio deve registrar uma nova data e horário.
- [ ] O sistema deve identificar a disciplina e a turma associadas ao planejamento.

**RN38 — Regra de negócio do RF31:** Somente o professor autorizado e vinculado à turma e à disciplina correspondentes pode enviar o planejamento institucional. O envio deve registrar a versão submetida e o momento da operação.
### RF32 O sistema deve controlar e exibir o estado do planejamento
- [ ] Todo planejamento deve possuir um estado atual.
- [ ] O estado inicial deve ser Rascunho.
- [ ] O envio para análise deve alterar o estado para Enviado.
- [ ] A Coordenação deve poder alterar o estado para Ajuste Necessário ou Aprovado, conforme sua decisão.
- [ ] O professor deve poder consultar o estado atual do planejamento.

**RN20 — Fluxo de planejamento:** Os estados e transições devem seguir o fluxo Rascunho → Enviado → Aprovado ou Ajuste Necessário. Um planejamento em Ajuste Necessário pode ser editado e reenviado para nova análise.

### RF33 O sistema deve permitir que a Coordenação registre comentários em planejamentos enviados
- [ ] A Coordenação deve poder comentar planejamentos com estado Enviado.
- [ ] Um planejamento pode possuir vários comentários.
- [ ] Cada comentário deve estar associado ao autor, à data e à versão analisada.
- [ ] O comentário deve indicar os ajustes necessários quando a Coordenação solicitar alterações.

**RN39 — Regra de negócio do RF33:** Os comentários da Coordenação devem ser associados à versão efetivamente analisada e permanecer disponíveis aos usuários autorizados. Um comentário registrado não deve ser alterado silenciosamente por outro usuário.
### RF34 O sistema deve notificar o professor quando um planejamento exigir ajustes
- [ ] A notificação deve ser gerada quando o estado mudar para Ajuste Necessário.
- [ ] A notificação deve indicar que há ajustes pendentes.
- [ ] O professor deve poder acessar o planejamento correspondente pela notificação.

**RN40 — Regra de negócio do RF34:** A notificação de ajuste deve ser gerada após a mudança válida para Ajuste Necessário e direcionada ao professor responsável pelo planejamento. A notificação não substitui a atualização do estado do planejamento.
### RF35 O sistema deve permitir o reenvio de um planejamento após os ajustes
- [ ] O professor deve poder editar e reenviar um planejamento com estado Ajuste Necessário.
- [ ] O reenvio deve criar uma nova versão do planejamento.
- [ ] As versões anteriores devem permanecer consultáveis conforme as permissões do usuário.
- [ ] Os comentários da Coordenação devem permanecer associados à versão em que foram registrados.

**RN41 — Regra de negócio do RF35:** Cada reenvio deve criar uma nova versão identificável, preservando as versões anteriores e seus comentários. A nova versão retorna ao fluxo de análise e não deve ser considerada aprovada até nova decisão da Coordenação.
### RF36 O sistema deve permitir que a IA faça perguntas de apoio durante a elaboração de um planejamento
- [ ] Durante a edição, a IA pode apresentar perguntas relacionadas a dificuldades de aprendizagem ou dispersão informadas pelo professor.
- [ ] O professor deve poder responder ou ignorar cada pergunta.
- [ ] As respostas podem ser utilizadas para sugerir ajustes ao planejamento.
- [ ] As perguntas não devem alterar o planejamento sem ação ou confirmação do professor.

**RN42 — Regra de negócio do RF36:** As perguntas da IA são sugestões de apoio e não substituem a decisão pedagógica do professor. Respostas e sugestões só podem modificar o plano quando o professor realizar ou confirmar a alteração.
## MATERIAIS, MODELOS E CONTEXTO DA IA

### RF37 O sistema deve permitir que o usuário gerencie seus modelos de planejamento
- [ ] O usuário deve poder criar, consultar, editar e excluir modelos próprios conforme suas permissões.
- [ ] O usuário deve poder reutilizar um modelo em diferentes planejamentos.
- [ ] A alteração de um modelo não deve modificar automaticamente planejamentos já criados a partir dele.

**RN18 — Planos individuais no MVP:** Os recursos disponibilizados no espaço individual dependem do plano vigente. No MVP, aplica-se o plano gratuito; funcionalidades previstas para o futuro plano pago só serão liberadas após sua definição e implantação.

**RN69 — Propriedade dos modelos:** Os modelos criados no espaço individual pertencem ao usuário que os criou e não ficam automaticamente disponíveis em instituições ou para outros usuários. A disponibilidade de recursos de gerenciamento deve respeitar o plano vigente.
### RF38 O sistema deve permitir que o usuário gerencie sua biblioteca de materiais
- [ ] O usuário deve poder cadastrar, consultar, atualizar e excluir materiais próprios conforme suas permissões.
- [ ] O usuário deve poder associar materiais da biblioteca a um planejamento.
- [ ] O material deve permanecer associado ao proprietário e ao contexto em que foi cadastrado.
- [ ] A remoção de um material da biblioteca não deve remover automaticamente cópias ou referências já utilizadas em planejamentos, salvo se essa consequência for informada e confirmada.

**RN18 — Planos individuais no MVP:** Os recursos disponibilizados no espaço individual dependem do plano vigente. No MVP, aplica-se o plano gratuito; funcionalidades previstas para o futuro plano pago só serão liberadas após sua definição e implantação.

**RN70 — Propriedade dos materiais:** Os materiais cadastrados na biblioteca individual pertencem ao usuário e não ficam automaticamente disponíveis em outros contextos. A reutilização em um planejamento deve respeitar as permissões e os limites do plano vigente.
### RF39 O sistema deve permitir que o usuário configure o contexto utilizado pela IA em seu espaço individual
- [ ] O usuário deve poder consultar e editar as informações de contexto disponibilizadas para personalizar as respostas da IA.
- [ ] O sistema deve aplicar o contexto configurado às funcionalidades de IA do espaço individual.
- [ ] O contexto individual não deve ser aplicado automaticamente aos espaços institucionais.
- [ ] O usuário deve poder revisar ou redefinir o contexto configurado.

**RN16 — Separação de contextos:** O contexto individual não deve ser aplicado automaticamente aos espaços institucionais. **RN18 — Planos individuais no MVP:** No MVP, aplica-se o plano gratuito; funcionalidades reservadas ao plano pago dependem de definição e implantação futuras.

**RN71 — Contexto individual da IA:** As informações configuradas para personalizar a IA no espaço individual devem ser aplicadas somente nesse espaço, salvo se o usuário configurar separadamente um contexto institucional autorizado.
## INTELIGÊNCIA ARTIFICIAL

### RF40 O sistema deve sugerir conteúdos para o planejamento
- [ ] As sugestões devem considerar a disciplina e o conteúdo informado ou selecionado.
- [ ] O sistema pode considerar conteúdos ainda não utilizados no planejamento.
- [ ] As sugestões devem ser apresentadas de forma que o professor possa avaliá-las.

**RN43 — Regra de negócio do RF40:** As sugestões devem estar relacionadas à disciplina e ao conteúdo informados e devem ser apresentadas como propostas, não como conteúdo automaticamente aprovado ou inserido.
### RF41 O sistema deve sugerir estratégias de aula
- [ ] As estratégias devem considerar o conteúdo planejado.
- [ ] Quando houver dados disponíveis e pertinentes, o sistema pode considerar características da turma.
- [ ] Cada sugestão deve apresentar uma breve descrição.

**RN44 — Regra de negócio do RF41:** As estratégias sugeridas devem ter relação com os objetivos ou conteúdos do planejamento. Características da turma só podem ser consideradas quando estiverem disponíveis no contexto e o usuário tiver permissão para utilizá-las.
### RF42 O sistema deve permitir que o usuário aceite sugestões da IA
- [ ] O usuário deve poder aceitar uma sugestão individualmente ou selecionar várias sugestões.
- [ ] As sugestões aceitas devem ser inseridas no planejamento correspondente.
- [ ] O usuário deve poder editar o conteúdo sugerido após aceitá-lo.

**RN45 — Regra de negócio do RF42:** Somente sugestões explicitamente aceitas pelo usuário podem ser incorporadas ao planejamento. A aceitação deve preservar a possibilidade de edição posterior e não pode alterar outros planos.
### RF43 O sistema deve permitir que o usuário rejeite sugestões da IA
- [ ] O usuário deve poder rejeitar uma sugestão individualmente ou selecionar várias sugestões.
- [ ] As sugestões rejeitadas não devem ser inseridas no planejamento.
- [ ] O usuário deve poder solicitar ou consultar alternativas quando disponíveis.

**RN46 — Regra de negócio do RF43:** Sugestões rejeitadas não podem ser incorporadas ao planejamento como se tivessem sido aceitas. A rejeição de uma sugestão não deve apagar conteúdos que já tenham sido inseridos manualmente.
### RF44 O sistema deve adaptar sugestões com base no histórico de uso do usuário
- [ ] O sistema pode considerar sugestões anteriormente aceitas ou rejeitadas pelo usuário.
- [ ] O histórico deve ser associado ao usuário e utilizado conforme as permissões e configurações aplicáveis.
- [ ] O usuário deve manter a decisão final sobre o uso das sugestões.

**RN47 — Regra de negócio do RF44:** O histórico de aceitação e rejeição deve ser usado apenas para personalizar sugestões dentro dos limites de acesso e do contexto correspondente. A adaptação da IA não pode retirar do usuário a decisão final sobre o conteúdo.
## ESTRATÉGIAS PEDAGÓGICAS

### RF45 O sistema deve permitir o cadastro de estratégias de ensino
- [ ] Cada estratégia deve possuir nome e descrição.
- [ ] A estratégia pode possuir categoria pedagógica e indicação de público recomendado.
- [ ] O sistema deve permitir consultar as estratégias cadastradas.

**RN48 — Regra de negócio do RF45:** Cada estratégia deve possuir identificação própria no contexto em que estiver disponível. Estratégias compartilhadas institucionalmente só podem ser alteradas por usuários autorizados; estratégias individuais permanecem no espaço de seu proprietário.
### RF46 O sistema deve permitir associar estratégias a planos de aula
- [ ] Um plano pode utilizar várias estratégias.
- [ ] O usuário deve poder definir a ordem das estratégias no plano.
- [ ] A estratégia deve estar cadastrada ou disponível para uso no contexto correspondente.
- [ ] Uma mesma estratégia pode ser utilizada em diferentes planos.

**RN49 — Regra de negócio do RF46:** Somente estratégias disponíveis no contexto do plano podem ser associadas a ele. A remoção de uma estratégia do plano não deve excluir o cadastro da estratégia nem removê-la de outros planos.
## AVALIAÇÕES

### RF47 O sistema deve permitir a criação de avaliações
- [ ] A avaliação deve possuir título, disciplina e data prevista.
- [ ] A avaliação deve estar associada à turma correspondente quando aplicável.
- [ ] A avaliação pode conter diferentes tipos de questões.

**RN50 — Regra de negócio do RF47:** Toda avaliação deve possuir um responsável e pertencer ao contexto em que foi criada. As questões e os campos obrigatórios devem ser validados antes de a avaliação ser disponibilizada.
### RF48 O sistema deve permitir a edição de avaliações
- [ ] O usuário autorizado deve poder alterar o título, as questões e a data prevista.
- [ ] A edição deve preservar as questões que não foram alteradas.
- [ ] Alterações relevantes em avaliações já realizadas devem respeitar as permissões e o histórico aplicável.

**RN51 — Regra de negócio do RF48:** Somente o proprietário ou usuário autorizado pode editar uma avaliação. Alterações em avaliações já realizadas devem preservar o histórico necessário para distinguir o conteúdo original das alterações posteriores.
### RF49 O sistema deve permitir a exclusão de avaliações
- [ ] O sistema deve solicitar confirmação antes da exclusão.
- [ ] A exclusão de avaliações já realizadas deve ser impedida ou restrita conforme a política definida.
- [ ] A avaliação excluída não deve aparecer no cronograma ativo.
- [ ] A exclusão da avaliação não deve remover questões reutilizadas em outras avaliações.

**RN52 — Regra de negócio do RF49:** Uma avaliação que possua resultados ou registros vinculados não deve ser excluída de forma a comprometer o histórico acadêmico. A política aplicável deve definir quando será permitida a exclusão ou exigida a inativação.
### RF50 O sistema deve sugerir questões para avaliações
- [ ] As questões sugeridas devem considerar o conteúdo selecionado.
- [ ] O sistema pode oferecer diferentes níveis de dificuldade.
- [ ] O professor deve poder escolher entre as questões sugeridas.
- [ ] Cada questão sugerida deve indicar o conteúdo relacionado quando essa informação estiver disponível.

**RN53 — Regra de negócio do RF50:** Questões sugeridas são propostas para revisão do professor e não são adicionadas automaticamente à avaliação. O professor é responsável por selecionar e validar as questões utilizadas.
### RF51 O sistema deve associar avaliações ao cronograma
- [ ] A avaliação deve possuir uma data prevista.
- [ ] A avaliação deve estar vinculada à turma correspondente.
- [ ] O cronograma deve exibir a avaliação na data definida.
- [ ] Alterações na data devem atualizar o cronograma.

**RN54 — Regra de negócio do RF51:** A data exibida no cronograma deve corresponder à data vigente da avaliação. Uma alteração válida na data deve atualizar as visualizações relacionadas sem criar uma avaliação duplicada.
## CRONOGRAMA

### RF52 O sistema deve permitir a criação de cronogramas
- [ ] O cronograma deve indicar o período letivo e a turma.
- [ ] O usuário deve poder definir as datas inicial e final.
- [ ] O cronograma deve permitir a inclusão de várias atividades.

**RN55 — Regra de negócio do RF52:** Cada cronograma deve estar associado a uma turma e a um período letivo do contexto correspondente. As datas inicial e final devem formar um intervalo válido.
### RF53 O sistema deve permitir a associação de conteúdos ao cronograma
- [ ] Cada conteúdo deve possuir uma data planejada.
- [ ] Um conteúdo pode ser distribuído por mais de uma aula.
- [ ] O conteúdo deve estar relacionado à disciplina correspondente.
- [ ] O usuário deve poder reorganizar a ordem dos conteúdos.

**RN56 — Regra de negócio do RF53:** Cada conteúdo planejado deve possuir uma data dentro do período aplicável ao cronograma, salvo exceção explicitamente permitida. A reorganização deve atualizar a ordem exibida sem duplicar o conteúdo.
### RF54 O sistema deve permitir a visualização do cronograma por turma
- [ ] As atividades devem ser apresentadas em ordem cronológica.
- [ ] O usuário deve poder selecionar a turma e o período de consulta.
- [ ] O cronograma deve apresentar as disciplinas envolvidas.

**RN57 — Regra de negócio do RF54:** A consulta por turma deve apresentar somente atividades do cronograma às quais o usuário tenha acesso, ordenadas pela data planejada. A seleção de período deve limitar os resultados ao intervalo solicitado.
### RF55 O sistema deve permitir a visualização do cronograma por disciplina
- [ ] O usuário deve poder selecionar uma disciplina e um período letivo.
- [ ] O sistema deve apresentar os conteúdos nas datas planejadas.
- [ ] O sistema deve identificar as turmas relacionadas à disciplina.

**RN58 — Regra de negócio do RF55:** A consulta por disciplina deve apresentar somente conteúdos e atividades associados à disciplina e às turmas acessíveis ao usuário no período selecionado.
## CHATBOT

### RF56 O sistema deve disponibilizar um chatbot integrado
- [ ] O usuário deve poder iniciar e encerrar uma conversa dentro do SIPE.
- [ ] O chatbot deve manter o contexto necessário durante a conversa ativa.
- [ ] O usuário deve poder enviar mensagens e consultar as respostas.

**RN59 — Regra de negócio do RF56:** Cada conversa deve estar associada ao usuário autenticado e respeitar o contexto de trabalho ativo. Encerrar uma conversa deve impedir que novas mensagens sejam adicionadas àquela sessão encerrada.
### RF57 O sistema deve responder dúvidas sobre o uso do SIPE
- [ ] O chatbot deve explicar funcionalidades disponíveis e orientar sobre procedimentos de uso.
- [ ] As respostas devem considerar o contexto e as permissões do usuário.
- [ ] O chatbot deve informar quando não puder atender a uma solicitação.

**RN60 — Regra de negócio do RF57:** O chatbot deve orientar sobre funcionalidades existentes e respeitar as permissões do usuário. Não deve afirmar que executou uma operação quando ela não foi realizada pelo sistema.
### RF58 O sistema deve auxiliar o professor na criação de planejamentos por meio do chatbot
- [ ] O professor deve poder informar o tema ou a necessidade pedagógica.
- [ ] O chatbot pode sugerir objetivos e conteúdos relacionados.
- [ ] O professor deve decidir quais sugestões serão incorporadas ao planejamento.

**RN61 — Regra de negócio do RF58:** As sugestões de planejamento apresentadas pelo chatbot só devem ser incorporadas após escolha explícita do professor. O chatbot não pode contornar as validações e permissões aplicáveis à criação ou edição de planos.
### RF59 O sistema deve sugerir atividades pedagógicas por meio do chatbot
- [ ] As atividades devem estar relacionadas ao conteúdo informado.
- [ ] O sistema pode sugerir atividades individuais ou coletivas.
- [ ] Cada atividade deve possuir uma breve descrição.
- [ ] O professor deve poder adaptar a atividade sugerida.

**RN62 — Regra de negócio do RF59:** As atividades sugeridas devem estar relacionadas ao tema ou conteúdo informado. A sugestão não equivale a uma atividade cadastrada ou aplicada até que o professor decida utilizá-la.
## RELATÓRIOS

### RF60 O sistema deve gerar relatórios de planejamento
- [ ] O relatório deve apresentar os planejamentos incluídos nos filtros selecionados.
- [ ] O usuário deve poder filtrar por professor e período, conforme suas permissões.
- [ ] O relatório deve apresentar o estado dos planejamentos.

**RN63 — Regra de negócio do RF60:** Os relatórios devem incluir somente dados do contexto e do período selecionados aos quais o usuário tenha acesso. Os filtros disponíveis devem respeitar as permissões do perfil.
### RF61 O sistema deve gerar relatórios de progresso dos conteúdos
- [ ] O relatório deve indicar conteúdos concluídos e pendentes.
- [ ] O usuário deve poder consultar e comparar períodos.
- [ ] O relatório deve apresentar o percentual de progresso quando houver dados suficientes para calculá-lo.

**RN64 — Regra de negócio do RF61:** O progresso só pode ser calculado quando houver dados suficientes e critérios definidos para identificar conteúdos concluídos e pendentes. O relatório deve distinguir ausência de dados de progresso igual a zero.
### RF62 O sistema deve apresentar indicadores de desempenho
- [ ] Os indicadores devem ser baseados em dados disponíveis e critérios definidos.
- [ ] O usuário autorizado deve poder consultar indicadores por turma e disciplina.
- [ ] Os resultados podem ser apresentados em gráficos.

**RN65 — Regra de negócio do RF62:** Cada indicador deve possuir definição e critério de cálculo documentados antes de ser utilizado para comparação. O sistema não deve apresentar como resultado calculado um indicador sem os dados necessários.
## NOTIFICAÇÕES

### RF63 O sistema deve notificar usuários sobre prazos próximos
- [ ] A notificação deve identificar a atividade e sua data limite.
- [ ] O usuário deve poder acessar a atividade relacionada.
- [ ] O sistema pode enviar lembretes antecipados conforme as configurações definidas.

**RN66 — Regra de negócio do RF63:** Os lembretes devem ser enviados apenas a usuários relacionados à atividade e autorizados a consultá-la. A antecedência e a frequência dos lembretes dependem das configurações definidas para o SIPE.
### RF64 O sistema deve notificar usuários sobre avaliações
- [ ] A notificação deve informar a disciplina e a data prevista da avaliação.
- [ ] O usuário deve poder acessar a avaliação relacionada.
- [ ] O sistema pode enviar lembretes antes da avaliação.

**RN67 — Regra de negócio do RF64:** A notificação deve ser destinada aos usuários autorizados relacionados à avaliação e deve refletir a data vigente cadastrada. Alterações ou cancelamentos devem ser considerados nas notificações futuras.
## ACESSO

### RF65 O sistema deve permitir o acesso por navegador web
- [ ] O usuário deve poder acessar as funcionalidades autorizadas por meio de um navegador compatível.

**RN68 — Regra de negócio do RF65:** O acesso pelo navegador deve exigir autenticação para funcionalidades e dados restritos. O usuário só pode utilizar as funcionalidades permitidas por seu perfil, vínculo, contexto e plano vigente.
## ITENS FORA DO ESCOPO DO MVP OU PENDENTES DE DEFINIÇÃO

Os itens abaixo foram confirmados como fora do MVP ou permanecem dependentes de definição. Não são requisitos funcionais ativos nesta versão.

- **Reposição de aulas — fora do MVP:** registro de faltas, atrasos e eventos excepcionais, sugestão de datas, atualização do cronograma e notificações de reposição.
- **Aplicativo móvel — fora do MVP:** o acesso será realizado por navegador web; eventual aplicativo móvel poderá ser avaliado em uma etapa futura.
- **Cobrança do plano pago — fora do MVP:** a estrutura para planos deve ser preparada, mas assinatura paga, processamento de cobrança e integração com meios de pagamento serão tratados posteriormente.
- [ ] **Planos individuais:** definir os limites concretos de armazenamento e as funcionalidades do plano gratuito e do futuro plano pago.
- [ ] **Encerramento de conta:** definir o comportamento de exportação, retenção, exclusão e anonimização dos dados.
- [ ] **Estados de conta e vínculo:** validar os estados propostos e as transições permitidas.
- [ ] **Integrações externas:** definir quais sistemas educacionais serão integrados e quais dados serão trocados.
- [ ] **Escopo dos relatórios:** definir quais indicadores de desempenho serão calculados e quais dados são necessários.
- [ ] **Regras de aprovação:** confirmar se o fluxo Rascunho → Enviado → Aprovado/Ajuste Necessário atende a todos os cenários institucionais.