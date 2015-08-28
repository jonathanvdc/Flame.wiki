## Introduction
Flame has a tree-based, strongly typed, in-memory IR, based on virtual (interface) dispatch. Every IR node is either a statement (implements [`IStatement`](https://github.com/jonathanvdc/Flame/blob/ef6c97b35c86ce5d4794972d352ec484a0b6a1e1/Flame.Compiler/IStatement.ds)) or an expression (implements [`IExpression`](https://github.com/jonathanvdc/Flame/blob/ef6c97b35c86ce5d4794972d352ec484a0b6a1e1/Flame.Compiler/IExpression.ds)), both of which inherit from the [`INode`](https://github.com/jonathanvdc/Flame/blob/ef6c97b35c86ce5d4794972d352ec484a0b6a1e1/Flame.Compiler/INode.ds) interface. All nodes therefore have an [`ICodeBlock`](https://github.com/jonathanvdc/Flame/blob/ef6c97b35c86ce5d4794972d352ec484a0b6a1e1/Flame.Compiler/Emit/ICodeBlock.ds)` Emit(`[`ICodeGenerator`](https://github.com/jonathanvdc/Flame/blob/ef6c97b35c86ce5d4794972d352ec484a0b6a1e1/Flame.Compiler/Emit/ICodeGenerator.ds)`)` implementation, which creates a platform-specific "code block" that represents the actions performed by the IR node.

Unlike IR nodes, code blocks *do not* have a clear expression/statement distinction. Instead, every code block is essentially an expression, which may be of type `void`, i.e. yield no value. Instructing the code generator to create a "sequence" block will always select the non-`void` code block. IR nodes *do* have an expression/statement distinction, because it avoids implicitly discarding values, and aids node-based optimization.

Every IR node can be optimized by calling its `Optimize` method. `Optimize` typically performs simple optimizations, such as constant folding and selecting a branch at compile-time. Furthermore, `Optimize` also optimizes the node's children, so the following snippet of C code:

    2 + 3 > 9 ? 10 : 50 * 2

will be optimized to:

    100

Optimizations that extend beyond the reach of a single node and its children, such as constant propagation, are usually performed by creating an [`INodeVisitor`](https://github.com/jonathanvdc/Flame/blob/ef6c97b35c86ce5d4794972d352ec484a0b6a1e1/Flame.Compiler/INode.ds) implementation, which then visits and optimizes the IR tree.

## Examples
### [Ackermann–Péter function](https://en.wikipedia.org/wiki/Ackermann_function)
This example demonstrates creating comparison and arithmetic expressions, as well as selection control flow, and calling a function.

#### C# implementation

    public static int Ackermann(int m, int n)
    {
        if (m == 0) 
            return n + 1;
        else if (n == 0)
            return Ackermann(m - 1, 1);
        else
            return Ackermann(m - 1, Ackermann(m, n - 1));
    }

#### Constructing an IR tree
The following C# code will construct a Flame IR tree to match the given source code. Note that, although the *expression* that creates a delegate for the declaring method is cached, its *value* is not. Because of this, the expression's `Emit` method will be called three times, resulting in three code blocks, whose invocations will be converted into direct calls by the back-end.

    // Gets the declaring method (i.e. the Ackermann function).
    IMethod declMethod = ...;
    
    // Maps the function's parameters to "variables":
    // objects that support creating a get-expression and a set-statement.
    IParameter[] parameters = declMethod.GetParameters();
    var argM = new ArgumentVariable(parameters[0], 0);
    var argN = new ArgumentVariable(parameters[1], 1);

    // 'methodDelegate' is a delegate that refers to the declaring method (the Ackermann function).
    // The second argument (which represents the `this` reference) to this get-method expression is `null`,
    // because the declaring method is `static`.
    var methodDelegate = new GetMethodExpression(declMethod, null);

    // 'firstBody' is IR for `return n + 1;`, 'firstCond' is IR for `m == 0`
    var firstBody = new ReturnStatement(new AddExpression(argN.CreateGetExpression(), new Int32Expression(1)));
    var firstCond = new EqualityExpression(argM.CreateGetExpression(), new Int32Expression(0));
    
    // 'secondBody' is IR for `return Ackermann(m - 1, 1);`, 'secondCond' is IR for `n == 0`
    var secondBody = new ReturnStatement(methodDelegate.CreateInvocationExpression(new IExpression[] 
    {  
        new SubtractExpression(argM.CreateGetExpression(), new Int32Expression(1)),
        new Int32Expression(1)
    }));
    var secondCond = new EqualityExpression(argN.CreateGetExpression(), new Int32Expression(0));

    // 'thirdBody' is IR for `return Ackermann(m - 1, Ackermann(m, n - 1));`
    var thirdBody = new ReturnStatement(methodDelegate.CreateInvocationExpression(new IExpression[]
    {
        new SubtractExpression(argM.CreateGetExpression(), new Int32Expression(1)),
        methodDelegate.CreateInvocationExpression(new IExpression[] 
        {
            argM.CreateGetExpression(),
            new SubtractExpression(argN.CreateGetExpression(), new Int32Expression(1))
        })
    }));

    // Now, we'll put all of that together, by embedding the above in if/else statements.
    return new IfElseStatement(firstCond, 
        firstBody, 
        new IfElseStatement(secondCond,
            secondBody,
            thirdBody));

