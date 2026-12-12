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

## How secrets are kept safe

- **No private key is in this repo, and none ever has been.** The signing key for Workflow 1 lives only in GitHub's secret store.
- The workflows use these secrets (the names are public, the values are not):
  - `COSIGN_PRIVATE_KEY` and `COSIGN_PASSWORD`, for signing the image
  - `DOCKER_USERNAME` and `DOCKER_PASSWORD`, where the password is a Docker Hub access token with read and write access only
- Secrets are passed to commands through environment variables, and GitHub hides them as `***` in the logs.
- Each workflow only gets the permissions it needs (`contents: read`, plus `id-token: write` for the keyless one).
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
