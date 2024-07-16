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

The steps listed below are implemented in the tutorial folder (`Content\Tutorial`) of the [example project](https://github.com/i486dx2labs/UEConveyorBeltGame).

## Create the manager

The `Conveyor Belt Manager` is a singleton object that provides all the operations to work with conveyor belts. It allows configuring a bunch of things, but for now all we need to do is to create and store it in the game mode.

1. Create or open your `Game Mode` blueprint.
1. Click on `Class Settings`, find the `Interfaces` section, and under `Implemented Interfaces` select `ConveyorBeltGameModeInterface`.
![](./assets/getting-started-game-mode-add-interface.png)
1. This interface requires implementing a single function to retrieve the Conveyor Belt System's manager - `GetConveyorBeltManager`.
1. Let's create the manager first. Add a function named `CreateConveyorBeltManager`.
1. This function should spawn the manager and set it to an attribute.
1. In the `Class` parameter, use the default manager blueprint provided by the plugin: `BP_ConveyorBelt_Manager`.
![](./assets/getting-started-game-mode-create-manager.png)
1. Add an attribute in the game mode for storing the manager, using the type: `ConveyorBeltManager`.
1. Now open the `GetConveyorBeltManager` function (it was created automatically after you added the implemented interface).
1. Implement it like shown:
![](./assets/getting-started-game-mode-get-manager.png)

## Add connectors to a map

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
1. Open the `Event Graph` then invoke the manager's function named `BuildOneShotUsingConnectors` as shown below.
1. Also select one of the provided belt types.
![](./assets/getting-started-belt-builder.png)
1. You can now hit `Save` and `Compile`, then close the blueprint.
1. Drag the created blueprint to the map.
1. Select the created actor and set the `Upstream` and `Downstream` references with the connectors you placed previously.
![](./assets/getting-started-belt-builder-settings.png)
1. Hit the `Play` button and you should see the conveyor belt (without any items being carried).
![](./assets/getting-started-belt-built.png)

# C++ setup

When working with C++, the steps are basically the same but using code.

1. Open your project's `Build.cs` file, and under `PrivateDependencyModuleNames` add the `ConveyorBeltSystem` module.
```c++
// YourProject.Build.cs

using UnrealBuildTool;

public class YourProject : ModuleRules
{
    public YourProject(ReadOnlyTargetRules Target) : base(Target)
    {
        PCHUsage = PCHUsageMode.UseExplicitOrSharedPCHs;

        PublicDependencyModuleNames.AddRange(new string[] { "Core", "CoreUObject", "Engine", "InputCore" });
        PrivateDependencyModuleNames.AddRange(new string[] { "ConveyorBeltSystem" });
    }
}
```
2. Modify your custom `Game Mode` class so that it implements the interface `IConveyorBeltGameModeInterface`.
3. This interface requires implementing a single function to retrieve the Conveyor Belt System's manager - `GetConveyorBeltManager`.
```c++
// CustomGameMode.h

#pragma once

#include "ConveyorBeltGameModeInterface.h"
#include "CoreMinimal.h"
#include "GameFramework/GameModeBase.h"
#include "CustomGameMode.generated.h"

UCLASS()
class MYGAME_API ACustomGameMode : public AGameModeBase, public IConveyorBeltGameModeInterface
{
    GENERATED_BODY()

private:
    TObjectPtr<AConveyorBeltManager> ConveyorBeltManager;

public:
    UFUNCTION(BlueprintNativeEvent, BlueprintCallable, Category = "Conveyor Belt System")
    AConveyorBeltManager *GetConveyorBeltManager();
};
```
```c++
// CustomGameMode.cpp

#include "CustomGameMode.h"

AConveyorBeltManager *ACustomGameMode::GetConveyorBeltManager_Implementation()
{
    if (!IsValid(ConveyorBeltManager))
    {
        ConveyorBeltManager = (AConveyorBeltManager *)GetWorld()->SpawnActor(AConveyorBeltManager::StaticClass());
    }
    return ConveyorBeltManager;
}
```
4. Now follow the same steps of the section [Add connectors to a map](./Getting-started#add-connectors-to-a-map).
5. Create a `SimpleBeltBuilderActor` to build the belt.
```c++
// SimpleBeltBuilderActor.h

#pragma once

#include "CoreMinimal.h"
#include "ConveyorBeltConnector.h"
#include "GameFramework/Actor.h"
#include "SimpleBeltBuilderActor.generated.h"

UCLASS()
class UNREALMARKETPLACE_API ASimpleBeltBuilderActor : public AActor
{
    GENERATED_BODY()

public:
    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Conveyor Belt System")
    TObjectPtr<AConveyorBeltConnector> Upstream;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Conveyor Belt System")
    TObjectPtr<AConveyorBeltConnector> Downstream;

    UPROPERTY(EditAnywhere, BlueprintReadWrite, Category = "Conveyor Belt System")
    TSubclassOf<AConveyorBeltActor> BeltType;

protected:
    virtual void BeginPlay() override;
};
```
```c++
// SimpleBeltBuilderActor.cpp

#include "SimpleBeltBuilderActor.h"
#include "ConveyorBeltManager.h"
#include "ConveyorBeltUtility.h"

void ASimpleBeltBuilderActor::BeginPlay()
{
    Super::BeginPlay();

    auto Manager{UConveyorBeltUtility::FindConveyorBeltManager(this /*World*/)};

    if (!IsValid(Manager))
    {
        UE_LOG(LogTemp, Warning, TEXT("Could not find Conveyor Belt System manager"));

        return;
    }

    if (Manager->BuildOneShotUsingConnectors(Upstream, Downstream, BeltType))
    {
        UE_LOG(LogTemp, Display, TEXT("Conveyor belt successfully built"));
    }
}
```
6. Drag the `SimpleBeltBuilderActor` class to the map so that an actor is created from it.
7. Select the created actor, set the `Upstream` and `Downstream` references with the connectors you placed previously, and also set the belt's type.
8. Hit the `Play` button and you should see the conveyor belt (without any items being carried).

# Next steps

1. Checkout the [example project](https://github.com/i486dx2labs/UEConveyorBeltGame).
1. Read the full [documentation](https://github.com/i486dx2labs/UEConveyorBeltGame/wiki/Documentation).
