## Padrões de commit

### Recomendações para Mensagens de Commit

* **Seja direto e imperativo:** Escreva a primeira linha no imperativo (ex: `feature(auth): add login page` em vez de `added login page`).
* **Respeite o limite de caracteres:** Mantenha o título do commit com no máximo 50 caracteres para garantir boa visualização na interface.
* **Capitalização e pontuação:** Inicie a descrição do commit em letras minúsculas e não coloque ponto final no título.
* **Separe o escopo quando necessário:** Use parênteses para indicar o módulo afetado, ex: `refactor(auth): ajusta validação do token`.
* **Detalhe o "porquê" no corpo:** Caso o commit exija contexto extra, adicione ao bloco de mensagem do git e explique a motivação do ajuste (o quê e por quê, não o como).
* **Mantenha commits atômicos:** Faça commits pequenos e focados em uma única alteração para facilitar revisões de código e eventuais *reverts*.

Modelo: prefixo(modulo): descrição do commit
Exemplo 1: feature(auth): add login endpoint
Exemplo 2: refactor(login): reuse classes and remove styles from HTML
Exemplo 3: fix(feedback): fix non-responsive form


<img width="450" height="321" alt="image" src="https://github.com/user-attachments/assets/f0c9d90e-978d-4bb4-8069-4b428ff96e5f" />


| Tipo | Descrição | Impacto no Código / Versionamento |
| :--- | :--- | :--- |
| **`feat`** | Inclui um novo recurso ou funcionalidade no sistema. | Altera código (relaciona-se com o **MINOR** do semver) |
| **`fix`** | Soluciona um problema ou bug existente no sistema. | Altera código (relaciona-se com o **PATCH** do semver) |
| **`docs`** | Mudanças exclusivamente na documentação (ex: `README.md`). | Sem alterações em código |
| **`test`** | Criação, alteração ou exclusão de testes unitários e de integração. | Sem alterações em código de produção |
| **`build`** | Modificações em arquivos de build e gerenciamento de dependências. | Configuração e dependências |
| **`perf`** | Alterações no código direcionadas à melhoria de performance. | Altera código |
| **`style`** | Ajustes de formatação, ponto e vírgula, espaços em branco, regras de lint. | Sem alterações na lógica do código |
| **`refactor`** | Mudanças na estrutura do código sem alterar regras de negócio ou comportamento. | Altera código |
| **`chore`** | Atualizações em tarefas de build, configurações de admin ou arquivos como `.gitignore`. | Sem alterações em código de produção |
| **`ci`** | Alterações nos arquivos e scripts de integração contínua (Continuous Integration). | Configuração de automação |
| **`raw`** | Mudanças relacionadas a arquivos de configurações, dados, features ou parâmetros. | Configurações e parâmetros |
| **`cleanup`** | Remoção de código comentado, trechos mortos ou limpeza para melhorar legibilidade. | Altera código |
| **`remove`** | Exclusão de arquivos, diretórios ou funcionalidades obsoletas/não utilizadas. | Altera código / Estrutura do projeto |

## Tipos de Branches e Hierarquia

| Branch / Padrão | Descrição | Origem | Destino (PR) |
| :--- | :--- | :--- | :--- |
| **`main`** | Código em produção. Altamente estável. | `staging` | — |
| **`staging/release`** | Ambiente de homologação e validação pré-release. | `development` | `main` |
| **`development`** | Branch principal de desenvolvimento ativo. | `main` | `staging` |
| **`feat/{nome}`** | Desenvolvimento de novas funcionalidades. | `development` | `development` |
| **`refactor/{nome}`** | Melhorias de código, estrutura ou CSS sem alterar comportamento. | `development` | `development` |
| **`fix/{nome}`** | Correção de bugs encontrados durante o desenvolvimento. | `development` | `development` |
| **`hotfix/{nome}`** | Correções emergenciais diretamente em produção/homologação. | `main` / `staging` | `main` e `development` |

<img width="1800" height="1536" alt="image" src="https://github.com/user-attachments/assets/15b85e51-b4e3-4b50-8b6a-d8ed1bc40c04" />

### Versionamento Semântico:
versão.funcionalidade.correção - (ex: 1.2.1) 
