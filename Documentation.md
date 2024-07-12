# Intro

Before reading the documentation I recommended you to follow the [Getting started]() guide, which shows how to enable the plugin and create the first belt.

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

## Raycasting

# Connectors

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

## Item consumers

# State management

## Saving state

## Restoring state

# Other considerations

## Performance

## Limitations

## Troubleshooting

<!--
Quicklinks:
* Mermaid flowchart doc: https://mermaid.js.org/syntax/flowchart.html
-->