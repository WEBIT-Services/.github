# Upstream Impact defaults

GitHub uses the files here for every repository in the WEBIT-Services organization that has no file of its own.

- `pull_request_template.md`: the pull request template for every repo. Change it here, not in a product repo.
- `.github/ISSUE_TEMPLATE/`: the Bug, Feature and Task issue templates, one per org issue type. The `github-issues` skill in AI-Tooling tells agents to write issues from these same files, so people and agents write issues the same way. A repo that has its own `.github/ISSUE_TEMPLATE/` folder gets none of these.

This repository is public because GitHub requires that for organization defaults. Keep it to templates; nothing here may name a client or hold code.
