***
### ARQUITETURA

**RNF01 O sistema deve responder em até 3 segundos.**

**Regras de Negócio**

* Consultas que excedam 2,5 segundos de processamento devem acionar um mecanismo de cache para requisições subsequentes.

* Imagens e arquivos enviados pelos usuários devem passar por compressão automática antes de serem exibidos na interface.

* Leituras do banco de dados para relatórios pesados devem ser executadas em réplicas de leitura para não desacelerar as operações operacionais.

* O sistema deve interromper a requisição (timeout) e notificar o usuário caso o processamento ultrapasse 3 segundos sem retorno.

**RNF02 O sistema deve suportar múltiplos usuários simultâneos.**

**Regras de Negócio**

* Cada sessão de usuário ativo deve expirar após 15 minutos de inatividade para liberar recursos do servidor.

* Requisições simultâneas ao mesmo registro devem aplicar bloqueio otimista (optimistic locking) para evitar sobrescrita de dados.

* O envio de requisições em massa (como importações) deve ser enfileirado para processamento em segundo plano (background job).

**RNF03 O sistema deve criptografar dados sensíveis.**

**Regras de Negócio**

* As senhas de acesso dos usuários devem ser salvas utilizando algoritmo de hash com sal (salted hash) de uso exclusivo do sistema.

* Dados identificáveis de alunos e turmas armazenados no banco devem ser criptografados em repouso (at rest).

* Qualquer comunicação entre o cliente e o servidor deve exigir tráfego exclusivo sob protocolo HTTPS com certificado TLS atualizado.

* Chaves de criptografia e credenciais de acesso a serviços externos devem ser armazenadas em cofre de segredos (secret manager) e rotacionadas periodicamente.

**RNF07 O sistema deve estar disponível 24 horas por dia, 7 dias por 
semana.**

**Regras de Negócio**

* As manutenções programadas devem ocorrer exclusivamente no horário que a instituição definir.

* Avisos sobre manutenções preventivas devem ser exibidos na tela do usuário com no mínimo 48 horas de antecedência.

* O sistema deve contar com estrutura de failover automático para redirecionar o tráfego a um servidor secundário em até 60 segundos em caso de queda.

* Funcionalidades críticas (ex: lançamento de presença) devem permanecer acessíveis mesmo durante janelas de manutenção parcial de módulos secundários.

**RNF09 O sistema deve suportar o crescimento de usuários.**

**Regras de Negócio**

* A arquitetura do banco de dados deve utilizar particionamento anual para tabelas que ultrapassarem 1 milhão de registros.

* O provisionamento de instâncias de servidores adicionais deve ser ativado automaticamente quando o uso de CPU ultrapassar 75% por 5 minutos.

**RNF11 O sistema deve registrar logs de uso.**

**Regras de Negócio**

* Todas as tentativas de login malsucedidas devem registrar o IP, data, hora e usuário informado.

* Operações de alteração ou exclusão de notas e frequências devem salvar no log o valor anterior, o valor novo e o ID do autor.

* Os registros de log do sistema não podem ser editados ou apagados por nenhum usuário, nem mesmo perfis administradores.

* Registros de logs com mais de 12 meses devem ser arquivados em armazenamento frio (cold storage) para auditoria futura.

**RNF13 O sistema deve garantir baixa taxa de erros durante a operação.**

**Regras de Negócio**

* Erros internos não tratados (erros 500) devem exibir uma tela amigável ao usuário e enviar o rastreio da falha (stacktrace) automaticamente para o monitoramento técnico.

* Qualquer input de formulário deve passar por sanitização antes de ser persistido para evitar falhas de injeção de código (XSS/SQLi).

* O sistema deve validar a integridade de dependências externas via testes de saúde (health checks) a cada 5 minutos.

* Alterações de código que falhem nos testes unitários e de integração automatizados não podem ser publicadas em ambiente de produção.

**RNF18 O sistema deve permitir monitoramento em tempo real de sua performance.**

**Regras de Negócio**

* O painel de infraestrutura deve coletar métricas de uso de memória, CPU e consumo de banda a cada 10 segundos.

* Alertas de consumo de recursos devem ser disparados via canal corporativo caso o uso de memória atinja 85% do limite.

* O sistema deve mapear e registrar a latência média das rotas de API mais utilizadas no dashboard administrativo.

