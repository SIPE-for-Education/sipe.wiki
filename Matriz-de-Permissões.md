## Objetivo
Definir quais **ações funcionais** cada perfil do SIPE pode executar sobre os recursos do sistema, considerando também o **escopo de atuação** de cada perfil.

Será adotado a **Princípio de menor privilégio** Cada perfil deve possuir somente as permissões necessárias para desempenhar sua função.
```text
Administrador
    → administração institucional
    → configuração
    → gestão administrativa

Coordenador
    → gestão pedagógica
    → revisão
    → aprovação
    → acompanhamento

Professor
    → produção pedagógica
    → próprios planejamentos
    → próprias avaliações
```

# Permissões ainda pendentes
Os seguintes pontos permanecem `A DEFINIR`:
- Permissão do Coordenador para cadastrar e editar turmas, disciplinas e séries.
- Permissão do Professor e Coordenador para cadastrar estratégias de ensino.
- Permissão de exclusão de avaliações.
- Permissões administrativas do Administrador sobre avaliações pedagógicas.
- Permissões para duplicação de planejamentos.
- Permissões do Coordenador e Administrador para associar conteúdos, objetivos e materiais.
- Permissões do Professor para registrar faltas, atrasos e eventos excepcionais.
- Permissões sobre atualização do planejamento após reposição.
- Permissões de configuração de notificações pelo Professor.
- Participação do Coordenador na criação e gestão de contas.
- Permissões administrativas relacionadas ao histórico detalhado.
- Escopo exato de integração com sistemas externos.

# Matriz de permissões
## Autenticação
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF03, RF10, RF13 | **POST** | `/auth/login` | Autenticar usuário e gerar tokens (Access/Refresh) | Não | Público |
| RF02, RF03, RF10, RF13 | **POST** | `/auth/sing-up` | criar nova conta individual | Não | Público |
| RF03, RF10, RF13 | **POST** | `/auth/refresh` | Renovar o token de acesso expirado | Sim | Administrador, Coordenador, Professor |
| RF | **POST** | `/auth/logout` | Invalidar a sessão e revogar os tokens ativos | Sim | Administrador, Coordenador, Professor |
| RF07, RF03 | **POST** | `/auth/forgot-password` | Gerar credencial temporária/link de recuperação | Não | Público |
| RF07, RF03 | **PATCH** | `/auth/change-password` | Redefinir senha de um usuário já logado no sistema | Sim | Administrador, Coordenador, Professor |

## Planos Individuais e Controle de Limites
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF13 | **GET** | `/contexts/{id}` | Consultar utilização e limites do plano | Sim | Administrador, Coordenador, Professor — somente o próprio consumo |

## Usuários
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF01, RF04, RF06 | **POST** | `/users` | Criar nova conta no escopo Institucional | Sim | Administrador |
| RF09 | **GET** | `/users` | Gerenciar usuários da instituição | Sim | Administrador, Coordenador |
| RF | **GET** | `/users/{id}` | Visualizar dados cadastrais de um usuário específico | Sim | Próprio, Administrador |
| RF05 | **PUT** | `/users/{id}` | Atualizar dados cadastrais completos | Sim | Próprio, Administrador |
| RF05 | **PATCH** | `/users/{id}` | Atualizar dados cadastrais parcialmente | Sim | Próprio, Administrador |
| RF05 | **PATCH** | `/users/{id}/status` | Alterar status de acesso | Sim | Administrador |
| RF05, RF06 | **PATCH** | `/users/{id}/email-binding` | Alteração de e-mails profissionais por vínculos institucionais.  | Sim | Administrador |
| RF08 | **DELETE** | `/users/{id}` | Excluir ou anonimizar o registro do usuário | Sim | Administrador |

### Regras
- Professor apenas solicita vinculo, enquanto administrador vincula

