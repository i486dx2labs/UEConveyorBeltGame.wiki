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

A socket is where a conveyor belt can either start (at an `Input Socket`) or end (at an `Output socket`). It's class (`UConveyorBeltSocket`) is an `Actor Component`, so that it can be added to connector actors - either the ones provided by the plugin, or custom ones created by you. Sockets are used not just when a belt is created, but also when restoring game state later on - they assist by automatically setting up item producers and consumers (more on that later).

## Extension point

The `Extension Point Distance` property can be used to add a virtual point directly in front of the socket when laying out a belt. It can be used with connetors that have some sort of casing, requiring the belt to be straight when arriving or leaving the socket. When it has the default value (zero), no extension point will be used.

## Raycasting

At runtime you will probably be raycasting to find an input socket for a new belt. Then you might want to either place a spawned ground connector, or snap the end of the belt to an existing output socket. To accomplish these tasks you should run a [Single Line Trace by Channel](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-a-single-line-trace-raycast-by-channel-in-unreal-engine?application_version=5.3) using `Camera` as the trace channel. Sockets have a `Sphere Collider` that are configured to overlap with the camera channel. The Ground Support and Wall connectors have a single socket that serves both as input and output. If for some reason you have multiple sockets overlapping each other, do a [Multi Line Trace by Channel](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-a-multi-line-trace-raycast-by-channel-in-unreal-engine?application_version=5.3) instead.

<details>
<summary>Multi line trace being used in the example project</summary>

![](./assets/documentation-sockets-raycasting.png)

</details>

# Connectors

Connectors are actors that can either be placed directly in the world (`detached connectors`), or inside other actors through a `Child Actor Component` (`child connectors`). Their main role is to provide one or more input/output sockets. The plugin includes a handful of connectors you can use out of the box. The `Ground Support` and `Wall Mount` are examples of detached connectors, while the `Hatch` is supposed to be a child connector. After a belt is placed, the connectors used can be dismantled without problems.
 
Some connectors are `1-way` and others are `2-way` - these are reversible, that is, they can dynamically flip the sockets' orientation based on the direction of the incoming belt. In order to assist with connector placement, there are 4 flags you can use: `Can Place On Ground`, `Can Place On Foundation`, `Can Place On Wall`, `Can Place On Ceiling`. These are only informative flags, hence not used at all by the plugin.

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
 
When using blueprints, select `BP_ConveyorBelt_Connector` as parent class. When using code, extend from `AConveyorBeltConnector`. In general, never modify the plugin's assets and C++ classes directly. Always extend them with your own blueprints and C++ classes.

After that you can customize your connector:
* Set the static mesh.
* Check the `Is Reversible` flag in case the connector is two-way (like the `Wall Mount`), or uncheck if it's one-way (like the `Hatch`).
* Add one or more socket components as needed, setting their `Is Input` property.

# Belts

Belts carry items generated by an *item producer* from the upstream connector's *input socket* to the downstream connector's *output socket*, where they are processed by an *item consumer*. Each provided belt type uses a *segment mesh* that gets laid out along the belt's track (a spline curve). Such segments are 1 meter long (100 Unreal units) on the X axis, and have enough vertex to deform nicely. The plugin was designed to use a 1 x 1 meter grid, although this is not a strict requirement.

## Building belts

This is a 3-step operation but using an utility function it becomes a single action. Let's start with the 3 steps to understand what it takes.

1. **Build the belt actor**: can be achieved using the Manager's `Builder` operator, which takes the input/output sockets and the desired belt's type, runs a bunch of validations, and spawns the belt if everything seems right. Another responsibility of the builder is to automatically detect an item producer at the input socket, and an item consumer at the output socket. More on that later.
1. **Layout the track**: the Manager provides the `Layouter` operator, which takes a conveyor belt instance whose layout wasn't accepted yet, then update its track when a valid path is found. The default layout algorithm uses short curves near the belt's ends in order to shorten the track's length, and fallbacks to a recursive approach to solve more complex scenarios.
1. **Accept the layout**: the belt provides an `AcceptLayout` function that takes a `Chaining Mode` parameter, which simplifies the task of connecting the belt to other upstream/downstream belts found at the connectors used to create the belt.

