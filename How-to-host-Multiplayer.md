## Methods:
[**Free Method (Simplest method)**](#free-method-simplest-method)<br>
<br>
[**Own dedicated server (Minecraft server hoster)**](#own-dedicated-server-minecraft-server-hoster)<br>
<br>
[**Linux root server (Docker)**](#linux-root-server-docker)

# Free Method (Simplest method)
The Modpack contains a mod called "World Host".
This mod has a server that your client connects to, this server is used to communicate with other clients using World Host.

1. Open a single player world.
2. Add your friend like in the following:

    1. <details open><summary>Hit the [esc] key on your keyboard and press "World host online".</summary><img src="https://github.com/user-attachments/assets/3e101319-23a0-439b-a56d-8faacc603eac" width="500px"></details>
       
    2. <details><summary>Press the "Friends" button on the bottom left.</summary><img src="https://github.com/user-attachments/assets/23226c36-9d6f-45db-a015-5c7e77fb15fc" width="500px"></details>
       
    3. <details><summary>Add your friend(s) and let them add you back.</summary><img src="https://github.com/user-attachments/assets/855c9d7c-a6aa-4036-97c9-aad09895e7fc" width="500px"></details>
3. <details open><summary>Open your world like you would with open to LAN but now that button is called "Open to Friends".</summary><img src="https://github.com/user-attachments/assets/829156eb-8961-4ff4-8491-5e1ac693d9db" width="400px"><img src="https://github.com/user-attachments/assets/bb723bc6-32bc-4925-9372-5c49069bd62f" width="400px"></details>
4. Now your friend(s) can join over the **main menu** on the "**Multiplayer**" button and then on the "**Friends**" button on the top right. I don't have enough friends to show you though.

# Own dedicated server (Minecraft server hoster)
**Your server needs 4GB RAM or higher. A few CPU cores would also be great.**<br>
The steps can be slightly diefferent depending on your Minecraft server hoster.<br>
<br>
[**📦Download server Jar here📦**](https://github.com/vaporvee/BoundlessHorizons/releases/latest/download/boundless-server.jar)
<br><br>
## "There is an option to upload a custom jar file"
1. Just upload it to your Minecaft server hoster.
2. Make sure the Java version 22 is selected (or make it be recognized as Minecraft 1.21.1).
3. Start your server!

If your server hoster didn't already make you do this you have to
<details><summary>accept the eula (Click here for info)</summary>
1. Edit your "eula.txt" in your server files. There is an option "eula=false" set it to "eula=true".
</details>

If that didn't work ask your server support or try the next section.
## "There is no option to upload a custom jar file"
1. Create a normal 1.21.1 Minecraft server like you would normally do.
2. Find your FTP Login data and download [WinSCP](https://winscp.net/eng/download.php) or any other FTP client.
3. In your FTP client you put in your Login credentials.<br>
Now you should have access to your Minecraft server's files. 
4. Look for a **`.jar`** file which looks like it gets launched by your Minecraft server hoster when you start the server. (probably something like `server.jar` or `minecraft-server.jar` or something similar).
5. **Copy its full filename** and **rename** our downloaded boundless-server.jar with the **exact same copied name** so the hoster thinks its the same file.
6. Delete the .jar on your server and replace it with our renamed boundless server.
7. Start your server!

If your server hoster didn't already make you do this you have to
<details><summary>accept the eula. (Click here for info)</summary>
1. Edit your "eula.txt" in your server files. There is an option "eula=false" set it to "eula=true".
</details>

## "There is an option to just select a modrinth modpack"
1. Select the Boundless Horizons modpack (Slug:"boundless"/ID:"ScTwzzH2")
2. Remove the following mods:<br>
"Sounds"<br>
Sodium extra<br>
Watermedia<br>
World Host<br>
3. Start your server!

# Linux root server (Docker)
## Requirement:
- [Docker with Docker Compose Plugin](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository)
## Installation
1. Create a new directory.
2. Create a file called `docker-compose.yml` with the following contents:
```yml
services:
  mc:
    container_name: boundless-mc
    image: itzg/minecraft-server
    tty: true
    stdin_open: true
    restart: always
    ports:
      - "25565:25565"
      - "24454:24454/udp"
    environment:
      EULA: "TRUE"
      MEMORY: "4g"
      MOD_PLATFORM: MODRINTH
      MODRINTH_MODPACK: ScTwzzH2
      MODRINTH_EXCLUDE_FILES: |
        sound
        sodium-extra
        watermedia
        world-host
        better-modlist
        better-ping-display-fabric
      MODRINTH_OVERRIDES_EXCLUSIONS: |
        resourcepacks/*
        shaderpacks/*
      SERVER_NAME: "A Boundless Horizons Modpack Server"
      MOTD: "§2A§6 Boundless §1Horizons §2Modpack Server"
      ICON: "https://raw.githubusercontent.com/vaporvee/BoundlessHorizons/refs/heads/main/assets/icon.png"
      DIFFICULTY: "NORMAL"
      SPAWN_PROTECTION: "0"
    volumes:
      # attach the relative directory 'data' to the container's /data path
      - ./data:/data
```
3. Run docker compose up -d in that directory.
4. Server should now be installing and then starting!

**Open the Minecraft Server console:**
```sh
docker attach boundless-mc
```
<br>

**Follow the logs of the container:**
```sh
docker compose logs -f
```
**Check container status:**
```sh
docker compose ps
```
**Force stop the container:**
```sh
docker compose stop
```

More information about that Docker Image: https://docker-minecraft-server.readthedocs.io/
