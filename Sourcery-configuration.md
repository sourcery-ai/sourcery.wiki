## The Sourcery configuration file

Sourcery reads configuration settings from `.sourcery.yaml` in the project directory.

The config file uses YAML syntax. If you are new to YAML see "[Learn YAML in 5 minutes](https://www.codeproject.com/Articles/1214409/Learn-YAML-in-five-minutes)".

## Default values
Here are the default settings that will be used if the config file doesn't exist, or if a setting isn't included in the config file:
```yaml
ignore: []

refactor:
  skip: []

metrics:
  quality_threshold: 25.0

clone_detection:
  min_lines: 3
  min_duplicates: 2
  identical_clones_only: false

github:
  labels: []
  ignore_labels: [sourcery-ignore]
  request_review: author
  sourcery_branch: sourcery/{base_branch}
```

## Sourcery options
These are general settings that apply both to editor plugins and the GitHub Bot:
- [`ignore`](#ignore)

## Refactor options
These change how refactoring works and apply to editor plugins and the GitHub Bot:
- [`refactor.skip`](#refactor.skip)

## Metrics options
These configure how code metrics are displayed in the editor plugins.
- [`metrics.quality_threshold`](#metrics.quality_threshold)

## Clone detection options
These configure the clone detection tool in the editor plugins.
- [`clone_detection.min_lines`](#clone_detection.min_lines)
- [`clone_detection.min_duplicates`](#clone_detection.min_duplicates)
- [`clone_detection.identical_clones_only`](#clone_detection.identical_clones_only)


## GitHub options
These apply just to the GitHub Bot:
- [ `github.ignore_labels` ](#github.ignore_labels)
- [ `github.labels` ](#github.labels)
- [ `github.request_review` ](#github.request_review)
- [ `github.sourcery_branch` ](#github.sourcery_branch)

### `ignore` <a name="ignore"></a>
Paths that Sourcery will ignore and won't be refactored.

The GitHub Bot always ignores `.github/workflows/*` as the workflows folder cannot be updated by bots.

```yaml
ignore: 
  - data/*
  - .venv/*
  - '*_test.py'  # Note that any strings beginning with * must be quoted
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


### `metrics.quality_threshold` <a name="metrics.quality_threshold"></a>
Sourcery's code quality score is a percentage which shows the code quality of a method. If the metrics are enabled,
methods with a score below this threshold will be shown as warnings in the Problems pane.

```yaml
metrics:
  quality_threshold: 25.0
```

### `clone_detection.min_lines` <a name="clone_detection.min_lines"></a>
The minimum number of lines each code section must have to be picked up. The minimum value for this is 3.

```yaml
clone_detection:
  min_lines: 3
```

### `clone_detection.min_duplicates` <a name="clone_detection.min_duplicates"></a>
The minimum number of duplicate code sections there must be. The minimum value for this is 2.

```yaml
clone_detection:
  min_duplicates: 2
```

### `clone_detection.identical_clones_only` <a name="clone_detection.identical_clones_only"></a>
When this is set only exactly identical sections of duplicate code will be picked up.

```yaml
clone_detection:
  identical_clones_only: false
```

### `github.ignore_labels` <a name="github.ignore_labels"></a>
Labels to ignore.

PRs with any of these labels will be ignored by Sourcery.

```yaml
github:
  ignore_labels:
    - sourcery-ignore
```

### `github.labels` <a name="github.labels"></a>
Add labels to any PRs create by Sourcery.

These can be used to tell other automation to avoid our PRs.

```yaml
github:
  labels:
    - build-ignore
```

### `github.request_review` <a name="github.request_review"></a>
Request review on created Sourcery PRs
                                                                                 
Possible values:
- `author` - the author of the original PR or the sender of the refactor request - the default
- `none` - nobody
- `owner` - the owner of the base repository - this is not valid for organizations
- `username` - a specific user
- `org/teamname`- a specific team
                                                                                 
One value will apply to both origin and forked PRs:
```yaml
github:                                                                                 
  request_review: owner
```
                                                                                 
Or you can also specify separate values:
```yaml
github:                                                                                 
  request_review:
    origin: owner
    forked: author
```

## `github.sourcery_branch` <a name="github.sourcery_branch"></a>
Name Sourcery Pull Request branches.

This must contain {base_branch} which will be replaced with the branch name on the original Pull Request.

```yaml
github:
  sourcery_branch: sourcery/{base_branch}
```
