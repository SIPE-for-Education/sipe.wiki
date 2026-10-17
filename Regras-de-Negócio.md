## REGRAS DE NEGÓCIO

### RN01 Cada pessoa deve possuir uma única identidade principal no SIPE
- [ ] O sistema não deve criar uma segunda conta quando um usuário existente aceitar convite institucional.
- [ ] Os vínculos institucionais e o espaço individual devem estar associados à mesma identidade principal.
- [ ] A alteração do e-mail principal não deve criar uma nova identidade.

### RN02 O identificador principal de autenticação deve ser único
- [ ] O sistema deve impedir que duas contas utilizem o mesmo identificador principal.
- [ ] A verificação de unicidade deve ocorrer no backend e ser garantida no banco de dados.

### RN03 O e-mail profissional deve pertencer ao vínculo institucional correspondente
- [ ] Um usuário pode possuir e-mails profissionais diferentes em vínculos distintos.
- [ ] O e-mail profissional não deve ser usado para criar automaticamente outra conta.
- [ ] A alteração do e-mail profissional de um vínculo não deve alterar o e-mail principal da conta.

### RN04 A mudança do e-mail principal deve preservar os dados do usuário
- [ ] Planejamentos, avaliações, materiais, modelos, histórico e demais registros devem permanecer associados à mesma identidade interna.
- [ ] O novo e-mail deve ser verificado e não pode estar associado a outra conta.
- [ ] O sistema deve comunicar a alteração conforme a política de segurança definida.

### RN05 A conta e o vínculo institucional devem possuir estados independentes
- [ ] A conta pode estar ativa mesmo que não possua vínculos institucionais ativos.
- [ ] O encerramento de um vínculo não deve suspender automaticamente a conta.
- [ ] A suspensão da conta deve impedir o acesso conforme a política geral, sem apagar automaticamente os vínculos ou os dados.
- [ ] Utilizar inicialmente os estados de conta Ativa, Suspensa e Encerrada e os estados de vínculo Pendente, Ativo e Encerrado, sujeitos à validação da equipe.
- [ ] Não criar novos estados sem que representem comportamentos ou transições diferentes.

### RN06 O acesso institucional deve depender de um vínculo válido
- [ ] O usuário só pode acessar recursos institucionais quando possuir vínculo ativo e permissão adequada.
- [ ] O encerramento do vínculo deve retirar o acesso à instituição correspondente.
- [ ] Outros vínculos ativos e o espaço individual devem continuar disponíveis, desde que a conta esteja autorizada a acessar o SIPE.

### RN07 As permissões devem respeitar o perfil e o contexto
- [ ] Administrador, Coordenador e Professor devem exercer somente as ações permitidas ao respectivo perfil.
- [ ] O plano individual pago não deve conceder automaticamente permissões institucionais de Administrador ou Coordenador.
- [ ] O acesso aos dados de uma instituição não deve conceder acesso aos dados de outra instituição.

### RN08 O administrador não pode aprovar, reprovar ou editar planejamentos
- [ ] O administrador pode visualizar planejamentos institucionais já aprovados pelo coordenador, quando autorizado.
- [ ] O administrador pode comentar e encaminhar observações ao coordenador.
- [ ] A edição e a decisão de aprovação ou reprovação permanecem indisponíveis ao administrador.
- [ ] O sistema deve manter o registro de autoria e data dos comentários.

### RN09 O plano individual não altera o vínculo institucional
- [ ] O usuário pode utilizar o espaço individual sem vínculo institucional.
- [ ] A assinatura individual e o vínculo institucional devem ser tratados separadamente.
- [ ] O cancelamento ou a alteração do plano individual não deve modificar o perfil institucional do usuário.

### RN10 Os limites dos planos devem ser aplicados no servidor
- [ ] O plano gratuito e o plano pago devem possuir limites e funcionalidades definidos pela equipe.
- [ ] O backend deve verificar a permissão e a cota antes de executar operações limitadas por plano.
- [ ] O sistema não deve depender apenas de bloqueios visuais na interface para aplicar limites.
- [ ] A redução de plano não deve apagar dados automaticamente; o comportamento para dados acima do novo limite deve ser definido antes da implementação.

### RN11 Os convites institucionais devem ser seguros e controlados
- [ ] Cada convite deve estar associado a uma instituição e a um perfil proposto.
- [ ] O convite deve expirar e não pode ser reutilizado após o aceite.
- [ ] Convites revogados ou expirados não devem permitir a criação de vínculo.
- [ ] O sistema deve registrar os eventos relevantes relacionados ao convite.

### RN12 O encerramento de conta deve respeitar a política de dados do SIPE
- [ ] Antes da implementação, a equipe deve definir como tratar dados pessoais, conteúdos individuais e registros institucionais após o encerramento.
- [ ] Dados que precisem ser mantidos por obrigação legal ou por integridade institucional não devem ser removidos indevidamente.
- [ ] A exclusão ou anonimização deve seguir procedimento controlado e auditável.

## PENDÊNCIAS PARA VALIDAÇÃO DA EQUIPE

- [ ] Confirmar o escopo do MVP, incluindo quais funcionalidades individuais gratuitas, pagas e institucionais serão entregues na primeira versão.
- [ ] Definir os limites do plano gratuito e do plano pago, incluindo armazenamento e funcionalidades.
- [ ] Definir se a cobrança e a integração com provedor de pagamento farão parte do MVP ou de uma etapa posterior.
- [ ] Validar os estados propostos para conta e vínculo institucional.
- [ ] Definir a política de retenção, exportação, exclusão e anonimização dos dados.
- [ ] Confirmar a stack tecnológica do projeto antes de fixar bibliotecas específicas. As tecnologias citadas nos requisitos são propostas técnicas e devem ser compatibilizadas com o backend, frontend e infraestrutura efetivamente escolhidos.
- [ ] Definir os limites de desempenho, disponibilidade, backup e recuperação adequados ao ambiente de implantação.