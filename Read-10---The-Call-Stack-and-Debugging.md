2020-01-31

RESOURCES:<br>
MDN web docs - Call stack<br>
	https://developer.mozilla.org/en-US/docs/Glossary/Call_stack <br>
Understanding the JavaScript call stack<br>
	https://www.freecodecamp.org/news/understanding-the-javascript-call-stack-861e41ae61d4/ <br>
JavaScript error messages && debugging<br>
	https://codeburst.io/javascript-error-messages-debugging-d23f84f0ae7c <br>
MDN web docs - JavaScript error reference<br>
	https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Errors <br>

### The JavaScript Call Stack
A **call stack** is a mechanism for an interpreter (like the JavaScript interpreter in a web browser) to keep track of its place in a script that calls multiple functions. This process is described as the “**function hierarchy and execution order**."

#### Summary of the JavaScript Call Stack:
1. It is **single-threaded**, meaning it can only do one thing at a time.
2. Code execution is **synchronous** - The call stack maintains a record of the position of each stack frame. It knows the next function to be executed (and will remove it after execution). This is what makes code execution in JavaScript synchronous.
3. A function invocation creates a **stack frame** that occupies temporary memory - When a function is _**invoked**_ (called), the function, its parameters, and variables are pushed into the call stack to form a stack frame. This stack frame is a memory location in the stack. That memory is cleared when the function _**returns**_ as it is popped out of the stack.
4. It works as a **Last In, First Out (LIFO)** data structure to temporarily store and manage function invocations (calls).

**Here is a simplified description of the sequence of events when the code is run:** <br>
1. When a function is invoked (called), the function, its parameters, and variables are pushed into the call stack to form a stack frame. This stack frame is a memory location in the stack. It is the main (anonymous) entry point of the program.
1. If the first function() then calls another function(), this second function, its parameters, and variables are pushed into the stack above the first.
1. Any additional functions are likewise added to the stack, each above the last.
1. The last function added is then executed.  Once complete, it is popped off (deleted from) the stack.
1. The execution order then moves to the next-to-last function in the stack and executes that. Once complete, it too is popped off the stack.
1. This process continues, from last-to-first, until all functions in the stack are executed. Once the final function (the one that started it all) is completed, it is popoed off the stack, clearing the memory.
1. The rest of the JavaScript is run until another function is encountered and the cycle repeats.

### Stack Overflow
A stack overflow occurs when there is a _**recursive function**_ (a function that calls itself) without an exit point (essentially initiating an infinite loop that automatically breaks after a specified pre-set number of iterations, with error reporting).

By contrast, in **Asynchronous JavaScript**, things work a little differently, but by a similar process; there is a _**callback function**_, an _**event loop**_, and a _**task queue**_. The callback function is acted upon by the call stack during execution after the call back function has been pushed to the stack by the event loop.


### Debugging
When something is wrong with one's code, an error message usually appears on one's console (i.e., in the developer tool of the browser, in the terminal, etc.).
Below, you'll find a list of errors which are thrown by JavaScript. Each error is an object based upon the Error object, and has a name and a message.

#### Types of error messages

##### Reference errors
Can occur when one tries to access a variable that is not yet declared (as seen in the sequence used by the interpreter). For instance, when using const and let; they are hoisted like var and function, but there is a time span between the hoisting and being declared (called, aptly, the Temporal Dead Zone, or TDZ). If you try to access them before they are declared, a reference error occurs.

##### Syntax errors
This occurs when the interpreter attempts to execute code and finds unexpected arguments or results, detects missing parameters or characters (e.g., missing a closing parenthesis, etc.), or otherwise detects that the code, as written, is incorrect.

##### Range errors
If, when attempting to manipulate an object with some kind of length and declaring an invalid length will throw a Range error (e.g., trying to assign a negative length to an array).

##### Type errors
Type errors show up when the types (digit, string and so on) one is trying to use or access are incompatible (e.g., attempting to access a property in an undefined type of variable).

There are a few more, but these are the major groupings.

### Debugging Tools

Perhaps the simplest and most commonly-used tool is the **console.log()**. Inserted in between appropriate code lines, with an appropriate target specified, console.log can reveal whether or not the code is producing the expected result.

Other tools include inserting _**breakpoints**_ in the code, with specified conditions under which to activate, using _**try…catch**_ to contain an error without affecting the rest of the code, and using _**console.trace()**_ to see the stack trace at any given point in your code, placed at the point where you want to log it.

Still other tools were described in the reading (i.e., **Debugger** and "**testing**" (an _Immediately Invoked Function Expression_, or "_IIFE_")), but I am unfamiliar with their use, so I can't describe them accurately yet.