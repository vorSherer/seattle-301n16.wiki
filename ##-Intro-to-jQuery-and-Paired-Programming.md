2020-01-09

**jQuery** is a JavaScript library, not a new scripting language.

jQuery is uniform across all modern browsers (although I found a reference to __*timeStamp*__ that didn't work in Firefox at the time of the text's publication), thus eliminating the fallback browser support workload requirement for older browsers (unless you REALLY DO want to make sure your web project is viewable using IE5...).

Use the jQuery-calling script tag downloaded from a **jQuery CDN** (*Content Delivery Network*), pasted onto your HTML page(s) as the last entry just before your closing __body__ tag. 
This allows the page author to select the source (uncompressed, minified, slim, slim mini) to reference and 
loading it last on the page allows the **DOM** to load completely before the jQuery library is loaded.

jQuery allows the **chaining** of methods onto a single code statement. 
This is accomplished with **dot notation**, listing each method with any supporting parameters/arguments chained one after the other following the jQuery selector.



## Paired Programming

As I stated in 201 when first introduced to Paired Programming, I am an instant Huge Fan.  Since then, i have learned the down-side, when I feel like I am a drag on the progress of a better programmer.  Long term, it actually helps change that dynamic by helping the weaker programmer to progress in skill and helps the stronger programmer to be more mindful of the code, having to examine it more closely while explaining it.

jQuery uses CSS-like selectors to identify DOM elements, then can **GET** or **SET** values related to the target depending upon the method(s) used.

Besides being inherently shorter code than standard JavaScript, jQuery also has many, many shortcuts to commonly-used functions (e.g., using the **.each** method to do the same work as a **FOR** Loop to iterate over a matched set of elements to get values from or set values to every element in the set.

The reading included a section on animation using some jQuery methods, but then finished up with the _"nevermind"_ catch-all that now those tasks are better handled using CSS.

Fascinating reading, but working from a 10-year-old text leaves one to wonder what current best practices are.
