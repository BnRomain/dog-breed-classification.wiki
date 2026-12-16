# CI/CD & automation

## 🚀 Why automate a student project?

The project was delivered in June 2026 as three scripts, a report and slides. In September 2026, I applied to it the CI/CD, automation and security setup first built on my [jpeg-compression](https://github.com/BnRomain/jpeg-compression) project, then on [tracker-powerlifting](https://github.com/BnRomain/tracker-powerlifting): tests, lint, a reproducible pipeline, dependency updates and security scanning. Writing the tests found a real bug (`read_db` ignored its dataset argument), and running the pipeline in the CI guarantees that the figures of the repository always match the code.

---

## 🔄 Continuous integration with GitHub Actions

On every `push` to `main` and on every **pull request**, the following jobs run:

| Job | File | Purpose |
| --- | --- | --- |
| `python` | `ci.yml` | Ruff lint and format check, then pytest with a coverage report on `src/preprocessing_knn.py` (the job fails below 60 %) |
| `pipeline` | `ci.yml` | runs `preprocessing_knn.py`, `svm_grid_search.py` and the two figure scripts on `SmallDB`, publishes the scores in the job summary and uploads `docs/figures/` as an artifact (about 3 minutes) |
| `docs` | `ci.yml` | markdownlint on every Markdown file, then lychee in offline mode for the links to files, the heading anchors and the images |
| `dependency-review` | `dependency-review.yml` | blocks a pull request that adds a dependency with a known vulnerability of moderate severity or higher |
| CodeQL | GitHub default setup | security analysis of the Python code and of the workflows |

```text
        Push / Pull Request
                 ↓
           GitHub Actions
     ↙       ↓        ↓       ↘
  python  pipeline   docs   dependency-review
     ↘       ↓        ↓       ↙
              CodeQL
                 ↓
              ✅ / ❌
```

The transfer learning script is not run in the CI: it needs TensorFlow and the VGG16 weights, and a GPU to be fast. Its confusion matrix is committed.

## 🔒 Branch protection

A ruleset protects `main`:

* no deletion, no force push;
* every change goes through a pull request;
* the pull request can only be merged once `python`, `pipeline`, `docs` and `dependency-review` pass.

## 🤖 Dependabot

Dependabot checks every week:

* the Python packages pinned in `requirements.txt` and `requirements-dev.txt`;
* the GitHub Actions used by the workflows.

Patch and minor updates are grouped in one pull request per ecosystem, major ones get their own. The `dependabot-automerge.yml` workflow enables auto-merge on all of them: GitHub merges the pull request once the required checks of `main` pass, which includes the full pipeline run, and a failing check keeps the pull request open. The files Dependabot updates have no code owner in `CODEOWNERS`, so its pull requests request no review. Dependabot security updates are also enabled.

## 🛡️ Security

* **CodeQL** on Python and GitHub Actions.
* **Secret scanning** with push protection: a commit containing a credential is rejected.
* **Private vulnerability reporting**, described in the [security policy](https://github.com/BnRomain/dog-breed-classification/blob/main/SECURITY.md).
* **Least privilege**: the workflows only get read access to the repository, except the auto-merge workflow, which needs to write to pull requests.
* The cached `.npy` files of `cache/` are loaded with `pickle`, which executes code when loading: they are produced locally and never come from an untrusted source.

## 📦 Releases

Versions follow [Semantic Versioning](https://semver.org/) and are published as [GitHub releases](https://github.com/BnRomain/dog-breed-classification/releases) with a `vX.Y.Z` tag. GitHub generates the release notes from the merged pull requests, grouped by label (`.github/release.yml`), and `CHANGELOG.md` keeps the history in the [Keep a Changelog](https://keepachangelog.com/) format.

* **v1.0.0** (June 12, 2026): the version submitted at the end of the project week.
* **v1.1.0** (September 15, 2026): the repository reorganized, tested and automated, renamed `dog-breed-classification`.

## 🤝 Community standards

The repository provides everything GitHub lists in its community profile: a README, a `LICENSE` (MIT), a [contributing guide](https://github.com/BnRomain/dog-breed-classification/blob/main/CONTRIBUTING.md), a [code of conduct](https://github.com/BnRomain/dog-breed-classification/blob/main/CODE_OF_CONDUCT.md) (Contributor Covenant 2.1), a [security policy](https://github.com/BnRomain/dog-breed-classification/blob/main/SECURITY.md), issue forms, a pull request template, `CODEOWNERS` and citation metadata (`CITATION.cff`, the "Cite this repository" button).
