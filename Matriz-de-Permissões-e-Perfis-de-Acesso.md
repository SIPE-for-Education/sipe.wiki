## 1. Objetivo

Definir, de forma rastreável, quais ações cada perfil do SIPE — **Administrador, Professor e Coordenação** — pode executar sobre as funcionalidades do sistema.

A matriz separa **acesso, visualização, criação, edição, exclusão, aprovação, gerenciamento e execução**, evitando considerar que o acesso a uma funcionalidade implique acesso irrestrito às demais ações.

### Base utilizada

A matriz foi construída a partir:

- dos requisitos funcionais RF01–RF74 fornecidos para o projeto;
- das definições de casos de uso disponíveis na documentação do SIPE;
- das regras de negócio decididas durante a validação da matriz;
- do protótipo de interface fornecido.

Quando uma regra de permissão não é sustentada pelos requisitos/documentos nem foi definida durante a validação, ela permanece como **A DEFINIR**.

> **Observação:** decisões específicas de negócio registradas nesta matriz prevalecem como decisão do projeto, mas devem posteriormente ser refletidas nos requisitos/UML correspondentes quando ainda não estiverem documentadas neles.

---

## 2. Perfis

### Administrador

Responsável pela administração e personalização do sistema, incluindo usuários, instituição, estrutura acadêmica, banco de conteúdos, calendário, modelos de planejamento, avaliações e configurações institucionais.

O Administrador possui acesso administrativo amplo, porém **não edita o conteúdo pedagógico dos planejamentos dos professores**.

### Professor

Responsável pela elaboração e manutenção de seus próprios planejamentos, avaliações e atividades pedagógicas vinculadas às suas turmas e disciplinas.

### Coordenação

Responsável pela gestão pedagógica, acompanhamento dos professores e revisão dos planejamentos submetidos.

---

## 3. Legenda de permissões

| Símbolo / ação | Significado |
|---|---|
| `✓` | Permitido |
| `—` | Não permitido |
| `A DEFINIR` | Regra ainda não determinada com segurança |
| `Acesso` | Pode entrar/acessar a funcionalidade |
| `Visualizar` | Pode consultar dados |
| `Criar` | Pode criar novos registros |
| `Editar` | Pode alterar registros existentes |
| `Excluir` | Pode excluir o registro |
| `Arquivar/Inativar` | Pode retirar o registro da operação sem exclusão definitiva |
| `Aprovar` | Pode aprovar/submeter decisão formal |
| `Executar` | Pode executar uma ação operacional/serviço |

| Símbolo / ação | Significado |
|---|---|
| `NA` | Não permitido |
| `Ler` | Pode consultar dados |
| `Criar` | Pode criar novos registros |
| `Atualizar` | Pode alterar registros existentes |
| `Excluir/Inativar` | Pode excluir ou inativar o registro |

### Escopo de dados

Quando indicado **próprio**, significa que o usuário atua apenas sobre seus próprios registros.

Quando indicado **sob gestão**, significa registros vinculados às turmas/professores sob responsabilidade da Coordenação.

Quando indicado **institucional**, significa dados da instituição administrada.

---

# 4. Matriz de permissões

## 4.1 Autenticação e usuários

| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 01 | Cadastrar usuários | RF01 | Criar / Gerenciar | — | A DEFINIR |
| 02 | Autenticar usuário | RF02 | Acessar / Executar | Acessar / Executar | Acessar / Executar |
| 03 | Editar dados de usuários | RF03 | Visualizar / Editar / Gerenciar | Visualizar / Editar próprios dados permitidos | Visualizar / Editar dados permitidos |
| 04 | Desativar usuários | RF04 | Gerenciar / Desativar | — | A DEFINIR |
| 05 | Definir perfis de acesso | RF05 | Gerenciar | — | — |

## 4.2 Instituições e sistemas de ensino

| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 06 | Cadastrar instituição de ensino | RF06 | Criar / Gerenciar | — | — |
| 07 | Editar instituição de ensino | RF07 | Editar / Gerenciar | — | — |
| 08 | Associar instituição a sistema educacional | RF08 | Gerenciar | Visualizar | Visualizar |
| 09 | Cadastrar diretrizes pedagógicas | RF09 | Criar / Gerenciar | Visualizar | Visualizar |
| 10 | Integrar sistema de ensino externo | RF10 | Executar / Gerenciar | — | A DEFINIR |

