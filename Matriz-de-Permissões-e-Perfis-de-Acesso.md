## 1. Objetivo
Definir, de forma rastreável, quais ações cada perfil do SIPE — **Administrador, Professor e Coordenação** — pode executar sobre as funcionalidades do sistema.

### Base utilizada
A matriz foi construída a partir dos requisitos funcionais e das definições de casos de uso.

> **Observação:** decisões específicas de negócio registradas nesta matriz prevalecem como decisão do projeto, mas devem posteriormente ser refletidas nos requisitos/UML correspondentes quando ainda não estiverem documentadas neles.

## 2. Perfis
### Diretor
Responsável pela administração e personalização da instituição, incluindo usuários, instituição, estrutura acadêmica, banco de conteúdos, calendário, modelos de planejamento, avaliações e configurações institucionais.

O Administrador possui acesso administrativo amplo, porém **não edita o conteúdo pedagógico dos planejamentos dos professores**.

### Professor
Responsável pela elaboração e manutenção de seus próprios planejamentos, avaliações e atividades pedagógicas vinculadas às suas turmas e disciplinas.

### Coordenação
Responsável pela gestão pedagógica, acompanhamento dos professores e revisão dos planejamentos submetidos.

# 4. Matriz de permissões
| # | Módulo | Ação | Diretor | Professor | Coordenação |
|---|---|---|---|---|---|
| 001 | Instituição de ensino | CRUD | Nenhum Acesso | Nenhum Acesso |
| 002 | Associação entre instituição e sistema educacional | CRUD | Nenhum Acesso | Nenhum Acesso|
| 003 | Usuários | CRD | RU(Itself)| R(Itself/Professores) |
| 004 | Autenticação | CRD | CRD | CRD |
| 005 | Estrutura acadêmica | CRUD | Nenhum Acesso | CRUD |
| 006 | Planejamento de aulas | Nenhuma Acesso | CRUD | R |
| 007 | Avaliações | Nenhum Acesso | CRUD | R |
| 008 | Associar avaliação ao cronograma | 

## 4.7 
| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 37 | Sugerir questões com IA | RF33 | X | ✓ | X |
| 38 | Associar avaliação ao cronograma | RF34 | X | ✓ | ✓ |
| 39 | Aprovar avaliação para publicação | decisão do projeto | X | X | ✓ |
| 40 | Publicar/disponibilizar avaliação após aprovação | decisão do projeto | X | ✓ | X |
> **Regra validada:** a Coordenação é responsável por decidir se uma avaliação criada pelo Professor pode ser disponibilizada/publicada. A documentação funcional original descreve RF30–RF34, mas não explicita o fluxo de aprovação/publicação; por isso, essa regra é registrada como decisão de negócio do projeto e deve ser incorporada à especificação formal.

## 4.6 Estratégias pedagógicas
| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 32 | Cadastrar estratégias de ensino | RF28 | ✓ | X | ✓ |
| 33 | Associar estratégia ao plano de aula | RF29 | ✓ | X | ✓ |

## 4.5 Inteligência artificial
| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 25 | Sugerir conteúdos automaticamente | RF23 | ✓ | ✓ | ✓ |
| 26 | Sugerir estratégias de aula | RF24 | ✓ | ✓ | ✓ |
| 27 | Aceitar sugestões da IA | RF25 | ✓ | ✓ | ✓ |
| 28 | Rejeitar sugestões da IA | RF26 | ✓ | ✓ | ✓ |
| 29 | Adaptar sugestões com base no histórico | RF27 | ✓ | ✓ | ✓ |
| 30 | Utilizar chatbot/IA para auxiliar planejamento | RF44–RF47 | ✓ | ✓ |  ✓ |
| 31 | Realizar diagnóstico de sala com IA | RF73 | ✓ | ✓ | ✓ |
> A utilização da IA é permitida aos três perfis conforme decisão do projeto. A IA não altera automaticamente registros: qualquer alteração deve ocorrer mediante ação explícita do usuário.




## 4.8 Cronograma
| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 41 | Cadastrar cronograma | RF35 | ✓ | ✓ | ✓ |
| 42 | Associar conteúdos ao cronograma | RF36 | ✓ | ✓ | ✓ |
| 43 | Visualizar cronograma por turma | RF37 | ✓ | ✓ | ✓ |
| 44 | Visualizar cronograma por disciplina | RF38 | ✓ | ✓ | ✓ |

## 4.9 Reposição de aulas
| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 45 | Registrar falta de professor | RF39 | ✓ | X | ✓ |
| 46 | Registrar atraso de professor | RF40 | ✓ | X | ✓ |
| 47 | Registrar evento excepcional | RF41 | ✓ | ✓ | ✓ |
| 48 | Sugerir data de reposição | RF42 | ✓ | ✓ | ✓ |
| 49 | Atualizar planejamento após reposição | RF43 | X | ✓ | ✓ |
> **Regra validada:** reposição segue o fluxo Professor solicita/registra e Coordenação aprova/gerencia.

## 4.10 Chatbot
| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 50 | Acessar chatbot | RF44 | ✓ | ✓ | ✓ |
| 51 | Consultar dúvidas sobre o sistema | RF45 | ✓ | ✓ | ✓ |
| 52 | Auxiliar criação de planejamento | RF46 | X | ✓ | X |
| 53 | Sugerir atividades pedagógicas | RF47 | ✓ | ✓ | ✓ |

## 4.11 Relatórios
| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 54 | Gerar relatório de planejamento | RF48 | ✓ | X | ✓ |
| 55 | Gerar relatório de progresso de conteúdo | RF49 | ✓ | X | ✓ |
| 56 | Gerar indicadores de desempenho | RF50 | ✓ | X | ✓ |
> **Regra validada:** os três perfis possuem acesso a relatórios, porém o Professor fica restrito aos próprios dados, a Coordenação aos dados sob sua gestão e o Administrador ao escopo institucional.

# 5. Regras de acesso identificadas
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

# 6. Pontos que dependem de decisão do projeto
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