### `Execution Context ??`

* Everything in javascript happens inside an `Execution Context`
* `Javascript is a synchronous single threaded language`
* Javascript is a `loosely-typed` language

### `Components in Execution Context ??`

#### `Memory component (Jargon: Variable Environment)`
1. Here the variables and functions are stored as key value pairs

#### `Code Component (Jargon: Thread of Execution )`
1. The code is executed here line by line from top-bottom



***

### `What happens when a javascript code is run ??`
1. A global-execution-context is created and pushed inside the call-stack.
2. Execution context is created in 2 phases

* `Memory Creation Phase`
1. Javascript `skims` through the `whole code` and `allocates memory` to all the `variables and functions`
2. By default the variables has a value of `undefined`
3. In case of functions the whole function body is stored

* `Code Execution Phase`
1. In the code execution phase the code is executed line by line and the computed values are stored in the variables
2. When a function is invoked a local-execution-context is created in the code component and is pushed inside the call stack
3. Once the function is executed the control of the program is returned back to the place from where it was invoked and the local execution context is popped off from the call stack
4. If there is nothing more to execute the global-execution-context is popped off from the stack

***

### `Call Stack`

1. Call stack maintains the `order of execution` of the execution-context(s)
