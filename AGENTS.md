# AGENTS.md — Praxis Hero HQ UI

## Escopo e Herança
- **Escopo:** aplica-se a `praxis-hero-hq-ui` e subpastas.
- **Herança:** segue o `AGENTS.md` da raiz do monorepo e o guia visual local [DESIGN.md](DESIGN.md).
- **Não editar por padrão:** `node_modules/`, `dist/`, `.angular/` e relatórios temporários.

## Papel e Fronteiras Canônicas
- Aplicação showcase Angular 21 (**Praxis Hero HQ**) que consome os 22 pacotes publicados `@praxisui/*` (`package.json`) e o backend `praxis-api-quickstart`:
  - Formulários de negócio usam `<praxis-dynamic-form>` + `/schemas/filtered`.
  - Listagens e visões 360° usam `PraxisResourcePage` e contratos `@UiSurface` / `@WorkflowAction` (`If-Match`).
  - Identidade visual (tokens OKLCH, HUD tático), navegação, personas simuladas, laboratório (`/laboratorio`) e padrões transversais em `GLOBAL_CONFIG_SEED` (`src/app/core/platform.config.ts`) pertencem ao host.
- **Onde corrigir:** defeitos de componentes compartilhados ou adapters pertencem a `praxis-ui-angular` (`@praxisui/*`), e defeitos de schema/metadata pertencem ao backend (`praxis-api-quickstart`/`praxis-metadata-starter`). Não criar workarounds no host para esconder bugs da plataforma.
- Repositório público: manter pureza estrita (zero referências a legado de cliente, feeds privados ou caminhos locais de máquina).

## Execução e Validação Mínima
- Servidor local oficial: `npm start` (`http://127.0.0.1:4302`). Atenção: compartilha a porta padrão `4302` com `praxis-policy-studio`; não subir ambos simultaneamente na mesma porta.
- Suíte de tipo e contratos:
  - `npm test` (`tsc -p tsconfig.spec.json --noEmit` + `verify-dashboard-contracts.cjs` + `test-dashboard-navigation.cjs`)
  - `npm run build`
- E2E Playwright (com `npm start` ativo em `4302`):
  - `node test-e2e/test-multiuser-persistence.cjs` (calls `/api/**` são interceptadas; não substitui prova real de banco/Neon).
- **Gate Visual:** qualquer mudança visual ou de UX exige inspeção real no browser (desktop + narrow, dark/light, zero erros de console).

## Economia de GitHub Actions e Deploy
- **Atenção:** `.github/workflows/firebase-deploy.yml` dispara build e **deploy para o Firebase Hosting** em todo `push` para `main`.
- Validar tudo localmente antes de integrar em `main`; nunca usar commits em `main` apenas para testar CI.
