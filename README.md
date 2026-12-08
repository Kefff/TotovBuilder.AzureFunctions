# TotovBuilder.AzureFunctions

Azure Functions generating the data files used by the [Totov Builder](https://www.totovbuilder.com) website.

On a schedule, they fetch the game data from the [Tarkov.dev](https://tarkov.dev) API and the configuration files from Azure Blob Storage, convert them to the Totov Builder model and upload the resulting JSON files to the website storage.

## Tech stack

- .NET 10, Azure Functions v4 (isolated worker model)
- Application Insights
- [FluentResults](https://github.com/altmann/FluentResults)
- Azure Blob Storage access through `AzureBlobStorageManager` from TotovBuilder.Shared
- Tests: xUnit, FluentAssertions, Moq

## Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [Azure Functions Core Tools v4](https://learn.microsoft.com/azure/azure-functions/functions-run-local) (or Visual Studio with the Azure development workload)
- An Azure Storage account containing the configuration files
- The sibling repositories cloned in the same parent folder (they are referenced as projects):

```
TotovBuilder
├── TotovBuilder.AzureFunctions   # This repository
├── TotovBuilder.Model            # https://github.com/Kefff/TotovBuilder.Model
└── TotovBuilder.Shared           # https://github.com/Kefff/TotovBuilder.Shared
```

## Functions

### `GenerateWebsiteData`

Timer trigger. Its schedule is defined by the `TOTOVBUILDER_GenerateWebsiteDataSchedule` setting (NCRONTAB expression, e.g. `0 0 * * * *` for every hour). In Debug, it also runs on startup.

1. Loads the configuration (see [Configuration](#configuration)).
2. Fetches the data in parallel:
   - from Azure Blob Storage: changelog, item categories, Tarkov values, website configuration;
   - from the Tarkov.dev API: items, translations, barters, tasks, traders and season, for each game mode.
3. Uploads the generated files to the website storage:

| File | Content |
|---|---|
| `data/changelog.json` | Changelog |
| `data/items_{language}.json` | Items, one file per language |
| `data/prices_{gameMode}_{language}.json` | Prices (merchants, flea market, barters), one file per game mode and language |
| `data/presets.json` | Weapon presets |
| `data/tarkov-values.json` | Game constants |
| `data/website-configuration.json` | Website configuration |

Game modes are `pvp`, `pve` and `pvp-season`. Prices of `pvp-season` are only fetched while a season is in progress, otherwise the prices of its fallback game mode are used.

The API responses are cached in memory, so each Tarkov.dev path is requested only once per data generation even when several fetchers need it.

## Configuration

The configuration is loaded in two steps:

1. Application settings (`TOTOVBUILDER_*` environment variables) give access to the configuration file stored in Azure Blob Storage and define the schedule of the function.
2. The configuration file is read. It contains the Tarkov.dev API paths, the storage settings, the game modes, the item languages and the execution timeout.

The configuration files are maintained in a private repository and uploaded with [TotovBuilder.Deployer](https://github.com/Kefff/TotovBuilder.Deployer).

### Running locally

Create `src/TotovBuilder.AzureFunctions/local.settings.json` (ignored by git):

```json
{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "<storage connection string or UseDevelopmentStorage=true>",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet-isolated",
    "APPLICATIONINSIGHTS_CONNECTION_STRING": "<optional>",
    "TOTOVBUILDER_AzureBlobStorageConnectionString": "<storage connection string>",
    "TOTOVBUILDER_AzureBlobStorageContainerName": "<container of the configuration files>",
    "TOTOVBUILDER_AzureFunctionsConfigurationBlobName": "<name of the configuration file>",
    "TOTOVBUILDER_GenerateWebsiteDataSchedule": "0 0 * * * *"
  },
  "Host": {
    "LocalHttpPort": 7071,
    "CORS": "*"
  }
}
```

Then start the function app from Visual Studio, or:

```sh
cd src/TotovBuilder.AzureFunctions
func start
```

> [!WARNING]
> When running locally, the generated files are uploaded to the configured storage account. Never use the production storage account.

## Build

```sh
dotnet build src/TotovBuilder.AzureFunctions.sln
```

## Tests

```sh
dotnet test src/TotovBuilder.AzureFunctions.sln --settings .runsettings
```

The solution also includes the TotovBuilder.Model and TotovBuilder.Shared test projects.

To run the tests and generate an HTML coverage report in `TestResults/html`:

```sh
cd scripts
tests-and-coverage.cmd
```

The coverage report requires [ReportGenerator](https://github.com/danielpalme/ReportGenerator) 5.5.11 in the NuGet packages cache (`%UserProfile%\.nuget\packages\reportgenerator`).

These scripts are also available as VS Code tasks (*Tests*, *Coverage*, *Tests & coverage*).

## Deployment

See [TotovBuilder.Deployer](https://github.com/Kefff/TotovBuilder.Deployer).

## Project structure

```
src
├── TotovBuilder.AzureFunctions.sln
├── TotovBuilder.AzureFunctions
│   ├── Abstractions
│   ├── Fetchers          # Tarkov.dev API fetchers and configuration files fetchers
│   ├── Functions         # GenerateWebsiteData
│   ├── Properties        # Resources (log messages)
│   ├── Utils             # Configuration loading, JSON deserialization, translations...
│   ├── Wrappers
│   ├── host.json
│   └── Program.cs        # Dependency injection
└── TotovBuilder.AzureFunctions.Test
```

## License

[CC BY-NC-SA 4.0](LICENSE)
