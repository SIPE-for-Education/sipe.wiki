## Objetivo
Definir quais **ações funcionais** cada perfil do SIPE pode executar sobre os recursos do sistema, considerando também o **escopo de atuação** de cada perfil.

### Perfis
| Perfil | Responsabilidade |
|---|---|
| **Administrador** | Administração institucional, configuração do sistema e gestão de recursos administrativos. |
| **Coordenador** | Gestão pedagógica, acompanhamento dos professores, revisão de planejamentos e gestão dos processos sob sua responsabilidade. |
| **Professor** | Criação e manutenção dos próprios planejamentos, avaliações e atividades pedagógicas vinculadas às suas turmas e disciplinas. |

# Matriz de permissões
## Autenticação
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF03, RF10, RF13 | **POST** | `/auth/login` | Autenticar usuário e gerar tokens (Access/Refresh) | Não | Público |
| RF02, RF03, RF10, RF13 | **POST** | `/auth/sing-up` | criar nova conta individual | Não | Público |
| RF03, RF10, RF13 | **POST** | `/auth/refresh` | Renovar o token de acesso expirado | Sim | Administrador, Coordenador, Professor |
|  | **POST** | `/auth/logout` | Invalidar a sessão e revogar os tokens ativos | Sim | Administrador, Coordenador, Professor |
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
|  | **GET** | `/users/{id}` | Visualizar dados cadastrais de um usuário específico | Sim | Próprio, Administrador |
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
| | **PUT** | `/institutions/{id}/integrations/{int_id}` | Atualizar credenciais de acesso ou URLs de Webhook do parceiro | Sim | Administrador |
| RF18 | **PATCH** | `/institutions/{id}/integrations/{int_id}/status` | Pausar ou retomar a integração com o sistema externo | Sim | Administrador, Coordenador |
| RF18 | **DELETE** | `/institutions/{id}/integrations/{int_id}` | Desconectar e remover a integração definitivamente | Sim | Administrador |

## Estrutura acadêmica
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| | **POST** | `/grades` | Criar nova Série | Sim | Administrador, Coordenador |
| | **GET** | `/grades` | Listar todas as séries cadastradas | Sim | Administrador, Coordenador, Professor |
| | **PUT** | `/grades/{id}` | Editar informações gerais da Série | Sim | Administrador, Coordenador |
| | **DELETE** | `/grades/{id}` | Inativar Série | Sim | Administrador |
| | **POST** | `/subjects` | Criar nova Disciplina | Sim | Administrador, Coordenador |
| | **GET** | `/subjects` | Listar catálogo de disciplinas da instituição | Sim | Administrador, Coordenador, Professor |
| | **PUT** | `/subjects/{id}` | Editar detalhes da disciplina | Sim | Administrador, Coordenador |
| | **DELETE** | `/subjects/{id}` | Inativar Disciplina | Sim | Administrador |

### Diretrizes Pedagógicas
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF17 | **POST** | `/pedagogical-guidelines` | Cadastrar nova diretriz pedagógica | Sim | Administrador, Coordenador |
|  | **GET** | `/pedagogical-guidelines` | Listar diretrizes pedagógicas cadastradas | Sim | Administrador, Coordenador, Professor |
|  | **GET** | `/pedagogical-guidelines/{id}` | Visualizar uma diretriz pedagógica específica | Sim | Administrador, Coordenador, Professor |
|  | **PUT** | `/pedagogical-guidelines/{id}` | Editar informações da diretriz pedagógica | Sim | Administrador, Coordenador |
|  | **DELETE** | `/pedagogical-guidelines/{id}` | Inativar diretriz pedagógica | Sim | Administrador |

