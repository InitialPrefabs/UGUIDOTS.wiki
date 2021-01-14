# Important!

Currently, the legacy input system is the only one supported. Additionally, there is no support for mobile yet. The 
plan is to eventually move away from the legacy input system and _only_ support the new Input System.

## Input Entity

The Input Entity is an entity which is made up of a `DynamicBuffer<Cursor>` and a `PrimaryMouseKeyCode` component. 

### Cursor

The `Cursor` struct stores the Position of the mouse and the `ClickState` of the mouse. This is to eventually allow 
support for storing multiple cursors (e.g. mobile).

### PrimaryMouseKeyCode

The `PrimaryMouseKeyCode` stores the `KeyCode` which should be listened to for clicks. Mouse0 should generally be used 
for detecting click since it is most common for games, but this can be rebounded via the 
`PrimaryMouseAuthoring`. component.

## StandaloneMouseCollisionSystem

The `StandaloneMouseCollisionSystem` runs on the main thread and writes the state of the mouse click to the first cursor. 
If the Mouse is released via `Input.GetKeyDown` then the Cursor State will be `ClickState.Release`. If the Mouse is 
clicked for the first time after release, then the Cursor State will be `ClickState.Enter`. Lastly if the Mouse is held, 
then the Cursor State will be `ClickState.Stay`.
