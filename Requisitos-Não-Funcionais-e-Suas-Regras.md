## ARQUITETURA
### RNF01 O sistema deve responder em até 3 segundos
- [ ] Redis - Consultas que excedam 2,5 segundos de processamento devem acionar um mecanismo de cache para requisições subsequentes.
- [ ] Object Storage - Imagens/arquivos enviados pelos usuários devem passar por compressão automática antes de serem exibidos na interface.
- [ ] CQRS - Leituras do banco de dados para relatórios pesados devem ser executadas em réplicas de leitura para não desacelerar as operações operacionais.
- [ ] Resilience4j - O sistema deve interromper a requisição (timeout) e notificar o usuário caso o processamento ultrapasse 3 segundos sem retorno.
- [ ] O sistema deve ser servido via rede de distribuição de conteúdo (CDN) com compactação ativada.

### RNF02 O sistema deve suportar múltiplos usuários simultâneos
- [ ] JWT - Cada sessão de usuário ativo deve expirar após 15 minutos de inatividade para liberar recursos do servidor.
- [ ] JPA - Requisições simultâneas ao mesmo registro devem aplicar bloqueio otimista (optimistic locking) para evitar sobrescrita de dados.
- [ ] Message Broker - O envio de requisições em massa (como importações) deve ser enfileirado para processamento em segundo plano.

### RNF03 O sistema deve estar disponível 24 horas por dia, 7 dias por semana
- [ ] Avisos sobre manutenções preventivas devem ser exibidos na tela do usuário com no mínimo 48 horas de antecedência.
- [ ] Kubernetes - O sistema deve contar com estrutura de failover automático para redirecionar o tráfego a um servidor secundário em até 60 segundos em caso de queda.

### RNF04 O sistema deve suportar o crescimento de usuários
- [ ] A arquitetura do banco de dados deve utilizar particionamento anual para tabelas que ultrapassarem 1 milhão de registros.
- [ ] Kubernetes - O provisionamento de instâncias de servidores adicionais deve ser ativado automaticamente quando o uso de CPU ultrapassar 75% por 5 minutos.

### RNF05 O sistema deve registrar logs de uso - **Spring Security + JPA**
- [ ] Todas as tentativas de login malsucedidas devem registrar o IP, data, hora e usuário informado.
- [ ] Operações de alteração ou exclusão de notas e frequências devem salvar no log o valor anterior, o valor novo e o ID do autor.
- [ ] Os registros de log do sistema não podem ser editados ou apagados por nenhum usuário, nem mesmo perfis administradores.
- [ ] Registros de logs com mais de 12 meses devem ser arquivados em armazenamento frio (cold storage) para auditoria futura.

### RNF07 O sistema deve permitir monitoramento em tempo real de sua performance - **OpenTelemetry + Prometheus + Grafana**
- [ ] O painel de infraestrutura deve coletar métricas de uso de memória, CPU e consumo de banda a cada 10 segundos.
- [ ] Alertas de consumo de recursos devem ser disparados via canal corporativo caso o uso de memória atinja 85% do limite.
- [ ] O sistema deve mapear e registrar a latência média das rotas de API mais utilizadas no dashboard administrativo.
- [ ] Requisições ao banco de dados que levem mais de 1 segundo para responder devem ser marcadas como slow queries no painel de performance.

### RNF08 O sistema deve possuir integração com serviços de envio de e-mails
- [ ] E-mails de recuperação de senha devem ser enviados em até 2 minutos após a solicitação do usuário.
- [ ] O sistema deve utilizar um provedor de envio de e-mails transacionais (SMTP/API) homologado e com suporte a protocolo autenticado (DKIM/SPF).
- [ ] Caso o envio de um e-mail falhe, o sistema deve realizar até 5 tentativas de reenvio em fila antes de marcar o destinatário como inválido.
- [ ] As mensagens enviadas não devem conter dados sensíveis diretamente no corpo do e-mail, utilizando links autenticados para acesso seguro.

