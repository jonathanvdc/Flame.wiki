## A number of relevant interfaces
### Reflection-related interfaces (Flame)
* `IMember` - The common interface for anything that is not an expression or statement in Flame. Types, methods, parameters, generic parameters and fields are all members. All members have a name, a full name, and a sequence of attributes.
* `IType` - An interface for types.
* `ITypeMember` - An interface for things that are defined inside of a type, such as methods, fields and properties.
* `IMethod` - An interface that methods implement.

### Code-related interfaces (Flame.Compiler)
#### Back-ends
* `ICodeBlock` - Code blocks are opaque, back-end dependent structures that represent a sequence of instructions. Code blocks do not make a distinction between expressions and statements: each code block yields exactly one value, which may be nothing, that is, of type `void`.
* `ICodeGenerator` - Generates code blocks. Back-ends supply their own `ICodeGenerator` implementations, which are instantiated by individual method builders. It is a code generator's prerogative to just return null when asked to create a code block: some back-ends may not support certain constructs, or may only support a given construct if it has a certain form. It is the responsibility of the code generator's user to either circumvent the issue by constructing an equivalent block or throw an exception.

#### Code representation
Flame has a strongly-typed in-memory IR, which is built mainly on top of the `IExpression` and `IStatement` interfaces.

* `INode` - A simple interface that encapsulates the notion of using a code generator to construct a single code block. Both expressions and statements are nodes.
* `IExpression` - Every expression has a type, and yield a single value of that type. Expressions also have a `IsConstant` property, which tells if the expression is a compile-time constant, and an `Evaluate` method, which tries to evaluate the expression at compile-time. `null` is returned if evaluation proves impossible. Expressions have an `Optimize` method, which optimizes the expression and its sub-expressions. This `Optimize` method is no comprehensive approach to optimization, because it cannot take into account other expressions that are not sub-expressions of this expression, but it is highly suitable for constant-folding and reducing the node tree's complexity.
* `IStatement` - All statements are of type `void`. They can be checked tested for emptiness (having no side-effects), and have an `Optimize` method that is analogous to `IExpression.Optimize`.
* `IVariable` - A common interface for objects that support creating a get-expression, a set-statement, and a release-statement, which flag the variable as a candidate for reuse.
* `INodeVisitor` - Node visitors visit expressions and statements (which each define an appropriate `Accept` method), and analyze or modify the node tree. Just about all analysis and optimization *passes* use a node visitor under the hood.
* `IPass<TIn, TOut>` - Defines a pass or transformation in a very generic way. A pass takes input and produces an output value based on that. Passes are also free to print log entries or modify external objects.

#### IO
Flame passes around a single "log" object, `ICompilerLog`, which produces both input and output.
* `ICompilerLog` - A "log" that provides compiler options and can log errors, warnings, messages and events.
* `ICompilerOptions` - Compiler options are a set of strictly managed, read-only options. A value for specific keys can be retrieved by calling `T GetOption<T>(string Key, T Default)`, and `bool HasOption(string Key)` allows you to check if a key is present.
* `LogEntry` - Contains a string that represents the entry's name, and a markup node that represents its contents. Log entries are used when logging an error, warning, message or event with a compiler log. Log entries also have a useful `this(string Name, IMarkupNode Contents, SourceLocation Location)` constructor, which will append a diagnostics node to the given log contents.
* `IMarkupNode` (defined in Pixie) - A data structure that contains a node type, a sequence of attributes, and a number of children. Markup nodes are interpreted by the output formatter based on their node types. `NodeConstants` define some useful node types.
* `SourceLocation` - Represents a region of source code. Source locations are used to provide accurate diagnostics about the original source code, the source AST, or the intermediate representation.

