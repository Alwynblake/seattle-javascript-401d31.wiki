* The new operator lets developers create an instance of a user-defined object type or of one of the built-in object types that has a constructor function. The new keyword does the following things:

## new operator (example): 
*  function Car(make, model, year) {
*  this.make = make;
*  this.model = model;
*  this.year = year;
* }

* var car1 = new Car('Eagle', 'Talon TSi', 1993);

* console.log(car1.make);
* // expected output: "Eagle"

## Prototype (example):
* function doSomething(){}
* doSomething.prototype.foo = "bar"; // add a property onto the prototype
* var doSomeInstancing = new doSomething();
* doSomeInstancing.prop = "some value"; // add a property onto the object
* console.log( doSomeInstancing );