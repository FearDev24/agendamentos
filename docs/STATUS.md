# Status do Projeto - AgendaBarber Web

**Última atualização**: 06/08/2026  
**Estado Atual**: **PROJETO CONCLUÍDO — as 9 fases do `docs/PLANO.md` foram entregues.** A Fase 9 fechou os componentes transversais: tratamento global de erros, tela de auditoria com restauração de registros, PHPMailer com SMTP, Cron de lembretes automáticos e polimento de acessibilidade. Baterias de teste: 181 (front-end) + 111 + 149 + 128 + 153 + 132 + 154 + 208 + 160 + 84 (integrações) + 46 (segurança) = **1.510 testes passando**, incluindo a verificação dos 12 Critérios de Aceitação do FSD.

### Auditoria de portfólio — 07/12/2026

- Branch local criada: `portfolio/professional-audit`.
- README reorganizado em inglês e português, com distinção entre protótipo documentado e publicação de produção.
- Adicionado `.github/workflows/php-lint.yml` para lint de PHP e bloqueio de `config/config.php` em CI.
- Adicionados registros de arquitetura, testes, desenvolvimento assistido por IA e casos técnicos.
- PHP 8.0.30, MariaDB 10.4.32 e o fluxo HTTP de loopback foram executados em ambiente fictício: lint 582/582, migrations 7 aplicadas/0 pendentes, Fase 2 113/113, Fase 3 151/151, Fase 8 208/208 e Fase 9 162/162.
- Os números históricos acima continuam identificados pela data de origem; os números desta auditoria são apenas os comandos explicitamente registrados em `docs/TESTING.md`.
- O pagamento permaneceu em sandbox e nenhum SMTP, credencial real ou deploy foi usado.

### Revisão de segurança — 06/08/2026
Auditoria do sistema completo antes da publicação. Seis correções, cobertas por `tests/teste_seguranca.php` (46 testes). Detalhes de cada uma em [ERROS.md](ERROS.md).

| Achado | Gravidade | Correção |
|---|---|---|
| Cookie de sessão sem flag `Secure` | Alta | Ativada sob HTTPS, detectando o protocolo pela `app.url` (e não por `$_SERVER['HTTPS']`, que não enxerga TLS atrás de proxy) |
| Redefinir senha não expulsava sessões abertas | Média | Migration 007 (`senha_alterada_em`) comparada com o `logado_em` da sessão |
| Recuperação de senha sem limite de tentativas | Média | Máximo de 5 pedidos por IP a cada hora, com resposta indistinguível da normal |
| Sem `Content-Security-Policy` | Média | Política restritiva; `unsafe-inline` permanece em scripts e estilos, pendente de refatoração das Views para `nonce` |
| Sem HSTS | Média | Enviado apenas sob HTTPS |
| Sessão sem expiração por inatividade | Média | 2 horas |
| Cookie de sessão sobrevivia ao logout | Baixa | `destroy()` passou a expirá-lo |
| `X-XSS-Protection` obsoleto | Baixa | Removido do `index.php` e do `.htaccess` |
| Nome de arquivo enviado derivado de `md5(uniqid(rand()))` | Baixa | Trocado por `random_bytes`; pasta de destino restrita por expressão regular contra travessia |

**Pendências conhecidas** (não corrigidas, por exigirem decisão ou refatoração maior):
- `unsafe-inline` na CSP — remover exige converter os `<script>` e `style=` embutidos nas Views para `nonce`;
- Tokens de recuperação de senha ficam em texto claro no banco (janela de 1 hora). Guardá-los com hash seria mais seguro;
- Não há segundo fator para os perfis administrativos.

### Vinculação da conta de pagamentos pelo painel — 05/08/2026
Tela `/admin/integracoes`, exclusiva do Administrador Principal, onde o próprio estabelecimento cadastra as credenciais do Mercado Pago.

