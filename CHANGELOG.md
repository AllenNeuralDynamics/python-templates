# Changelog

All notable changes to the templates in this repository are documented here. Versions correspond to git tags
(`vX.Y.Z`) and apply to the repository as a whole; each entry lists which templates were affected.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### All templates
- Document template versioning and record the template version in generated projects.
- Add a pull request template to this repository.
- Document allowing `NeuralDynamics-Actions-Bot` to bypass branch protection on `main`, so the `tag_and_publish`
  workflow can update the badges.

### pipeline-template
- Initial nf-core-style Nextflow pipeline template that runs a backing library's steps from GHCR images on Code Ocean, SLURM and Docker.
- Each image in `environment/images.json` may set its own Dockerfile and pre-push check.
- `--dev_library_ref` installs a library git ref over the image's copy for development runs.

### library-template
- Initial library template with `uv`, `ruff`, `pytest`, `interrogate`, Sphinx docs, and GitHub workflows.
- Add a pull request template.
- Mention the bot's branch protection bypass in `setup_repo.sh`.
