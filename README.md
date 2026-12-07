# CHEESE Registry

Public community package registry for the nEXE CHEESE package manager.

## Publish a package

1. Publish your `.fdf` file as a GitHub Release asset.
2. Calculate its SHA256 hash.
3. Open the Issues tab.
4. Select **Publish a CHEESE package**.
5. Submit the package metadata.

The registry automatically validates and publishes submissions.

## Package format

Each package has a JSON file in `packages/`.

Package archives are hosted by their authors. This repository stores metadata and download URLs.

## Security

The registry validates metadata and SHA256 format.
SHA256 verification by the package manager is still required before installation.