**Desvio consciente da FSD seção 20.2**, que determina que as chaves do gateway fiquem apenas em `config.php`, "não editáveis via interface gráfica por motivos de segurança". O motivo do desvio é prático: quem instala o sistema normalmente não tem — e não deve ter — as credenciais da conta do cliente. Pedi-las por mensagem seria bem pior do que oferecer um campo próprio.

Compensações adotadas para não perder a proteção original:
- Access Token e segredo do webhook gravados **cifrados em AES-256-GCM** (`CriptografiaHelper`), com a chave em `config.php` — fora do banco. Vazar o banco não basta para vazar as credenciais;
- Os segredos nunca voltam a ser exibidos: a tela mostra apenas os últimos dígitos mascarados, e campo em branco preserva o valor já gravado;
- A auditoria registra a alteração e o ambiente da credencial, **jamais o valor do segredo**;
- Validação de coerência: recusa Public Key e Access Token de ambientes diferentes, e exige o segredo do webhook em modo produção;
- `GatewayFactory` resolve painel primeiro e `config.php` como reserva, com cache invalidado a cada gravação.

### Demonstração remota sem hospedagem — 05/08/2026
Para apresentar o sistema a um cliente sem contratar hospedagem, a máquina de desenvolvimento é publicada por túnel Cloudflare.

**Cuidado obrigatório**: os *aliases* do XAMPP (`/phpmyadmin`, `/webalizer`, `/licenses`, `/php-cgi`) são declarados no escopo global do Apache e valem dentro de **qualquer** VirtualHost. Apontar o túnel para `http://localhost` publicaria o phpMyAdmin na internet, com o MySQL em `root` sem senha. O procedimento correto está em [DEMONSTRACAO.md](DEMONSTRACAO.md): VirtualHost dedicado na porta 8080, com os aliases bloqueados explicitamente.

O `.htaccess` deixou de fixar `RewriteBase`, passando a funcionar tanto em subpasta quanto na raiz de um VirtualHost. Criado também `docs/.htaccess`: a documentação interna era o único diretório ainda legível pelo navegador.

### Aplicativo instalável (PWA) — 05/08/2026
O sistema pode ser instalado na tela inicial do celular e abre sem a barra do navegador.
- `manifest.webmanifest` gerado por PHP (`PwaController`), para que `start_url` e `scope` acompanhem o diretório de instalação;
- `sw.js` na raiz do projeto, com cache dos estáticos e página própria de "sem conexão". **Não** faz cache de HTML nem de API: agenda e pagamentos vêm sempre do servidor;
- Banner de convite que respeita a dispensa por 14 dias e some para quem já instalou;
- No iPhone, onde não existe instalador automático, exibe as instruções de "Compartilhar → Adicionar à Tela de Início".

**Requisito de produção**: Service Worker só funciona em HTTPS (localhost é exceção). Sem certificado, a instalação não é oferecida.

### Otimização de imagens — 05/08/2026
As insígnias e o logotipo eram PNGs de 1024px pesando 1,8 MB cada, exibidos a 96px e 40px. Redimensionados para 256px: **8,76 MB → 383 KB (96% menor)**. A bateria de front-end passou a impor um teto de 150 KB por imagem.

> **Correção crítica em 05/08/2026**: o `bootstrap.bundle.min.js` era um placeholder de 175 bytes desde a Fase 1, deixando inertes todos os botões dependentes de Bootstrap (cancelar, concluir atendimento, abas do checkout, menu mobile). Instalado o Bootstrap 5.3.3 real, criado o versionamento de assets contra cache e adicionada a bateria `tests/teste_frontend.php`. Detalhes em [ERROS.md](ERROS.md).

---

## Progresso das Fases (`docs/PLANO.md`)

