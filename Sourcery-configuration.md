## The Sourcery configuration file

Sourcery reads configuration settings from `.sourcery.yaml` in the project directory.

The config file uses YAML syntax. If you are new to YAML see "[Learn YAML in 5 minutes](https://www.codeproject.com/Articles/1214409/Learn-YAML-in-five-minutes)".

## Default values
Here are the default settings that will be used if the config file doesn't exist, or if a setting isn't included in the config file:
```yaml
ignore: []

refactor:
  skip: []

github:
  labels: []
  ignore_labels: [sourcery-ignore]
  sourcery_branch: sourcery/{base_branch}
```

## Sourcery options
These are general settings that apply both to editor plugins and the GitHub Bot:
- [`ignore`](#ignore)

## Refactor options
These change how refactoring works and apply to editor plugins and the GitHub Bot:
- [`refactor.skip`](#refactor.skip)

## GitHub options
These apply just to the GitHub Bot:
- [ `github.labels` ](#github.labels)
- [ `github.ignore_labels` ](#github.ignore_labels)
- [ `github.sourcery_branch` ](#github.sourcery_branch)

### `ignore` <a name="ignore"></a>
Paths that Sourcery will ignore and won't be refactored.

The GitHub Bot always ignores `.github/workflows/*` as the workflows folder cannot be updated by bots.

```yaml
ignore: 
  - data/*
  - .venv/*
```

### `refactor.skip` <a name="refactor.skip"></a>
Refactoring ids to skip. These refactoring ids are displayed in the plugin suggestions and GitHub Bot comments for easy lookup.

These refactorings will never be suggested by Sourcery.

```yaml
refactor:
  skip:
    - assign-if-exp
    - de-morgan
```

It is also possible to skip refactorings in the code using [[skip comments|Skipping refactorings#skip-comments]].

### `github.labels` <a name="github.labels"></a>
Add labels to any PRs create by Sourcery.

These can be used to tell other automation to avoid our PRs.

```yaml
github:
  labels:
    - build-ignore
```

### `github.ignore_labels` <a name="github.ignore_labels"></a>
Labels to ignore.

PRs with any of these labels will be ignored by Sourcery.

```yaml
github:
  ignore_labels:
    - sourcery-ignore
```

## `github.sourcery_branch` <a name="github.sourcery_branch"></a>
Name Sourcery Pull Request branches.

This must contain {base_branch} which will be replaced with the branch name on the original Pull Request.

```yaml
github:
  sourcery_branch: sourcery/{base_branch}
```