## Instituição
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF14 | **POST** | `/institutions` | Criar nova instituição matriz ou filial (enviando `parent_id`) | Sim | Administrador |
| RF11 | **GET** | `/institutions` | Listar instituições e filiais vinculadas | Sim | Administrador, Coordenador, Professor |
| RF11 | **GET** | `/institutions/{id}` | Visualizar detalhes de uma instituição ou filial específica | Sim | Administrador, Coordenador, Professor |
| RF11 | **GET** | `/institutions/{id}/branches` | Listar os contextos disponíveis para o usuário autenticado | Sim | Administrador, Coordenador, Professor |
| RF11 | **GET** | `/institutions/{id}/branches/int_id` | Selecionar ou alterar o contexto de trabalho ativo | Sim | Administrador, Coordenador, Professor |
| RF15 | **PUT** | `/institutions/{id}` | Atualizar dados completos da instituição | Sim | Administrador |
| RF15 | **PATCH** | `/institutions/{id}` | Atualizar dados parcialmente | Sim | Administrador |
| RF15 | **PATCH** | `/institutions/{id}/status` | Ativar ou inativar uma matriz/filial operacionalmente | Sim | Administrador |
| RF15 | **DELETE** | `/institutions/{id}` | Remover instituição | Sim | Administrador |

## Sistema de ensino
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF16 | **POST** | `/institutions/{id}/integrations` | Associar novo sistema e salvar credenciais/API Keys | Sim | Administrador |
| RF18 | **GET** | `/institutions/{id}/integrations` | Listar integrações ativas e seus respectivos status de conexão | Sim | Administrador, Coordenador |
| RF18 | **GET** | `/institutions/{id}/integrations/{int_id}` | Detalhes técnicos da integração | Sim | Administrador, Coordenador |
| RF | **PUT** | `/institutions/{id}/integrations/{int_id}` | Atualizar credenciais de acesso ou URLs de Webhook do parceiro | Sim | Administrador |
| RF18 | **PATCH** | `/institutions/{id}/integrations/{int_id}/status` | Pausar ou retomar a integração com o sistema externo | Sim | Administrador, Coordenador |
| RF18 | **DELETE** | `/institutions/{id}/integrations/{int_id}` | Desconectar e remover a integração definitivamente | Sim | Administrador |

## Estrutura acadêmica
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF | **POST** | `/grades` | Criar nova Série | Sim | Administrador, Coordenador |
| RF | **GET** | `/grades` | Listar todas as séries cadastradas | Sim | Administrador, Coordenador, Professor |
| RF | **PUT** | `/grades/{id}` | Editar informações gerais da Série | Sim | Administrador, Coordenador |
| RF | **DELETE** | `/grades/{id}` | Inativar Série | Sim | Administrador |
| RF | **POST** | `/subjects` | Criar nova Disciplina | Sim | Administrador, Coordenador |
| RF | **GET** | `/subjects` | Listar catálogo de disciplinas da instituição | Sim | Administrador, Coordenador, Professor |
| RF | **PUT** | `/subjects/{id}` | Editar detalhes da disciplina | Sim | Administrador, Coordenador |
| RF | **DELETE** | `/subjects/{id}` | Inativar Disciplina | Sim | Administrador |

### Diretrizes Pedagógicas
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF17 | **POST** | `/pedagogical-guidelines` | Cadastrar nova diretriz pedagógica | Sim | Administrador, Coordenador |
| RF | **GET** | `/pedagogical-guidelines` | Listar diretrizes pedagógicas cadastradas | Sim | Administrador, Coordenador, Professor |
| RF | **GET** | `/pedagogical-guidelines/{id}` | Visualizar uma diretriz pedagógica específica | Sim | Administrador, Coordenador, Professor |
| RF | **PUT** | `/pedagogical-guidelines/{id}` | Editar informações da diretriz pedagógica | Sim | Administrador, Coordenador |
| RF | **DELETE** | `/pedagogical-guidelines/{id}` | Inativar diretriz pedagógica | Sim | Administrador |