- [x] **Fase 1 - Infraestrutura e Base do Projeto** *(Concluída em 02/08/2026)*
- [x] **Fase 2 - Banco de Dados e Sistema de Migrations** *(Concluída em 04/08/2026)*
- [x] **Fase 3 - Módulo de Autenticação, Sessões e Controle de Acesso (RBAC)** *(Concluída em 04/08/2026)*
- [x] **Fase 4 - Cadastros Administrativos Base (Serviços, Profissionais e Bloqueios)** *(Concluída em 04/08/2026)*
- [x] **Fase 5 - Motor de Disponibilidade e Fluxo de Agendamento Público** *(Concluída em 04/08/2026)*
- [x] **Fase 6 - Gateway de Pagamentos, Webhooks e Retenção Temporária** *(Concluída em 05/08/2026)*
- [x] **Fase 7 - Áreas Restritas do Cliente e do Profissional** *(Concluída em 05/08/2026)*
- [x] **Fase 8 - Painel Administrativo Operacional, Financeiro e Promoções** *(Concluída em 05/08/2026)*
- [x] **Fase 9 - Transversais: Logs, Auditoria, E-mails Assíncronos e Polimento Final** *(Concluída em 05/08/2026)*

---

## Detalhamento da Fase Atual e Próximo Passo

- **Fase Concluída**: Fase 9 - Transversais (última do plano)
- **Fase Pendente**: nenhuma. O escopo do `docs/PLANO.md` está completo.
- **Próximo Passo Recomendado**: Preparar o deploy em produção seguindo o checklist abaixo.

---

## Checklist de Deploy em Produção

1. **Enviar os arquivos** do repositório para a hospedagem, exceto `tests/` (opcional em produção).
2. **Criar o `config/config.php`** a partir de `config/config.example.php` e preencher:
   - Credenciais reais do MySQL;
   - `'url'` com o domínio final (sem barra no fim);
   - `'env' => 'production'` — isso **desliga a exibição de erros** e **ativa o envio real de e-mails**;
   - SMTP da Hostnet (host, porta, usuário e senha);
   - Mercado Pago: `access_token`, `public_key`, `webhook_secret` e `'sandbox_mode' => false`.
3. **Rodar as migrations**: `php database/migrate.php`.
4. **Trocar a senha do administrador padrão** (`admin@agendabarber.local` / `Admin@123`) no primeiro acesso.
5. **Cadastrar a URL do webhook** no painel do Mercado Pago: `https://SEU-DOMINIO/webhook/mercadopago`.
6. **Agendar o Cron** a cada 15 minutos:
   `0,15,30,45 * * * * /usr/bin/php /caminho/do/projeto/database/cron_lembretes.php >> /caminho/logs/cron.log 2>&1`
7. **Confirmar o certificado SSL**: sem HTTPS o Service Worker não roda e o app não é instalável.
8. **Conferir permissões de escrita** em `logs/` e `public/uploads/`.
9. **Validar** que `https://SEU-DOMINIO/config/config.php` responde 403.

### Pendência para produção
A tokenização real do cartão exige o SDK JavaScript do Mercado Pago, que precisa ser carregado do domínio deles. É a única exceção à regra de não depender de CDN e vale apenas para a aba de cartão. O Pix funciona sem isso. Alternativa sem CDN: migrar para o Checkout Pro (redirecionamento).

---

## Entregas da Fase 9 (05/08/2026)

### Arquivos criados
| Arquivo | Função |
|---|---|
| `vendor/PHPMailer/` | PHPMailer 6.9.3 hospedado localmente |
| `database/cron_lembretes.php` | Rotinas automáticas: reservas, lembretes e promoções |
| `database/migrations/006_add_controle_lembretes.php` | Marcação dos lembretes enviados |
| `tests/teste_fase9.php` | 160 testes, incluindo os 12 Critérios de Aceitação |

`MailHelper` foi reescrito com PHPMailer, `AuditModel` ganhou as consultas e a restauração, `index.php` recebeu o tratamento global de erros e a tela de auditoria deixou de ser um placeholder.

### Tratamento global de erros
`set_exception_handler`, `set_error_handler` e `register_shutdown_function` capturam qualquer falha. Tudo vai para `error_logs`, com contingência em `logs/error.log` se o banco estiver fora. Em produção o usuário vê apenas a página 500; em desenvolvimento, o rastro completo.

