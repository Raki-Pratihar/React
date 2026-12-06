# **04.** **Create Your Own React Library And JSX**
We will make a basic version of react. That will not as powerful as React library but by making it we can understand how react was built and how it internally works.

## `1` Create index.html file 
1️⃣ create index.html file. <br>
2️⃣ add div with id 'root'. <br>
3️⃣ Attach with a javascript file < script src="./react.js"> < /script>
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Custom React</title>
</head>
<body>
    <div id="root"></div>
</body>
<script src="/04_Create_Your_Own_React_Library_And_JSX/react.js"></script>
</html>
```

## `2` Create a react.js file
1️⃣ Create a react.js file 

## `3` Create your custom react 
1️⃣ Grab the div with id "root" using document.querySelector() and store it as a constant.
```javascript
const mainContainer = document.querySelector('#root')
```
2️⃣ React tries to make a tree structure with elements. React break our tags and analyze it in different manner. We take an example of an anchor tag (< a>) and analyze how react see it .
```javascript
const reactElement={
    type:'a',
    props:{
        href:'https://google.com',
        target:'_blank'
    },
    children:'Click me sto visit google '
}
```
3️⃣ Now we have to make a method that can render the reactElement inside the div (mainContainer).
```javascript
function customRender(reactElement,container){
    const domElement=document.createElement(reactElement.type)

    domElement.innerHTML=reactElement.children
    domElement.setAttribute('href',reactElement.props.href)
    domElement.setAttribute('target',reactElement.props.target)
    
    container.appendChild(domElement)

}
```
4️⃣ Call the function 
```javascript
customRender(reactElement,mainContainer);
```
5️⃣ We designed the render method but it is not a universal method. So we will make a loop based generalized method.
```javascript 
function customRender(reactElement, container) {
    const domElement = document.createElement(reactElement.type)

    domElement.innerHTML = reactElement.children
    for (const prop in reactElement.props) {
        if (prop === 'children') continue
        domElement.setAttribute(prop, reactElement.props[[prop]])
    }
    container.appendChild(domElement)
}
```

5️⃣6️⃣7️⃣8️⃣9️⃣