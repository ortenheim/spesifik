# spesifik

**Spec-driven utvikling for norsk offentlig sektor.**

spesifik er et åpent rammeverk som binder spec, kode, tester og Azure DevOps i én lukket sløyfe — slik at KI-utvikling kan skalere uten å miste kontroll, sporbarhet eller regelverkstilpasning.

## Problemet det løser

KI-koding gir 10× output — og 10× teknisk gjeld. Spec og kode glir fra hverandre. ADO og fagansvarlig snakker forbi hverandre. Brukerhistorier tapes i overgangen til kode. GDPR og EU AI Act-arbeid skjer etter at koden er skrevet.

spesifik løser dette gjennom fire faser: **Forstå → Spesifiser → Bygg → Verifiser** — med toveis ADO-sync via MCP, en HTML-spec-artefakt som alle roller kan lese, og innebygde validatorer for sikkerhet og personvern.

## Metodikken kort

- **Spec som kontrakt** — SPEK.md er leselig for fagansvarlig, jus og sikkerhet. ADO er sannheten for utvikleren. spesifik holder dem synkronisert.
- **Roller og broer** — endrer ikke hva folk gjør, men hva de leverer til hverandre. Smertepunktene oppstår i overgangene, ikke i rollene.
- **HTML-spec-artefakten** — det eneste formatet som samler Figma-referanser, Markdown-spec, designtokens og ADO-oppgaver i ett gap-bevisst dokument.
- **Kunnskap blir igjen** — constitution, SPEK.md og ADO-strukturen eies av virksomheten, ikke konsulenten.

## Les mer

Fullstendig dokumentasjon og metodebeskrivelse: **[ortenheim.github.io/spesifik](https://ortenheim.github.io/spesifik/)**

## Documentation

Detaljert metodikk og teknisk dybde (norsk):

- [Fire faser](docs/fire-faser.md) — Forstå, Spesifiser, Bygg, Verifiser og QA som rød tråd
- [Roller og overganger](docs/roller-og-overganger.md) — designer, PM, utvikler, QA og overgangsmatrisen
- [TLT-syklusen](docs/tlt-syklus.md) — Tight · Loose · Tight, 6-ukers sprint-syklus
- [HTML-spec-artefakten](docs/html-spec-artefakt.md) — gap-bevisst spec-container og de tre reglene
- [Spis KI-elefanten i biter](docs/spis-ki-elefanten.md) — seks assessment-steg og workshop-formatet
- [Hvorfor nå](docs/hvorfor-na.md) — EU AI Act, GDPR, NSM, anskaffelser, multi-team, forvaltning
- [Repoer](docs/repoer.md) — de seks repoene i økosystemet
- [Quickstart](docs/quickstart.md) — kommandoene for utviklere

## Lisens

[EUPL-1.2](https://joinup.ec.europa.eu/collection/eupl/eupl-text-eupl-12)
