<img src="assets/icon.svg" width="64" height="64" alt="">

# Denes Jardany Non-Commercial Source-Available License (`DJ-NCSA`)

**Current Version:** `v1.0.0` (Effective `2026-12-04`)  
**Licensor / Copyright Holder:** Denes Jardany (`denes.jardany@gmail.com`)

This repository is the **canonical home** of the **DJ-NCSA** license. Other repositories maintained by Denes Jardany link directly into this repository (pinned to a tagged version) so that license terms, revision history, and covered repositories are tracked in one place.

- **Full Legal Text:** [LICENSE](LICENSE)
- **Version History:** [CHANGELOG.md](CHANGELOG.md)
- **Tracked Repositories:** [REPOSITORIES.md](REPOSITORIES.md)
- **Repo Stub Template:** [templates/REPO_LICENSE.txt](templates/REPO_LICENSE.txt)

---

## Terms at a Glance

> *This table is a convenience summary only. The full, binding terms are in [LICENSE](LICENSE).*

| Category | Summary |
| :--- | :--- |
| **Permitted** | View, download, compile, run, modify, and share forks/derivatives for **personal, academic, research, or non-profit educational use** (Non-Commercial Use). Includes a limited non-commercial patent grant. |
| **Conditions** | Retain all notices; credit **Denes Jardany** with clickable links to both the source repo and this canonical license repo; license all distributed modifications/forks under **DJ-NCSA v1.0.0** with full source code (**share-alike**); mark modified files with date & summary of changes. |
| **Prohibited** | **Commercial use** without a separate written license; **redistributing or re-uploading unmodified copies** as standalone repos, packages, or products; removing notices or sublicensing under other terms; unauthorized trademark/endorsement use; patent litigation (triggers automatic termination). |
| **Disclaimers** | Provided **"AS IS"** with **no warranty**, **no support/maintenance obligation**, and **full limitation of liability**. |

> **Note:** Custom licenses should be reviewed by qualified legal counsel if you require jurisdiction-specific enforceability guarantees.

---

## How to Link Another Repository to This License

Once this repository is hosted (for example on GitHub or GitLab) and tagged (e.g., `v1.0.0`), follow these three steps for each project you want to cover:

### 1. Add a `LICENSE` file to the target repository

Copy [templates/REPO_LICENSE.txt](templates/REPO_LICENSE.txt) into the root of your other repository as `LICENSE`, and fill in the placeholders (`<COPYRIGHT_YEARS>`, `<REPO_NAME>`, and `<REPO_URL>`).

Pinning the URL to a specific release tag (e.g., `/blob/v1.0.0/LICENSE`) ensures existing repositories are never silently altered when future versions of the license are published.

### 2. Add a License section to the target repository's `README.md`

```markdown
## License

This project is licensed under the **Denes Jardany Non-Commercial Source-Available License (`DJ-NCSA v1.0.0`)** — see the [LICENSE](LICENSE) file and the [canonical license repository](https://github.com/denesjardany-coder/license/blob/v1.0.0/LICENSE) for full terms.

- Free for personal, academic, research, and non-profit educational use (with attribution & share-alike).
- Commercial use requires a separate written license from [Denes Jardany](mailto:denes.jardany@gmail.com).
```

Optional Markdown badge:

```markdown
[![License: DJ-NCSA v1.0.0](https://img.shields.io/badge/License-DJ--NCSA%20v1.0.0-blue.svg)](https://github.com/denesjardany-coder/license/blob/v1.0.0/LICENSE)
```

### 3. Register the repository here

Add a row to [REPOSITORIES.md](REPOSITORIES.md) with the repository name, URL, pinned license version (`DJ-NCSA v1.0.0`), and effective date so every covered repo stays tracked in one place.

---

## Release & Tagging Workflow (for Maintainer)

Whenever you publish or update this license:

1. Update [LICENSE](LICENSE) and record the changes in [CHANGELOG.md](CHANGELOG.md).
2. Commit the changes and create an annotated version tag:
   ```bash
   git tag -a v1.0.0 -m "DJ-NCSA License v1.0.0"
   git push origin master --tags
   ```
3. Only update a linked repository's `LICENSE` file and [REPOSITORIES.md](REPOSITORIES.md) row when you intentionally want that repository to adopt a newer version.
