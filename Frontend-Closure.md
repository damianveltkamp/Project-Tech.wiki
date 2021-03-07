## Closure
Closure in javascript houdt in dat je functies die in elkaar genest zijn bundelt, dit zorgt ervoor dat de geneste functie toegang heeft tot de scope van de parent function.

Voorbeeld:
```js
// myFunc returns a function that adds the firstValue onto the secondValue
function myFunc(firstValue) {
  return function(secondValue) {
    return firstValue + secondValue
  }
}

// Here we set the firstValue to 10 by calling the parent function myFunc,
// we can now execute the inner function with another value to add them together
const add10 = myFunc(10)

// add10(20) logs 30
console.log(add10(20))
```

De voornaamste reden om closures te gebruiken is dataprivacy, wanneer je een closure gebruikt kan je van buiten die function scope niet met de data kloten.

## Bronnen:

[Closures - JavaScript | MDN. (2021, 19 februari). MDN. https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Closures)
