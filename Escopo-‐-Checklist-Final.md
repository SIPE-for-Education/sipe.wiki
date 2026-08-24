# PROJETO SIPE — ESCOPO E CHECKLIST FINAL DO PROJETO

> **Documento Oficial de Alinhamento de Escopo e Entrega Final**  
> **Data Limite de Homologação:** 27/11/2026  
> **Repositório:** Projeto SIPE (Sistema Integrado de Planejamento Educacional)

---

## Escopo Realista da Entrega

O desenvolvimento do **PROJETO SIPE** está estruturado em três níveis de prioridade estratégica para garantir a entrega de um *Minimum Viable Product* (MVP) sólido, funcional e de alto valor agregado dentro do semestre letivo.

### 🔴 Nível 1 — Mínimo Viável & Obrigatório (Core MVP)
*Entregáveis essenciais e obrigatórios para a demonstração final da solução.*

| Módulo / Funcionalidade | Descrição / Objetivo |
| :--- | :--- |
| **Autenticação & Autorização** | Login seguro, gestão de sessões e controle de acesso baseado em perfis (RBAC). |
| **Estrutura Acadêmica** | Cadastros base (Cursos, Disciplinas, Turmas, Professores e Alunos). |
| **Planejamento Acadêmico** | Módulo para elaboração e estruturação dos planos de ensino. |
| **Registro de Planejamento** | Acompanhamento diário e registro de aulas executadas. |
| **Avaliações** | Gestão de notas, rubricas, exames e critérios de avaliação. |
| **Cronograma** | Visualização temporal de entregas, aulas e eventos acadêmicos. |
| **Interface Web** | Frontend completo, intuitivo e responsivo para os atores do sistema. |
| **IA Demonstrável** | Assistência por Inteligência Artificial integrada e operacional para demonstração. |
| **Fluxo de Aprovação** | Workflow de validação e aprovação dos planejamentos por coordenadores. |
| **Banco de Dados Modelado** | Modelagem conceitual, lógica e física em conformidade com as regras de negócio. |
| **DDL (Data Definition Language)** | Scripts de criação e estrutura do banco de dados relacional. |
| **Segurança Básica** | Sanitização de entradas, proteção contra vulnerabilidades OWASP top 10. |
| **Conformidade LGPD** | Consentimento, privacidade por design e tratamento adequado de dados pessoais. |
| **Suíte de Testes** | Validação funcional automatizada/manual das rotas críticas. |

---

### 🟡 Nível 2 — Implementação Complementar (Diferenciais)
*Funcionalidades agregadas que enriquecem a experiência e complementam os fluxos principais.*

* [ ] **Reposição de Aulas:** Gestão de agendamentos e solicitação de reposições.
* [ ] **Chatbot de Suporte:** Assistente virtual interativo para dúvidas rápidas e navegação.
* [ ] **Relatórios & Analytics:** Dashboards analíticos de desempenho e acompanhamento.
* [ ] **Central de Notificações:** Avisos em tempo real dentro do sistema.
* [ ] **Disparo de E-mails:** Notificações transacionais (recuperação de senha, aprovações).
* [ ] **Histórico Avançado:** Trilha de auditoria detalhada sobre alterações nos dados.

---

### 🔵 Nível 3 — Rastreabilidade & Roadmap Futuro (Backlog Futuro)
*Requisitos documentados e rastreados, mas com escopo diferido para versões pós-semestre.*

> [!NOTE]  
> Estes itens possuem especificação técnica mantida no backlog, mas não fazem parte do compromisso de implementação imediata.

-  **RF55 — Aplicativo Móvel:** Suporte nativo para plataformas iOS e Android.
-  **Integrações Externas:** APIs de conexão com Ambientes Virtuais de Aprendizagem (AVAs) terceiros.
-  **Escalabilidade Avançada:** Arquitetura para balanceamento de carga e alta volumetria.
-  **Monitoramento em Produção:** Métricas de APM, telemetria e observabilidade em tempo real.
-  **Sincronização Offline Completa:** Suporte a PWA com persistência local e *background sync*.
-  **Disponibilidade Real 24/7:** SLA de infraestrutura corporativa de alta disponibilidade.
-  **Backup de Produção:** Rotinas automatizadas de *disaster recovery* e réplica geográfica.

