### Creating
TimeWarp will by create the configuration (`./config/timewarp.conf`) file after being launched for the first time.

### Loading
Every time TimeWarp loads, it will validate the configuration file to validate that every node it needs is there. Any nodes that it does not need will be removed. This ensures that only what it needs exists.

This has the added benefit of not requiring you to delete your configuration file if you inadvertently removed a single key or node as it will be regenerated the next time you launch your server.

### Default File
Here is the default configuration output for reference...

```
# For details regarding this configuration file please refer to our wiki page <https://github.com/InspireNXE/WorldSync/wiki/>

sync {
    worlds {
        world {
            enabled=true
            length=86400000
            timezone="America/Chicago"
        }
    }
}

```

### Breakdown
Below is a description of what each node option is for and what type of variable it is.

|                Node                  | Description                                                                                                      | Type           |
|:------------------------------------:|:-----------------------------------------------------------------------------------------------------------------|:---------------|
| `sync.worlds.<world_name>.enabled`   | If true, it will use custom time settings for this world.                                                        | Boolean        |
| `sync.worlds.<world_name>.length`    | Day length in milliseconds. 86400000 for normal day on Earth and 24000000 for a normal Minecraft day.            | Long           |
| `sync.worlds.<world_name>.timezone`  | The timezone to use as a reference point. Defaults to server timezone. Click [here](wiki/ZoneIds) for available timezones. | String |
