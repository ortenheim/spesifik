# HTML som spec-artefakt

*HTML som gap-bevisst spec-container: én levende artefakt som designer, PM, utvikler og QA kan lese uten ny installasjon.*

HTML er det eneste formatet som kan inneholde Figma-referanser, Markdown-spec, designtokens, Storybook-stories og ADO-oppgaver i ett gap-bevisst dokument.

## Eksempel: gap-rapport for en feature

```
feature/tilskudd-soeknadsflyt · spec.html
─────────────────────────────────────────────────────────
FIGMA    Søknadsflyt v3 · node #42A              ✓ pinned
SPEC     5 akseptansekriterier · 3 scenarier     ✓ komplett
TOKENS   Designsystemet.no v2.1                  ✓ synkronisert
STORIES  SoeknadsskjemaForm                      ⚠ ingen spec-lenke
ADO      Feature #1204 · 3 stories · 0 tasks     ⚠ mangler tasks
A11Y     WCAG 2.1 AA                             ⚠ ikke dokumentert
ART. 11  Risikoklasse: Begrenset                 ✓ klassifisert
```

## Gap-visualisering er den manglende primitiven

Notion, Confluence og Backstage samler dokumentasjon — men ingen viser hva som *ikke* er koblet. Et Figma-frame uten spec-seksjon. Et akseptansekriterium uten testdekning.

HTML-spec-artefakten gjør gap synlig som CI-signaler — handlingsbare avvik eid av en rolle, ikke en prosent-score.

## Arbeidsflyt per rolle

1. **Designer** annoterer Figma-flow med nodeId → vises i spec-HTML
2. **PM** skriver brukerhistorie i ADO → synkes automatisk til SPEK.md
3. **Utvikler** kjører `spesifik render` → HTML-artefakt med gap-rapport
4. **Utvikler** publiserer til ADO Wiki → alle roller leser uten git-tilgang
5. Gap lukkes sprint for sprint → Art. 11-dokumentasjon bygges automatisk

## Slik produseres artefakten i hver fase

| Fase | Bidrag til HTML-spec |
|---|---|
| [Forstå](fire-faser.md#fase-01--forstå) | Problemframe, stakeholders, regulatorisk frame |
| [Spesifiser](fire-faser.md#fase-02--spesifiser) | SC-IDer, akseptansekriterier, TEST.md-kobling |
| [Bygg](fire-faser.md#fase-03--bygg) | CI-resultater, drift-score, gap per commit |
| [Verifiser](fire-faser.md#fase-04--verifiser) | UAT-sign-off, QA-rapport, Art. 11-bevis |

## Tre harde regler

| Regel | Beskrivelse |
|---|---|
| **Regel 1** | HTML går aldri inn i git. Kildene er i git. HTML er et build-artefakt fra [Verifiser-fasen](fire-faser.md#fase-04--verifiser). |
| **Regel 2** | Designere forblir i Figma. Artefakten refererer til Figma via nodeId — erstatter aldri designverktøyet. |
| **Regel 3** | Gap er handlingsbare — ikke en prosent-score. Hvert gap har en eier og løses i samme sprint. |

---

[← Tilbake til hovedsiden](https://ortenheim.github.io/spesifik/)
