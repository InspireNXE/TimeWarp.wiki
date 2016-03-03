### Creating
TimeWarp will by create the configuration (`./config/timewarp.conf`) file after being launched for the first time.

### Default File
Here is the default configuration output for reference...

```
sync {
    settings {
        dimensions=[
            overworld
        ]
    }
    worlds {
        world {
            dayparts {
                evening=12000
                morning=1800
                night=8400
                noon=1800
            }
            enabled=false
        }
    }
}

```

### Breakdown
Below is a description of what each node option is for and what type of variable it is.

|                Node                         | Description                                                                                                  | Type         | Default   |
|:--------------------------------------------|:-------------------------------------------------------------------------------------------------------------|:-------------|:----------|
| `sync.settings.dimensions`                  | If a world is listed in the config but not part of the dimensions listed, the world will follow normal time. | List<String> | overworld |
| `sync.worlds.<world_name>.enabled`          | If true, it will use custom daypart settings for this world.                                                 | Boolean      | false     |
| `sync.worlds.<world_name>.dayparts.morning` | Morning length in ticks.                                                                                     | Long         | 1800      |
| `sync.worlds.<world_name>.dayparts.noon`    | Noon length in ticks.                                                                                        | Long         | 12000     |
| `sync.worlds.<world_name>.dayparts.evening` | Evening length in ticks.                                                                                     | Long         | 1800      |
| `sync.worlds.<world_name>.dayparts.night`   | Night length in ticks.                                                                                       | Long         | 8400      |
