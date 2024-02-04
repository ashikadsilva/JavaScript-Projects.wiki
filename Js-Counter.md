You will learn how to create a counter and write conditions that change the color based on positive or negative numbers displayed.

*Key concepts covered:*

* document.querySelector
* document.querySelectorAll()
* forEach()
* addEventListener()
* currentTarget property
* classList
* textContent

__.querySelector__
* Returns the first `_element_`  within the document that matches the specified selector, or group of selectors.
* If no matches are found, `null` is returned
> Note: The matching is done using depth-first pre-order traversal of the document's nodes starting with the first element in the document's markup and iterating through sequential nodes by order of the number of child nodes.


__Syntax__

_querySelector(selectors)_

parameters selectors(A string containing one or more selectors to match. this string must be valid CSS selector string. if not `syntaxtError` is thrown. 
> Note:  you can see _locating DOM elements_ using selectors 

__locating DOM elements using selectors __

 The selectors API provides methods to quickly retrieve `Element` nodes from DOM  by matching against a set of selectos.

for example, use a `loop` in JavaScript code to locate the specific items you needed to find.

__The NodeSelector interface__
* this adds 2 new methods to any objects implementing` Document, DocumentFragment,` or `Element` interfaces

__querySelector()__
* returns first matching Element node within the nodes's subtree. if not null is returned.

__querySelectorAll()__
* returns `nodeList` containing all matching `element` nodes within the node's subtree, or an empty `nodelist` if no matches found.

for more info: https://developer.mozilla.org/en-US/docs/Web/API/Document/querySelector

![image](https://github.com/ashikadsilva/Study-Material/assets/92381352/d06bd784-ac33-43f5-9766-5e1db30bc38c)

Js:  

const value = document.querySelector("#value");

const btns = document.querySelectorAll(".btn");

console.log(btns);

![image](https://github.com/ashikadsilva/Study-Material/assets/92381352/1a9c18f4-94ce-4e3c-87da-1a93a615c708)


__Event.currentTarget__
* the currentTarget read-only property of the `Event` interface identifies element to which the event handler has been attached.

__Event.Target__
* read-only property  is a reference to the object onto which the event was dispatched.

