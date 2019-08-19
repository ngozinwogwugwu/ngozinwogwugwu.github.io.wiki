# An Array of Sequences
- listcomp is meant to do one thing only: to build a new list.
``` python
new_thing = [letter for letter in thing]
```
- you can put in some conditionals, if you want. This is like `map` or `filter`
``` python
new_thang = [letter for letter in thing if letter > 'm']
```

### Cartesian Products
You can use list comp for matrix multiplication, if you're okay with the individual elements being tuples

### Generators
Iterators that you can only iterate over once
- They generate values on the fly rather than storing them in memory
