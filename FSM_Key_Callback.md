# FSM.Key.Callback

Used to keeping the callbacks mapped to a target.

``` swift
public struct Callback:​ Hashable
```

## Inheritance

`Hashable`

## Properties

### `target`

Either the name of a state or an event depending on which
callback type the key refers to. It can also be empty for a non-target.

``` swift
let target:​ String
```

### `type`

The situation when the callback will be run.

``` swift
let type:​ Category
```

## Methods

### `hash(into:​)`

``` swift
public func hash(into hasher:​ inout Hasher)
```

### `==(lhs:​rhs:​)`

``` swift
public static func ==(lhs:​ Callback, rhs:​ Callback) -> Bool
```
