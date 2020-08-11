> For more information about the language Sibilisp is based upon, don't forget to consult 
> the [Sibilant docs](https://docs.sibilant.org/).



## Comparison operators

JavaScript supports comparing values via `==` and `===`. The two Sibilisp equivalents
are the `(eq? .. )` & `(eql? .. )` macros.

| JavaScript         | Sibilisp          |
|--------------------|-------------------|
| `==`               | `(eq? ..)`        |
| `===`              | `(eql? .. )`      |


## Conditionals

Sibilisp has several conditional macros for control flow. The following list gives a brief overview.

#### Ternary operator
`(ternary condition then else)`

#### Cond
```lisp
(cond (condition then)
      (condition then)
      :else else)
```

#### When
```lisp
(when condition then)
```

#### If
```lisp
(if condition then else)
```


## Variables and Constants

The idiomatic way to create local variables in Sibilisp is via the `(let .. )` and `(let* .. )` macros.
They differ in how variables are bound: Variables defined with `(let .. )` cannot reference other variables
of the same let statement, while variables inside a `(let* .. )` can.

#### Let
```lisp
(let ((a 5) (b 10))
  (+ a b))
```

#### Let*
```lisp
(let* ((a 5) (b (* a 2)))
  (+ a b))
```

Besides these, Sibilisp has a `(defconstant .. )` macro to define constants and `(defvar .. )` for defining `let`
variables. On top of that, Sibilant's `(var ..)` macro can be used.

| JavaScript           | Sibilisp           |
|----------------------|--------------------|
| `const .. `          | `(defconstant .. )`|
| `let .. `            | `(defvar .. )`     |
| `var .. `            | `(var .. )`        |


## Types

Below you'll find a table of all types that Sibilisp supports.

|Type 		| JavaScript	         | Sibilisp		 |
|---------------|------------------------|-----------------------|
| Undefined 	| `undefined` 	 	 | `(void)` 		 |
| Null		| `null`	         | `(nil)`	 	 |
| String	| `"abc"` `'abc'`        | `"abc"` 	 	 |
| Int (Number)	| `1` `1000000`  	 | `1` `1,000,000` 	 |
| Float (Number)| `1.5` 		 | `1.5` 		 |
| RegExp	| `/\w+/g`		 | `(regex "\\w+" 'g)`	 |
| Array		| `[1, 2, 3]`		 | `(list 1 2 3)` 	 |
| Object	| `{a: 1, b: 2}`   	 | `(hash a 1 b 2)`	 |
| Function	| `function fn() { .. }` | `(defun fn () ..)`	 |
| Lambda	| `(a) => a` 		 | `(lambda (a) a)` 	 |
| Promise	| `new Promise( .. )`	 | `(future ..)`	 |
| Generator	| `function* fn() { .. }`| `(generator fn () ..)`|
| Map		| `new Map([['a', 1]])`	 | `(dict 'a 1)`	 |
| Set		| `new Set([1, 2, 3])`	 | --			 |


#### Functions

Functions are defined using the `(defun .. )` macro: 

```lisp
(defun reverse-string (str)
  (.join (.reverse (.split str "")) ""))
```
Using the `(pipe .. )` macro (alias: `(|> .. )`), this can be made cleaner:
```lisp
(defun reverse-string (str)
  (pipe (.split str "")
        (.reverse)
	(.join "")))
```
The resulting JavaScript looks - in either of both ways - (roughly) like this:

```javascript
const reverseString = function (str) {
  return str.split("").reverse().join("");
};
```
> Sibilisp does not support function hoisting!

Sibilisp's functions do support required and rest parameters, the same way JavaScript does.
This means you can do this:

```lisp
(defun lift-list (a ...rest)
  (cond ((< (length rest) 1) (list a))
        :else (.concat (list a) rest)))

(lift-list 1)                ; => (list 1)
(lift-list 1 2 3)            ; => (list 1 2 3)
```

Also, argument destructuring is supported. Therefor, to destructure a `(hash .. )`
object, it is possible to write something like this:

```lisp
(defun sum-a-b ({ a b })
  (+ a b))

(sum-a-b (hash a 5 b 10)) ; => 15
```

To destructure a `(list .. )`, use square brackets instead of curly ones:

```lisp
(defun sum-first-two ([ a b])
  (+ a b))

(sum-first-two (list 5 10)) ; => 15
```

#### Lambdas

Lambdas are anonymous functions, which are often useful in JavaScript (for
example `array.map(function (item) { .. })`). Sibilisp allows to create lambda functions in two ways: Using the `(lambda ..)` macro or it's alias `(# ..)`. 

> Lambdas have the same capabilities in regards to arguments and destructuring 
> that functions defined with `(defun .. )` have.

For example:
```lisp
(defun zip-with (fn a-list b-list)
  (.map a-list (lambda (item index)
                 (fn item (get b-list index))))
```

Works equally:
```lisp
(defun zip-with (fn a-list b-list)
  (.map a-list (# (item index)
                 (fn item (get b-list index))))
```

> Sibilant (and hence Sibilisp) provides other lambda macros 
> (like `(#-> ..)`) as well that you can use. You can read more about
> these in the [Sibilant docs](docs.sibilant.org) 

#### Future (a. k. a. Promise)

Sibilisp provides special macros for creating and working with `Promise`s. In Sibilisp, promises are named `future`.

Usually, a future is created with the equally named macro:
```lisp
(future (resolve reject)
  (if (user-is-logged-in?)
      (resolve (get-user-data))
      (reject (error "You have to be logged in!"))))
```
##### Other future related macros

1. `(future-resolve any-value)`
2.  `(future-reject (error "failure"))`
3.  `(future-all ...(.map values future-returning-function))`
4.  `(future-any ...(.map values future-returning-function))`. 




------
[![GitHub license](https://img.shields.io/github/license/Naereen/StrapDown.js.svg)](https://github.com/Naereen/StrapDown.js/blob/master/LICENSE)
