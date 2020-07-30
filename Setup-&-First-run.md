# Setup

To install Sibilisp, all you need is [Node](https://nodejs.org) 6 or later and the NPM installed on your system.

Move to your project folder and use NPM to install Sibilisp:

```
$ cd ~/projects/
$ mkdir -p fancy-new-project/src
$ cd ./fancy-new-project
$
$ npm init
$ ...
$
$ npm i -D sibilisp
``` 

# First run

Create a new `hello.slisp` file inside the `src` directory you just created, and open it in your editor of choice. Then write the following into it:

```
(defconstant *subject* "World")

(defun greet (target)
  (.log console (+ "Hello " target)))

(greet *subject*)
```

Switch back to the terminal and transpile:

```
$ node_modules/.bin/sibilisp --src src/ --dest build/uncompressed/
```

There is also a shorter form for these parameters:

```
$ node_modules/.bin/sibilisp -s src/ -d build/uncompressed/
```

> You can save that command as a "script" inside your `package.json` file:
> ```"transpile": "node_modules/.bin/sibilisp -s src/ -d build/uncompressed/",```
> Then all you have to type is "npm run transpile"

