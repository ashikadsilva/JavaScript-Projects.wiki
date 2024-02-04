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


Example:  
<div class="container">
   <span id="value">0</span> 
   <div class="button-container">
        <button class="btn decrease">Decrease</button>
        <button class="btn reset">Reset</button>
        <button class="btn increase">Increase</button>
   </div>
</div>

Js:  