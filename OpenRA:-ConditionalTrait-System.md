# ConditionalTrait System: Example with Actor Level Up

The [`ConditionalTrait`](https://github.com/guidebee/OpenRA/blob/learnCode/OpenRA.Mods.Common/Traits/Conditions/ConditionalTrait.cs ) system in OpenRA enables or disables traits on an actor based on dynamic conditions, such as upgrades, states, or variables. This is ideal for features like level-up bonuses, unlockable abilities, or conditional behaviors.

---

## How ConditionalTrait Works

### 1. TraitInfo Layer

The [`ConditionalTraitInfo`](https://github.com/guidebee/OpenRA/blob/learnCode/OpenRA.Mods.Common/Traits/Conditions/ConditionalTrait.cs ) class is the base for trait info objects that want to be conditionally enabled.

```csharp
public abstract class ConditionalTraitInfo : TraitInfo, IObservesVariablesInfo, IRulesetLoaded
{
    [ConsumedConditionReference]
    [Desc("Boolean expression defining the condition to enable this trait.")]
    public readonly BooleanExpression RequiresCondition = null;

    public bool EnabledByDefault { get; private set; }

    public virtual void RulesetLoaded(Ruleset rules, ActorInfo ai)
    {
        EnabledByDefault = RequiresCondition == null || RequiresCondition.Evaluate(VariableExpression.NoVariables);
    }
}
```

- **RequiresCondition**: A Boolean expression that defines when the trait is enabled.
- **EnabledByDefault**: Set during ruleset loading, true if the trait is enabled with no conditions.

---

### 2. Trait Layer

The [`ConditionalTrait<TInfo>`](https://github.com/guidebee/OpenRA/blob/learnCode/OpenRA.Mods.Common/Traits/Conditions/ConditionalTrait.cs ) class is the base for traits that can be enabled/disabled.

```csharp
public abstract class ConditionalTrait<InfoType> : IObservesVariables, IDisabledTrait, INotifyCreated, ISync where InfoType : ConditionalTraitInfo
{
    public readonly InfoType Info;

    public virtual IEnumerable<VariableObserver> GetVariableObservers()
    {
        if (Info.RequiresCondition != null)
            yield return new VariableObserver(RequiredConditionsChanged, Info.RequiresCondition.Variables);
    }

    [Sync]
    public bool IsTraitDisabled { get; private set; }

    protected ConditionalTrait(InfoType info)
    {
        Info = info;
        IsTraitDisabled = Info.RequiresCondition != null;
    }

    protected virtual void Created(Actor self)
    {
        if (Info.RequiresCondition == null)
            TraitEnabled(self);
    }

    void INotifyCreated.Created(Actor self) { Created(self); }

    void RequiredConditionsChanged(Actor self, IReadOnlyDictionary<string, int> conditions)
    {
        if (Info.RequiresCondition == null)
            return;

        var wasDisabled = IsTraitDisabled;
        IsTraitDisabled = !Info.RequiresCondition.Evaluate(conditions);

        if (IsTraitDisabled != wasDisabled)
        {
            if (wasDisabled)
                TraitEnabled(self);
            else
                TraitDisabled(self);
        }
    }

    protected virtual void TraitEnabled(Actor self) { }
    protected virtual void TraitDisabled(Actor self) { }
}
```

- **GetVariableObservers**: Registers interest in variables used by [`RequiresCondition`](https://github.com/guidebee/OpenRA/blob/learnCode/OpenRA.Mods.Common/Traits/Conditions/ConditionalTrait.cs ).
- **IsTraitDisabled**: Tracks if the trait is currently disabled.
- **RequiredConditionsChanged**: Called when relevant variables change; enables/disables the trait as needed.
- **TraitEnabled/TraitDisabled**: Hooks for subclasses to implement behavior on enable/disable.

---

## Example: Actor Level Up

Suppose you want an actor to gain a new ability or stat bonus when it reaches level 2.

### 1. Define the Condition

In your trait YAML, use a condition like:

```yaml
LevelUpBonus:
  RequiresCondition: "Level >= 2"
  BonusHealth: 50
```

- Here, `Level` is a variable on the actor that tracks its current level.

### 2. Granting the Condition

- When the actor gains experience and levels up, its `Level` variable is increased.
- The [`ConditionalTrait`](https://github.com/guidebee/OpenRA/blob/learnCode/OpenRA.Mods.Common/Traits/Conditions/ConditionalTrait.cs ) system observes this variable.
- When `Level` becomes 2 or higher, the condition `"Level >= 2"` becomes true.

### 3. Trait Activation Flow

```mermaid
flowchart TD
    A[Actor Created] --> B[ConditionalTrait Created]
    B --> C{RequiresCondition?}
    C -- No --> D[TraitEnabled called]
    C -- Yes --> E[Wait for Variable Change]
    E --> F[Level Up: Level = 2]
    F --> G[RequiredConditionsChanged]
    G --> H{Condition True?}
    H -- Yes --> I[TraitEnabled called]
    H -- No --> J[TraitDisabled called]
```

- When the actor levels up, the trait system is notified.
- The condition is re-evaluated.
- If the condition is now true, [`TraitEnabled`](https://github.com/guidebee/OpenRA/blob/learnCode/OpenRA.Mods.Common/Traits/Conditions/ConditionalTrait.cs ) is called, activating the trait.

---

## Example Implementation

### Trait Info

```csharp
public class LevelUpBonusInfo : ConditionalTraitInfo
{
    public int BonusHealth = 50;
}
```

### Trait

```csharp
public class LevelUpBonus : ConditionalTrait<LevelUpBonusInfo>
{
    public LevelUpBonus(LevelUpBonusInfo info) : base(info) { }

    protected override void TraitEnabled(Actor self)
    {
        self.Health += Info.BonusHealth;
    }

    protected override void TraitDisabled(Actor self)
    {
        self.Health -= Info.BonusHealth;
    }
}
```

### YAML Usage

```yaml
LevelUpBonus:
  RequiresCondition: "Level >= 2"
  BonusHealth: 50
```

---

## Summary Table

| Component                | Role                                                      |
|--------------------------|-----------------------------------------------------------|
| [`ConditionalTraitInfo`](https://github.com/guidebee/OpenRA/blob/learnCode/OpenRA.Mods.Common/Traits/Conditions/ConditionalTrait.cs )   | Stores the condition expression for enabling the trait    |
| [`ConditionalTrait`](https://github.com/guidebee/OpenRA/blob/learnCode/OpenRA.Mods.Common/Traits/Conditions/ConditionalTrait.cs )       | Enables/disables trait based on condition                 |
| [`RequiresCondition`](https://github.com/guidebee/OpenRA/blob/learnCode/OpenRA.Mods.Common/Traits/Conditions/ConditionalTrait.cs )      | Boolean expression evaluated against actor's variables    |
| [`TraitEnabled/Disabled`](https://github.com/guidebee/OpenRA/blob/learnCode/OpenRA.Mods.Common/Traits/Conditions/ConditionalTrait.cs )  | Hooks for subclasses to implement enable/disable behavior |
| `Level` variable         | Updated when actor levels up, triggers condition check    |

---

## Key Points

- **Declarative:** You specify when a trait is enabled using a Boolean expression.
- **Reactive:** The system automatically enables/disables traits as conditions change.
- **Flexible:** Works for any variable or combination of variables, not just level.

---

## See Also

- [BooleanExpression](https://github.com/OpenRA/OpenRA/wiki/BooleanExpression)
- [Trait System Overview](https://github.com/OpenRA/OpenRA/wiki/Trait-System)
- [Upgrades and Conditions](https://github.com/OpenRA/OpenRA/wiki/Upgrades-and-Conditions)

---

**In summary:**  
Use [`ConditionalTrait`](https://github.com/guidebee/OpenRA/blob/learnCode/OpenRA.Mods.Common/Traits/Conditions/ConditionalTrait.cs ) to make traits that activate when an actor reaches a certain level, gains an upgrade, or meets any other condition. The system observes relevant variables and manages trait state automatically.
