Integer type data for numeric values.
 

## configuration file

In the table.col section, use the format field with the following values :
-  'i8' ,  'i16',  'i32',  'i64' : for signed values
-  'u8' ,  'u16',  'u32',  'u64' : for positives values

 
## Rust code
In Rust code the numeric type with the same name will be used.
 
For example, if the table is named foo and the column is named bar with the field format = 'u32' 
the method will be generated for struct Foo : 
```rust
fn bar(&self) -> u32 
```

Using a getter method instead of granting direct access to struct member will allow various optimizations. Current version of insrcdata is able to save space when the range of values actually stored in the field can fit in a shorter integer type that will be used by struct member.

## C code
In C code int8_t, int16_t, int32_t and int64_t will be used for signed values
and uint8_t, uint16_t, uint32_t, uint64_t for positive values.

For example, if the table is named foo and the column is named bar with  format = 'u32'  this function will be generated : 
```C
uint32_t foo_bar(const FOOT_t* s);
```

 