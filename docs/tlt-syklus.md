# TLT · Tight · Loose · Tight

*Den 6-ukers sprint-syklusen som de fire fasene lever inne i: Tett · Fritt · Tett.*

Sprint gir NÅR, spec gir HVORDAN. [De fire fasene](fire-faser.md) kjøres inne i syklusen, og [alle rollene](roller-og-overganger.md) er til stede i Tett-ukene.

```
Uke 1       Uke 2       Uke 3       Uke 4       Uke 5       Uke 6
━━━━━━━━━   ─────────   ─────────   ─────────   ━━━━━━━━━   ━━━━━━━━━
TETT        Fritt       Halvtid     Fritt       TETT        DEMO
```

## Tett · Uke 1 — Spec-planlegging

`/specify` + `/clarify` + `/plan` + `/tasks` for sprintens epics. Constitution oppdateres. Spec godkjennes av alle roller — designer, PM og utvikler — **før én linje kode produseres**.

→ [Fase 1: Forstå](fire-faser.md#fase-01--forstå) · → [Fase 2: Spesifiser](fire-faser.md#fase-02--spesifiser)

## Fritt · Uke 2–4 — Autonom gjennomføring

`/implement` task for task — alltid sporbar til SC-ID. Halvtid i uke 3 (`/analyze`) fanger drift. CI-QA kjører på hver PR. HTML-spec oppdateres og gap-rapport publiseres til ADO Wiki.

→ [Fase 3: Bygg](fire-faser.md#fase-03--bygg) · → [Lag 1: løpende QA](fire-faser.md#lag-1--automatisert-qa-i-ci-fase-3)

## Tett · Uke 5–6 — Demo og retro

Demo Day: hvert akseptansekriterium er et demo-punkt. UAT må være gjennomført. Retro oppdaterer constitution til neste syklus. HTML-spec er leveransen til forvaltning og compliance.

→ [Fase 4: Verifiser](fire-faser.md#fase-04--verifiser) · → [Lag 2: UAT + sign-off](fire-faser.md#lag-2--manuell-uat-fase-4) · → [Art. 11-dokumentasjon](hvorfor-na.md)

---

[← Tilbake til hovedsiden](https://ortenheim.github.io/spesifik/)
