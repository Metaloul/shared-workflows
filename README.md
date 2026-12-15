# security-workflows

Workflow de sécurité partagé par les dépôts Metaloul.

## Ce qu'il lance

| Outil | Analyse |
|---|---|
| Syft | SBOM CycloneDX (envoyé ensuite à Dependency-Track par le VPS) |
| OSV-Scanner, Grype, Trivy | dépendances vulnérables ; Trivy aussi Dockerfile et IaC |
| Semgrep CE | code (règles `p/default`) |
| gitleaks | secrets dans l'historique (sur une PR : ses commits seulement, et la PR échoue) |
| OpenSSF Scorecard | bonnes pratiques du dépôt (hors PR) |

Dépôt privé : résultats dans le résumé du job, les artefacts `security-results` (30 jours) et l'issue
« 🔐 Rapport de sécurité automatique » (label `security-report`), mise à jour hors PR et fermée quand tout est propre.
Dépôt public : en plus, onglet Security (code scanning).

Les scanners sont installés à des versions épinglées (étape « Installer les scanners », sommes SHA-256 vérifiées),
pas par des actions tierces : le dépôt est privé, les dépôts appelants ne peuvent pas cloner ses scripts. Les actions utilisées sont épinglées par SHA.

## Utilisation dans un dépôt

`.github/workflows/security.yml` :

```yaml
name: security
on:
  pull_request:
  push:
    branches: [main]
  schedule:
    - cron: "17 4 * * 1"
  workflow_dispatch:
permissions:
  contents: read
jobs:
  security:
    uses: Metaloul/security-workflows/.github/workflows/security.yml@main
    permissions:
      contents: read
      issues: write
      security-events: write
      actions: read
      id-token: write
```

Ce dépôt est privé : il doit rester accessible aux workflows des autres dépôts du compte
(Settings → Actions → General → Access : « Accessible from repositories owned by the user »).
