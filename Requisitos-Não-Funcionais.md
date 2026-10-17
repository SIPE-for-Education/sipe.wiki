## ARQUITETURA
### RNF01 O sistema deve responder às operações comuns em até 3 segundos, sob condições normais de uso
- [ ] Redis - Utilizar cache para consultas frequentes somente quando houver benefício medido e estratégia de invalidação definida; o cache não deve ser a fonte oficial de dados ou permissões.
- [ ] Object Storage - Armazenar arquivos enviados pelos usuários com controle de acesso; comprimir ou converter apenas formatos compatíveis, preservando o original quando necessário.
- [ ] CQRS - Avaliar réplicas de leitura para relatórios somente se a carga medida justificar essa complexidade.
- [ ] Resilience4j - Definir timeouts apropriados para chamadas externas e operações sujeitas a falhas; não encerrar indiscriminadamente operações válidas apenas por ultrapassarem 3 segundos.
- [ ] CDN/Compressão HTTP - Servir recursos estáticos por CDN quando justificável e habilitar compressão de respostas compatíveis.

### RNF02 O sistema deve suportar múltiplos usuários simultâneos
- [ ] Sessões/Tokens - Definir expiração e política de inatividade conforme a arquitetura de autenticação; JWT não equivale, por si só, a uma sessão com expiração por inatividade.
- [ ] JPA - Aplicar controle de concorrência nas atualizações simultâneas quando necessário, evitando sobrescrita silenciosa de dados.
- [ ] Message Broker - Processar tarefas em lote em segundo plano quando o volume ou o tempo de execução justificar uma fila; a tecnologia deve ser confirmada no desenho técnico.

### RNF03 O sistema deve manter disponibilidade compatível com a meta operacional definida
- [ ] Manutenção - Avisar previamente sobre manutenções planejadas conforme política operacional definida.
- [ ] Kubernetes/Failover - Definir estratégia e tempo de recuperação após confirmar a infraestrutura de produção e os objetivos de recuperação; Kubernetes é condicional à sua adoção.

### RNF04 O sistema deve suportar o crescimento de usuários
- [ ] Banco de dados - Avaliar particionamento conforme volume, padrão de consulta e medições; não aplicar particionamento anual apenas por atingir um número fixo de registros.
- [ ] Kubernetes - Configurar escalabilidade automática somente se Kubernetes for adotado, com limites definidos a partir de testes de carga.

### RNF05 O sistema deve registrar eventos relevantes de segurança e administração - **Spring Security + JPA**
- [ ] Registrar falhas de autenticação relevantes com data/hora e dados técnicos necessários; registrar IP e identificador informado somente conforme necessidade, política de privacidade e retenção.
- [ ] Registrar autor, data/hora, ação e recurso afetado em alterações administrativas relevantes; registrar valores anteriores/novos apenas quando necessário e autorizado. Dados de notas e frequências dependem da confirmação de que pertencem ao escopo do SIPE.
- [ ] Restringir a leitura, alteração e exclusão dos logs de auditoria e proteger os registros contra adulteração; a imutabilidade absoluta deve ser definida conforme a necessidade de auditoria.
- [ ] Definir prazo de retenção e arquivamento dos logs conforme as necessidades de segurança e a legislação aplicável.

### RNF06 O sistema deve permitir monitoramento de desempenho - **OpenTelemetry + Prometheus + Grafana**
- [ ] Coletar métricas relevantes de memória, CPU, tráfego, erros e latência em intervalos definidos para monitoramento.
- [ ] Definir limites e destinatários para alertas de consumo de recursos e indisponibilidade conforme a infraestrutura.
- [ ] Monitorar a latência das rotas de API mais utilizadas em painel técnico restrito aos usuários autorizados.
- [ ] Identificar consultas ao banco que excedam um limite de lentidão definido e validado por medições.

### RNF07 O sistema deve possuir integração com serviços de envio de e-mails
- [ ] E-mails de recuperação de senha devem ser enviados em até 2 minutos após a solicitação do usuário.
- [ ] Utilizar provedor autenticado de e-mails transacionais e configurar SPF, DKIM e, quando possível, DMARC para o domínio remetente.
- [ ] Em caso de falha, realizar tentativas limitadas de reenvio em fila; distinguir falhas temporárias de rejeições permanentes e não marcar o destinatário como inválido apenas por falha temporária.
- [ ] As mensagens enviadas não devem conter dados sensíveis diretamente no corpo do e-mail, utilizando links autenticados para acesso seguro.

