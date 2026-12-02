# Repoer i økosystemet

*Oversikt over de seks repoene i spesifik-økosystemet — hva hvert gjør, hvilke faser og roller som bruker det, og status.*

Hver del er åpen, separat versjonert, og kan brukes alene.

## spesifik/spesifik-core

**Metodikk og kommandoer.** `alpha · v0.1` · Faser: alle · Roller: alle (inkl. TLT og QA)

SPEK.md-skjema, SC-ID-standard, slash-kommandoer, hooks, constitution-mal og conformance-suite.

```
METHODOLOGY.md · SPEK-SCHEMA.md
.claude/commands/ — /forstaa /spesifiser /bygg /verifiser
.claude/skills/   — spec-author, drift-detector, tdd-enforcer
conformance/      — Bronse · Sølv · Gull
```

## spesifik/mcp-spesifik

**ADO-sync-motoren.** `alpha` · Fase 3: Bygg · Roller: PM, utvikler

Toveis ADO ↔ SPEK.md via MCP. Drift-score, konfliktløsning, epic-til-spec og spec-til-tasks.

```
validate-spek · sync-bidir · drift-score
create-feature-from-spek · pull-state-to-spek
conflict resolution + reconciliation
Webhook + polling fallback
```

## spesifik/html-spec-renderer

**HTML-spec-artefakt.** `alpha` · Fase 4: Verifiser · Roller: QA, alle

Bygger gap-bevisst HTML fra SPEK.md + Figma-referanser + ADO + QA-resultater. Publiserer til ADO Wiki. Art. 11-klar. Se [HTML-spec-artefakten](html-spec-artefakt.md).

```
render-spek              — HTML med QA-status per SC-ID
gap-detector             — Figma, Stories, A11y, ADO
uat-checklist-generator  — fra SC-IDer
annex-iv-exporter        — daterte testlogger
```

## spesifik/spesifik-templates

**SPEK-maler og startpakker.** `alpha` · Fase 1–2 · Roller: PM, designer

Ferdige SPEK.md-maler for norske offentlig-sektor-mønstre. GDPR-vasket, NSM-merket, AI Act-klassifisert.

```
no/tilskuddssoknad/  — hele Altinn-flyt med SC-IDer
no/altinn-skjema/    — innsending + signering
no/brreg-oppslag/    — orgnr-validering
```

## spesifik/skills-no

**Norske Claude Code-skills.** `alpha` · Assessment · QA lag 1 · Fase 4

Skills som vet hva Datatilsynet, NSM, Digdir og Altinn er. Kjører som CI-gates i QA-laget.

```
gdpr-validator     — fnr-, kontonr-deteksjon
nsm-classifier     — ÅPEN / BEGRENSET / KONFIDENSIELT
aiact-classifier   — Annex III-mapping
a11y-checker · digdir-designsystem
```

## spesifik/spesifik-reference

**Levende referanseimplementasjon.** `planlagt v0.5` · Faser: alle · Roller: alle

Tilskuddsportalen Mini — et lite, hypotetisk kommunalt tilskuddssystem bygget ende til ende, med public ADO-prosjekt, alle SPEK.md-er, QA-resultater og HTML-spec publisert.

```
apps/web     (React + Designsystemet)
apps/api     (TypeScript + Altinn)
docs/specs/  — 6–10 SPEK.md med SC-IDer
Public ADO project · HTML-spec live
```

---

[← Tilbake til hovedsiden](https://ortenheim.github.io/spesifik/)
