The servers.json file is used to list all servers who will be managed by web-bungeecord-manager, you will need to provide:
- fileType - it can be `java` for classic jar file or `bash` if you want to execute a start script.
- directory - The directory of the start file
- fileName - The name of the start file
- name - The name of the server (with no space and no special characters)
- displayName - The name who will be showed to the user
- autostart - If true, the server will start at the bungeecord launch or after a reload


for example:

```
[
  {
    "fileType": "java",
    "directory": "C:\\Users\\Ekazuki\\ServerDir\\lobby\\",
    "fileName": "spigot-1.15.2.jar",
    "name": "lobby",
    "displayName": "Lobby",
    "autoStart": true
  }, {
    "fileType": "java",
    "directory": "C:\\Users\\Ekazuki\\ServerDir\\pvpfac\\",
    "fileName": "spigot-1.8.8.jar",
    "name": "pvpfac",
    "displayName": "PvP Faction",
    "autoStart": false
  }
]
```