# Extensions on UITableView

## Properties

### `indexPathForLastRow`

IndexPath of the tableviews last row.

``` swift
var indexPathForLastRow: IndexPath? 
```

### `lastSection`

Index of the tableviews last section.

``` swift
var lastSection: Int? 
```

## Methods

### `indexPathForLastRow(inSection:)`

IndexPath of the last row in a given section or nil.

``` swift
func indexPathForLastRow(inSection section: Int) -> IndexPath? 
```

#### Parameters

  - section: Section to evaluate.
