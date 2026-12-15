# shared-workflows

Workflows partagés par les dépôts Metaloul :

- `security.yml` : scans de sécurité, et tri des résultats par Claude chaque semaine ;
- `claude.yml` : automatisations Claude Code (`@claude`, issue → PR, review des PR, retours de review).

## claude.yml

| Déclencheur | Ce que fait Claude |
|---|---|
| `@claude` dans une issue, un commentaire, une review ou un commentaire de ligne (accès en écriture requis) | répond, ou implémente et ouvre une PR |
| issue ouverte par Metaloul (sans label `autopilot:skip`) | plan relu par un sous-agent, implémentation, PR `claude/issue-N-…` |
| PR ouverte (hors `claude/*`), y compris Dependabot et Renovate | review : commentaires de ligne et synthèse, sans rien modifier |
| review « Request changes » de Metaloul sur une PR `claude/*` | applique les retours et pousse |

Quand Claude a besoin d'une réponse, il poste un commentaire `<!-- claude-question -->` avec un formulaire JSON et le label
`claude:question` ; le bot Discord l'envoie en MP et republie la réponse en `@claude … <!-- claude-answer -->`.

Secret requis dans chaque dépôt : `CLAUDE_CODE_OAUTH_TOKEN` (`claude setup-token`), aussi en secret Dependabot pour
la review des PR Dependabot.

## security.yml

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
    uses: Metaloul/shared-workflows/.github/workflows/security.yml@main
    permissions:
      contents: read
      issues: write
      security-events: write
      actions: read
      id-token: write
```

Ce dépôt est privé : il doit rester accessible aux workflows des autres dépôts du compte
(Settings → Actions → General → Access : « Accessible from repositories owned by the user »).

## Runner

Les jobs tournent sur le runner du VPS (runners éphémères, un conteneur par job, dispatcher `~/core/gha-runner`)
quand le dépôt est privé et que sa variable Actions `CI_RUNNER` vaut `vps` ; sinon sur `ubuntu-latest`.
Scorecard reste sur `ubuntu-latest` (action Docker). Pour revenir aux runners GitHub : supprimer la variable.
