# 1.9 (2025-03-01)

* Release the plugin for UE 5.5.
* Fixes a potential issue related to Garbage Collection releasing a connector's original material. This property can be used to restore the connector's original style after applying a selection/focus hologram effect, for instance.

# 1.8 (2024-08-16)

* The Replacer operator now has two functions to ease upgrading and downgrading belts. If you're using custom belt types, make sure to configure the Replacer's `BeltTypes` array so that the plugin knows the next/previous belt types.
* Sockets can now be both input and output at the same time. The idea is to simplify the tracing later when you're searching for sockets in the world to build conveyor belts. Overlapping sockets can be tricky to handle, and require a multi line trace instead of the cheaper single line trace. Please be advised this is a breaking change because it deletes the secondary socket of the ground support and the wall connectors. Instead of having two sockets, now they have only a single one called `Socket`.
* Due to the conceptual change above, the `Socket` class had some methods added/changed to make it clear the end they are related to: `IsAvailableAsInput()`, `IsAvailableAsOutput()`, `HasInputBelt()`, `HasOutputBelt()`, `AttachInputBelt(...)`, `AttachOutputBelt(...)`.
* Renamed the hatch blueprints to align with their socket types:
  * `BP_ConveyorBelt_Support_Hatch_Out` -> `BP_ConveyorBelt_Support_Hatch_Input` (this hatch has a single input socket, where a belt can start)
  * `BP_ConveyorBelt_Support_Hatch_In` -> `BP_ConveyorBelt_Support_Hatch_Output` (this hatch has a single output socket, where a belt can end)

# 1.7.1 (2024-07-12)

Fix to include 2 missing files in the packaged build.

# 1.7 (2024-07-11)

A [first person example project](https://github.com/i486dx2labs/UEConveyorBeltGame) was created in GitHub to better demonstrate the plugin and also gather ideas from a more realistic use case. Many changes were made so that the plugin is easier to use, and unfortunately some of them are breaking changes.

Connector changes:
* Renamed `BP_ConveyorBelt_Connector_Distributor` to `BP_ConveyorBelt_Distributor` to keep the naming standard (and similarly its child blueprints).
* Created a `BP_ConveyorBelt_Connector_Hatch` base blueprint for hatch in/out.
* Added placement flags: `bCanPlaceOnGround`, `bCanPlaceOnFoundation`, `bCanPlaceOnWall`, and `bCanPlaceOnCeiling`.
* Added the method `ApplyMaterial()`: applies the given material to all visible meshes (useful to apply temporary holograms).
* Added the method `ApplyMaterialTheme()`: applies/restores the material based on the current theme.
* Added the property `ConnectorType`: might simplify some blueprints to avoid casting for simple type checks.
* Added the property `Offset`: some connectors have adjustable height, or distance from the wall. This is an abstract property that captures such state.
* Added the property `MaterialTheme`: a name representing the current material theme (one of `METAL`, `WOOD`, or `WORN`).
* Added 2 hologram materials: cheap (using mask) and translucent (using opacity).
* Distributors can now adjust their height, similar to the ground support connector.
* Recreated simple collisions for some connectors.

Belt changes:
* Added an optional `ChainingMode` parameter to the belt's `AcceptLayout` function to easily handle belt connections at both ends after laying it out.
* Added the method `ApplyMaterial()`: applies the given material to all visible meshes (useful to apply temporary holograms).
* Added the method `ApplyOriginalMaterial()`: applies/restores the original material.
* Bug fix: properly restore links after replacing and restoring linked belts.

Belt segment changes:
* Standardized the material slot names: `Track`, `Guardrail`, and `Light`.

Socket changes:
* Its collider is now a `WorldDynamic` object that's set to overlap the `Camera` channel. Allows multi-line tracing to detect sockets on top of each other (e.g.: in the ground support connector).

# 1.6 (2024-06-10)

* Added the merger and splitter connectors using a round robin approach to distribute items to connected belts.
* Recreated the connector materials from scratch to add detailed maps, and also packing ambient occlusion, roughness and metallic into a single texture.
* Added a customizable base material with brightness, contrast, hue shift, and other adjustable effects.
* The belt's `Push()` method now takes an optional `ClearDistance` flag (true by default), zeroing the item's distance prior to adding it.
* The connector's `FindSocketByName()` method now take a `const FString &Name` instead of an `FString`.
* The manager's `BuildOneShot()` methods now take an optional `AutoAccept` flag (true by default), accepting the layout in case the operation succeeds.
* Fixes a bug when restoring conveyor belt state (the item consumer wouldn't be set in some cases). Thanks Cora for the tip.
* The sandbox map's connect operation now snaps the belt to the socket under the mouse cursor.

# 1.5 (2024-05-16)

* Allow destroying connectors while keeping the belts working.
* Save/restore improvements to allow for more complex connectors like mergers and splitters (coming up in a future version).

# 1.4 (2024-05-05)

* Added the `Linker` operator to allow chaining shorter belt sections instead of merging everything into a single long belt. Allows deleting those shorter belts later on.
* Set default culling distance for all actors.
* Belts will enter slow ticking mode when culled.

# 1.3 (2024-04-28)

* Added a wall mount connector.
* Added a flag to connectors (`bIsReversible`) to allow creating 2-way connectors. They will flip the sockets' direction based on the direction of the incoming belt during layout.
* Changed the merger to retrieve both the extended and destroyed belts when the operation is successful.
* Launched identical version for Unreal Engine 5.4.

# 1.2 (2024-04-20)

* Move some validations from the `Builder` to the `Layouter` class.
* Added automated tests to check the `Builder` and `Layouter` validations (invalid scenarios).
* `ConveyorBeltManager` now extends `AInfo` instead of `AActor`, as done in Unreal Engine code for manager actors.

# 1.1 (2024-04-19)

* Changed some settings in the plugin's descriptor.

# 1.0 (2024-04-18)

* First version published to the UE Marketplace.
