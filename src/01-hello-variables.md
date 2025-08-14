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

``` javascript
const price = 1.5; // number
const publisher = 'Packt'; // string
const javaScriptBook = true; // boolean
const nullVar = null; // null
let und; // undefined
```

### Operator
**typeof:** is an operator that helps to determine the data type of a variable or expression. In JS typeof null return an object, which can be confuse, because null is not an object

```javascript
console.log('typeof price: ', typeof price); // number
console.log('typeof publisher: ', typeof publisher); // string
console.log('typeof javaScriptBook: ', typeof javaScriptBook); // boolean
console.log('typeof nullVar: ', typeof nullVar); // object
console.log('typeof und: ', typeof und); // undefined
```
```javascript
```
### Object and symbol data types
In JS an object is a fundamental data structure that serves as a collection of key-value pairs.
These key-value pair are often referred to as a properties or methods of the object, tou can store various types of data and functionality.
```javascript
const book = {
  title: 'Data Structures and Algorithms',
}
```

Objects are a cornerstone (Piedra Angular) of Javascript Programming, providing a powerful way to structure data, encapsulate logic and model real world entities.

Although (aunque) we are not able to reassing values to a constant, we can **MUTATE** it if its data type is an object. **Mutaing** an object means changing the properties within the existing object as we just did. **Reassing** an object means changing the entire object tha a variable refers

An Object with const only allows mutate not reassignment, because const protected the reference not content