## 4.3 Estrutura acadêmica

| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 11 | Cadastrar turmas | RF11 | Criar / Gerenciar | — | A DEFINIR |
| 12 | Cadastrar disciplinas | RF12 | Criar / Gerenciar | — | A DEFINIR |
| 13 | Cadastrar séries | RF13 | Criar / Gerenciar | — | A DEFINIR |
| 14 | Associar professores às turmas | RF14 | Gerenciar | — | Gerenciar |
| 15 | Associar professores às disciplinas | RF15 | Gerenciar | — | Gerenciar |

## 4.4 Planejamento de aulas

| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 16 | Criar plano de aula | RF16 | Acesso / Visualizar; não editar conteúdo pedagógico de professor | Criar próprio | A DEFINIR |
| 17 | Editar plano de aula | RF17 | Visualizar; — para edição pedagógica de plano de professor | Editar próprio | A DEFINIR |
| 18 | Excluir plano de aula | RF18 | A DEFINIR; arquivar/inativar em vez de exclusão | Excluir próprios rascunhos | Arquivar/Inativar |
| 19 | Duplicar plano de aula | RF19 | A DEFINIR | Criar cópia / Executar em próprio contexto | A DEFINIR |
| 20 | Associar conteúdos ao plano | RF20 | A DEFINIR | Criar / Editar próprio | A DEFINIR |
| 21 | Associar objetivos ao plano | RF21 | A DEFINIR | Criar / Editar próprio | A DEFINIR |
| 22 | Anexar materiais ao plano | RF22 | A DEFINIR | Criar / Editar próprio | A DEFINIR |
| 23 | Enviar planejamento para revisão | — (fluxo documentado) | A DEFINIR | Executar | — |
| 24 | Ajustar planejamento após feedback | RF17 / RF71 / RF74 | — para edição pedagógica | Editar próprio / Reenviar | Visualizar / Comentar |

## 4.5 Inteligência artificial

| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 25 | Sugerir conteúdos automaticamente | RF23 | Executar | Executar | Executar |
| 26 | Sugerir estratégias de aula | RF24 | Executar | Executar | Executar |
| 27 | Aceitar sugestões da IA | RF25 | Executar | Executar | Executar |
| 28 | Rejeitar sugestões da IA | RF26 | Executar | Executar | Executar |
| 29 | Adaptar sugestões com base no histórico | RF27 | Executar | Executar | Executar |
| 30 | Utilizar chatbot/IA para auxiliar planejamento | RF44–RF47 | Executar | Executar | Executar |
| 31 | Realizar diagnóstico de sala com IA | RF73 | Executar | Executar | Executar |

> A utilização da IA é permitida aos três perfis conforme decisão do projeto. A IA não altera automaticamente registros: qualquer alteração deve ocorrer mediante ação explícita do usuário.

## 4.6 Estratégias pedagógicas

| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 32 | Cadastrar estratégias de ensino | RF28 | Criar / Gerenciar | A DEFINIR | A DEFINIR |
| 33 | Associar estratégia ao plano de aula | RF29 | A DEFINIR | Criar / Editar próprio | A DEFINIR |

## 4.7 Avaliações

| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 34 | Criar avaliação | RF30 | A DEFINIR | Criar para suas turmas | A DEFINIR |
| 35 | Editar avaliação | RF31 | A DEFINIR | Editar suas avaliações | Visualizar / Revisar |
| 36 | Excluir avaliação | RF32 | A DEFINIR | A DEFINIR | A DEFINIR |
| 37 | Sugerir questões com IA | RF33 | Executar | Executar | Executar |
| 38 | Associar avaliação ao cronograma | RF34 | Gerenciar | Criar / Editar próprias | A DEFINIR |
| 39 | Aprovar avaliação para publicação | decisão do projeto | A DEFINIR | — | Aprovar |
| 40 | Publicar/disponibilizar avaliação após aprovação | decisão do projeto | A DEFINIR | A DEFINIR | Aprovar / Executar |

> **Regra validada:** a Coordenação é responsável por decidir se uma avaliação criada pelo Professor pode ser disponibilizada/publicada. A documentação funcional original descreve RF30–RF34, mas não explicita o fluxo de aprovação/publicação; por isso, essa regra é registrada como decisão de negócio do projeto e deve ser incorporada à especificação formal.

## 4.8 Cronograma

| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 41 | Cadastrar cronograma | RF35 | Criar / Gerenciar | — | Criar / Gerenciar |
| 42 | Associar conteúdos ao cronograma | RF36 | Gerenciar | A DEFINIR | A DEFINIR |
| 43 | Visualizar cronograma por turma | RF37 | Visualizar | Visualizar | Visualizar |
| 44 | Visualizar cronograma por disciplina | RF38 | Visualizar | Visualizar | Visualizar |

## 4.9 Reposição de aulas

| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 45 | Registrar falta de professor | RF39 | Gerenciar | A DEFINIR | Gerenciar |
| 46 | Registrar atraso de professor | RF40 | Gerenciar | A DEFINIR | Gerenciar |
| 47 | Registrar evento excepcional | RF41 | Gerenciar | A DEFINIR | Gerenciar |
| 48 | Sugerir data de reposição | RF42 | Executar | Executar | Executar |
| 49 | Atualizar planejamento após reposição | RF43 | A DEFINIR | Executar / Editar próprio | A DEFINIR |

> **Regra validada:** reposição segue o fluxo Professor solicita/registra e Coordenação aprova/gerencia.

## 4.10 Chatbot

| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 50 | Acessar chatbot | RF44 | Executar | Executar | Executar |
| 51 | Consultar dúvidas sobre o sistema | RF45 | Executar | Executar | Executar |
| 52 | Auxiliar criação de planejamento | RF46 | Executar | Executar | Executar |
| 53 | Sugerir atividades pedagógicas | RF47 | Executar | Executar | Executar |

## 4.11 Relatórios

| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 54 | Gerar relatório de planejamento | RF48 | Executar / Visualizar institucional | Executar / Visualizar próprios | Executar / Visualizar sob gestão |
| 55 | Gerar relatório de progresso de conteúdo | RF49 | Executar / Visualizar institucional | Executar / Visualizar próprios | Executar / Visualizar sob gestão |
| 56 | Gerar indicadores de desempenho | RF50 | Executar / Visualizar institucional | Executar / Visualizar próprios | Executar / Visualizar sob gestão |

> **Regra validada:** os três perfis possuem acesso a relatórios, porém o Professor fica restrito aos próprios dados, a Coordenação aos dados sob sua gestão e o Administrador ao escopo institucional.

## 4.12 Notificações

| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 57 | Notificar prazos | RF51 | Receber / Gerenciar configuração | Receber / Visualizar | Receber / Visualizar |
| 58 | Notificar avaliações | RF52 | Receber / Gerenciar configuração | Receber / Visualizar | Receber / Visualizar |
| 59 | Notificar reposição/falta | RF53 | Receber / Gerenciar configuração | Receber / Visualizar | Receber / Visualizar |
| 60 | Configurar notificações | decisão do projeto | Gerenciar | A DEFINIR | Gerenciar |

> **Regra validada:** o sistema gera as notificações; Administrador e Coordenação podem gerenciar/configurar esse mecanismo.

## 4.13 Acesso

| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 61 | Acesso via navegador web | RF54 | Acessar | Acessar | Acessar |
| 62 | Acesso via aplicativo móvel | RF55 | Acessar | Acessar | Acessar |
| 63 | Aplicar permissões conforme perfil | RF05 / RF54–RF55 | Gerenciar | Receber | Receber |

## 4.14 Gestão de login de professores

| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 64 | Criar contas de professores | RF56 | Criar / Gerenciar | — | A DEFINIR |
| 65 | Definir login de professores | RF57 | Criar / Gerenciar | — | — |
| 66 | Definir senha inicial | RF58 | Criar / Gerenciar | — | — |
| 67 | Redefinir própria senha | RF59 | Executar | Executar | Executar |
| 68 | Ativar conta de professor | RF60 | Gerenciar / Ativar | — | A DEFINIR |
| 69 | Desativar conta de professor | RF61 | Gerenciar / Desativar | — | A DEFINIR |
| 70 | Exigir alteração de senha no primeiro acesso | RF62 | Gerenciar configuração | Executar | Executar |
| 71 | Enviar credenciais ao professor | RF63 | Executar | Receber | A DEFINIR |

## 4.15 Registro de planejamentos

| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 72 | Registrar planejamento em aba específica | RF64 | Visualizar / Gerenciar tecnicamente | Executar / Registrar próprio | Visualizar |
| 73 | Registrar data de entrega | RF65 | Visualizar | Sistema registra automaticamente | Visualizar |
| 74 | Registrar horário de entrega | RF66 | Visualizar | Sistema registra automaticamente | Visualizar |
| 75 | Registrar disciplina no planejamento | RF67 | Visualizar / Gerenciar estrutura | Criar / Editar próprio | Visualizar |
| 76 | Registrar turma no planejamento | RF68 | Visualizar / Gerenciar estrutura | Criar / Editar próprio | Visualizar |
| 77 | Visualizar planejamentos cadastrados | RF69 | Visualizar institucional | Visualizar próprios | Visualizar sob gestão |
| 78 | Exibir status do plano | RF70 | Visualizar / Gerenciar tecnicamente | Visualizar próprios | Visualizar sob gestão |
| 79 | Inserir comentários/apontamentos técnicos | RF71 | A DEFINIR | — | Executar |
| 80 | Notificar professor sobre ajuste | RF72 | A DEFINIR | Receber | Executar |
| 81 | Realizar diagnóstico estratégico com IA | RF73 | Executar | Executar | Executar |
| 82 | Reenviar plano editado mantendo histórico | RF74 | Visualizar histórico | Executar / Reenviar próprio | Visualizar histórico |

---

# 5. Rastreabilidade RF01–RF74

