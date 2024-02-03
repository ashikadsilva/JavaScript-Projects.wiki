Welcome to the Study-Material wiki!

[Leonardo Maldonado's article] on why it is important to learn about the DOM, he states:
   
By manipulating the DOM, you have infinite possibilities. You can create applications that update the data of the page without needing a refresh. Also, you can create applications that are customizable by the user and then change the layout of the page without a refresh.

https://johnsmilga.com/

window.document returns a reference to the _document_ contained in the window

document object
  console.log(window.document.title);

 the document interface represents any web page loaded on the web browser and serves as a entry point into the web page's content, which is _DOM_ tree.

The Dom tree includes elements such as <body> <table> and many others.
It provides functionality globally to the document, like how to obtain page's URL and create new elements in the document.

eventTaget<- Node <- Document
The document method interface describes the common properties and methods for any kind of document. depending on the documents type(HTML, XML, SVG) a larger API available:

document.getElementById() 
the getElementById method of the document interface returns an _Element_ object.

