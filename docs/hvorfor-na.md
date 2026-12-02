# Hvorfor nå

*Fristene og driverne som gjør spec-driven utvikling nødvendig nå: EU AI Act, GDPR og NSM, anskaffelser, multi-team, konsulentovertakelse og KI-volum.*

EU AI Act, GDPR-modning og KI-output-volum konvergerer. spesifik gjør dokumentasjon til et biprodukt — ikke etterarbeid.

## Problemet

| # | Det som er brutt |
|---|---|
| 01 | KI-koding gir 10× output — og 10× teknisk gjeld |
| 02 | Spec og kode glir fra hverandre. Confluence-sider ingen leser |
| 03 | ADO og spec lever i hver sin verden. PM og fagansvarlig snakker forbi hverandre |
| 04 | Brukerhistorier forsvinner inn i Markdown. Faglig perspektiv tapes |
| 05 | EU AI Act- og GDPR-arbeid skjer etter at koden er skrevet. Dyrt og forsinket |
| 06 | Konsulenten forsvinner. Kunnskapen forsvinner. Forvaltningen sitter igjen med svartepetter |

## Frister og drivere

| Frist / driver | Hva spesifik løser |
|---|---|
| **2. august 2026 — EU AI Act Art. 11** | Annex III-systemer trenger Art. 11-dokumentasjon. [HTML-spec-artefakten](html-spec-artefakt.md) er det «single set of technical documentation» loven krever, generert i [Verifiser-fasen](fire-faser.md#fase-04--verifiser). |
| **Doffin · anskaffelser** | Krav om åpen kildekode: EUPL-1.2-lisens og spec-eierskap til oppdragsgiver per kontrakt. Ingen leverandørlås. Se [repoer](repoer.md). |
| **Konsulent → forvaltning** | Kunnskap blir igjen: SPEK.md er levende dokumentasjon. Forvaltningen overtar samme objekt utviklingen brukte — med full historikk i git og ADO. |
| **Multi-team** | Eksplisitte kontrakter: spec-hierarkiet speiler ADO. Avhengigheter mellom team er eksplisitte. Drift fanges av CI. |
| **GDPR · NSM** | Compliance som default: linter blokkerer fnr og kontonr i specs. NSM-klassifisering obligatorisk. DPIA-referanse i frontmatter — ellers ingen merge. |
| **KI-output** | 10× output uten 10× gjeld: SDD-disiplin gjør KI-koding bærekraftig. Drift-score holder spec og kode synkronisert gjennom hele [TLT-syklusen](tlt-syklus.md). |

---

[← Tilbake til hovedsiden](https://ortenheim.github.io/spesifik/)
