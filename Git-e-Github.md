Curso recomendado para começar com Git e Github: https://www.youtube.com/watch?v=BAmvmaKQklQ&list=PLh2Y_pKOa4Uf-cUQOVNGlz_GVHx8QYoE6&index=10

## Padrão de conteúdo Commit

| Regra / Diretriz | Descrição da Prática | Exemplo / Padrão |
| :--- | :--- | :--- |
| **Modo Direto e Imperativo** | Escreva a primeira linha no imperativo. | `feature(auth): add login page` (evite `added login page`) |
| **Limite de Caracteres** | Mantenha o título do commit com no máximo 50 caracteres para boa visualização. | Até 50 caracteres no título |
| **Capitalização e Pontuação** | Inicie a descrição em letras minúsculas e não use ponto final no título. | `fix(auth): message` |
| **Escopo Opcional** | Use parênteses para indicar o módulo afetado quando necessário. | `refactor(auth): message` |
| **Detalhamento do Porquê** | Explique a motivação no corpo da mensagem caso o commit exija contexto extra. | Corpo da mensagem do git |
| **Commits Atômicos** | Faça commits pequenos e focados em uma única alteração para facilitar revisões. | Alteração única e focada |
| **Estrutura do Título** | Siga estritamente o modelo base definido para o repositório. | `prefixo(modulo): message` |
| **Exemplo Prático** | Implementação de nova funcionalidade com escopo. | `message` |

## Prefixos de Commit

| Tipo | Descrição | Impacto no Código / Versionamento |
| :--- | :--- | :--- |
| **`feature`** | Inclui um novo recurso ou funcionalidade no sistema. | Altera código |
| **`fix`** | Soluciona um problema ou bug existente no sistema. | Altera código |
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

<img width="683" height="538" alt="image" src="https://github.com/user-attachments/assets/6a4d5bba-211b-4325-8fe9-244957154ef4" />

## Versionamento Semântico através de Tags nos commits

| Versão | Funcionalidade | Correção | Significado |
| :--- | :--- | :--- | :--- |
| 0 | 3 | 14 | Produto não está pronto para lançamento, tem 3 funcionalidades e 14 correções referente a essa última funciolidade |
| 3 | 0 | 0 | Produto lançou a terceira versão, não tem funcionalidades nem correções novas |
| 2 | 1 | 0 | Produto lançou a segunda versão, tem 1 funcionlidade a implementada e ainda não foram detectados/consertados bugs |