## API
- [ ] Listagens extensas devem usar paginação; o tamanho padrão e o máximo devem ser definidos e validados por testes de carga.
- [ ] Cada endpoint deve documentar se aceita atualização parcial ou o recurso completo; o formato deve ser consistente e validado pelo backend.
- [ ] Erros classificados como bloqueantes devem gerar alerta ao canal de sustentação definido, sem expor credenciais ou dados sensíveis.

### RNF08 O sistema deve responder às operações comuns em até 3 segundos, sob condições normais de uso
- [ ] Observabilidade - Registrar a duração das requisições e identificar operações que excedam o limite estabelecido, sem registrar credenciais ou dados pessoais desnecessários.
- [ ] Redis - Utilizar cache para consultas frequentes quando houver benefício medido e estratégia de invalidação definida; o cache não deve ser a fonte oficial de permissões ou dados transacionais.
- [ ] CDN - Servir arquivos estáticos e recursos públicos por uma rede de distribuição de conteúdo quando a infraestrutura e o volume justificarem seu uso.
- [ ] Compressão HTTP - Habilitar compressão de respostas compatíveis no servidor ou proxy reverso.
- [ ] Timeout - Definir limites de tempo para chamadas a serviços externos e informar o usuário quando uma operação não puder ser concluída no tempo esperado.
- [ ] Testes de desempenho - Validar o tempo de resposta com cenários representativos de carga.

### RNF09 O sistema deve proteger as credenciais e os mecanismos de autenticação
- [ ] Argon2id - Armazenar senhas somente como hashes adaptativos com salt individual.
- [ ] TLS/HTTPS - Criptografar o tráfego entre cliente, aplicação e serviços externos.
- [ ] Cookies de sessão - Quando utilizados, configurar os atributos Secure, HttpOnly e SameSite de acordo com o fluxo de autenticação.
- [ ] Tokens - Quando utilizados, definir expiração, validação de assinatura, escopo e estratégia de revogação; não armazenar segredos no código-fonte.
- [ ] Gerenciador de segredos - Armazenar chaves e credenciais fora do repositório e dos arquivos públicos de configuração.
- [ ] MFA - Avaliar autenticação multifator para contas administrativas conforme o escopo aprovado.

### RNF10 O sistema deve garantir isolamento e autorização dos dados
- [ ] Backend - Validar autenticação, perfil, vínculo, contexto e propriedade do recurso em cada operação protegida.
- [ ] PostgreSQL - Aplicar chaves estrangeiras, restrições de integridade e índices adequados aos relacionamentos entre contas, vínculos e instituições.
- [ ] Testes automatizados - Cobrir tentativas de acesso cruzado entre usuários, instituições e espaços individuais.
- [ ] API - Retornar resposta de acesso negado sem expor conteúdo protegido ou detalhes internos desnecessários.
- [ ] Logs - Não registrar senhas, tokens de sessão, links de recuperação completos ou conteúdo pedagógico sensível sem necessidade justificada.

### RNF11 O sistema deve proteger os dados pessoais tratados pela plataforma
- [ ] LGPD - Implementar medidas técnicas e organizacionais compatíveis com a legislação de proteção de dados aplicável.
- [ ] Minimização de dados - Coletar somente os dados necessários para os recursos disponibilizados.
- [ ] Criptografia - Utilizar TLS/HTTPS em trânsito e avaliar criptografia em repouso nos serviços de banco de dados e armazenamento.
- [ ] Retenção - Definir prazos e procedimentos para retenção, exportação, exclusão e anonimização de dados.
- [ ] Controle de acesso - Restringir o acesso administrativo a dados pessoais ao necessário para a função exercida.

