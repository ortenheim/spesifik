# Roller og overganger

*Hvordan designer, prosjektleder, utvikler og QA jobber med spesifik — og hvorfor det er overgangene mellom dem, ikke rollene, som er problemet.*

> Smertepunktene oppstår ikke i rollene — de oppstår i overgangene.

Spec-driven utvikling endrer ikke hva folk gjør — men det endrer hva de leverer til hverandre. Hver rolle er ansvarlig for sine broer. QA er bindeveven, til stede i alle faser.

## Arkitekturen: intensjon og operasjon

Spec'en er kontrakten oppover — leselig for fagansvarlig, jus og sikkerhet. Azure DevOps er sannheten nedover — utvikleren jobber som før. spesifik holder dem synkronisert via MCP.

```
┌──────────────────────────────┐         ┌──────────────────────────────┐
│          INTENSJON           │         │          OPERASJON           │
│           SPEK.md            │◄───────►│         Azure DevOps         │
│                              │ Toveis  │                              │
│  Fagansvarlig · DPO ·        │  sync   │  Utvikler og PM              │
│  sikkerhet signerer her      │ via MCP │  jobber som før              │
│                              │         │                              │
│  forstaaelse.md              │         │  Epic                        │
│  SPEK.md                     │         │  Feature                     │
│  verifisering.md             │         │  Story                       │
│  GDPR-frame · NSM            │         │  Task                        │
│  Art. 11-frontmatter         │         │                              │
└──────────────────────────────┘         └──────────────────────────────┘
```

Hvem jobber hvor: **Designer** → Figma + SPEK.md · **PM** → ADO + Epic · **Utvikler** → SPEK.md + Tasks.

## Designer — brukerbehov → eksekverbar flow

| Tidligere | Med spesifik |
|---|---|
| Leverer mockups | Annotert Figma-flow med nodeId |
| Utvikler tolker fritt | WCAG-beslutninger i spec |
| Mockup glemmes | Designtokens binder Figma til kode |
| A11y-beslutninger usynlige | Forblir i Figma — aldri i git |

**Bro-ansvar:** Figma → SPEK.md · Figma → ADO Story. Designer eier Fase 1 og 2 sammen med PM.

## Prosjektleder — epic → sporbar leveranse

| Tidligere | Med spesifik |
|---|---|
| Epic brytes ned uten faglig perspektiv | ADO og SPEK.md eksisterer parallelt |
| ADO-items ugjenkjennelige | Eksplisitt lenke mellom epic og spec |
| Sporbarhet bakover brutt | Tre språk, ett produkt |
| PM kan ikke rapportere fra ADO | Sporbarhet bevart via ADO-sync |

**Bro-ansvar:** ADO Epic → SPEK.md · ADO → Designer

## Utvikler — spec som samhandlingskontrakt

| Tidligere | Med spesifik |
|---|---|
| Tolker krav selv | SPEK.md er forhåndsgodkjent kontrakt |
| Spec ingen leser | KI skriver E2E/API-tester fra SC-IDer |
| KI-agent med uklar kontekst | Drift-score + CI-gates per commit |
| Drift uoppdaget | Fase 2-output konsumeres, ikke produseres |

**Bro-ansvar:** SPEK.md → ADO Tasks · KI-tester → CI

## QA — bindeveven

*Spec-kobling → levende bevis.*

**Fase 2 · Spesifiser**
- Reviewer KI-genererte tester
- Godkjenner SC-ID-dekning
- Validerer cross-spec kobling (TEST.md)
- Finner semantiske gap KI har oversett

**Fase 3 · Bygg**
- Overvåker CI drift-score
- Validerer testskjelett-kvalitet
- Eskalerer ved spec-avvik
- Oppdaterer TEST.md ved nye funn

**Fase 4 · Verifiser**
- Kjører formell UAT med fagansvarlig
- Signerer QA-seksjoner i HTML-spec
- Produserer Art. 11-bevis
- Eier TEST.md-historikk

**TEST.md-ansvar:** global cross-spec-sjekk · terminologi-konsistens · dekningskontroll · KI-review-godkjenning. Se [QA som rød tråd](fire-faser.md#qa-er-ikke-et-steg--det-er-den-røde-tråden).

## Overgangsmatrise

| Overgang | Gammelt tap | Med spesifik |
|---|---|---|
| Designer → PM | Brukerhistorier forsvinner inn i Markdown | Annotert flow + nodeId-referanser i SPEK.md |
| PM → Utvikler | Faglig perspektiv tapes i nedbrytning | ADO og spec parallelt med eksplisitt lenke |
| Utvikler → Systemer | Kontrakt mellom team er uformell og glemmes | SPEK.md er samhandlingskontrakten alle signerer |
| QA → Alle faser | QA er en silo på slutten — finner feil for sent | QA reviewer KI-tester i Fase 2, overvåker CI, signerer HTML-spec |

---

[← Tilbake til hovedsiden](https://ortenheim.github.io/spesifik/)