## Planejamento de aulas
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF | **POST** | `/lesson-plans` | Criar plano de aula. O payload define a `base_type` (ex: `NONE` para BNCC, Anglo e outros) | Sim | Professor |
| RF12 | **GET** | `/lesson-plans` | Listar planos de aula (Filtros: turma, disciplina, estado, professor).  | Sim | Administrador, Coordenador, Professor |
| RF12 | **GET** | `/lesson-plans/{id}` | Visualizar os detalhes completos do plano de aula | Sim | Administrador, Coordenador, Professor |
| RF | **PUT** | `/lesson-plans/{id}` | Editar o plano | Sim | Professor |
| RF |  **PUT** | `/lesson-plans/{plan_id}/replacement` | Atualizar e vincular o conteúdo do planeamento à aula de reposição aprovada | Sim | Coordenador, Professor |
| RF | **POST** | `/lesson-plans/{id}/duplicate` | Duplicar um plano de aula existente para reaproveitamento noutra turma | Sim | Professor |
| RF12 | **POST** | `/lesson-plans/{id}/comment` | Comentar em um plano de aula que foi enviado pelo professor | Sim | Administrador, Coordenador |
| RF | **PATCH** | `/lesson-plans/{id}/status` | Alterar o fluxo do plano (Submeter para revisão, Aprovar, Solicitar Ajuste ou Arquivar/Inativar) | Sim | Administrador, Coordenador |
| RF | **DELETE** | `/lesson-plans/{id}` | Excluir plano de aula | Sim | Professor |

### Regras
- Administradores e coordenadores podem visualizar apenas planos enviados para aprovação ou aprovados
- A alteração do plano será bloqueado após APROVADO ou ARQUIVADO
- Apenas planos em RASCUNHO podem ser excluídos. Em outros casos o sistema implementará um soft delete

## Inteligência artificial
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF | **POST** | `/ai/completions` | Gera o conteúdo. O Payload define o tipo (ex: `strategy` ou `content`) e envia o contexto. Retorna o texto gerado e um `suggestion_id` temporário. | Sim | Administrador, Coordenador, Professor |
| RF | **GET** | `/ai/history` | Recupera o histórico de planejamentos que foram aceitos pelo professor para análise. | Sim | Administrador, Coordenador, Professor |

### Regra
- A IA não altera registros automaticamente. A aplicação de qualquer sugestão exige **ação explícita do usuário**.

## Avaliações
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF | **POST** | `/assessments` | Criar nova avaliação em estado de `DRAFT` (Rascunho) | Sim | Professor |
| RF | **GET** | `/assessments` | Listar avaliações (Filtros por turma, disciplina e status) | Sim | Coordenador, Professor |
| RF | **GET** | `/assessments/{id}` | Visualizar detalhes e conteúdo da avaliação | Sim | Coordenador, Professor |
| RF | **PUT** | `/assessments/{id}` | Editar conteúdo. Bloqueado se o status for Aprovado ou Publicado | Sim | Professor |
| RF | **DELETE** | `/assessments/{id}` | Excluir avaliação. Permitido apenas para o autor se o status for Rascunho | Sim | Professor |
| RF | **PATCH** | `/assessments/{id}/status` | Gerenciar ciclo de vida (Submeter, Aprovar, Solicitar ajuste, Publicar, Arquivar) | Sim | Coordenador, Professor |
| RF | **POST** | `/assessments/{id}/schedule` | Associar a avaliação a uma data específica no cronograma da turma | Sim | Coordenador, Professor |
| RF | **POST** | `/assessments/{id}/questions/ai-suggest` | Solicitar geração de questões via IA com base no escopo e plano de aula | Sim | Professor |

### Regra de negócio
- Coordenador pode apenas retornar como REPROVADO, APROVADO, REVISAR e ARQUIVADO
- Professor pode apenas SUBMETER e PUBLICAR

