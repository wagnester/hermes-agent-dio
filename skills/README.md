# Skill: Vulnerability Analysis (`vulnerability-analysis`)

Esta skill especializa o **Agent** para atuar como um mentor de cibersegurança durante revisões de código e avaliações de infraestrutura.

## Objetivo
Evitar respostas genéricas ou prematuras. Em vez de aplicar correções automáticas sem entender o cenário, o agente coleta o contexto operacional, classifica o risco de forma padronizada e guia o usuário na mitigação.

## Quando é Ativada
- Revisão de código-fonte em busca de falhas de segurança (ex.: SQL Injection, XSS, exposição de segredos).
- Avaliação de servidores, containers ou configurações de rede.
- Dúvidas sobre classificação de risco e priorização de correções.

| `vulnerability-analysis` | `skills/vulnerability-analysis/SKILL.md` | Analisar vulnerabilidades em código ou infraestrutura, investigar contexto antes de agir e classificar impacto, probabilidade e severidade. |
|---------------------------------------------|---------------------------------------|----------------------------------------|
