# Javscript interactive elements

As of my design for my website, I implemented my interactive elements (UI Events) into my own page and made some javascript code. I learned this from my UI events that I will demonstrate right below: 

## UI Events assignment


https://github.com/smolgeorgie/fix-the-flow-interactive-website/assets/144005439/8920f70c-91e2-4a83-83b9-80c81604e3fd

## My interactive element

The javascript I used, was sort of easy but also very difficult to understand. I tried to put everything together from what I've learned from UI events and came to this: 

https://github.com/smolgeorgie/fix-the-flow-interactive-website/assets/144005439/966e9faa-7941-4811-82bb-9fd5d08af77d

### Explanation

The interaction you see, is a responsive navigation bar that fold open and closes when you click on the > button. It will expand text, from just a logo to logo and text. 
The explanation is written inside the javascript code, that will let you see what every selector does and wants to do. See below: 

### Javascript code

```js
const body = document.querySelector('body');  // selects the body
const navbar = document.querySelector('.navbar'); // selects the navbar
const toggle = document.querySelector('.toggle'); // selects the toggle button

console.log(toggle); // shows the toggle button in inspect element
console.log(navbar); // shows the navbar in inspect element
console.log(body); // shows the body in inspect element

toggle.addEventListener('click', () => {
    navbar.classList.toggle('close');
}); // when the toggle button is clicked, the navbar will close
```



[JS code interactive navbar](https://github.com/smolgeorgie/fix-the-flow-interactive-website/blob/05520a27a9f206658a2f806496f399704b543522/scripts/script.js#L1-L11)





