
This minimalist sample with step by step instructions will let you create your first *insrcdata* project for the Rust target language.

You will need to have insrcdata but also [Rust toolchain](https://www.rust-lang.org/tools/install) installed on your computer. 


### generate a new cargo project 

```console
cargo new hello_world --bin  
cd hello_world
```

### create data file
At the root of the project, create a text file helloworld.csv with the following three lines :

```csv
sentence
Hello
World !
```

The first line of the file is a header that define the name of the columns.
So helloworld.csv file define a table with two entries of one column named "sentence".

### project configuration file

Again at the root of the project, create hellodata.toml :

```toml
dest = 'src/hellodata.rs'

[[table]]
src = "helloworld.csv"
name = 'HelloWorld'
array = true

[[table.col]]
name = 'sentence'
```

dest : specify where de generated source must be written. The .rs extension target the Rust language.

Our project contain only one table corresponding to the helloworld.csv file we created above. We want the generated array to be named HelloWord. The array flag will create a public getter to the generated  array, we will need it to iterate over the rows of the table.

Finally the table will contain a single column, that will match the field with the same name *sentence* in generated source code.

### generate source

open a terminal in this directory and type the command

```console
insrcdata helloworld.toml
```

You main need to prefix insrcdata by its actual location if it is not in your executable search PATH.
The command  produce the file src/hellodata.rs  

### write the main function
Complete src/main.rs to access the data. 
This code will iterate over all the rows of HelloWorld array and print the content of the field sentence() for each row.

```rust
mod hellodata;
fn main() {
    for row in hellodata::HelloWorld::array() {
        println!("{}", row.sentence());
    }
}
```

### build and run

```console
cargo run
```
will output

```console
Hello
World !
```