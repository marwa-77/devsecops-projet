# Chaîne CI/CD sécurisée (DevSecOps) – PFA CIR 2026-2027

Application de démonstration : **OWASP Juice Shop** (volontairement vulnérable), conteneurisée avec le Dockerfile du projet.
Orchestrateur : **GitHub Actions**. Registre : **GitHub Container Registry (GHCR)**.

## Schéma de la chaîne

```mermaid
flowchart LR
 A[Commit / Pull request] --> B[CI : build + lint]
 B --> C[Gitleaks + Semgrep + Trivy fs]
 C --> D[Build image + Trivy + SBOM + Cosign]
 D --> E[Staging Docker Compose]
 E --> F[DAST OWASP ZAP]
 C --> G{Quality gate}
 G -- OK --> H[Livraison autorisée]
 G -- KO --> I[Blocage + notification]
```

## Workflows (`.github/workflows/`)

| Fichier | Contenu | Mode |
|---|---|---|
| `ci.yml` | npm ci, lint, build de l'image | – |
| `security.yml` | Gitleaks (secrets), Semgrep (SAST), Trivy fs (SCA) | Gitleaks et Trivy **bloquants**, Semgrep en audit |
| `container.yml` | Hadolint, Checkov, build, Trivy image, SBOM CycloneDX, push GHCR, signature Cosign keyless | Audit |
| `dast.yml` | Staging Docker Compose + OWASP ZAP baseline | Audit (`-I`) |

## Quality gates

- **Gitleaks** : `--exit-code 1` avec `.gitleaks-baseline.json` (223 résultats connus de Juice Shop acceptés). Un nouveau secret bloque.
- **Trivy** : `--severity CRITICAL --exit-code 1` avec `.trivyignore` (10 identifiants connus). Une nouvelle vulnérabilité critique bloque.

## Guide développeur

1. Pousser sur `main`/`master` ou ouvrir une pull request : CI et Security se lancent.
2. Pipeline rouge sur **Gitleaks** : retirer le secret, le **révoquer et le renouveler**.
3. Pipeline rouge sur **Trivy** : mettre à jour la dépendance ; sinon ajouter l'identifiant à `.trivyignore` avec un motif, en pull request.
4. Rapports : onglet **Actions**, section **Artifacts** du run (ou `gh run download ID --dir rapports`).

```powershell
gh run list --workflow=security.yml --limit 3
gh run watch ID
gh run download ID --dir rapports
gh run view ID --log-failed
```

## Sécurité de la chaîne

Permissions `permissions:` minimales par workflow, signature Cosign sans clé statique (OIDC), ruleset `protect-master` (suppression et force push interdits), Dependabot alerts et security updates, push protection.

## Limites connues

Pas de Kubernetes/Helm/Argo CD, Terraform/Ansible, Vault, DefectDojo/Grafana, ni de pin des actions par digest ; revue par pull request non imposée (projet à petite équipe). Voir le rapport, chapitre « Limites et perspectives ».
