## Loops - High order functions

While loop:

```js
    var sum = 0;
    var number = 1;
    while (number <= 50) {  // -- condition
      sum += number;        // -- body
      number++;             // -- updater
    }
    alert("Sum = " + sum);  // => Sum = 1275
```

do while loop:

```js
    var sum = 0;
    var number = 1;
    while (number <= 50) {  // -- condition
      sum += number;        // -- body
      number++;             // -- updater
    }
    alert("Sum = " + sum);  // => Sum = 1275
```

do-while loop:

```js
    var sum = 0;
    var number = 1;
    do {
       sum += number;         // -- body
       number++;              // -- updater
    } while (number <= 50);   // -- condition
    alert("Sum = " + sum);    // => Sum = 1275
```

For loop:

```js
    var sum = 0;
    for (var i = 1; i <= 50; i++) {
       sum = sum + i;
    }
    alert("Sum = " + sum);    // => Sum = 1275
```

For-in loop:

```js
    var student = { name:"Bill", age: 25, degree: "Masters" };
    for (var item in student) {
       alert(student[item]);     // => "Bill", then 25, then "Masters"
    }
```

break statement:

```js
    var sum = 0;
    for (var i = 1; i <= 10000; i++) {
       sum += i;
       if (i === 50) {
           break;    // immediately transfers control outside the for block
       }
    }
    alert("Sum = " + sum);       // => Sum = 1275
```



continue statement:

```js
    for (var i = 1; i <= 10; i++)
    {
       if ((i % 2) != 0) {
          continue;
       }
       alert(i);           // => 2, 4, 6, 8, 10
    }
```

High-order function:

Higher order functions are functions that operate on other functions, either by taking them as arguments or by returning them. In simple words, A Higher-Order function is a function that receives a function as an argument or returns the function as output.

```js
const birthYear = [1975, 1997, 2002, 1995, 1985];
const ages = [];for(let i = 0; i < birthYear.length; i++) {
  let age = 2018 - birthYear[i];
  ages.push(age);
}// prints [ 43, 21, 16, 23, 33 ]
console.log(ages);
```