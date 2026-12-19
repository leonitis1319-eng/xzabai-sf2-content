# xzabai-sf2-content

Content distribution repository for authorized Shadow Fight 2 packages used by XZABAI.

## Directory layout

```text
xzabai-sf2-content/
└── shadowfight/
    └── data/
        ├── packss/
        │   ├── <release-ready DZ files>   # Local staging area for Release assets
        │   └── dev/
        │       └── <development DZ files> # Local-only test files
        │
        └── SF2Catalog.xml                 # Bundle catalog
```

### `shadowfight/data/packss/`

This is the staging directory for package files prepared for publication. Keep release-ready files directly in this directory, not inside `dev/`.

The `.dz` files are attached to a GitHub Release; they are not committed to the repository's Git history. This keeps the repository small while Releases hold the downloadable assets.

### `shadowfight/data/packss/dev/`

This folder is reserved for development and test `.dz` files. These files must never be attached to a public Release unless they have been reviewed and deliberately promoted to the parent `packss/` staging directory.

All `.dz` files are ignored by Git, including both development inputs and release staging files. The folder guide files remain versioned so the structure is visible in GitHub.

### `shadowfight/data/SF2Catalog.xml`

The catalog contains only content declarations:

- `Bundles`: available bundle records and their metadata.
- `Requires`: bundles required by this catalog.

A `Bundle` may specify `Name`, `Url`, `Version`, `ReleaseDate`, `Active`, and `Update`. The optional `Path` attribute identifies a logical asset path, while `MinVersion` can express a minimum compatible game version for optional content.

Runtime/system configuration does **not** belong in this XML. Settings such as the catalog endpoint, request timeout, enable/disable switches, cache behavior, and update policy are owned by the XZABAI native library (`.so`).

The catalog currently contains provisional URLs (`https://semurlainda`). Replace them with verified public Release asset URLs before using it for real downloads.

## DZ preparation tool

Place `prepare_dz_catalog.py` in the repository root and run it from there:

```powershell
py -3 prepare_dz_catalog.py
```

The tool reads `shadowfight/data/packss/dev/`, copies the DZ files into
`shadowfight/data/packss/`, calculates SHA-256 and byte sizes, writes
`manifest.csv`, and generates `shadowfight/data/SF2Catalog.xml`.

By default, it requires all 14 bundles in `Requires` to be present before
writing the production catalog. For partial local testing only, run:

```powershell
py -3 prepare_dz_catalog.py --allow-incomplete
```

That mode writes `SF2Catalog.preview.xml`, not the production catalog.
The tool generates URLs for the chosen Release tag but does not upload files.
Create the Release, attach the prepared DZ assets and manifest, verify a
download URL, and only then publish the generated catalog.

Default version/tag: `2.8.5` / `sf2-2.8.5-android-r1`.
For a later publication revision, specify a new tag, for example:
`--release-tag sf2-2.8.5-android-r2`.

## Release naming

Use one public Release per game version, platform, and publication revision.

Recommended tag:

`sf2-2.8.5-android-r1`

Examples:
- `sf2-2.8.5-android-r1`
- `sf2-2.8.5-android-r2` (replacement publication)
- `sf2-2.6.0-android-r1` (different game data version)

Do not replace assets in an existing published revision. Create a new revision tag so already published download URLs remain stable.

## Bundle asset filenames

Use lowercase names in this format:

`<bundle>_<HH-MM-SS>_<DD_MM_YYYY>_android.dz`

Example:

`zone_1_17-24-36_07_09_2025_android.dz`

Keep the canonical bundle name in the catalog (for example, `ZONE_1`) even though the downloadable filename is lowercase.

## Public Release contents

Attach all intended `.dz` files for the same game version and platform directly to one Release. Attach a `manifest.csv` to the same Release.

The manifest should record:
- canonical bundle name;
- exact asset filename;
- platform;
- game/data version;
- file size in bytes;
- SHA-256 digest;
- publication timestamp.

The manifest is an audit record for maintainers. The game does not need to download it unless a future design explicitly requires that.

## Publication workflow

1. Place test/source files in `shadowfight/data/packss/dev/`.
2. Test and validate the files without modifying the originals.
3. Promote approved copies to `shadowfight/data/packss/`.
4. Check filenames, sizes, and SHA-256 hashes.
5. Create a new Release with the correct version/platform/revision tag.
6. Attach the release-ready `.dz` files and `manifest.csv`.
7. Test a direct download URL.
8. Update the `Url` attributes in `shadowfight/data/SF2Catalog.xml` only after the Release assets are published and verified.

Every file published must be content that the project has permission to redistribute.

## Important

This repository stores content-distribution metadata and Release assets, not the XZABAI application source code.