### RNF12 O sistema deve registrar eventos relevantes de segurança e administração
- [ ] Logs estruturados - Registrar autenticações relevantes, falhas repetidas, alterações de e-mail, redefinições de senha, mudanças de estado, alterações de perfil e gestão de convites.
- [ ] Auditoria - Registrar autor, data, ação e recurso afetado nos eventos administrativos relevantes.
- [ ] Proteção dos logs - Restringir leitura e alteração dos registros de auditoria.
- [ ] Retenção de logs - Definir prazo de retenção compatível com as necessidades de segurança e a legislação aplicável.
- [ ] Observabilidade - Utilizar ferramentas de monitoramento e alertas compatíveis com a infraestrutura escolhida, sem incluir credenciais ou dados sensíveis.

### RNF13 O sistema deve manter a integridade dos dados durante alterações de conta e vínculo
- [ ] PostgreSQL - Utilizar transações para alterações que envolvam múltiplos registros relacionados.
- [ ] E-mail principal - Concluir a alteração somente após a verificação do novo endereço e a validação de unicidade.
- [ ] Identidade - Alterar o e-mail principal sem substituir o identificador interno da conta nem romper referências existentes.
- [ ] Vínculos - Garantir que alterar ou encerrar um vínculo afete somente as permissões e os dados associados àquele vínculo.
- [ ] Testes - Criar testes para garantir que planejamentos, materiais, avaliações e histórico permaneçam associados ao usuário correto.

### RNF14 O sistema deve manter disponibilidade e recuperação compatíveis com o uso esperado
- [ ] Backup - Realizar cópias de segurança periódicas do banco de dados e dos arquivos, com política de retenção definida.
- [ ] Restauração - Testar periodicamente a restauração dos backups.
- [ ] Object Storage - Armazenar materiais e anexos em serviço de armazenamento de objetos com controle de acesso.
- [ ] Monitoramento - Monitorar disponibilidade, erros e capacidade dos serviços essenciais.
- [ ] Recuperação - Definir objetivos de recuperação e perda de dados aceitável antes de estabelecer a infraestrutura de produção.

### RNF15 O sistema deve permitir evolução e manutenção segura
- [ ] Arquitetura de aplicação - Separar autenticação, autorização, gestão de contas, vínculos institucionais e planos em componentes com responsabilidades claras.
- [ ] API - Documentar contratos, códigos de erro e regras de autorização dos endpoints.
- [ ] Testes automatizados - Manter testes unitários e de integração para autenticação, convites, alteração de e-mail, permissões e limites de plano.
- [ ] Gestão de dependências - Manter bibliotecas atualizadas e corrigir vulnerabilidades relevantes.
- [ ] Migrações de banco - Versionar alterações do esquema do banco de dados e validar sua aplicação nos ambientes de desenvolvimento e implantação.

### RNF16 O sistema deve permitir o envio e a disponibilização segura de arquivos
- [ ] Object Storage - Armazenar materiais e anexos em serviço de armazenamento de objetos, em vez de depender exclusivamente do disco local da aplicação.
- [ ] Validação de arquivos - Validar tamanho, extensão e tipo real do conteúdo antes de aceitar um arquivo.
- [ ] Controle de acesso - Proteger arquivos privados e validar a autorização antes de permitir seu download.
- [ ] URLs temporárias - Quando aplicável, utilizar links assinados com validade limitada para disponibilizar arquivos privados.
- [ ] Processamento de arquivos - Aplicar verificações de segurança e, quando necessário, análise antimalware antes de disponibilizar arquivos enviados por usuários.
- [ ] Compressão e conversão - Aplicar compressão ou conversão somente aos formatos compatíveis, preservando os arquivos originais quando necessário.

## FRONT END / UX/UI
### RNF17 O sistema deve possuir controle de acesso por perfil
- [ ] Professores só podem visualizar relatórios de turmas e planejamentos aos quais tenham vínculo e permissão.
- [ ] A exclusão definitiva deve ser restrita a usuários explicitamente autorizados, conforme as permissões definidas para os perfis do SIPE.
- [ ] Não definir permissões para o perfil Aluno até que esse perfil e os respectivos dados sejam confirmados no escopo do SIPE.

### RNF18 O sistema deve permitir uso em redes com baixa velocidade de internet
- [ ] O sistema deve utilizar técnicas de lazy loading para carregar imagens e componentes gráficos apenas quando entrarem na área de visualização.

