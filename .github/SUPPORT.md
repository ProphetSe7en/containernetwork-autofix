# Getting help

## Questions and bugs

Open a [GitHub issue](https://github.com/prophetse7en/containernetwork-autofix/issues/new/choose). Most problems are solved fastest with the CNAF log, so please include:

- The CNAF version (the image tag, or the first lines of the log after a restart).
- The name of your master container, and whether it has a healthcheck.
- How the dependent containers were created: Unraid template, docker compose or `docker run`.
- The CNAF log from just before to just after the master restarted. Passwords and API keys passed to the dependents are already masked in it.

The log is at `/mnt/user/appdata/containernetwork-autofix/containernetwork-autofix.log` with the default Unraid template, or run `docker logs ContainerNetwork-AutoFix`.

## Security issues

See [SECURITY.md](../SECURITY.md). Please do not report them in a public issue.

## Documentation

- [README](../README.md): install, configuration, how it works and troubleshooting.
- [CHANGELOG](../CHANGELOG.md): what changed in each release.
