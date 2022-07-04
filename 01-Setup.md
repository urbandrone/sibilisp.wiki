# Quickstart

To install Sibilisp, all you need is [Node](https://nodejs.org) 6 or later and NPM (comes with Node) installed on your system. If you haven't installed Node yet, please do so now.

Open up a terminal and then move to your project folder. Run `npm init` to create a minimal `package.json` file and install Sibilisp:

```
$ npm i -D sibilisp
``` 

This will install Sibilisp itself, the base language Sibilant and the `prelude` toolkit. This tutorial will not cover the `prelude`.


### Hello world
Every programming language needs an "Hello world" style introduction tutorial, right? Here is Sibilisp's. 🙂

Create a new `hello.slisp` file inside the `src/` directory you just created, and open it in your editor of choice*. Write the following into it:

```lisp
(defconstant **SUBJECT "World")

(defun hello-to (target)
  (+ "Hello " target))

(.log console (hello-to **SUBJECT))
```

Yes, pretty boring I guess. However, we can learn a view bits from it 🧐

------

First off, Sibilisp uses s-expressions instead of JavaScript's C-style code. This means that literally every part of Sibilisp's code will be an expression (to be honest: Almost - if you want to, you _can_ have statements - however, they are meant to be used in special cases) and _returns or resembles_ a value. Also, it uses so called polish notation, where the operator is noted at the front of the operands. This might feel unnatural at first, but has the benefit that the operator needs to be written only once. For example: `a + b + c + d` becomes `+ a b c d`.

The last line contains a call to the JavaScript `console`. This is interesting, because Sibilisp does not define it's own `console` object, so it seems we can call "native" JavaScript API's from within Sibilisp without having to use any FFI. That's true. Since Sibilisp compiles to native JavaScript, _calling_ native API's should just feel natural. And aside from that, this is also true for every package from NPM. 🥳 

For example, imagine you want to set up a REST service with NodeJS and for that use [Koa](https://github.com/koajs/koa). No problem, just install from NPM:

```
npm i koa
```

as you would normally do, create a `index.slisp` file (or whatever you've defined as `"main"` inside your `package.json` file) and fill in:

```lisp
(use-all "koa" :as Koa)

(defconstant **APP (new Koa))

(.use **APP 
      (#(ctx)
        (setf ctx 'body "Hello!")
        ctx))

(.listen **APP 3000)
```

------

OK, enough theory! Switch back to the terminal and type the following to compile what you've written:

```
$ sibilisp --src src/ --dest build/uncompressed/
```

> You can use a shorter form of the arguments as well:  
> `$ sibilisp -s src/ -d build/uncompressed/`

 In case you want to use your resulting JavaScript as ES2015+ module, the CLI allows to define the type of output file that is generated via the `--filetype` or `-f` argument. It accepts the values `js` (default value) or `mjs` and generates `.js` or `.mjs` files respectively.

```
$ sibilisp --src src/ --dest build/uncompressed/ --filetype mjs
```

> The equivalent short form would be:  
> `$ sibilisp -s src/ -d build/uncompressed/ -f mjs`

------

Now take a look into the `build/uncompressed/` directory that has been created. It should contain a JavaScript file with the name `hello.js` that contains your code.

As you can see, Sibilisp doesn't impose any runtime or other dependencies on your resulting code, in the end it's all pure JavaScript. You can now either ship the files as ES2015+ modules or use a JavaScript bundler like [Rollup](https://rollupjs.org) or [Webpack](https://webpack.js.org/) for further processing and bundling.




##### Notes:
*Editor* (*)  
You can use any editor you like, but a popular choice is VS Code. Some useful extensions are:
* [Lisp Syntax Highlighting](https://marketplace.visualstudio.com/items?itemName=mattn.Lisp)
* [Parinfer](https://marketplace.visualstudio.com/items?itemName=eduarddyckman.vscode-parinfer)
* [Paredit](https://marketplace.visualstudio.com/items?itemName=clptn.code-paredit)

------
![GitHub license](https://img.shields.io/npm/l/sibilisp?color=527A8F) ![NPM version](https://img.shields.io/npm/v/sibilisp?color=4f6376)
![Github stars](https://img.shields.io/github/stars/urbandrone/sibilisp?color=393545) ![NPM downloads](https://img.shields.io/npm/dm/sibilisp?color=335A70)