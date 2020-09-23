# FSM.Key.Event

Used to storing the transition map.

``` swift
public struct Event:​ Hashable
```

## Inheritance

`Hashable`

## Properties

### `event`

The name of the event that the keys refers to.

``` swift
let event:​ String
```

### `src`

Source from where the event can transition.

``` swift
let src:​ String
```

## Methods

### `hash(into:​)`

``` swift
public func hash(into hasher:​ inout Hasher)
```

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ Event, rhs:​ Event) -> Bool
```
