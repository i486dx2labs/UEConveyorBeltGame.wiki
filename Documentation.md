# Intro

# Getting started

## Blueprints

## C++

# Concepts

## Key elements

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

## Socket

## Connector

## Belt

## Producers and consumers

## Operators

# Features

## Building and laying out belts

## Chaining belts

## Upgrading and downgrading belts

## Saving and restoring state

## Spawning items

# Performance considerations

# Limitations

# Troubleshooting

<!--
Quicklinks:
* Mermaid flowchart doc: https://mermaid.js.org/syntax/flowchart.html
-->