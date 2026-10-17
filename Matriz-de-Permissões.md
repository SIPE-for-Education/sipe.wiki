## 1. Objetivo
Definir quais **ações funcionais** cada perfil do SIPE pode executar sobre os recursos do sistema, considerando também o **escopo de atuação** de cada perfil.

### Perfis
| Perfil | Responsabilidade |
|---|---|
| **Diretor** | Administração institucional, configuração do sistema e gestão de recursos administrativos. |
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
| | **POST** | `/auth/login` | Autenticar usuário e gerar tokens (Access/Refresh) | Não | Público |
| | **POST** | `/auth/refresh` | Renovar o token de acesso expirado | Sim | Diretor, Coordenador, Professor |
| | **POST** | `/auth/logout` | Invalidar a sessão e revogar os tokens ativos | Sim | Diretor, Coordenador, Professor |
| | **POST** | `/auth/forgot-password` | Gerar credencial temporária/link de recuperação | Não | Público |
| | **PATCH** | `/auth/reset-password` | Redefinir senha esquecida utilizando a credencial temporária | Não | Público (exige validação do token temporário) |
| | **PATCH** | `/auth/change-password` | Redefinir senha de um usuário já logado no sistema | Sim | Diretor, Coordenador, Professor |

## 3.2 Usuários
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| | **POST** | `/users` | Criar nova conta no escopo Institucional | Sim | Diretor |
| | **GET** | `/users` | Listar usuários da instituição | Sim | Diretor, Coordenador |
| | **GET** | `/users/{id}` | Visualizar dados cadastrais de um usuário específico | Sim | Próprio, Diretor |
| | **PUT** | `/users/{id}` | Atualizar dados cadastrais completos | Sim | Próprio, Diretor |
| | **PATCH** | `/users/{id}` | Atualizar dados cadastrais parcialmente | Sim | Próprio, Diretor |
| | **PATCH** | `/users/{id}/status` | Alterar status de acesso | Sim | Diretor |
| | **DELETE** | `/users/{id}` | Excluir ou anonimizar o registro do usuário | Sim | Diretor |

## 3.3 Instituição
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| | **POST** | `/institutions` | Criar nova instituição matriz ou filial (enviando `parent_id`) | Sim | Diretor |
| | **GET** | `/institutions` | Listar instituições e filiais | Sim | Diretor, Coordenador |
| | **GET** | `/institutions/{id}` | Visualizar detalhes de uma instituição ou filial específica | Sim | Diretor, Coordenador, Professor |
| | **GET** | `/institutions/{id}/branches` | Listar apenas as filiais vinculadas a uma matriz específica | Sim | Diretor, Coordenador |
| | **PUT** | `/institutions/{id}` | Atualizar dados completos da instituição | Sim | Diretor |
| | **PATCH** | `/institutions/{id}` | Atualizar dados parcialmente | Sim | Diretor |
| | **PATCH** | `/institutions/{id}/status` | Ativar ou inativar uma matriz/filial operacionalmente | Sim | Diretor |
| | **DELETE** | `/institutions/{id}` | Remover instituição | Sim | Diretor |

## 3.4 Sistema de ensino
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| | **POST** | `/institutions/{id}/integrations` | Associar novo sistema e salvar credenciais/API Keys | Sim | Diretor |
| | **GET** | `/institutions/{id}/integrations` | Listar integrações ativas e seus respectivos status de conexão | Sim | Diretor, Coordenador |
| | **GET** | `/institutions/{id}/integrations/{int_id}` | Detalhes técnicos da integração | Sim | Diretor, Coordenador |
| | **PUT** | `/institutions/{id}/integrations/{int_id}` | Atualizar credenciais de acesso ou URLs de Webhook do parceiro | Sim | Diretor |
| | **PATCH** | `/institutions/{id}/integrations/{int_id}/status` | Pausar ou retomar a integração com o sistema externo | Sim | Diretor, Coordenador |
| | **POST** | `/institutions/{id}/integrations/{int_id}/sync` | Forçar sincronização manual de alunos/notas com o sistema externo | Sim | Diretor, Coordenador |
| | **DELETE** | `/institutions/{id}/integrations/{int_id}` | Desconectar e remover a integração definitivamente | Sim | Diretor |

## 3.5 Estrutura acadêmica
| RF | Método | Endpoint | Função / Recurso | Requer Autorização? | Papéis Autorizados |
| :--- | :--- | :--- | :--- | :--- | :--- |
| | **POST** | `/grades` | Criar nova Série | Sim | Diretor, Coordenador |
| | **GET** | `/grades` | Listar todas as séries cadastradas | Sim | Diretor, Coordenador, Professor |
| | **PUT** | `/grades/{id}` | Editar informações gerais da Série | Sim | Diretor, Coordenador |
| | **DELETE** | `/grades/{id}` | Inativar Série | Sim | Diretor |
| | **POST** | `/subjects` | Criar nova Disciplina | Sim | Diretor, Coordenador |
| | **GET** | `/subjects` | Listar catálogo de disciplinas da instituição | Sim | Diretor, Coordenador, Professor |
| | **PUT** | `/subjects/{id}` | Editar detalhes da disciplina | Sim | Diretor, Coordenador |
| | **DELETE** | `/subjects/{id}` | Inativar Disciplina | Sim | Diretor |

