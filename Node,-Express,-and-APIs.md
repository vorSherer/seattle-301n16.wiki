2020-01-17

Today's reading, found at https://www.sitepoint.com/an-introduction-to-node-js/ does a fairly good job of explaining Node.js in layman's terms.  
Let me add, for a moment, that sitepoint.com seems like a very good resource for the Noobie to get a handle on any of the topics presented there.  Unlike MDN and Stack Overflow (both worthy references), articles on Sitepoint don't assume the reader is conversant in the topic or familiar with the concepts, tools or techniques referred to therein.  The author either explains the reference, or provides convenient links out for further exploration.

Now, back to Node.js.  Node.js was created by Ryan Dahl:  He started with Google Chrome's V8 engine, added a file system API, an HTTP library and some operating system-related utility methods ("hooks" into the operating system, providing data hand-off points and service calls between Node.js and the OS).  
"The V8 engine is the open-source JavaScript engine that runs in the Chrome, Opera and Vivaldi browsers. It was designed with performance in mind and is responsible for compiling JavaScript directly to native machine code that your computer can execute."
The result is that Node.js takes that V8 functionality to execute JavaScript directly to native machine code and adds support so that this can be done locally on our computers. This capability is what makes Node.js (to use industry terminology) a "JavaScript runtime" (a runtime is a program that executes in a live environment, rather than in the background).

There was an external link regarding linter selection, which gave a decent explanation on why we use ESLint rather than one of the three other leading options.
There was also an attendant link to JSX, but that was a rabbit hole for another day.

(more content to come.)