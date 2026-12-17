# experiment-java

Main fault-injection target for my bachelor's thesis **"Evaluation of Self-Healing Mechanisms in CI/CD Pipelines"** (Riga Technical University, 2026). It contains a Spring Boot application and equivalent pipeline definitions for GitHub Actions, GitLab CI, and Jenkins, so the same failures can be injected and compared across all three CI systems.

Companion repos:
- [`experiment-flask`](https://github.com/k6gnn/experiment-flask): a Python/Flask application used to check whether the results hold for a second technology stack
- [`New-Experiment-Stack`](https://github.com/k6gnn/New-Experiment-Stack): data collection, log labeling, and training scripts for the two ML components (M13, M14)

## Structure

- `src/`: Spring Boot application (Java 21, Maven) used as the target for every fault-injection run
- `.github/workflows/`: GitHub Actions pipeline
- `.gitlab-ci.yml`: GitLab CI pipeline
- `Jenkinsfile`: Jenkins pipeline (run in Docker)
- `scripts/`: fault injection (`inject_failure.py`), the experiment runner (`run_experiment.ps1`), result collection for each CI system, and the M13/M14 prediction scripts
- `models/`: trained models and evaluation output for the two ML components. `m13_*` files are the failure classifier (Random Forest and gradient boosting variants, label encoder, feature names). `m14_*` files are the proactive failure predictor, with its model comparison, thresholds, calibration and precision-recall curves, per-repository metrics, and training report (`m14_report.txt`)
- `commands.txt`: the exact `run_experiment.ps1` commands used for the multi-cause experiments (E6 to E15), where two or more failure types are injected at once
- `pom.xml`: Maven build configuration

## What this demonstrates

- The same application delivered through three CI systems with equivalent pipeline logic, to separate CI-system behavior from application behavior
- Controlled fault injection of four failure categories (compilation, test, configuration, and infrastructure failures), plus flaky tests as a subcategory, and combinations of them
- 14 self-healing mechanisms (M1 to M14), including retries, a configuration validation gate, environment verification, caching, timeouts, flaky-test detection, and two ML components
- Recovery measured with recovery rate, MTTR, and unrecovered failure rate; the classifiers were measured with precision, recall, F1, and detection rate

## Results

- **Recovery:** across 126 runs, automatic recovery happened in 8 runs, all of them flaky-test cases on GitHub Actions. Deterministic failures (compilation, test, configuration, infrastructure) were never recovered automatically (recovery rate 0.00).
- **Why only GitHub Actions:** GitHub Actions kept workspace state between retry attempts, while GitLab CI and Jenkins started each attempt in isolation, so retry-based recovery of flaky tests only worked on GitHub Actions.
- **M13 failure classifier:** detected every failed run (detection rate 1.000) and classified the failure type with 86.4% accuracy and 0.697 macro F1. Configuration failures were classified perfectly; flaky tests were not distinguishable from ordinary test failures. Rule-based features accounted for most of the classifier's performance. Training data was a labeled corpus of 19,374 GitHub Actions log examples, labeled with regex rules and a local LLM.
- **M14 proactive predictor:** trained on 34,800 runs from 93 public repositories with a per-repository chronological split. The selected model reached ROC-AUC 0.862, precision 0.491, and recall 0.558 at the balanced threshold. It only warns and does not trigger any automatic action. Full details are in `models/m14_report.txt`.

## Thesis

"Evaluation of Self-Healing Mechanisms in CI/CD Pipelines", bachelor's thesis, Computer Systems, Riga Technical University, 2026. The full text is available on request.
