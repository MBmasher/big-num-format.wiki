This wiki page goes into detail about how names of numbers are determined.

The Wikipedia page named [Names of large numbers](https://en.wikipedia.org/wiki/Names_of_large_numbers) goes into more detail and is the main resource used.

### Contents 

- [get_name() Function](#get_name-function)  
- [Symbols](#symbols)  
- [Words](#words)  
- [Storing Names](#storing-names)  

<a name="get_name-function"/>

## get_name() Function

The main function used in big_num_format.py to find number names is the get_name() function. Its arguments are as follows:

`get_name(magnitude_over_3, shorten=False)`

#### Explanation of arguments

- `magnitude_over_3` is simply the floor of the power of 1000 of the number. e.g. 1 million would have a `magnitude_over_3` of 2.
  The current maximum value for `magnitude_over_3` is 99.

- `shorten` is a boolean that determines whether the function will return a symbol (comprised of a few letters) or a word. e.g.

  ```python
  get_name(30, shorten=False)
  # 'novemvigintillion'
  get_name(30, shorten=True)
  # 'NVg'
  ```

  Default value is False.

<a name="symbols"/>

## Symbols

The "base -illion" simply refers to the power of 1000 minus 1.

A special exception case is if the base -illion is 0. This returns a value of `k`.

For base -illion in between 1-9 inclusive, they have special cases.

| **Base -illion** | **Symbol** |
| ---------------- | ---------- |
| **1**            | M          |
| **2**            | B          |
| **3**            | T          |
| **4**            | q          |
| **5**            | Q          |
| **6**            | s          |
| **7**            | S          |
| **8**            | O          |
| **9**            | N          |

For base -illion in between 10-99, symbols are simply used to represent the units and tens digit of the base -illion and concatenated together.

|       | **Units** | **Tens** |
| ----- | --------- | -------- |
| **1** | U         | De       |
| **2** | D         | Vg       |
| **3** | T         | Tg       |
| **4** | q         | qg       |
| **5** | Q         | Qg       |
| **6** | s         | sg       |
| **7** | S         | Sg       |
| **8** | O         | Og       |
| **9** | N         | Ng       |

The symbols are always placed in ascending order, i.e: units, tens, etc.

#### Example

```python
get_name(79, shorten=True)
# 'OSg'
```

<a name="words"/>

## Words

A special exception case is if the base -illion is 0. This returns a value of `thousand`.

For base -illion in between 1-9 inclusive, they have special cases.

| **Base -illion** | **Word**    |
| ---------------- | ----------- |
| **1**            | million     |
| **2**            | billion     |
| **3**            | trillion    |
| **4**            | quadrillion |
| **5**            | quintillion |
| **6**            | sextillion  |
| **7**            | septillion  |
| **8**            | octillion   |
| **9**            | nonillion   |

For base -illion in between 10-99, it is not as easy as joining some words together. Some stems have special "flags" which require specific characters to be placed in between them before joining.

|       | **Units** | Units Flags | **Tens**          | Tens Flags |
| ----- | --------- | ----------- | ----------------- | ---------- |
| **1** | un        |             | decillion         | n          |
| **2** | duo       |             | vigintillion      | m,s        |
| **3** | tre       | s           | trigintillion     | n,s        |
| **4** | quattuor  |             | quadragintillion  | n,s        |
| **5** | quinqua   |             | quinquagintillion | n,s        |
| **6** | se        | s,x         | sexagintillion    | n          |
| **7** | septe     | m,n         | septuagintillion  | n          |
| **8** | octo      |             | octogintillion    | m,x        |
| **9** | nove      | m,n         | nonagintillion    |            |

These flags are special to units word stems. When joining a unit word stem with any other word stem, if they have a common flag, that flag character must be placed in between the two stems before joining.

e.g.

"septe" and "trigintillion" have the common "n" flag. So, when joining them, "n" must be placed in between them, i.e. "septentrigintillion".

#### Special Exception Case

"tre" only has the "s" flag, however when being joined with a stem which has the "x" flag, "s" must be placed in between them.

e.g.

"octogintillion" has the "x" flag, so when joining it with "tre", "s" should be placed in between them, i.e. "tresoctogintillion".

#### Example

```
get_name(79, shorten=False)
# 'octoseptuagintillion'
```

<a name="storing-names"/>

## Storing Names

Symbols are stored in `symbols.txt`, while words are stored in `words.txt`.

Symbols and words are stored similarly, with the exception of special flags having to be stored in the words file.

Some of `words.txt`:

```
thousand
million,billion,trillion, ...
un,duo,tre_s, ...
decillion_n,vigintillion_ms,trigintillion_ns, ...
```

#### Lines

1. The first line contains one name, which is the special exception case where `magnitude_over_3` is equal to 1.
2. The second line contains the special cases where `magnitude_over_3` is in between 2-10.
3. The third line contains the unit stems.
4. The fourth line contains the tens stems.

#### Storing Flags

Flags are simply stored by separating them from the stem with an underscore, e.g. `vigintillion_ms`.

