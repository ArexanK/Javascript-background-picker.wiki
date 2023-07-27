# Les 1 - DOM tree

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

# Les 2- Variables

## What are Variables?

(creates databuckets (var, let, const) in the memory where we can store stuff in and when we need it we can take stuff out of the bucket)

We can tell our program to remember values for us to use later on, store information so we can use the information later on. The entity we use to store the value is called a variable.

```below we used 2 different types of data : numbers 9 & 25 and strings (text) Boston```

### Two fundamentals steps by using Variables>

1).Declarations: is what we use to create a space in memory. Keywords var, let, const (JS reserve words) creates a new data bucket in memory.

Example 1: let age Example 2: let location

2).Assignment: we can assign that bucket of value

Example1: age = 25 Example2: Boston

3).Both at the same time: let age = 25

Summary: Variables enable us to store values to use later on and use to our entire program, sometimes plopping them into the DOM, sometimes you will add them to things, sometimes you will subtract it from them, sometimes we are reassigning them or changing them.

Variables conventions: camelCase! use always in all code bases Example let numberOfApples= 9 first word is always lowercased and every other words after that is capitalized only by the first letter of the word.

### Variables & Data Types: what can you store in variables?

Strings - Double vs Single Quoted strings-: 1). Store text 2). String is surrounded by quotes (double, single or ticks)

double quotes ("how is your day?") single quotes('bad')

Whatever Quote you use on the outside you can't not use on the inside, without doing a trick!!!

```example: 'They "purchased" it' (this is good)```

if it was the other way around there would be a problem example: "They "purchased" it"

You can see that (Purchased) is not orange, this is cause it's separated by ". This means "They" is an string and "it" is an string. cause it's closed by " " around each string. So you are breaking up the sentence.

<img width="670" alt="Screenshot 2023-07-27 at 15 37 41" src="https://github.com/ArexanK/Javascript-mini-practice-projects/assets/94745953/8bf8a880-84de-40da-8460-0363d0cb13b9">

A trick to escape the qoutes "" if we add a backslash \ before each quote, it tells JavaScript ignore these double quotes, called escaping so it doesn't create two separate stings and a variable that isn't declared.

<img width="807" alt="Screenshot 2023-07-27 at 15 42 10" src="https://github.com/ArexanK/Javascript-mini-practice-projects/assets/94745953/1d699023-5591-4c9b-9030-3c3fc47e3aaf">


Strings -New line & Tabs-: More things u can do with escaping between quotes! \n= hitting enter, gives you a character turn \t= gives you a tab

Other Escape characters: 
* \' = single quote
*  \"= double quote 
* \= Back Slash
*  \b= Back space 
* \f= Form feed 
* \n= new file 
* \r= carriage return ( the cursor moving in the beginning of the line)
*  \t= Horizontal tabulator 
* \v= Vertical tabulator

example: "Preheat over 350\n2. Grease the pan." '\tBeginning of Paragraph'

Numbers -Represent numerical Data-: In JavaScript you have two types of numbers you can run into alot! example:
*  - int: 29 (integers which is whole numbers) 
* - float: 5.148 (floated values number with decimals places)

Numbers signed: postive numbers and negative numbers example: int: +4 float: - 10.245


### Arithmetic in JavaScript:

operators > meaning> example

<img width="457" alt="Screenshot 2023-07-27 at 15 46 10" src="https://github.com/ArexanK/Javascript-mini-practice-projects/assets/94745953/1d8bb9da-38e8-48d3-b787-1a014c48fdb4">




