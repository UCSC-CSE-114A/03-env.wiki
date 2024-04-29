# Assignment 3: Environment-Passing Interpreters and Higher-Order Functions (XX points)

The objective of this assignment is for you to gain (more) practice with writing *interpreters* for small programming languages. We've already seen interpreters; in fact, you wrote one for Assignment 2. For this assignment, we'll move on to *environment-passing* interpreters.

An environment is something that *associates variables with values*.  In a programming language implementation, we can use environments to associate each variable name in a program with that variable's value. Language implementations can also use environments to associate each variable name with other information about that variable, such as its *type*.

There are different ways to represent environments in code, and we'll see some different options for representing them in this assignment.  We'll use Haskell's *type class* mechanism to help us write interpreters that are *representation-independent* -- that is, the way we write the interpreter code won't depend on the details of how environments are represented.

## Environment and Setup

To complete this assignment, you will need the following tools installed. You can either install these on your own system, or use the [CSE 114A Dev Container](https://github.com/UCSC-CSE-114A/cs114a-devcontainer), which has everything you need preinstalled.

* Haskell's [Stack](https://docs.haskellstack.org/en/stable/) toolchain
    - The Stack website has specific instructions for each operating system (e.g. Windows, MacOS).
* The UCSC [autograder](https://github.com/edulinq/autograder-py) command-line interface
    - This can be installed using `python3 -m pip install autograder-py`.
    - You will need to have Python installed on your system to use the autograder client.

Next, you need to configure the autograder client (so that it knows who you are!). This config file contains your credentials, so `config.json` should **not** be committed to your Git repository. (This is especially important for group assignments!)

1. Copy the provided `config.example.json` file into a new `config.json` file.
    - **WARNING:** Do not use a config file from any other source! If you use a different assignment's config, you may inadvertently submit to the wrong assignment, potentially losing points across *both* assignments.
2. Replace the "user" field in `config.json` with your UCSC student email.
3. Replace the "pass" field in `config.json` with the special autograder password you should have received at the start of the course.
    - **WARNING:** This is *not* the same as your UCSC Blue or Gold password -- that's the wrong password!
    - If you haven't received an email with an autograder password, contact course staff.

You can use the command `python3 -m autograder.cli.submission.peek` to check whether your configuration is correct. If you haven't submitted to this assignment yet, you should see the following output:

```
No past submission found for this assignment.
```

If you see something else, you may be submitting to the wrong assignment -- double-check the steps above to make sure you haven't copied a configuration from the wrong location!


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
    python3 -m autograder.cli.submission.submit INTEGRITY.md src/Hw3.hs
    ```
    This command will submit your code for evaluation and print out the autograding results.

If you worked on a team, then **each teammate still needs to individually submit the assignment to the autograder** and will individually receive a grade. You'll submit the same files, but each teammate will have their own personal `config.json` file, which should *not* be checked into the team's repo.

**Important:** If you choose to work as a team of two, **both teammates will still be expected to understand and explain all of the team's submitted code during code walks**.  So you need to **work on all the problems collaboratively (e.g., Alice and Bob pair program on all problems), rather than splitting it up** (e.g., Alice does problem 1 alone, Bob does problem 2 alone, ...).  As a result, working on a team may actually be *harder* than working alone (e.g., if your teammate isn't great at communication and collaboration). We recommend working alone *unless* you have already identified a teammate who you know well and are confident that you can communicate and collaborate well with.

You can submit as many times as you like before the deadline, and only the last submission will be counted.

The autograder client has several other commands that you might find useful.
* To see the results of your last submission, use `python3 -m autograder.cli.submission.peek`.
* To see the results of all of your previous submissions, use `python3 -m autograder.cli.submission.history`.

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

