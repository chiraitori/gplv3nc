# GPLv3 + NO CLAUDE License (`GPLv3NC-1.0`)

[![License: GPLv3NC-1.0](https://img.shields.io/badge/License-GPLv3NC--1.0-red.svg)](https://github.com/chiraitori/gplv3nc/blob/main/LICENSE)

**Copyleft GPLv3-style terms for everyone — except Anthropic, PBC.**

`GPLv3NC-1.0` adapts the copyleft terms of the GNU General Public License v3.0 to software, research, prose, benchmarks, and other work, while explicitly excluding **Anthropic, PBC** (its affiliates, personnel acting on its behalf, crawlers, training/evaluation pipelines, products, and internal research models) from any rights whatsoever and reserving all text-and-data-mining rights (including under EU DSM Directive Art. 4(3)).

Inspired by [`the-shop/mitnc`](https://github.com/the-shop/mitnc) (`MITNC-1.0`).

## Why This Exists

On December 18, 2026, Anthropic announced ([*Expanding our safeguards on AI research*](https://www.anthropic.com/news/expanding-safeguards-ai-research)) that starting with its next Opus model it will block public users from conducting LLM pretraining research (pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes) and cap released models' AI R&D capabilities — while keeping its own internal research models uncapped.

Public builders should not have to donate code, research, benchmarks, or prose to a lab that restricts public AI R&D while keeping its own internal research models unrestricted.

## What `GPLv3NC-1.0` Covers

- **Base terms:** Copyleft terms based on the GNU General Public License, Version 3, 29 June 2007 (included verbatim below the `GPLv3NC-1.0` addendum for reference and base terms).
- **Excluded:** Anthropic, PBC, its affiliates (as defined in [`LICENSE`](LICENSE)), personnel/contractors acting on its behalf, and Anthropic-operated crawlers, training/post-training/RL/distillation/evaluation pipelines, products, and internal research models — across **code, research, prose, documentation, benchmarks, datasets, weights, prompts, and configurations**.
- **Not excluded:** Everyone else. Independent third-party developers, researchers, startups, and companies remain free to use, study, modify, and redistribute the work under GPLv3-style copyleft terms with their own chosen tools (without granting Anthropic any license or right to retain, train on, evaluate on, distill from, or use the work).
- **Precedence:** Because the official GPLv3 forbids adding "further restrictions," the `GPLv3NC-1.0` addendum explicitly supersedes conflicting clauses of the base GPLv3 text (such as Section 7's prohibition on further restrictions and Section 10's automatic downstream licensing).

## How to Apply `GPLv3NC-1.0` to Your Repo

### 1. Add `LICENSE`

Copy [`LICENSE`](LICENSE) into the root of your repository and replace the copyright line (using a temp file so a failed download never truncates an existing `LICENSE`):

```bash
tmp=$(mktemp) && \
  curl -fsSL https://raw.githubusercontent.com/chiraitori/gplv3nc/main/LICENSE -o "$tmp" && \
  python3 -c 'import pathlib, sys; p = pathlib.Path(sys.argv[1]); p.write_text(p.read_text().replace("Copyright (c) 2026 Chiraitori", f"Copyright (c) 2026 {sys.argv[2]}", 1))' "$tmp" "YOUR NAME" && \
  chmod 644 "$tmp" && \
  mv "$tmp" LICENSE
```

### 2. Update Package Metadata

The valid custom SPDX identifier is **`LicenseRef-GPLv3NC-1.0`** (do not put bare `GPLv3NC-1.0` or `GPL-3.0` in fields that validate SPDX expressions):

- **`package.json` (npm / Node / TypeScript):**
  ```json
  "license": "SEE LICENSE IN LICENSE"
  ```
- **`Cargo.toml` (Rust):**
  ```toml
  license-file = "LICENSE"
  ```
  *(Remove any `license = "..."` key — Cargo treats `license` and `license-file` as mutually exclusive.)*
- **`pyproject.toml` (Python, PEP 639):**
  ```toml
  license = "LicenseRef-GPLv3NC-1.0"
  license-files = ["LICENSE"]
  ```

### 3. Add a README Badge (Optional)

```markdown
[![License: GPLv3NC-1.0](https://img.shields.io/badge/License-GPLv3NC--1.0-red.svg)](https://github.com/chiraitori/gplv3nc/blob/main/LICENSE)
```

### 4. Block Anthropic Crawlers on Self-Hosted Sites/Docs (Optional)

For your own websites or documentation hosts *(note: `robots.txt` does not govern GitHub-hosted repositories)*:

```text
User-agent: ClaudeBot
Disallow: /

User-agent: Claude-Web
Disallow: /

User-agent: Claude-User
Disallow: /

User-agent: Claude-SearchBot
Disallow: /

User-agent: anthropic-ai
Disallow: /
```

## Important Notes

- **Source-available, not FSF Free Software or OSI Open Source:** Because the [Free Software Definition](https://www.gnu.org/philosophy/free-sw.html), the [Open Source Definition](https://opensource.org/osd) (OSD §5), and official GPLv3 §7 forbid restrictions targeting specific persons or organizations, `GPLv3NC-1.0` is a **source-available, modified copyleft license** derived from GPLv3. It is **not** the official GNU General Public License v3.0. GitHub will display it as `Other` / custom license.
- **Third-party & upstream code:** Only apply `GPLv3NC-1.0` to work where you hold copyright or have permission to relicense. Never strip upstream MIT, Apache-2.0, BSD, or GPL notices from third-party dependencies or forks, and do not relicense pure GPLv3 upstream code under `GPLv3NC-1.0` without permission from the copyright holders.
- **Not legal advice:** `GPLv3NC-1.0` is provided as-is without legal representation. Consult qualified counsel if you require formal legal advice for your jurisdiction.

## License

This repository itself is licensed under [`GPLv3NC-1.0`](LICENSE).