## Planejamento de aulas
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| | **POST** | `/lesson-plans` | Criar plano de aula. O payload define a `base_type` (ex: `NONE` para BNCC, Anglo e outros) | Sim | Professor |
| RF12 | **GET** | `/lesson-plans` | Listar planos de aula (Filtros: turma, disciplina, estado, professor).  | Sim | Administrador, Coordenador, Professor |
| RF12 | **GET** | `/lesson-plans/{id}` | Visualizar os detalhes completos do plano de aula | Sim | Administrador, Coordenador, Professor |
| | **PUT** | `/lesson-plans/{id}` | Editar o plano | Sim | Professor |
| |  **PUT** | `/lesson-plans/{plan_id}/replacement` | Atualizar e vincular o conteúdo do planeamento à aula de reposição aprovada | Sim | Coordenador, Professor |
| | **POST** | `/lesson-plans/{id}/duplicate` | Duplicar um plano de aula existente para reaproveitamento noutra turma | Sim | Professor |
| RF12 | **POST** | `/lesson-plans/{id}/comment` | Comentar em um plano de aula que foi enviado pelo professor | Sim | Administrador, Coordenador |
| | **PATCH** | `/lesson-plans/{id}/status` | Alterar o fluxo do plano (Submeter para revisão, Aprovar, Solicitar Ajuste ou Arquivar/Inativar) | Sim | Administrador, Coordenador |
| | **DELETE** | `/lesson-plans/{id}` | Excluir plano de aula | Sim | Professor |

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
A IA não altera registros automaticamente. A aplicação de qualquer sugestão exige **ação explícita do usuário**.

## Estratégias pedagógicas
| RF | Recurso | Ação | Escopo | Administrador | Coordenador | Professor |
|---|---|---|---|---|---|---|
| RF28 | Estratégia de ensino | Criar | Institucional | ✓ | A DEFINIR | A DEFINIR |
| RF29 | Estratégia de ensino | Associar ao plano | Próprio | A DEFINIR | A DEFINIR | A DEFINIR |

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
- A Coordenação é responsável por decidir se uma avaliação criada pelo Professor pode ser disponibilizada.
- Coordenador pode apenas APROVAR e ARQUIVAR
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

### Regra de negócio
- Professor solicita/registra reposição enquanto Coordenador/Administrador gerencia/aprova

## Chatbot
| RF | Recurso | Ação | Escopo | Administrador | Coordenador | Professor |
|---|---|---|---|---|---|---|
| RF44 | Chatbot | Acessar | Próprio | ✓ | ✓ | ✓ |
| RF45 | Chatbot | Consultar sistema | Próprio | ✓ | ✓ | ✓ |
| RF46 | Chatbot | Auxiliar criação de planejamento | Próprio | — | — | ✓ |
| RF47 | Chatbot | Sugerir atividade pedagógica | Próprio | ✓ | ✓ | ✓ |

## Relatórios
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF | **GET** | `/dashboards/management-overview` | Consolida em um único payload relatórios com os dados de métricas consolidadas de planejamentos (Aprovados, Pendentes, Rascunhos), progresso pedagógico com cumprimento de ementa, KPIs de desempenho, seus históricos de relatórios gerados e links para download | Sim | Administrador, Coordenador, Professor |
| RF | **POST** | `/reports/plannings` | Gerar relatório detalhado e exportação (PDF/CSV) de planejamentos | Sim | Administrador, Coordenador, Professor |

### Regra de negócio
- O Professor acessa exclusivamente dados relativos ao seu próprio escopo.

### Escopo
```text
Administrador       → Instituição
Coordenador   → Dados sob sua gestão
Professor     → Próprios dados
```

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

# Regras gerais de autorização
## Princípio de menor privilégio
Cada perfil deve possuir somente as permissões necessárias para desempenhar sua função.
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

## Planejamento
O Administrador possui acesso administrativo, mas não edita o conteúdo pedagógico dos planejamentos dos professores.
O Coordenador atua como responsável pela revisão e acompanhamento.
O Professor é responsável pela criação, manutenção e correção dos próprios planejamentos.

## IA
Os três perfis podem utilizar recursos de IA.
A IA funciona como mecanismo de **sugestão**, não como mecanismo de alteração automática dos dados.

## Avaliações
O Professor pode criar e preparar avaliações.
A Coordenação é responsável pela decisão de publicação.
A disponibilização ocorre somente após aprovação.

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

Essas permissões devem permanecer como `A DEFINIR` até que sejam formalmente decididas.