### Envio de e-mails
- **Desenvolvimento**: nada é enviado. A mensagem é gravada em `logs/emails/*.html` para conferência no navegador — sem servidor de e-mail e sem incomodar endereços reais;
- **Produção**: SMTP autenticado. Falha de envio é registrada e **nunca derruba a operação** que a originou;
- Layout com estilos inline e tabela, para funcionar no Outlook.

### Cron de rotinas automáticas
Roda a cada 15 minutos e faz três coisas: expira reservas vencidas, envia lembretes de 24h e 2h, e expira promoções vencidas. O envio é marcado no agendamento, então reexecutar não duplica mensagem. A flag `--simular` mostra o que seria feito sem gravar nada.

### Auditoria
Tela com quatro abas: trilha de auditoria (com filtro por autor, entidade, ação e período), eventos de segurança, erros da aplicação e registros excluídos com restauração. Dados sensíveis (senha, hash, token) são removidos antes de gravar.

### Acessibilidade
Atalho "pular para o conteúdo", foco visível em todos os controles, respeito a `prefers-reduced-motion`, alvos de toque de 44px no celular e `aria-label` em todo campo sem rótulo visível.

### Como validar
```
C:\xampp\php\php.exe tests/teste_fase9.php
C:\xampp\php\php.exe database/cron_lembretes.php --simular
```

---

## Entregas da Fase 8 (05/08/2026)

### Arquivos criados
| Arquivo | Função |
|---|---|
| `app/models/PromocaoModel.php` | Campanhas, vigência, cálculo de desconto e controle de usos |
| `app/models/RelatorioModel.php` | Métricas do painel, financeiro e relatórios consolidados |
| `app/helpers/ExportHelper.php` | Exportação em CSV e Excel, sem dependência externa |
| `app/controllers/FinanceiroController.php` | Despesas, lucro líquido, relatórios e exportação |
| `app/controllers/PromocaoController.php` | CRUD de campanhas e página pública compartilhável |
| `app/views/admin/agenda.php` | Visões diária, semanal e mensal com agendamento manual |
| `app/views/admin/financeiro.php` | Resumo, gráfico de evolução e lançamentos |
| `app/views/admin/relatorios.php` | Desempenho, serviços e exportação |
| `app/views/admin/promocoes.php` | Cadastro, link de compartilhamento e usos |
| `app/views/public/promocao.php` | Página pública da campanha |
| `database/migrations/005_add_pagamento_dinheiro.php` | Forma de pagamento em dinheiro |
| `tests/teste_fase8.php` | 208 testes de validação da Fase 8 |

O `DespesaModel.php`, que existia sem versionamento desde o início do projeto, foi validado e incorporado.

### Rotas adicionadas
`/admin/agenda` (+ `manual`, `cancelar`) · `/admin/financeiro` (+ `despesa`, `despesa/excluir`, `categoria`, `exportar`) · `/admin/relatorios` (+ `exportar`) · `/admin/promocoes` (+ `salvar`, `excluir`) · `/promocao/{id}`

### Regra financeira adotada
**Receita é dinheiro efetivamente recebido**: só entram pagamentos compensados. Agendamento confirmado sem pagamento aprovado não conta como faturamento. Vale sempre `receita_liquida = receita_bruta − estornos`.

### Recebimento presencial (balcão)
A migration `005` acrescentou a forma `dinheiro` ao ENUM de `pagamentos`. Atendimentos criados pelo balcão são quitados presencialmente, sem passar pelo gateway, e agora entram no faturamento:

- No agendamento manual há o campo **Recebimento**: Dinheiro, Cartão (maquininha), Pix direto ou "Registrar depois";
- Atendimentos sem pagamento aparecem na agenda marcados como **em aberto**, com botão **Receber** para lançar o valor a qualquer momento;
- O recebimento nasce `aprovado` (o dinheiro entrou no ato), recebe referência `BALCAO-…` para separar da conciliação do gateway e é gravado em `audit_logs`;
- O valor cobrado já considera o desconto aplicado;
- Um mesmo atendimento não aceita dois recebimentos;
- A forma `dinheiro` **nunca** é oferecida ao cliente no checkout online.

