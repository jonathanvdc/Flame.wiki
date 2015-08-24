## A number of relevant interfaces
### Reflection-related interfaces (defined in `Flame`)
* `IMember` - the absolute base interface for anything that is not an expression or statement in Flame. Types, methods, parameters, generic parameters and fields are all members.
* `IType` - an interface for types.
* `ITypeMember` - an interface for things that are defined inside of a type, such as methods, fields and properties.
* `IMethod` - an interface for methods.

### Code-related interfaces (defined in `Flame.Compiler`)
#### Interfaces relating to back-ends
* `ICodeBlock` - Code blocks are opaque, back-end dependent structures that represent a sequence of instructions. Code blocks do not make a distinction between expressions and statements: each code block yields exactly one value, which may be nothing, that is, of type `void`.
* `ICodeGenerator` - Generates code blocks. Back-ends supply their own `ICodeGenerator` implementations, which are instantiated by individual method builders. It is a code generator's prerogative to just return null when asked to create a code block: some back-ends may not support certain constructs, or may only support a given construct if it has a certain form. It is the user of the code generator's responsibility to either circumvent the issue or throw an exception.