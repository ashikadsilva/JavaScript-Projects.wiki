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
the _getElementById_ method of the _document_ interface returns an _Element_ object representing the _element_ whose id property matches the specific string.
  since element IDs are required to be unique if specified, they are useful way to get access to a specific element quickly.
To be more specific on this consider an example of library. 
   * Where library be the HTML document and 
   * where each book is an HTML element(like paragraphs, heading, button etc.)
   * The book's unique Id is like its serial number
   * the _getElementById_ method is like asking the librarian to find a book by its call number
 Here's how it works in code:
   Access the _document_ object: This _object_ represents the entire _HTML_ document.
   call the _getElementById_ method: this method takes one argument the _id_ of the _element_ you want to find.
   The method searches the document for an _element_ with that ID: If it finds one, it _returns_ an _Element_ _object_ representing that element. If it doesn't find one, it returns _null_.

Key points:
  * Each _element_ in the _HTML document_ can have _unique ID_.
  * The _getElementByID_ method a quick and efficient way to find an _element_ by its ID
  * Once you have an _element_ Object, you can use it to modify the elements 
    content,styling and behavior.
  * IDs should be _unique_ within a document:If you have multiple elements with the same ID, _getElementById_ will only return the first one it finds
  * There are other ways to find _elements_ in a document, such as using the _querySelector_ and _querySelectorAll_ methods, but _getElementById_ is often the most efficient choice when you know the element's ID.
Ex: Understanding getElementById
<body>
  <h1 id="main-heading">This is the main heading</h1>
  <p id="paragraph-text">This is a paragraph with some text.</p>
  <button id="change-button">Change Text</button>
  <script>
    //retrieve elements using getElementById
    console.log("**Explanation:**");
    console.log("The getElementById() method is used to access specific HTML elements based on their unique IDs.");
    console.log("It's like having a direct line to a particular element in your document library.");
   // Get references to the elements
    const heading = document.getElementById("main-heading");
    const paragraph = document.getElementById("paragraph-text");
    const button = document.getElementById("change-button");

    console.log("**Retrieved elements:**");
    console.log("Heading:", heading); // Outputs the heading element object
    console.log("Paragraph:", paragraph); 
    console.log("Button:", button);

    // Use the retrieved elements to modify the page
    button.addEventListener("click", function() {
      console.log("**Button clicked! Changing text...");
      paragraph.textContent = "The text has been changed!";
      heading.style.color = "blue";
    });
    console.log("**Now try clicking the button to see the changes!**");
  </script>
</body>
</html>
*/
