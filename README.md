# Minecraft server

A Minecraft server on Ubuntu with Docker: Java and Bedrock crossplay, support for
newer and older game versions, and a playit.gg tunnel so no port forwarding is
needed.

| Part | What it does |
| --- | --- |
| [itzg/minecraft-server](https://github.com/itzg/docker-minecraft-server) | Runs a Paper server, Java included |
| Geyser + Floodgate | Lets Bedrock players join without a Java account |
| ViaVersion | Lets newer game versions join |
| ViaBackwards + ViaRewind | Lets older game versions join |
| [playit.gg](https://playit.gg) | Public address for your friends |

## 0. Install Docker (once)

Skip this if `docker --version` already works.

```bash
sudo apt update && sudo apt install -y docker.io
```

## 1. Create the server (once)

Running this accepts the [Minecraft EULA](https://www.minecraft.net/eula).

```bash
sudo docker run -d --name mc -p 25565:25565 -p 19132:19132/udp -e EULA=TRUE -e TYPE=PAPER -e VERSION=LATEST -e MEMORY=4G -v mc-data:/data --restart unless-stopped itzg/minecraft-server
```

To use a specific game version, change `VERSION=LATEST` to the version number.
Change `MEMORY=4G` to give it more or less RAM.

## 2. Add the plugins

Download Geyser and Floodgate:

```bash
wget -O Geyser-Spigot.jar https://download.geysermc.org/v2/projects/geyser/versions/latest/builds/latest/downloads/spigot
```

```bash
wget -O floodgate-spigot.jar https://download.geysermc.org/v2/projects/floodgate/versions/latest/builds/latest/downloads/spigot
```

Download the `.jar` files for [ViaVersion](https://modrinth.com/plugin/viaversion),
[ViaBackwards](https://modrinth.com/plugin/viabackwards) and
[ViaRewind](https://modrinth.com/plugin/viarewind) into the same folder.

Move them into the server (run this from a folder that holds only these `.jar`
files):

```bash
for f in *.jar; do sudo docker cp "$f" mc:/data/plugins/; done
```

Restart to load them:

```bash
sudo docker restart mc
```

## 3. Connect playit.gg (once)

Create a Docker agent on [playit.gg](https://playit.gg), copy its secret key and
paste it in place of `YOUR_SECRET_KEY`:

```bash
sudo docker run -d --name playit --network container:mc -e SECRET_KEY=YOUR_SECRET_KEY --restart unless-stopped ghcr.io/playit-cloud/playit-agent
```

Then add two tunnels on the website:

| Tunnel type | Local address |
| --- | --- |
| Minecraft Java | `127.0.0.1:25565` |
| Minecraft Bedrock | `127.0.0.1:19132` |

## Everyday commands

Start:

```bash
sudo docker start mc playit
```

Stop:

```bash
sudo docker stop playit mc
```

Watch the server log (Ctrl+C to leave):

```bash
sudo docker logs -f mc
```

Open the server console, for commands such as `op YourName`:

```bash
sudo docker exec -i mc rcon-cli
```

## Config files

They live inside the container under `/data`:

| File | Controls |
| --- | --- |
| `server.properties` | Difficulty, player limit, whitelist |
| `plugins/Geyser-Spigot/config.yml` | Bedrock connections |
| `plugins/floodgate/config.yml` | Bedrock logins |
| `config/` | Paper performance settings |

Copy one out, edit it, copy it back, then restart:

```bash
sudo docker cp mc:/data/server.properties .
```

```bash
nano server.properties
```

```bash
sudo docker cp server.properties mc:/data/server.properties
```

```bash
sudo docker restart mc
```

## Changing the setup

To change the version or memory, remove the containers and run steps 1 and 3
again. The world and plugins are kept in the `mc-data` volume.

```bash
sudo docker rm -f playit mc
```

Back up your world before moving to a different game version.

## Keep private

Never commit your playit.gg secret key or Floodgate's `key.pem`.
