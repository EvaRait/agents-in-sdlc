---
title: "Lição 7 - Criar e usar um agente de QA"
description: "Crie um agente personalizado de QA que combine requisitos da issue, a skill quality-checks e o Playwright MCP."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Você já usou a skill `quality-checks` e o Playwright MCP. Agora reunirá essas capacidades em um agente personalizado com um processo de QA definido.

Nesta lição, você:

- entenderá como agentes usam instruções, skills e ferramentas MCP;
- criará e revisará um perfil de garantia de qualidade;
- selecionará o agente de QA e revisará suas conclusões.

## Crie o perfil de QA

Solicite ao agente padrão:

```plaintext
Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

Just create the profile for now so I can review it.
```

## Inspecione o perfil

1. Use `/diff` para abrir `.github/agents/qa.agent.md`.
2. Confira o frontmatter: `description` é obrigatório.
3. Confirme que o agente:
   - começa pelos requisitos;
   - segue as instruções do repositório;
   - executa a skill `quality-checks`;
   - usa Playwright MCP;
   - apresenta evidências;
   - não altera código sem autorização;
   - não confirma alterações nem abre pull requests.

## Execute o QA

1. Ative o agente:

   ```plaintext
   /agent QA
   ```

2. Solicite a revisão:

   ```plaintext
   Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
   ```

3. Leia o relatório e aprove ou solicite correções.

## Resumo e próximos passos

Você criou uma função reutilizável de garantia de qualidade e a usou para revisar a funcionalidade.

Continue em [Criar um pull request e usar o Agent Merge][next-lesson].

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
