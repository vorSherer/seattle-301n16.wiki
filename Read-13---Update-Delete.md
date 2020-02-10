2020-02-09

## RESOURCES:<br>
**Sending Form Data (MDN)** <br>
https://developer.mozilla.org/en-US/docs/Learn/Forms/Sending_and_retrieving_form_data <br>
**HTML5 Forms Reference** <br>
https://htmlreference.io/forms/ <br>
_**Lab Reference:**_ <br>
_**Video Series on Styling HTML5 Forms**_ <br>
https://www.youtube.com/playlist?list=PL4cUxeGkcC9g5_p_BVUGWykHfqx6bb7qK <br>

The first article, "_**Sending Form Data**_" opens with a summary of client/server communication used by the internet, summarized as follows. <br>
A _**client**_ (usually a web browser) sends a _**request**_ to a server, using the _**HTTP protocol**_. The _**server**_ answers the request (_**responds**_) using the same protocol. <br>
### The HTML Form <br>
An _**HTML form**_ on a web page transforms a _**user request**_ into an HTTP request to send that data to a server when the user hits a _**submit button**_. <br>
<br>
The ```<form>``` element includes _**attributes**_ that configure the request.  The two most important attributes are ```action``` and ```method```. <br>
<br>
The ```action``` attribute defines _where the data gets sent_. Its **value** must be a **valid relative or absolute URL**.
The **names** and **values** of the _form controls_ are sent to the server as ```name=value``` pairs joined with ampersands in the HTTP request. The ```action``` value should be _a file on the server_ that can handle the incoming data, including ensuring server-side validation. <br>
<br>
The server then responds, generally handling the data and loading the URL defined by the ```action``` attribute, causing a new page load (or a refresh of the existing page, if the action points to the same page). <br>
<br>
The ```method``` attribute defines _how data is sent_, the most common being the ```GET``` method and the ```POST``` method. <br>
<br>
The ```GET``` method is used by the browser to send the form information to the server _as URL parameters_: The data is appended to the URL after a question mark (```?```), followed by the **name/value pairs** ("name=value"), each pair separated by an **ampersand** (```&```). **The key point to note here is that _the data is visible in the HTTP string_.**
<br>
The ```POST``` method is a little different. The form information is sent to the server _as part of the request body_. It asks, "Hey server, take a look at this data and send me back an appropriate result." If a form is sent using this method, the data is **appended within the body of the HTTP request** (a more secure form of transmission). <br>
### Meanwhile, back at the server... <br>
Whichever HTTP method one chooses, _the server receives a string that will be **parsed**_ in order to get the data as a list of _name/value pairs_. The way one accesses this list depends on the _**development platform**_ one uses and on any specific _**frameworks**_ one may be using with it. <br>
<br>
There are many server-side technologies one can use for form handling, including **Perl, Java, .Net, Ruby**, etc. One may select any that one prefers, but it is not likely to be used alone. It's more common to use a corresponding high quality **framework** to make handling forms easier, such as: <br>
* **Django** for **Python**. <br>
* **Express** for **Node.js**. <br>
* **Laravel** for **PHP**. <br>
* **Ruby On Rails** for **Ruby**. <br>
<br>
Even using these frameworks, working with forms isn't necessarily easy. But it's much easier than trying to write all the functionality oneself from scratch, and will save a lot of time. <br>

### Security issues. <br>
Each time one sends data to a server, one needs to consider security. HTML forms are by far the most common server attack vectors. <br>
So, how does one fight these threats? _The most important rule is:_ **never ever trust your users, including yourself**; even a trusted user could have been hijacked. _All data_ that comes to your server _must be **checked** and **sanitized**_. _Always. No exceptions._  <br>
* **Escape potentially dangerous characters.** The specific characters you should be cautious with vary depending on the context in which the data is used and the server platform you employ, but all server-side languages have functions for this. <br>
* **Limit the incoming amount of data** to allow only what's necessary. <br>
* **Sandbox uploaded files**. Store them on a different server and allow access to the file only through a different sub-domain or even better through a completely different domain. <br>

One should avoid many/most problems if one follows these three rules, but it's safer still to get a security review performed by a competent third party. <br>

## In Summary
Sending form data is easy, but securing an application can be tricky. Just remember that a front-end developer _**is not**_ the one who should define the security model of the data. It's possible to perform _client-side form validation_, but _the server can't trust that this validation has been done, or done correctly._
