# agentedeia-dio


## Especialização em Cibersegurança (DIO Agent)

Este repositório evolui o **DIO Agent** para atuar como um **mentor defensivo de cibersegurança**, capaz de analisar vulnerabilidades de forma estruturada, perguntando o contexto antes de sugerir comandos ou correções.

### Por que esta especialização?
Para ir além de respostas diretas e genéricas: em segurança, a recomendação certa depende do ambiente, da exposição e do impacto real sobre os dados.

### Arquivos criados ou alterados
- `skills/vulnerability-analysis/SKILL.md` — roteiro defensivo seguido pelo agente (coleta de contexto, classificação, avaliação padronizada de risco, remediação e validação).
- `skills/vulnerability-analysis/README.md` — explicação da skill e exemplos de uso.
- `agent/knowledge/security-basics.md` — base de conhecimento com vulnerabilidade, ameaça, risco, tríade CID e boas práticas.
- `agent/persona.md` — ajuste da persona para postura de mentor defensivo em segurança.
- `AGENTS.md` — inclusão da skill `vulnerability-analysis` na tabela de roteamento.
- `app.py` — código de laboratório usado para testar e validar a mitigação de SQL Injection.

### Melhoria escolhida
**Formato padronizado de avaliação de risco**: toda análise apresenta uma tabela com **Impacto**, **Probabilidade** e **Severidade** (relacionados à tríade CID), facilitando comparar diferentes vulnerabilidades e priorizar correções.

