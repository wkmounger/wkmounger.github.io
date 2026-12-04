# Dr. Mounger Dashboard: how it works

Whitney Norris-Mounger's academic portfolio (dashboard) and P&T record.

## Where things live
- **Live dashboard (Claude page, updated by Claude):** https://claude.ai/artifact/4zVFfeet65isk83CPFr7vc
  (artifact slug 205238e9-e158-4950-addf-9cf636463e05).
- **Short address people use:** https://wkmounger.github.io. The repo holds only a one-time forwarding
  index.html that redirects to the Claude page. Never ask Whitney to upload dashboard files again.
- GitHub is NOT linked to Claude (custom connector to api.githubcopilot.com/mcp fails). Don't raise it again unless she does.
- **Data (source of truth):** the `dashboard/data/*.yaml` files in this project.
- **Code:** `dashboard/scripts/build.py` (builds the page and P&T tables),
  `dashboard/scripts/update_from_sources.py` (pulls OpenAlex/ORCID/NIH RePORTER; needs open internet),
  `dashboard/templates/dashboard.html.j2` (page layout).
- **Email inbox for updates:** whitneykmounger@gmail.com. Whitney forwards P&T-related emails from wnorris2@uams.edu.
  Processed emails get the Gmail label "Dashboard ✓" and are then moved to Trash.

## To update (any chat in this project)
1. Copy the project files into a working folder with this layout:
   `data/`, `scripts/`, `templates/` (drop the `dashboard/` prefix).
2. Edit the YAML in `data/` (only after Whitney confirms the change).
3. `pip install --break-system-packages qrcode jinja2 pyyaml` then `python scripts/build.py`.
4. Republish `site/index.html` to the artifact slug above (publish_files, as "index.html"). PUBLIC_URL stays
   https://wkmounger.github.io so the QR code uses the short address.
5. Save any changed YAML back to this project.

## Whitney's standing decisions
- Lay out options and ask; don't make design or content decisions for her.
- Pending and planned grants are separate categories (never combined).
- Tenure clock / criteria / "since appointment" tags stay hidden on the public page (SHOW_TENURE = False);
  keep the code for a future private annual-review page.
- Header style A (clean letterhead), UAMS red #9d2235. First-author work highlighted in red.
- No Google Scholar numbers (can't be read automatically). Citations/h-index box shows only when real data exists.
- Footer credits Claude (Anthropic) for helping build the dashboard and data system.
- Friday-morning check-in email from whitneykmounger@gmail.com to wnorris2@uams.edu (to be set up).
