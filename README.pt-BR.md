# AgendaBarber Web

[English](README.md)

Sistema web de agendamentos e gestão operacional para uma barbearia ou negócio de estética de uma única unidade, com áreas pública, cliente, profissional e administrativa.

## Status

**Protótipo com as fases funcionais registradas, ainda em validação.** O repositório possui as nove fases planejadas, suítes executáveis em PHP, gateway de pagamento sandbox e documentação de deploy. A publicação real ainda exige validação do ambiente, rotação de credenciais e decisão sobre as pendências de segurança documentadas.

## Funcionalidades

- Cadastro, login, perfil e recuperação de senha.
- Catálogo de serviços, profissionais, jornadas e bloqueios.
- Fluxo de agendamento com retenção temporária.
- Áreas protegidas por perfil para cliente, profissional e administrador.
- Financeiro, relatórios, auditoria e restauração de exclusões lógicas.
- Adaptador Mercado Pago e gateway sandbox local.
- CSRF, PDO com prepared statements, escape de saída, cabeçalhos de segurança e bloqueio de pastas internas.
- PWA e interface responsiva.

## Execução local

Requer PHP 8.x, Apache e MySQL/MariaDB. Copie `config/config.example.php` para `config/config.php`, preencha credenciais fictícias de desenvolvimento e gere uma chave de criptografia própria.

```bash
php database/migrate.php
php database/migrate.php --status
php database/seed_demo.php
php tests/TestRunner.php
```

O seed recusa ambientes que não estejam marcados como desenvolvimento. Nunca o execute com dados reais.

## Auditoria

O ambiente desta auditoria não tinha PHP instalado; nenhum teste PHP foi declarado como executado. Foi adicionado um workflow de lint para detectar erros de sintaxe em futuros branches.

Antes de produção, consulte `docs/STATUS.md`, especialmente tokens de recuperação em texto, CSP com inline e ausência de MFA.

## Desenvolvimento assistido por IA

O projeto possui `AGENTS.md` e documentação de fases para continuidade entre agentes. O proprietário informa uso de Codex, Claude Code e ChatGPT no planejamento, implementação, testes e revisão. Consulte [docs/AI_DEVELOPMENT.md](docs/AI_DEVELOPMENT.md) e [docs/CASE_STUDIES.md](docs/CASE_STUDIES.md).

## Autor e licença

Leonardo Alves Delfino.

Nenhum arquivo de licença foi encontrado na auditoria; nenhuma licença foi escolhida em nome do autor.
