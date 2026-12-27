# Pirou · Probus · Prous · Prouz · Prouse · Sprouse Research Archive

**Live Site:** https://jasonsprouse.github.io/Pirou-Probus-Prouz-Sprouse-Research-Archive/

An ocularly audited primary-source digital monograph and interactive archival apparatus examining the cross-shire co-attestation networks of **Normandy (`de Pirou`, `de la Haye`)**, **Devon (`Probus`, `le Pruz`, `le Prouz`)**, **Somerset (`Chedzoy`, `Montagu`, `Brewer`)**, and **early-modern Exeter → Maryland (`Prouze`, `Prouse`, `Sprouse`)** — preserving exact manuscript orthography and strictly excluding crowd-sourced genealogy trees.

## Canonical Source Directory

All published portal documents, visualizers, plates, and geospatial datasets live in a single canonical static directory:

- **[`research/cross_shire_coattestation_study_2026/`](./research/cross_shire_coattestation_study_2026/)** (`index.html`, Markdown corpus, 7 interactive HTML visualizers, `bonus_plates/`, and Heritage Atlas **KML v3.0.3**).

### Core Contents
- **Tier 1 · Primary Monograph (`1056–1355`, `91/100 · A`):** 42 ocularly audited primary records (*TNA*, *RRAN*, *CDF*, *Red Book*, Pipe Rolls, *Book of Fees*) + 9 explicit negative controls.
- **Regal & Ducal Corpus (`c. 1015–1398`, `95.2/100 · A+`):** 17 authentic Crown/Ducal strata + 1 forgery caution (`RRAN III:326`).
- **Master Probate, Charter & Lineage Report (`W-01`–`W-26`):** Includes ocularly verified TNA `PROB 11` wills (`PROB 11/110/359`, etc.), Maryland `Libr B pp. 46–49` (`Edward Cotton` `8/8` unmerged from `Edward Cottam`), and *HMC Vol. 73* Exeter records (`1615`, `1622`).
- **Tier 2B · Interpretive Bonus Reads (`≤ 996–1880`, walled off from Tier 1):**
  - **Bonus Read I (`Ed. 2.1`, `84/100 · B+`):** *The Eye of Providence: Ducal, Geopolitical & Transatlantic Synthesis*.
  - **Bonus Read II (`68/100 · C+`):** *Esoteric Statecraft, Guild Transmission, Wycombe Valley Topographical Control & Transatlantic Kinship Networks*.
- **Figure 7 — Heritage Atlas KML v3.0.3:** `221` indexed property pins · `184` sites · `35` migration arcs · CSV & JSON indexes (with pinpoint `Prouse's Point` St. Michaels coordinates `38.7818° N, 76.2485° W`).
- **Updated GEDCOM 5.5.1 Export ([`Sprouse-Prous-Prouse-Prouz-Pirou.ged`](./research/cross_shire_coattestation_study_2026/Sprouse-Prous-Prouse-Prouz-Pirou.ged)):** `513` individuals · `243` families · `2,899` sources — Chedzoy `de Pirou` chain & misplaced Gen VI Walter removed; `Emma de Normandie` (daughter of Duke Richard II & Judith of Brittany) moved from Ranulf up to `0a. Turstin Haldup`; full Devon `Probus / de Gedelega / le Prouz` chronological working profile (`6a. Ricardus probus` → `9c. Ricardus de Geddelega` → `12. Walterus Probus` → `11. Sir William I` → `13–17`) and the `1086–1355` Berry Pomeroy working hypothesis added with exact manuscript orthography.

## Deployment

Pushing to `main` triggers [`.github/workflows/nextjs.yml`](./.github/workflows/nextjs.yml), which deploys `research/cross_shire_coattestation_study_2026/` directly as a zero-build static site to GitHub Pages at the repository root `/` (while also publishing the legacy `/pirou-probus-prous-prouz-prouse-sprouse/` subpath and redirecting `/monograph/` to `/` so existing citations and bookmarks continue to resolve).

## Legacy Site History

The earlier Next.js *Sprouse-Prouse Commercial History* landing page was retired after commit `03ca7c1` in favor of this primary-audited research archive and remains accessible in Git history if ever needed.
