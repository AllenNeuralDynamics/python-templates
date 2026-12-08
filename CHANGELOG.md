# Changelog

All notable changes to the templates in this repository are documented here. Versions correspond to git tags
(`vX.Y.Z`) and apply to the repository as a whole; each entry lists which templates were affected.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### All templates
- Document template versioning and record the template version in generated projects.

### library-template
- Initial library template with `uv`, `ruff`, `pytest`, `interrogate`, Sphinx docs, and GitHub workflows.
- Optional `include_step`: a `<project>-smoke-test` entry point that reports its inputs and compute resources.
