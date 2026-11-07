# 🍷 ØkAdmOfficeHub v2.5 — Systembeskrivelse & Arkitektur
> **Det Norske Brenneri AS — AI-Powered Financial & Administrative Cockpit**  
> Utviklet for Det Norske Brenneri AS (Org.nr 996 928 977, Grimstad) av Frank Ellingsen.

---

## 📌 Oversikt & Formål

**ØkAdmOfficeHub** er en komplett, AI-drevet økonomi- og administrasjonsplattform utviklet spesifikt for utfordringene og driftshverdagen hos **Det Norske Brenneri AS** i Grimstad. 

Systemet kombinerer deterministiske avstemmingsregler (DuckDB SQL), lover og forskrifter (ChromaDB RAG) og 7 spesialiserte **Antigravity AI-agenter** for å automatisere månedsoppgjør, MVA-rapportering, særavgiftsberegning, fraktoptimering og anbudskalkyler for Vinmonopolet.

---

## 🚀 Hovedfunksjoner & Moduler i Appen

### 1. 📊 Dashboard & Operasjonell 4-Stegs Månedspipeline
- **Steg 1 • Ingestion**: Automatisk mottak og validering av EHF-fakturaer, kontoutskrifter og lagertellingsfiler.
- **Steg 2 • Controlling**: 100 % verifikasjon av Skattetrekkonto 1925 mot A-meldingen samt MVA-avkorting iht. *Merverdiavgiftsloven § 8-3*.
- **Steg 3 • FP&A & Cash**: 3-Statement konsolidering (Resultat, Balanse, Kontantstrøm) og Working Capital-overvåking (DSO/DIO/DPO).
- **Steg 4 • Execution**: LP-fraktoptimering, Vinmonopolet anbudskalkyle og 1-klikks Altinn 3 API-innsending.

### 2. 🤖 7 Antigravity AI-Spesialistagenter
- **Supervisor Agent**: Master orchestrator som ruter bilag og oppgaver.
- **Analytics & Reskontro Agent**: DuckDB SQL-analyser for kundereskontro, aldersfordeling og fatlager modning (*Angels' Share*).
- **Tax & Excise Agent**: 100 % dekning på Konto 1925 og beregning av alkoholavgift (**kr 942,50/L ren alkohol**).
- **Compliance RAG Agent**: Vektorsøk mot MVAL og automatisk MVA-avkorting for kunderepresentasjon.
- **Cash & FP&A Radar Agent**: 12-måneders likviditetsprognoser og arbeidskapitalsimulering.
- **Audit & Year-End Agent**: Generering av masterbinder og avstemmingsdokumentasjon for ekstern revisor (Cedra Norge AS).
- **Procurement & Anbud Agent**: Dekningsbidragskalkyle (DB1/DB2) og sperrefristoppfølging for Vinmonopolets prisfiler.

### 3. 💬 AI Copilot Chatbot (Floating Popup Widget & Dedicated Tab)
- **Flytende Widget**: Rask tilgang via knappen nede til høyre på alle sider.
- **Agentvelger**: Direkte kommunikasjon med hver av de 7 spesialistagentene.
- **Hurtigknapper**: Ett-klikks sjekk for Brønnøysund, Konto 1925, Altinn 3 og DB1/DB2.

### 4. 🔍 Brønnøysund & Kredittsjekk Modul
- **Firmaprofil**: Det Norske Brenneri AS (Org.nr 996 928 977) med **AAA-rating**, 68,4 % solvens og 2,15 i likviditetsgrad.
- **Søkemotor**: Interaktiv sjekk av kredittgrense og risiko for kunder (Vinmonopolet, ASKO, Horeca).

### 5. 📅 Månedsoppgjør Sjekkliste & Finansielt Årshjul 2026
- **Interaktiv Sjekkliste**: 9-stegs månedsoppgjør med dynamisk prosenter-fremdriftslinje.
- **Årskalender 2026**: Oversikt over A-melding (5.), MVA (10.), skattetrekk (15.), Vinmonopolets sperrefrister (15. mar, 12. sep) og eplesesongen i Grimstad (sep–okt).

### 6. ⚡ 6 Operasjonelle Automatiseringer
1. **API-Integrasjon**: Visma Net EHF Gateway og DNB Open Banking API.
2. **AI OCR-Fakturatolkning**: Skanning av bilag med MVAL § 8-3 sjekk.
3. **1-Klikk Inkassovarsel**: Automatisk utsending av formelt purrevarsel for fordringer >60 dager.
4. **Mobil Lager- & Epleterminal**: Registreringsterminal for eplemottak, fatlager og ferdigvarer i Grimstad.
5. **Vinmonopol Prisfil-Generator**: Generering av standard `.CSV`-filer før sperrefristenedatoene.
6. **SMS & E-post Varslingssentral**: Automatisk SMS-varsel 3 dager før offentlige frister.

### 7. 🧠 Dynamisk RAG VectorDB AI SWOT & Action Plan
- Matrise som oppdateres i sanntid basert på 142+ embeddings i den lokale vektordatabasen (ChromaDB / DuckDB).

### 8. 🏬 Markeds- & Konkurrentanalyse
- Markedsoversikt for norsk brennevin (11,389M L i 2025).
- Volumandelskalkulator og benchmark-sammenligning mot Arcus/Anora, Atlungstad, Bareksten, K.G. Puntervold m.fl.
- Rådataschema for `data/raw/norske_brennevinsprodusenter.json`.

---

Utviklet av **Frank Ellingsen** for **Det Norske Brenneri AS** (2026)
