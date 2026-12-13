# Search Queries for Job Scraper

<!-- Populated by /setup Path A — reflects Saurabh Yadav's target roles and geographic scope. -->

## Installed portal CLIs (primary for `/scrape`)

Four portal CLIs are installed:
- **arbeitsagentur-search** — Bundesagentur für Arbeit (Germany); broad formal German postings
- **arbeitnow-search** — arbeitnow.com (Germany); English-language tech roles, expat-friendly
- **freehire-search** — freehire.me (global); startup and scale-up roles, strong on remote
- **linkedin-search** — LinkedIn Jobs (global); broadest coverage; use with rate discipline

The `site:` query templates below are the **WebSearch fallback** — for portals without a CLI, company career pages, or when a CLI fails. Never pass `site:`, `OR`, or quote syntax to a portal CLI.

**Language scope:** Queries written in English (C2) and German (A1/A2). Most German tech companies post in English; German queries catch local SMB and public-sector postings. German job titles below are simplified since many are kept in English in the German tech sector.

## Search Sites

**Germany (primary):**
- arbeitsagentur-search CLI — bundesagentur.de; all formal German postings
- arbeitnow-search CLI — arbeitnow.com; English tech roles in Germany
- linkedin-search CLI — LinkedIn Jobs; location filter: Germany
- freehire-search CLI — freehire.me; remote and startup roles globally

**India (WebSearch fallback — no dedicated CLI):**
- `site:linkedin.com/jobs` with India location
- `site:naukri.com` with city filter
- `site:indeed.co.in` for broader coverage

**Global (company career pages):**
- `site:` searches for target companies: Siemens, SAP, Aleph Alpha, Mistral, TCS, Microsoft India, Google India, Bosch, etc.

## Query Categories

### Priority 1: GenAI / LLM Engineering

Core match — primary skill set, most desired direction.

#### Plain terms (portal CLIs)

```
GenAI Engineer
LLM Engineer
AI Engineer
Generative AI Engineer
RAG Engineer
LangChain Engineer
AI Platform Engineer
```

#### German variants (portal CLIs — arbeitsagentur-search, arbeitnow-search)

```
KI Ingenieur
KI Engineer
Generative KI
AI Entwickler
```

#### WebSearch-only (`site:` fallback)

**Germany:**
```
site:linkedin.com/jobs "GenAI Engineer" Germany
site:linkedin.com/jobs "LLM Engineer" Germany
site:linkedin.com/jobs "AI Engineer" Python RAG Germany
site:linkedin.com/jobs "Generative AI" Engineer Erlangen OR Nuremberg OR Munich OR Berlin OR Frankfurt
site:arbeitnow.com "AI Engineer" Germany
site:arbeitsagentur.de "KI Ingenieur" Bayern
```

**India:**
```
site:linkedin.com/jobs "GenAI Engineer" India
site:linkedin.com/jobs "LLM Engineer" Bangalore OR Hyderabad OR Pune OR Noida
site:naukri.com "GenAI Engineer" Python LangChain
site:naukri.com "AI Engineer" LLM RAG
site:linkedin.com/jobs "Generative AI Engineer" India
```

### Priority 2: AI Platform / MLOps Engineering

Strong match — aligns with current Siemens Healthineers role.

#### Plain terms (portal CLIs)

```
AI Platform Engineer
MLOps Engineer
ML Platform Engineer
LLMOps
AI Infrastructure Engineer
```

#### German variants (portal CLIs)

```
KI Plattform
MLOps Ingenieur
ML Engineer
```

#### WebSearch-only (`site:` fallback)

**Germany:**
```
site:linkedin.com/jobs "AI Platform Engineer" Germany
site:linkedin.com/jobs "MLOps Engineer" Germany Python Docker
site:linkedin.com/jobs "ML Platform" Engineer Munich OR Berlin OR Frankfurt
site:arbeitnow.com "MLOps" Germany
```

**India:**
```
site:linkedin.com/jobs "AI Platform Engineer" India
site:naukri.com "MLOps Engineer" Bangalore OR Hyderabad
site:linkedin.com/jobs "ML Platform Engineer" India Python
```

### Priority 3: ML Engineering / Data Engineering (AI-focused)

Moderate match — adjacent to core skills, good fallback net.

#### Plain terms (portal CLIs)

```
ML Engineer
Machine Learning Engineer
Data Engineer Python
AI Data Engineer
NLP Engineer
```

#### German variants (portal CLIs)

```
Data Engineer
Machine Learning Ingenieur
Datenwissenschaftler
KI Entwickler
```

#### WebSearch-only (`site:` fallback)

**Germany:**
```
site:linkedin.com/jobs "ML Engineer" Python LLM Germany
site:linkedin.com/jobs "Machine Learning Engineer" Germany
site:linkedin.com/jobs "Data Engineer" Python AI Germany
site:arbeitsagentur.de "Data Engineer" Bayern
```

**India:**
```
site:linkedin.com/jobs "ML Engineer" Bangalore OR Hyderabad OR Pune
site:naukri.com "Machine Learning Engineer" Python LangChain
site:linkedin.com/jobs "Data Engineer" Python AI India
```

### Priority 4: Broader Technical (wider net)

Cast last. Catches postings with non-standard titles.

#### Plain terms (portal CLIs)

```
Python Engineer AI
AI Developer
LLM developer
RAG developer
```

#### WebSearch-only (`site:` fallback)

**Germany:**
```
site:linkedin.com/jobs "Python Engineer" LLM Germany
site:arbeitnow.com Python LLM Germany
site:freehire.me AI Engineer remote Germany
```

**India:**
```
site:linkedin.com/jobs "Python Engineer" LLM India
site:naukri.com Python LLM RAG Bangalore
site:linkedin.com/jobs "AI Developer" LangChain India
```

## Location Filter

**Germany (preferred → acceptable):**
1. Erlangen, Nuremberg metro (preferred; current residence)
2. Munich (acceptable, 2h by ICE)
3. Berlin, Frankfurt, Hamburg (acceptable for right role)
4. Remote Germany (acceptable)

**India (acceptable for full-time from April 2027):**
1. Bangalore (preferred)
2. Pune, Hyderabad (preferred)
3. Gurgaon / Noida / Delhi NCR (acceptable)
4. Remote India (acceptable)
5. Mumbai (acceptable for right role)

Outside Germany and India: not in scope.

## Timing Filter

- **Working-student roles** (starting now through March 2027): up to 20h/week (§16b AufenthG limit during semester); Germany only
- **Full-time roles** (starting April 2027 or later): Germany and India; employer must provide a job offer for the German work-permit path

Only include jobs posted within the last 14 days unless `/rank` or the user overrides the window.

## Language Filter

Working languages: English (C2), German (A1/A2). Language Gate in `04-job-evaluation.md` applies:
- Postings requiring fluent German as a job condition → **FLAG** (A1/A2 likely below bar; surface for user judgment, do not auto-exclude)
- Postings written in German that do not require German on the job → **PASS**
- Postings requiring a language not in the table → **FAIL** (auto-exclude before scoring)

## Adapting Queries

- `/scrape GenAI` → Priority 1 only
- `/scrape Germany` → Priority 1 + 2, Germany location only
- `/scrape India` → Priority 1–3, India location only
- `/scrape working student` → Priority 1–2, Germany only, working-student scope (≤20h/week)
- `/scrape remote` → Priority 1–2, remote filter, both countries
