# Extensions on Sequence

## Methods

### `all(matching:)`

Whether all elements of the collection match the given condition.

``` swift
func all(matching condition: (Element) throws -> Bool) rethrows -> Bool 
```

#### Parameters

  - condition: Condition to evaluate all elements.

### `none(matching:)`

Whether no elements match the given condition.

``` swift
func none(matching condition: (Element) throws -> Bool) rethrows -> Bool 
```

#### Parameters

  - condition: Condition to evaluate each element.

### `any(matching:)`

Whether any element matches the given condtion.

``` swift
func any(matching condition: (Element) throws -> Bool) rethrows -> Bool 
```

#### Parameters

  - condition: Condition to evaluate all elements.

### `reject(where:)`

Remove all elements matching the given condition.  Returns all non-matching elements.

``` swift
func reject(where condition: (Element) throws -> Bool) rethrows -> [Element] 
```

#### Parameters

  - condition: Condition to evaluate all elements.

### `sum()`

Sum of all elements in the given sequence.

``` swift
func sum() -> Element 
```
