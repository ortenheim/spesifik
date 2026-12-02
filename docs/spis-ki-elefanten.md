# Spis KI-elefanten i biter

*Seks steg for å gjøre en virksomhet klar for spec-driven utvikling — og workshop-formatet vi bruker for å komme i gang.*

KI føles stort, uoversiktlig og risikofylt. Spec-driven utvikling krever at organisasjonen har prosesser, roller og datakvalitet på plass. Her er rekkefølgen — basert på erfaringer fra Bufdir og norske kommuner.

> **Workshop-format:** *Spis KI-elefanten i biter — en praktisk workshop for kommuner og etater.*
> Sammen bryter vi ned KI-arbeidet i konkrete trinn: behov → data → sikkerhet/personvern → pilot → skalering. Dere går ut med en enkel prioriteringsliste og et forslag til første pilot — støttet av erfaringer fra Bufdir.

## Steg 01 — KI-modenhetsvurdering: kartlegg virksomheten

Hvor er dere? Hvilke prosesser er dokumentert? Hvilke data finnes og er tilgjengelige? En ærlig vurdering av nåsituasjonen er grunnlaget for alt videre. Uten dette ender man med spec-driven utvikling på kaotisk grunnlag.

**Bruk i spesifik:** [Fase 1: Forstå](fire-faser.md#fase-01--forstå) · [HTML-spec-artefakten](html-spec-artefakt.md) · [skills-no](repoer.md#spesifikskills-no)

## Steg 02 — Prioriter områder: behov, data og risiko

Finn én konkret kandidat: høy forretningsverdi, tilgjengelige data, akseptabel regulatorisk risiko. Bruk en enkel prioriteringsmatrise. Dere går ut med én pilotkandidat og en prioriteringsliste.

**Bruk i spesifik:** [Fase 1: Forstå](fire-faser.md#fase-01--forstå) · [spesifik-templates](repoer.md#spesifikspesifik-templates) · [TLT uke 1](tlt-syklus.md)

## Steg 03 — Sett opp roller som kan beskrive prosesser

Hvem kan skrive og eie specs — ikke bare utviklere? Hvem kan validere fra faglig side? Etabler rollene før dere starter. Uten dem blir SPEK.md et utviklerdokument ingen andre eier.

**Bruk i spesifik:** [Roller og overganger](roller-og-overganger.md) · [TLT uke 1](tlt-syklus.md)

## Steg 04 — Sikkerhet og personvern: avklar rammene

GDPR, NSM-klassifisering og EU AI Act-krav avklares *før* piloten starter. Hvilke data kan brukes? Hvem er DPO? spesifik har validatorer innebygd, men de hjelper ikke om rammene er uklare.

**Bruk i spesifik:** [Fase 2: Spesifiser](fire-faser.md#fase-02--spesifiser) · [skills-no / nsm-classifier](repoer.md#spesifikskills-no) · [Hvorfor nå](hvorfor-na.md)

## Steg 05 — Kjør en begrenset pilot: én leveranse, fire faser

Nå er dere klar for spesifik. Start med én konkret leveranse: Forstå → Spesifiser → Bygg → Verifiser. Begrens scope radikalt. Lær hva som virker i deres kontekst. Retro og constitution-oppdatering er obligatorisk output.

**Bruk i spesifik:** [Fire faser](fire-faser.md) · [TLT-syklusen](tlt-syklus.md) · [Quickstart](quickstart.md)

## Steg 06 — Skaler det som virker: neste sprint, neste team

Etter piloten vet dere hva som skalerer. Ta læringsloopen inn i neste sprint. Constitution, SPEK.md og ADO-strukturen eies av virksomheten — kunnskap blir igjen selv når konsulenten slutter.

**Bruk i spesifik:** [Repoer](repoer.md) · [HTML-spec til ADO Wiki](html-spec-artefakt.md) · [Kunnskap blir igjen](hvorfor-na.md)

---

[← Tilbake til hovedsiden](https://ortenheim.github.io/spesifik/)
