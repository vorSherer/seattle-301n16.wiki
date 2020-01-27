2020-01-26

The first reading had to do with **Functional Programming**.  This is a way of compartmentalizing one's code such that each module is self-contained enough that changes elsewhere in the code body do not alter the functionality of the code inside the module; e.g. a function to calculate and return the square of a number would take in the value to be squared as well as any function required to produce the result.  Thus, it the internal workings of that latter function change but it still accomplished the same work, then both functions will still produce the same results given the same inputs.
Accomplishing this hinges on two main concepts; **_Pure Functions_** and **_Immutability_**.

### Pure Functions - 
A '_pure function_' is one that 
* returns the same result if given the same arguments, and 
* does not cause any observable side effects.<br>

**Same Results** -
Given a function that calculates the area of a circle, if that function takes in the radius as a parameter, but internally also relies on a global variable for the value of pi, then it is considered an '_impure function_:' If the value of the global pi value variable is changed, the function could produce two differing results given the same input when comparing the results from before and after the pi value was changed, since the radius is the only argument that was passed.

If a function reads external files (like global variables, MATH functions, etc. to do its work, it cannot be considered a 'pure function.' Here's an example of why:  
(e.g., Given pi = 3.14 and radius = 10; if funcArea (radius) produces a result of 314 (pi-r-squared), and then the pi value is changed to 3.14159 and the function is re-run, it will be given the same input (radius), but produce a new result of 314.159.<br>
To be '_pure_,' it would take in both the radius _**AND **_the pi variable as parameters, then the function is '_pure_' because it now produces the _same_ result for the _same_ inputs - the radius and the value of pi can both be changed, but for every time the function is run with a radius = 10 and a pi value of 3.14, it will _always_ produce a result of 314. That makes it a '_pure function_.'

**Observable Side Effects** -
Examples of observable side effects include modifying a global object or a parameter passed by reference.
A function that takes in the value of a global variable as a parameter and then internally re-assigns the value of that variable (e.g., var = var * 3) is '_impure_.' A similar function that takes in the value of the same global variable but returns a value _EQUAL TO_ the change without re-assigning the value of the global variable is '_pure_' (e.g., function (value) {return value*3}). This latter function still produces the needed result, but doesn't make changes elsewhere in the body of code to do so.
This latter example also demonstrates the concept of **immutability**; doing work without changing the code base by taking in as parameters all the "parts" needed by the function, then using them to return a result that doesn't change the value of any of the inputs - global variables still have their original values, globally-declared arrays still have their original values, and any helper functions are passed in as an input so that "_for a given set of inputs, the function will ALWAYS produce the same output._"

There is much more in the article and its internal resource references than I can summarize here, so check it out.

The second reading on **Refactoring** focused on reducing runtime and (hardware) resource use.  This can be accomplished by compartmentalizing code to reduce the number of lines of code and to optimize performance by reducing runtime needed to execute that code. <br>
Examples included how to use **.map**, **.set** and _**hash functions**_ (q.v.) to go straight to a specific target element in an array rather than having to traverse the array to find it, reducing the number of passes through the array to find the desired target.<br>
Other examples included structuring one's code so that one _**returns from functions early**_ (i.e., breaking out of a loop as early as practical rather than completing all iterations before returning a result), _**caches variables**_ within functions to improve readability and offer self-documentation to the code, and _**pre-checks whether elements already exist**_ within the code before re-doing the work to create them. 

**My observation:** There is no '_one right way_' to code:  Each individual will have to mix techniques here and there and find a balance between competing schools of thought to accomplish an (assigned) objective within the constraints one is given or presented with in an existing body of code. These articles and their attendants simply highlight some considerations that can improve functionality and maintainability of one's code.
