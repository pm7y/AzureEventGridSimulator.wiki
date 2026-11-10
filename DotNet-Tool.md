The simulator can be installed and run as a global or local .NET tool.

## Installation

### Global Installation

Install the tool globally to make it available from any directory:

```bash
dotnet tool install -g AzureEventGridSimulator
```

Run it:

```bash
azure-eventgrid-simulator
```

### Local Installation

Install the tool locally within a project:

```bash
dotnet new tool-manifest
dotnet tool install AzureEventGridSimulator
```

Run it:

```bash
dotnet tool run azure-eventgrid-simulator
```

## Updating

### Global Tool

```bash
dotnet tool update -g AzureEventGridSimulator
```

### Local Tool

```bash
dotnet tool update AzureEventGridSimulator
```

## Uninstalling

### Global Tool

```bash
dotnet tool uninstall -g AzureEventGridSimulator
```

### Local Tool

```bash
dotnet tool uninstall AzureEventGridSimulator
```

## Configuration

The tool reads configuration from several sources (in order of precedence, highest first):

1. Command-line arguments
2. Environment variables (with `AEGS_` or `ASPNETCORE_` prefix)
3. Custom config file specified via `--ConfigFile`
4. `appsettings.{Environment}.json` in the current directory
5. `appsettings.json` in the current directory

### Using appsettings.json

Create an `appsettings.json` file in the directory where you run the tool:

```json
{
  "topics": [
    {
      "name": "MyTopic",
      "port": 60101,
      "key": "TheLocal+DevelopmentKey=",
      "subscribers": [
        {
          "name": "MySubscriber",
          "endpoint": "http://localhost:7071/api/MyFunction",
          "disableValidation": true
        }
      ]
    }
  ]
}
```

### Using a Custom Config File

```bash
azure-eventgrid-simulator --ConfigFile=/path/to/my-config.json
```

### Using Environment Variables

Environment variables use the `AEGS_` prefix with `__` as the hierarchy separator:

```bash
export AEGS_topics__0__name=MyTopic
export AEGS_topics__0__port=60101
export AEGS_topics__0__key="TheLocal+DevelopmentKey="
export AEGS_topics__0__subscribers__http__0__name=MySubscriber
export AEGS_topics__0__subscribers__http__0__endpoint=http://localhost:7071/api/events
export AEGS_topics__0__subscribers__http__0__disableValidation=true
azure-eventgrid-simulator
```

## Runtime Requirements

From 6.0 the tool targets `net10.0` and needs the .NET 10 runtime. It runs on the latest installed .NET 10 patch. If no .NET 10 runtime is installed, it rolls forward to the next newer major version, such as .NET 11 (`RollForward: Major`). It's built and tested against .NET 10.

Version 5.x supports .NET 8, 9 and 10. If you're on .NET 8 or 9, stay on a 5.x release.

Older tool versions don't roll forward to a newer major version on their own. On a machine that only has a newer runtime, install them with `--allow-roll-forward` (needs the .NET 9 SDK or later), or set `DOTNET_ROLL_FORWARD=Major` when you run the tool:

```bash
dotnet tool install -g AzureEventGridSimulator --version 5.1.0 --allow-roll-forward

# Or, per run
DOTNET_ROLL_FORWARD=Major azure-eventgrid-simulator
```

## Comparison with Other Deployment Options

| Feature | .NET Tool | Docker | Aspire |
|---------|-----------|--------|--------|
| Installation | `dotnet tool install` | `docker pull` | NuGet package in your AppHost |
| Configuration | appsettings.json | Environment variables | AppHost code |
| Azure Emulators | Manual setup | Docker Compose | Automatic |
| Observability | Serilog | Serilog + Seq | Aspire Dashboard |
| Best for | Quick local testing | CI/CD pipelines | Full local dev |

## Troubleshooting

### Tool Not Found After Installation

Ensure the .NET tools directory is in your PATH:

- Windows: `%USERPROFILE%\.dotnet\tools`
- macOS/Linux: `~/.dotnet/tools`

### Configuration Not Loading

1. Verify `appsettings.json` is in the current working directory
2. Check JSON syntax is valid
3. Try using `--ConfigFile` with an absolute path

### Port Already in Use

If you see a port binding error, another process is using the configured port. Either:

- Stop the other process
- Change the topic port in configuration

## Related Topics

- [Configuration](Configuration) - Full configuration reference
- [Docker](Docker) - Container deployment
- [Aspire](Aspire) - Add the simulator to an Aspire AppHost
