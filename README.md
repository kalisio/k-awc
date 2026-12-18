# k-awc

[![Latest Release](https://img.shields.io/github/v/tag/kalisio/k-awc?sort=semver&label=latest)](https://github.com/kalisio/k-awc/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A [Krawler](https://kalisio.github.io/krawler/) based service to download [METAR](https://en.wikipedia.org/wiki/METAR) and [TAF](https://en.wikipedia.org/wiki/Terminal_aerodrome_forecast) data from the [Aviation Weather Center](https://www.aviationweather.gov/).


> [!IMPORTANT]
> This job has moved to the [`krawler-ekosystem`](https://github.com/kalisio/krawler-ekosystem) monorepo.
>
> Please use and follow the version maintained in [`packages/krawler-awc`](https://github.com/kalisio/krawler-ekosystem/tree/master/packages/krawler-awc) from now on.
>
> This repository is no longer maintained.


<details> <summary>Legacy documentation</summary>

## Description

The **k-awc** jobs allow to scrape data using the [api](https://aviationweather.gov/data/api/) provided by the **Aviation Weather Center**.

The downloaded data are stored within a [MongoDB](https://www.mongodb.com/) database and more precisely in 3 collections:
* `awc-metars` that stores the **METAR** data
* `awc-tafs` that stores the **TAF** data
* `awc-stations` that stores the stations data

All records are stored in [GeoJson](https://fr.wikipedia.org/wiki/GeoJSON) format.

The job is executed according a specific cron expression. By default, every hours.

## Implementation

As far as possible, jobs use the [cache files](https://aviationweather.gov/data/api/#cache).

## Configuration

### stations

| Variable | Description |
|--- | --- |
| `DB_URL` | The mongoDB database URL. The default value is `mongodb://127.0.0.1:27017/awc` |
| `DEBUG` | Enables debug output. Set it to `krawler*` to enable full output. By default it is undefined. |

### metars-tafs

| Variable | Description |
|--- | --- |
| `DATA` | The type of weather dataset to process (metars, tafs). The default value is `metars`. |
| `DB_URL` | The mongoDB database URL. The default value is `mongodb://127.0.0.1:27017/awc` |
| `TTL` | The data time to live. It must be expressed in seconds and the default value is `2592000` (30 days) |
| `DEBUG` | Enables debug output. Set it to `krawler*` to enable full output. By default it is undefined. |

## Deployment

We personally use [Kargo](https://kalisio.github.io/kargo/) to deploy the service.

## Contributing

Please refer to [contribution section](./CONTRIBUTING.md) for more details.

</details>

## License

Licensed under the [MIT license](LICENSE).

Copyright (c) 2017-present [Kalisio](https://kalisio.com)


<a href="https://kalisio.com">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://kalisio.github.io/kalisioscope/kalisio/kalisio-logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://kalisio.github.io/kalisioscope/kalisio/kalisio-logo-light.svg">
    <img alt="Kalisio" src="https://kalisio.github.io/kalisioscope/kalisio/kalisio-logo-light.svg" height="96">
  </picture>
</a>
