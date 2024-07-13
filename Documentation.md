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

A socket is where a conveyor belt can either start (at an `Input Socket`) or end (at an `Output socket`). It's class (`UConveyorBeltSocket`) is an `Actor Component`, so that it can be added to connector actors - either the ones provided by the plugin, or custom ones created by you. Sockets are mostly used until a belt is created - after all, connectors may be dismantled afterwards at any moment. But they can also help when automatically setting up item producers and consumers when restoring game state (more on that later).

## Extension point

The `Extension Point Distance` property can be used to add a virtual point directly in front of the socket when laying out a belt. It can be used with connetors that have some sort of casing, requiring the belt to be straight when arriving or leaving the socket. When it has the default value (zero), no extension point will be used.

## Raycasting

At runtime you will probably be raycasting to find an input socket for a new belt. Then you might want to either place a dynamic ground connector, or snap the end of the belt to an existing output socket. To accomplish these tasks you should run a [Multi Line Trace by Channel](https://dev.epicgames.com/documentation/en-us/unreal-engine/using-a-multi-line-trace-raycast-by-channel-in-unreal-engine?application_version=5.3) using `Camera` as the trace channel. Sockets have a `Sphere Collider` that are configured to overlap with the camera channel. The reason to do a multi instead of a single line trace is that sockets might be placed on the same location (e.g.: as it happens in the `Ground Support` connector).

<details>
<summary>Multi line trace being used in the example project.</summary>
![](./assets/documentation-sockets-raycasting.png)
</details>

# Connectors

## Socket positioning

## Changing the height

## Adding your own connectors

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

## Saving state

## Restoring state

# Other considerations

## Performance

## Limitations

## Troubleshooting
