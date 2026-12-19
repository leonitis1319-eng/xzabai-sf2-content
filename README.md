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
        └── SF2Catalog.xml                 # Catalog draft / published metadata
```

### `shadowfight/data/packss/`

This is the staging directory for package files prepared for publication. Keep release-ready files directly in this directory, not inside `dev/`.

The `.dz` files are attached to a GitHub Release; they are not committed to the repository's Git history. This keeps the repository small while Releases hold the downloadable assets.

### `shadowfight/data/packss/dev/`

This folder is reserved for development and test `.dz` files. These files must never be attached to a public Release unless they have been reviewed and deliberately promoted to the parent `packss/` staging directory.

All `.dz` files are ignored by Git, including both development inputs and release staging files. The folder guide files remain versioned so the structure is visible in GitHub.

### `shadowfight/data/SF2Catalog.xml`

This is the catalog location. The catalog describes available content and version metadata. The catalog schema and final download URLs must be validated before this file is used by the game.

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
8. Update `shadowfight/data/SF2Catalog.xml` only after the catalog schema and asset URLs are confirmed.

Every file published must be content that the project has permission to redistribute.

## Important

This repository stores content-distribution metadata and Release assets, not the XZABAI application source code.
