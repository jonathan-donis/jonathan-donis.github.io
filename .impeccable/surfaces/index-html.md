---
version: 1
slug: "index-html"
primary_target: "index.html"
related_targets: []
---

# Surface: index.html (interactive résumé)

Mode: Experience. Audience: internship recruiters and entry-level cybersecurity hiring managers skimming from the résumé PDF or LinkedIn. Job: see the security focus and real project work in seconds, then open the PDF or email. Must keep: clickable skills map (area filter + jump to project), photo, résumé PDF link, all current factual text. Code-led (no image generation).

## Direction contract

THESIS: The résumé is a coverage layer on an ATT&CK-Navigator-style matrix: skill areas are tactics, the techniques he actually used are cells, each cell keyed to the class projects that used it. Refuses the hero-plus-card-grid portfolio and the dark neon hacker terminal.

OWN-WORLD: White analyst grid, ink #14181c headers, hairline grey cell borders, crimson heat scale (pale #f6d3cf = 1 project, deep #b3262e = 2) with a single teal #0b7a7e selection outline. Schibsted Grotesk throughout; JetBrains Mono only for IDs and counts. Square photo in a hairline frame; buttons are flat rectangular toolbar controls.

STORY: Visitor reads name, role, and that this is a security-minded IT student; scans the matrix, clicks a tactic column or technique cell, sees which projects light; jumps to the project ledger; opens the PDF or emails.

FIRST VIEWPORT: Toolbar strip (name tab left, Résumé PDF / Email / LinkedIn right). Header row: photo + name at display scale + role + lead, with résumé PDF as the primary action. Then the four-column matrix full width as the dominant element, with a layer readout line (selection + project IDs) and legend above it.

FORM: Grounded candidate 1 of 7 (MITRE ATT&CK Navigator heatmap), chosen as IMPECCABLE'S PICK. seed:8bd57a3f20adb6a8

FINISH: unreviewed and undocumented is unfinished; this build ends with the finish review, the verdict, DESIGN.md, and every shipping raster carrying its provenance

Signature interaction: select a tactic or technique; matching cells keep heat with a teal outline, the rest wash out, readout lists project IDs, project rows below highlight. Motion: on load the heat layer washes into the cells left-to-right once.