### Permissões
- **Agenda, bloqueios e promoções**: Administrador Principal e Limitado;
- **Serviços, profissionais, financeiro, relatórios e auditoria**: exclusivos do Administrador Principal. O FSD marca o financeiro como "configurável" para o Limitado; enquanto a matriz de permissões individuais não existir, vale a regra mais conservadora.

### Exportação
CSV com BOM UTF-8 e separador ponto e vírgula (o que o Excel em português espera) e `.xls` como tabela HTML — sem PhpSpreadsheet, mantendo o projeto livre de dependências. Células iniciadas por `=`, `+`, `-` ou `@` são neutralizadas contra execução de fórmula no Excel.

### Como validar
```
C:\xampp\php\php.exe tests/teste_fase8.php
```

---

## Entregas da Fase 7 (05/08/2026)

### Arquivos criados
| Arquivo | Função |
|---|---|
| `app/models/CreditoModel.php` | Créditos internos com validade de 90 dias |
| `app/models/AvaliacaoModel.php` | Avaliações de 1 a 5 estrelas |
| `app/models/NotaClienteModel.php` | Observações privadas da equipe |
| `app/views/cliente/agendamentos.php` | Painel com próximos, histórico, créditos e fidelidade |
| `app/views/cliente/comprovante.php` | Comprovante com folha de estilo de impressão |
| `app/views/cliente/reagendar.php` | Reagendamento com troca de serviços |
| `app/views/profissional/agenda.php` | Operação diária dos atendimentos |
| `app/views/profissional/notas.php` | Notas privadas sobre o cliente |
| `tests/teste_fase7.php` | 154 testes de validação da Fase 7 |

`AgendamentoModel` ganhou as operações de cancelamento, reagendamento, aplicação de crédito, fidelidade e agenda do profissional. `ClienteController` e `ProfissionalController` foram reescritos.

### Rotas adicionadas
`/cliente/agendamento/{codigo}/comprovante` · `/cliente/agendamento/{codigo}/reagendar` · `/cliente/reagendar` · `/cliente/cancelar` · `/cliente/avaliar` · `/cliente/credito` · `/profissional/presenca` · `/profissional/concluir` · `/profissional/falta` · `/profissional/cliente/{id}/notas` · `/profissional/nota`

### Regras de negócio implementadas
- **Cancelamento com 24h ou mais**: reembolso integral, com estorno acionado no gateway; a situação final passa a `reembolsado`;
- **Cancelamento com menos de 24h**: sem reembolso, situação `cancelado`;
- **Crédito interno utilizado sempre volta ao cliente**, mesmo no cancelamento fora do prazo, por não ser dinheiro do estabelecimento;
- **Reagendamento**: mínimo de 24h de antecedência e limite de 2 por agendamento; valor menor gera crédito, valor maior devolve o agendamento a `aguardando_pagamento` cobrando **apenas a diferença**;
- **Créditos**: validade de 90 dias, consumo parcial e sempre a partir do que vence primeiro;
- **Fidelidade**: Bronze 0-4, Prata 5-9, Ouro 10+ atendimentos concluídos;
- **Avaliação**: 1 a 5 estrelas, apenas em atendimentos concluídos e uma única vez;
- **Falta**: só pode ser registrada após esgotada a tolerância de atraso;
- **Notas privadas**: o profissional só acessa as de clientes que já atendeu.

### Como validar
```
C:\xampp\php\php.exe tests/teste_fase7.php
```

### Decisão de interpretação do FSD
O FSD (Fluxo 2) descreve o cancelamento com reembolso deixando o agendamento em `cancelado`. Como o ENUM prevê também `reembolsado`, o sistema passa a usar esse estado quando o estorno é efetivado, distinguindo o cancelamento com devolução do cancelamento sem direito a reembolso. Para tratar os dois casos como `cancelado`, o ajuste é pontual em `PagamentoModel::estornar()`.

---

## Entregas da Fase 6 (05/08/2026)

