# Packages.DevDogs.TruckSimulator

Release and beta packages for the **DevDogs.TruckSimulator** family of SimHub add-ons for Euro Truck Simulator 2 and
American Truck Simulator. This repository holds downloads only; there is no source code here.

| Product | Package id | What it is | Requires |
|---|---|---|---|
| [DevDogs.TruckSimulator](products/trucksimulator/) | `trucksimulator` | SimHub plugin: extra truck, job, radar and unit properties | SimHub 9.x |
| [Navigation Dash](products/navigationdash/) | `navigationdash` | SimHub plugin + web dash: routing, turn-by-turn and lane guidance on a tablet | SimHub 9.x, DevDogs.TruckSimulator |
| [Trucker Information](products/truckerinformation/) | `truckerinformation` | SimHub dashboard | SimHub 9.x, DevDogs.TruckSimulator |

## Download

Open [Releases](../../releases) and pick the newest release of your product. Release tags carry the package id:
`navigationdash-v1.18.0`, `trucksimulator-v1.8.0`, `truckerinformation-v2.4.0`. Tags ending in `-dev.N` are
pre-releases (beta) for testers.

Each product's folder has its install steps. Plugins that update themselves read
`products/<package id>/channel.json` in this repository.

## Problems and ideas

Open an [issue](../../issues) and pick the product's label. Include the product version and, for the plugins, the
SimHub log if something failed.

## License

See [LICENSE.md](LICENSE.md). A package that ships its own license file is covered by that file.
