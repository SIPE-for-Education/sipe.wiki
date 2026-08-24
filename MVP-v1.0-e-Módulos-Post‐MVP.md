## 1. Módulos que entram no MVP v1.0 

### Módulo A — Autenticação, Usuários e Gestão de Contas

**Requisitos:** RF01 a RF05 + RF56 a RF63.

**Entregável:**

* Cadastro e login com segurança utilizando JWT/Spring Security.
* Controle de perfis:

  * Administrador;
  * Professor;
  * Coordenação.
* Fluxo de senha temporária no primeiro acesso.

---

### Módulo B — Estrutura Acadêmica Básica 

**Requisitos:** RF06 a RF08 (Instituições) + RF11 a RF15 (Turmas, Disciplinas, Séries e Vínculos).

**Entregável:**

* Base de dados para estrutura acadêmica.
* Associação de professor a uma turma.
* Associação de professor a uma disciplina.
* Estruturação das séries e vínculos acadêmicos.

---

### Módulo C — Core de Planejamento Pedagógico 

**Requisitos:** RF16 a RF22 + RF64 a RF70 + RF74.

**Entregável:**

* Professor cria o plano de aula em modo **Rascunho**.
* Associação de conteúdos e objetivos.
* Registro da data e horário de envio.
* Alteração do status do plano para **Enviado**.
* Manutenção do histórico de versões quando o plano for reenviado.

---

### Módulo D — Governança & Avaliação pela Coordenação

**Requisitos:** RF71, RF72 e Notificação Básica (RF51/RF53).

**Entregável:**

* Coordenador visualiza o plano enviado.
* Coordenador insere comentários e feedbacks.
* Alteração do status para:

  * **Aprovado**;
  * **Ajuste Necessário**.
* Notificação do professor sobre a decisão da coordenação.

---

### Módulo E — Visualização de Cronograma e Exportação

**Requisitos:** RF35 a RF38 + Exportação em PDF.

**Entregável:**

* Visualização da grade horária.
* Visualização do cronograma básico.
* Geração de PDF formatado do plano de aula.

---

## 2. Módulos direcionados ao POST-MVP 

### IA Avançada

**Requisitos:** RF23 a RF27, RF73 e RF44 a RF47.

Inclui:

* Sugestão automática de conteúdos e estratégias.
* Perguntas da IA relacionadas ao baixo desempenho.
* Chatbot completo.

---

### Avaliações com IA & Banco de Questões

**Requisitos:** RF30 a RF34.

Inclui:

* Criação de avaliações.
* Banco de questões.
* Sugestão automática de questões.

---

### Gestão de Faltas e Reposições

**Requisitos:** RF39 a RF43.

Inclui:

* Gestão de faltas.
* Gestão de reposições.
* Algoritmo automático de reagendamento.

---

### Aplicativo Mobile

**Requisito:** RF55.

Inclui:

* Disponibilização do SIPE em aplicativo mobile.

---

### Relatórios Avançados & BI

**Requisitos:** RF48 a RF50.

Inclui:

* Relatórios avançados.
* Indicadores de acompanhamento.
* Recursos de Business Intelligence (BI).