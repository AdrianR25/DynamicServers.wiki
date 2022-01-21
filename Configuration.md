# Configuration
This page covers all settings of the _config.yml_ file.

## Default Config.yml
```
api:
  url: "http://pterodactyl.local"
  application-key: ""
  user-key: ""

allocations:
  ip: "192.168.1.56"
  port-range: "25665-25699"

server-templates:
  example1:
    display-name: "Example 1"
    max-servers: 3
    server-settigs:
      core-details:
        owner-id: 2
        name: "{username}`s server"
      allocation-management:
        node-id: 1
        allocations: 1
      application-feature-limits:
        backup-limit: 1
      resource-management:
        memory: 128
        swap: 0
        disk-space: 512
        block-io-weight: 500
        cpu-limit: 100
        cpu-pinning: null #"0-1,3"
        enable-oom: false
      egg-id: 1
      docker-image: "ghcr.io/pterodactyl/yolks:java_17"
    backup-settings:
      cronjob-syntax: "*/5 * * *"
      ignore:
        - "server.jar"
        - "/logs"
```
### API
#### • url
`url: <string>`  
Is the URL where the API is hosted. This is normally the same url as the panel.
#### • application-key
`application-key: <string>`  
This key is used for things like creating and deleting servers and allocations, suspending, unsuspending and deleting servers, etc.  
You can generate this key in https://panel.url/admin/api  
For now, all permissions need to be read & write. Specific permissions will be added here in the future.
#### • user-key
`user-key: <string>`  
This key is used for things like creating schedules (for backups), changing the power status, etc.  
You can generate this key in https://panel.url/account/api.  
It is recommended to create a user just for Dynamic Servers (no administrator permissions are needed).

---
### ALLOCATIONS
Dynamic Servers creates allocations for each server.
#### • ip
`ip: <string>`  
The IP address to assign ports to.
You'll probably want to set this to `127.0.0.1` if you want your servers to be hosted on the same node as Bungeecord, to prevent users to connect to your servers directly (bypassing Bungeecord).  
See [Configuring a Server Network (BungeeCord, Waterfall, HexaCord, etc.)](https://pterodactyl.io/community/games/minecraft.html#configuring-a-server-network-bungeecord-waterfall-hexacord-etc)
#### • port-range
`port-range: <string>`  
This setting defines the minimum and maximum port to be used.  
Notes:
* If all of these ports are taken, new servers won't be created.
* You can't use non-adjacent ports. e.g. `25565-25569,25575,25580-25581`
* If an allocation is already created and assigned within this range, it won't be used. (If it is created but not assigned it will be used).

