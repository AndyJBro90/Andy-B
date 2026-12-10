# DSG EVOLVE — Digital Transformation Racecourse

A public-facing, responsive, interactive visual overview of Danny Sullivan Group's digital transformation journey.

## Website
The site is a single-page experience with eight digital workstream lanes. Each lane has a clickable detail panel describing the workstream, broad current stage, next focus and intended target state. Filters show delivery underway, assessment and starting-stall workstreams.

Runner positions represent broad delivery stages, not audited percentage-complete figures. Owners, exact completion measures and dates are deliberately omitted until verified.

## Update the public view
Edit the `data` array in `index.html`:
- `stage`: `progress`, `assess`, or `idea`
- `pos`: visual lane position, used as a stage marker rather than a completion percentage
- `summary`, `projects`, `next`, and `target`: public-facing descriptions

Commit the update to the `master` branch. The GitHub Actions workflow will deploy the updated site.

## Publishing
The repository is public. GitHub Pages must be enabled for this repository with **Settings → Pages → Build and deployment → Source: GitHub Actions**. The workflow in `.github/workflows/pages.yml` then builds and deploys the static site.

Only put information approved for public viewing in this repository. Keep detailed owners, internal delivery notes, financial information and sensitive supplier/system information in the private management tracker.
