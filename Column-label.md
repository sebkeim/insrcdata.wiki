Define labels to access individual rows from your source code

## configuration file

In the table.col section, use the format field with the 'label' value 

The csv doesn't need to define a label for each row : empty labels will be ignored

## Rust code

An enum containing all the label will be generated. 
This enum implements the Deref Trait to allow direct access to the fields of the corresponding row in the generated array.

Identifiers are automatically converted to  UpperCamelCase.
 
## C code

Define an enum that contains the index of the row in the generated array.

Identifiers are automatically converted to SHOUTY_SNAKE_CASE.


## coding advice

We believe that labels should be consistent between all your projects and that it is a good idea to let the domain experts maintain the list of this labels. 
 
To be compatible with various programming languages we have to be  strict about  what is a  valid  identifier : 
an identifier can have ASCII letters (both uppercase and lowercase letters), digits and underscores. The first letter of an identifier should be a letter. 

Don't rely on case to differentiate two identifiers :  identifier case will be automatically converted to  target language conventions 

We suggest the use of SHOUTY_SNAKE_CASE identifiers in source.csv files


 
