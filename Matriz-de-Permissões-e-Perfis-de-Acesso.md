## 1. Objetivo
Definir, de forma rastreável, quais ações cada perfil do SIPE — **Administrador, Professor e Coordenação** — pode executar sobre as funcionalidades do sistema.

### Base utilizada
A matriz foi construída a partir dos requisitos funcionais e das definições de casos de uso.

> **Observação:** decisões específicas de negócio registradas nesta matriz prevalecem como decisão do projeto, mas devem posteriormente ser refletidas nos requisitos/UML correspondentes quando ainda não estiverem documentadas neles.

## 2. Perfis
### Administrador
Responsável pela administração e personalização do sistema, incluindo usuários, instituição, estrutura acadêmica, banco de conteúdos, calendário, modelos de planejamento, avaliações e configurações institucionais.

O Administrador possui acesso administrativo amplo, porém **não edita o conteúdo pedagógico dos planejamentos dos professores**.

### Professor
Responsável pela elaboração e manutenção de seus próprios planejamentos, avaliações e atividades pedagógicas vinculadas às suas turmas e disciplinas.

### Coordenação
Responsável pela gestão pedagógica, acompanhamento dos professores e revisão dos planejamentos submetidos.

## 3. Legenda de permissões
| Símbolo / ação | Significado |
|---|---|
| `✓` | Permitido |
| `X` | Não permitido |

### Escopo de dados
Quando indicado **próprio**, significa que o usuário atua apenas sobre seus próprios registros.
Quando indicado **sob gestão**, significa registros vinculados às turmas/professores sob responsabilidade da Coordenação.
Quando indicado **institucional**, significa dados da instituição administrada.

# 4. Matriz de permissões
## 4.1 Autenticação e usuários
| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 01 | Cadastrar usuários | RF01 | ✓ | X | X |
| 02 | Autenticar usuário | RF02 | ✓ | ✓ | ✓ |
| 03 | Editar dados de usuários | RF03 | ✓ | X | ✓ |
| 04 | Desativar usuários | RF04 | ✓ | X | ✓ |
| 05 | Definir perfis de acesso | RF05 | ✓ | X | X |

## 4.2 Instituições e sistemas de ensino
| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 06 | Cadastrar instituição de ensino | RF06 | ✓ | X | X |
| 07 | Editar instituição de ensino | RF07 | ✓ | X | X |
| 08 | Associar instituição a sistema educacional | RF08 | ✓ | X | X |
| 09 | Cadastrar diretrizes pedagógicas | RF09 | ✓ | X | X |
| 10 | Integrar sistema de ensino externo | RF10 | ✓ | X | X |

| 64 | Criar contas de professores | RF56 | Criar / Gerenciar | — | A DEFINIR |
| 65 | Definir login de professores | RF57 | Criar / Gerenciar | — | — |
| 66 | Definir senha inicial | RF58 | Criar / Gerenciar | — | — |
| 67 | Redefinir própria senha | RF59 | Executar | Executar | Executar |
| 68 | Ativar conta de professor | RF60 | Gerenciar / Ativar | — | A DEFINIR |
| 69 | Desativar conta de professor | RF61 | Gerenciar / Desativar | — | A DEFINIR |
| 70 | Exigir alteração de senha no primeiro acesso | RF62 | Gerenciar configuração | Executar | Executar |
| 71 | Enviar credenciais ao professor | RF63 | Executar | Receber | A DEFINIR |

## 4.3 Estrutura acadêmica
| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 11 | Cadastrar turmas | RF11 | ✓ | X | ✓ |
| 12 | Cadastrar disciplinas | RF12 | ✓ | X | ✓ |
| 13 | Cadastrar séries | RF13 | ✓ | X | ✓ |
| 14 | Associar professores às turmas | RF14 | ✓ | X | ✓ |
| 15 | Associar professores às disciplinas | RF15 | ✓ | X | ✓ |

## 4.4 Planejamento de aulas
| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 16 | Criar plano de aula | RF16 | X | ✓ | ✓ |
| 17 | Editar plano de aula | RF17 | X | ✓ | X |
| 18 | Excluir plano de aula | RF18 | ✓ | ✓ | ✓ |
| 19 | Duplicar plano de aula | RF19 | X | ✓ | X |
| 20 | Associar conteúdos ao plano | RF20 | X | ✓ | X |
| 21 | Associar objetivos ao plano | RF21 | X | ✓ | X |
| 22 | Anexar materiais ao plano | RF22 | X | ✓ | X |
| 23 | Enviar planejamento para revisão | — (fluxo documentado) | X | ✓ | X |
| 24 | Ajustar planejamento após feedback | RF17 / RF71 / RF74 | X | ✓ | X |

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

## 4.6 Estratégias pedagógicas
| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 32 | Cadastrar estratégias de ensino | RF28 | ✓ | X | ✓ |
| 33 | Associar estratégia ao plano de aula | RF29 | ✓ | X | ✓ |

## 4.7 Avaliações
| # | Funcionalidade | Requisitos | Administrador | Professor | Coordenação |
|---|---|---|---|---|---|
| 34 | Criar avaliação | RF30 | X | ✓ | X |
| 35 | Editar avaliação | RF31 | X | ✓ | X |
| 36 | Excluir avaliação | RF32 | X | ✓ | X |
| 37 | Sugerir questões com IA | RF33 | X | ✓ | X |
| 38 | Associar avaliação ao cronograma | RF34 | X | ✓ | ✓ |
| 39 | Aprovar avaliação para publicação | decisão do projeto | X | X | ✓ |
| 40 | Publicar/disponibilizar avaliação após aprovação | decisão do projeto | X | ✓ | X |
> **Regra validada:** a Coordenação é responsável por decidir se uma avaliação criada pelo Professor pode ser disponibilizada/publicada. A documentação funcional original descreve RF30–RF34, mas não explicita o fluxo de aprovação/publicação; por isso, essa regra é registrada como decisão de negócio do projeto e deve ser incorporada à especificação formal.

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