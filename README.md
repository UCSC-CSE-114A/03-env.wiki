# Assignment 3: Environment-Passing Interpreters and Higher-Order Functions (143 points)

The objective of this assignment is for you to gain (more) practice with writing *interpreters* for small programming languages. We've already seen interpreters; in fact, you wrote one for Assignment 2. For this assignment, we'll move on to *environment-passing* interpreters.

An environment is something that *associates variables with values*.  In a programming language implementation, we can use environments to associate each variable name in a program with that variable's value. Language implementations can also use environments to associate each variable name with other information about that variable, such as its *type*.

There are different ways to represent environments in code, and we'll see some different options for representing them in this assignment.  We'll use Haskell's *type class* mechanism to help us write an interpreter that is *representation-independent* -- that is, the way we write the interpreter code won't depend on the details of how environments are represented.

## Environment and Setup

To complete this assignment, you will need the following tools installed. You can either install these on your own system, or use the [CSE 114A Dev Container](https://github.com/UCSC-CSE-114A/cs114a-devcontainer), which has everything you need preinstalled.

* Haskell's [Stack](https://docs.haskellstack.org/en/stable/) toolchain
    - The Stack website has specific instructions for each operating system (e.g. Windows, MacOS).
* The UCSC [autograder](https://github.com/edulinq/autograder-py) command-line interface
    - This can be installed using `python3 -m pip install autograder-py`.
    - You will need to have Python installed on your system to use the autograder client.

## Submission Instructions

**This assignment may be done either individually, or as a team of two.**  When you accept the assignment on GitHub Classroom, you'll be asked to create a team or join an existing team.  If you want to work individually, just create a new team for yourself (and name your team however you like).  If you want to work together with another student, then decide which person will create the team, and then have the other person join the newly created team.  Both of you will need to accept the assignment on GitHub Classroom, but the first person will create the team and the second person will join the team.  The team will then work together in a single repository.  **Do not join someone's team without getting their permission first!**

When you are ready to submit your solutions to the autograder, follow these instructions step-by-step:

1. You **must** create a file `INTEGRITY.md` at the top level of your assignment repository in which you give credit to all sources you used while working on the assignment. Thorough citation is the way to avoid running afoul of accusations of misconduct.
    - So that you have an idea of the level of detail that is expected, there is an [example `INTEGRITY.md` file](https://ucsc-cse-114a.github.io/spring24/static_files/INTEGRITY.example.md) that you can reference.
    - If you didn't reference any external sources, just say so in `INTEGRITY.md`.
    - **If you work as a team, then your team's `INTEGRITY.md` file should include the names of both teammates, and should explain how you collaborated on all the assignment problems.**
2. Commit your changes and push your Git repository. (You should be doing this regularly anyway!)
3. Submit your solutions using the autograder client:
    ```shell
    python3 -m autograder.cli.submission.submit \
        --user "YOUR UCSC EMAIL HERE" \
        --pass "YOUR AUTOGRADER PASSWORD HERE" \
        INTEGRITY.md \
        src/Hw3.hs
    ```
    This command will submit your code for evaluation and print out the autograding results.
    - **WARNING:** The "autograder password" is not the same as your UCSC Blue or Gold password! You should have received an email from the autograder system near the start of the academic term; that's the password you should be using.

If you worked on a team, then **each teammate still needs to individually submit the assignment to the autograder** and will individually receive a grade.

**Important:** If you choose to work as a team of two, **both teammates will still be expected to understand and explain all of the team's submitted code during code walks**.  So you need to **work on all the problems collaboratively (e.g., Alice and Bob pair program on all problems), rather than splitting it up** (e.g., Alice does problem 1 alone, Bob does problem 2 alone, ...).  As a result, working on a team may actually be *harder* than working alone (e.g., if your teammate isn't great at communication and collaboration). We recommend working alone *unless* you have already identified a teammate who you know well and are confident that you can communicate and collaborate well with.

You can submit as many times as you like before the deadline, and only the last submission will be counted.

The autograder client has several other commands that you might find useful.
* To see the results of your last submission, use `python3 -m autograder.cli.submission.peek` with the same `--user` and `--pass` parameters as above.
* To see the results of all of your previous submissions, use `python3 -m autograder.cli.submission.history` with the same `--user` and `--pass` parameters as above.

The [autograder client documentation](https://github.com/edulinq/autograder-py/blob/main/README.md#commands-for-students) has a fuller list of commands and their uses.

If you cannot get your implementation of a function to compile by the time you submit your solutions, leave the broken function defined as `error ...`, with your partial solution enclosed below as a comment. Since all of your solutions are are compiled together, a compile-time error with one solution would prevent **all** of them from being graded!


## Solving the Problems

In this assignment, you will edit the [src/Hw3.hs](../blob/main/src/Hw3.hs) file. This file contains a set of functions with bodies that simply throw an error (`error "TBD: "`); your mission is to complete those functions according to the problem descriptions below. You should only need to modify the parts of the files that say `error "TBD: ..."` with suitable Haskell implementations. However, you may define your own helper functions if it helps you; and if you're asked to fill in a function definition, such as:

```haskell
f xs = error "TBD: ..."
```

you are also allowed to split this definition into multiple equations, like so:

```haskell
f []     = ...
f (x:xs) = ...
```

All the problems require relatively little code ranging from 2 to 10 lines. If any function requires more than that, you can be sure that you need to rethink your solution.


## Checking your Solutions

As you complete each problem, you should run `stack test` to check for various possible issues with your solution. If any tests fail, you will not get full credit. Conversely, you should assume that the autograder may run some additional tests that are not included with the assignment; so having a clean `stack test` does not necessarily mean that your assignment will get full points. You should only trust the numbers reported by the autograder when you [submit your assignment](https://github.com/UCSC-CSE-114A/03-env/wiki/README/_edit#submission-instructions).

When you run `stack test`, the end of the output should include the lines

```
All N tests passed (...)
OVERALL SCORE = ... / ...
```

**or**

```
K out of N tests failed
OVERALL SCORE = ... / ...
```

**If your output does not have one of the above, your code will receive a zero.**

The other lines will give you a readout for each test. You are encouraged to try to understand the testing code, but you will not be graded on this.

You may also find it useful to use the Haskell interpreter, GHCi, to test your code by hand. To do this, run the `stack ghci` command, which should wait for further input on a `ghci> ` prompt. You can enter Haskell expressions at this prompt to evaluate them, including expressions that use functions defined in the assignment. The [`ghci` documentation](https://downloads.haskell.org/ghc/latest/docs/users_guide/ghci.html) has a fuller introduction to GHCi.

# Problem Descriptions

## Part 1: Environment-Passing Interpreters

The following `Expr` data type represents simple arithmetic expressions as *abstract syntax trees*:

```haskell
data Expr = PlusE Expr Expr
          | MinusE Expr Expr
          | TimesE Expr Expr
          | NumE Int
```

Here, `PlusE`, `MinusE`, `TimesE`, and `NumE` are the *data constructors* that can be used to construct abstract syntax trees of type `Expr`. For example, the `Expr`

```haskell
PlusE (NumE 3) (MinusE (NumE 2) (NumE 1))
```

represents the arithmetic expression "3 + (2 - 1)",

The `Expr`

```haskell
TimesE (TimesE (NumE 4) (NumE 6)) (PlusE (NumE 1) (NumE 2))
```
represents the arithmetic expression "(4 * 6) * (1 + 2)",

and the `Expr` 

```haskell
NumE 8
```

represents the arithmetic expression "8".

### Problem 1(a): Warm-up: A simple arithmetic interpreter (5 points)

For this problem, you will write a function

```haskell
simpleEval :: Expr -> Int
```

that takes an (arbitrarily deeply nested) `Expr` and interprets it in the expected way, using Haskell's built-in `+`, `-`, and `*` operations. (We're not going to implement division, because we don't want to have to worry about dealing with fractional numbers or division by zero -- those things are interesting, but they're beside the point for this assignment.)

This function should have the following sample behavior:

```haskell
ghci> simpleEval (NumE 8)
8

ghci> simpleEval (PlusE (NumE 3) (MinusE (NumE 2) (NumE 1)))
4

ghci> simpleEval (TimesE (TimesE (NumE 4) (NumE 6)) (PlusE (NumE 1) (NumE 2)))
72
```

### Problem 1(b): Combining `Maybe Int`s (10 points)

In the problem following this one, we'll write an interpreter that returns a `Maybe Int` instead of an `Int`.  As a stepping stone to doing that, let's write a useful helper function.

Recall that Haskell's `Maybe` type is defined as follows:

```haskell
data Maybe a = Just a | Nothing
```

Quoting from the [Haskell documentation](https://hackage.haskell.org/package/base-4.19.1.0/docs/Data-Maybe.html):

> A value of type `Maybe a` either contains a value of type `a` (represented as `Just a`), or it is empty (represented as `Nothing`).

For example, `Just 5` and `Just 3` are values of type `Maybe Int`, and `Nothing` is also a value of type `Maybe Int`.

For  this problem, you will implement a function

```haskell
opMaybe :: (Int -> Int -> Int) -> Maybe Int -> Maybe Int -> Maybe Int
```

that takes a binary operation `op` of type `Int -> Int -> Int` and two expressions `m1` and `m2` of type `Maybe Int`. If either (or both) of `m1` and `m2` is `Nothing`, then `opMaybe` returns `Nothing`.  Otherwise, `m1` and `m2` are both `Int`s with `Just` wrappers around them, and `opMaybe` returns the result of combining those `Int` values using `op`, wrapped in the `Just` constructor.

Because `opMaybe` is a function that takes a function as an argument, it is a *higher-order function*.  We'll discuss higher-order functions more in part 4 of the assignment.

The `opMaybe` function should have the following sample behavior:

```haskell
ghci> opMaybe (+) (Just 3) (Just 5)
Just 8

ghci> opMaybe (-) (Just 3) (Just 5)
Just (-2)

ghci> opMaybe (*) (Just 3) (Just 5)
Just 15

ghci> opMaybe (+) (Just 3) Nothing
Nothing

ghci> opMaybe (-) Nothing (Just 3)
Nothing

ghci> opMaybe (*) Nothing Nothing
Nothing

ghci> opMaybe (\x y -> x + y + 5) (Just 3) (Just 2)
Just 10

ghci> opMaybe (\x y -> x + y + 5) Nothing (Just 2)
Nothing
```

<details>
  <summary>Hint</summary>

  You can implement `opMaybe` using just two equations: one to handle the case where both `Maybe Int` arguments are constructed using `Just`, and one to handle every other case.
</details>

### Problem 1(c): Adding support for variables (15 points)

Evaluating arithmetic expressions like "3 + (2 - 1)" is all fine and good, but what if we want to evaluate expressions that contain variables, like "*x* + (2 - *y*)"?

Let's represent variables using `String`s, and define a new data type, `VarExpr`, that's just like `Expr` except that it supports variables:

```haskell
data VarExpr = PlusVE VarExpr VarExpr
             | MinusVE VarExpr VarExpr
             | TimesVE VarExpr VarExpr
             | NumVE Int
             | Var String
```

We can now represent the expression "*x* + (2 - *y*)" using the `VarExpr`

```haskell
PlusVE (Var "x") (MinusVE (NumVE 2) (Var "y"))
```

We'd like to evaluate this expression -- but we clearly can't evaluate an expression like "*x* + (2 - *y*)" unless we've been told what the values of *x* and *y* are.  For that, we'll need an *environment* that associates variables with their values.

For now, we'll use a list of pairs of `String`s and `Int`s as our environment:

```haskell
type ListEnv = [(String, Int)]
```

(Here, we're using Haskell's `type` keyword, which creates a *type alias* -- now `ListEnv` is an alias meaning `[(String, Int)]`, and we can write `ListEnv` in our code in place of `[(String, Int)]` from now on.)

For this problem, you will write a function

```haskell
varExprListEval :: ListEnv -> VarExpr -> Maybe Int
```

that takes a `ListEnv` `env` and a `VarExpr` `expr` and returns the result of evaluating `expr` *given the environment* `env`.  For example, suppose we have the following environment:

```haskell
[("x", 4), ("y", 7)]
```

To evaluate an expression like "*x* + (2 - *y*)" given an environment, we look up the values of *x* and *y* in the environment and then substitute those values into the expression.

For this problem, you may assume that environments contain *at most one* binding for each variable.  For instance, you can expect that `varExprListEval` will never get an environment argument that looks like `[("x", 4), ("y", 7), ("x", 5)]`, because that environment contains more than one binding for *x*.  (But `varExprListEval` might get `[]`, which represents the empty environment, as its environment argument.)

Notice that unlike `simpleEval`, which returned an `Int`, `varExprListEval` returns a `Maybe Int`. That's because the provided expression `expr` might contain a variable that doesn't appear in `env`, and in that case, `varExprListEval` should return `Nothing`.  Otherwise, `varExprListEval` returns the expression's `Int` value, wrapped in the `Just` data constructor, giving us a value of type `Maybe Int`, as desired.

This function should have the following sample behavior:

```haskell
ghci> varExprListEval [("x", 3)] (Var "x")
Just 3

ghci> varExprListEval [("x", 4), ("y", 7)] (PlusVE (Var "x") (MinusVE (NumVE 2) (Var "y")))
Just (-1)

ghci> varExprListEval [("x", 4), ("y", 7)] (TimesVE (Var "z") (NumVE 3))
Nothing

ghci> varExprListEval [] (TimesVE (Var "x") (NumVE 3))
Nothing

ghci> varExprListEval [] (TimesVE (NumVE 7) (NumVE 3))
Just 21
```

<details>
  <summary>Hint</summary>

  Use `opMaybe` to combine the results of recursive calls to `varExprListEval`.
</details>

<details>
  <summary>Hint</summary>

  Consider writing a helper function to look things up in a `ListEnv`, and calling your helper function within `varExprListEval`.  You may want this helper function to have type `String -> ListEnv -> Maybe Int`.
</details>

### Problem 1(d): A functional representation of environments (15 points)

So far, we've been representing environments as lists of pairs, like `[("x", 4), ("y", 7)]`.  But this isn't the only way to represent environments.  Conceptually, an environment is anything that associates variables with values.  Another way to represent an environment, then, would be as a *function* that takes a variable and returns the value associated with it.

Since functions in Haskell always return *something*, we need a plan for what our function will do when it's given a variable that has no associated value.  An obvious choice is for our function to return `Nothing` in that case.  Therefore, our function will have type `String -> Maybe Int`.  We'll define a type alias `FunEnv` for this type:

```haskell
type FunEnv = String -> Maybe Int
```

An environment of type `FunEnv` might look like this:

```haskell
\v -> if v == "x" then Just 4 else (if v == "y" then Just 7 else Nothing)
```

The above `FunEnv` environment is essentially the equivalent of the `ListEnv` environment `[("x", 4), ("y", 7)]`.  If given the argument `"x"`, it returns `Just 4`; if given the argument `"y"`, it returns `Just 7`; and for any other argument, it returns `Nothing`.

An environment that contains *no* bindings -- the equivalent of the `ListEnv` environment `[]` -- might look like this:

```haskell
\v -> Nothing
```

In other words, it's a function that ignores its argument and always returns `Nothing`, which is what we would expect when trying to look something up in an empty environment!

For this problem, you will write a function

```haskell
varExprFunEval :: FunEnv -> VarExpr -> Maybe Int
```

that takes a `FunEnv` `env` and a `VarExpr` `expr` and returns the result of evaluating `expr` *given the environment* `env`.  As in problem 1(b), you may assume that environments contain *at most one* binding for each variable. If `expr` contains variables not bound in `env`, `varExprFunEval` returns `Nothing`.  Otherwise, `varExprFunEval` returns the value of `expr`, wrapped in `Just`.

This function should have the following sample behavior:
```haskell
ghci> varExprFunEval (\v -> if v == "x" then Just 3 else Nothing) (Var "x")
Just 3

ghci> varExprFunEval (\v -> if v == "x" then Just 4 else (if v == "y" then Just 7 else Nothing)) (PlusVE (Var "x") (MinusVE (NumVE 2) (Var "y")))
Just (-1)

ghci> varExprFunEval (\v -> if v == "x" then Just 4 else (if v == "y" then Just 7 else Nothing)) (TimesVE (Var "z") (NumVE 3))
Nothing

ghci> varExprFunEval (\v -> Nothing) (TimesVE (Var "x") (NumVE 3))
Nothing

ghci> varExprFunEval (\v -> Nothing) (TimesVE (NumVE 7) (NumVE 3))
Just 21
```

<details>
  <summary>Hint</summary>

  You can use `opMaybe` in the implementation of `varExprFunEval`.
</details>


## Part 2: Printing and Comparing `VarExpr`s

### Problem 2(a): An instance of `Show` for `VarExpr` (12 points)

If you were to type a `VarExpr` like `TimesVE (NumVE 7) (NumVE 3)` into GHCi, you'd get an error like the following:

```
ghci> TimesVE (NumVE 7) (NumVE 3)

<interactive>:1:1: error:
    • No instance for (Show VarExpr) arising from a use of ‘print’
    • In a stmt of an interactive GHCi command: print it
```

This is because we haven't yet told Haskell *how* to turn a `VarExpr` into a printable string.  One way to do this would be to add a `deriving` clause to the `VarExpr` data type declaration, like this:

```haskell
data VarExpr = PlusVE VarExpr VarExpr
             | MinusVE VarExpr VarExpr
             | TimesVE VarExpr VarExpr
             | NumVE Int
             | Var String
  deriving Show
```

Here, `deriving Show` tells Haskell to *automatically* figure out a way to print a `VarExpr`.  However, we might not like the result very much:

```haskell
ghci> TimesVE (NumVE 7) (NumVE 3)
TimesVE (NumVE 7) (NumVE 3)
```

Wouldn't it be nice if we could instead have GHCi print a readable string, like `"(7 * 3)"`, instead of just giving us back the same ugly abstract syntax tree that we gave it?

For Assignment 2, you wrote a *pretty printer* for expressions such as `Sine (Average VarX VarY)`, producing strings like `"sin(pi*((x+y)/2))"`.  For this problem, you'll do something similar, but will use it to *change how GHCi behaves* when confronted with a `VarExpr`.

To accomplish that, you will implement a *custom instance* of Haskell's built-in `Show` type class.  We can declare an instance of `Show` for the `VarExpr` type as follows:

```haskell
instance Show VarExpr where
  ... 
```

This *instance declaration* declares that `VarExpr` is an instance of the `Show` type class.  **Inside the instance declaration** (in place of the `...`), define a function `show :: VarExpr -> String` that takes a `VarExpr` and produces a `String`.

The `show` function should have the following example behavior:

```haskell
ghci> show (NumVE 8)
"8"

ghci> show (TimesVE (NumVE 7) (NumVE 3))
"(7 * 3)"

ghci> show (PlusVE (NumVE 3) (MinusVE (NumVE 2) (NumVE 1)))
"(3 + (2 - 1))"

ghci> show (TimesVE (TimesVE (NumVE 4) (NumVE 6)) (PlusVE (NumVE 1) (NumVE 2)))
"((4 * 6) * (1 + 2))"

ghci> show (Var "x")
"x"

ghci> show (TimesVE (Var "x") (PlusVE (NumVE 1) (Var "y")))
"(x * (1 + y))"
```

Once the definition of `show` is in place inside the `Show` instance declaration for `VarExpr`, you should see the following behavior from GHCi:

```haskell
ghci> NumVE 8
8

ghci> TimesVE (NumVE 7) (NumVE 3)
(7 * 3)

ghci> PlusVE (NumVE 3) (MinusVE (NumVE 2) (NumVE 1))
(3 + (2 - 1))

ghci> TimesVE (TimesVE (NumVE 4) (NumVE 6)) (PlusVE (NumVE 1) (NumVE 2))
((4 * 6) * (1 + 2))

ghci> Var "x"
x

ghci> TimesVE (Var "x") (PlusVE (NumVE 1) (Var "y"))
(x * (1 + y))
```

<details>
  <summary>Hint</summary>

  To turn an `Int` into a `String`, you can just call Haskell's built-in `show` function inside your own implementation of `show`.
</details>

### Problem 2(b): An instance of `Eq` for `VarExpr` (12 points)

What if we wanted to compare `VarExpr`s for equality using `(==)`?  Out of the box, Haskell won't let us do that, either:

```haskell
ghci> (TimesVE (NumVE 7) (NumVE 3)) == (TimesVE (NumVE 3) (NumVE 7))

<interactive>:1:1: error:
    • No instance for (Eq VarExpr) arising from a use of ‘==’
    • In the expression:
        (TimesVE (NumVE 7) (NumVE 3)) == (TimesVE (NumVE 7) (NumVE 3))
      In an equation for ‘it’:
          it = (TimesVE (NumVE 7) (NumVE 3)) == (TimesVE (NumVE 7) (NumVE 3))
```

We could stick `deriving Eq` on the data type declaration for `VarExpr` (or, if we wanted both `Eq` and `Show`, we'd go with `deriving (Eq, Show)`).  However, `deriving Eq` may not give us the behavior we want.  For example, let's say we want two `VarExpr`s to be considered equal according to `(==)` if they *evaluate to the same value*.  The automatically derived implementation of `(==)` that we would get if we wrote `deriving Eq` wouldn't do that, and so `(TimesVE (NumVE 7) (NumVE 3))` and `(TimesVE (NumVE 3) (NumVE 7))` would not be considered equal.

For this problem, you will implement a *custom instance* of Haskell's built-in `Eq` type class for the `VarExpr` type as follows:

```haskell
instance Eq VarExpr where
  ... 
```

This *instance declaration* declares that `VarExpr` is an instance of the `Eq` type class.  **Inside the instance declaration** (in place of the `...`), define a function `(==) :: VarExpr -> VarExpr -> Bool` that takes two `VarExpr`s and returns `True` if they are equal and `False` if they are not.

To do the equality comparison, you should evaluate both `VarExpr`s *in an empty environment* (using one of the interpreters that you implemented in part 1 of the assignment), and compare the results of evaluating them.  Since you are evaluating the expressions in an empty environment, expressions that contain variables will always evaluate to `Nothing`.  This means that for the purposes of this problem, any two expressions that contain variables will always be considered equal!

The `(==)` function should have the following example behavior:

```haskell
ghci> (TimesVE (NumVE 7) (NumVE 3)) == (TimesVE (NumVE 3) (NumVE 7))
True
ghci> (TimesVE (NumVE 7) (NumVE 3)) == (TimesVE (NumVE 6) (NumVE 7))
False
ghci> NumVE 2 == NumVE 3
False
ghci> Var "x" == Var "x"
True
ghci> Var "y" == Var "x"
True
ghci> (TimesVE (NumVE 7) (NumVE 3)) == (TimesVE (NumVE 7) (Var "x")))
False
```

<details>
  <summary>Hint</summary>

  You can (and should!) use `varExprListEval` or `varExprFunEval` in the implementation of `(==)`.  Either is fine to use.
</details>

## Part 3: Representation Independence

Notice that the functions `varExprListEval` and `varExprFunEval` are not that different.  They're both for evaluating `VarExpr`s, and they share a lot of code!  The only differences between them have to do with the type of environment representation that they use: `ListEnv` or `FunEnv`.  And `ListEnv` and `FunEnv` aren't that conceptually different, either.  They both give us a way to associate variables with values; they just do it in slightly different ways.

Wouldn't it be nice if we could avoid repeating so much code, and write just *one* interpreter that could work regardless of whether we were representing environments as `ListEnv`s or `FunEnv`s?  That's what we'll do in this part of the assignment!  We will use Haskell's type class mechanism to define a generic *interface* for environments; then we'll write an interpreter that works with *any* environment that conforms to that interface, avoiding the need to write separate `varExprListEval` and `varExprFunEval` functions.

### Problem 3(a): A type class for environments (30 points)

In this problem, you will use the type class mechanism to define an `Env` type class.

We've seen that `Eq` is a type class for things that are comparable for equality using `(==)`, and `Show` is a type class for things that can be turned into printable strings using `show`.  Likewise, `Env` is going to be a type class for things that can be used to look up the values of variables -- in other words, `Env` is going to be a type class for environments.

We define the `Env` type class using the following *class declaration*:

```haskell
class Env a where
  emptyEnv :: a
  lookupInEnv :: String -> a -> Maybe Int
  extendEnv :: String -> Int -> a -> a
```

The `Env` class declaration tells us that an `Env` can be anything that supports the three operations `emptyEnv`, `lookupInEnv`, and `extendEnv`:
  * `emptyEnv` takes no arguments and returns an empty environment.
  * `lookupInEnv` takes a `String` (representing a variable) and an environment, and returns `Nothing` if the variable isn't bound in the environment, and otherwise returns its `Int` value, wrapped in the `Just` constructor for `Maybe` values.
  * `extendEnv` takes a `String`, an `Int`, and an environment, and returns a new environment that *extends* the provided environment: it contains all the same bindings as the old environment, but also contains a binding for the newly provided `String` and `Int`.  For the purposes of this problem, you can assume that calls to `extendEnv` will never try to extend the environment with a binding for a variable that is already in the provided environment.

Taken together, these three functions form the *interface* of an environment.

To make use of the `Env` type class, you will implement instances of `Env` for the `ListEnv` and `FunEnv` environment representations.  To do so, you need to implement different versions of the `emptyEnv`, `lookupInEnv`, and `extendEnv` functions for each of the two environment representations, inside their respective instance declarations.  You'll fill in implementations in place of `...` in the below code:

```haskell
instance Env ListEnv where
  emptyEnv :: ListEnv
  emptyEnv = ...

  lookupInEnv :: String -> ListEnv -> Maybe Int
  lookupInEnv s env = ...

  extendEnv :: String -> Int -> ListEnv -> ListEnv
  extendEnv s n env = ...

instance Env FunEnv where
  emptyEnv :: FunEnv
  emptyEnv = ...

  lookupInEnv :: String -> FunEnv -> Maybe Int
  lookupInEnv s env = ...

  extendEnv :: String -> Int -> FunEnv -> FunEnv
  extendEnv s n env = ...
```

Notice how in the instance declarations, the type variable `a` used in the type class declaration is replaced by `ListEnv` or `FunEnv` respectively.

If `emptyEnv`, `lookupInEnv`, and `extendEnv` are implemented correctly for the `ListEnv` and `FunEnv` instances of `Env`, you should get the following sample behavior:

```haskell
ghci> lookupInEnv "x" (extendEnv "x" 3 (emptyEnv :: ListEnv))
Just 3

ghci> lookupInEnv "y" (extendEnv "x" 3 (emptyEnv :: ListEnv))
Nothing

ghci> lookupInEnv "y" (extendEnv "x" 3 (extendEnv "y" 4 (emptyEnv :: ListEnv)))
Just 4

ghci> lookupInEnv "x" (extendEnv "x" 3 (emptyEnv :: FunEnv))
Just 3

ghci> lookupInEnv "y" (extendEnv "x" 3 (emptyEnv :: FunEnv))
Nothing

ghci> lookupInEnv "y" (extendEnv "x" 3 (extendEnv "y" 4 (emptyEnv :: FunEnv)))
Just 4
```

In the above examples, we have to put explicit type annotations on `emptyEnv` so that Haskell's type inference can figure out which type of environment we are working with.  Other than that, though, calls to `lookupInEnv` and `extendEnv` are exactly the same, regardless of whether `emptyEnv` is a `ListEnv` or a `FunEnv`.

<details>
  <summary>Hint</summary>

  For environments of type `ListEnv`, the implementation of `extendEnv` will be extremely simple. For environments of type `FunEnv`, the implementation of `lookupInEnv` will be extremely simple!
</details>

### Problem 3(b): A representation-independent interpreter (20 points)

Now that we've implemented instances of `Env` for our two different environment representations, we can return to our environment-passing interpreters and write a *single interpreter* that will work no matter what environment representation we use!

For this problem, you will write a function `varExprEval` with the following type signature:

```haskell
varExprEval :: Env a => VarExpr -> a -> Maybe Int
```

The `Env a` at the beginning of the type signature is a *type class constraint* saying that whatever takes the place of the type variable `a` had better be some type for which there's an instance of the `Env` type class.  (In this case, there will be two choices: `ListEnv` and `FunEnv`.)  Accordingly, the `varExprEval` function needs to be written in a way that works no matter which instance of `Env` you decide to use.

Other than that, `varExprEval` works just like `varExprListEval` and `varExprListEval`.  It takes a `VarExpr` `expr` and an environment `env` and returns the result of evaluating `expr` given the environment `env`.  As in problem 1(b), you may assume that environments contain *at most one* binding for each variable. If `expr` contains variables not bound in `env`, `varExprEval` returns `Nothing`.  Otherwise, `varExprEval` returns the value of `expr`, wrapped in `Just`.

<details>
  <summary>Hint</summary>

  You can (and should!) use `lookupInEnv` inside `varExprEval`.  You can also use `opMaybe`.
</details>

You can use `emptyEnv` and `extendEnv` to construct environments to pass to `varExprEval`.  You'll need to add either a `ListEnv` or a `FunEnv` type annotation to `emptyEnv`.  Here are some sample calls to `varExprEval`:

```haskell
ghci> varExprEval (extendEnv "x" 3 (emptyEnv :: ListEnv)) (Var "x")
Just 3

ghci> varExprEval (extendEnv "x" 3 (extendEnv "y" 7 (emptyEnv :: ListEnv))) (PlusVE (Var "x") (MinusVE (NumVE 2) (Var "y")))
Just (-3)

ghci> varExprEval (extendEnv "x" 3 (extendEnv "y" 7 (emptyEnv :: ListEnv))) (TimesVE (Var "z") (NumVE 3))
Nothing

ghci> varExprEval (emptyEnv :: ListEnv) (TimesVE (Var "x") (NumVE 3))
Nothing

ghci> varExprEval (emptyEnv :: ListEnv) (TimesVE (NumVE 7) (NumVE 3))
Just 21

ghci> varExprEval (extendEnv "x" 3 (emptyEnv :: FunEnv)) (Var "x")
Just 3

ghci> varExprEval (extendEnv "x" 3 (extendEnv "y" 7 (emptyEnv :: FunEnv))) (PlusVE (Var "x") (MinusVE (NumVE 2) (Var "y")))
Just (-3)

ghci> varExprEval (extendEnv "x" 3 (extendEnv "y" 7 (emptyEnv :: FunEnv))) (TimesVE (Var "z") (NumVE 3))
Nothing

ghci> varExprEval (emptyEnv :: FunEnv) (TimesVE (Var "x") (NumVE 3))
Nothing

ghci> varExprEval (emptyEnv :: FunEnv) (TimesVE (NumVE 7) (NumVE 3))
Just 21
```

## Part 4: Higher-Order Functions

A *higher-order function* is a function that takes a function as an argument, or returns a function as its return value (or both).

We've already seen some higher-order functions on this assignment.  For instance, `opMaybe` is a higher-order function because it takes a function as its first argument.  The implementation of `extendEnv` for `FunEnv` is also a higher-order function: it takes a function as its argument *and* returns a function as its return value!)

In this part of the assignment, we will work with two famous higher-order functions: *map* and *reduce*.

### 4(a): Evaluating all the expressions in a list (12 points)

The *map* function (`map` in Haskell) takes a function and a list as arguments, and returns a new list in which the provided function has been applied to each element in the list.  For example, the call

```haskell
map (\x -> x + 5) [1, 2, 3]
```

applies the function `(\x -> x + 5)` to each element of the list `[1, 2, 3]`, resulting in the list `[6, 7, 8]`.  Whenever we want to do the same thing to every element of a list, `map` comes in handy.

For this problem, you will use `map` to implement a function

```haskell
evalAll :: Env a => a -> [VarExpr] -> [Maybe Int]
```

that takes a list of `VarExpr`s and an environment, and, using `map`, evaluates each `VarExpr` using the provided environment, resulting in a list of `Maybe Int` values.  Your implementation of `evalAll` *must* be written using `map`; don't change the skeleton code.  Your job will be to write the function `f` that is passed to `map`.

`evalAll` should have the following sample behavior:

```haskell
ghci> evalAll (emptyEnv :: ListEnv) [NumVE 30, NumVE 40, NumVE 20]
[Just 30, Just 40, Just 20]

ghci> evalAll (emptyEnv :: ListEnv) [TimesVE (Var "z") (NumVE 3), TimesVE (NumVE 0) (NumVE 3)]
[Nothing, Just 0]

ghci> evalAll (extendEnv "z" 3 (emptyEnv :: ListEnv)) [NumVE 0, MinusVE (NumVE 2) (NumVE 1), TimesVE (Var "z") (NumVE 3)]
[Just 0, Just 1, Just 9]

ghci> evalAll (emptyEnv :: ListEnv) [TimesVE (NumVE 7) (NumVE 3), TimesVE (NumVE 3) (NumVE 7)]
[Just 21, Just 21]

ghci> evalAll (extendEnv "z" 3 (emptyEnv :: ListEnv)) [Var "z", TimesVE (Var "z") (Var "z"), NumVE 1]
[Just 3, Just 9, Just 1]

ghci> evalAll (extendEnv "z" 3 (emptyEnv :: ListEnv)) [NumVE 1, Var "x", Var "z"]
[Just 1, Nothing, Just 3]]

ghci> evalAll (emptyEnv :: FunEnv) [NumVE 30, NumVE 40, NumVE 20]
[Just 30, Just 40, Just 20]

ghci> evalAll (emptyEnv :: FunEnv) [TimesVE (Var "z") (NumVE 3), TimesVE (NumVE 0) (NumVE 3)]
[Nothing, Just 0]

ghci> evalAll (extendEnv "z" 3 (emptyEnv :: FunEnv)) [NumVE 0, MinusVE (NumVE 2) (NumVE 1), TimesVE (Var "z") (NumVE 3)]
[Just 0, Just 1, Just 9]

ghci> evalAll (emptyEnv :: FunEnv) [TimesVE (NumVE 7) (NumVE 3), TimesVE (NumVE 3) (NumVE 7)]
[Just 21, Just 21]

ghci> evalAll (extendEnv "z" 3 (emptyEnv :: FunEnv)) [Var "z", TimesVE (Var "z") (Var "z"), NumVE 1]
[Just 3, Just 9, Just 1]

ghci> evalAll (extendEnv "z" 3 (emptyEnv :: FunEnv)) [NumVE 1, Var "x", Var "z"]
[Just 1, Nothing, Just 3]]
```

<details>
  <summary>Hint</summary>

  The tricky part of this problem is making the types work out correctly.  You can't just define `f` to *be* `varExprEval`, because `varExprEval` doesn't have the right type -- but `f` should *use* `varExprEval`.
</details>

### 4(b): Summing the values of the expressions in a list (12 points)

The *reduce* function (`foldr` or `foldl` in Haskell) takes a function, a starting value, and a list as arguments, and returns a value that is the result of *combining* all the elements in the list using the provided function and starting value.  For example, the call

```haskell
foldr (+) 0 [1, 2, 3]
```

adds up the elements of the list `[1, 2, 3]`, resulting in `6`.  Whenever we want to boil down the contents of a list to a single value, `foldr` and `foldl` come in handy.

(The difference between `foldr` and `foldl`  is whether they start from the right or the left side of the provided list.  If the provided operation is not *associative*, this difference matters -- but it wouldn't matter for the above example of summing the elements of the list.)

For this problem, you will use `foldr` to implement a function

```haskell
sumEval :: Env a => a -> [VarExpr] -> Maybe Int
```

that takes a list of `VarExpr`s and an environment, and, using `foldr`, evaluates each `VarExpr` using the provided environment, resulting in a single `Maybe Int` value.  If any of the provided `VarExpr`s evaluate to `Nothing`, then `sumEval` should return `Nothing`; otherwise, it should return the sum of the `Int`s they evaluate to, wrapped in a `Just`.  Your implementation of `evalAll` *must* be written using `foldr`; don't change the skeleton code.  Your job will be to write the function `f` that is passed to `foldr`.

`sumEval` should have the following sample behavior:

```haskell
ghci> sumEval (emptyEnv :: ListEnv) [NumVE 30, NumVE 40, NumVE 20]
Just 90

ghci> sumEval (emptyEnv :: ListEnv) [TimesVE (Var "z") (NumVE 3), TimesVE (NumVE 0) (NumVE 3)]
Nothing

ghci> sumEval (extendEnv "z" 3 (emptyEnv :: ListEnv)) [NumVE 0, MinusVE (NumVE 2) (NumVE 1), TimesVE (Var "z") (NumVE 3)]
Just 10

ghci> sumEval (emptyEnv :: ListEnv) [TimesVE (NumVE 7) (NumVE 3), TimesVE (NumVE 3) (NumVE 7)]
Just 42

ghci> sumEval (extendEnv "z" 3 (emptyEnv :: ListEnv)) [Var "z", TimesVE (Var "z") (Var "z"), NumVE 1]
Just 13

ghci> sumEval (extendEnv "z" 3 (emptyEnv :: ListEnv)) [NumVE 1, Var "x", Var "z"]
Nothing

ghci> sumEval (emptyEnv :: FunEnv) [NumVE 30, NumVE 40, NumVE 20]
Just 90

ghci> sumEval (emptyEnv :: FunEnv) [TimesVE (Var "z") (NumVE 3), TimesVE (NumVE 0) (NumVE 3)]
Nothing

ghci> sumEval (extendEnv "z" 3 (emptyEnv :: FunEnv)) [NumVE 0, MinusVE (NumVE 2) (NumVE 1), TimesVE (Var "z") (NumVE 3)]
Just 10

ghci> sumEval (emptyEnv :: FunEnv) [TimesVE (NumVE 7) (NumVE 3), TimesVE (NumVE 3) (NumVE 7)]
Just 42

ghci> sumEval (extendEnv "z" 3 (emptyEnv :: FunEnv)) [Var "z", TimesVE (Var "z") (Var "z"), NumVE 1]
Just 13

ghci> sumEval (extendEnv "z" 3 (emptyEnv :: FunEnv)) [NumVE 1, Var "x", Var "z"]
Nothing
```

<details>
  <summary>Hint</summary>

  Use `opMaybe`!
</details>