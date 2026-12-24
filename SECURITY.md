# Security Policy

## Reporting a vulnerability

Please report security issues privately through a GitHub security advisory:

**https://github.com/prophetse7en/containernetwork-autofix/security/advisories/new**

For anything that is not sensitive, a regular GitHub issue is fine. We aim to respond within a few days.

## Supported versions

Only the current `:latest` image receives security updates. Older version tags are not updated.

## What CNAF can and cannot do

CNAF is a small script that watches Docker events and recreates containers from their Unraid templates or docker compose files.

- Without `WEB_UI=true` it has no web interface and no network listener.
- It makes no outbound connections of its own. Without the web UI it stores no credentials.
- It only reads the Unraid templates and compose files, which are mounted read-only.
- It writes a log file. Environment variable values passed to dependents are masked in it.

## The web UI

The web UI is off unless you set `WEB_UI=true`.

- **Login.** The first visit creates the account. The password is stored as a bcrypt hash in `/config/auth.json`, readable only by its owner. By default devices on your local network skip the login; turn that off in Settings, Security if you want a login everywhere.
- **Limits on guessing.** Login attempts are limited to 5 per minute per address. Changing who may skip the login, or the trusted proxies, asks for the password again.
- **Browser protections.** Forms and requests that change something need a token the page sets, so another site cannot make your browser change CNAF. The page loads no scripts or fonts from elsewhere and cannot be shown inside another site.
- **Read-only Docker access.** The web UI process only reads from Docker, from a short list of read requests that a test enforces. Every change to a container is made by CNAF itself, as before. The page never reads or shows the environment variables of your containers.
- **Separate from the engine.** If the web UI stops, CNAF keeps working and starts the page again.
- **Do not put port 6065 on the internet directly.** If you want to reach it from outside, use a reverse proxy or a VPN, and set Trusted Proxies.

## The Docker socket

CNAF needs the Docker socket to stop, create and start containers. Access to the socket is the same as root access to the host, so treat CNAF like any other container with the socket mounted:

- Use the image from `ghcr.io/prophetse7en/containernetwork-autofix`, built from this repository by GitHub Actions.
- Pin a version tag (for example `:v1.4.0`) if you want to review each update before it runs.
- The templates CNAF reads are trusted input. Anyone who can edit them can already change what Unraid runs, so CNAF adds no new risk there.

## Base image

The image is built on a pinned Alpine release, and every build installs the Alpine security updates that are published at that moment.
