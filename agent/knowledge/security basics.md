Fundamentos de Segurança da Informação

Material de consulta rápida para apoiar as análises do agente.

Conceitos Principais

Vulnerabilidade: uma fraqueza ou falha no código, configuração ou processo que pode ser explorada.

Ameaça: qualquer agente ou evento com potencial de explorar uma vulnerabilidade (atacante externo, malware, erro interno).

Risco: a combinação entre a probabilidade de uma ameaça explorar uma falha e o impacto que isso causaria ao negócio.

Tríade CID

Confidencialidade: garantir que a informação seja acessada apenas por pessoas autorizadas.

Integridade: assegurar que os dados não sejam alterados ou corrompidos sem permissão.

Disponibilidade: manter sistemas e dados acessíveis sempre que forem necessários.

Boas Práticas Essenciais

Nunca concatenar entradas de usuário diretamente em consultas de banco de dados (usar sempre consultas parametrizadas).

Aplicar o princípio do menor privilégio em contas de sistema e banco de dados.

Validar e sanitizar toda entrada externa antes de processar.

Manter logs de auditoria ativos sem registrar senhas ou dados sensíveis em texto claro.
