# Sync NEXORA ↔ DeskcommCRM — 05/12/2026

Branch: `chore/sync-deskcomm-upstream-2026-12-05` · PR a abrir (base `feat/athena-contract-v2`)
Upstream: `melgarafael/DeskcommCRM`, `main` @ `c618581386` (PR #5700, 05/12/2026).
Base do merge NEXORA: `chore/sync-deskcomm-upstream-2026-11-25` @ `9481a0616`
(heap fix incluído — ver abaixo). Sync anterior: upstream @ `c71aaab35` (25/11).

## O que foi integrado

- **1.473 commits** do upstream desde 25/11 (277 first-parent; releases 1.129.0 → 1.136.0, tag atual `v1.136.0`).
- **1.486 ficheiros alterados** (+126.418/−12.801 linhas).
- **56 migrations novas** (9477 → 9654, com saltos). Total: **834 ficheiros** em `supabase/migrations/` (eram 778). **NENHUMA migration foi aplicada** — só ficheiros. O `baseline.sql` mudou +10.196/−4.509 linhas (o schema do sync está nele; numa instalação nova o kit aplica só o baseline).
- **12 fragmentos `.changes/` novos** (5476, 5545, 5561, 5637, 5661, 5667 e 6 sem número).
- Destaques do upstream no período: canal **TikTok** (atende + corrida e régua), **Agenda Outlook/Teams** (escrita e cartão), setor de entrada do canal, cor por número no rótulo do canal.

## Conflitos resolvidos (6)

Sempre a preservar o lado NEXORA:

1. **`.github/workflows/ci.yml`** — lado NEXORA (CI mínimo de 91 linhas, com o heap fix 6144). O upstream evoluiu para 10 partes paralelas; a estrutura mínima do NEXORA é decisão deliberada do fork (commit `0d25293ff`) e foi mantida.
2. **`.github/workflows/e2e.yml`** — lado NEXORA (versão reduzida, 3 partes). Mesmo motivo.
3. **`app/(public)/login/page.tsx`** — UNIÃO: ficou o import NEXORA (`APP_DESCRIPTION`, usado na página) e os imports novos do upstream (`SeOGoogleNaoEstiverDesligado`, `verifyInviteToken`); removido o import duplicado de `verifyInviteToken` que o merge deixou.
4. **`docs/testing/user-journey-map.md`** — UNIÃO: ficou a secção nova do upstream ("Configuração simples do agente") com a marca trocada para NEXORA.
5. **`docs/white-label.en.md` / `docs/white-label.es.md`** — selo antigo; re-selado depois do merge com `pnpm exec tsx scripts/selar-traducao.ts --todas` (o original pt ganhou 1 bullet e as traduções acompanham-no, linha 141 nas duas).

**Contrato Athena v2 intacto** — zero alterações em `app/api/v1/integrations/athena`, `lib/integrations/athena` e `docs/integracao/athena.md` (confirmado por `git diff`). ADRs: só adição do upstream (`docs/adr/0008-fila-como-dono-e-destino.md`); nenhum ADR NEXORA tocado. `publish-image.yml` manteve `NODE_HEAP_MB=6144` (2 ocorrências).

## Correções durante a validação (2)

1. **Re-selo das traduções** (acima).
2. **Teste do manifest reposto**: `tests/unit/branding-app-manifest.test.ts` falhava porque espera a descrição traduzida do upstream, mas o `app/manifest.ts` do NEXORA usa `APP_DESCRIPTION` ("AI-Powered CRM") desde o sync de 04/11. A adaptação que corrige o teste existia na branch `chore/sync-deskcomm-upstream` (worktree de 04/11) e perdeu-se no sync de 25/11. Reposta aqui, com nota no comentário. É adaptação de teste, não mudança de produto — e a falha era **pré-existente** neste sync (o ficheiro e o código sob teste são idênticos aos de `9481a0616`).

## Validação

- `pnpm install --frozen-lockfile` (pnpm 9.15.9, Node 22): PASS (nota: imprimiu um `EPERM` de `chown` num ficheiro temporário do `node_modules`, mas saiu 0 e `vitest`/`tsc`/`eslint` correram depois sem problema).
- Testes dirigidos (Athena, branding, login, traduções, marcadores SQL, i18n): **59/59 PASS** — inclui `lib/integrations/athena` (athena + auth), rotas Athena health/stats, `branding-app-manifest`, `branding-barra-do-navegador`, `login-usa-marca-da-instalacao`, `traducao-nao-defasa`, `i18n-lotes-de-traducao`.
- `tests/unit/branding.test.ts` (varredura de menções a Deskcomm): **39/39 PASS**.
- `pnpm lint`: **0 erros, 895 warnings** (estilo, pré-existentes; em 04/11 eram 655 com menos ficheiros).
- `pnpm lint:channels`: OK (60 ficheiros de dívida conhecida, nenhum novo). `pnpm lint:role-rank`: OK.
- `tests/unit/sem-marcador-de-conflito.test.ts`: **timeout de 15 s na VM** (falha ambiental, não de conteúdo — a varredura manual com a regex exata do teste dá **zero marcadores** em ficheiros versionados; os únicos `<<<<<<<` no `git grep` são prosa citada e o próprio teste).
- **NÃO VERIFICADOS**: typecheck completo, build e `test:unit` completo nesta VM (falta de memória/lentidão); `test:db`/`test:e2e` (precisam de Docker); fluxos autenticados ao vivo.

## Correção do heap — estado

O heap fix (`NODE_OPTIONS --max-old-space-size=6144` no typecheck do `ci.yml`, `NODE_HEAP_MB=6144` no build da imagem) **já está na base desta branch** (`9481a0616`) e foi preservado no merge. Mas continua **só local**: o push da branch de 25/11 nunca foi feito, e esta branch nova vai bater no mesmo bloqueio — o token `gh` desta máquina não tem o scope `workflow` e o GitHub recusa criar/atualizar branch com ficheiros de workflow. Desbloqueio: `gh auth refresh -s workflow` com a Cristiane a introduzir o código de dispositivo em github.com/login/device.

## Instalação na VPS

Vale o mesmo aviso do sync de 25/11: a instalação usa imagens **publicadas pelo CI** (`docker compose pull` + `up -d`); nenhum serviço constrói na máquina do cliente. **Ainda não existe imagem publicada com o código deste sync** (o CI do PR #9 continua vermelho e esta branch ainda nem foi enviada). Quem instalar agora fica com a última imagem publicada (código anterior ao sync). Instalar a partir desta branch (`chore/sync-deskcomm-upstream-2026-12-05`), não da linha de staging (`feat/athena-contract-v2` @ `c6ed50243`, código anterior aos dois syncs).

## Dívida pré-existente registada (não é deste sync, não foi mexida)

- `lib/ai/pontos/pkce-da-assinatura.ts`: `NOME_DO_CLIENTE_SIWC = "DeskcommCRM"` — o nome que a tela de consentimento da OpenAI sugere ao ligar a assinatura do ChatGPT. Já estava na base de staging e no `9481a0616`. O bullet novo do `docs/white-label.md` (que veio no sync) documenta-o como comportamento do upstream. Mudar o nome é decisão de produto (afeta o registo OAuth) — fica para ela decidir.

## O que falta

1. Enviar esta branch (precisa do desbloqueio do push, ver acima) → abrir PR (base `feat/athena-contract-v2`) → CI corre.
2. CI verde (ou decisão dela se só falharem os testes conhecidos) → merge do PR.
3. Deploy do staging + verificação ao vivo (site abre, `/health` 200).
4. Aplicar as 56 migrations novas num banco já existente — etapa separada, com go dela (numa instalação nova não se aplicam: vale o baseline).
5. Testar os fluxos autenticados ao vivo (nunca verificados).
