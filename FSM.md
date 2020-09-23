# FSM

The state machine that holds the current state.

``` swift
public class FSM
```

## Nested Type Aliases

### `Callback`

``` swift
public typealias Callback = (_ event:​ Event) -> ()
```

## Initializers

### `init(initial:​events:​callbacks:​)`

Construct a FSM from events and callbacks.

``` swift
public init(initial:​ String, events:​ [EventDesc], callbacks:​ [String:​ Callback] = [:​])
```

The events and transitions are specified as an array of `EventDesc` classes.
Each Event is mapped to one or more internal transitions
from `EventDesc.sources` to `EventDesc.destination`.

Callbacks are added as a dictionary where the key is parsed
as the callback event as follows, and called in the same order:​

1.  before\_*EVENT* - called before event named *EVENT*

2.  before\_event - called before all events

3.  leave\_*OLD\_STATE* - called before leaving *OLD\_STATE*

4.  leave\_state - called before leaving all states

5.  enter\_*NEW\_STATE* - called after entering *NEW\_STATE*

6.  enter\_state - called after entering all states

7.  after\_*EVENT* - called after event named *EVENT*

8.  after\_event - called after all events

There are also two short form versions for the most commonly used callbacks.
They are simply the name of the event or state:​

1.  *NEW\_STATE* - called after entering *NEW\_STATE*

2.  *EVENT* - called after event named *EVENT*

If both a shorthand version and a full version is specified it is undefined
which version of the callback will end up in the internal map. This is due
to the psuedo random nature of swift dictionaries. No checking for multiple keys is
currently performed.

## Properties

### `initialState`

The predefined initial state of the machine.

``` swift
let initialState:​ String
```

### `transitions`

Dictionary which maps events and source states to destination states.

``` swift
let transitions:​ [Key.Event:​ String]
```

### `callbacks`

Dictionary which maps events and targets to callback functions.

``` swift
let callbacks:​ [Key.Callback:​ Callback]
```

### `allStates`

All valid states of the machine.

``` swift
var allStates:​ Set<String>
```

### `allEvents`

All events of the machine.

``` swift
var allEvents:​ Set<String>
```

## Methods

### `fire(event:​_:​)`

Initiates a state transition with the named event.

``` swift
public func fire(event:​ String, _ args:​ Any) -> Error?
```

The call takes a variable number of arguments that will be passed to the
callback, if defined.

It will return nil if the state change is ok or one of these errors:​

  - `event` inappropriate because previous transition did not complete

  - `event` inappropriate in current state Y

  - `event` does not exist

  - internal error on state transition

The last error should never occur in this situation and is a sign of an
internal bug.

#### Parameters

  - event:​ Event to be raised.
  - args:​ Arguments for callback functions.

### `completeTransition()`

Completes the pending async transition.

``` swift
public func completeTransition() -> Error?
```

### `can(fire:​)`

Indicates whether the given event can be raised in current state or not.

``` swift
public func can(fire event:​ String) -> Bool
```

### `set(current:​)`

Allows users to move to the given state from the current state.
The given state must be vaild for the machine.

``` swift
public func set(current state:​ String) -> Error?
```

### `current()`

The current state of the machine.

``` swift
public func current() -> String
```

### `isCurrent(state:​)`

``` swift
public func isCurrent(state:​ String) -> Bool
```

### `reset()`

Set the machine's state to initialState.

``` swift
public func reset()
```