## AUTENTICAÇÃO E GESTÃO DE ACESSOS
### RNF01 O sistema deve responder às operações comuns em até 3 segundos, sob condições normais de uso
- [ ] Observabilidade - Registrar duração das requisições e identificar operações que excedam o limite estabelecido, sem registrar senhas, tokens ou dados pessoais desnecessários.
- [ ] Redis - Utilizar cache para consultas frequentes e dados que possam ser armazenados temporariamente, após medir o benefício e definir invalidação; não usar cache como fonte oficial de permissões ou dados transacionais.
- [ ] CDN - Servir arquivos estáticos e recursos públicos por uma rede de distribuição de conteúdo quando a infraestrutura e o volume justificarem seu uso.
- [ ] Compressão HTTP - Habilitar compressão de respostas compatíveis no servidor ou proxy reverso.
- [ ] Timeout - Definir limites de tempo para chamadas a serviços externos; a interface deve informar quando uma operação não puder ser concluída no tempo esperado.
- [ ] Testes de desempenho - Validar o tempo de resposta com cenários representativos de carga; consultas pesadas devem ser otimizadas antes de introduzir réplicas de leitura ou CQRS.

### RNF02 O sistema deve proteger as credenciais e os mecanismos de autenticação
- [ ] Argon2id - Armazenar senhas somente como hashes adaptativos com salt individual.
- [ ] TLS/HTTPS - Criptografar o tráfego entre cliente, aplicação e serviços externos.
- [ ] Cookies de sessão - Se forem utilizados, configurar os atributos Secure, HttpOnly e SameSite de acordo com o fluxo de autenticação.
- [ ] Tokens - Se forem utilizados tokens, definir expiração, validação de assinatura, escopo e estratégia de revogação; não armazenar segredos no código-fonte.
- [ ] Gerenciador de segredos - Armazenar chaves e credenciais fora do repositório e dos arquivos públicos de configuração.
- [ ] MFA - Considerar autenticação multifator para contas administrativas, conforme a viabilidade e o escopo aprovado.

### RNF03 O sistema deve garantir isolamento e autorização dos dados
- [ ] Backend - Validar autenticação, perfil, vínculo, contexto e propriedade do recurso em cada operação protegida.
- [ ] PostgreSQL - Aplicar chaves estrangeiras, restrições de integridade e índices adequados aos relacionamentos entre contas, vínculos e instituições.
- [ ] Testes automatizados - Cobrir tentativas de acesso cruzado entre usuários, instituições e espaços individuais.
- [ ] API - Retornar resposta de acesso negado sem expor conteúdo protegido ou detalhes internos desnecessários.
- [ ] Logs - Não registrar senhas, tokens de sessão, links de recuperação completos ou conteúdo pedagógico sensível sem necessidade justificada.

### RNF04 O sistema deve proteger os dados pessoais tratados pela plataforma
- [ ] LGPD - Implementar medidas técnicas e organizacionais compatíveis com a Lei Geral de Proteção de Dados e com a finalidade do tratamento.
- [ ] Minimização de dados - Coletar somente os dados necessários para os recursos disponibilizados.
- [ ] Criptografia - Utilizar TLS/HTTPS em trânsito; avaliar criptografia em repouso nos serviços de banco de dados e armazenamento.
- [ ] Retenção - Definir prazos e procedimentos para retenção, exportação, exclusão e anonimização de dados.
- [ ] Controle de acesso - Restringir o acesso administrativo a dados pessoais ao necessário para a função exercida.

### RNF05 O sistema deve registrar eventos relevantes de segurança e administração
- [ ] Logs estruturados - Registrar autenticações relevantes, falhas repetidas, alterações de e-mail, redefinições de senha, mudanças de estado, alterações de perfil e gestão de convites.
- [ ] Auditoria - Registrar autor, data, ação e recurso afetado nos eventos administrativos relevantes.
- [ ] Proteção dos logs - Restringir leitura e alteração dos registros de auditoria.
- [ ] Retenção de logs - Definir prazo de retenção compatível com as necessidades de segurança e a legislação aplicável.
- [ ] Observabilidade - Utilizar ferramentas de monitoramento e alertas compatíveis com a infraestrutura escolhida, sem incluir credenciais ou dados sensíveis.

