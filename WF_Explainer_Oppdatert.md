# 📄 WF-Explainer — Multi-Agent Architecture & Operational Workflow
> **Det Norske Brenneri AS — ØkAdmOfficeHub Autonomous Agent Topology v2.5**

---

## 📌 1. Systemarkitektur Overview

**ØkAdmOfficeHub** benytter en **hierarkisk multi-agent topologi** bygget på Google Gemini Flash, DuckDB og ChromaDB. Formålet med arkitekturen er å fjerne manuelle flaskehalser under periodeavslutninger, sikre 100 % etterlevelse av norsk skatte- og avgiftsrett, samt gi ledelsen sanntidsinnsikt i arbeidskapital og anbudsmarginer.

---

## 🤖 2. Spesifikasjon av de 7 Spesialistagentene

### 1. `Supervisor Agent` (Master Orchestration & Routing)
- **Rolle**: Systemets sentrale koordinatør.
- **Oppgaver**: Analyserer innkommende dokumenter og meldinger, og ruter deloppgaver sekvensielt eller parallelt til de underliggende agentene. Opprettholder øktskontekst og sikrer at ingen oppgaver faller mellom to stoler.

### 2. `Analytics & Reskontro Agent` (Reskontro, Fatlager & Logistikk)
- **Rolle**: Kjører deterministisk databehandling via DuckDB SQL.
- **Oppgaver**:
  - Aldersfordeling av kundereskontro (0–30, 31–60, >60 dager) for Vinmonopolet, grossister og Horeca.
  - Avstemming av ubeskattet WIP fatlager (Arvesølvet/Eiktyrne) mot fortollet salgslager.
  - Beregning av årlig avdampingsfradrag (*Angels' Share*) på eikefatene iht. *Bokføringsforskriften § 8-10-6*.
  - Solvering av Lineær Programmering (LP) for fraktoptimering fra Grimstad til knutepunkter (Vestby, Kjeller osv.).

### 3. `Tax & Excise Agent` (Skattetrekk & Særavgifter)
- **Rolle**: Spesialist på offentlige skatter og avgifter.
- **Oppgaver**:
  - 100 % dekningstest på Skattetrekkonto 1925 mot skyldig forskuddstrekk fra A-meldingen.
  - Beregning av alkoholavgift (**kr 942,50 per liter ren alkohol**) samt sukker- og emballasjeavgifter ved uttak fra tollager.

### 4. `Compliance RAG Agent` (MVA & Regelverk)
- **Rolle**: Juridisk kontrollør drevet av ChromaDB RAG.
- **Oppgaver**:
  - Vektorsøk mot Merverdiavgiftsloven (MVAL).
  - Automatisk identifisering av representasjonsbilag (f.eks. konto 7350) og avskjæring av MVA-fradrag iht. *MVAL § 8-3 første ledd bokstav e*.

### 5. `Cash & FP&A Radar Agent` (Finansiell Sammenstilling)
- **Rolle**: 3-Statement regnskaps- og likviditetsmodellør.
- **Oppgaver**:
  - Integrerer alle periodejusteringer i resultat, balanse og kontantstrøm.
  - Beregner nøkkeltall for arbeidskapital: **DSO** (Kredittid kunder), **DIO** (Lagertid) og **DPO** (Kredittid leverandører).

### 6. `Audit & Year-End Agent` (Revisormappe & Altinn)
- **Rolle**: Ekstern rapporterings- og revisjonsansvarlig.
- **Oppgaver**:
  - Sammenstiller balansespesifikasjoner, bankavstemminger og bilagsdokumentasjon i en masterbinder for Cedra Norge AS.
  - Genererer og validerer XML-payload for Altinn 3 API ved bruk av Maskinporten X.509 JWT-virksomhetssertifikat.

### 7. `Procurement & Anbud Agent` (Vinmonopolet & Marginer)
- **Rolle**: Anbuds- og innkjøpsanalytiker.
- **Oppgaver**:
  - Beregner DB1 og DB2 per produkt og distribusjonskanal.
  - Sjekker brenneriets prisfiler mot Vinmonopolets gjeldende sperrefrister (15. mars, 12. september osv.) og genererer standard CSV-filer for opplasting.

---

## 🔄 3. Operasjonell Månedsoppgjør-sekvens

1. **Kl. 08:00 (Den 1. i måneden)**: `Supervisor Agent` henter kontoutskrifter via DNB Open Banking API og fakturaer via Visma Net EHF API.
2. **Kl. 08:15**: `Analytics Agent` kjører DuckDB reskontrooppdatering og avstemmer fatlageret.
3. **Kl. 08:30**: `Compliance RAG Agent` skanner inngående bilag med OCR og avskjærer MVA på representasjon.
4. **Kl. 09:00**: `Tax & Excise Agent` kjører 100 % sjekk på Konto 1925 mot A-meldingen og beregner alkoholavgift.
5. **Kl. 09:30**: `Cash & FP&A Radar Agent` oppdaterer 3-statement regnskapet og likviditetskurven.
6. **Kl. 10:00**: `Audit Agent` genererer Altinn 3 XML MVA-melding og klargjør revisormappen for Cedra Norge AS.

---

## ⚡ 4. Nye Automatiseringer i v2.5

1. **Visma Net & DNB Open Banking API**: Automatisk synkronisering av kontoutskrifter og inngående EHF-fakturaer.
2. **AI OCR-Fakturasjekk (§ 8-3)**: Automatisk avskjæring av MVA på representasjon.
3. **1-Klikk Inkassovarsling**: Automatisk purring for fordringer forfalt over 60 dager.
4. **Mobil Lager- & Epleterminal**: Registreringsterminal for eplemottak i Grimstad og fatmodning.
5. **Vinmonopolet Prisfil Generator**: Automatisk CSV-eksport før sperrefrister.
6. **SMS & E-post Fristvarsling**: Automatisk SMS 3 dager før A-melding (5.), MVA (10.) og skattetrekk (15.).
7. **RAG VectorDB AI SWOT**: Dynamisk SWOT-matrise koblet mot 142+ embeddings.
8. **Markeds- & Konkurrentanalyse**: Sammenligning av 11,389M L norsk brennevinsmarked og volumandelskalkulator.

---

Utviklet av **Frank Ellingsen** for **Det Norske Brenneri AS** (2026)
