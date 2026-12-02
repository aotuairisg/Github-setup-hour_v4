# Github-setup-hour_v4

A practice repository for learning a basic GitHub workflow: cloning a repo, working on a branch, committing changes and opening a pull request.

## Details

| | |
|---|---|
| **Author** | Aodhan O Tuairisg ([@aotuairisg](https://github.com/aotuairisg)) |
| **Created** | 2 December 2026 |
| **Default branch** | `main` |
| **Repository** | <https://github.com/aotuairisg/Github-setup-hour_v4> |

## Getting started

Clone the repository:

```bash
git clone https://github.com/aotuairisg/Github-setup-hour_v4.git
cd Github-setup-hour_v4
```

On Windows, if the clone fails with `Filename too long`, turn on long path support and try again:

```bash
git config --global core.longpaths true
```

## Workflow

1. Create a branch for your change: `git switch -c my-change`
2. Make your edits and commit them: `git commit -am "Describe the change"`
3. Push the branch: `git push -u origin my-change`
4. Open a pull request on GitHub and merge it into `main`
