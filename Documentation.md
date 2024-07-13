# Intro

Before reading this documentation you should follow the [Getting started](./Getting-started) guide, which shows how to enable the plugin and create the first belt.

# Key concepts

```mermaid
graph TB
    B(Belt)
    C(Connector)

    subgraph S [Sockets]
    IS(Input Socket)
    OS(Output Socket)
    end

    subgraph Items
    IC(Item Consumer)
    IP(Item Producer)
    end

    B --> |starts at| IS
    B --> |ends at| OS
    B --> |0..1| IC
    B --> |0..1| IP
    C --> |has one or more| S
```

# Sockets

A socket is where a conveyor belt can either start (at an `Input Socket`) or end (at an `Output socket`). It's class (`UConveyorBeltSocket`) is an `Actor Component`, so that it can be added to connector actors - either the ones provided by the plugin, or custom ones created by you. Sockets are mostly used until a belt is created - after all, connectors may be dismantled afterwards at any moment. But they can also assist by automatically setting up item producers and consumers later on when restoring game state.

## Extension point

The `Extension Point Distance` property can be used to add a virtual point directly in front of the socket when laying out a belt. It can be used with connetors that have some sort of casing, requiring the belt to be straight when arriving or leaving the socket. When it has the default value (zero), no extension point will be used.

## Raycasting

At runtime you will probably be raycasting to find an input socket for a new belt. Then you might want to either place a spawned ground connector, or snap the end of the belt to an existing output socket. To accomplish these tasks you should run a [Multi Line Trace by Channel](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-a-multi-line-trace-raycast-by-channel-in-unreal-engine?application_version=5.3) using `Camera` as the trace channel. Sockets have a `Sphere Collider` that are configured to overlap with the camera channel. The reason to do a multi instead of a single line trace is that sockets might be placed on the same location (e.g.: as it happens in the `Ground Support` connector).

<details>
<summary>Multi line trace being used in the example project</summary>

![](./assets/documentation-sockets-raycasting.png)

</details>

# Connectors

Connectors are actors that can either be placed directly in the world (let's call them `detached connectors`), or inside other actors through a `Child Actor Component` (let's call them `child connectors`). Their main goal is to provide one or more input/output sockets. The plugin includes a handful of connectors you can use out of the box. The `Ground Support` and `Wall Mount` are examples of detached connectors, while the `Hatch` is supposed to be a child connector.

Some connectors are `1-way` and others are `2-way` - these are reversible, that is, they can dynamically flip the sockets' orientation based on the direction of the incoming belt. In order to support placement, there are 4 flags you can use: `Can Place On Ground`, `Can Place On Foundation`, `Can Place On Wall`, `Can Place On Ceiling`.

<details>
<summary>You can find all the provided connectors in the plugin's content folder</summary>

![](./assets/documentation-connectors-provided.png)

</details>

## Changing the height

Some connectors like the `Ground Support` and the `Distributor` (splitters and mergers) support changing their height. Such information is stored in an attribute called `Offset` which represents how far it is from it's base location, using a number of steps from `0` to `5`. It uses a generic name because other connectors might implement such feature not with height, but a distance from the ceiling or from the wall, for instance.

This table shows the offset steps and their target socket height (`Z world position`). It should remain the same accross connectors so that they connect nicely.

| Offset | World Z |
|:------:|:-------:|
| 0      | 70      |
| 1      | 120     |
| 2      | 170     |
| 3      | 220     |
| 4      | 270     |
| 5      | 320     |

<details>
<summary>Connectors with height variation</summary>

![](./assets/documentation-connectors-height.png)

</details>

## Themes

The plugin includes 3 connector themes and may have more in the future:

| Theme  | Description                      |
|:------:|----------------------------------|
| `METAL`| The default metal theme.         |
| `WOOD` | A wood theme.                    |
| `WORN` | A more colorful red paint theme. |

<details>
<summary>Hatch connector with different themes</summary>

![](./assets/documentation-connectors-themes.png)

</details>

## Adding your own connectors
 
When using blueprints, select `BP_ConveyorBelt_Connector` as parent class. When using code, extend from `AConveyorBeltConnector`. In general, never modify the plugin’s assets and C++ classes directly. Always extend them with your own blueprints and C++ classes.

After that you can customize your connector:
* Set the static mesh.
* Check the `Is Reversible` flag in case the connector is two-way (like the `Wall Mount`), or uncheck if it’s one-way (like the `Hatch`).
* Add one or more socket components as needed, setting their `Is Input` property.

# Belts

## Building and laying out belts

## Chaining belts

## Upgrading and downgrading

## Adding your own belt segments

# Items

## Spawning items

## Item producers

* Auto reference (parent actor of input socket's connector, or input socket's connector).

## Item consumers

* Auto reference (parent actor of output socket's connector, or output socket's connector).

# State management

## Serialization ID

## Saving state

## Restoring state

## Custom data

# Other considerations

## Performance

Dynamic instancing:
* Dynamic instancing batches items, connectors and belts, decreasing draw calls.
* You can inspect it using the console command: `r.MeshDrawCommands.LogDynamicInstancingStats 1`
* Ensure both `r.MeshDrawCommands.DynamicInstancing` and `r.MeshDrawCommands.UseCachedCommands` are set to `1`.

Topology:
* Belt segments have between 500 and 600 triangles - could be lower but they require enough resolution to deform nicely.

Item movement:
* Disable collision for items far away from the player.
* Disable overlap event generation in the item actor's collision settings.

Occlusion culling:
* Culling distance is set individually in all actors to avoid their rendering at distances too close (35 centimeters) or too far (60 meters) from the camera.
* Culled belts will tick at the slowest possible rate in order to respect the items per minute property, and its item actors won't move (item production and consumption will still work as expected).

## Limitations

* Belt layouts don't support variable roll or pitch - only yawn.
* Short belt layouts with curvature are not supported.
* The plugin requires `UE 5.3` or later. Downgrading is not possible.

## Troubleshooting

* Enable verbose logging in the `UConveyorBeltUtility` class by setting `bDebugMode` to true. You can then filter logs by the `LogConveyorBelt` category.
* If you spot a bug, please create a bug [here](https://github.com/i486dx2labs/UEConveyorBeltGame/issues). Add detailed steps to reproduce, verbose logs, screenshots, or even a YouTube video.