### RNF06 O sistema deve manter a integridade dos dados durante alterações de conta e vínculo
- [ ] PostgreSQL - Utilizar transações para alterações que envolvam múltiplos registros relacionados.
- [ ] E-mail principal - A alteração só deve ser concluída depois da verificação do novo endereço e da validação de unicidade.
- [ ] Identidade - Alterar o e-mail principal não deve substituir o identificador interno da conta nem romper referências existentes.
- [ ] Vínculos - Alterar ou encerrar um vínculo deve afetar somente as permissões e os dados associados àquele vínculo.
- [ ] Testes - Criar testes para garantir que planejamentos, materiais, avaliações e histórico permaneçam associados ao usuário correto.

### RNF07 O sistema deve manter disponibilidade e recuperação compatíveis com o uso esperado
- [ ] Backup - Realizar cópias de segurança periódicas do banco de dados e dos arquivos, com política de retenção definida.
- [ ] Restauração - Testar periodicamente a restauração dos backups.
- [ ] Armazenamento de arquivos - Utilizar armazenamento de objetos compatível com a infraestrutura escolhida para materiais e anexos, com controle de acesso e URLs temporárias quando necessário.
- [ ] Monitoramento - Monitorar disponibilidade, erros e capacidade dos serviços essenciais.
- [ ] Recuperação - Definir objetivos de recuperação e perda de dados aceitável antes de estabelecer a infraestrutura de produção.

### RNF08 O sistema deve permitir evolução e manutenção segura
- [ ] Arquitetura de aplicação - Separar autenticação, autorização, gestão de contas, vínculos institucionais e planos em componentes com responsabilidades claras.
- [ ] API - Documentar contratos, códigos de erro e regras de autorização dos endpoints.
- [ ] Testes automatizados - Manter testes unitários e de integração para autenticação, convites, alteração de e-mail, permissões e limites de plano.
- [ ] Gestão de dependências - Manter bibliotecas atualizadas e corrigir vulnerabilidades relevantes.
- [ ] Migrações de banco - Versionar alterações do esquema do banco de dados e validar sua aplicação nos ambientes de desenvolvimento e implantação.

### RNF09 O sistema deve permitir o envio e a disponibilização segura de arquivos
- [ ] Object Storage - Armazenar materiais e anexos em serviço de armazenamento de objetos, em vez de depender exclusivamente do disco local da aplicação.
- [ ] Validação de arquivos - Validar tamanho, extensão e tipo real do conteúdo antes de aceitar um arquivo.
- [ ] Controle de acesso - Proteger arquivos privados e validar a autorização antes de permitir seu download.
- [ ] URLs temporárias - Quando aplicável, utilizar links assinados com validade limitada para disponibilizar arquivos privados.
- [ ] Processamento de arquivos - Aplicar verificações de segurança e, quando necessário, análise antimalware antes de disponibilizar arquivos enviados por usuários.
- [ ] Compressão e conversão - Aplicar compressão ou conversão somente aos formatos compatíveis, preservando os arquivos originais quando necessário.

## API
- [ ] A criação de novos perfis de acesso só pode ser realizada por usuários com o perfil "Administrador do Sistema".
- [ ] O carregamento de listas longas de dados deve utilizar paginação obrigatória com no máximo 20 itens por página.
- [ ] As requisições de atualização de dados devem enviar ao servidor apenas os campos alterados (payload reduzido), em vez do formulário completo.
- [ ] Chamados classificados como "Bloqueantes" devem gerar alerta imediato para a equipe de sustentação do sistema.

## FRONT END / UX/UI
### RNF9 O sistema deve possuir controle de acesso por perfil
- [ ] Usuários com o perfil "Professor" não podem visualizar relatórios consolidados de turmas nas quais não estejam vinculados.
- [ ] As ações de exclusão definitiva de registros no sistema requerem autorização de um perfil com permissão de nível "Gestor".
- [ ] Usuários com o perfil "Aluno" possuem permissão apenas de leitura sobre seus próprios históricos e feedbacks recebidos.

### RNF10 O sistema deve permitir uso em redes com baixa velocidade de internet
- [ ] O sistema deve utilizar técnicas de lazy loading para carregar imagens e componentes gráficos apenas quando entrarem na área de visualização.