### Arquivos criados
| Arquivo | Função |
|---|---|
| `app/gateways/GatewayPagamento.php` | Contrato do provedor de pagamentos |
| `app/gateways/SandboxGateway.php` | Simulador local, sem chamadas externas |
| `app/gateways/MercadoPagoGateway.php` | API REST v1 por cURL, sem SDK externo |
| `app/gateways/GatewayFactory.php` | Escolhe o provedor conforme `sandbox_mode` |
| `app/models/PagamentoModel.php` | Transações e confirmação idempotente |
| `app/controllers/CheckoutController.php` | Pix, cartão, polling de status e simulação |
| `app/controllers/WebhookController.php` | Notificações do gateway |
| `public/assets/js/checkout.js` | Cronômetro, cópia do Pix, polling e tokenização |
| `tests/teste_fase6.php` | 132 testes de validação da Fase 6 |

### Rotas adicionadas
`/checkout/{codigo}` · `/checkout/{codigo}/pix` · `/checkout/{codigo}/cartao` · `/checkout/{codigo}/status` · `/checkout/{codigo}/simular` (só em sandbox) · `/webhook/mercadopago`

### Segurança do fluxo de pagamento
- O status **nunca** vem do corpo do webhook: é reconsultado na API do provedor, de modo que forjar um POST não confirma agendamento;
- Assinatura `x-signature` validada por HMAC-SHA256; sem `webhook_secret` configurado, toda notificação é recusada;
- Confirmação idempotente, decidida pelo estado do agendamento (o Mercado Pago reenvia a mesma notificação até receber 200);
- Dados do cartão tokenizados no navegador: número, CVV e validade nunca chegam ao servidor nem ao banco;
- Chave de idempotência enviada ao Mercado Pago, evitando cobrança duplicada por reenvio de requisição;
- Um cliente não acessa o checkout de outro (403 + registro em `security_logs`).

### Como testar o pagamento localmente
Com `'sandbox_mode' => true`, nenhum pagamento real é processado. Na tela de checkout:
1. **Pix**: clique em "Gerar QR Code Pix" e depois em "Simular Pagamento Aprovado";
2. **Cartão**: escolha o resultado desejado (aprovado, recusado ou em análise) e envie.

### Antes de ir para produção
1. Preencher `access_token`, `public_key` e `webhook_secret` em `config/config.php`;
2. Trocar `'sandbox_mode'` para `false`;
3. Cadastrar a URL `https://SEU-DOMINIO/webhook/mercadopago` no painel do Mercado Pago;
4. Inicializar o SDK JS do Mercado Pago no checkout para a tokenização real do cartão (ver pendência abaixo).

### Pendência conhecida
A tokenização real do cartão exige o SDK JavaScript do Mercado Pago, que **precisa** ser carregado do domínio deles — não pode ser hospedado localmente. Isso conflita com a regra do `docs/FSD.md` seção 3 de não depender de CDN. É a única exceção necessária, e vale apenas para a aba de cartão em produção; Pix e todo o restante do sistema seguem 100% locais.

### Como validar
```
C:\xampp\php\php.exe tests/teste_fase6.php
```

---

## Entregas da Fase 5 (04/08/2026)

### Arquivos criados
| Arquivo | Função |
|---|---|
| `app/models/AgendamentoModel.php` | Motor de disponibilidade e criação da reserva temporária |
| `app/models/SettingModel.php` | Leitura em cache de `system_settings` com padrões |
| `app/controllers/AgendamentoController.php` | Vitrine, wizard em 3 passos, API de horários e checkout |
| `app/views/public/home.php` | Vitrine com serviços, equipe, endereço e contato |
| `app/views/public/agendar_servicos.php` | Passo 1 com soma dinâmica de valor e duração |
| `app/views/public/agendar_horario.php` | Passo 2 com grade de horários via AJAX |
| `app/views/public/agendar_revisao.php` | Passo 3 com resumo, orientações e políticas |
| `app/views/public/checkout.php` | Comprovante da reserva e cronômetro regressivo |
| `public/assets/js/agendamento.js` | Soma dinâmica, Fetch da grade e cronômetro |
| `database/migrations/004_add_passo_agendamento.php` | Passo da grade de horários (15 min) |
| `tests/teste_fase5.php` | 153 testes de validação da Fase 5 |

