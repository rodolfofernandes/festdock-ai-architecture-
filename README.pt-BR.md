*[Read in English](README.md)*

# FestDock — Arquitetura de Engenharia AI-Native em Produção

**Contratos Co-localizados, Pipelines Multi-Agentes e Guardrails Determinísticos em um SaaS Real de Eventos e Pagamentos via Pix**

O **FestDock** ([https://festdock.com](https://festdock.com)) é um SaaS B2B2C em produção para gestão inteligente de celebrações, confirmação de presença (RSVP via WhatsApp) e listas de presentes virtuais com liquidação financeira via Pix e cartão. Em vez de usar IA apenas como *autocomplete* de código, arquitetei o ecossistema inteiro do produto sob o modelo **AI-Native Engineering**: cada regra de negócio é formalizada como contrato co-localizado antes da implementação, desenvolvida e auditada por pipelines multi-agentes especializados no Backend e no Frontend, e protegida por scripts determinísticos no `pre-commit` e no CI/CD.

| Métrica Real do Ecossistema | Quantidade Verificada |
| :--- | :---: |
| Casos de Uso no Backend (`.use-case.ts`) | **102** |
| Contratos de Negócio Co-localizados (`.use-case.md`) | **102** (paridade 100% 1:1) |
| Contratos de Frontend (`.screen.md` + `.component.md`) | **73** (`16` telas + `57` componentes) |
| Total de Contratos Vivos Markdown no Código | **175** |
| Agentes Especializados (`.agents/*.md`) | **29** (`7` Backend + `7` Frontend + `15` Ecossistema) |
| Skills & Auditores Determinísticos (`SKILL.md` + Scripts) | **18** (`3` Backend + `5` Frontend + `10` Ecossistema) |
| Suítes Automatizadas de Testes | **155** (`144` Jest API + `11` Playwright E2E) |
| Decisões Arquiteturais Registradas (ADRs) | **26** |
| Módulos de Domínio na API (`Modular Monolith`) | **10** |

---

## 1. A Decisão Arquitetural: Um `.md` por Caso de Uso (ADR-018 & ADR-019)

### O Problema Real (*Documentation Drift* e Alucinação de IA)
Quando agentes de IA escrevem código diretamente em sistemas que lidam com dinheiro, permissões e regras regulatórias, dois problemas aparecem rapidamente:
1. **Alucinação silenciosa de regras:** a IA inventa atalhos técnicos, pula validações de titularidade ou suaviza fluxos de exceção para fazer o código compilar mais rápido.
2. **Descolamento entre negócio e código (*documentation drift*):** decisões de produto ficam enterradas dentro de serviços ou perdidas em históricos de chat, tornando auditoria e manutenção lentas e arriscadas.

### A Decisão: A Tríade Co-localizada no Mesmo Diretório
Formalizada na **ADR-018** e blindada pela **ADR-019**, a regra central do backend (`API-FESTDOCK`) determina que **nenhum caso de uso existe apenas como código**. Toda nova funcionalidade nasce via skill `use-case-scaffolder` como uma tríade inseparável dentro de `src/modules/<modulo>/application/use-cases/<nome>/`:

```text
src/modules/events/application/use-cases/request-event-payout/
├── request-event-payout.use-case.md       # Contrato Humano-IA (regras, invariantes, exceções, KPIs)
├── request-event-payout.use-case.ts       # Implementação NestJS / Clean Architecture (TS strict)
└── request-event-payout.use-case.spec.ts  # Testes unitários + testes automatizados contra IDOR
```

**Por que co-localizar um `.md` dentro de cada pasta de use case em vez de manter uma pasta `docs/` separada?**
- **Contexto atômico para humanos e LLMs:** ao abrir ou editar um caso de uso, o agente lê a especificação exata de negócio no mesmo diretório do código — sem carregar megabytes de documentação irrelevante e sem risco de ler um documento obsoleto em outro lugar.
- **Critério objetivo para auditoria automatizada:** um agente auditor dedicado (`business-auditor.md`) compara o `.use-case.ts` linha a linha contra o `.use-case.md` e possui **poder de veto** caso encontre qualquer regra inventada ou omitida.
- **Fonte única para QA e segurança:** os fluxos de exceção do `.use-case.md` alimentam diretamente os cenários do `.use-case.spec.ts` (incluindo checagens explícitas de `403 Forbidden` contra IDOR).

### Exemplo Real do Repositório: `request-event-payout.use-case.md` (Saques Pix)
Trecho real (sanitizado) do contrato que governa a solicitação de repasse financeiro no FestDock:

```markdown
# Caso de Uso: Solicitar Saque e Repasse Pix dos Presentes (RequestEventPayoutUseCase)

## 🎯 Objetivo de Negócio
Permitir que o titular e responsável financeiro da celebração (`financialOwnerId`) resgate o saldo
acumulado de presentes virtuais com crédito liberado através de uma transferência Pix imediata
para sua conta bancária de mesma titularidade, com isenção total de taxa de saque (R$ 0,00)
e cumprimento estrito dos controles de risco e compliance.

## 🔒 Pré-condições & Invariantes
1. Titularidade Exclusiva: Apenas o `financialOwnerId` pode solicitar transferências (`403 Forbidden`).
2. Conta Pix Pré-Configurada: O evento deve possuir chave Pix válida configurada (`payout_account_configured_at`).
3. Isenção Total de Taxa de Saque: `feeAmount = 0` e `netTransferredAmount = amount`.
4. Saldo Disponível Suficiente: considera presentes liberados (D+2 úteis para Pix) menos saques em curso.
5. Valor Mínimo Operacional: maior ou igual a `minPayoutAmountCents` (padrão R$ 5,00).
6. Elegibilidade de Compliance e Antifraude: carência de segurança ou desbloqueio explícito no Backoffice.
7. Disponibilidade Global (Kill Switch): `isPayoutEnabled` em `platform_settings` deve estar ativo.

## ⚠️ Fluxos de Exceção
- Acesso Negado (`403`), Conta Pix Não Configurada (`400`), Saldo Insuficiente (`400`),
  Saques Bloqueados por Compliance (`422`), Kill Switch Ativado (`422`),
  Falha no Gateway Asaas (payout marcado como `FAILED` preservando o saldo integral).
```

### A Mesma Disciplina no Frontend (`.screen.md` e `.component.md`)
No frontend (`FRONTEND-FESTDOCK`), o mesmo princípio garante consistência visual e de contrato com a API:
- **16 contratos `.screen.md`:** toda página define rota, SSR vs. CSR, DTOs esperados do Swagger e os **4 estados visuais obrigatórios** (*loading*, vazio, erro e sucesso).
- **57 contratos `.component.md`:** todo componente com regra de negócio (`*.component.tsx`, `src/modules/**/components/` e `middleware.ts`) carrega seu contrato irmão na mesma pasta.

### De "Documentação" para Guardrail Determinístico (Git Hooks & CI/CD)
Contratos em Markdown só funcionam em produção quando são **executáveis e bloqueantes**. No FestDock, tanto o `pre-commit` local quanto o **GitHub Actions** bloqueiam código sem contrato íntegro ou com violações de segurança:

```yaml
# Trecho real de API-FESTDOCK/.github/workflows/ci.yml
- name: TypeScript typecheck
  run: npx tsc -p tsconfig.build.json --noEmit
- name: Unit tests (Jest)
  run: npm test
- name: Business contracts audit (.use-case.md)
  run: node .agents/skills/business-contract-auditor/scripts/audit.js
```

```yaml
# Trecho real de FRONTEND-FESTDOCK/.github/workflows/ci.yml
- name: ClientSec compliance audit
  run: npm run audit:clientsec
- name: Screen contracts audit (.screen.md)
  run: npm run audit:screens
- name: Component contracts audit (.component.md)
  run: npm run audit:components
- name: Design system audit
  run: npm run audit:design
```

Além disso, os hooks `.githooks/pre-commit` de ambos os repositórios executam antes de cada commit a varredura de segredos (`scripts/pre-commit-guard.js`) e os checkers determinísticos de AppSec (`appsec-compliance-checker` — bloqueando PCI-DSS raw card data, SQLi e `console.log`) e ClientSec (`clientsec-compliance-checker` — bloqueando `dangerouslySetInnerHTML` e vazamento de segredos em `NEXT_PUBLIC_*`).

---

## 2. Os Pipelines Multi-Agentes: Backend & Frontend

Em vez de um único prompt genérico fazendo tudo ao mesmo tempo, a engenharia foi dividida em **papéis explícitos com separação de poderes**, guiados por arquivos em `.agents/` e executados em sequência estrita.

### Pipeline de Backend (`API-FESTDOCK/.agents/` — 7 Agentes + 3 Skills)

| Agente | Arquivo | Responsabilidade e Regra de Ouro |
| :--- | :--- | :--- |
| **Orquestrador** | `orchestrator.md` | Decompõe a demanda, coordena as 6 fases e só libera a entrega após todos os gates passarem. |
| **Arquiteto** | `arquiteto.md` | Define Clean Architecture, SOLID, Bounded Contexts, UUID PKs, DTOs e escreve o `.use-case.md`. Nunca implementa código de produção direto. |
| **Desenvolvedor** | `developer.md` | Implementa NestJS 12, TypeScript estrito (zero `any`), TypeORM, `class-validator` (`whitelist: true`) e Swagger. |
| **Auditor de Negócios** | `business-auditor.md` | **Poder de veto imediato.** Audita `.use-case.ts` vs `.use-case.md` e bloqueia alucinações ou desvios de regra comercial. |
| **Segurança (AppSec)** | `security.md` | Audita OWASP Top 10, prevenção de IDOR (validação explícita de *ownership*), SQLi, Mass Assignment, AES-256-GCM e PCI-DSS. |
| **Tester (QA)** | `tester.md` | Escreve e roda suítes Jest (unitários, integração e testes negativos de IDOR/401/403). |
| **Guardião de Features** | `features-curator.md` | Mantém `FEATURES.md` atualizado em linguagem humana de produto a cada entrega. |

**Skills determinísticas de Backend:** `use-case-scaffolder` (gera a tríade `.use-case.md/.ts/.spec.ts`), `business-contract-auditor` (valida 100% de paridade e completude dos 102 contratos) e `appsec-compliance-checker` (varredura estática AppSec/PCI-DSS).

```text
[Demanda] -> [1. Arquiteto: Contrato & .use-case.md]
          -> [2. Desenvolvedor: NestJS / TypeORM / Swagger]
          -> [3. Auditor de Negócios: Veto se código != .use-case.md]
          -> [4. Segurança AppSec: IDOR, SQLi, PCI-DSS, AES-256-GCM]
          -> [5. Tester: Jest 100% + Guardião FEATURES.md]
          -> [6. Orquestrador: DoD & Entrega]
```

### Pipeline de Frontend (`FRONTEND-FESTDOCK/.agents/` — 7 Agentes + 5 Skills)

| Agente | Arquivo | Responsabilidade e Regra de Ouro |
| :--- | :--- | :--- |
| **Orquestrador Frontend** | `orchestrator.md` | Quebra telas/fluxos e garante execução sequencial das 6 fases sem pular auditorias. |
| **Arquiteto Frontend** | `arquiteto.md` | Define SSR vs. CSR (SEO/OpenGraph para WhatsApp), estado, DTOs e escreve `.screen.md` / `.component.md`. |
| **Engenheiro Frontend** | `developer.md` | Implementa Next.js (App Router), React 19, TypeScript estrito, Zod, Tailwind CSS e TanStack Query. |
| **Auditor de UX & Contratos** | `ux-auditor.md` | Valida código contra `.screen.md`/`.component.md`, checa os 4 estados visuais e sincronismo com Swagger da API. |
| **ClientSec** | `client-security.md` | Bloqueia XSS (`dangerouslySetInnerHTML`), exposição de tokens e segredos em `NEXT_PUBLIC_*`. |
| **Brand Designer** | `brand-designer.md` | Audita aderência ao Design System e proíbe `#hex` arbitrários fora dos tokens semânticos. |
| **Tester & QA** | `tester.md` | Valida typecheck, build, responsividade mobile e suítes E2E Playwright (`11` specs). |

**Skills determinísticas de Frontend:** `component-scaffolder`, `screen-contract-auditor`, `component-contract-auditor`, `clientsec-compliance-checker` e `festdock-design-system`.

---

## 3. Estrutura do Ecossistema `FESTDOCK/` (Company-in-a-Repo AI-Native)

A mesma engenharia orientada a contratos e guardrails foi expandida da camada de código para toda a operação do negócio (jurídico, design, social media, devops local e SRE de produção):

```text
FESTDOCK/
├── GEMINI.md                        # Orquestração central fullstack & fonte única da verdade
├── PRODUCT.md / DESIGN.md           # Especificação viva de produto e identidade visual
├── SYSTEM-MANUAL-QA.md              # Manual completo de validação ponta a ponta
├── .codex/hooks.json                # Hooks automáticos (PostToolUse / Stop) para revisão de UI
│
├── .agents/                         # 15 Agentes de Operação + 10 Skills do Ecossistema
│   ├── sre-azure-monitor.md         # Monitoramento, diagnóstico de logs e hotfix em produção
│   ├── docker-rebuilder.md          # Rebuild seletivo de containers em DEV com mínimo de tokens
│   ├── legal-contract-drafter.md    # Redação jurídica (LGPD, Marco Civil, CDC, mandato Asaas)
│   ├── legal-contract-auditor.md    # Auditoria independente de minutas e conformidade legal
│   ├── brand-designer.md / theme-designer.md
│   ├── investor-pitch-advisor.md
│   ├── social-media-strategist.md / video-content-creator.md
│   ├── agent-{instagram,tiktok,youtube,pinterest,facebook,twitter-x}.md
│   ├── teamwork/                    # Protocolos de colaboração (interviewer, sentinel)
│   └── skills/
│       ├── festdock-sre-azure/      # Script determinístico de status, logs e restart em produção
│       ├── festdock-legal-intelligence/
│       ├── festdock-design-system/ / festdock-theme-designer/
│       ├── festdock-docker-rebuilder/
│       ├── festdock-social-media/ / remotion-motion-graphics/
│       ├── festdock-investor-pitch/
│       ├── llm-council/             # Deliberação multi-modelo para decisões críticas
│       └── impeccable/              # Revisão contínua de qualidade de interface
│
├── API-FESTDOCK/                    # Backend (NestJS 12, PostgreSQL 16, Redis 7, Clean Arch)
│   ├── .agents/                     # 7 Agentes Backend + 3 Skills (Scaffolder, Contract Auditor, AppSec)
│   ├── .githooks/pre-commit         # Guardião de segredos + AppSec Compliance Checker
│   ├── .github/workflows/ci.yml     # Typecheck + Lint + Jest + Audit de 102 contratos + Build
│   ├── docs/decisions.md            # 26 ADRs (incluindo ADR-012, ADR-018, ADR-019)
│   └── src/modules/                 # 10 módulos | 102 tríades (.use-case.md/.ts/.spec.ts) | 144 specs
│
├── FRONTEND-FESTDOCK/               # Frontend (Next.js App Router, React 19, Tailwind, Multi-tenant)
│   ├── .agents/                     # 7 Agentes Frontend + 5 Skills (Scaffolder, UX/Screen/Comp, ClientSec, DS)
│   ├── .githooks/pre-commit         # Guardião de segredos + ClientSec Compliance Checker
│   ├── .github/workflows/ci.yml     # Typecheck + Lint + 4 Auditorias Automáticas + Build
│   ├── e2e/                         # 11 suítes Playwright (checkout Pix, RBAC wallet, multi-tenant, RSVP)
│   └── src/                         # 16 contratos .screen.md + 57 contratos .component.md
│
├── juridic/                         # Contratos vigentes + referências ANPD/CDC + script audit-legal-terms.js
├── marketing/                       # Ativos oficiais auditados pelo Brand Designer
├── SocialMedia/                     # Remotion video studio + campanhas datadas com aprovação Double-Gate
└── investor/                        # Materiais e modelagem para pitch
```

### Destaques Técnicos de Produção & Segurança
- **Multi-tenancy & Domínios Dinâmicos:** resolução por subdomínio (`*.festdock.com`) e domínios próprios via `middleware.ts` + Cloudflare for SaaS, com SSR e OpenGraph dinâmicos para máxima conversão no WhatsApp.
- **Pagamentos & Segurança Bancária:** checkout via **Pix e Cartão (Asaas)** com tokenização PCI-DSS, webhooks idempotentes, segregação rígida de RBAC (`financialOwnerId` exclusivo para saques e chave Pix), criptografia autenticada **AES-256-GCM** para dados sensíveis em repouso, proteção anti-bot com Cloudflare Turnstile, logging estruturado com *redaction* automático (`nestjs-pino`) e rastreamento via Sentry.
- **Infraestrutura Enxuta e Resiliente:** containers Docker (API, Next.js, PostgreSQL 16, Redis 7/BullMQ, WhatsApp API) com armazenamento de mídia S3-compatible em Cloudflare R2 (zero egress fee) e scripts SRE determinísticos para diagnóstico rápido com baixo consumo de tokens.

---

## 4. Produto em Produção

O FestDock não é um protótipo teórico — está no ar operando em produção:

- **Aplicação Web em Produção:** [https://festdock.com](https://festdock.com)

> *Nota: Os repositórios originais de código-fonte são privados por tratar-se de um SaaS comercial ativo em produção. Este documento reúne a arquitetura verificável, a estrutura real do ecossistema e trechos sanitizados dos contratos e pipelines; estou à disposição para realizar um walkthrough técnico ao vivo da base de código e dos fluxos em entrevista.*
