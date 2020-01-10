2020-01-09

### Handlebars.js 
Handlebars.js is a JavaScript Templating Engine based on the **Moustache** template language - It uses a _template_ and an _input object_ to generate HTML or other text formats. 

_**Handlebars expressions**_ are some contents enclosed by double curly braces; **{{content}}**. 
Those contents can come in the form of **variable names** (e.g., {{varName}}), or **dot-separated object property paths** (e.g., {{object.property}} or the deprecated syntax equivalent {{object/property}}). 

Handlebars includes _**helpers**_ like __#with__ and __#each__ that allow access to targets **in nested objects**; simply add a pathing expression (e.g., {{../targetPath}}) before the target expressions.

The values returned by the {{expression}} are **HTML-escaped**. So if the target expression contains **&**, then the returned HTML-escaped output will appear as **&amp**. 
If you don't want Handlebars to 'escape' a value, use the **triple-stash**, {{{expression}}} to target it and produce the raw output (i.e., non-escaped value).

There are _many_ more details available in the docs for Handlebars.  This seemed like a "one of many options" choice for short-cutting one's code, and can be used carefully with jQuery or other tools.


#### Resource Citations:

*[Handlebars - Basic Usage](https://handlebarsjs.com/guide/expressions.html#basic-usage)

*[Handlebars - Path Expressions](https://handlebarsjs.com/guide/expressions.html#path-expressions)


### Flexbox

The **Flexbox Layout** (Flexible Box) module aims at providing a more efficient way to **lay out, align and distribute space** among items in a container, even when their size is unknown and/or dynamic (hence the "flex" in the title). 
A flex container expands items to fill available free space or shrinks them to prevent overflow. Thus the container can alter the height, width, and order of its contents to best fill the available space in the end-user viewport.  This supports the goal of Responsive Web Design (RWD).
The Flexbox layout is _**direction-agnostic**_ as opposed to the regular layouts (i.e., to **block**, which is vertically-based and **inline** which is horizontally-based), allowing such new optionas as orientation changing, resizing, stretching, shrinking, etc. of the contents. 

#### Flexbox Froggy 
This fun and helpful game helps solidify the use of flexbox commands.  It can be found at https://flexboxfroggy.com/
The game offers Beginner, Intermediate (no instructions) and Expert (no instructions and levels randomized) levels via the Settings box at the bottom of the page.

#### Flexbox vs. Grid
**Flexbox** layout is most appropriate to the components of an application, and small-scale layouts, while 
the **Grid** layout is intended for larger-scale layouts.

#### Resource Citations:

*[CSS-Tricks - Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)

*[CSS-Tricks - flex-wrap](https://css-tricks.com/almanac/properties/f/flex-wrap/)
