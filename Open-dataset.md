Open dataset is a conceptual model of data that allows the client to extend the number of values provided by a library.

Use open dataset when the user needs to complete the *predefined* values provided by the software in insrcadata table with *custom* values

There are two situations: in the common case we know in advance how to implement custom elements, but library authors may not know how clients will implement custom elements.

You can find an implementation for the two use cases in the [minister exemple](https://github.com/sebkeim/insrcdata/blob/main/examples/minister/rust-minister/src/opendataset.rs).

## custom implementation is defined
The best option is then to use an enum that will contain either a reference to insrcdata row or custom values.

Behaviors shared between predefined and custom elements can be defined as enum methods.


## implementation will be let to the client

In that case we have to use a trait that defines shared behavior. This trait will be implemented for insrcdata struct.

Clients of the library will implement the trait for their own implementation of custom elements.

