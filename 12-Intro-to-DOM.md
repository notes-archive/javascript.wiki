# Introduction

DOM is a JS representation of a webpage. Its your JS "window " on to the webpage.
Its a branch of objects that you can interact with, via JS. Browser turns out webpage into bunch of objects.

![dom-image](https://miro.medium.com/max/1120/1*h5XbI4n8eIKnmaeWPRmKOQ.png)


>Note: Content inside the tags is the property of object


---

## Document Object

DOM is a representation of a document object made with a bunch of objects & they are assembled into a tree.

### Document (root of the tree)

Document object is our entry point into the world of DOM. It contains representations of all the content on a page, plus tons of useful methods and properties.

> tip : To see underlying document object

```javascript
console.dir(document); //shows the methods and properties of the doc object
```

> If you simply type `document` in the console. it prints it out the html structure(not very useful)


```javascript
document.all; //contains every single ele on the page -> every single ele is turned into an object.
//in turn those objects have tons of properties and methods
document.img; //contains all images on the page
```

---

## Methods for selecting DOM Objects

HTML code

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <title>Dom manipulation</title>
    <link rel="stylesheet" href="app.css" />
  </head>
  <body>
    <script src="app.js"></script>
    <h1 class="header">My Web page</h1>
    <p>
      Lorem ipsum dolor sit amet consectetur, adipisicing elit. Labore
      laudantium temporibus, nam perspiciatis corporis eligendi deleniti porro
      facilis nesciunt. Maiores laboriosam reprehenderit porro sunt consequatur
      quae cupiditate officiis voluptatem laborum?
    </p>
    <p class="special">dfdjfndlkf</p>
    <p id="main">
      Lorem ipsum dolor sit amet consectetur, adipisicing elit. Minus omnis
      similique itaque! Quas, voluptatum quasi sapiente consectetur cupiditate
      vel omnis, dolore odit sequi, doloribus deleniti est ipsum quo numquam
      eius.
    </p>
    <form action="">
      <input type="text" name="" id="" placeholder="text" />
      <input type="password" name="" id="" placeholder="password" />
      <input type="submit" />
    </form>
    <ul>
      <li class="special">First</li>
      <li>2nd</li>
      <li class="special">3rd</li>
    </ul>
    <img
      src="https://images.unsplash.com/photo-1573920111312-04f1b25c6b85?ixlib=rb-1.2.1&ixid=eyJhcHBfaWQiOjEyMDd9&auto=format&fit=crop&w=500&q=60"
      alt="bear"
      id="bear-photo"
    />
    <section>
      <ul>
        <li>carrots</li>
        <li class="special">potatoes</li>
        <li>tomatoes</li>
      </ul>
    </section>
  </body>
</html>
```

---

### getElementById()

It takes an ID and finds the matching element that contains the ID on it and it `returns that object`
Syntax:

```javascript
document.getElementByID();
```

>important: We are only supposed to have **one ID** per page or one of each ID. If have multiple IDs with same name, we get only the first one as matching output. If we dont have a matching id `null` is returned


> Note: Every tag in html is an HTML element.

`<p>` proto :HTMLParagraphElement , `<img>` proto: HTMLImageElement


> You'll learn more when you get to prototypes, constructor functions and classes.. All you need to know now is there a diff categories of elements on the page and some of them have their own. These are different patterns of objects

---

### getElementsByTagName()

Select an element by its type. like all `<h1>s & all <p>s` on the page
Syntax:

```javascript
document.getElementsByTagName(); // RT: HTMLCollection
//example:
document.getElementsByTagName("input"); // RT: HTMLCollection(3) [input,input,input]
//and each input is :HTMLInputElement
```

> RT looks like an array, but its not. Elements returned are stored in a list. Even though we have one element, it is still retuned as a list. We can access elements of it by indices and we can iterate over it like arrays. but we cant apply array methods over it.

```javascript
const inputs = document.getElementsByTagName("input"); //  RT: HTMLCollection(3) [input,input,input]
inputs[0]; // 1st input html element
//<input type="text" name="" id="" placeholder="text" />

inputs.length; //3
inputs[3]; //undefined coz we only have 3
inputs.pop(); //error
inputs.push(); //error
inputs.includes(); //error
for (let input of inputs) console.log(input); //html elements (but remember they are objects)
```

We only have access to objects methods


To turn it to an array `use spread operator`

```javascript
const arr = [...inputs]; //arr has input elements as arr elements
```

```javascript
//to get values of inputs by iterating
for (let ip of inputs) console.log(ip.value); //the values which u entered in the input
```

---

### getElementsByClassName()

Gets elements by class name. RT : list

```javascript
document.getElementsByClassName("header"); //HTMLCOllection [h1.header]
document.getElementsByClassName("special"); //HTMLCOllection [li.special,li.special,li.special]
```

Lets say we want to get only classes of special which are there in ul

```javascript
document.getElementsByTagName("ul "); // this gives an entire list
//take only first one
const ul = document.getElementsByTagName("ul")[0];
//ul is an object now. it has its own classNames and tagNames methods now
ul.getElementsByClassName("special"); // now we get only elements under ul with special as class name
ul.getElementsByTagName("li"); // we get 3 lis coz we have 3 lis inside [li.special,li,li.special]
```

> important:  `getElementById()` doesnt work this way coz ids are supposed to be unique across the entire document. We dont have access to ul.getElementById()



---

### querySelector() & querySelectorAll()

- A new all in one method to select `a single element`
- Pass in a CSS selector

```javascript
//same like getElementsByTagName but this returns only first element, there comes querySelectorAll() to get all elements
document.querySelector("h1"); //finds first h1 element
document.querySelector("#red"); //finds first element with id as red
document.querySelector(".big"); //finds first element with class as big
document.querySelector(".special"); //paragraph elemtnt
//lets say u wanted first element with special as class name
document.querySelector("li.special");
document.querySelector("section li.special"); //potatoes
document.querySelector("section ul li.special"); //potatoes
//selecting base on attributes
document.querySelector('input[type="password"]'); // password input
```

It can replicate functionality of all the above methods. The way it works is we pass a CSS selector

#### querySelectorAll()

same idea, but returns a `a collection` of matching elements

```javascript
document.querySelectorAll(".special"); //RT : NodeList [p.special], [li.special], [li.special], [li.special]
document.querySelectorAll("input"); //RT: NodeList [input,input,input]
```


> Important: Note that We are getting return type as NodeList we got HTMLCollection for getElementsByTagName() & getElementsByClassName()
NodeList is another array like obj


> query selector is bit less performant compared to getElement methods