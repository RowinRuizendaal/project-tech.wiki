# Reseach

## Linters

Linting is commonly used to enforce a consistent 'code style', what do we mean by that?

By using the lint your editor will give feedback on how you wrote your code, by getting these suggestions you will automaticly write code diffrent then before

How can you integrate these tools in your own project?

Integrating a linter can be diffent for every editor or project, but if you are using visual studio code you can install an extension from the editor itself or you can install ESLint from your npm, pick a style that you are cool with and start coding.

What are the difference between syntax and stylistic errors?

With a stylistic error you can understand the intention of someone/something, alltough it sounds or seems strange.

A syntax error is an error that occurs when you made a mistake in writing your code for example:

```
uncaught SyntaxError: Unexpected token :
```

This reffers that the code that we wrote has an unexpected token of ':'

Investigate EditorConfig. What could be the advantage of using it alongside a linter in your project?

The benefits of using a linter in a project is that everyone will code on the same way, you can customize the editior to your own prefferences for example:

```js
Person a : Function myfunction(p1, p2) {
            Return p1 * p2;
}

Person B : myfunction = (p1, p2) => {
            return p1 * p2;
}

```
As we can see the functions are the same, but are written diffrently with an linter we can define how we make functions for example.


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




Popular linters:

1. JSLint

Highly opinionated and based on Douglas Crockford’s Javascript: The Good Parts, it does not allow for much configuration. 


2. JSHint

Comes loaded with sensible defaults, but allows for a lot more configuration than JSLint.

3. ESLint
An extremely configurable linter that also supports JSX and can autoformat scripts to match your preferred code formatting style.

As a coder I love plugins/extensions etc. To customize it to the max, That is why I pick ESLint, I can pick any coding style such as AirBNB, Google or even my own coding style! Configureing this lint is a piece of cake since the documentation is great and avaiable for developers.


## Editors | Extensions

Avaiable editors:

1. Visual studio code
2. Atom
3. Sublime text
4. Brackets

Visual studio code key features:
1. Open source
2. Built-in Git
3. in-editor debugging
4. large library of extensions and plugins
5. compatible with nearly every programming language

Atom key features:
1. File system browser
2. Snippets
3. Import TextMate grammars and themes
4. Incredibly passionate community

Sublime key features:
1. Goto Anything (lightning fast search/shortcuts)
2. Command Palette
3. Keyboard shortcuts make everything smoother
4. Split Editing


Brackets key features:
1. Git integration
2. W3C validation
3. Live preview
4. JavaScript refactoring


I am going to use studio visual code, because it has a good rating from the people who are coding, besides that visual studio code has a bunch of extensions and intergrations.
In the past i've worked with visual studio code without any problems. So that is why I am going to use Studio visual code.

Extensions:

[File Utils](https://marketplace.visualstudio.com/items?itemName=sleistner.vscode-fileutils)

[Git Lens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)

[vscode-icons](https://marketplace.visualstudio.com/items?itemName=vscode-icons-team.vscode-icons)

[ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)

[Path Intellisense](https://marketplace.visualstudio.com/items?itemName=christian-kohler.path-intellisense)

[Debugger for Chrome](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome)

These extensions are all great, but unfortunately i dont use chrome that much so I wont be able to check out the debugger for chrome allthough I can try to use it when I am walking against a bug. Vscode-icons helps me to get a better overview, giving a quick look at my folder structure. ESLint enforces me to write better code :D


## Packages

[Express](https://www.npmjs.com/package/express)

[Request](https://www.npmjs.com/package/request)

[Async](https://www.npmjs.com/package/async)

[Chalk](https://www.npmjs.com/package/chalk) (Awesome)

[socket IO](https://www.npmjs.com/package/socket.io)

[MongoDB](https://www.npmjs.com/package/mongodb)

[Body-parser](https://www.npmjs.com/package/body-parser)

These packages are great, Express is a must have, Request can helps me to make http calls. Async makes it possible to make awesome functions that are waiting on each other before calling themselves. Chalk is a awesome package since you can change your console.log color #Awesome, Socket IO is not really a part of my job story but it is a really interessting package for sure.node

## Template engines

[EJS](https://www.npmjs.com/package/ejs)

[Hulk-Hogan](https://www.npmjs.com/package/hulk-hogan) (Aweomse engine name lol)

[Pug](https://www.npmjs.com/package/pug)

[handlebarsjs](https://handlebarsjs.com/guide/)


For the template engines I had no idea what kinds of engines there were, so this research was intressting for me, I found out that EJS and handlebars were popular, after trying them both out I decided that EJS was the engine to go for, it fits my needs. Handlebars is a great engine but I ran into some things.


## Resources:


Bits and Pieces. (2018, 23 oktober). Understanding Higher-Order Functions in JavaScript. Geraadpleegd op 25 mei 2020, van https://blog.bitsrc.io/understanding-higher-order-functions-in-javascript-75461803bad


www.dofactory.com. (z.d.). Javascript-loops. Geraadpleegd op 25 mei 2020, van https://www.dofactory.com/error/error?aspxerrorpath=/tutorial/javascript-loops

gomakethings. (2018, September 28). JavaScript Linters. Retrieved May 20, 2020, from https://gomakethings.com/javascript-linters/

handlebarsjs. (n.d.). Template Engines. Retrieved May 20, 2020, from https://expressjs.com/en/resources/template-engines.html

Ivanovs, A. (2019, June 28). Alex Ivanovs. Retrieved May 20, 2020, from https://colorlib.com/wp/npm-packages-node-js/

Keeton, B. J. (2019, February 26). The 11 Best Code Editors for 2019. Retrieved May 20, 2020, from https://www.elegantthemes.com/blog/resources/best-code-editors