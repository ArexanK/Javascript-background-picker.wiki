# Les 1 - Javascript blog

## What is DOM( document object model) and how does it work?

As a browser loads a web page, it creates a model of that page. The model is called DOM tree, and it is stored in the browsers' memory. It consist of four main types of nodes.

Each Node is an object with methods and properties. Script acces and update this DOM tree (not the source HTML file). Any changes made to the DOM tree are reflected in the browser.


* Document (Root Node)
* Element Nodes (HTML tags: <html>, <head>, <body>, <div>, etc.)
* Text Nodes (Text content within elements)
* Attribute Properties (Attributes of elements, e.g., id, class)
* Element Nodes (Other HTML tags in the document)
* Text Nodes (Text content within elements)
* Attribute Properties (Attributes of elements)


## Document node
* The document node is like the boss of the DOM tree.
* It represents the whole web page or XML document.
* ```Everything in the web page, like headings, paragraphs, and images, is a "child" of the document node.```# 
* It's the starting point that lets us access and change anything on the web page using JavaScript or other programming languages.

## Element Node
* An element node is like a building block of a web page.
* ```It represents individual parts of the page, like headings, paragraphs, images, and buttons.```
* Each element node can have its own attributes, like "id" or "class," which give it special characteristics.
* We can use element nodes to access and modify specific parts of the web page using JavaScript or other programming languages.

## Attribute node
* An attribute node is like a special tag within an element node.
* It provides extra information about the element node, like a name tag for identification.
* ```Attributes are written inside the opening tag of an element, like "id" or "class"```
* They help us style elements, apply special behaviors, or target them for JavaScript interactions.
* Attribute nodes are handy for making our web page look good and behave the way we want.