* Requisições ao banco de dados que levem mais de 1 segundo para responder devem ser marcadas como slow queries no painel de performance.

**RNF21 O sistema deve garantir recuperação rápida após pequenas falhas.**

**Regras de Negócio**

* Em caso de falha de comunicação com a API principal, o sistema deve tentar a reconexão automática até 3 vezes com intervalos progressivos.

* O sistema deve possuir um mecanismo de Circuit Breaker para isolar módulos que apresentem erros contínuos, mantendo o restante da aplicação operacional.

* Se a sessão do usuário for interrompida por falha no servidor, os dados inseridos em formulários em preenchimento devem ser preservados na tela localmente.

* A aplicação deve ser capaz de reiniciar seus serviços de aplicação de forma autônoma (auto-healing) caso detecte parada não planejada.

**RNF22 O sistema deve possuir integração com serviços de envio de e-mails.**

**Regras de Negócio**

* E-mails de recuperação de senha devem ser enviados em até 2 minutos após a solicitação do usuário.

* O sistema deve utilizar um provedor de envio de e-mails transacionais (SMTP/API) homologado e com suporte a protocolo autenticado (DKIM/SPF).

* Caso o envio de um e-mail falhe, o sistema deve realizar até 5 tentativas de reenvio em fila antes de marcar o destinatário como inválido.

* As mensagens enviadas não devem conter dados sensíveis diretamente no corpo do e-mail, utilizando links autenticados para acesso seguro.

***
### FRONT END

**RNF04 O sistema deve possuir controle de acesso por perfil.**

**Regras de Negócio**

* A criação de novos perfis de acesso só pode ser realizada por usuários com o perfil "Administrador do Sistema".

* Usuários com o perfil "Professor" não podem visualizar relatórios consolidados de turmas nas quais não estejam vinculados.

* As ações de exclusão definitiva de registros no sistema requerem autorização de um perfil com permissão de nível "Gestor".

* Usuários com o perfil "Aluno" possuem permissão apenas de leitura sobre seus próprios históricos e feedbacks recebidos.

**RNF14 O sistema deve permitir uso em redes com baixa velocidade de internet.**

**Regras de Negócio**

* Os arquivos estáticos do sistema (CSS, JS) devem ser servidos via rede de distribuição de conteúdo (CDN) com compactação ativada.

* O carregamento de listas longas de dados deve utilizar paginação obrigatória com no máximo 20 itens por página.

* O sistema deve utilizar técnicas de lazy loading para carregar imagens e componentes gráficos apenas quando entrarem na área de visualização.

* As requisições de atualização de dados devem enviar ao servidor apenas os campos alterados (payload reduzido), em vez do formulário completo.

**RNF15 O sistema deve sincronizar dados automaticamente após reconexão.**

**Regras de Negócio**

* Quando a conexão for perdida, as ações realizadas pelo usuário devem ser armazenadas localmente no navegador (IndexedDB/LocalStorage).

* Ao restabelecer a conexão com a internet, o sistema deve disparar a sincronização dos dados retidos automaticamente em segundo plano.

* Em caso de conflito de dados na sincronização, a versão com timestamp de alteração mais recente deve prevalecer, notificando o usuário sobre o ajuste.

* O sistema deve manter uma fila de prioridade na sincronização, enviando lançamentos de notas antes das preferências de interface.

***
### UX/UI

**RNF05 O sistema deve possuir interface intuitiva.**

**Regras de Negócio**

* Todos os formulários de cadastro devem exibir mensagens de validação diretamente abaixo do campo com erro antes do envio.

* Menus de navegação primários não devem conter mais do que 7 opções visíveis por nível hierárquico.

* Termos técnicos do sistema devem ser substituídos por linguagem simples e alinhada ao contexto educacional.

* Ações destrutivas (como remover um registro) devem exigir obrigatoriamente uma etapa de confirmação prévia com o usuário.

**RNF06 O sistema deve ser responsivo.**

**Regras de Negócio**

* Em telas com largura inferior a 768 pixels, as tabelas de dados devem converter a exibição para formato de cartões (cards).

* Os elementos clicáveis na versão mobile devem possuir uma área de toque mínima de 44x44 pixels.

* O menu de navegação lateral deve se recolher automaticamente em formato "hambúrguer" em dispositivos móveis.

