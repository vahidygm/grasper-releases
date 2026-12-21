# Grasper CLI — releases

This repository contains only the standalone `grasper` binaries and
their `checksums.txt`, published from the private Grasper source
repository. There is no source code here, and nothing to build.

Grasper keeps a product book honest: feature explanations in your
repository (`.grasper/`) are tied to code/test evidence, reviewed by
your product owner, and published to your own Notion. Checks run on
your machine or in your own GitHub Actions job and make no network
calls; no Grasper server receives your source code. The only
outbound step is publishing an approved behavior explanation to your
own Notion, with your own Notion connection token.

## Download and verify

Pick the asset for your platform from the
[latest release](https://github.com/vahidygm/grasper-releases/releases/latest)
(`grasper-linux-amd64`, `grasper-linux-arm64`, `grasper-darwin-amd64`,
`grasper-darwin-arm64`, `grasper-windows-amd64.exe`) together with
`checksums.txt` from the same release, then verify before running:

```bash
sha256sum -c checksums.txt --ignore-missing
chmod +x grasper-linux-amd64
./grasper-linux-amd64 version
```

Pin a specific version in automation instead of `latest`, e.g.
`https://github.com/vahidygm/grasper-releases/releases/download/v0.1.0/grasper-linux-amd64`,
and always verify it against that release's `checksums.txt`.

## Use it in your repository

```bash
cd your-repo
grasper init --repo .   # creates .grasper/roster.json + notion.json
```

`grasper-customer-workflow.yml` in this repository is a sample
GitHub Actions workflow to copy to `.github/workflows/grasper.yml`
in your repo: it downloads the pinned release binary, verifies its
checksum, checks feature evidence on push/PR, and publishes only on
manual dispatch from `main`, using your own `GRASPER_NOTION_TOKEN`
repository secret.

Approving a proposal confirms the behavior explanation — the book
text. It does not verify or approve the code.
