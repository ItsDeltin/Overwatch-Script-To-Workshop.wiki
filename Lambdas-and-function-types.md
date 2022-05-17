# Lambdas and function types

- [Function Types](#function-types)
  - [Syntax](#syntax)
  - [Examples](#examples)
  - [Constant Function Types](#constant-function-types)
- [Lambdas](#lambdas)
  - [Syntax](#syntax-1)
  - [Examples](#examples-1)

## Function Types

Methods and lambdas in OSTW can be stored inside variables and passed as parameters using function types.

## Syntax

```ts
parameter_type => return_type
(parameter_list) => return_type

const parameter_type => return_type
const (parameter_list) => return_type
```

### Examples

```ts
// In variable declaration. No parameters and no return value.
globalvar () => void functionVariable;

rule: 'Test'
{
    // The workshop method 'DestroyAllDummyBots' assigned to functionVariable.
    functionVariable = DestroyAllDummyBots;

    // Destroys all dummy bots!
    functionVariable();
}
```
The example below will disable a random button for the event player.
```ts
// An array of the workshop actions that enables or disables buttons.
((Player, Boolean) => void)[] buttonToggles = [
	SetPrimaryFireEnabled,
	SetSecondaryFireEnabled,
	SetJumpEnabled,
	SetMeleeEnabled,
	SetCrouchEnabled,
	SetReloadEnabled,
	SetAbility1Enabled,
	SetAbility2Enabled,
	SetUltimateAbilityEnabled
];

// Disable a random button for the event player
buttonToggles.Random().Invoke(EventPlayer(), false);
```

Undo/redo system I used in a new pathmap editor I was working on.

```ts
Boolean CanUndo: historyPage > 0;
Boolean CanRedo: historyPage < historyItems.Length;

globalvar Number historyPage; // The current point in history.
globalvar HistoryCatalog[] historyItems = []; // The undo list.

// Executes an action that can be undone and redone.
void Document(in HistoryCatalog catalogItem)
{
    // If we went back in time and something is documented, the future states are now stale so we can remove them.
    while (historyItems.Length > historyPage)
        historyItems.ModRemoveByIndex(historyPage);

    // Execute the action.
    catalogItem.Set();
    // Add the action to the history of actions.
    historyItems += [catalogItem];
    historyPage++;
}

// Represents a point in history
struct HistoryCatalog
{
    public () => void Set; // The action required to enter this state.
    public () => void Revert; // The logical inverse of 'Set' to backtrack out of this state.
}

void Undo()
{
    historyPage--;
    historyItems[historyPage].Revert();
}

void Redo()
{
    historyItems[historyPage].Set();
    historyPage++;
} 
```

### Constant function types

Constant function types are function types that cannot be changed after they have been assigned. They are created by denoting a function type with the `const` keyword like so:

```ts
const () => void myConstantFunction;
```

Constant function types can use constant workshop types such as `EffectRev`, `Location`, `HealthType`, etc as parameters. Constant function types are cheaper to call than normal function types. However, constant function types cannot be reassigned once they have been changed.

**Example**

The `Create HUD Text` and `Create Progress Bar HUD Text` workshop actions both take a parameter called "Location". Location values are normally constant and cannot be supplied with a variable. However, the code below allows us to store the location as the type `StoreableVariable` which can be converted to the constant `Location` workshop type.

```ts
enum StoreableLocation
{
	Left,
	Right,
	Top
}

void CastLocation(in StoreableLocation variable, const Location => void cast)
{
	switch (variable)
	{
		case StoreableLocation.Left: cast(Location.Left); break;
		case StoreableLocation.Right: cast(Location.Right); break;
		case StoreableLocation.Top: cast(Location.Top); break;
	}
}
...


// Randomly choose between the left and right hud location.
StoreableLocation location = [StoreableLocation.Left, StoreableLocation.Right].Random();

// Create the hud text
CastLocation(location, constLocation => {
	// Create the HUD text.
	CreateHudText(Text: 'Hello!', Location: constLocation);
	// Create the progress bar.
	CreateProgressBarHudText(Text: 'Progress: ', Value: 0, Location: constLocation);
});
```

## Lambdas

You can use lambdas to create anonymous functions.

### Syntax

```cs
(parameter_list) => { statements }
(parameter_list) => expression
parameter => { statements }
parameter => expression
```

### Examples

```ts
String => void anonymousMethod = text => {
	SmallMessage(AllPlayers(), text);
};

anonymousMethod("Hello everyone!");
```

```ts
(() => void)[] actionList = [
	() => {
		SmallMessage(AllPlayers(), 'Hi!');
	},
	DeclareMatchDraw,
	PauseMatchTime
];

foreach (() => void action in actionList)
	action();
```