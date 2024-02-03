Welcome to the Study-Material wiki!

[Leonardo Maldonado's article] on why it is important to learn about the DOM, he states:
   
By manipulating the DOM, you have infinite possibilities. You can create applications that update the data of the page without needing a refresh. Also, you can create applications that are customizable by the user and then change the layout of the page without a refresh.

https://johnsmilga.com/

`window.document` returns a _reference_ to the _document_ contained in the _window_

_`document object`_
  `console.log(window.document.title);`

 the `document` _interface_ represents any web page loaded on the web browser and serves as a _entry point_ into the web page's content, which is _DOM_ tree.

The `Dom tree` includes elements such as `<body> <table>` and _`many others`_.
It provides functionality globally to the document, like how to obtain page's URL and create new elements in the document.

`eventTaget<- Node <- Document`

The _document_ method _interface_ describes the common properties and methods for any kind of document. depending on the documents type`(HTML, XML, SVG)` a larger API available:

`document.getElementById()`

* the __getElementById__ method of the _document_ interface returns an _Element_ object representing the _element_ whose id property matches the specific string.
* since element IDs are required to be unique if specified, they are useful way to get access to a specific element quickly.


**To be more specific on this consider an example of library. **
   * Where library be the HTML document and 
   * where each book is an HTML element(like paragraphs, heading, button etc.)
   * The book's unique Id is like its serial number
   * the _getElementById_ method is like asking the librarian to find a book by its call number


 Here's how it works in code:
   * Access the _document_ object: This _object_ represents the entire _HTML_ document.
   call the _getElementById_ method: this method takes one argument the _id_ of the _element_ you want to find.
   * The method searches the document for an _element_ with that ID: If it finds one, it _returns_ an _Element_ _object_ representing that element. If it doesn't find one, it returns _null_.

__Key points:__
  * Each _element_ in the _HTML document_ can have _unique ID_.
  * The _getElementByID_ method a quick and efficient way to find an _element_ by its ID
  * Once you have an _element_ Object, you can use it to modify the elements 
    content,styling and behavior.
  * IDs should be _unique_ within a document :If you have multiple elements with the same ID, _getElementById_ will only return the first one it finds
  * There are other ways to find _elements_ in a document, such as using the _querySelector_ and _querySelectorAll_ methods, but _getElementById_ is often the most efficient choice when you know the element's ID.
Ex: Understanding getElementById
_D:\React-Projects\javaScript-projects\color-flipper\Dom.html_

__EventTarget:__ _addEventListener()_ method
the _addEventListener()_ method of the _EventTarget interface_ sets up function that will be called whenever the specified event is delivered to the target .

 `document.body.style.backgroundColor`
document -> Specifies the beginning and end of the document body
The Document.body property represents the <body> or <frameset> node of the current document, or null if no such element exists.
color.textContent 
__The textContent property of the [Node](https://developer.mozilla.org/en-US/docs/Web/API/Node) interface represents the text content of the node and its descendants.

 _document.body.style.backgroundColor_
document -> Specifies the beginning and end of the document bodydocument -> Specifies the beginning and end of the document body
The Document.body property represents the <body> or <frameset> node of the current document, or null if no such element exists.
The _Document.body_ property represents the` <body> or <frameset>` node of the current document, or null if no such element exists.
_color.textContent_  The _textContent_ property of the [`Node`]_interface_ represents the text content of the node and its descendants.