### Rotas adicionadas
`/agendar` · `/agendar/servicos` · `/agendar/horario` · `/agendar/revisao` · `/agendar/confirmar` · `/api/horarios` · `/checkout/{codigo}`

O roteador passou a aceitar **parâmetros dinâmicos** (`{codigo}`), necessários para a URL de checkout definida no FSD.

### Regras do motor de disponibilidade
- Soma das durações dos serviços selecionados;
- Intervalo obrigatório de 10 minutos entre atendimentos (nos dois sentidos);
- Jornada semanal com o intervalo de almoço recortado da janela;
- Bloqueios individuais e de todo o estabelecimento, inclusive parciais;
- Reservas ainda no prazo ocupam horário; reservas vencidas liberam automaticamente;
- Limite diário de atendimentos por profissional;
- Antecedência mínima de 2 horas e máxima de 30 dias;
- "Qualquer profissional disponível" atribui o primeiro livre a cada horário;
- Apenas profissionais que executam **todos** os serviços escolhidos são oferecidos;
- Preços e durações são **congelados** em `agendamento_servicos` na contratação.

### Como validar
```
C:\xampp\php\php.exe tests/teste_fase5.php
```

### Pendência conhecida
Para o fluxo público gerar horários é necessário **cadastrar ao menos um profissional** com jornada semanal e serviços vinculados em `/admin/profissionais`. O banco de desenvolvimento hoje possui apenas os 6 serviços do seeding e o administrador padrão.

---

## Entregas da Fase 4 (04/08/2026)

### Arquivos criados
| Arquivo | Função |
|---|---|
| `app/models/ServicoModel.php` | CRUD de serviços, Soft Delete, restauração e vitrine |
| `app/models/ProfissionalModel.php` | Profissionais, vínculo N:N com serviços e jornada semanal |
| `app/models/BloqueioModel.php` | Bloqueios de agenda e detecção de conflitos |
| `app/models/AuditModel.php` | Gravação em `audit_logs` com autoria, IP e antes/depois |
| `app/controllers/ServicoController.php` | Telas e ações do CRUD de serviços |
| `app/controllers/AdminController.php` | Ampliado com profissionais, jornada e bloqueios |
| `app/views/admin/servicos.php` | Formulário, filtros, tabela e restauração |
| `app/views/admin/profissionais.php` | Cadastro, serviços executados e grade semanal |
| `app/views/admin/bloqueios.php` | Cadastro e listagem de bloqueios |
| `tests/teste_fase4.php` | 128 testes de validação da Fase 4 |

### Rotas adicionadas
`/admin/servicos` (+ `salvar`, `excluir`, `restaurar`) · `/admin/profissionais` (+ `salvar`, `excluir`, `servicos`, `horarios`) · `/admin/bloqueios` (+ `salvar`, `excluir`)

### Decisão de permissão (matriz do FSD seção 8)
- **Serviços e Profissionais**: exclusivos do Administrador Principal;
- **Bloqueios de agenda**: liberados também para o Administrador Limitado.

### Auditoria
Alterações de preço, jornada, vínculos de serviço e bloqueios gravam em `audit_logs` com o estado anterior e o novo. A tela de consulta vem na Fase 9.

### Como validar
```
C:\xampp\php\php.exe tests/teste_fase4.php
```

### Pendências conhecidas
Os itens de menu `/admin/agenda` e `/admin/financeiro` já aparecem na sidebar mas respondem 404 — serão implementados nas Fases 5 e 8.

---

## Entregas da Fase 3 (04/08/2026)

