## 1. Objetivo

Definir quais **ações funcionais** cada perfil do SIPE pode executar sobre os recursos do sistema, considerando também o **escopo de atuação** de cada perfil.

### Perfis

| Perfil | Responsabilidade |
|---|---|
| **Diretor** | Administração institucional, configuração do sistema e gestão de recursos administrativos. |
| **Coordenador** | Gestão pedagógica, acompanhamento dos professores, revisão de planejamentos e gestão dos processos sob sua responsabilidade. |
| **Professor** | Criação e manutenção dos próprios planejamentos, avaliações e atividades pedagógicas vinculadas às suas turmas e disciplinas. |

---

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

---

# 3. Matriz de permissões

## 3.1 Autenticação e gestão de acessos

| RF | Recurso | Ação | Escopo | Diretor | Coordenador | Professor |
|---|---|---|---|---|---|---|
| RF01 | Usuário | Criar conta | Institucional | ✓ | A DEFINIR | — |
| RF02 | Usuário | Autenticar | Próprio | ✓ | ✓ | ✓ |
| RF03 | Credencial | Gerenciar credencial temporária | Próprio | ✓ | A DEFINIR | A DEFINIR |
| RF04 | Usuário | Atualizar dados cadastrais | Próprio | ✓ | ✓ | ✓ |
| RF04 | Credencial | Redefinir senha | Próprio | ✓ | ✓ | ✓ |
| RF05 | Usuário | Alterar status de acesso | Institucional | ✓ | A DEFINIR | — |

## 3.2 Instituição e sistema de ensino

| RF | Recurso | Ação | Escopo | Diretor | Coordenador | Professor |
|---|---|---|---|---|---|---|
| RF06 | Instituição | Criar | Institucional | ✓ | — | — |
| RF07 | Instituição | Editar | Institucional | ✓ | — | — |
| RF08 | Instituição ↔ Sistema educacional | Associar | Institucional | ✓ | — | — |
| RF09 | Diretriz pedagógica | Criar | Institucional | A DEFINIR | A DEFINIR | — |
| RF10 | Sistema educacional externo | Integrar | Institucional | ✓ | A DEFINIR | — |

## 3.3 Estrutura acadêmica

| RF | Recurso | Ação | Escopo | Diretor | Coordenador | Professor |
|---|---|---|---|---|---|---|
| RF11 | Turma | Criar | Institucional | A DEFINIR | A DEFINIR | — |
| RF12 | Disciplina | Criar | Institucional | A DEFINIR | A DEFINIR | — |
| RF13 | Série | Criar | Institucional | A DEFINIR | A DEFINIR | — |
| RF14 | Professor ↔ Turma | Associar | Institucional | A DEFINIR | A DEFINIR | — |
| RF15 | Professor ↔ Disciplina | Associar | Institucional | A DEFINIR | A DEFINIR | — |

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

## 3.12 Notificações

| RF | Recurso | Ação | Responsável |
|---|---|---|---|
| RF51 | Notificação | Enviar aviso de prazo | SISTEMA |
| RF52 | Notificação | Enviar aviso de avaliação | SISTEMA |
| RF53 | Notificação | Enviar aviso de reposição/falta | SISTEMA |

### Configuração

| Recurso | Ação | Diretor | Coordenador | Professor |
|---|---|---|---|---|
| Notificações | Gerenciar configuração | ✓ | ✓ | A DEFINIR |

## 3.13 Acesso

| RF | Recurso | Ação | Diretor | Coordenador | Professor |
|---|---|---|---|---|---|
| RF54 | Sistema | Acessar via navegador | ✓ | ✓ | ✓ |

## 3.14 Registro e acompanhamento de planejamentos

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

## 4.1 Princípio de escopo

Uma permissão não deve ser interpretada apenas como:

```text
Professor = EDITAR
```

e sim como:

```text
Professor
    → EDITAR
    → Planejamento
    → Próprio
```

Isso evita que uma permissão concedida a um Professor seja interpretada como autorização para alterar recursos de outros professores.

## 4.2 Princípio de menor privilégio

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

## 4.3 Planejamento

O Diretor possui acesso administrativo, mas não edita o conteúdo pedagógico dos planejamentos dos professores.

O Coordenador atua como responsável pela revisão e acompanhamento.

O Professor é responsável pela criação, manutenção e correção dos próprios planejamentos.

## 4.4 IA

Os três perfis podem utilizar recursos de IA.

A IA funciona como mecanismo de **sugestão**, não como mecanismo de alteração automática dos dados.

## 4.5 Avaliações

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