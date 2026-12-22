---
title: "Exercício 3 - MCP com Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Neste exercício, você conectará o servidor MCP do Playwright ao Copilot Chat e o usará para validar a funcionalidade no navegador.

## Configure o servidor MCP

1. Abra a paleta de comandos no VS Code.
2. Procure o comando relacionado à configuração de servidores MCP.
3. Adicione o servidor Playwright fornecido pelo workshop.
4. Reinicie a sessão do Copilot, se solicitado.

## Valide a interface

Solicite ao Copilot que:

- abra a aplicação no navegador;
- navegue até a página de jogos;
- aplique os filtros;
- confirme que os resultados correspondem aos critérios;
- informe erros, avisos ou problemas de acessibilidade encontrados.

## Corrija problemas

Revise o relatório do Playwright e peça ao Copilot para corrigir falhas específicas. Repita os testes até que o comportamento seja adequado.

> [!CAUTION]
> Não aceite alterações não relacionadas. Revise o diff e preserve o escopo da funcionalidade.

## Resumo

Você conectou ferramentas externas ao Copilot e validou o trabalho em um navegador real.

Continue no [Exercício 4 - Agentes personalizados][next-lesson].

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
