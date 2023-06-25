*insrcdata* can generate indexes for fast lookup of code by data.

It will generate methods for getting an iterator over all the rows that contain a value inside the [start:stop] range.

Note that range use closed interval : the iterator  return any row r such as r.value>=start  and r.value<=stop. This make easier to search for  r.value==target ( just set start = stop = target).
 
## configuration file

In *col* section add the *range* field with the *true* value.
```toml
[[table.col]]
range = true
```
 
## Rust code

If the column is named *foo* the generated struct will define a method named *foo_range*.
This method will take two parameters *start* and *stop* of the same type as the column getter 
and will return an iterator that yield reference to struct rows.


## C code

If the table is named *foo* and column is named *bar* a function named *foo_bar_range* will be generated.
This function will take two parameters *start* and *stop* of the same type as the column getter function 
and will return a struct of type *foo_iter_t*. Call *foo_next* on that struct to iterate over the rows that match the searched range.

 
