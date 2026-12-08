# toolbox
tooling sandbox

## Reusable workflow: container image scan

`.github/workflows/image-scan.yml` builds an image with `--pull --no-cache` and
scans it with trivy for vulnerabilities that already have a fix.

```yaml
name: image-scan
on:
  pull_request:
  schedule:
    - cron: "17 18 * * *"   # new CVEs appear without any code change
  workflow_dispatch:
jobs:
  scan:
    uses: FootprintAI/toolbox/.github/workflows/image-scan.yml@<commit-sha>
    with:
      dockerfile: Dockerfile
      enforce: false        # report only; set true once the findings are fixed
```

Inputs: `dockerfile`, `context`, `build-args`, `runs-on` (JSON), `sudo`,
`go-version-file`, `prepare`, `enforce`. HIGH findings are informational;
CRITICAL ones fail the job when `enforce` is true. A failed build or scanner
always fails the job. Pin callers to a commit SHA, not a branch.
