# xzabai-sf2-content

Distribution repository for authorized Shadow Fight 2 content bundles used by XZABAI.

## Repository responsibilities

- Keep release metadata and distribution guidance here.
- Keep development/test inputs separate from public releases.
- Publish downloadable `.dz` bundles as **GitHub Release assets**.
- Keep the live catalog as a normal text file in the repository (planned path: `catalog/updateCatalog.xml`).
- Do not store large `.dz` files in the Git history.

## Directory layout

```text
development/
└── dz/                 # Local-only test/source DZ files (Git-ignored)

publish/
└── android/            # Local staging copies prepared for an Android release (Git-ignored)

catalog/
└── updateCatalog.xml   # Public catalog metadata (to be added after its schema is finalized)
```

The `development/dz/` and `publish/` folders are working directories on the developer's computer. Their `.dz` contents are ignored by Git and are not uploaded to this public repository.

## Development workflow

1. Put test/source `.dz` files in `development/dz/`.
2. Keep source filenames and original files unchanged.
3. Generate renamed copies, hashes, sizes, and a manifest for the candidate publication.
4. Review the copies in `publish/android/`.
5. Test the candidate files locally before creating a public Release.

Never use a Git commit to publish development/test `.dz` files.

## Release naming

Use one public Release per game version, platform, and publication revision.

Recommended tag:

`sf2-2.8.5-android-r1`

Examples:
- `sf2-2.8.5-android-r1`
- `sf2-2.8.5-android-r2` (replacement publication)
- `sf2-2.6.0-android-r1` (different game data version)

Do not overwrite an older Release to publish changed files. Create a new revision tag so previously published URLs remain stable.

## Bundle asset filenames

Use lowercase names in this format:

`<bundle>_<HH-MM-SS>_<DD_MM_YYYY>_android.dz`

Example:

`zone_1_17-24-36_07_09_2025_android.dz`

The timestamp is the publication timestamp used by the preparation script. Keep the bundle's canonical name in the catalog (for example, `ZONE_1`), even though the downloadable filename is lowercase.

## Public Release contents

Attach all Android `.dz` files for the same game version and publication revision directly to **one Release**. Do not create a separate Release for each bundle. Attach `manifest.csv` to that same Release.

The manifest should contain at least:

- bundle name;
- exact asset filename;
- platform;
- game/data version;
- file size in bytes;
- SHA-256 digest;
- publication timestamp.

The manifest is an audit record for maintainers. The game does not need to download it unless a future design explicitly requires that.

## Catalog

The planned stable catalog location is:

`catalog/updateCatalog.xml`

After the catalog schema and URL rules are finalized, the catalog can reference each asset through its versioned Release download URL.

## Publication checklist

1. Prepare copies of the original `.dz` files; do not rename or delete the source files.
2. Check every asset filename, byte size, and SHA-256 value.
3. Confirm each individual asset is below GitHub's 2 GiB per-file Release limit.
4. Confirm that the candidate passed development testing.
5. Create a new public Release with the correct tag.
6. Attach all intended `.dz` files and `manifest.csv` to that one Release.
7. Test one direct download URL before updating the catalog.
8. Publish only content that the project has permission to redistribute.

## Important

This repository is for Release assets and catalog metadata, not for the XZABAI application source code. Keep application code in its own repository.
