## Comparison operators

JavaScript supports comparing values via `==` and `===`. The two Sibilisp equivalents
are the `(eq? .. )` & `(eqv? .. )` macros.


## Conditionals

Sibilisp has several conditional macros. The following list gives a brief overview.

##### Ternary operator
JavaScript's `condition ? then : else`  operator  is written
`(ternary condition then else)`.

##### Cond
The `(cond ..)` macro is a convenient way to write a series of ternary operators.
```lisp
(cond (condition then)
      (condition then)
      :else else)
```


## Types

Below you'll find a table of all types that Sibilisp supports.

|Type 			| JavaScript			 | Sibilisp		 		 |
|---------------|------------------------|-----------------------|
| Undefined 	| `undefined` 	 		 | `(void)` 			 |
| Null			| `null`	 	 		 | `(nil)`	 	 		 |
| String		| `"abc"` `'abc'`		 | `"abc"` 	 			 |
| Int (Number)	| `1` `1000000`  	 	 | `1` `1,000,000` 		 |
| Float (Number)| `1.5` 				 | `1.5` 				 |
| RegExp		| `/\w+/g`				 | `(regex "\\w+" 'g)`	 |
| Array			| `[1, 2, 3]`		 	 | `(list 1 2 3)` 		 |
| Object		| `{a: 1, b: 2}`   		 | `(hash a 1 b 2)`		 |
| Function		| `function fn() { .. }` | `(defun fn () ..)`	 |
| Lambda		| `(a) => a` 			 | `(lambda (a) a)` 	 |
| Promise		| `new Promise( .. )`	 | `(future ..)`		 |
| Generator		| `function* fn() { .. }`| `(generator fn () ..)`|
| Map			| `new Map([['a', 1]])`	 | `(dict 'a 1)`		 |
| Set			| `new Set([1, 2, 3])`	 | --					 |

> For more information, don't forget to consult 
> the [Sibilant docs](https://docs.sibilant.org/)


### More about types

More information about interaction and creation of certain types.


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
The resulting JavaScript looks in both forms (roughly) like this:

```javascript
const reverseString = function (str) {
  return str.split("").reverse().join("");
};
```
> Sibilisp does not support function hoisting!

#### Lambdas

Lambdas are anonymous functions, which are often useful in JavaScript (for
example `array.map(function (item) { .. })`). Sibilisp allows to create lambda functions in two ways: Using the `(lambda ..)` macro or it's alias
`(# ..)`. 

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
