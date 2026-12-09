# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Stack
Static HTML/CSS (proposal delivered in `synesis-landing/proposta/`; the existing Quarto docs and current landing are not touched). Deploy target: GitHub Pages at synesis-lang.org.

## Users
Primary: researchers and research groups (qualitative, humanities, social science) who need rigorous, traceable, open knowledge work; and developers of knowledge systems (graphs, ontologies, agents) who consume the compiled output. Equal weight, confirmed by the user.

## Product Purpose
Synesis is an open declarative language and compiler that turns knowledge expressed in natural language into formally validated, traceable, interoperable structures. Success: a visitor understands, before seeing any syntax, that Synesis is an intermediate layer between sources/interpretation (humans, LLMs, agents) and specialized systems.

## Positioning
Owner decision (2026-12-09): do NOT name the category "Knowledge Representation Language" on the page (it ties Synesis to a theoretical lineage). Also do not list competitors/integrations by name in the limits copy (no Zotero, NVivo, Atlas.ti, MAXQDA there).
Declarative language of epistemic mediation between natural-language sources and specialized computational systems for representing, exploring and verifying knowledge. The interpretive method is declared in the template (.synt), not fixed in the language. Complements Zotero, NVivo, Atlas.ti, MAXQDA, Obsidian; never positioned against them. Does not compete with AIs in producing knowledge: the AI interprets, Synesis structures and validates.

## Operating Context
Plain-text files: .bib (sources), .synt (template), .syn (annotations), .syno (ontology), .synp (project). Modules: compiler (synesis 0.17.0), synesis-coder 0.16.0 (LLM extraction; MCP server, JSON schemas, token budget, file-queue handoff), Skill 0.5.0 (didactic and orchestrator profiles), synesis-graph (ArcadeDB), Synesis Explorer (VS Code), Zotero integration. Agents can now drive the modules at fine grain.

## Capabilities and Constraints
Available now: complete classical qualitative analysis from start to finish (sources such as interviews, documents and articles; coding; relations; ontology), delivered in Excel, CSV, JSON, Alpaca and enriched Alpaca; SKOS export; OKF; graph database (ArcadeDB/Neo4j via Bolt); MCP; agent-operable coder and compiler diagnostics in JSON. Qualitative analysis needs no dedicated exporter: never say or imply one is missing.
Expanding (CNA = Coincidence Analysis, ESA = Event Structure Analysis, OWL): shown on the public page as a dashed "formalization" layer, with no status prose. Owner decision (2026-12-09): the public site is not an implementation guide; never write phrases like "em implementação e testes", "ainda não é funcionalidade" or "direção que a arquitetura permite", and no "outros domínios, ainda sem projeto publicado". Do not state any capability for CNA, ESA or OWL as delivered.
Lean / formal verification: omit from the public page.
Structural validity is not epistemic validity: never promise elimination of hallucinations or validation of truth.
Licence: AGPL-3.0 with data-output exception (SPDX LicenseRef-Synesis-AGPL-3.0-with-Data-Output-Exception). The current landing's "MIT" is wrong. Version badge must follow the packages, not "v0.5 beta".

## Brand Commitments
Name "Synesis" (from Greek σύνεσις, understanding/synthesis). Avoid: "compile your thought", "code written by humans", "alternative to qualitative software", "elimination of hallucinations", "export to any system", "validation of truth". Slogans under consideration: "Connect knowledge and computation", "From natural language to computational knowledge", "One language. Multiple ecosystems." The user will generate logo and illustrations in ElevenLabs from English prompts; interim assets are placeholders.

## Evidence on Hand
Portfolio dashboards from three universities: Face85 (UFMG), Digital Fraud / Phishing (UFG), Social Acceptance 2.0 (USP, in English). Also real corpora: theology (σύνεσις in the NT), evangelicals and the press (PPGCOM/UFG). Dashboard URLs live on srv1940185.hstgr.cloud subdomains (to be confirmed per project before linking). No testimonials, user counts or benchmarks exist; do not fabricate. Existing PyPI packages and GitHub repos.

## Product Principles
1. Traceability to the source is non-negotiable.
2. The method belongs to the researcher: methodological flexibility lives in templates.
3. Open, readable plain-text formats; no platform lock-in.
4. Claim only what is implemented; show what is expanding through form (dashed layer), not through apologetic copy.
5. AI interprets; Synesis structures and verifies, and the output stays auditable by humans.

## Accessibility & Inclusion
Owner decision (2026-12-09): the EN link is removed from the proposal (nav, menu, footer) until an English counterpart exists; the old English landing is inconsistent (it declares MIT). The bilingual requirement below is therefore PENDING, not met. Alpaca copy stays at product level ("Alpaca enriquecido"), never naming CLI subcommands.
Bilingual (Portuguese first, English counterpart). Keyboard operable, readable contrast, reduced-motion respected.
