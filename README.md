# agente-ciberseguranca-dio

GuardAI - Agente Especialista em Análise de Vulnerabilidades

Repositório criado para entregar o desafio GuardAI do curso de cibersegurança da DIO. O objetivo foi pegar a estrutura base do DIO Agent e especializar ele por meio de arquivos de instrução, conhecimento e persona, fazendo com que ele atue como um analista de segurança que investiga o contexto antes de sair dando respostas prontas.

O que foi criado e alterado no repositório

Para ensinar essa especialização ao agente sem precisar treinar nenhum modelo, organizei os seguintes arquivos:

skills/vulnerability-analysis/SKILL.md: roteiro de regras defensivas que o agente segue para fazer perguntas de contexto, medir impacto e probabilidade, classificar a severidade e orientar a correção.

skills/vulnerability-analysis/README.md: resumo em linguagem simples explicando o propósito dessa habilidade para quem abrir o projeto.

agent/knowledge/security-basics.md: arquivo de referência com conceitos fundamentais (vulnerabilidade, ameaça, risco, tríade CID e boas práticas de proteção).

agent/persona.md: ajuste no comportamento do agente para ele agir de forma analítica, educativa e focada em prevenção.

AGENTS.md: atualização na tabela de habilidades para o agente reconhecer quando ativar a análise de vulnerabilidades.

Como rodar o agente

Clone este repositório na sua máquina.

Abra o terminal na pasta do projeto e inicie o Hermes com o DIO Agent configurado.

Envie um trecho de código (como um login em Python com SQL concatenado) ou descreva um cenário de infraestrutura para o agente iniciar a análise guiada.

Melhoria implementada

Além do fluxo básico de análise de código, adicionei uma etapa obrigatória de triagem de ambiente na skill. Antes de classificar a severidade da falha, o agente pergunta se o sistema está exposto diretamente na internet ou apenas em rede interna, e se lida com dados sensíveis, ajustando a prioridade da correção com base nisso.