* Gráficos e painéis do sistema devem redimensionar dinamicamente ao alterar a orientação do dispositivo (retrato/paisagem).

**RNF12 O sistema deve oferecer suporte técnico ao usuário.**

**Regras de Negócio**

* O canal de suporte do sistema deve disponibilizar um formulário interno de abertura de chamados categorizado por prioridade.

* Chamados classificados como "Bloqueantes" devem gerar alerta imediato para a equipe de sustentação do sistema.

* A central de ajuda deve conter uma base de conhecimento (FAQ) com campo de busca por palavra-chave acessível a todos os usuários.

* Ao abrir um chamado, o sistema deve anexar automaticamente informações do ambiente do usuário (navegador, sistema operacional e versão da aplicação).

**RNF16 O sistema deve apresentar feedback visual para ações do usuário.**

**Regras de Negócio**

* Qualquer ação que demore mais de 500 milissegundos deve exibir um indicador visual de carregamento (spinner ou barra de progresso).

* Operações concluídas com sucesso devem apresentar uma notificação temporária no canto superior da tela (toast message) por 4 segundos.

* Campos com erros de preenchimento devem destacar suas bordas em cor de alerta (ex: vermelho) e exibir ícone indicativo.

* Botões de envio de formulários devem ser desabilitados visualmente logo após o primeiro clique para evitar múltiplos envios acidentais.

**RNF17 O sistema deve permitir configuração de temas (modo claro/escuro).**

**Regras de Negócio**

* O sistema deve detectar automaticamente a preferência de tema do sistema operacional do usuário no primeiro acesso.

* A escolha do tema (Claro/Escuro) feita pelo usuário deve ser salva em seu perfil e replicada em qualquer dispositivo conectado.

* O contraste de cores das fontes nos modos claro e escuro deve seguir o nível mínimo AA das diretrizes de acessibilidade (WCAG).

* A alternância entre o modo claro e escuro deve ser executada instantaneamente via CSS sem necessidade de recarregar a página.

**RNF23 O sistema deve apresentar indicadores visuais de status.**

**Regras de Negócio**

* Cada status do sistema deve possuir uma cor padronizada única (ex: Verde para Concluído, Amarelo para Pendente, Vermelho para Cancelado).

* Os indicadores de status devem conter texturas ou ícones associados para garantir acessibilidade a usuários com daltonismo.

* O status atual de um processo deve ser exibido destacado no topo do cabeçalho do registro correspondente.

* A alteração de status deve atualizar a cor do indicador visual em tempo real sem a necessidade de recarregar manualmente a página.

**RNF07 O sistema deve estar disponível 24 horas por dia, 7 dias por 
semana.**

**Regras de Negócio**

* As manutenções programadas devem ocorrer exclusivamente no horário que a instituição definir.

* Avisos sobre manutenções preventivas devem ser exibidos na tela do usuário com no mínimo 48 horas de antecedência.

* O sistema deve contar com estrutura de failover automático para redirecionar o tráfego a um servidor secundário em até 60 segundos em caso de queda.

* Funcionalidades críticas (ex: lançamento de presença) devem permanecer acessíveis mesmo durante janelas de manutenção parcial de módulos secundários.

**RNF08 O sistema deve estar disponível 24 horas por dia, 7 dias por semana.**

**Regras de Negócio**

* Os backups diferenciais de dados devem ser executados automaticamente a cada 6 horas.

* Um backup completo (full backup) do banco de dados deve ser gerado diariamente às 02:00.

* A retenção de arquivos de backup em nuvem deve ser mantida pelo período mínimo de 90 dias.

* O processo de restauração (restore) do banco de dados deve ser testado automaticamente em ambiente isolado no primeiro dia de cada mês.

**RNF09 O sistema deve suportar o crescimento de usuários.**

**Regras de Negócio**

* A arquitetura do banco de dados deve utilizar particionamento anual para tabelas que ultrapassarem 1 milhão de registros.

* O provisionamento de instâncias de servidores adicionais deve ser ativado automaticamente quando o uso de CPU ultrapassar 75% por 5 minutos.

* Os uploads de arquivos e mídias de usuários devem ser armazenados 
diretamente em serviço de armazenamento de objetos separado da aplicação principal.

* Módulos de relatórios consolidados devem utilizar bancos de dados otimizados para leitura (OLAP/Read Replicas) à medida que o volume de dados crescer.