| Requisito | Funcionalidade | Administrador | Professor | Coordenação |
|---|---|---|---|---|
| RF01 | Cadastro de usuários | Criar/Gerenciar | — | A DEFINIR |
| RF02 | Autenticação | Executar | Executar | Executar |
| RF03 | Edição de usuários | Editar/Gerenciar | Editar próprios dados permitidos | Editar dados permitidos |
| RF04 | Desativação de usuários | Gerenciar | — | A DEFINIR |
| RF05 | Perfis de acesso | Gerenciar | Receber | Receber |
| RF06 | Cadastro de instituições | Criar/Gerenciar | — | — |
| RF07 | Edição de instituições | Editar/Gerenciar | — | — |
| RF08 | Associação instituição/sistema educacional | Gerenciar | Visualizar | Visualizar |
| RF09 | Diretrizes pedagógicas | Criar/Gerenciar | Visualizar | Visualizar |
| RF10 | Integração com sistema externo | Executar/Gerenciar | — | A DEFINIR |
| RF11 | Cadastro de turmas | Criar/Gerenciar | — | A DEFINIR |
| RF12 | Cadastro de disciplinas | Criar/Gerenciar | — | A DEFINIR |
| RF13 | Cadastro de séries | Criar/Gerenciar | — | A DEFINIR |
| RF14 | Associação professor/turma | Gerenciar | — | Gerenciar |
| RF15 | Associação professor/disciplina | Gerenciar | — | Gerenciar |
| RF16 | Criação de planos | Acesso/Visualização | Criar próprio | A DEFINIR |
| RF17 | Edição de planos | Visualizar | Editar próprio | A DEFINIR |
| RF18 | Exclusão de planos | A DEFINIR / Arquivar | Excluir rascunho próprio | Arquivar/Inativar |
| RF19 | Duplicação de planos | A DEFINIR | Executar próprio | A DEFINIR |
| RF20 | Associação de conteúdos | A DEFINIR | Criar/Editar próprio | A DEFINIR |
| RF21 | Associação de objetivos | A DEFINIR | Criar/Editar próprio | A DEFINIR |
| RF22 | Anexo de materiais | A DEFINIR | Criar/Editar próprio | A DEFINIR |
| RF23 | Sugestão automática de conteúdos | Executar | Executar | Executar |
| RF24 | Sugestão automática de estratégias | Executar | Executar | Executar |
| RF25 | Aceitação de sugestões | Executar | Executar | Executar |
| RF26 | Rejeição de sugestões | Executar | Executar | Executar |
| RF27 | Adaptação por histórico | Executar | Executar | Executar |
| RF28 | Cadastro de estratégias | Criar/Gerenciar | A DEFINIR | A DEFINIR |
| RF29 | Associação de estratégias | A DEFINIR | Criar/Editar próprio | A DEFINIR |
| RF30 | Criação de avaliações | A DEFINIR | Criar próprias | A DEFINIR |
| RF31 | Edição de avaliações | A DEFINIR | Editar próprias | Visualizar/Revisar |
| RF32 | Exclusão de avaliações | A DEFINIR | A DEFINIR | A DEFINIR |
| RF33 | Sugestão automática de questões | Executar | Executar | Executar |
| RF34 | Associação avaliação/cronograma | Gerenciar | Criar/Editar próprias | A DEFINIR |
| RF35 | Cadastro de cronogramas | Gerenciar | — | Gerenciar |
| RF36 | Associação conteúdo/cronograma | Gerenciar | A DEFINIR | A DEFINIR |
| RF37 | Visualização cronograma por turma | Visualizar | Visualizar | Visualizar |
| RF38 | Visualização cronograma por disciplina | Visualizar | Visualizar | Visualizar |
| RF39 | Registro de faltas | Gerenciar | A DEFINIR | Gerenciar |
| RF40 | Registro de atrasos | Gerenciar | A DEFINIR | Gerenciar |
| RF41 | Eventos excepcionais | Gerenciar | A DEFINIR | Gerenciar |
| RF42 | Sugestão de reposição | Executar | Executar | Executar |
| RF43 | Atualização após reposição | A DEFINIR | Executar/Editar próprio | A DEFINIR |
| RF44 | Chatbot integrado | Executar | Executar | Executar |
| RF45 | Dúvidas sobre o sistema | Executar | Executar | Executar |
| RF46 | Auxílio à criação de planejamentos | Executar | Executar | Executar |
| RF47 | Sugestão de atividades | Executar | Executar | Executar |
| RF48 | Relatórios de planejamento | Institucional | Próprios | Sob gestão |
| RF49 | Relatórios de progresso | Institucional | Próprios | Sob gestão |
| RF50 | Indicadores de desempenho | Institucional | Próprios | Sob gestão |
| RF51 | Notificações de prazos | Gerenciar/Receber | Receber | Receber |
| RF52 | Notificações de avaliações | Gerenciar/Receber | Receber | Receber |
| RF53 | Notificações de reposição/falta | Gerenciar/Receber | Receber | Receber |
| RF54 | Acesso web | Acessar | Acessar | Acessar |
| RF55 | Acesso móvel | Acessar | Acessar | Acessar |
| RF56 | Criar contas de professores | Criar/Gerenciar | — | A DEFINIR |
| RF57 | Definir login de professores | Gerenciar | — | — |
| RF58 | Definir senha inicial | Gerenciar | — | — |
| RF59 | Redefinir senha | Executar | Executar | Executar |
| RF60 | Ativar contas de professores | Gerenciar | — | A DEFINIR |
| RF61 | Desativar contas de professores | Gerenciar | — | A DEFINIR |
| RF62 | Alteração de senha no primeiro acesso | Gerenciar configuração | Executar | Executar |
| RF63 | Envio de credenciais | Executar | Receber | A DEFINIR |
| RF64 | Registro de planejamentos | Gerenciar tecnicamente/Visualizar | Registrar próprio | Visualizar |
| RF65 | Registro da data de entrega | Visualizar | Sistema registra | Visualizar |
| RF66 | Registro do horário de entrega | Visualizar | Sistema registra | Visualizar |
| RF67 | Registro da disciplina | Gerenciar estrutura/Visualizar | Criar/Editar próprio | Visualizar |
| RF68 | Registro da turma | Gerenciar estrutura/Visualizar | Criar/Editar próprio | Visualizar |
| RF69 | Visualização dos planejamentos | Institucional | Próprios | Sob gestão |
| RF70 | Status do plano | Visualizar/Gerenciar tecnicamente | Próprios | Sob gestão |
| RF71 | Comentários/apontamentos técnicos | A DEFINIR | — | Executar |
| RF72 | Notificação de ajuste | A DEFINIR | Receber | Executar |
| RF73 | Diagnóstico estratégico por IA | Executar | Executar | Executar |
| RF74 | Reenvio com histórico de versões | Visualizar | Executar/Reenviar próprio | Visualizar |

---

# 6. Relação com RNF

| RNF | Aplicação na matriz de permissões |
|---|---|
| RNF03 — Criptografia de dados sensíveis | Dados sensíveis de usuários e credenciais não devem ser expostos por permissões comuns. O acesso deve ocorrer somente pelas funções autorizadas. |
| RNF04 — Controle de acesso por perfil | É a base direta da matriz: cada operação deve ser autorizada conforme Administrador, Professor ou Coordenação. |
| RNF10 — Integridade dos dados | Operações de edição, exclusão, arquivamento e aprovação devem respeitar vínculos e estados dos registros para impedir alterações inconsistentes. |
| RNF11 — Logs de uso | Ações relevantes de usuários devem ser registradas para rastreabilidade e segurança. |
| RNF19 — Conformidade com LGPD | O acesso deve seguir o princípio de necessidade: Professor acessa seus próprios dados; Coordenação acessa dados sob gestão; Administrador possui escopo institucional. |
| RNF20 — Registro imutável de data/hora das alterações | O registro oficial de data/hora das alterações deve ser preservado de forma imutável, independentemente da política de retenção do histórico detalhado. |

