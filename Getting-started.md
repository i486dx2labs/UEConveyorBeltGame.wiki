# Enabling the plugin

1. After purchasing the plugin, open its [store listing page](https://www.unrealengine.com/marketplace/en-US/product/25a68e340b664389b2bd71f405b4d763) and click on `Open in Launcher`.
1. Now in `Epic Games Launcher`, click on the `Install to Engine` button.
1. Select your target engine version. Note that `Unreal Engine 5.3` is the minimum required version, and downgrading is not possible.
1. Either create a project or open an existing one.
1. Now in `Unreal Editor` with your project loaded, open the *Plugins tab* under `Menu > Edit > Plugins`.
1. Search for `belt`.
1. Enable the `Conveyor Belt System` plugin.
1. Restart the `Unreal Editor`.

![](./assets/getting-started-enable-plugin.png)

# Blueprint setup

## Create the manager

The `Conveyor Belt Manager` is a singleton object that provides all the operations to work with conveyor belts. It allows configuring a bunch of things, but for now all we need to do is to create and store it in the game mode.

1. Create or open your `Game Mode` blueprint.
1. Click `Class Settings`, find the `Interfaces` section, and under `Implemented Interfaces` select `ConveyorBeltGameModeInterface`.

![](./assets/getting-started-game-mode-add-interface.png)

1. This interface requires implementing a single function to retrieve the Conveyor Belt System’s manager - `GetConveyorBeltManager`.
1. Let's create the manager first. Add a function named `CreateConveyorBeltManager`.
1. This function should spawn the manager and set it to an attribute.
1. In the `Class` parameter, use the default manager blueprint provided by the plugin: `BP_ConveyorBelt_Manager`.

![](./assets/getting-started-game-mode-create-manager.png)

1. Now going back to `GetConveyorBeltManager`. After we selected the interface, this function was automatically added as an override.
1. Open this function and implement it like shown:

![](./assets/getting-started-game-mode-get-manager.png)

## Add the connectors to a map

1. Open or create a map.
1. Set your custom `Game Mode` as an override in the `World Settings` tab.
1. Open the `Content Drawer`.
1. Click the `Settings` button and ensure both `Show Engine Content` and `Show Plugin Content` are selected.
1. Select the `All` root folder.
1. Search for `BP_ConveyorBelt_Support_Ground`.

![](./assets/getting-started-ground-support-search.png)

1. Drag a ground support to the map and place it somewhere. This will be the *upstream connector*.
1. Add another ground support directly in front of the previous one. This will be the *downstream connector*.

![](./assets/getting-started-ground-support-placed.png)

## Build the belt

1. Create a blueprint with an `Actor` parent class, naming it `BP_SimpleBeltBuilder`.
1. Open the created blueprint.
1. Add variables for each connector. Their type should be `ConveyorBeltConnector`.
1. Make sure the variables are public and editable by clicking on the eye icon.
1. Open the `Event Graph` then invoke the manager’s function named `BuildOneShotUsingConnectors()` as shown below.
1. Also select one of the provided belt segment types.

![](./assets/getting-started-belt-builder.png)

1. You can now hit `Save` and `Compile`, then close the blueprint.
1. Drag the created blueprint to the map.
1. Select the created actor and set the `Upstream` and `Downstream` references with the connectors you placed previously.

![](./assets/getting-started-belt-builder-settings.png)

1. Hit the `Play` button. You should see the conveyor belt without any items being carried.

![](./assets/getting-started-belt-built.png)

# C++ setup

# Next steps

Checkout and open the example project.