### RNF11 O sistema deve sincronizar dados automaticamente após reconexão
- [ ] Quando a conexão for perdida, as ações realizadas pelo usuário devem ser armazenadas localmente no navegador.
- [ ] Ao restabelecer a conexão com a internet, o sistema deve disparar a sincronização dos dados retidos automaticamente em segundo plano. Em caso de conflito de dados na sincronização, a versão com timestamp de alteração mais recente deve prevalecer, notificando o usuário sobre o ajuste.
- [ ] O sistema deve manter uma fila de prioridade na sincronização, enviando lançamentos de notas antes das preferências de interface.
- [ ] Se a sessão do usuário for interrompida por falha no servidor, os dados inseridos em formulários em preenchimento devem ser preservados na tela localmente.

### RNF12 O sistema deve possuir interface intuitiva
- [ ] Todos os formulários de cadastro devem exibir mensagens de validação diretamente abaixo do campo com erro antes do envio.
- [ ] Menus de navegação primários não devem conter mais do que 7 opções visíveis por nível hierárquico.
- [ ] Termos técnicos do sistema devem ser substituídos por linguagem simples e alinhada ao contexto educacional.
- [ ] Ações destrutivas (como remover um registro) devem exigir obrigatoriamente uma etapa de confirmação prévia com o usuário.

### RNF13 O sistema deve ser responsivo
- [ ] Em telas com largura inferior a 768 pixels(tablet), as tabelas de dados devem converter a exibição para formato de cartões (cards).
- [ ] Os elementos clicáveis na versão mobile devem possuir uma área de toque mínima de 44x44 pixels.
- [ ] O menu de navegação lateral deve se recolher automaticamente em formato "hambúrguer" em dispositivos móveis.
- [ ] Gráficos e painéis do sistema devem redimensionar dinamicamente ao alterar a orientação do dispositivo (retrato/paisagem).

### RNF14 O sistema deve oferecer suporte técnico ao usuário
- [ ] O canal de suporte do sistema deve disponibilizar um formulário interno de abertura de chamados categorizado por prioridade.
- [ ] A central de ajuda deve conter uma base de conhecimento (FAQ) com campo de busca por palavra-chave acessível a todos os usuários.
- [ ] Ao abrir um chamado, o sistema deve anexar automaticamente informações do ambiente do usuário (navegador, sistema operacional e versão da aplicação).

### RNF15 O sistema deve apresentar feedback visual para ações do usuário
- [ ] Qualquer ação que demore mais de 500 milissegundos deve exibir um indicador visual de carregamento (spinner ou barra de progresso).
- [ ] Operações concluídas com sucesso devem apresentar uma notificação temporária no canto superior da tela (toast message) por 4 segundos.
- [ ] Campos com erros de preenchimento devem destacar suas bordas em cor de alerta (ex: vermelho) e exibir ícone indicativo.
- [ ] Botões de envio de formulários devem ser desabilitados visualmente logo após o primeiro clique para evitar múltiplos envios acidentais.

### RNF16 O sistema deve permitir configuração de temas (modo claro/escuro)
- [ ] O sistema deve detectar automaticamente a preferência de tema do sistema operacional do usuário no primeiro acesso.
- [ ] A escolha do tema (Claro/Escuro) feita pelo usuário deve ser salva em seu perfil e replicada em qualquer dispositivo conectado.
- [ ] O contraste de cores das fontes nos modos claro e escuro deve seguir o nível mínimo AA das diretrizes de acessibilidade (WCAG).
- [ ] A alternância entre o modo claro e escuro deve ser executada instantaneamente sem necessidade de recarregar a página.

### RNF17 O sistema deve apresentar indicadores visuais de status.
- [ ] Cada status do sistema deve possuir uma cor padronizada única (ex: Verde para Concluído, Amarelo para Pendente, Vermelho para Cancelado).
- [ ] Os indicadores de status devem conter texturas ou ícones associados para garantir acessibilidade a usuários com daltonismo.
- [ ] O status atual de um processo deve ser exibido destacado no topo do cabeçalho do registro correspondente.
- [ ] A alteração de status deve atualizar a cor do indicador visual em tempo real sem a necessidade de recarregar manualmente a página.