---

# 7. Regras de acesso identificadas

1. Existem somente três perfis oficiais: **Administrador, Professor e Coordenação**.
2. O Professor trabalha principalmente sobre seus próprios planejamentos e avaliações vinculadas às suas turmas.
3. O Professor pode excluir **apenas seus próprios planejamentos em estado de rascunho**.
4. Coordenação e Administrador não devem apagar definitivamente o planejamento como operação pedagógica; a regra definida é **arquivar/inativar**.
5. Um planejamento aprovado que precise de alteração deve voltar ao fluxo de ajuste/revisão.
6. A Coordenação é responsável pela avaliação dos planejamentos submetidos.
7. A Coordenação pode inserir comentários e solicitar ajustes.
8. O Professor pode corrigir o planejamento após feedback e reenviá-lo.
9. O Administrador administra a configuração institucional e a personalização do sistema, incluindo banco de conteúdos, calendário, modelos de planejamento e avaliações.
10. O Administrador **não edita o conteúdo pedagógico dos planejamentos dos professores**.
11. Os três perfis podem utilizar recursos de IA.
12. A IA não deve alterar dados automaticamente; a aplicação de uma sugestão exige ação explícita do usuário.
13. Administrador e Coordenação podem homologar materiais.
14. Todos os perfis podem enviar materiais.
15. Relatórios são acessíveis pelos três perfis, mas com escopo diferente:
    - Professor: próprios dados;
    - Coordenação: dados sob sua gestão;
    - Administrador: dados institucionais.
16. A Coordenação decide sobre a publicação/disponibilização de avaliações criadas por Professores.
17. A reposição segue o fluxo de solicitação/registro pelo Professor e gestão/aprovação pela Coordenação.
18. Notificações são geradas pelo sistema; Administrador e Coordenação podem gerenciar sua configuração.
19. O histórico detalhado é mantido por **7 dias** para evitar acúmulo.
20. Após 7 dias, o histórico detalhado pode ser removido, permanecendo o **registro oficial** necessário.
21. O registro oficial de data/hora e demais metadados exigidos pelo RNF20 não deve ser confundido com o histórico detalhado temporário.
22. Nenhum perfil novo foi criado.

---

# 8. Pontos que dependem de decisão do projeto

Os itens abaixo permanecem `A DEFINIR` porque os requisitos funcionais disponíveis não estabelecem claramente a permissão e as respostas fornecidas não determinaram todas essas combinações:

- Permissão da Coordenação para cadastrar/editar turmas, disciplinas e séries.
- Permissão de Professor/Coordenação para cadastrar estratégias de ensino.
- Permissão de exclusão de avaliações.
- Permissões específicas do Administrador sobre avaliações pedagógicas.
- Permissões detalhadas para duplicação de planejamentos.
- Permissões detalhadas para associação de conteúdos, objetivos e materiais por Coordenação/Administrador.
- Permissões detalhadas para registro de faltas, atrasos e eventos excepcionais pelo Professor.
- Permissões específicas sobre atualização do planejamento após reposição.
- Permissões de configuração de notificações pelo Professor.
- Participação da Coordenação na criação e gestão de contas de professores.
- Escopo de integração com sistemas externos.
- Permissões administrativas específicas sobre o histórico detalhado.

Esses pontos não devem ser implementados como regra definitiva enquanto não forem formalmente decididos.

---

## Observação sobre histórico e RNF20

A regra de retenção de **7 dias** deve ser interpretada como política para o **histórico detalhado**, e não como autorização para apagar o registro oficial exigido pelo RNF20.

O projeto deve manter separadas, conceitualmente:

- **Histórico detalhado:** informações temporárias de versões, alterações e feedbacks, sujeitas à retenção definida de 7 dias;
- **Registro oficial/auditável:** metadados obrigatórios, como data e hora das alterações/entregas, que devem permanecer íntegros e imutáveis conforme o requisito.

