## Introduction
Flame has a tree-based, strongly typed, in-memory IR, based on virtual (interface) dispatch. Every IR node is either a statement (implements [`IStatement`](https://github.com/jonathanvdc/Flame/blob/ef6c97b35c86ce5d4794972d352ec484a0b6a1e1/Flame.Compiler/IStatement.ds)) or an expression (implements [`IExpression`](https://github.com/jonathanvdc/Flame/blob/ef6c97b35c86ce5d4794972d352ec484a0b6a1e1/Flame.Compiler/IExpression.ds)), both of which inherit from the [`INode`](https://github.com/jonathanvdc/Flame/blob/ef6c97b35c86ce5d4794972d352ec484a0b6a1e1/Flame.Compiler/INode.ds) interface. All nodes therefore have an [`ICodeBlock`](https://github.com/jonathanvdc/Flame/blob/ef6c97b35c86ce5d4794972d352ec484a0b6a1e1/Flame.Compiler/Emit/ICodeBlock.ds)` Emit(`[`ICodeGenerator`](https://github.com/jonathanvdc/Flame/blob/ef6c97b35c86ce5d4794972d352ec484a0b6a1e1/Flame.Compiler/Emit/ICodeGenerator.ds)`)` implementation, which creates a platform-specific "code block" that represents the actions performed by the IR node.

Unlike IR nodes, code blocks *do not* have a clear expression/statement distinction. Instead, every code block is essentially an expression, which may be of type `void`, i.e. yield no value. Instructing the code generator to create a "sequence" block will always select the non-`void` code block. IR nodes *do* have an expression/statement distinction, because it avoids implicitly discarding values, and aids node-based optimization.

Every IR node can be optimized by calling its `Optimize` method. `Optimize` typically performs simple optimizations, such as constant folding and selecting a branch at compile-time. Furthermore, `Optimize` also optimizes the node's children, so the following snippet of C code:

    2 + 3 > 9 ? 10 : 50 * 2

will be optimized to:

    100

Optimizations that extend beyond the reach of a single node and its children, such as constant propagation, are usually performed by creating an [`INodeVisitor`](https://github.com/jonathanvdc/Flame/blob/ef6c97b35c86ce5d4794972d352ec484a0b6a1e1/Flame.Compiler/INode.ds) implementation, which then visits and optimizes the IR tree.

