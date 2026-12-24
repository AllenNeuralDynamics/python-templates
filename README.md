# python-templates

### Who this is for

- You are a scientist or engineer at the Allen Institute and want to scaffold a medium to large 
python project that adheres to our [Coding Standards](https://docs.allenneuraldynamics.org/en/latest/policies_practices/software_practices.html).

- You want a Nextflow pipeline that runs a backing library's steps on Code Ocean, SLURM and Docker
(`pipeline-template`).

### Who this might not be for

- You are working on a small python project that is unlikely to be published and does not
require a lot of overhead. You are welcome to use this template, but there may be a learning
curve to be able to use all the tools that will be installed.

- You are working on a set of Jupyter notebooks. This template is primarily for scaffolding
python packages.


### Prerequisites

Please ensure the following tools are installed:

- uv
- git
- GitHub CLI (gh) tool

Install copier by running:
```
uv tool install copier
```

You now have everything you need.

## Usage
To use this template, get it directly from GitHub. Pass the path to your new project as the final argument. Copier creates that directory, renders the project into it, and writes the tracking file `.copier-answers.yml` inside it:
```bash
uvx copier copy https://github.com/AllenNeuralDynamics/python-templates/ path/to/my-new-project
```

Or if you want to pick which git ref to copy from:
```bash
uvx copier copy --vcs-ref <git ref> https://github.com/AllenNeuralDynamics/python-templates path/to/my-new-project
```
Note that `--vcs-ref` flag accepts any git ref (a branch name, tag, or commit)

Or if you've cloned this repository and want to create a project from a local copy:
```bash
uvx copier copy python-templates path/to/my-new-project
```

To update an existing project to the latest template version:
```bash
cd <project-name>
uvx copier update
```
Note: The update is from wherever the project was originally generated from. 

## Template versioning

All templates in this repository are versioned together using git tags (`vX.Y.Z`). Tags are created automatically
by the [tag workflow](.github/workflows/tag.yml) when changes are merged to `main`, with the bump determined by
[conventional commit](https://www.conventionalcommits.org/) messages (`fix:` → patch, `feat:` → minor, `BREAKING CHANGE:` → major).

- When you run `copier copy` without `--vcs-ref`, Copier uses the **latest tag**, not the tip of `main`.
- The tag a project was generated from is recorded as `_commit` in its `.copier-answers.yml` and shown in its README.
  `copier update` uses this to compute the diff against the newer template version.
- To pin a specific version, pass `--vcs-ref vX.Y.Z`.

Because every template shares a single `copier.yml`, a single version for the repository is used rather than one per
template. [CHANGELOG.md](CHANGELOG.md) records which templates changed in each release; every PR should add an entry
under `## [Unreleased]` in the section for each affected template. After a tag is created, rename `[Unreleased]` to
the new version in a follow-up PR.

### Post installation
## Creating a GitHub Repo
The template is setup with a script to create a remote Github repository using the Github CLI (gh) too. 

Once your project has been created, open it and run the given script:
```bash
 sh setup_repo.sh
 ```

- Please add a Team to the list of collaborators who will help maintain your repository.
- Make sure both a `main` branch and a `dev` branch are created with branch protection rules to 
require a Pull Request before merging.
- Set `Automatically delete head branches` to `true` in the General Settings.

### Allow the bot to push to `main`
After a merge to `main`, the `tag_and_publish` workflow updates the README badges and pushes that commit directly to
`main` as the `NeuralDynamics-Actions-Bot` GitHub App. If `main` requires a pull request, the push is rejected and the
workflow fails, so add the bot as an exception:

- **Classic branch protection rule** (Settings > Branches, edit the rule for `main`): under *Require a pull request
  before merging*, check *Allow specified actors to bypass required pull requests* and add `NeuralDynamics-Actions-Bot`.
  If *Restrict who can push to matching branches* is on, add the bot there too.
- **Ruleset** (Settings > Rules > Rulesets, edit the ruleset that targets `main`): add `NeuralDynamics-Actions-Bot`
  to the *Bypass list*.

The workflow reads the app's credentials from the `SEMANTIC_RELEASE_BOT_APP_ID` variable and the
`SEMANTIC_RELEASE_BOT_PRIVATE_KEY` secret, which are set for the organization. If the workflow can't find them, ask an
organization admin to give your repository access.

## PyPI Publishing 
To publish your project to PyPI:
- Go to your PyPI project: https://pypi.org/manage/project/<your-project-name>/settings/publishing/
- Click "Add a publisher" (or "Add trusted publisher").
    - Owner: `AllenNeuralDynamics`
    - Repository name: <your-project-name> (needs to match the project_name in pyproject.toml)
    - Workflow name: 'tag_and_publish.yml' (or the full path if prompted: `.github/workflows/tag_and_publish.yml`)
    - Environment name: leave blank unless your workflow uses `environment` for publish job
- Note: The template uses reusable workflows for update_badges and tag. Both use a Github App token. However, reusable workflows cannot currently be used as a workflow in a Trusted Publisher.

## Pipeline template

`pipeline-template` renders an nf-core-style Nextflow pipeline whose steps call a backing library's
command-line entry points. Generate the library first with `library-template` and
`include_step=true`; its `<library>-smoke-test` command is the example step.

After `sh setup_repo.sh`:

- Build the first image: `gh workflow run images.yml -R <owner>/<repo> --ref dev -f tag=dev`.
- Make the `ghcr.io/allenneuraldynamics/<library>` package public so Code Ocean and SLURM can pull it.
- Protect `main` without a pull-request rule, so the release workflow can push its version bump.
- In Code Ocean, create a pipeline from the repository and run it with `input` and `container_tag=dev`.
- Before the first release, set `library_ref` in `environment/images.json` to a commit SHA.
