# Setup & the famous Hello World!

To install Sibilisp, all you need is [Node](https://nodejs.org) 6 or later and NPM (comes with Node) installed on your system. If you haven't installed Node yet, please do so now.

Open up a terminal and then move to your project folder. Run `npm init` to create a minimal `package.json` file and install Sibilisp:

```
$ npm i -D sibilisp
``` 

This will install Sibilisp itself as well as it's base language Sibilant.


### Hello world
Every programming language needs an "Hello world" style introduction tutorial, right? Here is Sibilisp's. 🙂

Create a new `hello.slisp` file inside the `src/` directory you just created, and open it in your editor of choice*. Write the following into it:

```lisp
(defconstant *subject* "World")

(defun hello-to (target)
  (+ "Hello " target))

(.log console (hello-to *subject*))
```

Yes, pretty boring I guess. However, we can learn a view bits from it 🧐

First off, Sibilisp uses s-expressions instead of JavaScript's C-style code. This means that literally every part of Sibilisp's code will be an expression (to be honest: Almost - if you want to, you _can_ have statements - however, they are meant to be used in special cases) and _returns or resembles_ a value. Also, it uses so called polish notation, where the operator is noted at the front of the operands.

The last line contains a call to the JavaScript `console`. This is interesting, because it seems we can call "native" JavaScript API's from within Sibilisp. That's true - and you can also use every package from NPM. 🥳

OK, enough theory! Switch back to the terminal and type the following to compile what you've written:

```
$ sibilisp --src src/ --dest build/uncompressed/
```

> You can use a shorter form of the arguments as well:  
> `$ sibilisp -s src/ -d build/uncompressed/`
------

Now take a look into the `build/uncompressed/` directory that has been created. It should contain a JavaScript file with the name `hello.js` that contains your code.

As you can see, Sibilisp doesn't impose any runtime or other dependencies on your resulting code, in the end it's all pure JavaScript.

##### Notes:
*Editor* (*)  
You can use any editor you like, but a popular choice is VS Code. Some useful extensions are:
* [Lisp Syntax Highlighting](https://marketplace.visualstudio.com/items?itemName=mattn.Lisp)
* [Parinfer](https://marketplace.visualstudio.com/items?itemName=eduarddyckman.vscode-parinfer)
* [Paredit](https://marketplace.visualstudio.com/items?itemName=clptn.code-paredit)

------
![GitHub license](https://img.shields.io/npm/l/sibilisp?color=527A8F) ![NPM version](https://img.shields.io/npm/v/sibilisp?color=4f6376)
![Github stars](https://img.shields.io/github/stars/urbandrone/sibilisp?color=393545) ![NPM downloads](https://img.shields.io/npm/dm/sibilisp?color=335A70)