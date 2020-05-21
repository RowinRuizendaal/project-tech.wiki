# Research

## Linters

**Linting is commonly used to enforce a consistent 'code style', what do we mean by that?**

By using the lint your editor will give feedback on how you wrote your code, by getting these suggestions you will automatically write code different than before

**How can you integrate these tools into your own project?**

Integrating a linter can be different for every editor or project, but if you are using visual studio code you can install an extension from the editor itself & install ESLint from your npm, pick a style that you are cool with and start coding. (eslint init)

**What is the difference between syntax and stylistic errors?**

With a stylistic error you can understand the intention of someone/something, although it sounds or seems strange.

A syntax error is an error that occurs when you made a mistake in writing your code for example:

```
uncaught SyntaxError: Unexpected token :
```

This refers that the code that we wrote has an unexpected token of ':'

**Investigate EditorConfig. What could be the advantage of using it alongside a linter in your project?**

The benefits of using a linter in a project are that everyone will code on the same way, you can customize the editor to your own preferences for example:

```js
Person a : Function myfunction(p1, p2) {
            Return p1 * p2;
}

Person B : myfunction = (p1, p2) => {
            return p1 * p2;
}

```

As we can see the functions are the same, but are written differently with a linter we can define how we make functions for example.




### Popular linters:

1. JSLint

Highly opinionated and based on Douglas Crockford’s Javascript: The Good Parts, it does not allow for many configurations. 


2. JSHint

Comes loaded with sensible defaults, but allows for a lot more configuration than JSLint.

3. ESLint
An extremely configurable linter that also supports JSX and can autoformat scripts to match your preferred code formatting style.

As a coder, I love plugins/extensions, etc. To customize it to the max, That is why I pick ESLint, I can pick any coding style such as Airbnb, Google, or even my own coding style! Configuring this lint is a piece of cake since the documentation is great and available for developers.


## Editors | Extensions

Available editors:

1. Visual studio code
2. Atom
3. Sublime text
4. Brackets

Visual studio code key features:
1. Open-source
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
1. Goto Anything (lightning-fast search/shortcuts)
2. Command Palette
3. Keyboard shortcuts make everything smoother
4. Split Editing


Brackets key features:
1. Git integration
2. W3C validation
3. Live preview
4. JavaScript refactoring


I am going to use studio visual code, because it has a good rating from the people who are coding, besides that visual studio code has a bunch of extensions and integrations.
In the past, I've worked with visual studio code without any problems. So that is why I am going to use Studio visual code.

Extensions:

[File Utils](https://marketplace.visualstudio.com/items?itemName=sleistner.vscode-fileutils)

[Git Lens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)

[vscode-icons](https://marketplace.visualstudio.com/items?itemName=vscode-icons-team.vscode-icons)

[ESLint](https://marketplace.visualstudio.com/items?itemName=dbaeumer.vscode-eslint)

[Path Intellisense](https://marketplace.visualstudio.com/items?itemName=christian-kohler.path-intellisense)

[Debugger for Chrome](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome)

These extensions are all great, but unfortunately, I don't use chrome that much so I won't be able to check out the debugger for chrome although I can try to use it when I am walking against a bug. Vscode-icons helps me to get a better overview, giving a quick look at my folder structure. ESLint enforces me to write better code :D


## Packages

[Express](https://www.npmjs.com/package/express)

[Request](https://www.npmjs.com/package/request)

[Async](https://www.npmjs.com/package/async)

[Chalk](https://www.npmjs.com/package/chalk) (Awesome)

[socket IO](https://www.npmjs.com/package/socket.io)

[MongoDB](https://www.npmjs.com/package/mongodb)

[Body-parser](https://www.npmjs.com/package/body-parser)

These packages are great, Express is a must-have, Request can help me to make HTTP calls. Async makes it possible to make awesome functions that are waiting on each other before calling themselves. Chalk is an awesome package since you can change your console.log color #Awesome, Socket IO is not really a part of my job story but it is a really interesting package for sure.node

## Template engines

[EJS](https://www.npmjs.com/package/ejs)

[Hulk-Hogan](https://www.npmjs.com/package/hulk-hogan) (Aweomse engine name lol)

[Pug](https://www.npmjs.com/package/pug)

[handlebarsjs](https://handlebarsjs.com/guide/)


For the template engines, I had no idea what kinds of engines there were, so this research was interesting for me, I found out that EJS and handlebars were popular, after trying them both out I decided that EJS was the engine to go for, it fits my needs. Handlebar is a great engine but I ran into some things.


## Resources:

gomakethings. (2018, September 28). JavaScript Linters. Retrieved May 20, 2020, from https://gomakethings.com/javascript-linters/

handlebarsjs. (n.d.). Template Engines. Retrieved May 20, 2020, from https://expressjs.com/en/resources/template-engines.html

Ivanovs, A. (2019, June 28). Alex Ivanovs. Retrieved May 20, 2020, from https://colorlib.com/wp/npm-packages-node-js/

Keeton, B. J. (2019, February 26). The 11 Best Code Editors for 2019. Retrieved May 20, 2020, from https://www.elegantthemes.com/blog/resources/best-code-editors