## 3.4 Planejamento de aulas
| RF | Recurso | Ação | Escopo | Diretor | Coordenador | Professor |
|---|---|---|---|---|---|---|
| RF16 | Plano de aula | Criar | Próprio | — | — | ✓ |
| RF17 | Plano de aula | Editar | Próprio | — | — | ✓ |
| RF18 | Plano de aula | Excluir | Próprio / Rascunho | — | — | ✓ |
| RF18 | Plano de aula | Arquivar/Inativar | Sob gestão | ✓ | ✓ | — |
| RF19 | Plano de aula | Duplicar | Próprio | A DEFINIR | A DEFINIR | A DEFINIR |
| RF20 | Plano de aula | Associar conteúdo | Próprio | A DEFINIR | A DEFINIR | ✓ |
| RF21 | Plano de aula | Associar objetivo | Próprio | A DEFINIR | A DEFINIR | ✓ |
| RF22 | Plano de aula | Anexar material | Próprio | A DEFINIR | A DEFINIR | ✓ |

### Regras específicas
- O Professor pode excluir apenas seus próprios planos em estado de **rascunho**.
- Diretor e Coordenador não realizam exclusão definitiva como operação pedagógica; utilizam **arquivamento/inativação**.
- O Diretor não edita o conteúdo pedagógico dos planejamentos dos professores.
- Um planejamento aprovado que necessite de alteração deve retornar ao fluxo de ajuste/revisão.

## 3.5 Inteligência artificial
| RF | Recurso | Ação | Escopo | Diretor | Coordenador | Professor |
|---|---|---|---|---|---|---|
| RF23 | IA | Sugerir conteúdo | Próprio contexto | ✓ | ✓ | ✓ |
| RF24 | IA | Sugerir estratégia | Próprio contexto | ✓ | ✓ | ✓ |
| RF25 | IA | Aceitar sugestão | Próprio contexto | ✓ | ✓ | ✓ |
| RF26 | IA | Rejeitar sugestão | Próprio contexto | ✓ | ✓ | ✓ |
| RF27 | IA | Adaptar sugestão pelo histórico | Próprio contexto | ✓ | ✓ | ✓ |

### Regra
A IA não altera registros automaticamente. A aplicação de qualquer sugestão exige **ação explícita do usuário**.

## 3.6 Estratégias pedagógicas
| RF | Recurso | Ação | Escopo | Diretor | Coordenador | Professor |
|---|---|---|---|---|---|---|
| RF28 | Estratégia de ensino | Criar | Institucional | ✓ | A DEFINIR | A DEFINIR |
| RF29 | Estratégia de ensino | Associar ao plano | Próprio | A DEFINIR | A DEFINIR | A DEFINIR |

## 3.7 Avaliações
| RF | Recurso | Ação | Escopo | Diretor | Coordenador | Professor |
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
| RF | Recurso | Ação | Escopo | Diretor | Coordenador | Professor |
|---|---|---|---|---|---|---|
| RF35 | Cronograma | Criar | Institucional | ✓ | ✓ | ✓ |
| RF36 | Cronograma | Associar conteúdo | Sob gestão / Próprio | ✓ | ✓ | ✓ |
| RF37 | Cronograma | Visualizar por turma | Sob gestão | ✓ | ✓ | ✓ |
| RF38 | Cronograma | Visualizar por disciplina | Sob gestão | ✓ | ✓ | ✓ |

## 3.9 Reposição de aulas
| RF | Recurso | Ação | Escopo | Diretor | Coordenador | Professor |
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
| RF | Recurso | Ação | Escopo | Diretor | Coordenador | Professor |
|---|---|---|---|---|---|---|
| RF44 | Chatbot | Acessar | Próprio | ✓ | ✓ | ✓ |
| RF45 | Chatbot | Consultar sistema | Próprio | ✓ | ✓ | ✓ |
| RF46 | Chatbot | Auxiliar criação de planejamento | Próprio | — | — | ✓ |
| RF47 | Chatbot | Sugerir atividade pedagógica | Próprio | ✓ | ✓ | ✓ |

## 3.11 Relatórios
| RF | Recurso | Ação | Escopo | Diretor | Coordenador | Professor |
|---|---|---|---|---|---|---|
| RF48 | Relatório de planejamento | Gerar | Institucional | ✓ | ✓ | ✓* |
| RF49 | Relatório de progresso | Gerar | Institucional | ✓ | ✓ | ✓* |
| RF50 | Indicador de desempenho | Gerar | Institucional | ✓ | ✓ | ✓* |

\* O Professor acessa exclusivamente dados relativos ao seu próprio escopo.

### Escopo
```text
Diretor       → Instituição
Coordenador   → Dados sob sua gestão
Professor     → Próprios dados
```

## 3.12 Registro e acompanhamento de planejamentos
| RF | Recurso | Ação | Escopo | Diretor | Coordenador | Professor |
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
Diretor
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
O Diretor possui acesso administrativo, mas não edita o conteúdo pedagógico dos planejamentos dos professores.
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
- Permissões administrativas do Diretor sobre avaliações pedagógicas.
- Permissões para duplicação de planejamentos.
- Permissões do Coordenador e Diretor para associar conteúdos, objetivos e materiais.
- Permissões do Professor para registrar faltas, atrasos e eventos excepcionais.
- Permissões sobre atualização do planejamento após reposição.
- Permissões de configuração de notificações pelo Professor.
- Participação do Coordenador na criação e gestão de contas.
- Permissões administrativas relacionadas ao histórico detalhado.
- Escopo exato de integração com sistemas externos.

Essas permissões devem permanecer como `A DEFINIR` até que sejam formalmente decididas.