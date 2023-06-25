data for string values.
 
 


## configuration file

In the table.col section, use the format field with the 'str' value 

The csv data file should be UTF-8 encoded.

## Rust code
In Rust code the &str type will be used.
 
## C code
Generated functions use char* datatype for string access. 
You should assume UTF-8 encoding for non ASCII characters.

## coding advice

String indexing is intended for alphanumeric codes and not for human readable strings : strings are ordered [lexicographically by their byte values](https://doc.rust-lang.org/std/primitive.str.html#impl-Ord-for-str). This orders Unicode code points based on their positions in the code charts. This is not necessarily the same as “alphabetical” order, which varies by language and locale.

