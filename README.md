# Throneward — Realms of Crown & Hearth

RTS 3D de navegador em TypeScript + Vite + Three.js com arte, áudio e nomes 100% originais, simulação determinística separada da camada de renderização e mecânicas inspiradas no gênero.

Produção: <https://throneward.pages.dev>

![HUD em produção](docs/screenshots/hud-prod-ci.png)

## Funcionalidades e mecânicas

- **Simulação determinística (`src/sim/sim.ts`, `src/sim/game.ts`)**: loop em tick fixo desacoplado do render e executável em Node headless (`tests/headless-sim.ts`), com hash de estado verificável.
- **Civilizações assimétricas (`src/sim/civs/`)**:
  - **Albion** (`albion.ts`): fazendas mais baratas, foco em arco longo e fortalezas.
  - **Gallia** (`gallia.ts`): estábulos mais rápidos, cavalaria real com carga e foco comercial.
  - Modo **Genérica** também selecionável no menu de skirmish.
- **4 idades via Landmarks (`src/sim/ages.ts`)**: avanço por escolha 1-de-2 em cada era e tecnologias militares/econômicas (`src/sim/techs.ts`).
- **Economia e comércio (`src/sim/resources.ts`, `src/sim/construction.ts`, `src/sim/trade.ts`)**: 4 recursos (Food, Wood, Gold, Stone), esgotamento de fontes com migração de aldeões, fazendas infinitas, limite de população (até 200) e rotas comerciais entre mercados.
- **Combate, defesas e furtividade (`src/sim/combat.ts`, `src/sim/defenses.ts`, `src/sim/fog.ts`)**: counters por classe, escala por idade, armas de cerco (aríete, mangonel, trabuco, bombarda), paliçadas, muralhas de pedra, portões controláveis, guarnição elevada em muralha, névoa de guerra e florestas furtivas.
- **Relíquias, monges e condições de vitória (`src/sim/relics.ts`, `src/sim/sacred.ts`)**: cura e captura de relíquias/locais sagrados por monges; vitória por Aniquilação, Landmarks, Locais Sagrados ou Maravilha.
- **IA Skirmish (`src/sim/bot.ts`)**: 0 a 3 bots em dificuldades Fácil, Médio e Difícil (build order, economia, comércio, monges e cerco).
- **Render 3D e áudio procedural (`src/render/`, `src/ui/audio.ts`)**: terreno por seed, instancing de florestas, prédios/guerreiros procedurais em Three.js, minimapa 2D, SFX via WebAudio (sem assets externos, com botão de mute).

## Arquitetura

```text
src/
├── main.ts               # Integração Three.js, HUD, input, menu skirmish e hook window.__game
├── sim/
│   ├── sim.ts            # Núcleo determinístico de unidades, movimento e hash
│   ├── game.ts           # Estado completo da partida, ordens, eras, combate e vitórias
│   ├── terrain.ts        # Geração de mapa por seed e grade de bloqueio
│   ├── pathfind.ts       # Pathfinding A*
│   ├── selection.ts      # Clique, caixa, duplo clique e grupos de controle
│   ├── resources.ts      # Coleta, capacidade de carga e entrega
│   ├── construction.ts   # Definições de prédios, custos, fila e popCap
│   ├── combat.ts         # Combate, counters, escala por idade e cerco
│   ├── defenses.ts       # Muralhas, portões, torres e keep
│   ├── ages.ts           # Landmarks e progressão de eras
│   ├── techs.ts          # Pesquisas econômicas e militares
│   ├── relics.ts         # Relíquias e geração passiva de ouro
│   ├── sacred.ts         # Captura e controle de locais sagrados
│   ├── trade.ts          # Mercadores e rotas comerciais
│   ├── fog.ts            # Névoa de guerra e furtividade
│   ├── bot.ts            # IA skirmish (3 dificuldades)
│   └── civs/             # Dados das civilizações Albion e Gallia
├── render/               # Terreno, câmera RTS, assentamentos, prédios e guerreiros 3D
└── ui/
    └── audio.ts          # Áudio procedural via WebAudio (seguro em headless/Node)
tests/                    # 24 suítes Vitest + tests/headless-sim.ts
e2e/                      # 21 specs Playwright (local e contra produção no CI)
docs/                     # Especificações, balanceamento, auditoria e screenshots
```

## Pré-requisitos

- **Node.js 22+**
- **pnpm** (CI configurado com `pnpm` 9 via `pnpm/action-setup`)
- Browsers do Playwright para rodar os testes E2E (`npx playwright install chromium`)

## Comandos

```bash
pnpm install
pnpm dev              # Servidor Vite local
pnpm typecheck        # Verificação TypeScript (tsc --noEmit)
pnpm test             # Testes unitários/simulação (Vitest — 24 arquivos)
pnpm test:headless    # Verificação de determinismo headless via tsx
pnpm build            # tsc --noEmit && vite build (gera dist/)
pnpm preview          # Pré-visualização do build de produção
pnpm e2e              # Testes E2E com Playwright (sobe Vite na porta 5216 por padrão)
```

> **Variáveis opcionais de E2E (`playwright.config.ts`):** `E2E_PORT` (padrão `5216`), `E2E_BASE_URL` e `E2E_NO_SERVER=1` (usadas pelo CI no job `e2e-prod` contra `https://throneward.pages.dev`).

## Controles no jogo

- **Botão esquerdo**: selecionar (clique, arrastar caixa, duplo clique no mesmo tipo, `Ctrl+1..9` para grupos).
- **Botão direito**: mover, atacar, coletar recursos, reparar ou montar em muralha (`Shift` enfileira ordens).
- **Câmera**: `WASD` / setas para mover, roda do mouse para zoom, `Q`/`E` para girar 90°, botão do meio para pan e `Espaço` para centralizar no Town Center.
- **`Esc`**: cancelar modo/seleção atual.

## Documentação

- [`docs/SPEC.md`](docs/SPEC.md) — visão geral e decisões do projeto
- [`docs/spec-units.md`](docs/spec-units.md), [`docs/spec-buildings.md`](docs/spec-buildings.md), [`docs/spec-economy.md`](docs/spec-economy.md), [`docs/spec-hud.md`](docs/spec-hud.md) — especificações de unidades, construções, economia e HUD
- [`docs/BALANCE.md`](docs/BALANCE.md) — auditoria de números e regras
- [`docs/PROGRESS.md`](docs/PROGRESS.md) — histórico de rodadas e entregas
- [`docs/PRONTO.md`](docs/PRONTO.md) — auditoria de aceite e cobertura
