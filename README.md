# cosign-lab

This is my practice repo for learning how to sign software with [Sigstore](https://www.sigstore.dev/) and its `cosign` tool. I built it while following the Linux Foundation course LFS182 (Labs 3.2 and 4.1).

Signing answers two questions about a file or container image:

1. **Who made it?**
2. **Has it changed since then?**

This repo signs things in two ways: with a key I manage myself, and "keyless", where no long-lived key exists at all.

## What's in here

| File | What it is |
|---|---|
| `Containerfile` | A tiny Alpine image that just writes a "Hello, Cosign!" file. |
| `sample.txt` | A small text file used for the keyless signing demo. |
| `cosign.pub` | The **public** key used to check the image signatures. It's safe to share. |
| `.github/workflows/cosign-workflow.yml` | Builds, pushes, signs and verifies the container image. |
| `.github/workflows/keyless-blob.yml` | Signs `sample.txt` without any key and saves the result for download. |
| `.github/workflows/gitsign-commit.yml` | Makes a commit in CI, signs it keylessly with `gitsign`, verifies it and pushes it. |
| `ci-commit.txt` | Created by the gitsign workflow; each run rewrites it so there is something to commit. |
| `.gitignore` | Stops private keys and signature files from being committed by accident. |

## Workflow 1: Signing the container image with a key

**Runs:** every time something is pushed to `main`.

What it does, step by step:

1. Builds the image from `Containerfile`.
2. Pushes it to Docker Hub as `pedrodcp/sigstore-learn_ch2`.
3. Signs the image using a private key stored as a GitHub secret.
4. Checks the signature straight away using `cosign.pub`.

The image is signed by its **digest** (`sha256:…`), not by the `latest` tag. A tag can be moved to a different image at any time, but a digest always means exactly the same content.

### Check it yourself

```bash
cosign verify --key cosign.pub docker.io/pedrodcp/sigstore-learn_ch2:latest
```

If it prints `The signatures were verified against the specified public key`, the image was signed by this repo's key and hasn't been changed.

## Workflow 2: Keyless signing of a file

**Runs:** only when started by hand from the **Actions** tab ("Run workflow").

This one has no key and no secrets. Instead:

1. GitHub gives the job a short-lived identity token (that's what `id-token: write` allows).
2. Sigstore's certificate authority, **Fulcio**, checks that token and issues a certificate that lasts about 10 minutes. The certificate says *which workflow, in which repo, on which commit* did the signing.
3. `cosign` signs `sample.txt` with a temporary key, and the signature is recorded in Sigstore's public log, **Rekor**.
4. The temporary key is thrown away. The signature and certificate are saved as a downloadable artifact called `keyless-signature`.

The certificate expires quickly, but that's fine: the Rekor entry proves the signature was made while the certificate was still valid.

### Check it yourself

Download the `keyless-signature` artifact from a workflow run, then:

```bash
cosign verify-blob --bundle fulcio.bundle \
  --certificate-identity "https://github.com/pedrodcp/cosign-lab/.github/workflows/keyless-blob.yml@refs/heads/main" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  sample.txt
```

Here you don't trust a key. You trust an **identity**: "this file was signed by this workflow, in this repo, on `main`, using a GitHub-issued token".

## Workflow 3: Keyless commit signing with gitsign

**Runs:** only when started by hand from the **Actions** tab ("Run workflow").

[`gitsign`](https://github.com/sigstore/gitsign) does for git commits what Workflow 2 does for files: it signs them with a short-lived Fulcio certificate and records them in Rekor, so no GPG or SSH key is needed.

What it does, step by step:

1. Downloads gitsign v0.18.0 and checks, with `cosign verify-blob`, that the binary was signed by the gitsign project's own release workflow.
2. Tells git to sign commits with gitsign (`gpg.format x509`, `gpg.x509.program gitsign`).
3. Writes `ci-commit.txt` and commits it. gitsign notices it is running in GitHub Actions and uses the job's OIDC token (`id-token: write`), so there is no browser login.
4. Runs `gitsign verify` against the workflow's identity, then pushes the commit to the branch it ran on (this needs `contents: write`).

A push made with the workflow's own `GITHUB_TOKEN` does not start other workflows, so this doesn't trigger Workflow 1.

### Check it yourself

```bash
git pull
gitsign verify \
  --certificate-identity "https://github.com/pedrodcp/cosign-lab/.github/workflows/gitsign-commit.yml@refs/heads/main" \
  --certificate-oidc-issuer "https://token.actions.githubusercontent.com" \
  <commit>
```

GitHub's web page will show these commits as **Unverified**. That's expected: GitHub doesn't trust Sigstore's certificate authority, so `gitsign verify` is the real check.

### Signing my own commits locally

This repo's `.git/config` also signs my local commits with gitsign. There the identity comes from logging in to GitHub in the browser, so the certificate names my GitHub no-reply email instead of a workflow:

```bash
gitsign verify \
  --certificate-identity "11666987+pedrodcp@users.noreply.github.com" \
  --certificate-oidc-issuer "https://github.com/login/oauth" \
  HEAD
```

## How secrets are kept safe

- **No private key is in this repo, and none ever has been.** The signing key for Workflow 1 lives only in GitHub's secret store.
- The workflows use these secrets (the names are public, the values are not):
  - `COSIGN_PRIVATE_KEY` and `COSIGN_PASSWORD`, for signing the image
  - `DOCKER_USERNAME` and `DOCKER_PASSWORD`, where the password is a Docker Hub access token with read and write access only
- Secrets are passed to commands through environment variables, and GitHub hides them as `***` in the logs.
- Each workflow only gets the permissions it needs: `contents: read` for Workflow 1, `contents: read` and `id-token: write` for Workflow 2, and `contents: write` and `id-token: write` for Workflow 3, which has to push its commit.
- `.gitignore` blocks `*.key` files, and GitHub secret scanning and push protection are turned on as a backup.

## Which cosign version CI uses

Both workflows install **cosign v3.1.6**, pinned with the `cosign-release` setting, so CI uses exactly the same version as my local machine. That matters because cosign v2 and v3 write signatures in different bundle formats.

Two details I learned the hard way:

- The installer action's version is **not** the cosign version. `sigstore/cosign-installer@v3` quietly installs cosign **v2**, and it can't install cosign v3 at all. The workflows use installer `v4.1.4` instead.
- The installer checks the cosign download before using it. With v4 it does this keylessly, checking that the binary was signed by the Sigstore project's own identity, which is the same idea as Workflow 2.

## Things I still want to improve

- **Pin the actions to commit SHAs** instead of tags like `@v4`, so they can't change underneath me.
- **Try keyless signing for the container image too**, so Workflow 1 doesn't need a private key at all.

## Good to know

Everything signed here is recorded in Sigstore's public Rekor log. That log can't be edited or deleted. That's the point of it, but it's also why I sign from CI, so that the identity in the log is a workflow URL rather than a personal email address.
