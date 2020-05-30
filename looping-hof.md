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

```js
const animals = [
  {
    name: 'Hansie',
    species: 'dog',
    cost: 45
  },
  {
    name: 'Joopie',
    species: 'dog',
    cost: 22
  },
  {
    name: 'Beppy',
    species: 'fish',
    cost: 10
  },
  {
    name: 'Sem',
    species: 'fish',
    cost: 10
  },
  {
    name: 'Lolita',
    species: 'dog',
    cost: 60
  }, 
  {
    name: 'Fluffybeans',
    species: 'pig',
    cost: 20
  },
  {
    name: 'BearFluf',
    species: 'pig',
    cost: 15
  },
  {
    name: 'Manke Neel',
    species: 'dog',
    cost: 1
  }
];

function mapspecies(input) {
  let species = [];
  input.map((i) => species.push(i.species));
  return species;
}

const filterdogs = animals.filter(animal => {
  return animal.species === 'dog';
})

const reduce = mapspecies(animals).reduce((species, animal) => {
  if (animal in species) {
    species[animal]++;
  } else {
    species[animal] = 1;
  }
  return species;
}, {});




console.log(mapspecies(animals));
console.log(filterdogs);
console.log(reduce);
```


[codepen](https://codepen.io/ruizenr1/pen/PoPvPJO?editors=1111)

## Sources

JavaScript Loops. (z.d.). Geraadpleegd op 20 mei 2020, van https://www.dofactory.com/error/error?aspxerrorpath=/tutorial/javascript-loops