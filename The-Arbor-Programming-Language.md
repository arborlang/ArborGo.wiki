The Arbor programming language is meant to be a web-first language inspire in part by Golang, Python, Elixir, and TypeScript. Arbor's primary motivation is to target WebAssembly and provide machinations for building great web first services. At current, it is really just a play thing to play around with concepts. 

## Ideas

### Paradigm
The style of Arbor is meant to be functional. Every feature of Arbor should not have side effects, and every function should return the same value based on the same input.

### Typing
Arbor aims to be a strongly typed, but flexible language. The type system is based largely off of typescript, where you basically define type guards. However, unlike typescript, there is no `any` type. Typing in Arbor is primarily for communication between developers, and also, I don't want to worry about type checking at runtime because I am lazy 🤷. 

### Assignment
One weird experiment I would like to try with Arbor is that everything is a value. Instead of defining things like functions and structs with specialized keywords (ie `struct Foo {. . . }` or `function Bar(a, b, c) {...}`) you define these special constructs like so: `const Foo = struct{. . .}` or `const Bar = (a, b, c) -> {. . .}`. The idea is to keep Arbor's syntax easy to use and to emphasize that Arbor's constructs are not much different from any other value. The idea is that we can pass a struct around like any other value. 