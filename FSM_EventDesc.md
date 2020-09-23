# FSM.EventDesc

Represent an event when initializing the FSM.

``` swift
public struct EventDesc
```

The event can have one or more source states that is valid for performing
the transition. If the FSM is in one of the source states it will end up in
the specified destination state, calling all defined callbacks as it goes.

## Initializers

### `init(sources:​event:​destination:​)`

``` swift
public init(sources:​ [String], event:​ String, destination:​ String)
```

### `init(source:​event:​destination:​)`

``` swift
public init(source:​ String, event:​ String, destination:​ String)
```

## Properties

### `name`

The event name used when calling for a transition.

``` swift
let name:​ String
```

### `sources`

``` swift
let sources:​ [String]
```

### `destination`

The destination state that the FSM will be in if the transition succeeds.

``` swift
let destination:​ String
```
