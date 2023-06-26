Gain access to all the records defined in a table.

## configuration file

In the *table* section, add the *array* field with the *true* value.
```toml
[[table]]
array = true
```
In future version, various optimization strategies may need to rearrange row order. Set the *sorted* to true if input row order must be preserved in the table.
 
## Rust code
  
The array flag will induce the generation of the static function *array()* inside the struct associated with the table.
This function will return a reference to the table.

## C code

For a table named *foo*, insrdata for C will generate a header file with : 
```C
static unsigned const FOO_TABLE_COUNT = ...;
extern const foo_t FOO_TABLE[FOO_TABLE_COUNT];
```

### coding advices
Never use hard-coded indexes in code : define [labels](./Column-label) if you need to access individual rows.

Direct indexing may still be useful for making efficient joins from external data. But you must be sure that you will never have to delete a row in the table.
 
