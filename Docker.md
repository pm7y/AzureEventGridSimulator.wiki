# Docker

There's a published image available on [Docker Hub](https://hub.docker.com/r/pmcilreavy/azureeventgridsimulator) called `pmcilreavy/azureeventgridsimulator:latest`.

The image is not configured with any topics or subscribers. The configuration can be passed in via command line environment variables or via a JSON file.

## Docker Run

Here's an example of running a container and passing in the configuration via environment variables to create 1 topic with 2 HTTP subscribers.

```bash
docker run \
    --detach \
    --publish 60101:60101 \
    -v $(pwd)/docker:/aegs \
    -e ASPNETCORE_ENVIRONMENT=Development \
    -e ASPNETCORE_Kestrel__Certificates__Default__Path=/aegs/azureEventGridSimulator.pfx \
    -e ASPNETCORE_Kestrel__Certificates__Default__Password=Y0urSup3rCrypt1cPa55w0rd! \
    -e TZ=Australia/Brisbane \
    -e AEGS_topics__0__name=ExampleTopic \
    -e AEGS_topics__0__port=60101 \
    -e AEGS_topics__0__key=TheLocal+DevelopmentKey= \
    -e AEGS_topics__0__subscribers__http__0__name=RequestCatcherSubscription \
    -e AEGS_topics__0__subscribers__http__0__endpoint=https://azureeventgridsimulator.requestcatcher.com/ \
    -e AEGS_topics__0__subscribers__http__0__disableValidation=true \
    -e AEGS_topics__0__subscribers__http__1__name=AzureFunctionSubscription \
    -e AEGS_topics__0__subscribers__http__1__endpoint=http://host.docker.internal:7071/runtime/webhooks/EventGrid?functionName=ExampleFunction \
    -e AEGS_topics__0__subscribers__http__1__disableValidation=true \
    -e AEGS_Serilog__MinimumLevel__Default=Verbose \
    pmcilreavy/azureeventgridsimulator:latest
```

> **Note:** .NET configuration keys are case-insensitive, so `AEGS_topics__0__name` and `AEGS_Topics__0__name` both work. Only the `AEGS_` prefix itself must be present.

## Publishing Ports

Publish each topic's port on the same host port, as the example does with `--publish 60101:60101` for a topic on port `60101`. The validation URL that the simulator sends to HTTP subscribers (`https://<address>:<port>/validate?id=...`) is built from the topic's configured `port`, not the published host port, so with `--publish 8443:60101` a subscriber that follows it through the Docker host can't complete the validation handshake.

Events posted through a remapped port still reach the topic, because the simulator picks the topic by the port the connection arrives on inside the container. Subscribers with `disableValidation` set to `true` aren't sent a validation URL.

## Creating a Certificate

To create a certificate file suitable for use with Docker:

```bash
dotnet dev-certs https --export-path ./docker/azureEventGridSimulator.pfx --password Y0urSup3rCrypt1cPa55w0rd!

# The container runs as UID 1654 and dev-certs exports the file as 0600
chmod a+r ./docker/azureEventGridSimulator.pfx
```

## Container User and File Permissions

The image runs as the non-root `app` user (UID `1654`), not as root. Inside the image, the `/app` folder and the default dead-letter folder `/app/dead-letters` belong to that user. Bind mounts keep their host ownership and permissions, so on Linux hosts (Docker Desktop on macOS and Windows usually handles this for you):

- Certificates and config files you mount must be **readable** by UID 1654. A `.pfx` that only your host user can read (mode `0600`) fails to load, and `dotnet dev-certs https --export-path` writes exactly that on Linux and macOS; make it readable, e.g. `chmod a+r docker/azureEventGridSimulator.pfx` (the block above does this).
- Dead-letter and log folders you mount must be **writable** by UID 1654, e.g. `mkdir -p dead-letters && sudo chown 1654 dead-letters`, then `-v $(pwd)/dead-letters:/app/dead-letters`. If the folder isn't writable, the dead-letter file is not written and the simulator only logs an error.
- Alternatively, run the container as your own user with `--user "$(id -u):$(id -g)"`. That user can't write to the image's own `/app/dead-letters`, so mount a dead-letter folder as shown above.

Topic ports below 1024 need extra privileges on some container runtimes (Docker Engine 20.10+ allows them), so prefer ports above 1024.

See [Retry and Dead-Letter](Retry-and-Dead-Letter) for the dead-letter settings.

## Docker Compose

There is a `docker-compose.yml` file in the `docker/` folder that you can use to build and run the simulator along with Azure emulators for local development.

```bash
cd docker
docker compose up --build --detach
```

From the repository root, `./docker/docker-compose-up.sh` does the same and also recreates any containers that already exist. `./docker/docker-compose-down.sh` stops and removes the containers, along with their network and volumes.

### Included Services

The Docker Compose setup includes:

| Service                        | Description                                                                |
|--------------------------------|----------------------------------------------------------------------------|
| Azure Event Grid Simulator     | The main simulator                                                         |
| Azure Service Bus Emulator     | For testing Service Bus subscribers locally                                |
| Azure Event Hubs Emulator      | For testing Event Hub subscribers locally                                  |
| Azurite                        | Azure Storage emulator (required by Event Hubs emulator, also for Storage Queue subscribers) |
| SQL Server                     | Required by the Service Bus emulator                                       |
| Seq                            | Structured log viewer (accessible at http://localhost:8081)                |

### Configuration File

See `docker/appsettings.docker.json` for an example configuration with HTTP, Service Bus, Storage Queue, and Event Hub subscribers.

## Related Topics

- [Configuration](Configuration) - Complete configuration reference
- [Topics](Topics) - HTTPS certificate setup
