# HSF progress

My progress log for [Harness Skill Factory](https://github.com/hamzajg/harness-skill-factory) challenges.

- Static progress site: https://hamzajg.github.io/hsf-progress/
- `workspaces/` holds learner workspaces for new assignments.
- `export/` holds `progress.json` and captured submission files.
- `site/` holds the generated static site deployed by GitHub Pages.

## Update

```sh
hsf export --out ~/hsf-progress/export.new
hsf site --out ~/hsf-progress/site.new --yes
```

Review the new output, replace `export/` and `site/`, then commit and push. HSF never commits, pushes, or deploys.

## Limits

This repo is public. Captured submissions, check output, and AI feedback are visible to anyone. Check `git diff` before each push and never commit secrets or tokens.
