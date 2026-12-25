# Arene Docking — releases

Signed update files for **Arene Docking**. No source code lives here.

Each release holds a manifest (`latest.json`) and the update payloads it
describes. The application reads the manifest, checks the signature and the
SHA-256 of every file against it, and refuses anything that does not match.

**You do not need a GitHub account to use this.** The application downloads
what it needs on its own, when you ask it to check for updates. There is
nothing here to install by hand.

## For IT departments

If you allow software to update itself, Arene Docking needs outbound HTTPS to
two hostnames:

| Hostname | What it is for |
|---|---|
| `github.com` | reading the update manifest |
| `objects.githubusercontent.com` | downloading the update files themselves |

Allowing only the first is the common mistake: the manifest then loads and the
download fails.

**You do not have to allow either one.** Update checks can be turned off, and
on Enterprise they can be pinned off centrally. A site with no outbound access
can be sent an offline update file (`.areneupdate`) and apply it through
**Settings › Install update from file**; the signature check is identical, so
an offline install is no less verified than an online one. You can also mirror
these files on your own internal server and point the application at it —
verification does not depend on where the files came from.

Nothing about your research data is sent when the application checks for
updates. The check is one request for a version number, with no identifiers
attached, and it only happens when it is turned on.

## Verifying a file yourself

Every payload's SHA-256 is listed in the release's `latest.json`, and the
manifest itself is signed. If you want to check a download by hand before
applying it, compare its hash with the one in the manifest:

```powershell
Get-FileHash .\arene-docking-1.0.6-full.areneupdate -Algorithm SHA256
```

## Getting the application

This repository distributes updates, not first installs. If you do not have
Arene Docking yet, contact whoever supplied your licence.
