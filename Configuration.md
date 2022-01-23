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
        node-id: 1
      application-feature-limits:
        database-limit: 1
        allocation-limit: 1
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

messages:
  # INGAME
  config-reload-successful: "&aConfiguration reloaded successfully"
  config-reload-failed: "&cThere was an error reloading the configuration"

  # CONSOLE
  request-403: "Server responded with a 403 - Forbidden. Please check the keys in config.yml"
  request-404: "Server responded with a 404 - Not found. Please check the URL in config.yml"
  connection-error-generic: "There was an error while trying to connect to the server. Please check the config.yml"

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

---
### SERVER TEMPLATES
A server template is the configuration that the plugin will use to create a server in Pterodactyl. They are identified by a name (in the default config.yml is _example1_, this is the id that you'll need to use in commands
#### • display-name
`display-name: <string>`  
The name that will be used in messages. It supports colors, but not placeholders.
#### • max-servers
`max-servers: <positive integer>`  
The maximum amount of servers of this template that can be created. It must be a positive number and can't be disabled because you can't have an infinite amount of (virtual) servers in a (physical / dedicated) server.
#### server-settings
This part contains most of the settings available in https://panel.url/admin/servers/new
##### core-details
###### • owner-id
`owner-id: <positive integer>`  
The id of the user that will be owner of the server. Normally, this will be the user you created for the user-key above.  
You can get the id from https://panel.url/admin/users
