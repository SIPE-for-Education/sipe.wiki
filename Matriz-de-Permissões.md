## 1. Objetivo
Definir quais **ações funcionais** cada perfil do SIPE pode executar sobre os recursos do sistema, considerando também o **escopo de atuação** de cada perfil.

### Perfis
| Perfil | Responsabilidade |
|---|---|
| **Administrador** | Administração institucional, configuração do sistema e gestão de recursos administrativos. |
| **Coordenador** | Gestão pedagógica, acompanhamento dos professores, revisão de planejamentos e gestão dos processos sob sua responsabilidade. |
| **Professor** | Criação e manutenção dos próprios planejamentos, avaliações e atividades pedagógicas vinculadas às suas turmas e disciplinas. |

# 2. Convenções
| Símbolo | Significado |
|---|---|
| ✓ | Permissão concedida |
| — | Sem permissão |
| A DEFINIR | Permissão ainda não determinada pelo projeto |
| SISTEMA | Operação executada automaticamente pelo sistema |

### Escopos
| Escopo | Significado |
|---|---|
| **Próprio** | Recursos criados ou pertencentes ao próprio usuário |
| **Sob gestão** | Recursos relacionados a professores, turmas ou atividades administradas pelo Coordenador |
| **Institucional** | Recursos referentes à instituição como um todo |

# 3. Matriz de permissões
## 3.1 Autenticação
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF03 | **POST** | `/auth/login` | Autenticar usuário e gerar tokens (Access/Refresh) | Não | Público |
| RF02 | **POST** | `/auth/sing-up` | criar nova conta individual | Não | Público |
| RF03 | **POST** | `/auth/refresh` | Renovar o token de acesso expirado | Sim | Administrador, Coordenador, Professor |
| RF03 | **POST** | `/auth/logout` | Invalidar a sessão e revogar os tokens ativos | Sim | Administrador, Coordenador, Professor |
| RF07 | **POST** | `/auth/forgot-password` | Gerar credencial temporária/link de recuperação | Não | Público |
| RF07 | **PATCH** | `/auth/change-password` | Redefinir senha de um usuário já logado no sistema | Sim | Administrador, Coordenador, Professor |
### 3.1.1 Autorização e Controle de Acesso
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF10 | **Todos aplicáveis** | `Todos os endpoints protegidos` | Validar permissão antes de executar operações sobre recursos protegidos | Sim | Administrador, Coordenador, Professor, conforme a permissão e o contexto |

### 3.1.2 Contextos de Trabalho
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF11 | **GET** | `/contexts` | Listar os contextos disponíveis para o usuário autenticado | Sim | Administrador, Coordenador, Professor |
| RF11 | **PATCH** | `/contexts/active` | Selecionar ou alterar o contexto de trabalho ativo | Sim | Administrador, Coordenador, Professor |

## 3.2 Planos Individuais e Controle de Limites
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF13 | **GET** | `/contexts` | Consultar o plano individual vigente | Sim | Administrador, Coordenador, Professor — somente o próprio plano |
| RF13 | **GET** | `/contexts` | Consultar utilização e limites do plano | Sim | Administrador, Coordenador, Professor — somente o próprio consumo |

## 3.3 Usuários
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF01, RF06 | **POST** | `/users` | Criar nova conta no escopo Institucional | Sim | Administrador |
| RF09 | **GET** | `/users` | Gerenciar usuários da instituição | Sim | Administrador, Coordenador |
| RF01 | **GET** | `/users/{id}` | Visualizar dados cadastrais de um usuário específico | Sim | Próprio, Administrador |
| RF05 | **PUT** | `/users/{id}` | Atualizar dados cadastrais completos | Sim | Próprio, Administrador |
| RF05 | **PATCH** | `/users/{id}` | Atualizar dados cadastrais parcialmente | Sim | Próprio, Administrador |
| RF05 | **PATCH** | `/users/{id}/status` | Alterar status de acesso | Sim | Administrador |
| RF08 | **DELETE** | `/users/{id}` | Excluir ou anonimizar o registro do usuário | Sim | Administrador |

## 3.4 Instituição
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF14 | **POST** | `/institutions` | Criar nova instituição matriz ou filial (enviando `parent_id`) | Sim | Administrador |
| RF14 | **GET** | `/institutions` | Listar instituições e filiais | Sim | Administrador, Coordenador |
| RF14 | **GET** | `/institutions/{id}` | Visualizar detalhes de uma instituição ou filial específica | Sim | Administrador, Coordenador, Professor |
| RF14 | **GET** | `/institutions/{id}/branches` | Listar apenas as filiais vinculadas a uma matriz específica | Sim | Administrador, Coordenador |
| RF15 | **PUT** | `/institutions/{id}` | Atualizar dados completos da instituição | Sim | Administrador |
| RF15 | **PATCH** | `/institutions/{id}` | Atualizar dados parcialmente | Sim | Administrador |
| RF15 | **PATCH** | `/institutions/{id}/status` | Ativar ou inativar uma matriz/filial operacionalmente | Sim | Administrador |
| RF15 | **DELETE** | `/institutions/{id}` | Remover instituição | Sim | Administrador |

