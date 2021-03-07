## Scope

De scope in javascript bepaalt of je toegang hebt tot variabelen.
Er zijn verschillende soorten scope:

* Global scope
* Local scope (function scope)
* Block scope
* Lexical scope

## Global scope
Als je een variable definieert buiten een functie of curly braces is de variabele in je hele script aanspreekbaar, dit word de global scope genoemt.

Voorbeeld:
```js
const welcome = 'hello'

function newFunc() {
  // welcome logs hello
  console.log(welcome)
}

// welcome logs hello
console.log(welcome)
```


## Local scope
Wanneer je een variable definieert binnen een functie zal deze alleen in die functie aanspreekbaar zijn en in de daarna geneste scopes, dit word de local scope en ook de function scope genoemt.

Voorbeeld:
```js
function newFunc() {
  const welcome = 'hello'

  // welcome logs: hello
  console.log(welcome)
}

// welcome logs: welcome is not defined
console.log(welcome)
```


## Block scope
Wanneer je een const en of let variable definieert binnen curly braces zal deze alleen binnen die curly braces aanspreekbaar zijn en in de daarna geneste scopes.
Var variables zullen buiten de curly braces wel aanspreekbaar zijn, dit is dus sinds ES6 mogelijk toen const en let ge√Øntroduceerd werd

Voorbeeld:
```js
{
  const welcome = 'hello'
  var welcome2 = 'yoooo'

  // welcome logs: hello
  console.log(welcome)
}

// welcome logs: welcome is undefined
console.log(welcome)

// welcome2 logs: yoooo
console.log(welcome2)
```

## Lexical scope
Het kan ook nog zo zijn dat je rekening moet houden met lexical scope, deze ballon gaat op wanneer je in een taal programmeert die static scope support.
Javascript is een van de talen die een static scope hanteert.
Lexical scope houdt in dat wanneer je een functie aanroept de variable waardes niet veranderen gebaseerd op de positie van waar je deze functie aanroept.

Voorbeeld static scope supported language:
```js
const welcome = 'hello'

function logWelcome() {
  console.log(welcome)
}

function myFunc() {
  const welcome = 'heeya'
  logWelcome()
}

// This function wil log: hello
myFunc()
```

Voorbeeld dynamic scope supported language:
```js
const welcome = 'hello'

function logWelcome() {
  console.log(welcome)
}

function myFunc() {
  const welcome = 'heeya'
  logWelcome()
}

// This function wil log: heeya
myFunc()
```

## Nesting scope
Je kan ook scopes nesten in elkaar en ziet er als volgt uit.

Voorbeeld:
```js
// Global scope
const welcome = 'hello'

function newFunc() {
  // Local scope to this function nested inside the global scope
  const welcome = 'yoo'

  //welcome logs: yoo
  console.log(welcome)

  {
    // Block scope nested inside local scope
    const welcome = 'heeya'

    // welcome logs: heeya
    console.log(welcom)
  }
}

// welcome logs: hello
console.log(welcome)
```

## Hoisting
Functies en variabelen in javascript worden gehoist, dit betekent dat declaraties "omhoog gehesen" worden naar het begin van de dichtstbijzijnde scope.
Dit zorgt ervoor dat je een variabele al kan gebruiken voordat je die in je code gedeclareerd hebt.

Voorbeeld:
```js
welcome = 'welcome'
let welcome

// Bevenstaande code wordt gelezen als
let welcome
welcome = 'welcome'
```

## Bronnen

[Arora, S. (2019, 1 april). Understanding Scope and Scope Chain in JavaScript - Bits and Pieces. Medium.](https://blog.bitsrc.io/understanding-scope-and-scope-chain-in-javascript-f6637978cf53)

[Hoisting - Woordenlijst | MDN. (2019, 23 maart). MDN.](https://developer.mozilla.org/nl/docs/Glossary/Hoisting)
