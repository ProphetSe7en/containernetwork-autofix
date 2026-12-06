# Security Policy

## Reporting a vulnerability

Please report security issues privately through a GitHub security advisory:

**https://github.com/prophetse7en/containernetwork-autofix/security/advisories/new**

For anything that is not sensitive, a regular GitHub issue is fine. We aim to respond within a few days.

## Supported versions

Only the current `:latest` image receives security updates. Older version tags are not updated.

## What CNAF can and cannot do

CNAF is a small script that watches Docker events and recreates containers from their Unraid templates or docker compose files.

- It has no web interface, no network listener and no login.
- It makes no outbound connections of its own and stores no credentials.
- It only reads the Unraid templates and compose files, which are mounted read-only.
- It writes a log file. Environment variable values passed to dependents are masked in it.

## The Docker socket

CNAF needs the Docker socket to stop, create and start containers. Access to the socket is the same as root access to the host, so treat CNAF like any other container with the socket mounted:

- Use the image from `ghcr.io/prophetse7en/containernetwork-autofix`, built from this repository by GitHub Actions.
- Pin a version tag (for example `:v1.4.0`) if you want to review each update before it runs.
- The templates CNAF reads are trusted input. Anyone who can edit them can already change what Unraid runs, so CNAF adds no new risk there.

## Base image

The image is built on a pinned Alpine release, and every build installs the Alpine security updates that are published at that moment.
