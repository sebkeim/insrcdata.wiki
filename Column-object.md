references to object defined in source code
 
## configuration file

In the table.col section, use the 'format' field with the 'object' value 

You will have to define a table.col.target subsection for each target language
- lang: filename extension corresponding to  the target language ( 'rs' or 'c')
- type: exposed type for the table column
- template: table value generator, this string must contain a {} that will be replaced by source value
- import: external dependencies
 
## Rust code
external will generate a use directive

## C code
type use prefix notation (eg int* xx); you will need to create a typedef for pointers to functions.

external will generate an #include directive.