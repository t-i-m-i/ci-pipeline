# CI/CD, Jenkins and GitHub Actions

## What CI/CD means for a Node/React project

- **CI (continuous integration):** on every push, a machine other than yours installs dependencies from
  scratch and runs the checks: lint, typecheck, unit tests, build. It answers "does this still work on a clean machine?"
- **CD (continuous delivery/deployment):** if CI is green, package the app (a static `dist/` folder, a Docker image)
  and put it somewhere: Vercel, a server, a container registry, Kubernetes.

Typical pipeline for a Node backend or React app:

```
checkout -> npm ci -> lint + typecheck + test (parallel) -> build -> package (docker image / dist) -> deploy -> smoke test
```

Other jobs people run in Jenkins: nightly builds, dependency audits (`npm audit`), end-to-end tests (Playwright),
database migrations before a deploy, promoting a build from staging to production with a manual approval.

## Jenkins in one page

| Term              | Meaning                                                                                   |
| ----------------- | ----------------------------------------------------------------------------------------- |
| Controller        | The Jenkins server: UI, scheduling, job history                                           |
| Agent / node      | A machine (or container) that actually runs the steps. Here: the controller itself        |
| Job               | One thing Jenkins runs. Ours is a *Pipeline* job                                          |
| Jenkinsfile       | The pipeline as code (Groovy-based DSL), stored in the repo                               |
| Stage / step      | Stage = named phase shown in the UI. Step = one action inside it (`sh`, `junit`, `echo`)  |
| Plugin            | How Jenkins gets features (Git, JUnit, Docker, Slack...). Hundreds exist                  |
| Credentials       | Secrets (tokens, SSH keys) stored in Jenkins and injected into builds without printing    |
| Workspace         | The folder where one build checks out and builds the code                                 |
| Trigger           | What starts a build: a push (webhook), polling, a schedule, a button                      |
| Configuration as Code (JCasC) | The server's own configuration in YAML, so it can be rebuilt from scratch      |

## Jenkins vs GitHub Actions

| Topic              | Jenkins                                           | GitHub Actions                                    |
| ------------------ | ------------------------------------------------- | ------------------------------------------------- |
| Hosting            | You run and patch the server                      | GitHub runs it (you can add self-hosted runners)  |
| Config file        | `Jenkinsfile` (Groovy DSL)                        | `.github/workflows/*.yml` (YAML)                  |
| Reuse              | Plugins and shared libraries                      | Marketplace "actions" (`uses: actions/checkout`)  |
| Triggers           | Webhook, polling, cron, manual                    | Events: push, pull_request, schedule, manual      |
| Parallel work      | `parallel { }` stages                             | Jobs run in parallel by default, `needs:` orders them |
| Secrets            | Jenkins credentials store                         | Repository/organisation secrets                   |
| Source hosts       | Anything with git (GitHub, GitLab, Bitbucket, local) | GitHub only                                    |
| Cost               | Free software, you pay for the machines and the upkeep | Free minutes, then pay per minute            |
| Strength           | Full control, custom machines, air-gapped networks, huge legacy base | Zero setup, tight GitHub integration |
| Weakness           | Maintenance (upgrades, plugin conflicts, security)| Less control, tied to GitHub                      |

**They overlap almost completely.** Both run a recipe of steps on a machine when something happens in git.
For a new project hosted on GitHub, Actions is usually the default. Jenkins is common in companies that
already have it, need on-premise builds, or build for many different platforms.

## Same pipeline, two syntaxes

| Idea            | `Jenkinsfile`                                   | `ci.yml`                                              |
| --------------- | ----------------------------------------------- | ----------------------------------------------------- |
| Pick a machine  | `agent any`                                     | `runs-on: ubuntu-latest`                              |
| Get the code    | automatic checkout                              | `uses: actions/checkout@v7`                           |
| Run a command   | `sh 'npm ci'`                                   | `run: npm ci`                                         |
| Parallel        | `parallel { stage(...) stage(...) }`            | two steps/jobs without `needs`                        |
| Order           | stages run top to bottom                        | `needs: verify`                                       |
| Always do this  | `post { always { junit ... } }`                 | `if: always()`                                        |
| Manual switch   | `parameters { booleanParam(...) }`              | `workflow_dispatch` inputs                            |
| Deploy          | `Deploy` stage (docker run on this machine)     | omitted: GitHub's runners are disposable, nothing to deploy to |
