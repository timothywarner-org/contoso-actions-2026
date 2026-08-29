# Contributing

This repository is a teaching sample for a GitHub Actions course. It is intentionally small, and
most changes that would improve a real project would make this one worse on camera.

## Before opening a pull request

- **Keep the workflows readable top to bottom.** Job order in `release.yml` is deliberate. Do not
  reorder jobs for tidiness.
- **Pin every third-party action to a full 40-character commit SHA** with the release tag in a
  trailing comment. Tag-only references are not accepted.
- **Do not add steps that need credentials.** No cloud logins, no registry pushes, no live tokens.
  Every run in this repository must finish green with no configured secrets.
- **No real names, tenant identifiers, subscription identifiers, or customer data.** Fictional
  Contoso only.

## Checks

Open the repository in VS Code with the GitHub Actions extension installed. The Problems panel must
show zero problems before you push.

## License

Contributions are accepted under the MIT license in `LICENSE`.
