Floating point number type data.
 

## configuration file

In the table.col section, use the format field with the following values :
-  'f32' : for single-precision floating-point
-  'f64' : for double-precision floating-point 

 
## Rust code
In Rust code the numeric type with the same name will be used.
 
For example, if the table is named foo and the column is named bar with the field format = 'f32' 
the following method will be generated for struct Foo : 
```rust
fn bar(&self) -> f32 
```

## C code
In C code *float* will be used for single-precision
and *double* for double-precision values.

For example, if the table is named foo and the column is named bar with format = 'f64'  this function will be generated : 
```C
double foo_bar(const FOOT_t* s);
```

 