**RNF10 O sistema deve manter a integridade dos dados.**

**Regras de Negócio**

* Não é permitida a exclusão física de um registro de aluno que possua histórico de frequência ou avaliações vinculadas.

* Toda operação de transferência de dados entre tabelas relacionadas deve ser executada dentro de uma transação (ACID transaction).

* Campos obrigatórios de formulários não podem receber dados vazios, preenchidos apenas com espaços em branco.

* O sistema deve validar a unicidade do número de documento (CPF/matrícula) no momento da inclusão de um novo usuário.

**RNF11 O sistema deve registrar logs de uso.**

**Regras de Negócio**

* Todas as tentativas de login malsucedidas devem registrar o IP, data, hora e usuário informado.

* Operações de alteração ou exclusão de notas e frequências devem salvar no log o valor anterior, o valor novo e o ID do autor.

* Os registros de log do sistema não podem ser editados ou apagados por nenhum usuário, nem mesmo perfis administradores.

* Registros de logs com mais de 12 meses devem ser arquivados em armazenamento frio (cold storage) para auditoria futura.

**RNF12 O sistema deve oferecer suporte técnico ao usuário.**

**Regras de Negócio**

* O canal de suporte do sistema deve disponibilizar um formulário interno de abertura de chamados categorizado por prioridade.

* Chamados classificados como "Bloqueantes" devem gerar alerta imediato para a equipe de sustentação do sistema.

* A central de ajuda deve conter uma base de conhecimento (FAQ) com campo de busca por palavra-chave acessível a todos os usuários.

* Ao abrir um chamado, o sistema deve anexar automaticamente informações do ambiente do usuário (navegador, sistema operacional e versão da aplicação).

**RNF13 O sistema deve garantir baixa taxa de erros durante a operação.**

**Regras de Negócio**

* Erros internos não tratados (erros 500) devem exibir uma tela amigável ao usuário e enviar o rastreio da falha (stacktrace) automaticamente para o monitoramento técnico.

* Qualquer input de formulário deve passar por sanitização antes de ser persistido para evitar falhas de injeção de código (XSS/SQLi).

* O sistema deve validar a integridade de dependências externas via testes de saúde (health checks) a cada 5 minutos.

* Alterações de código que falhem nos testes unitários e de integração automatizados não podem ser publicadas em ambiente de produção.

**RNF14 O sistema deve permitir uso em redes com baixa velocidade de internet.**

**Regras de Negócio**

* Os arquivos estáticos do sistema (CSS, JS) devem ser servidos via rede de distribuição de conteúdo (CDN) com compactação ativada.

* O carregamento de listas longas de dados deve utilizar paginação obrigatória com no máximo 20 itens por página.

* O sistema deve utilizar técnicas de lazy loading para carregar imagens e componentes gráficos apenas quando entrarem na área de visualização.

* As requisições de atualização de dados devem enviar ao servidor apenas os campos alterados (payload reduzido), em vez do formulário completo.

**RNF15 O sistema deve sincronizar dados automaticamente após reconexão.**

**Regras de Negócio**

* Quando a conexão for perdida, as ações realizadas pelo usuário devem ser armazenadas localmente no navegador (IndexedDB/LocalStorage).

* Ao restabelecer a conexão com a internet, o sistema deve disparar a sincronização dos dados retidos automaticamente em segundo plano.

* Em caso de conflito de dados na sincronização, a versão com timestamp de alteração mais recente deve prevalecer, notificando o usuário sobre o ajuste.

* O sistema deve manter uma fila de prioridade na sincronização, enviando lançamentos de notas antes das preferências de interface.

**RNF16 O sistema deve apresentar feedback visual para ações do usuário.**

**Regras de Negócio**

* Qualquer ação que demore mais de 500 milissegundos deve exibir um indicador visual de carregamento (spinner ou barra de progresso).

* Operações concluídas com sucesso devem apresentar uma notificação temporária no canto superior da tela (toast message) por 4 segundos.

* Campos com erros de preenchimento devem destacar suas bordas em cor de alerta (ex: vermelho) e exibir ícone indicativo.

* Botões de envio de formulários devem ser desabilitados visualmente logo após o primeiro clique para evitar múltiplos envios acidentais.

**RNF17 O sistema deve permitir configuração de temas (modo claro/escuro).**