## BANCO DE DADOS
### RNF18 O sistema deve manter a integridade dos dados.
- [ ] Não é permitida a exclusão física de um registro de aluno que possua histórico de frequência ou avaliações vinculadas.
- [ ] Toda operação de transferência de dados entre tabelas relacionadas deve ser executada dentro de uma transação (ACID transaction).
- [ ] Campos obrigatórios de formulários não podem receber dados vazios, preenchidos apenas com espaços em branco.
- [ ] O sistema deve validar a unicidade do número de documento (CPF/matrícula) no momento da inclusão de um novo usuário.

### RNF19 O sistema deve estar disponível 24 horas por dia, 7 dias por semana.
- [ ] Os backups diferenciais de dados devem ser executados automaticamente a cada 6 horas.
- [ ] Um backup completo (full backup) do banco de dados deve ser gerado diariamente às 02:00.
- [ ] A retenção de arquivos de backup em nuvem deve ser mantida pelo período mínimo de 90 dias.
- [ ] O processo de restauração do banco de dados deve ser testado automaticamente em ambiente isolado no primeiro dia de cada mês.

### RNF20 O sistema deve garantir que os registros de feedback e desempenho de turmas estejam em conformidade com a Lei Geral de Proteção de Dados.
- [ ] O sistema deve solicitar o aceite formal do Termo de Consentimento e Política de Privacidade no primeiro acesso de qualquer usuário.
- [ ] Dados pessoais de turmas e alunos devem possuir opção de anonimização no banco de dados mediante solicitação formal via canal de privacidade.
- [ ] Os registros de feedback não podem conter informações de identificação pessoal em relatórios exportados para fins estatísticos públicos.
- [ ] O sistema deve disponibilizar um relatório exportável contendo todos os dados pessoais armazenados de um determinado titular quando solicitado.

### RNF21 O sistema deve registrar de forma imutável a data e hora de cada alteração de status.**
- [ ] A data e hora de alteração de status de um registro devem ser gravadas utilizando o horário oficial UTC no servidor.
- [ ] Registros da tabela de histórico de status não podem aceitar comandos do tipo UPDATE ou DELETE no banco de dados.
- [ ] O registro de mudança de status deve incluir obrigatoriamente a justificativa e o identificador do usuário responsável pela alteração.
- [ ] O sistema deve utilizar uma chave de validação de integridade (hash) encadeada entre os registros históricos para garantir que não houve adulteração.

## SEGURANÇA
### RNF22 O sistema deve criptografar dados sensíveis.
- [ ] As senhas de acesso dos usuários devem ser salvas utilizando algoritmo de hash com sal (salted hash) de uso exclusivo do sistema.
- [ ] Dados identificáveis de alunos e turmas armazenados no banco devem ser criptografados em repouso (at rest).
- [ ] Qualquer comunicação entre o cliente e o servidor deve exigir tráfego exclusivo sob protocolo HTTPS com certificado TLS atualizado.
- [ ] Chaves de criptografia e credenciais de acesso a serviços externos devem ser armazenadas em cofre de segredos (secret manager) e rotacionadas periodicamente.

### RNF23 O sistema deve garantir recuperação rápida após pequenas falhas.
- [ ] Em caso de falha de comunicação com a API principal, o sistema deve tentar a reconexão automática até 3 vezes com intervalos progressivos.
- [ ] O sistema deve possuir um mecanismo de Circuit Breaker para isolar módulos que apresentem erros contínuos, mantendo o restante da aplicação operacional.
- [ ] Se a sessão do usuário for interrompida por falha no servidor, os dados inseridos em formulários em preenchimento devem ser preservados na tela localmente.
- [ ] A aplicação deve ser capaz de reiniciar seus serviços de aplicação de forma autônoma (auto-healing) caso detecte parada não planejada.

### RNF24 O sistema deve garantir baixa taxa de erros durante a operação - Resilience4j
- [ ] Erros internos não tratados (erros 500) devem exibir uma tela amigável ao usuário e enviar o rastreio da falha (stacktrace) automaticamente para o monitoramento técnico.
- [ ] Qualquer input de formulário deve passar por sanitização antes de ser persistido para evitar falhas de injeção de código (XSS/SQLi).
- [ ] O sistema deve validar a integridade de dependências externas via testes de saúde (health checks) a cada 5 minutos.