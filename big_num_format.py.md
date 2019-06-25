This wiki page documents the functions found in `big_num_format/big_num_format.py`.

### Contents 

- [get_name()](#get_name)  
- [format_num()](#format_num)  

<a name="get_name"/>

## get_name()

`get_name(magnitude_over_3, shorten=False)`

#### Returns:

A string, containing a number name.

#### Arguments:

- `magnitude_over_3`  - (int) The floor of the power of 1000 of the number. e.g. 1 million would have a `magnitude_over_3` of 2.
  The current maximum value for `magnitude_over_3` is 100.
- `shorten` - (bool) Determines whether the function will return a symbol (comprised of a few letters) or a word.

#### Example:

```python
get_name(30, shorten=False)
# 'novemvigintillion'
get_name(30, shorten=True)
# 'NVg'
```

<a name="format_num"/>

## format_num()

`format_num(number, shorten=False, precision=0, decimal_precision=2)`

#### Returns:

A string, containing the formatted number.

#### Arguments:

- `number`  - (int, float) The number to be formatted.
  Max value is 1e303.
- `shorten` - (bool) Determines whether the function will return a symbol (comprised of a few letters) or a word.
- `precision` - (int) How many number names to use.
  - A value of 0 for `precision` means all possible number names will be used.
  - A negative value for `precision` means it will remove number names from the end of the number.
- `decimal_precision` - (int) Amount of decimal places to use for the last number.

#### Example:

```python
format_num(123456789.55)
# '123 million, 456 thousand and 789.55'
format_num(1e50/3, shorten=True, precision=5, decimal_precision=10)
# '33QDe 333qDe 333TDe 333DDe 333.3359375UDe'
```