## 3.5 Sistema de ensino
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF16 | **POST** | `/institutions/{id}/integrations` | Associar novo sistema e salvar credenciais/API Keys | Sim | Administrador |
| RF16, RF18 | **GET** | `/institutions/{id}/integrations` | Listar integrações ativas e seus respectivos status de conexão | Sim | Administrador, Coordenador |
| RF18 | **GET** | `/institutions/{id}/integrations/{int_id}` | Detalhes técnicos da integração | Sim | Administrador, Coordenador |
| RF16 | **PUT** | `/institutions/{id}/integrations/{int_id}` | Atualizar credenciais de acesso ou URLs de Webhook do parceiro | Sim | Administrador |
| RF18 | **PATCH** | `/institutions/{id}/integrations/{int_id}/status` | Pausar ou retomar a integração com o sistema externo | Sim | Administrador, Coordenador |
| RF18 | **DELETE** | `/institutions/{id}/integrations/{int_id}` | Desconectar e remover a integração definitivamente | Sim | Administrador |

## 3.6 Estrutura acadêmica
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

### 3.6.1 Diretrizes Pedagógicas
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| RF17 | **POST** | `/pedagogical-guidelines` | Cadastrar nova diretriz pedagógica | Sim | Administrador, Coordenador |
| RF17 | **GET** | `/pedagogical-guidelines` | Listar diretrizes pedagógicas cadastradas | Sim | Administrador, Coordenador, Professor |
| RF17 | **GET** | `/pedagogical-guidelines/{id}` | Visualizar uma diretriz pedagógica específica | Sim | Administrador, Coordenador, Professor |
| RF17 | **PUT** | `/pedagogical-guidelines/{id}` | Editar informações da diretriz pedagógica | Sim | Administrador, Coordenador |
| RF17 | **DELETE** | `/pedagogical-guidelines/{id}` | Inativar diretriz pedagógica | Sim | Administrador |

## 3.7 Planejamento de aulas
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| | **POST** | `/lesson-plans` | Criar plano de aula. O payload define a `base_type` (ex: `NONE` para BNCC, Anglo e outros) | Sim | Professor |
| | **GET** | `/lesson-plans` | Listar planos de aula (Filtros: turma, disciplina, estado, professor) | Sim | Administrador, Coordenador, Professor |
| RF12 | **GET** | `/lesson-plans/{id}` | Visualizar os detalhes completos do plano de aula | Sim | Administrador, Coordenador, Professor |
| | **PUT** | `/lesson-plans/{id}` | Editar o plano. **Regra:** Bloqueado se o estado for "Aprovado" ou "Arquivado" | Sim | Professor |
| | **POST** | `/lesson-plans/{id}/duplicate` | Duplicar um plano de aula existente para reaproveitamento noutra turma | Sim | Professor |
| | **PATCH** | `/lesson-plans/{id}/status` | Alterar o fluxo do plano (Submeter para revisão, Aprovar, Solicitar Ajuste ou Arquivar/Inativar) | Sim | Administrador, Coordenador |
| | **DELETE** | `/lesson-plans/{id}` | Excluir plano de aula. **Regra:** Apenas permitido se o estado for estritamente "Rascunho". Não há exclusão definitiva, apenas arquivamento/inativação | Sim | Professor |

## 3.8 Inteligência artificial
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| | :--- | :--- | :--- | :--- | :--- |
| | **POST** | `/ai/completions` | Gera o conteúdo. O Payload define o tipo (ex: `strategy` ou `content`) e envia o contexto. Retorna o texto gerado e um `suggestion_id` temporário. | Sim | Administrador, Coordenador, Professor |
| | **GET** | `/ai/history` | Recupera o histórico de planejamentos que foram aceitos pelo professor para análise. | Sim | Administrador, Coordenador, Professor |

### Regra
A IA não altera registros automaticamente. A aplicação de qualquer sugestão exige **ação explícita do usuário**.

## 3.6 Estratégias pedagógicas
| RF | Recurso | Ação | Escopo | Administrador | Coordenador | Professor |
|---|---|---|---|---|---|---|
| RF28 | Estratégia de ensino | Criar | Institucional | ✓ | A DEFINIR | A DEFINIR |
| RF29 | Estratégia de ensino | Associar ao plano | Próprio | A DEFINIR | A DEFINIR | A DEFINIR |