In order to simplify all of the operations above, use the Manager's `BuildOneShotUsingSockets` or `BuildOneShotUsingConnectors` function. The former is more generic and take input/output sockets, while the later takes a pair of connectors with single input/output sockets. The `Chaining Mode` parameter should be set to `None` if you intend to preview the belt's track before accepting it for good. These functions save you from using the `Builder` and `Layouter` operators directly.

Another suggestion is to use the `FindConveyorBeltManager` utility function to retrieve the `Manager` instance from the local `Game Mode`. Use `UConveyorBeltUtility::FindConveyorBeltManager(GetWorld())` if you're using C++, with the include: `#include "ConveyorBeltUtility.h"`.

<details>
<summary>BuildOneShotUsingSockets function</summary>

![](./assets/documentation-belts-build-one-shot.png)

</details>

## Chaining belts

The Manager provides two operators for handling belt connections:
1. The `Linker` operator chains two belts so that the upstream belt becomes an item producer for the downstream belt. This setup is more flexible because it allows dismantling intermediate conveyor belt sections.
1. The `Merger` operator incorporates the downstream belt into the upstream belt, so that they become a single belt. The downstream belt is removed in the process.

As explained in the section above, you can skip using these operators if you specify a `Chaining Mode` in the belt's `AcceptLayout` function, or in the Manager's `BuildOneShot` functions.

<details>
<summary>Chaining methods</summary>

![](./assets/documentation-belts-chaining.png)

</details>

## Upgrading and downgrading

In order to upgrade or downgrade belts, they need to be swapped by another belt instance of the new type. Therefore, in order to accomplish such tasks use the Manager's `Replacer` operator. You can either use the more generic `Replace` function, or the specific `Upgrade` and `Downgrade` ones. The specific functions rely on the operator's `BeltTypes` array to identify the next/previous belt types. If you're using custom belts, make sure to update this array accordingly.

<details>
<summary>Replacing a belt</summary>

![](./assets/documentation-belts-replacing.png)

</details>

<details>
<summary>Upgrading a belt</summary>

![](./assets/documentation-belts-upgrading.png)

</details>

## Adding your own belt types

* Create a blueprint using `BP_ConveyorBelt` as its parent class.
* Set its speed using the `Items Per Minute` attribute.
* Set its item spacing using the `Items Spacing Centimeters` attribute.
* Set its segment mesh using the `Segment Mesh` attribute.

## Adding a static belt to the level

If for some reason you want to add a static belt in the level, use the `BP_ConveyorBelt_Manual` blueprint. It allows adjusting the track in the Unreal Editor through the spline points.

<details>
<summary>Manual belt</summary>

![](./assets/documentation-belts-manual.png)

</details>

# Items

An item is a regular actor traversing the belt's track. The belt keeps track of each item's location and ID. The later is used to build its visual representation. Items get saved when serializing the game state, and are restored later on. Check out the state management section for more details on that.

## Spawning items

The Manager's `Item Factory` operator is in charge of taking an item ID (an `FName`) and spawning a related item actor at the given spawn location. It is invoked by the conveyor belts directly. The default item factory implementation provides a `Mapping` attribute that you can use to map item IDs to their actor types. The `Default Item Type` is used whenever an ID is not found. Finally, the `Default Item Tag` can be used to automatically tag spawned items. As with any other manager operator, you're free to use your own implementation if the default one is not suitable to your project.

## Item producers

A conveyor belt can have an item producer, which is responsible for supplying it with items when there's enough space available in the belt's track. The item producer may also not retrieve anything, and that logic is up to you. In order to implement an item producer, you would add the `Conveyor Belt Item Producer` interface through blueprints or implement the `IConveyorBeltItemProducer` interface through C++ code. Then implement the `ProduceItem` function to return a `Conveyor Belt Item` struct. If no item is available, simply retrieve an item with ID `None` (the default value).

When building a belt or restoring game state, the plugin will try to automatically set the belt's item producer based on the input socket's connector. If such connector is a child actor of a parent that implements the item producer interface, it will be used. Another possibility is for the connector to be an item producer itself. If none of these are true, you should set the item producer reference yourself (when building the belt for the first time, or later when restoring game state).

