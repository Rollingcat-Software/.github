# .github

Organization-wide community health files for **Rollingcat-Software**.

GitHub automatically applies the files here to every repository in the org
that does not define its own copy:

- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- [CONTRIBUTING.md](CONTRIBUTING.md)
- [SECURITY.md](SECURITY.md)
- [SUPPORT.md](SUPPORT.md)
- Issue templates — [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE)
- [Pull request template](.github/PULL_REQUEST_TEMPLATE.md)

To override any of these for a specific repository, commit a file with the
same name in that repository.

## Maintenance

These files are the default for every repository in the organization, so
changes apply broadly. The layout is verified on every push by the
[structure check](.github/workflows/structure-check.yml) workflow, and the
same rules can run locally through the pre-commit hook declared in
[`.pre-commit-hooks.yaml`](.pre-commit-hooks.yaml). Keep the wording
organization-neutral and land changes through a pull request.

## License

MIT. See [LICENSE](LICENSE).
