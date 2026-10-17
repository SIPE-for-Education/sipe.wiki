## AUTENTICAÇÃO E GESTÃO DE ACESSOS
RN01 — Identidade única do usuário
Uma pessoa deve possuir uma única identidade na plataforma para os contextos de utilização vinculados a ela. A criação de vínculo institucional para usuário já cadastrado não deve gerar nova identidade.

RN02 — Identificador principal de autenticação
O identificador principal utilizado para autenticação deve seguir as regras de unicidade da plataforma. Sua alteração deve ser validada e confirmada antes de entrar em vigor.

RN03 — Alteração do e-mail principal
A alteração do e-mail principal não deve criar uma nova conta nem provocar perda de dados. Planejamentos, materiais, uploads, modelos, históricos e vínculos devem continuar associados à mesma identidade.

RN04 — E-mail profissional por instituição
O sistema pode manter um e-mail profissional associado a um vínculo institucional, distinto do e-mail principal da conta. A instituição pode utilizar esse endereço para comunicações institucionais conforme as regras aprovadas, sem que isso implique substituir automaticamente o identificador principal.

RN05 — Confirmação de e-mail
O novo e-mail principal só deve ser utilizado para autenticação após a confirmação exigida pelo fluxo de segurança. Conflitos de unicidade não devem provocar fusão automática de contas.

RN06 — Vínculos institucionais independentes
Uma identidade pode possuir vínculos com várias instituições. Cada vínculo deve manter seu próprio papel, estado e escopo de permissões.

RN07 — Convite para usuário existente
Quando um usuário que já possui conta individual receber convite institucional, deve poder autenticar-se com a identidade existente e aceitar o vínculo. O processo não deve criar identidade duplicada nem transferir automaticamente seus dados individuais para a instituição.

RN08 — Separação dos contextos
O espaço individual e cada instituição devem constituir contextos distintos de autorização e propriedade dos recursos. A autenticação bem-sucedida não concede acesso automático a todos os contextos.

RN09 — Limite da administração institucional
O Administrador deve gerenciar somente usuários, vínculos, configurações e dados dentro do escopo institucional autorizado. A administração de uma instituição não concede privilégios sobre outras instituições ou sobre a plataforma inteira.

RN10 — Acesso da Coordenação
A Coordenação pode consultar e avaliar planejamentos somente quando estiverem dentro de sua responsabilidade e de suas permissões institucionais.

RN11 — Acesso administrativo a planejamentos
O Administrador pode consultar planejamentos institucionais quando essa operação estiver prevista em suas permissões e responsabilidades. Isso não implica acesso automático a espaços individuais ou dados de outras instituições.

RN12 — Permissões do Professor
O perfil Professor permite executar operações pedagógicas autorizadas no contexto correspondente. Não concede acesso automático a dados de outros professores nem privilégios administrativos globais.

RN13 — Gestão do espaço individual
O usuário individual pode gerenciar somente os recursos pertencentes ao próprio espaço, respeitadas as funcionalidades disponibilizadas na modalidade.

RN14 — Encerramento de vínculo
O encerramento de um vínculo institucional revoga o acesso ao contexto daquela instituição, sem desativar automaticamente a identidade, outros vínculos válidos ou o espaço individual.

RN15 — Desativação da conta
A desativação ou suspensão da conta deve impedir o acesso conforme o estado definido e acionar os mecanismos de revogação de sessões. Não deve apagar automaticamente os dados históricos associados à identidade.

RN16 — Preservação do histórico
A desativação de uma conta, a alteração do e-mail ou o encerramento de um vínculo não devem excluir automaticamente planejamentos, versões, materiais, avaliações ou feedbacks. A retenção, exclusão ou anonimização deve seguir as regras legais e a política de dados aplicável.

RN17 — Autorização no servidor
Toda operação protegida deve ser autorizada no servidor, considerando usuário autenticado, contexto ativo, estado do vínculo, papel, permissões e recurso solicitado.

RN18 — Convites seguros
Convites institucionais devem ser vinculados ao destinatário e à instituição, possuir validade limitada e não permitir reutilização após o consumo.

RN19 — Administração do espaço individual
A capacidade de administrar o próprio espaço individual não constitui perfil de administrador institucional nem concede privilégios sobre outros usuários, instituições ou configurações globais.

RN20 — Encerramento da conta individual
O encerramento de uma conta individual deve seguir um fluxo de confirmação e informar o tratamento previsto para os dados. A operação deve distinguir dados do espaço individual dos registros que precisem ser preservados por obrigação legal ou outra finalidade legítima.