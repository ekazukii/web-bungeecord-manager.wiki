## Requirement
In order to store whitelisted player, you will need to set up a [MySQL server](https://www.mysql.com/), currently, there is no other alternative than MySQL for the whitelist, next you will need to create a MySQL database named **wbm_whitelist** it's important.

## Configuration
First of all, you will need to change the blacklistedCards option because by default the WhitelistCard is disabled so you should add for example `blacklistedCards: ["PermsCard", "ModerationCard"]` if you want the permission and moderation cards disabled but the whitelist enabled

After you will need to add also the dbHost, dbUser, dbPassword, dbPort options, you should now have options looking like: 
```
options = {
  .....
  blacklistedCards: ["PermsCard", "ModerationCard"],
  dbHost: "localhost",
  dbUser: "username",
  dbPassword: "examplepassword",
  dbPort: 3306,
  .....
}
```

After you will need to add the same information into the config.yml of the bungeecord plugin, you can found the config in the WS_Controller directory into your bungeecord plugins location **TODO**