<details>
<summary>Simple item producer implementation</summary>

![](./assets/documentation-items-producer.png)

</details>

## Item consumers

A conveyor belt can have an item consumer, which is responsible for dealing with items that have reached the end of the belt's track. The item consumer may also decide not to consume the item, making the belt stuck. When the belt is stuck, the item consumer will still be invoked regularly but not on every frame. In order to implement an item consumer, you would add the `Conveyor Belt Item Consumer` interface through blueprints or implement the `IConveyorBeltItemConsumer` interface through C++ code. Then implement the `ConsumeItem` function to run custom logic and retrieve a boolean indicating whether the item was consumed or not.

When building a belt or restoring game state, the plugin will try to automatically set the belt's item consumer based on the output socket's connector. If such connector is a child actor of a parent that implements the item consumer interface, it will be used. Another possibility is for the connector to be an item consumer itself. If none of these are true, you should set the item consumer reference yourself (when building the belt for the first time, or later when restoring game state).

<details>
<summary>Simple item consumer implementation</summary>

![](./assets/documentation-items-consumer.png)

</details>

# State management

The plugin assists you in the save-restore task by supplying a snapshot of belts, connectors, and items found in the level, but serializing/deserializing the whole game state is still up to you.

## Serialization ID

Belts and connectors have an unique `Serialization ID` attribute that's automatically generated when they are spawned. With this ID we can store the references between actors and restore them correctly later on. If you're placing belts/connectors manually in the levels, make sure to press the `Refresh Serialization ID` in case you duplicate such actors, otherwise the ID will be duplicated as well. Also, when serializing your own actors that contain child connector actors (eg: buildings/factories), make sure to have their connectors' `Serialization ID` saved/restored before using the plugin's `Serializer` operator.

<details>
<summary>Example of a connector's serialization ID</summary>

![](./assets/documentation-state-serialization-id.png)

</details>

## Socket names

Socket names (set in the actor's component hierarchy) are used to map which belt they're attached to. So in order to properly restore conveyor belt state, do not rename socket component names after they're created. Doing so will cause the belt to lose track of its sockets.

## Saving state

1. Get a reference to the Manager's `Serializer` operator.
1. Invoke the `GetWorldState` function.
1. Include the retrieved struct as part of your game's complete save data.
1. Save it as you wish (the plugin doesn't assist with this).

## Restoring state

1. Load the save data (the plugin doesn't assist with this).
1. Get a reference to the Manager's `Serializer` operator.
1. Invoke the `RestoreWorldState` function passing the conveyor belt state (the state that was generated when calling the `GetWorldState` function previously).

Finally, you might need to manually set item producers/consumers on each belt manually after a state restore, on cases that cannot be automatically identified by the plugin. Check out the item producers/consumers section for more details on such cases.

## Serializing custom data

In case you need to serialize additional data for belts and/or connectors, override their `GetState` and `RestoreState` functions. Their state struct have extra mapping fields to serialize `ints`, `floats`, and `bools`.

# Other considerations

## Customizing operators

The `Manager` provides default operator implementations but you can also override them to implement custom behaviors. You can enable such custom operators by calling the Manager's `Set<Operator>` or `Set<Operator>ByType` functions (e.g.: `SetBuilder` and `SetBuilderByType`).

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

* The plugin does not provide functionality to process player input since this is highly tied to your project. Check out the [example project](https://github.com/i486dx2labs/UEConveyorBeltGame) for a reference implementation on that.
* Belt layouts don't support variable roll or pitch - only yawn.
* Short belt layouts with curvature are not supported.
* The plugin requires `UE 5.3` or later. Downgrading is not possible.

## Troubleshooting

* Enable verbose logging in the `UConveyorBeltUtility` class by setting `bDebugMode` to true. You can then filter logs by the `LogConveyorBelt` category.
* If you spot a bug, please create a bug [here](https://github.com/i486dx2labs/UEConveyorBeltGame/issues). Add detailed steps to reproduce, verbose logs, screenshots, or even a YouTube video.
