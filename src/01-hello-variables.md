# Variables and Data Types.

## Declaring a variable in JS
+ **var:** 
    * declares a variable, 
    * optional to initialize it with a value, 
    * old version
+ **let:** 
    * declares a local variable, 
    * block-scoped (variable is only accesible within specific block of code sucha as inside a loop or conditional statement)
    * optional initialize
+ **const:** 
  * declares a read only constant. 
  * It is mandatory to initialize it,  
  * not be able to re-assing it
  
```javascript
//Formas de asignar y crear variables
var num=1;
num = 'one';
let myVar=2;
myVar =4;
const price = 1.5;
```

## Data Types
### Primitive data types
  *  Number
  *  String
  *  Boolean
  *  **null:** a special keyword denoting a null value
  *  **undefined:** variable with no value or not initialized
  *  Symbol
  *  BigInt: an integer with arbitrary precision: 1234567890n
  *  Object

```javascript
const price = 1.5; // number
const publisher = 'Packt'; // string
const javaScriptBook = true; // boolean
const nullVar = null; // null
let und; // undefined
```