### RNF19 O sistema deve sincronizar dados automaticamente após reconexão, caso o suporte offline seja aprovado
- [ ] Se o suporte offline for aprovado, definir quais dados podem ser armazenados localmente e protegê-los contra acesso não autorizado.
- [ ] Se o suporte offline for aprovado, sincronizar dados após reconexão e definir tratamento explícito de conflitos; não adotar automaticamente a regra de que a última alteração vence.
- [ ] Se houver sincronização offline, definir prioridades conforme as operações reais do SIPE; não pressupor lançamentos de notas, que não estão confirmados no escopo.
- [ ] Preservar temporariamente o conteúdo de formulários durante falhas transitórias quando isso puder ser feito com segurança, sem armazenar segredos no navegador.

### RNF20 O sistema deve possuir interface intuitiva
- [ ] Todos os formulários de cadastro devem exibir mensagens de validação diretamente abaixo do campo com erro antes do envio.
- [ ] Organizar menus de acordo com as tarefas principais e validar sua clareza em testes de usabilidade; evitar limite fixo de opções sem validação.
- [ ] Termos técnicos do sistema devem ser substituídos por linguagem simples e alinhada ao contexto educacional.
- [ ] Ações destrutivas (como remover um registro) devem exigir obrigatoriamente uma etapa de confirmação prévia com o usuário.

### RNF21 O sistema deve ser responsivo
- [ ] Em telas menores, adaptar tabelas e navegação para manter a leitura e as ações utilizáveis; validar os pontos de quebra nos dispositivos suportados.
- [ ] Os elementos clicáveis na versão mobile devem possuir uma área de toque mínima de 44x44 pixels.
- [ ] O menu de navegação lateral deve se recolher automaticamente em formato "hambúrguer" em dispositivos móveis.
- [ ] Gráficos e painéis do sistema devem redimensionar dinamicamente ao alterar a orientação do dispositivo (retrato/paisagem).

### RNF22 O sistema deve oferecer suporte técnico ao usuário
- [ ] Se o suporte interno fizer parte do escopo, disponibilizar formulário de chamados com prioridade; caso contrário, definir canal externo de suporte.
- [ ] Se a central de ajuda fizer parte do escopo, disponibilizar FAQ pesquisável; sua inclusão no MVP deve ser confirmada.
- [ ] Coletar informações técnicas do ambiente somente quando necessárias ao diagnóstico e informar o usuário sobre essa coleta.

### RNF23 O sistema deve apresentar feedback visual para ações do usuário
- [ ] Exibir indicador de carregamento em operações demoradas, com limiar validado pela experiência de uso.
- [ ] Informar sucesso ou falha de forma clara; a duração e posição das notificações devem ser consistentes e acessíveis.
- [ ] Identificar erros de campo por texto e indicador visual; não depender apenas da cor.
- [ ] Prevenir envios duplicados enquanto uma operação estiver em andamento, permitindo nova tentativa após falha.

### RNF24 O sistema deve permitir configuração de temas (modo claro/escuro), caso a funcionalidade seja aprovada
- [ ] O sistema deve detectar automaticamente a preferência de tema do sistema operacional do usuário no primeiro acesso.
- [ ] Se houver autenticação e suporte entre dispositivos, salvar a preferência na conta; caso contrário, mantê-la localmente.
- [ ] O contraste de cores das fontes nos modos claro e escuro deve seguir o nível mínimo AA das diretrizes de acessibilidade (WCAG).
- [ ] A alternância entre o modo claro e escuro deve ser executada instantaneamente sem necessidade de recarregar a página.

### RNF25 O sistema deve apresentar indicadores visuais de status.
- [ ] Definir cores consistentes por estado e manter o mesmo significado em toda a interface; não depender apenas da cor para comunicar o status.
- [ ] Os indicadores de status devem conter texturas ou ícones associados para garantir acessibilidade a usuários com daltonismo.
- [ ] O status atual de um processo deve ser exibido destacado no topo do cabeçalho do registro correspondente.
- [ ] A alteração de status deve atualizar a cor do indicador visual em tempo real sem a necessidade de recarregar manualmente a página.