## 3.7 Avaliações
| RF | Recurso | Ação | Escopo | Administrador | Coordenador | Professor |
|---|---|---|---|---|---|---|
| RF30 | Avaliação | Criar | Próprio | — | A DEFINIR | ✓ |
| RF31 | Avaliação | Editar | Próprio | — | A DEFINIR | ✓ |
| RF32 | Avaliação | Excluir | Próprio | A DEFINIR | A DEFINIR | A DEFINIR |
| RF33 | Avaliação | Sugerir questões com IA | Próprio | — | — | ✓ |
| RF34 | Avaliação ↔ Cronograma | Associar | Próprio / Sob gestão | — | ✓ | ✓ |
| — | Avaliação | Aprovar publicação | Sob gestão | — | ✓ | — |
| — | Avaliação | Publicar após aprovação | Próprio | — | — | ✓ |

### Regra de negócio
A Coordenação é responsável por decidir se uma avaliação criada pelo Professor pode ser disponibilizada.

## 3.8 Cronograma
| RF | Recurso | Ação | Escopo | Administrador | Coordenador | Professor |
|---|---|---|---|---|---|---|
| RF35 | Cronograma | Criar | Institucional | ✓ | ✓ | ✓ |
| RF36 | Cronograma | Associar conteúdo | Sob gestão / Próprio | ✓ | ✓ | ✓ |
| RF37 | Cronograma | Visualizar por turma | Sob gestão | ✓ | ✓ | ✓ |
| RF38 | Cronograma | Visualizar por disciplina | Sob gestão | ✓ | ✓ | ✓ |

## 3.9 Reposição de aulas
| RF | Recurso | Ação | Escopo | Administrador | Coordenador | Professor |
|---|---|---|---|---|---|---|
| RF39 | Frequência docente | Registrar falta | Institucional | ✓ | ✓ | A DEFINIR |
| RF40 | Frequência docente | Registrar atraso | Institucional | ✓ | ✓ | A DEFINIR |
| RF41 | Evento excepcional | Registrar | Próprio / Sob gestão | ✓ | ✓ | ✓ |
| RF42 | Reposição | Sugerir data | Próprio / Sob gestão | ✓ | ✓ | ✓ |
| RF43 | Planejamento | Atualizar após reposição | Próprio | — | ✓ | ✓ |

### Regra de negócio
O fluxo de reposição segue:
```text
Professor
   ↓
Solicita / registra
   ↓
Coordenador
   ↓
Gerencia / aprova
```

## 3.10 Chatbot
| RF | Recurso | Ação | Escopo | Administrador | Coordenador | Professor |
|---|---|---|---|---|---|---|
| RF44 | Chatbot | Acessar | Próprio | ✓ | ✓ | ✓ |
| RF45 | Chatbot | Consultar sistema | Próprio | ✓ | ✓ | ✓ |
| RF46 | Chatbot | Auxiliar criação de planejamento | Próprio | — | — | ✓ |
| RF47 | Chatbot | Sugerir atividade pedagógica | Próprio | ✓ | ✓ | ✓ |

## 3.11 Relatórios
| RF | Recurso | Ação | Escopo | Administrador | Coordenador | Professor |
|---|---|---|---|---|---|---|
| RF48 | Relatório de planejamento | Gerar | Institucional | ✓ | ✓ | ✓* |
| RF49 | Relatório de progresso | Gerar | Institucional | ✓ | ✓ | ✓* |
| RF50 | Indicador de desempenho | Gerar | Institucional | ✓ | ✓ | ✓* |

\* O Professor acessa exclusivamente dados relativos ao seu próprio escopo.

### Escopo
```text
Administrador       → Instituição
Coordenador   → Dados sob sua gestão
Professor     → Próprios dados
```

## 3.12 Registro e acompanhamento de planejamentos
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

# 4. Regras gerais de autorização
## 4.1 Princípio de menor privilégio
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

## 4.2 Planejamento
O Administrador possui acesso administrativo, mas não edita o conteúdo pedagógico dos planejamentos dos professores.
O Coordenador atua como responsável pela revisão e acompanhamento.
O Professor é responsável pela criação, manutenção e correção dos próprios planejamentos.

## 4.3 IA
Os três perfis podem utilizar recursos de IA.
A IA funciona como mecanismo de **sugestão**, não como mecanismo de alteração automática dos dados.

## 4.4 Avaliações
O Professor pode criar e preparar avaliações.
A Coordenação é responsável pela decisão de publicação.
A disponibilização ocorre somente após aprovação.

# 5. Permissões ainda pendentes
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