# experiment-java

Fault-injection test target for the bachelor's thesis **"CI/CD Pipeline Resilience Research."** Contains the containerized Spring Boot application and the equivalent pipeline configurations (GitHub Actions, GitLab CI, Jenkins) used to compare recovery behavior across all three CI systems.

Companion repo: [`experiment-flask`](https://github.com/k6gnn/experiment-flask) — the ML-based failure-detection component.

## Structure

- `src/` — Spring Boot application used as the deployment target for every fault-injection run
- `.github/workflows/` — GitHub Actions pipeline
- `.gitlab-ci.yml` — GitLab CI pipeline
- `Jenkinsfile` — Jenkins pipeline (run in Docker)
- `scripts/` — fault-injection and automation scripts
- `models/` — *[fill in: what these files represent — e.g. recovery-mechanism configs, saved test scenarios]*
- `commands.txt` — *[fill in: what this documents]*
- `pom.xml` — Maven build configuration

## What this demonstrates

- The same Spring Boot application deployed through three different CI systems with equivalent pipeline logic, to isolate CI-system behavior from application behavior
- Fault injection across 5 failure categories: *[list your actual categories, e.g. dependency failure, flaky test, build timeout, environment misconfiguration, network failure]*
- Recovery mechanisms implemented and tested: retry logic, environment validation gates, build anomaly detection, flaky-test isolation
- Effectiveness measured with DORA metrics (deployment frequency, lead time for changes, change failure rate, time to restore service)

## Results

*[Insert your actual before/after DORA metrics comparison here. This is your own academic research, not under any client NDA — real numbers strengthen this far more than a vague claim would.]*

## Thesis

*[Link the full written thesis here if it's published anywhere — Riga Technical University's repository, a PDF, etc. A linked academic writeup is strong independent corroboration for this whole project.]*
