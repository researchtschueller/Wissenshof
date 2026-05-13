# Wissenshof

**Open-Access-Such-Werkzeug für transdisziplinäre Forschung**

Single-File-HTML-Tool, das bis zu 8 Open-Access-APIs parallel anfragt — wissenschaftliche Werke, freie Bücher, Preprints, Datasets, Klassiker, biomedizinische Literatur. Keine Installation. Kein Backend. Kein Tracking.

Version 1.1.1 · 7. Mai 2026 · CC BY 4.0

---

## Was es macht

Eine Suche – acht Quellen parallel:

**Standard (5):**
- **OpenAlex** — 250 Mio. wissenschaftliche Werke (CC0, MIT-Daten)
- **DOAB** — 110.000 peer-reviewed Open-Access-Bücher
- **Zenodo** — 5 Mio. Items (Papers, Datasets, Software), CERN, DOI-Vergabe
- **Gutendex** — 75.000 Klassiker public domain (Project Gutenberg)
- **Crossref** — 140 Mio. DOIs mit Citation-Metadaten

**Erweitert (3, Toggle):**
- **arXiv** — Preprints (Physik, Mathematik, Informatik, Biologie, Wirtschaft)
- **Semantic Scholar** — 200 Mio. Papers mit AI-generierten TL;DRs
- **PubMed** — 37 Mio. biomedizinische Zitate (NCBI E-utilities)

**Features:**
- Filter nach Sprache, Jahr, OA-Status, Werk-Typ
- Automatische Dedup nach DOI
- Favoriten in LocalStorage (Browser-lokal)
- Export als BibTeX, RIS, JSON, CSV
- DE/EN-Sprach-Toggle
- WCAG 2.1 AA — Screen-Reader-fähig, Tastatur-navigierbar
- Mobile-responsive
- Dark Mode (per Default)

## Installation

Keine. Datei `wissenshof_v1_1.html` im Browser öffnen — fertig.

Für Web-Hosting: Datei statisch ausliefern (GitHub Pages, Netlify, eigener Webserver). Beispiel mit Python:

```bash
python3 -m http.server 8080
# dann http://localhost:8080/wissenshof_v1_1.html
```

## Datenschutz

- Kein Backend, kein Tracking, keine Cookies
- Such-Anfragen gehen direkt vom Browser an die jeweilige API
- Favoriten und Spracheinstellung im Browser-LocalStorage
- Beim Aufruf werden die externen API-Server die Such-Begriffe und IP-Adresse sehen — das ist Standard für API-Anfragen, gilt für alle Such-Tools

## Anwendungs-Beispiele

| Suche | Was passiert |
|---|---|
| `Kant` | Klassiker (Gutendex), OA-Bücher (DOAB), Papers über Kant (OpenAlex/Crossref) |
| `Predictive Processing` | Aktuelle Forschung (OpenAlex), Preprints (arXiv), Reviews (Semantic Scholar) |
| `Cannabis depression` | Biomedizin (PubMed), Reviews (OpenAlex), DOIs (Crossref) |
| `Plessner Stufen Organischen` | Spezial-Werke (DOAB), Sekundärliteratur (OpenAlex) |
| `consciousness Tononi` | Theorien (OpenAlex), Datasets (Zenodo), Papers mit TLDRs (Semantic Scholar) |

## Technik

- Vanilla HTML/CSS/JavaScript — kein Build-Step, keine Dependencies
- Promise.allSettled für parallele Anfragen — eine fehlende API blockiert nicht
- Polite-Pool-Konvention für OpenAlex/Crossref (E-Mail als Parameter)
- Web-Standards: `<dialog>`, `<details>`, ARIA, Reduced-Motion
- ~45 KB minified-fähig, 100% offline-fähig nach erstem Laden (außer API-Suchen)

## Bekannte Limits

- **Open Library, BASE, OpenAIRE** — nicht eingebunden (kein CORS, brauchen Backend-Proxy)
- **Rate Limits** — OpenAlex 100k Credits/Tag, Crossref Polite-Pool; bei intensiver Nutzung API-Keys registrieren
- **Sprach-Filter** — APIs taggen unterschiedlich konsistent; Filter ist Fail-Open (Werke ohne Sprach-Tag werden gezeigt)

## Roadmap (offen, nicht versprochen)

- **Phase 2** (Werkstatt 8) — Zotero-Bridge, Hypothesis-Annotation, Backend-Proxy für weitere Quellen
- **Phase 3** — Knowledge-Graph, Synthese-Werkzeuge
- **Phase 4** — Multi-User-Plattform (institutions-Größe, Förderung erforderlich)

Siehe Werkstatt-6-Architektur-Spec für Details.

## Autor

**Thomas Schüller · Syntagma Forschung · Wien**
[ORCID 0009-0003-9799-6747](https://orcid.org/0009-0003-9799-6747)
forschung@tschueller.com

Privat finanziert · ohne institutionelle Affiliation

## Lizenz

Code: **CC BY 4.0** (zitieren bitte mit ORCID und Tool-Name)

Dieses Tool ist Such-Werkzeug, nicht Repository. Es speichert keine Inhalte der angefragten Quellen. Suchergebnisse unterliegen den Lizenzen der jeweiligen Quelle (pro Treffer angezeigt).

## Zitation

Wenn du dieses Tool in einer Veröffentlichung erwähnst:

> Schüller, T. · Syntagma Forschung · Wien (2026). *Wissenshof — Open-Access-Such-Werkzeug v1.1.1*. CC BY 4.0. ORCID: 0009-0003-9799-6747.

Siehe `CITATION.cff` für maschinenlesbare Form.

## Methodik

Wissenshof ist Teil eines breiteren Werkstatt-Ökosystems für transdisziplinäre Forschung. Es kombiniert:
- Open-Science-Methodik (peer-reviewed, OA-First)
- Strikte Quellen-Transparenz (jeder Treffer mit Quelle + Lizenz)
- Sprachenneutrale Suche (DE/EN/FR/ES/IT)
- Barrierefreiheit (WCAG 2.1 AA)

Werte-Vorreiterrolle: wer über Inklusion und Open Science forscht, muss es leben.

## Mitwirken

Tool ist OS-Releaseable, Pull Requests willkommen für:
- Weitere CORS-fähige OA-APIs
- Übersetzungen (DE/EN bereits da, FR/ES/IT erwünscht)
- WCAG-Verbesserungen
- Mobile-UX

Was nicht erwünscht:
- Tracking-Code, Analytics, Cookies
- Schichtwerk-Branding (Spurentrennung — Wissenshof ist Forschungsspur)
- Backend-Abhängigkeiten ohne klare Migrations-Story

---

*Werkstatt 7b · privat finanziert, ohne institutionelle Affiliation*
