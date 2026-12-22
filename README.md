# ShawSec Scan

A GitHub Action that scans each release of your repository or container image with [ShawSec](https://shawsec.ai):
vulnerable dependencies and OS packages (SCA, through an SBOM), licences, secrets and infrastructure as code. ShawSec
then tells you within minutes when something you ship is exploited, and can stop the build first (the build gate).

What runs follows your ShawSec plan and scanning rules: the action reads them before it scans. Secret values never
leave the runner. Code scanning (SAST) is not run in CI: connect the repository in ShawSec for it.

## Usage

Add a CI token in ShawSec (Settings > CI tokens), store it as the repository secret `SHAWSEC_TOKEN`, then:

```yaml
name: ShawSec
on:
  push:
    tags: ["v*"]        # a release in ShawSec
    branches: [main]    # a branch scan: confirms merged fixes, not a release
permissions:
  contents: read
jobs:
  scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: shawsec/scan-action@<commit-sha> # v1.0.0
        with:
          token: ${{ secrets.SHAWSEC_TOKEN }}
```

Pin the action to a commit SHA, as for any third-party action.

### A container image

Scan the image your job just built, before it is pushed, so a failing build gate stops it from being published:

```yaml
      - uses: shawsec/scan-action@<commit-sha> # v1.0.0
        with:
          token: ${{ secrets.SHAWSEC_TOKEN }}
          asset: ledger-pos-api
          image: ghcr.io/acme/ledger-pos-api:${{ github.ref_name }}
          dockerfile: Dockerfile   # names its base image; nothing is built
```

With `dockerfile` alone, the action builds it in the job, scans the result and throws it away. For a registry
image, use `image: registry:<ref>` and log in first.

### Firmware

Pass the SBOM your build system writes (Yocto create-spdx, Zephyr west spdx, esp-idf-sbom, Buildroot):

```yaml
        with:
          token: ${{ secrets.SHAWSEC_TOKEN }}
          sbom-file: build/sbom.spdx.json
```

## Inputs

| Input | Default | |
|---|---|---|
| `token` | (required) | ShawSec CI token |
| `asset` | the repository's name | Slug in ShawSec; created on its first upload |
| `name` | | Display name when it is new |
| `version` | the tag, without a leading `v` | Empty on a branch push: a branch scan |
| `path` | `.` | Folder to scan |
| `image` | | Container image to scan instead of a folder |
| `dockerfile` | | With `image`, its Dockerfile; alone, build and scan it |
| `build-context` | `.` | Build context for `dockerfile` |
| `sbom-file` | | Use this SBOM instead of generating one |
| `kind` | detected | `software`, `container`, `firmware`, `mobile` or `device` |
| `attach-to-release` | `false` | On a tag, attach the SBOM to the GitHub release (`contents: write`) |
| `api-url` | `https://api.shawsec.ai` | |
| `cli-version` | `v0.3.1` | [shawsec CLI](https://github.com/shawsec/shawsec-cli) release |

## Outputs

`sbom-file`, `asset`, `version`, `release-id`, `status` (pending or ready) and `gate` (off, passed, failed, timeout or
error). The step also writes a job summary.

## The build gate

Set it in ShawSec (Settings > Scanning, or a repository's own Settings > Security scanning): fail the build on an
exploited vulnerability, a critical one with a fix, a denied licence or an infrastructure finding. With a gate on,
the action waits for ShawSec's verdict and fails the step when it fails.

Linux, macOS and Windows runners. The CLI and Syft are installed from their releases, checksums verified.

## Licence

Apache License 2.0: see [LICENSE](LICENSE). Copyright 2026 ShawSec.
