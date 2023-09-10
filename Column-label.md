Define labels to access individual rows from your source code

## configuration file

In the table.col section, use the format field with the 'label' value. 

The enum type implementing the label collection will be take the name of the column.

The csv doesn't need to define a label for each row : empty labels will be ignored

The `label_helps` option can be set with the name of the column to use when generating inline help comment

## Rust code

An enum containing all the label will be generated. 
This enum implements the Deref Trait to allow direct access to the fields of the corresponding row in the generated array.

Identifiers are automatically converted to  UpperCamelCase.

You can use the `as_label` option to generate a method that will return the enum variant corresponding to the row. 
This option take a string argument, which is the name of the generated method.
 
## C code

Define an enum that contains the index of the row in the generated array.

Identifiers are automatically converted to SHOUTY_SNAKE_CASE.

Two methods will be generated to respectively retrieve a row from a label and the label for a row;
if you have defined a table *foo* with a label column *foos* insrdata for C will produce :
```C
typedef struct {
...
} foo_t;
typedef enum {
...
} foos_t;
const struct foo_t* foo_from_foos(foos_t label);
const struct foos_t foo_foos(const foo_t *row);
```
Note that this functions doesn't check that the label is actually defined.

## coding advice

We believe that labels should be consistent between all your projects and that it is a good idea to let the domain experts maintain the list of this labels. 
 
To be compatible with various programming languages we have to be  strict about  what is a  valid  identifier : 
an identifier can have ASCII letters (both uppercase and lowercase letters), digits and underscores. The first letter of an identifier should be a letter. 

Don't rely on case to differentiate two identifiers :  identifier case will be automatically converted to  target language conventions 

We suggest the use of SHOUTY_SNAKE_CASE identifiers in source.csv files

You should use the plural form of the table as enum type name. 
 
