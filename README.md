# grok2api-build

This repository is the durable image-builder for `ganzizi/grok2api`.

The fork's own GitHub Actions are currently platform-disabled, so this repository:

1. Checks out `ganzizi/grok2api:main`
2. Runs backend tests and vet
3. Runs frontend lint and build
4. Publishes `ghcr.io/ganzizi/grok2api-deploy:latest`

The 49 server pulls the public images without registry credentials. After the first publish, set both GHCR packages to **Public** once in GitHub Package settings; the source label links workflow permissions but does not change package visibility. The images embed the source revision in `org.opencontainers.image.revision`; the server refuses to mark a deployment complete until the pulled image revision matches the source commit.

The workflow runs hourly and supports manual dispatch:

```bash
gh workflow run build.yml -R ganzizi/grok2api-build --ref main
```

A commit-tagged image is reused when it already exists, so the hourly check does not rebuild unchanged source.
