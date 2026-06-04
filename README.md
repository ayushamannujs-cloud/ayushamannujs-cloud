# Ayush Aman

Law student at NUJS Kolkata (graduating 2030). I build tools at the intersection of legal aid and software — petition automation, legal research, structured legal reasoning, and Indian legal NLP.

Member of the Legal Aid Society, NUJS. Worked on SIR-2026 electoral roll appeals in West Bengal.

---

## Projects

### Access to Justice

**[Petition Generator — Electoral Roll Inclusion](https://github.com/ayushamannujs-cloud/petition-generator-electoral-roll-inclusion)**
Generates filing-ready `.docx` appeal petitions for SIR-2026 electoral roll deletions. Legal grounds fire conditionally based on what documents the appellant has — Aadhaar, passport, 2002 roll mapping. Live preview, 35 behavioural tests. Built while working with a legal aid organisation during an active electoral rights crisis in West Bengal.

---

### Legal Research Tools

**[Indian Kanoon Research Skill](https://github.com/ayushamannujs-cloud/indian-kanoon-research-skill)**
A Claude agent skill for disciplined Indian case law research. Treats Indian Kanoon as a citation-graph database — uses `citedby:` and `cites:` operators instead of keyword ranking. Decomposes legal questions into doctrinal angles, classifies every result as Ratio / Foundational / Observation only, and outputs a tiered authority table ready for petitions.

**[Legal PDF Paragraph Extractor](https://github.com/ayushamannujs-cloud/legal-pdf-paragraph-extractor)**
Extracts paragraphs from Indian legal PDFs — SC/HC judgments, moot propositions, bare acts — with a four-strategy cascade. Handles numbered paragraphs, indentation-based paragraphs, block-based, and sentence-grouped documents. Same module, different document shapes, consistent output.

---

### Indian Legal NLP / Datasets

**[Bare Act Illustration Extractor](https://github.com/ayushamannujs-cloud/bare-act-illustration-extractor)**
Extracts all illustrations from any Indian bare act PDF with full structural context — section, sub-clause, exception, explanation. Each illustration is a legislature-verified `(rule, fact pattern, outcome)` triple: a zero-annotation-cost benchmark for Indian statutory reasoning. Tested on BNS and Indian Contract Act.

**[Legal Case Brief Extractor](https://github.com/ayushamannujs-cloud/legal-case-brief-extractor)**
A human-in-the-loop pipeline for structured extraction of Indian case briefs. LLM extracts from raw legal text → human reviews in plain markdown → deterministic script syncs to a JSON knowledge graph with auto-generated statute-to-case connections. Built for building Indian legal NLP datasets without annotation platforms.

---

## What I'm interested in

- Access to justice technology — tools that help legal aid organisations work at scale
- Indian legal NLP — datasets, benchmarks, structured representations of Indian law
- Legal reasoning infrastructure — structured representations of legal arguments that can be shared and reused

Open to collaboration, feedback, and conversations with people working on similar problems.

📧 ayush.aman.nujs@gmail.com
