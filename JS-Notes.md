# JS Notes
This Document outlines some noted I took while doing the Web Dev Simplified Course. I will write down the stuff from each chapter, that I think is important.
## Setup
Download and install [Node.js](https://nodejs.org/en)

Install the VSCode Extension [Prettier](https://marketplace.visualstudio.com/items?itemName=esbenp.prettier-vscode) and set it as your default Code Formatter
## Functions and scoping
### Arrow Functions
They're basically a shorthand for declaring functions They're somewhat similar declared to variables. They're especially nice when doing a callback.
```js
let sum = (a, b) => {return a + b}; // This a valid
let square = a => a * a; // This is also valid (I wouldn't recommend tho)

function func(x, callback) {
    callback(x);
}

func(10, variable => {
    console.log(variable)  // This is a nice shorthand for callbacks
});
```

## Hoisting
Unlike **some** languages (looking at _you_ C) functions will get hoisted. This means a function that is called before it's definition can still be executed. This is not true for arrow functions though, so watch out!
```js
func("Hello"); // This will execute
arrowFunc("Hello"); // This won't execute

function func(msg) { console.log(msg); } // This function will get hoisted
let arrowFunc = msg => console.log(msg); // This won't get hoisted
```

## Advanced variables
### Constants
`const`
### Var
Var will always declare a variable as global. Meaning it will ignore scoping and get hoisted. It is recommended to not use it.
### Comparing values
Using `==` to compare between to values will trigger Type Coercing, meaning `console.log(0 == false);` will print `true`. If you want it to be strict use `===`. This won't work for `NaN` types though, so use `isNaN(variable)` for NaNs.
### Arrays
Will start counting at 0 (obviously).
```js
const myArray = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]; // This is how you declare your array

console.log(myArray[0]); // This is how to access a single element
myArray.push(11); // This will concat an Element
myArray.push(["amogus", "sus"]); // We can even mix types and nest Arrays
```