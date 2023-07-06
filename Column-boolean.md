Boolean data type is used for values that can be true or false.
 

## configuration file

In the table.col section, use the format field with the 'bool' value.

In data source, you can use true/false yes/no and 1/0 values. Case is insensitive.
 
## Rust code
In Rust code the *bool* type  will be used.
 
For example, if the table is named foo and the column is named bar with the field format = 'bool' 
the following method will be generated for struct Foo : 
```rust
fn bar(&self) -> bool 
```

## C code
In C code the *bool* type defined by <stdbool.h> header is used.

 
For example, if the table is named foo and the column is named bar with format = 'bool'  this function will be generated : 
```C
bool foo_bar(const FOOT_t* s);
```

 