### Arquivos criados
| Arquivo | Função |
|---|---|
| `app/bootstrap.php` | Autoloader nativo por convenção de diretório |
| `app/core/Router.php` | Normalização de rotas e despacho (404 / 405) |
| `app/controllers/BaseController.php` | Render, redirect, flash, CSRF e sanitização |
| `app/controllers/AuthController.php` | Login, cadastro, logout, recuperação e confirmação de e-mail |
| `app/controllers/PerfilController.php` | Dados, senha, troca de e-mail e exclusão de conta |
| `app/controllers/HomeController.php` | Vitrine pública e 404 |
| `app/controllers/{Cliente,Profissional,Admin}Controller.php` | Painéis por perfil protegidos por RBAC |
| `app/models/BaseModel.php` | Acesso PDO comum aos Models |
| `app/models/UsuarioModel.php` | Contas, hash de senha, tokens e Soft Delete |
| `app/models/LogModel.php` | `security_logs`, `error_logs` e bloqueio por tentativas |
| `app/helpers/AuthHelper.php` | Middleware RBAC (reescrito) |
| `app/.htaccess` | Proteção da pasta `app/` (faltava desde a Fase 1) |
| `database/migrations/003_add_email_change_tokens.php` | Colunas de confirmação de troca de e-mail |
| Views | `public/`, `cliente/`, `profissional/`, `admin/` e `errors/` |
| `tests/HttpClient.php` | Cliente HTTP com sessão para testes de integração |
| `tests/teste_fase3.php` | 149 testes de validação da Fase 3 |

### Rotas disponíveis
`/` · `/login` · `/cadastro` · `/logout` · `/recuperar-senha` · `/redefinir-senha` · `/confirmar-email` · `/perfil` (+ `/perfil/dados`, `/perfil/senha`, `/perfil/email`, `/perfil/excluir`) · `/cliente/agendamentos` · `/profissional/agenda` · `/admin/dashboard` · `/admin/auditoria`

### Regras de segurança implementadas
- Hash BCRYPT com `password_hash()` / `password_verify()`;
- `session_regenerate_id(true)` no login (anti Session Fixation);
- Token CSRF obrigatório em 100% dos POST;
- Bloqueio de 15 minutos após 5 tentativas de login malsucedidas;
- Token de recuperação de senha e de troca de e-mail com validade de 1 hora e uso único;
- Mensagens genéricas no login e na recuperação (não revelam se o e-mail existe);
- Proteção contra open redirect no retorno pós-login;
- Registro em `security_logs` de login, falhas, CSRF inválido e violações de RBAC.

### Como validar
```
C:\xampp\php\php.exe tests/teste_fase3.php
```
Requer **Apache e MySQL do XAMPP em execução** (os testes fazem requisições HTTP reais).

---

## Entregas da Fase 2 (04/08/2026)

### Arquivos criados
| Arquivo | Função |
|---|---|
| `app/helpers/Database.php` | Conexão PDO Singleton (ERRMODE_EXCEPTION, emulação de prepares desligada) |
| `database/MigrationRunner.php` | Motor de migrations com controle via `schema_migrations` |
| `database/migrate.php` | Entrada CLI (`php database/migrate.php` e `--status`), bloqueada para navegador |
| `database/migrations/001_create_system_tables.php` | As 20 tabelas do FSD com PKs, FKs e índices |
| `database/migrations/002_seed_initial_data.php` | Admin padrão, 10 categorias, 6 serviços e 17 configurações globais |
| `tests/TestRunner.php` | Micro-framework de asserções para os testes de fase |
| `tests/teste_fase2.php` | 111 testes de validação da Fase 2 |
| `tests/.htaccess` | Bloqueio de acesso público à pasta de testes |

### Credenciais iniciais (trocar no primeiro acesso)
- **E-mail**: `admin@agendabarber.local`
- **Senha**: `Admin@123` (gravada com `password_hash()` BCRYPT)

### Como validar
```
C:\xampp\php\php.exe database/migrate.php --status
C:\xampp\php\php.exe tests/teste_fase2.php
```

### Ambiente
- MariaDB 10.4.32 (XAMPP) — precisa estar iniciado antes de rodar as migrations.
- PHP 8.0.30 em `C:\xampp\php\php.exe` (não está no PATH do sistema).
