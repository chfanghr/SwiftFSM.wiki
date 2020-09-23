# FSM.FSMError

Errors that could be returned in transition

``` swift
public enum FSMError
```

## Inheritance

`CustomStringConvertible`, `Error`

## Enumeration Cases

### `inTransition`

An asynchronous transition is already in progress.

``` swift
case inTransition(event:​ String)
```

  - event:​ The invalid event.

### `invalidEvent`

Given event cannot be called in current state.

``` swift
case invalidEvent(event:​ String, state:​ String)
```

  - event:​ The invalid event.

  - state:​ Current state of the machine.

### `unknownEvent`

Given event is not defined.

``` swift
case unknownEvent(event:​ String)
```

  - event:​ The undefined event.

### `notInTransition`

No asynchronous event is in transition.

``` swift
case notInTransition
```

### `noTransition`

No transition have happened but callback throws.
For example if the source and destination states are the same.

``` swift
case noTransition(error:​ Error?)
```

  - error:​ The error thrown from the callback function.

### `canceledEvent`

A callback have canceled a transition with error.

``` swift
case canceledEvent(error:​ Error?)
```

  - error:​ The error thrown from the callback function.

### `async`

The machine have already in an asynchronous transition.

``` swift
case async(error:​ Error?)
```

  - error:​ The error thrown from the callback function.

### `unknownState`

Given state is not existed in the machine.

``` swift
case unknownState(state:​ String)
```

  - state:​ The invalid state.

### `unknown`

Internal error and should never occurred.

``` swift
case unknown
```

## Properties

### `description`

``` swift
var description:​ String
```
