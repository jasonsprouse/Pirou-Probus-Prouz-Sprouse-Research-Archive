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
- **VIII. Berry Pomeroy–`Probus` Cartulary & `Dunneworth'` Audit (`1086–1242`):** Independent primary-source audit ([`pomeroy_probus_cartulary_dunneworth_audit_report.md`](./research/cross_shire_coattestation_study_2026/pomeroy_probus_cartulary_dunneworth_audit_report.md)) of St. Mary du Val, Torre Abbey (`TNA E 164/19` / `IE TCD MS 524`), Totnes Priory, Exeter Cathedral `D&C` / *EEA* XI–XII (surfacing **`1231–1236` `DEEDS 03150242` `Willelmo Probo` under Bp. William Briwere**), and `1086–1242` `Dunneworth'` tenure, paired with [`pomeroy_probus_maternal_kinship_hypothesis.md`](./research/cross_shire_coattestation_study_2026/pomeroy_probus_maternal_kinship_hypothesis.md) and [`probus_descent_options.md`](./research/cross_shire_coattestation_study_2026/probus_descent_options.md).
- **Updated GEDCOM 5.5.1 Export ([`Sprouse-Prous-Prouse-Prouz-Pirou.ged`](./research/cross_shire_coattestation_study_2026/Sprouse-Prous-Prouse-Prouz-Pirou.ged)):** `516` individuals · `244` families · `2,900` sources — Chedzoy `de Pirou` chain & misplaced Gen VI Walter removed; `Emma de Normandie` (daughter of Duke Richard II & Judith of Brittany) moved from Ranulf up to `0a. Turstin Haldup`; separated three medieval `Walter` generations (`12. Walterus` `1210–12`, `12b. Walter le Pruz` `1255–76`, `12c. Walter Prus` `1284`); synced `1231–36` Crediton discovery & symmetric primary-source demotions across the Devon `Probus` (`6a`–`16a`) and Berry Pomeroy working profile.

## Deployment

Pushing to `main` triggers [`.github/workflows/nextjs.yml`](./.github/workflows/nextjs.yml), which deploys `research/cross_shire_coattestation_study_2026/` directly as a zero-build static site to GitHub Pages at the repository root `/` (while also publishing the legacy `/pirou-probus-prous-prouz-prouse-sprouse/` subpath and redirecting `/monograph/` to `/` so existing citations and bookmarks continue to resolve).

## Legacy Site History

The earlier Next.js *Sprouse-Prouse Commercial History* landing page was retired after commit `03ca7c1` in favor of this primary-audited research archive and remains accessible in Git history if ever needed.
