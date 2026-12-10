# Minecraft server

**A server my friends can join, whatever they play on.**

## The idea

I wanted to play Minecraft with friends, but some are on Java, some are on
Bedrock and not everyone has the same version. This lets all of them join the
same server. It runs on Ubuntu with Docker, and uses playit.gg so I don't have
to open any ports on my router.

| Part | What it does |
| --- | --- |
| [itzg/minecraft-server](https://github.com/itzg/docker-minecraft-server) | The actual server (Paper), with Java already in it |
| Geyser + Floodgate | Lets Bedrock players join without buying Java |
| ViaVersion | Lets people on newer versions join |
| ViaBackwards + ViaRewind | Lets people on older versions join |
| [playit.gg](https://playit.gg) | Gives your friends an address to connect to |

## 0. Install Docker (only once)

Skip this if `docker --version` already works.

```bash
sudo apt update && sudo apt install -y docker.io
```

## 1. Make the server (only once)

Running this means you accept the [Minecraft EULA](https://www.minecraft.net/eula).

```bash
sudo docker run -d --name mc -p 25565:25565 -p 19132:19132/udp -e EULA=TRUE -e TYPE=PAPER -e VERSION=LATEST -e MEMORY=4G -v mc-data:/data --restart unless-stopped itzg/minecraft-server
```

Want a specific version? Change `VERSION=LATEST` to the number.
Want more or less RAM? Change `MEMORY=4G`.

The first start takes a few minutes. Watch it and wait until you see `Done`
(Ctrl+C to get out):

```bash
sudo docker logs -f mc
```

## 2. Add the plugins

Make a folder for them:

```bash
mkdir -p ~/mc-plugins && cd ~/mc-plugins
```

Download Geyser and Floodgate:

```bash
wget -O Geyser-Spigot.jar https://download.geysermc.org/v2/projects/geyser/versions/latest/builds/latest/downloads/spigot
```

```bash
wget -O floodgate-spigot.jar https://download.geysermc.org/v2/projects/floodgate/versions/latest/builds/latest/downloads/spigot
```

Then download [ViaVersion](https://modrinth.com/plugin/viaversion),
[ViaBackwards](https://modrinth.com/plugin/viabackwards) and
[ViaRewind](https://modrinth.com/plugin/viarewind) (get the Paper `.jar` files)
and put them in `mc-plugins` too.

Copy them all into the server:

```bash
for f in ~/mc-plugins/*.jar; do sudo docker cp "$f" mc:/data/plugins/; done
```

Let the server use them:

```bash
sudo docker exec mc chown -R 1000:1000 /data/plugins
```

Restart:

```bash
sudo docker restart mc
```

## 3. Set up playit.gg (only once)

Make a Docker agent on [playit.gg](https://playit.gg), copy its secret key and
put it where it says `YOUR_SECRET_KEY`:

```bash
sudo docker run -d --name playit --network container:mc -e SECRET_KEY=YOUR_SECRET_KEY --restart unless-stopped ghcr.io/playit-cloud/playit-agent
```

Then add two tunnels on their website:

| Tunnel type | Local address |
| --- | --- |
| Minecraft Java | `127.0.0.1:25565` |
| Minecraft Bedrock | `127.0.0.1:19132` |

Each one gives you an address. Send your friends the Java or Bedrock one,
depending on what they play.

## Commands you'll actually use

Start:

```bash
sudo docker start mc playit
```

Stop:

```bash
sudo docker stop playit mc
```

See what the server's doing (Ctrl+C to get out):

```bash
sudo docker logs -f mc
```

Type server commands, like `op YourName`:

```bash
sudo docker exec -i mc rcon-cli
```

## Changing settings

The settings files are inside the container under `/data`:

| File | What it changes |
| --- | --- |
| `server.properties` | Difficulty, player limit, whitelist |
| `plugins/Geyser-Spigot/config.yml` | Bedrock connections |
| `plugins/floodgate/config.yml` | Bedrock logins |
| `config/` | Performance |

Copy one out, edit it, put it back and restart:

```bash
sudo docker cp mc:/data/server.properties .
```

```bash
sudo nano server.properties
```

```bash
sudo docker cp server.properties mc:/data/server.properties
```

```bash
sudo docker exec mc chown 1000:1000 /data/server.properties
```

```bash
sudo docker restart mc
```

## Changing the version or RAM

Delete the containers, then do steps 1 and 3 again. Your world and plugins are
safe, because they're stored separately in `mc-data`.

```bash
sudo docker rm -f playit mc
```

Back up your world before switching game versions.

## Don't share these

Never upload your playit.gg secret key or Floodgate's `key.pem`.
