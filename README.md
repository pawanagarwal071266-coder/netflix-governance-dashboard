# Netflix Governance Intelligence — Analytical Dashboard v3

This version is designed as an analytical dashboard rather than a presentation website.

## Publish
1. Open your existing GitHub repository.
2. Open `index.html` and choose Edit (pencil).
3. Replace the complete file contents with this `index.html`.
4. Commit directly to `main`.
5. Wait for GitHub Pages to deploy, then hard-refresh the site (Ctrl+F5).

## Interactions
- Sidebar navigation switches analytical pages.
- Overview chart clicks navigate to the relevant theme.
- Board composition chart clicks navigate to Board analysis and show interpretation.
- Committee bars are clickable and update the committee explanation.
- ESG emissions selector switches between total emissions trend and 2025 scope breakdown.
- Evidence explorer supports text search and classification filters; select a row to inspect context.
- Ethics table rows are selectable and explain the disclosure status.

## Data integrity
- Board size/composition: 2026 proxy-date snapshot.
- Board and committee meeting activity: calendar year 2025.
- CEO compensation and pay ratios: 2025 proxy disclosures.
- ICFR: 2025 Form 10-K.
- ESG metrics: 2025 ESG report.
- NPD means not publicly disclosed in the reviewed source set, not zero.
- The theme chart counts are navigation/index counts for the dashboard's curated evidence categories, not a disclosure completeness score.
- No risk heatmap, incident counts or closure rates are fabricated.
- Chart.js and Google Fonts use CDNs and require an internet connection.