## Cronograma
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF | **GET** | `/schedules/classes/{class_id}` | Visualizar cronograma e eventos por turma | Sim | Administrador, Coordenador, Professor |
| RF | **GET** | `/schedules/subjects/{subject_id}` | Visualizar cronograma e eventos por disciplina | Sim | Administrador, Coordenador, Professor |
| RF | **GET** | `/schedule/class-replacements` | Listar solicitações de reposição com filtros por estado, turma e docente | Sim | Administrador, Coordenador, Professor |
| RF | **GET** | `/schedule/class-replacements/{id}` | Visualizar detalhes de uma solicitação de reposição específica | Sim | Administrador, Coordenador, Professor |
| RF | **POST** | `/schedules` | Criar evento no cronograma (Aulas, Feriados ou Eventos Excepcionais) | Sim | Administrador, Coordenador, Professor |
| RF | **POST** | `/schedule/replacements` | Solicitar e sugerir data para reposição de aula | Sim | Administrador, Coordenador, Professor |
| RF | **POST** | `/schedule/absences` | Registrar falta docente no âmbito institucional | Sim | Administrador, Coordenador |
| RF | **POST** | `/schedule/exceptional-events` | Registrar evento excepcional (ex: feriado municipal, suspensão de aulas) | Sim | Administrador, Coordenador, Professor |
| RF | **PATCH** | `/schedule/class-replacements/{id}/status` | Aprovar, rejeitar ou solicitar ajustes na reposição | Sim | Coordenador, Administrador |
| RF | **PATCH** | `/schedules/replacements/{id}/status` | Aprovar ou rejeitar a data de reposição sugerida | Sim | Coordenador, Administrador |

## Chatbot
| RF | Método | Endpoint | Recurso / Ação no SIPE | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF | **POST** | `/chatbot/sessions` | Iniciar novo chat (define escopo: Geral, BNCC, Anglo ou Avaliações) | Sim | Administrador, Coordenador, Professor |
| RF | **GET** | `/chatbot/sessions` | Listar histórico de conversas do usuário logado | Sim | Administrador, Coordenador, Professor |
| RF | **GET** | `/chatbot/sessions/{id}/messages` | Obter histórico de mensagens de uma sessão de estudo/planejamento | Sim | Administrador, Coordenador, Professor |
| RF | **POST** | `/chatbot/sessions/{id}/messages` | Enviar mensagem e receber resposta via Streaming (SSE) com RAG do SIPE | Sim | Administrador, Coordenador, Professor |
| RF | **POST** | `/chatbot/sessions/{id}/actions/draft-plan` | Transformar sugestão do chat em Rascunho no módulo `/lesson-plans` | Sim | Professor |
| RF | **POST** | `/chatbot/sessions/{id}/actions/suggest-pcd` | Gerar adaptações pedagógicas/PCD com base no perfil da Turma | Sim | Coordenador, Professor |
| RF | **DELETE** | `/chatbot/sessions/{id}` | Encerrar e arquivar sessão de chat | Sim | Administrador, Coordenador, Professor |

## Relatórios
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF | **GET** | `/dashboards/management-overview` | Consolida em um único payload relatórios com os dados de métricas consolidadas de planejamentos (Aprovados, Pendentes, Rascunhos), progresso pedagógico com cumprimento de ementa, KPIs de desempenho, seus históricos de relatórios gerados e links para download | Sim | Administrador, Coordenador, Professor |
| RF | **POST** | `/reports/plannings` | Gerar relatório detalhado e exportação (PDF/CSV) de planejamentos | Sim | Administrador, Coordenador, Professor |

## Registro e acompanhamento de planejamentos
| RF | Recurso | Ação | Escopo | Administrador | Coordenador | Professor |
|---|---|---|---|---|---|---|
| RF56 | Planejamento | Registrar | Próprio | — | — | ✓ |
| RF57 | Planejamento | Registrar data de entrega | Próprio | — | — | ✓ |
| RF58 | Planejamento | Registrar horário de entrega | Próprio | — | — | ✓ |
| RF59 | Planejamento | Registrar disciplina | Próprio | — | — | ✓ |
| RF60 | Planejamento | Registrar turma | Próprio | — | — | ✓ |
| RF61 | Planejamento | Visualizar planejamento | Escopo permitido | A DEFINIR | ✓ | ✓ |
| RF62 | Planejamento | Visualizar status | Escopo permitido | A DEFINIR | ✓ | ✓ |
| RF63 | Planejamento | Inserir comentário/apontamento | Sob gestão | — | ✓ | — |
| RF64 | Planejamento | Notificar ajuste necessário | Automático | SISTEMA | SISTEMA | SISTEMA |
| RF65 | IA | Realizar diagnóstico durante edição | Próprio | — | — | ✓ |
| RF66 | Planejamento | Reenviar após ajuste | Próprio | — | — | ✓ |