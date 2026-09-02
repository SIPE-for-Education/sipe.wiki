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
| **`feira`** *(temporária)* | Branch pontual para entregas, apresentações ou eventos específicos. | `development` | `development` |

<img width="1800" height="1536" alt="image" src="https://github.com/user-attachments/assets/15b85e51-b4e3-4b50-8b6a-d8ed1bc40c04" />

### Versionamento Semântico:
versão.funcionalidade.correção - (ex: 1.2.1) 