---

## ****Checklist Final de Entrega — 27/11/2026

### 🎨 1. Produto & Proposta de Valor
- [ ] Problema e proposta de valor devidamente documentados.
- [ ] Escopo final consolidado e aprovado.
- [ ] MVP demonstrável e funcional sem impedimentos.
- [ ] Fluxos principais (*happy paths*) totalmente operacionais.
- [ ] Interface gráfica final revisada quanto a Usabilidade (UX/UI).

### 📑 2. Gestão de Requisitos
- [ ] Requisitos Funcionais (**RF01–RF74**) rastreados e validados.
- [ ] Requisitos Funcionais não implementados devidamente justificados no mapa de rastreabilidade.
- [ ] Requisitos Não Funcionais (**RNF01–RNF23**) validados.
- [ ] Critérios de aceite devidamente atendidos e homologados.

### 💻 3. Frontend
- [ ] Estruturação HTML final em conformidade com padrões semânticos.
- [ ] Estilização CSS refinada, modular e sem inconsistências.
- [ ] Scripts JavaScript otimizados e sem erros de execução no console.
- [ ] Fluxo de navegação fluido entre as visões do sistema.
- [ ] Formulários validados (cliente/servidor) com feedbacks visuais claros.
- [ ] Layout responsivo testado em múltiplas resoluções (*desktop*, *tablet*, *mobile*).
- [ ] Suporte e alternância do Tema Claro/Escuro (*Dark/Light mode*) homologados.

### 🗄️ 4. Engenharia de Dados
- [ ] Diagramas **MER / DER** atualizados no repositório.
- [ ] Modelo Lógico de Dados documentado.
- [ ] Scripts **DDL** (Criação de Tabelas, Índices, *Constraints*) revisados.
- [ ] Chaves Primárias (PKs) e Estrangeiras (FKs) auditadas.
- [ ] Integridade referencial e validação de restrições de dados executadas.

### 🛡️ 5. Segurança & Governança
- [ ] Módulo de Autenticação validado e protegido.
- [ ] Controle de Autorização e Granularidade por Perfis configurado.
- [ ] Criptografia/Hashing para proteção de dados sensíveis e senhas.
- [ ] Registro de Logs do sistema implementado.
- [ ] Histórico e trilha de auditoria de alterações operacionais.
- [ ] Adequação às diretrizes da **LGPD** (Privacidade, Consentimento, Exclusão).

### 🧪 6. Qualidade & Testes
- [ ] Execução de baterias de testes funcionais.
- [ ] Mapeamento e correção de bugs críticos/bloqueantes.
- [ ] Avaliação de desempenho e tempo de resposta das rotas principais.
- [ ] Feedback visual de carregamento e estado de erro (*Toast*, *Spinners*, *Alerts*).
- [ ] Mecanismos de tratamento e recuperação graciosa após falhas.

### 📚 7. Documentação Técnico-Acadêmica
- [ ] Documento de Requisitos atualizado no repositório.
- [ ] Arquitetura da Solução detalhada (Diagramas de Componentes/Implantação).
- [ ] Dicionário do Banco de Dados atualizado.
- [ ] Mapeamento dos Fluxos do Usuário e diagramas de sequência.
- [ ] Manual / Guia do Usuário final disponibilizado.
- [ ] Histórico e memórias das *Sprints* registradas.
- [ ] Repositório do GitHub organizado, limpo e com *Commits* padronizados.

### 🎤 8. Apresentação & Homologação
- [ ] Roteiro e *script* da apresentação elaborados.
- [ ] Apresentação gráfica (Slides) concluída.
- [ ] Ambiente e massa de dados de demonstração (*Demo*) devidamente preparados.
- [ ] Massa de dados pré-carregada para cenários de teste reais.
- [ ] Ensaio e validação do tempo do fluxo principal.
- [ ] Plano B estruturado e testado para potenciais contingências durante a *Demo*.
- [ ] Atribuições e papéis de cada integrante alinhados para a banca.