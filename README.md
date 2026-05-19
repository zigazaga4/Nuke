# Ledger of Grace — Release Manifest

Manifest file consumed by the Ledger of Grace desktop app at startup.

The app reads `lg-manifest.json` from this repo via the raw GitHub URL:

```
https://raw.githubusercontent.com/zigazaga4/Nuke/main/lg-manifest.json
```

## Fields

| Field | Type | Meaning |
| --- | --- | --- |
| `minimumVersion` | semver string | Clients older than this version refuse to start and clear their local cache. Bump above the deployed version to force every installed client to stop running. |
| `latestVersion` | semver string | Informational — the current released build. |
| `channel` | `"stable"` \| `"beta"` \| `"blocked"` \| `"deprecated"` | Set to `"blocked"` or `"deprecated"` to retire every client regardless of version. |
| `releaseNotes` | string | Human-readable note. Not consumed by the client. |

## How to retire all deployed clients

Edit `lg-manifest.json` in the GitHub UI and bump `minimumVersion` above the version every installed client reports — `"99.0.0"` is a safe sentinel. Commit. GitHub serves the new file instantly; every machine that launches the app after that hits the gate.
