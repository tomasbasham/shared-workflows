# Shared GitHub Actions Workflows

This repository contains reusable GitHub Actions workflows and composite actions
for use across multiple repositories. It provides a centralised, maintainable
solution for common CI/CD patterns.

## Trust model

No job should run code from an untrusted change while holding secrets or a write
token.

- Call these workflows from `pull_request`, never `pull_request_target`.
- Pull requests from forks get no secrets and a read-only token.
- Dependabot runs only see Dependabot secrets.
- Release from tags only.

## Auto-merge requirements

- Enable "Allow auto-merge" on the repository.
- Require status checks on the target branch. Without them nothing holds the
  merge back.
- If reviews are required, either enable "Allow GitHub Actions to create and
  approve pull requests" or supply `AUTO_MERGE_TOKEN`.
