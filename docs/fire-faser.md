# Fire faser

*Metodikken i spesifik: Forstå → Spesifiser → Bygg → Verifiser, med kvalitetssikring som rød tråd gjennom alle fasene.*

Hver fase har definerte gates og menneskelig godkjenning der det kreves. Fasene kjøres i [TLT-syklusen](tlt-syklus.md) — Fase 1–2 i Tett-uke, 3–4 i Fritt og Tett. Én lukket sløyfe.

## Fase 01 — Forstå

*Frame problemet, ikke løsningen.*

**Roller:** Designer · PM

- Sokratisk intervju
- Stakeholders kartlagt
- Regulatorisk frame avklart
- Fagansvarlig signerer før neste fase

Utvikler er ikke med i Forstå — det er problemdomenet, som eies av designer og PM.

**Kommando:** `/forstaa "beskrivelse av leveransen"`

## Fase 02 — Spesifiser

*Skriv testbar SPEK.md.*

**Roller:** Designer · PM · QA

- SC-01, SC-02 … stabile scenario-IDer
- EARS-format akseptansekriterier
- KI skriver tester — QA reviewer
- TEST.md + cross-spec kobling
- GDPR-frame dokumentert og AI Act-klassifisering (Annex III-mapping)

**Kommando:** `/spesifiser` → `/review-spek`

## Fase 03 — Bygg

*Implementer. Løpende QA i CI.*

**Roller:** Utvikler · PM · QA

- KI-genererte tester fra SC-ID
- Drift-score stopper pipeline
- GDPR/NSM/A11y-sjekk per commit
- ADO synkroniseres automatisk

**Kommando:** `/bygg`

## Fase 04 — Verifiser

*UAT + bevis spec mot kode.*

**Roller:** Designer · PM · Utvikler · QA (+ DPO og sikkerhet ved regulerte systemer)

- UAT-sjekkliste fra SC-IDer
- Fagansvarlig og DPO signerer
- HTML-spec publisert til ADO Wiki
- Art. 11 daterte testlogger
- Levende dokumentasjon overtas av forvaltning

**Kommando:** `/verifiser` → `spesifik render`

---

## QA er ikke et steg — det er den røde tråden

QA starter i Fase 2, ikke etter at koden er skrevet. KI skriver tester fra SC-IDer, QA-rollen reviewer og godkjenner. TEST.md er bindeveven som sjekker at design, prosess og teknikk henger sammen.

### SC-ID-standard (Fase 2)

Hvert akseptansekriterium får en stabil ID: `SC-01`, `SC-02` … Tester og UAT-sjekklisten refererer direkte til disse — ikke til fritekst som kan endre seg.

```
SC-01  WHEN bruker sender inn søknad med gyldig orgnr
       THE SYSTEM SHALL lagre og returnere kvitteringsnummer
SC-02  WHEN orgnr ikke finnes i Brreg
       THE SYSTEM SHALL vise feilmelding med riktig lenke
```

EARS-mønstrene:

```
WHEN <trigger> THE SYSTEM SHALL <respons>
WHILE <tilstand> THE SYSTEM SHALL <respons>
THE SYSTEM SHALL <ubetinget krav>
```

KI genererer E2E-, API- og unit-tester direkte fra SC-IDer. QA-rollen får en review-oppgave — ikke en skrive-oppgave.

### Lag 1 · Automatisert QA i CI (Fase 3)

| Sjekk | Hva den gjør |
|---|---|
| Test-skjelett | `/bygg` genererer test-skall per SC-ID (TDD som standard) |
| Drift-score | Tester ↔ akseptansekriterier — brutt test stopper pipeline |
| GDPR/NSM | skills-no-validator kjører per commit, blokkerer fnr/kontonr |
| A11y-gate | axe-core / pa11y / Lighthouse CI — WCAG 2.1 AA |

Hva CI stopper:

- ✗ Brutt SC-ID-test → ingen merge
- ✗ GDPR-lekkasje detektert → ingen merge
- ✗ Drift-score over terskel → ingen merge
- ✗ A11y under 90 % → ingen merge

**Gate:** Lag 1 må være 100 % grønn før UAT kan starte. Ingen åpne QA-avvik overleveres til fagansvarlig.

### Lag 2 · Manuell UAT (Fase 4)

`/verifiser` genererer UAT-sjekkliste automatisk fra alle SC-IDer. Fagansvarlig krysser av scenario for scenario i forretningsspråk — ikke teknisk.

| Felt | Innhold |
|---|---|
| SC-ID | SC-01, SC-02 … |
| Steg | 5–9 steg i brukerspråk |
| Forventet | Det observerbare beviset |
| Status | ✓ Godkjent / ✗ Avvist |
| Sign-off | Navn + dato + rolle |

### HTML-spec = QA-rapport + Art. 11

EU AI Act Annex IV §2(g) krever daterte, signerte testlogger. spesifik produserer dette automatisk: CI-resultater og UAT-sign-off samles i HTML-spec med tidsstempel. Se [HTML-spec-artefakten](html-spec-artefakt.md).

- ✓ CI-testlogger datert og versjonert
- ✓ DPO/sikkerhet sign-off per SC-ID
- ✓ Annex IV §2(g)-krav oppfylt
- ✓ 10 års oppbevaring i git + ADO Wiki

```
SPEK.md (SC-01…SC-N, EARS, TEST.md)
  → KI-tester (E2E/API/unit per SC-ID)
  → CI drift-score (per commit, GDPR/NSM/A11y)
  → GATE
  → UAT-sjekkliste (fagansvarlig sign-off)
  → HTML-spec (QA-rapport + Art. 11-bevis)
```

---

[← Tilbake til hovedsiden](https://ortenheim.github.io/spesifik/)
