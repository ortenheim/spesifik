# Quickstart

*Kommandoene en utvikler trenger for å kjøre én leveranse gjennom alle fire faser med Claude Code og spesifik.*

Du trenger ikke endre prosessene dine i dag. Begynn med én leveranse og kjør den gjennom [alle fire faser](fire-faser.md). Ta lærdommen med til neste sprint i [TLT-syklusen](tlt-syklus.md). Fungerer for både greenfield og brownfield.

```bash
# 1. Initialiser
npx -y @spesifik/cli init mitt-prosjekt
cd mitt-prosjekt && claude

# 2. Fase 1: Forstå  [TLT uke 1]
/forstaa "Tilskuddsordning for kulturforeninger"

# 3. Fase 2: Spesifiser  [SC-IDer + EARS-format]
/spesifiser
/review-spek        # alle roller godkjenner

# 4. Fase 3: Bygg + løpende QA i CI  [TLT uke 2–4]
/bygg               # genererer test-skjelett per SC-ID

# 5. Fase 4: Verifiser — UAT-sjekkliste + HTML-spec  [TLT uke 5–6]
/verifiser          # genererer UAT-sjekkliste fra SC-IDer
spesifik render     # → HTML-spec + Art. 11 til ADO Wiki

# Brownfield? Generer SPEK fra eksisterende kodebase:
/onboard-brownfield
```

---

[← Tilbake til hovedsiden](https://ortenheim.github.io/spesifik/)
