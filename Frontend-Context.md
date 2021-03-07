## Context
Javascript context kan je ophalen met het keyword this.
In dit keyword staan de properties van de context waarin this word aangesproken.

## Global context
Wanneer je this aanspreekt in de global scope krijg je de global context terug, in clientside javascript is dit het window object.

Voorbeeld:
```js
// binds welcome to the window object
window.welcome = 'hello'

// this.welcome logs hello
console.log(this.welcome)

// this logs window object
console.log(this)
```

## Function context
Wanneer je this aanspreekt in een functie word de value bepaalt aan de hand van hoe de functies aangeroepen worden.
Je kan een functie aansprekken met call en of apply wanneer je dit doet kan je een argumentlist mee geven waarin je de waarde van this kan bepalen

Voorbeeld:
```js
const welcomeObject = {
  welcome: 'hello'
}

window.welcome = 'heeya'

function welcomeFunction() {
  return this.welcome
}

// Returns heeya
welcomeFunction()

// Returns 'hello'
myFunc.call(welcomeObject)
```


## Bronnen:

[this - JavaScript | MDN. (2021, 19 februari). MDN. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/this)
