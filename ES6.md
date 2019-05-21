# ES6

## Arrow functions
* var sum = (a,b) => a + b;

## Let and Const
* let myVar = 'I\'m a variable and I'm mutable.';
* const otherVar = 'I\'m a variable too, but I\'m immutable';

## Block scope
> for (let i = 0; i < 5; i++) { console.log(i) };
> console.log(i ? i : 'i does not exist');
> // expected output 0 1 2 3 4 'i does not exist'

## Classes and inheritance
* Class and inheritance stuff

## Default parameters
* const greet = (name='John') => console.log(`hello ${name}`);
* greet(); // expected output 'hello John'

## Destructed assignment
* let [one, two] = [1, 2];
* console.log(one, two); // expected output 1 2

## Generators
* Defined by function* and yield

## For..of
* for (let v of arr) { sum += v; }

## Maps
* Map things...

## Promises
* new Promise(...);

## Rest parameters
* const myFunc = (...args) => console.log(args[0]);

## Sets
* Set things

## Spread operator
* console.log(add(...nums));

## Template literals
* `hello ${name}`