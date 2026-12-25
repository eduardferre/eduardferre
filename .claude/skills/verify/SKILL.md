---
name: verify
description: Verify the GitHub profile README (links, rendering, consistency) before any push or PR.
---

# Verify

There is no build. Run all steps; do not push or open a PR while one fails.

1. Check every URL in `README.md` answers, including badge and card images:
   ```bash
   grep -oE 'https://[^") >]+' README.md | sort -u | while read -r u; do echo "$(curl -sL -o /dev/null -m 20 -w '%{http_code}' "$u") $u"; done
   ```
   LinkedIn (999) and DOI publishers (403) may block scripts: open those in a browser instead of treating them as broken.
2. Render the Markdown and look at it: no broken HTML, images or lists.
3. Role, employer, bio, experience, education and publications match `eduardferre/portfolio-eduardferre` (`src/i18n/ui.ts`, `src/data/`).
4. No client names (NDA).

Report what you checked and what passed or failed, including anything you could not check.
