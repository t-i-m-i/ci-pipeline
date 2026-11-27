# ci-pipeline

A local Jenkins server, configured as code, that builds, tests and "deploys" the
[book-graph](https://github.com/t-i-m-i/book-graph) project to `localhost`. Built to learn Jenkins and compare it with GitHub Actions.

## Run

Needs Docker. `book-graph` must be a git repo with at least one commit on a branch named `main`.

```sh
cd ../book-graph && git add -A && git commit -m "init" && git branch -M main   # once
cd ../ci-pipeline
docker compose up -d --build     # first start takes a few minutes (plugins)
```

1. Open http://localhost:8080 and log in with `admin` / `admin` (change it: `JENKINS_ADMIN_PASSWORD=... docker compose up -d`).
2. Open the **book-graph** job and click **Build with Parameters**.
3. Watch the stages in the Stage View. When it is green, open http://localhost:4001 (GraphiQL).
4. Commit a change in `book-graph` and wait up to a minute: Jenkins polls the repo and builds on its own.
5. Break a test on purpose and see the pipeline stop before the Deploy stage.

```sh
docker compose down        # stop (keeps job history)
docker compose down -v     # stop and wipe everything
docker rm -f book-graph    # remove the deployed app
```

## What is here

| File                       | What it is                                                                  |
| -------------------------- | --------------------------------------------------------------------------- |
| `jenkins/Dockerfile`       | Jenkins plus Node and the Docker CLI, so the pipeline can build and deploy  |
| `jenkins/plugins.txt`      | Plugins installed into the image                                            |
| `jenkins/casc.yaml`        | Configuration as Code: admin user and the `book-graph` job, no clicking     |
| `docker-compose.yml`       | Ports, volumes, the mounted Docker socket and the mounted repo              |
| `../book-graph/Jenkinsfile`| The pipeline itself (lives next to the code it builds, as in real projects) |
| `../book-graph/.github/workflows/ci.yml` | The same pipeline in GitHub Actions                           |
| `docs/jenkins-vs-github-actions.md` | What CI/CD is, what teams use Jenkins for, how it compares         |

## How the pieces fit

```
your machine
├── Docker daemon
│   ├── jenkins container ── reads ──> /repos/book-graph (your git repo, mounted read-only)
│   │        │ runs: npm ci, typecheck, tests, docker build
│   │        └──────── docker.sock ──> asks the host Docker to start...
│   └── book-graph container (localhost:4001)   <── "deployed" by the Deploy stage
```

The Jenkins container does not run the app. It asks your machine's Docker to start a sibling container.
That is why the socket is mounted, and why this setup is only for a local lab (anyone who controls Jenkins controls your Docker).

## Next steps (ideas)

- Add a Vercel deploy stage with a token stored as a Jenkins credential (`credentials-binding` is already installed).
- Replace polling with a GitHub webhook (needs a tunnel such as ngrok).
- Move the stages into a `docker` agent so the build tools are versioned by the pipeline, not by the Jenkins image.