**Regras de Negócio**

* O sistema deve detectar automaticamente a preferência de tema do sistema operacional do usuário no primeiro acesso.

* A escolha do tema (Claro/Escuro) feita pelo usuário deve ser salva em seu perfil e replicada em qualquer dispositivo conectado.

* O contraste de cores das fontes nos modos claro e escuro deve seguir o nível mínimo AA das diretrizes de acessibilidade (WCAG).

* A alternância entre o modo claro e escuro deve ser executada instantaneamente via CSS sem necessidade de recarregar a página.

**RNF18 O sistema deve permitir monitoramento em tempo real de sua performance.**

**Regras de Negócio**

* O painel de infraestrutura deve coletar métricas de uso de memória, CPU e consumo de banda a cada 10 segundos.

* Alertas de consumo de recursos devem ser disparados via canal corporativo caso o uso de memória atinja 85% do limite.

* O sistema deve mapear e registrar a latência média das rotas de API mais utilizadas no dashboard administrativo.

* Requisições ao banco de dados que levem mais de 1 segundo para responder devem ser marcadas como slow queries no painel de performance.

**RNF19 O sistema deve garantir que os registros de feedback e desempenho de turmas estejam em conformidade com a Lei Geral de Proteção de Dados.**

**Regras de Negócio**

* O sistema deve solicitar o aceite formal do Termo de Consentimento e Política de Privacidade no primeiro acesso de qualquer usuário.

* Dados pessoais de turmas e alunos devem possuir opção de anonimização no banco de dados mediante solicitação formal via canal de privacidade.

* Os registros de feedback não podem conter informações de identificação pessoal em relatórios exportados para fins estatísticos públicos.

* O sistema deve disponibilizar um relatório exportável contendo todos os dados pessoais armazenados de um determinado titular quando solicitado.

**RNF20 O sistema deve registrar de forma imutável a data e hora de cada alteração de status.**

**Regras de Negócio**

* A data e hora de alteração de status de um registro devem ser gravadas utilizando o horário oficial UTC no servidor.

* Registros da tabela de histórico de status não podem aceitar comandos do tipo UPDATE ou DELETE no banco de dados.

* O registro de mudança de status deve incluir obrigatoriamente a justificativa e o identificador do usuário responsável pela alteração.

* O sistema deve utilizar uma chave de validação de integridade (hash) encadeada entre os registros históricos para garantir que não houve adulteração.

**RNF21 O sistema deve garantir recuperação rápida após pequenas falhas.**

**Regras de Negócio**

* Em caso de falha de comunicação com a API principal, o sistema deve tentar a reconexão automática até 3 vezes com intervalos progressivos.

* O sistema deve possuir um mecanismo de Circuit Breaker para isolar módulos que apresentem erros contínuos, mantendo o restante da aplicação operacional.

* Se a sessão do usuário for interrompida por falha no servidor, os dados inseridos em formulários em preenchimento devem ser preservados na tela localmente.

* A aplicação deve ser capaz de reiniciar seus serviços de aplicação de forma autônoma (auto-healing) caso detecte parada não planejada.

**RNF22 O sistema deve possuir integração com serviços de envio de e-mails.**

**Regras de Negócio**

* E-mails de recuperação de senha devem ser enviados em até 2 minutos após a solicitação do usuário.

* O sistema deve utilizar um provedor de envio de e-mails transacionais (SMTP/API) homologado e com suporte a protocolo autenticado (DKIM/SPF).

* Caso o envio de um e-mail falhe, o sistema deve realizar até 5 tentativas de reenvio em fila antes de marcar o destinatário como inválido.

* As mensagens enviadas não devem conter dados sensíveis diretamente no corpo do e-mail, utilizando links autenticados para acesso seguro.

**RNF23 O sistema deve apresentar indicadores visuais de status.**

**Regras de Negócio**

* Cada status do sistema deve possuir uma cor padronizada única (ex: Verde para Concluído, Amarelo para Pendente, Vermelho para Cancelado).

* Os indicadores de status devem conter texturas ou ícones associados para garantir acessibilidade a usuários com daltonismo.

* O status atual de um processo deve ser exibido destacado no topo do cabeçalho do registro correspondente.

* A alteração de status deve atualizar a cor do indicador visual em tempo real sem a necessidade de recarregar manualmente a página.