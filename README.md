# Check your xyzBoard installer

This page says how to make sure that an xyzBoard installer you downloaded is the one the project
published, whoever gave you the file.

> **No installer has been published with a signature yet.** This notice will be removed once the
> first one has been published and checked.

## What a genuine installer is signed as

```
Identity: https://github.com/kimveasna/xyzBoard/.github/workflows/release-images.yml@refs/tags/v<version>
Issuer:   https://token.actions.githubusercontent.com
```

`<version>` is the version in the file's name, such as `0.11.0`. Nothing else changes from one
version to the next. The first address leads to a private repository, so opening it shows "Not
found": it is a name to compare, not a page to visit.

## How to check

You need two files from the same place, in the same folder:

- `xyzboard-installer-<version>.tar.gz`
- `xyzboard-installer-<version>.tar.gz.sigstore.json`

and [cosign](https://docs.sigstore.dev/cosign/system_config/installation/) version 3 or later. Then,
with your version on the first line:

```sh
VERSION=0.11.0
cosign verify-blob "xyzboard-installer-$VERSION.tar.gz" \
  --bundle "xyzboard-installer-$VERSION.tar.gz.sigstore.json" \
  --certificate-identity "https://github.com/kimveasna/xyzBoard/.github/workflows/release-images.yml@refs/tags/v$VERSION" \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

- **`Verified OK`**: the file is the one the project published for that version.
- **Anything else**: do not unpack or run it. Download it again, and tell whoever gave it to you if
  it still fails.

Copy the command from this page rather than from the page you downloaded from: that is what makes
the check independent.

## What this does not tell you

- Whether a newer version exists.
- Whether files were changed after you unpacked the archive.
