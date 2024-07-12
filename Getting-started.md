# Getting started

## Enabling the plugin

1. After purchasing the plugin, open its [store listing page](https://www.unrealengine.com/marketplace/en-US/product/25a68e340b664389b2bd71f405b4d763) and click on `Open in Launcher`.
1. Now in `Epic Games Launcher`, click on the `Install to Engine` button.
1. Select your target engine version. Note that `Unreal Engine 5.3` is the minimum required version, and downgrading is not possible.
1. Either create a project or open an existing one.
1. Now in `Unreal Editor` with your project loaded, open the *Plugins tab* under `Menu > Edit > Plugins`.
1. Search for `belt`.
1. Enable the `Conveyor Belt System` plugin.
1. Restart the `Unreal Editor`.

![](./assets/getting-started-enable-plugin.png)

## Blueprints

1. Create or open your `Game Mode` blueprint.
1. Click `Class Settings`, find the `Interfaces` section, and under `Implemented Interfaces` add select `ConveyorBeltGameModeInterface`.

![](./assets/getting-started-game-mode-add-interface.png)

1. This interface requires implementing a single function to retrieve the Conveyor Belt System’s manager - `GetConveyorBeltManager()`. Let's create the manager first.
1. In the blueprint's `Event Graph`, use the `Event BeginPlay` node to invoke a new function named `CreateConveyorBeltManager`.

![](./assets/getting-started-game-mode-begin-play.png)

1. This function should spawn the manager and set it to an attribute. In the `Class` parameter, use the default manager blueprint provided by the plugin: `BP_ConveyorBelt_Manager`.

![](./assets/getting-started-game-mode-create-manager.png)

1. Now going back to the `GetConveyorBeltManager`, all we have to do is return the attribute.

![](./assets/getting-started-game-mode-get-manager.png)

## C++

## Next steps

Checkout and open the example project.
