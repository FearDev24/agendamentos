# Desenvolvimento assistido por IA

## Evidência

`AGENTS.md`, `docs/FSD.md`, `docs/PLANO.md`, `docs/STATUS.md` e `docs/ERROS.md` são a fonte de verdade do projeto. O proprietário informa uso de Codex, Claude Code e ChatGPT no planejamento, implementação, investigação, testes e revisão.

Esta auditoria registra somente fatos visíveis no repositório e resultados de comandos realmente executados. Prompts históricos, revisões humanas e métricas não são reconstruídos quando não estão registrados.

## Fluxo recomendado

1. Ler FSD, arquivos vivos e critérios da fase.
2. Executar o teste correspondente, incluindo caminhos de falha.
3. Fazer a menor mudança verificável.
4. Revisar o diff e a superfície de segurança.
5. Rodar novamente a bateria e registrar resultado em `docs/STATUS.md`.

## Responsabilidade humana

O proprietário define requisitos, fornece credenciais somente no ambiente correto, revisa o código, valida o comportamento visual e decide a publicação. Nenhuma badge ou alegação de funcionamento deve ser criada sem resultado observado.