## BANCO DE DADOS
### RNF26 O sistema deve manter a integridade dos dados.
- [ ] Preservar registros históricos quando houver dependências ou obrigação de retenção; dados de alunos, frequência e avaliações dependem da confirmação de que pertencem ao escopo do SIPE.
- [ ] Toda operação de transferência de dados entre tabelas relacionadas deve ser executada dentro de uma transação (ACID transaction).
- [ ] Campos obrigatórios de formulários não podem receber dados vazios, preenchidos apenas com espaços em branco.
- [ ] Aplicar restrições de unicidade aos identificadores realmente utilizados pelo SIPE; CPF e matrícula não devem ser exigidos sem decisão de escopo.

### RNF27 O sistema deve manter disponibilidade e backups conforme a meta operacional definida.
- [ ] Definir frequência de backups com base nos objetivos de recuperação e na perda de dados aceitável.
- [ ] Definir periodicidade e horário dos backups completos de acordo com a infraestrutura e a política de operação.
- [ ] Definir o prazo de retenção dos backups conforme necessidades operacionais, legais e de privacidade.
- [ ] Testar periodicamente a restauração dos backups em ambiente isolado e registrar o resultado.

### RNF28 O sistema deve proteger dados pessoais e atender às obrigações aplicáveis da LGPD.
- [ ] Apresentar aviso de privacidade e registrar consentimento quando essa for a base legal aplicável; não exigir consentimento genérico para todo tratamento.
- [ ] Definir procedimentos para atender solicitações legítimas de anonimização, correção ou exclusão conforme a finalidade, a base legal e as obrigações de retenção.
- [ ] Os registros de feedback não podem conter informações de identificação pessoal em relatórios exportados para fins estatísticos públicos.
- [ ] Disponibilizar mecanismo para atender solicitações legítimas de acesso e exportação dos dados pessoais do titular, conforme a legislação aplicável.

### RNF29 O sistema deve registrar data e hora das alterações de estado relevantes.
- [ ] A data e hora de alteração de status de um registro devem ser gravadas utilizando o horário oficial UTC no servidor.
- [ ] Restringir alterações e exclusões do histórico de estados conforme a política de auditoria; imutabilidade em nível de banco deve ser adotada apenas se justificada.
- [ ] Registrar autor e data/hora nas mudanças relevantes; exigir justificativa quando a regra de negócio ou o tipo de mudança exigir.
- [ ] Avaliar hash encadeado somente se houver necessidade formal de comprovação de integridade de auditoria.

## SEGURANÇA
### RNF30 O sistema deve proteger criptograficamente dados sensíveis.
- [ ] Armazenar senhas com algoritmo adaptativo de hash e salt individual, como Argon2id; nunca armazenar senhas em texto puro.
- [ ] Avaliar e configurar criptografia em repouso para banco de dados, backups e armazenamento conforme os serviços escolhidos e a classificação dos dados.
- [ ] Qualquer comunicação entre o cliente e o servidor deve exigir tráfego exclusivo sob protocolo HTTPS com certificado TLS atualizado.
- [ ] Chaves de criptografia e credenciais de acesso a serviços externos devem ser armazenadas em cofre de segredos (secret manager) e rotacionadas periodicamente.

### RNF31 O sistema deve permitir recuperação após falhas.
- [ ] Realizar tentativas limitadas de reconexão com intervalos progressivos para falhas transitórias, evitando repetição ilimitada.
- [ ] Utilizar Circuit Breaker quando aplicável às chamadas externas ou dependências sujeitas a falhas.
- [ ] Preservar temporariamente os dados de formulários durante falhas transitórias quando isso puder ser feito com segurança.
- [ ] Configurar reinício automático/auto-healing conforme os recursos da infraestrutura de implantação escolhida.

### RNF32 O sistema deve reduzir falhas e tratar erros de forma segura - Resilience4j
- [ ] Erros internos devem apresentar mensagem segura e compreensível ao usuário; detalhes técnicos completos devem ficar restritos aos logs de acesso autorizado.
- [ ] Validar e tratar entradas conforme o contexto de uso; prevenir XSS por codificação de saída e prevenir SQL injection por consultas parametrizadas, sem depender apenas de sanitização.
- [ ] Monitorar a saúde de dependências externas em intervalos configurados conforme criticidade, evitando impor frequência fixa sem necessidade.