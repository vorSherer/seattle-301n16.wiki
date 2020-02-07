2020-02-07

### RESOURCES:
**EJS Partials**<br>
https://medium.com/@henslejoseph/ejs-partials-f6f102cb7433

**Intro to EJS - Partials - 7**<br>
https://www.youtube.com/watch?v=3_xEEH4fTEk&t=0s&index=7&list=PL7sCSgsRZ-slYARh3YJIqPGZqtGVqZRGt

Today's reading and video focused on _**EJS Partials**_; a way of re-using code across web pages (such as nav bars and footers, or any other element of common inclusion).
Building on the previous reading on EJS, the current reading added using "_includes_" to specify code snippets that have also been used elsewhere on other pages. An example would be an index.ejs page that includes the following line in the <body> _**<%- include('partials/navbar') %>**_ stating that the code at pathname 'partials/navbar' is being "included" on the current page, as well (as well as on another page, invoked the same way).  This would create an identical nav bar on each page where it is declared. 
Similarly, the _**<%- include('partials/footer') %>**_ line would draw from a common source (the pathname'partials/footer' code) called out on each page would render an identical footer on every page.
