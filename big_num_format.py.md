This wiki page goes into detail about how names of numbers are determined.

The Wikipedia page named [Names of large numbers](https://en.wikipedia.org/wiki/Names_of_large_numbers) goes into more detail and is the main resource used.

### Contents 

- [get_name() Function](#get_name-function)  
- [Symbols](#symbols)  
- [Words](#words)  
- [Storing Names](#storing-names)  

<a name="get_name-function"/>

## get_name() Function

The main function used in big_num_format.py to find number names is the get_name() function. For more details, read up on the wiki page [big_num_format.py/#get_name](../big_num_format.py#get_name)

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

|       | **Units** | **Tens** | Hundreds |
| ----- | --------- | -------- | -------- |
| **1** | U         | De       | Cnt      |
| **2** | D         | Vg       | Dcn      |
| **3** | T         | Tg       | Tcn      |
| **4** | q         | qg       | qgn      |
| **5** | Q         | Qg       | Qgn      |
| **6** | s         | sg       | scn      |
| **7** | S         | Sg       | Sgn      |
| **8** | O         | Og       | Ogn      |
| **9** | N         | Ng       | Ngn      |

The symbols are always placed in ascending order, i.e: units, tens, etc.

#### Example

```python
get_name(834, shorten=True)
# 'TTgOgn'
```

<a name="words"/>

## Words

A special exception case is if the base -illion is 0. This returns a value of `thousand`.

For base -illion in between 1-9 inclusive, they have special cases.

| **Base -illion** | **Stem** |
| ---------------- | -------- |
| **1**            | mi       |
| **2**            | bi       |
| **3**            | tri      |
| **4**            | quadri   |
| **5**            | quinti   |
| **6**            | sexti    |
| **7**            | septi    |
| **8**            | octi     |
| **9**            | noni     |

For base -illion in between 10-99, it is not as easy as joining some words together. Some stems have special "flags" which require specific characters to be placed in between them before joining.

|       | **Units** | Units Flags | **Tens**     | Tens Flags | Hundreds     | Hundreds Flags |
| ----- | --------- | ----------- | ------------ | ---------- | ------------ | -------------- |
| **1** | un        |             | deci         | n          | centi        | n,x            |
| **2** | duo       |             | viginti      | m,s        | ducenti      | n              |
| **3** | tre       | s           | triginta     | n,s        | trecenti     | ns             |
| **4** | quattuor  |             | quadraginta  | n,s        | quadringenti | ns             |
| **5** | quinqua   |             | quinquaginta | n,s        | quingenti    | ns             |
| **6** | se        | s,x         | sexaginta    | n          | sescenti     | n              |
| **7** | septe     | m,n         | septuaginta  | n          | septingenti  | n              |
| **8** | octo      |             | octoginta    | m,x        | octingenti   | m,x            |
| **9** | nove      | m,n         | nonaginta    |            | nongenti     |                |

These flags are special to units word stems. When joining a unit word stem with any other word stem, if they have a common flag, that flag character must be placed in between the two stems before joining.

e.g.

"septe" and "triginta" have the common "n" flag. So, when joining them, "n" must be placed in between them, i.e. "septentriginta".

After combining all the stems together, the last character is omitted and "illion" is added to the end to get the final number name.

#### Special Exception Case

"tre" only has the "s" flag, however when being joined with a stem which has the "x" flag, "s" must be placed in between them.

e.g.

"octoginta" has the "x" flag, so when joining it with "tre", "s" should be placed in between them, i.e. "tresoctoginta".

#### Example

```python
get_name(834, shorten=False)
# 'trestrigintaoctingentillion'
```

<a name="storing-names"/>

## Storing Names

Symbols are stored in `symbols.txt`, while words are stored in `words.txt`.

Symbols and words are stored similarly, with the exception of special flags having to be stored in the words file.

Some of `words.txt`:

```
thousand
mi,bi,tri, ...
un,duo,tre_s, ...
deci_n,viginti_ms,triginta_ns, ...
centi_nx,ducenti_n,trecenti_ns, ...
```

#### Lines

1. The first line contains one name, which is the special exception case where `magnitude_over_3` is equal to 1.
2. The second line contains the special cases where `magnitude_over_3` is in between 2-10.
3. The third line contains the unit stems.
4. The fourth line contains the tens stems.
5. The fifth line contains the hundreds stems.

#### Storing Flags

Flags are simply stored by separating them from the stem with an underscore, e.g. `viginti_ms`.