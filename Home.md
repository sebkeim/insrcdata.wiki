*insrcdata* is a source code generator for embedding tabular data as a static arrays

It can currently write code for the C and Rust programming languages.

## Introduction

Tabular data are organized  in rows and columns, where each row of the table represents a single record. All records in a given table share the same structure since the columns are the fields of that kind of record.
 
To make the data accessible from your source code, insrcdata will generate the definition of a struct representing  a record in the table and a getter method  by column, allowing access to the values of each field.

As an example, given the following table named *PERSON*

|First name|Last name|Age|
|---|---|---|
|Tinu|Elejogun|14| 
|Javier|Zapata|28| 
|Lily|McGarrett|18|


insrcdata for Rust will generate code that looks like :

```csv
impl Person {
    pub fn first_name(&self) -> &'static str { ... }
    pub fn last_name(&self) -> &'static str { ... }
    pub fn age(&self) -> u8  { ... }
}
```

It will also create methods for retrieving a particular record,  either by searching for the value of one field or by using a symbolic label that targets a specific row.

And it can also work with joins between tables, allowing a field in the first table to contain a reference to a record in the second table.

## Tutorials
- [HelloWorld](./Hello-World-tutorial): a minimalist sample that displays the famous “Hello, World!”
- [Rust build script](./Rust-build-script): call insrcdata from build.rs in your cargo project
 
## References
- [Design principles](./Design-principles) : considerations about  the functions and architecture of *insrcdata*

### Functions
- [Range searching](./Range-searching): indexed search of rows by values
- [Array accessor](./Array-accessor): to access all the records defined in a table
- [Single value](./Single-value): remove duplicate rows

### Columns data types
- [Integer](./Column-integer): 8, 16, 32 and 64 bits, signed or unsigned integer data type
- [Float](./Column-float):   32 and 64 bits, floating point number data type
- [String](./Column-string): string data type
- [Boolean](./Column-boolean): boolean data type
- [Object](./Column-object): references to object defined in source code
- [Label](./Column-label): define labels to access individual rows from your source code
- [Join](./Column-join): manage references between tables
- [Variant](./Column-variant): each row can link to a record in a specific table 

## Howto
- [Custom methods](./Custom-methods): add custom methods to generated structures in Rust
- [Optional values](./Optional-values): available strategies to handle optional values
- [Many-to-many join](./Many-to-many-join): n-n relationship between two tables
- [Persistent identifiers](./Persistent-identifiers): save a reference to a row in database 
- [Open dataset](./Open-dataset): allow clients to extend a table

