In OpenRA, the engine recognizes a set of C# interfaces that define trait behaviors. These interfaces are used to dispatch trait logic at runtime. Here are the most important interfaces the engine knows about for traits (not an exhaustive list, but covers the main ones):

# OpenRA Trait Interfaces

| Interface Name            | Purpose / When Called                                      |
|--------------------------|------------------------------------------------------------|
| `ITick`                  | Called every game tick for logic updates                   |
| `IRender`                | Called to render overlays, sprites, or debug info          |
| `INotifyDamage`          | Called when the actor takes damage                         |
| `INotifyCreated`         | Called when the actor is created                           |
| `INotifyKilled`          | Called when the actor is killed                            |
| `INotifyRemoved`         | Called when the actor is removed from the world            |
| `INotifyOwnerChanged`    | Called when the actor's owner changes                      |
| `INotifyAttack`          | Called when the actor attacks                              |
| `INotifyTargeted`        | Called when the actor is targeted                          |
| `INotifyOrderIssued`     | Called when the actor receives an order                    |
| `INotifyTraitAdded`      | Called when a trait is added to an actor                   |
| `INotifyTraitRemoved`    | Called when a trait is removed from an actor               |
| `IActorInit`             | Called during actor initialization                         |
| `IActorPreviewInit`      | Called during preview actor initialization                 |
| `IResolveOrderTarget`    | Used for resolving order targets                           |
| `IResolveAttackTarget`   | Used for resolving attack targets                          |
| `IResolveBuildableArea`  | Used for resolving buildable areas                         |
| `IResolveFootprint`      | Used for resolving actor footprints                        |
| `IResolveTooltip`        | Used for providing tooltips                                |
| `IResolveMapEditorData`  | Used for map editor data                                   |

> This list covers the most common interfaces. Custom traits can implement any of these to hook into the engine's logic at the appropriate time.