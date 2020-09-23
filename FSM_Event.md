# FSM.Event

The info that get passed as a reference to callbacks in the collection.

``` swift
public class Event:​ CustomStringConvertible
```

## Inheritance

`CustomStringConvertible`

## Properties

### `machine`

A reference to the current FSM.

``` swift
var machine:​ FSM
```

### `event`

The name of event.

``` swift
let event:​ String
```

### `src`

The state before transition.

``` swift
let src:​ String
```

### `dst`

The state after transition.

``` swift
let dst:​ String
```

### `args`

An optional list of arguments passed to callbacks.

``` swift
var args:​ [Any] = []
```

### `description`

``` swift
var description:​ String
```

## Methods

### `cancel(error:​)`

Can be called in before\_*EVENT* or leave\_*STATE* to cancel the
current transition before it happens. It takes an optional error, which will
overwrite `self.error`  if set before.

``` swift
public func cancel(error:​ Error? = nil)
```

### `async()`

Can be called in leave\_*STATE* to do an asynchronous state transition.

``` swift
public func async()
```

The current state transition will be on hold in the old state until a final
call to Transition is made. This will comlete the transition and possibly
call the other callbacks.
