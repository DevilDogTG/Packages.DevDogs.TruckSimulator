# Update channels

Each product has `products/<package id>/channel.json`. Plugins read it from
`https://raw.githubusercontent.com/DevilDogTG/Packages.DevDogs.TruckSimulator/main/products/<package id>/channel.json`
(no sign-in, not counted against the GitHub API limit, cached up to about 5 minutes).

```json
{
  "schema": 1,
  "product": "navigationdash",
  "stable": {
    "version": "1.18.0",
    "tag": "navigationdash-v1.18.0",
    "url": "https://github.com/DevilDogTG/Packages.DevDogs.TruckSimulator/releases/download/navigationdash-v1.18.0/DevDogs.TruckSimulator.NavigationDash-1.18.0.zip",
    "sha256": "<64 hex>",
    "size": 2887800,
    "notes": "https://github.com/DevilDogTG/Packages.DevDogs.TruckSimulator/releases/tag/navigationdash-v1.18.0",
    "published": "2026-12-08"
  },
  "beta": null
}
```

- `stable` is the newest release; `beta` the newest `-dev.N` pre-release, or `null`. A client on the beta channel
  takes the higher version of the two, so a tester on `1.19.0-dev.2` is offered `1.19.0` when it ships.
- `version` is semver without the `v`; `tag` is `<package id>-v<version>`.
- `sha256` and `size` are of the file at `url`; clients must check both before installing.
- Clients ignore fields they do not know, and refuse a `schema` above the one they support.

## Publishing order

1. Create the release `<package id>-v<version>` here (`--prerelease` for `-dev.N`) with the package attached.
2. Download it again and check its SHA-256 against the local file.
3. Only then commit `channel.json` (`stable` or `beta`) on `main`. A channel never points at a missing file.

Tags are never moved or reused. One product's release never edits another product's folder.
