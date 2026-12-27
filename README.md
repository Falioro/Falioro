# Falioro

[![GitHub](https://img.shields.io/badge/GitHub-Falioro-181717?style=flat&logo=github)](https://github.com/Falioro)
[![Focus](https://img.shields.io/badge/focus-3DS%20RE%20%26%20Tooling-blue?style=flat)](#featured-repositories)
[![Python](https://img.shields.io/badge/Python-3.10%2B%20stdlib-3776AB?style=flat&logo=python&logoColor=white)](#stack--tools)

> **Language:** English | [Français](#version-française)

Reverse-engineering documentation, reproducible **Python 3.10+ (stdlib only)** tooling, and modding research focused on **Nintendo 3DS / Level-5** titles — plus reusable repository-hygiene automation.

Every published technical claim cites an exact **file offset** or **`.code`/RAM address**. Anything unproven is marked `[to confirm]`.

---

## Featured Repositories

| Repository | Domain | Description | Status |
| :--- | :--- | :--- | :---: |
| [**ykw1-re-data-map**](https://github.com/Falioro/ykw1-re-data-map) | Yo-kai Watch 1 (EU `CTR-P-AYWP`) | Containers, `ARC0`/`yw1_a.fa`, `.cfg.bin`, `XQ32`, save format, PRNGs, combat & stat formulas, RAM map, catalogs (22 doc pages) | ✅ Active |
| [**ykw2-re-data-map**](https://github.com/Falioro/ykw2-re-data-map) | Yo-kai Watch 2: Psychic Specters (EU `CTR-P-BYSP`) | Technical data map (`.code` `0x761000` B), T2b tables, `XQ32`, save crypto, PRNGs, Crank-a-kai, combat/AI formulas, Blasters | ✅ Active |
| [**ykw3-re-data-map**](https://github.com/Falioro/ykw3-re-data-map) | Yo-kai Watch 3 (EU `CTR-P-ALZP`) | Technical data map (`.code` `0x828000` B), `yw_a.fa`, `AES-128-CCM` save crypto, 3×3 battle grid, Busters T, catalogs | ✅ Active |
| [**ykw-kaizo**](https://github.com/Falioro/ykw-kaizo) | YKW1 Modding / LayeredFS | Hardcore/Kaizo mod & constant-size patcher (`yw1_a.fa` + `exefs/code.ips`) with GUI & CLI, built on `ykw1-re-data-map` | ✅ v1.0 |
| [**github-project-blueprint**](https://github.com/Falioro/github-project-blueprint) | Dev Tooling / Agent Skills | Portable `SKILL.md` to initialize, audit (`--doctor`), harden, and release GitHub repos across IDEs/agents | ✅ Active |

---

## Stack & Tools

**Languages**
![Python](https://img.shields.io/badge/Python_3.10%2B-3776AB?style=flat&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black)
![ARM32](https://img.shields.io/badge/ARM32%20%2F%20ARMv6K-0091BD?style=flat&logo=arm&logoColor=white)

**Reverse Engineering**
![Ghidra](https://img.shields.io/badge/Ghidra-E04E39?style=flat)
![Rizin](https://img.shields.io/badge/Rizin-2D2D2D?style=flat)
![Azahar + GDB](https://img.shields.io/badge/Azahar%20%2B%20GDB-4E9A06?style=flat)
![REA](https://img.shields.io/badge/REA-MCP-6E40C9?style=flat)

**Formats & Ecosystem**
![Nintendo 3DS](https://img.shields.io/badge/Nintendo%203DS-NCSD%20%2F%20NCCH%20%2F%20RomFS-E60012?style=flat)
![Level-5](https://img.shields.io/badge/Level--5-ARC0%20%2F%20T2b%20%2F%20XQ32%20%2F%20XPCK-1F6FEB?style=flat)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI-2088FF?style=flat&logo=githubactions&logoColor=white)

---

## Methodology & Hygiene

- **Evidence first:** exact file offsets, `.code`/RAM addresses, and standalone verification scripts.
- **Zero dependencies by default:** CLI tools target Python 3.10+ standard library whenever possible.
- **Clean repositories:** no ROMs, `.code` binaries, extracted game assets, saves, or encryption keys are ever committed.

## Contact

For questions, corrections, or technical discussion, please open an **Issue** or **Discussion** on the relevant repository.

---

<details id="version-française">
<summary><strong>Version française</strong></summary>

### À propos

Documentation de rétro-ingénierie, outils **Python 3.10+ (bibliothèque standard uniquement)** reproductibles et modding ciblant les jeux **Nintendo 3DS / Level-5** — ainsi que de l'outillage réutilisable pour structurer et maintenir des dépôts GitHub.

Chaque affirmation technique publiée cite son **offset fichier** ou son **adresse `.code`/RAM** exacte. Tout ce qui n'est pas encore prouvé est marqué `[à confirmer]`.

### Dépôts mis en avant

| Dépôt | Domaine | Description | Statut |
| :--- | :--- | :--- | :---: |
| [**ykw1-re-data-map**](https://github.com/Falioro/ykw1-re-data-map) | Yo-kai Watch 1 (EU `CTR-P-AYWP`) | Conteneurs, `ARC0`/`yw1_a.fa`, `.cfg.bin`, `XQ32`, sauvegarde, PRNGs, formules de combat/stats, carte RAM, catalogues (22 pages) | ✅ Actif |
| [**ykw2-re-data-map**](https://github.com/Falioro/ykw2-re-data-map) | Yo-kai Watch 2 : Spectres Psychiques (EU `CTR-P-BYSP`) | Carte de données technique (`.code` `0x761000` o), tables T2b, `XQ32`, crypto sauvegarde, PRNGs, Bingo-kai, formules combat/IA, Blasters | ✅ Actif |
| [**ykw3-re-data-map**](https://github.com/Falioro/ykw3-re-data-map) | Yo-kai Watch 3 (EU `CTR-P-ALZP`) | Carte de données technique (`.code` `0x828000` o), `yw_a.fa`, crypto sauvegarde `AES-128-CCM`, grille 3×3, Busters T, catalogues | ✅ Actif |
| [**ykw-kaizo**](https://github.com/Falioro/ykw-kaizo) | Modding YKW1 / LayeredFS | Mod Hardcore/Kaizo et patcher à taille constante (`yw1_a.fa` + `exefs/code.ips`) avec GUI & CLI, basé sur `ykw1-re-data-map` | ✅ v1.0 |
| [**github-project-blueprint**](https://github.com/Falioro/github-project-blueprint) | Outillage Dev / Agent Skills | `SKILL.md` portable pour initialiser, auditer (`--doctor`), durcir et publier des dépôts GitHub sur plusieurs IDE/agents | ✅ Actif |

### Principes

- **Preuves avant tout :** offsets fichiers, adresses `.code`/RAM et scripts de vérification autonomes.
- **Zéro dépendance externe :** outils CLI en Python 3.10+ stdlib autant que possible.
- **Hygiène légale :** aucune ROM, aucun binaire `.code`, aucun asset extrait, aucune sauvegarde ni clé de chiffrement dans les dépôts.

### Contact

Pour toute question, correction ou discussion technique, ouvrez une **Issue** ou une **Discussion** sur le dépôt concerné.

</details>
