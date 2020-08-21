# Get Started

first of all, if you never used nodejs or if you want a quick installation this page is not made for you and you should go on the [Example Repository](https://github.com/ekazukii/WBM-example).

## Installation

web-bungeecord-manager is published as an npm module so you can simply install it with `npm i web-bungeecord-manager` you need after to use a session system currently we have two solutions: 
- A simple unique [password connection](https://github.com/ekazukii/wbm-password-module), if you have the secret password you have access to all the website that's perfect for little servers with few administrators.
- An [account](https://github.com/ekazukii/wbm-user-module) system which allows you to configure the permission of the users (can he have access to console/player moderation etc...) but this is more difficult to set up because it needs to have a MySQL server.

## Configuration 

The configuration is passed to wbm when you require it `require('web-bungeecord-manager')({option1: option1, opt2: opt2})`. here's a list of required options:
- *app* -> it's the express instance used to handle HTTP connection
- *wskey* -> it's the secret key used for the connection between nodejs and bungeecord plugin choose a strong one
- *bungee_dir* -> it's the directory of the bungeecord file you need to include the last slash like this `C:/mcserver/bungeecord/`
- *bungee_filename* -> it's the name of the bungeecord file probably `BungeeCord.jar`
- *servers_json* -> it's the localisation of the servers.json file, example `C:/mcserver/servers.json`, used for the server listing
- *whitelist* -> should we enable the bungeecord whitelist true/false

here is the optional config:
- *blacklistedCards* -> it's a list of disabled cards default is `["WhitelistCard", "PermsCard"]`
- *dbHost* -> it's the MySQL host only needed when the whitelist is activated
- *dbUser* -> it's the MySQL username that will be used by wbm
- *dbPassword* -> it's the MySQL password
- *dbPort* -> it's the MySQL port
- *dbSocketpath* -> it's the MySQL socket path you can use "NONE" when the default MySQL SocketPath is working default is `NONE`
- *customGroups* -> Check [this wiki page](https://github.com/ekazukii/web-bungeecord-manager/wiki/Custom-groups)
- *lang* -> Language used on the website currently we support "fr" and "en" default `en`

## servers.json
the servers.json file is used to list spigot servers to WBM in order to make the web interface launch them when asked. You can have information about his configuration in [this wiki page](https://github.com/ekazukii/web-bungeecord-manager/wiki/servers.json). And you can go to the [Example Repository](https://github.com/ekazukii/WBM-example) for a preconfigured file.