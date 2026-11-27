Design Goals
------------

Learning to program is hard for newbies. The goal of the Hedy language is to start with a language that is as simple as possible, and to add more and more syntax as the levels progress. For this we have a number of clear design goals.

1.  **Concepts are offered at least three times in different forms:**

    Research from writing education has shown that it is best to offer concept in different forms over a long period of
    time. Furthermore it has been shown that a word needs to be read 7
    times before it is stored in long-term
    memory .

2.  **The initial offering of a concept is the simplest form possible:**

    Previous research has shown that syntax can be confusing for
    novices. Early levels thus are as syntax-free as possible to lower cognitive load.

3.  **Only one aspect of a concept changes at a time:**

    In his paper on [the spiral approach Shneiderman](https://www.sciencedirect.com/science/article/pii/0360131577900082) argued for small steps in teaching programming, which we follow for Hedy too. This allows us to focus the full attention of the learner on the new     syntactic element.

4.  **Adding syntactic elements like brackets and colons is deferred to the latest moment possible:**

    Previous research in the computer
    science education domain has shown that operators such as == and : can be especially hard for novices. In a [study](https://www.felienne.com/archives/5947) with high-schoolers we found that that might be due to their pronunciation. Research from natural language acquisition also indicates that parentheses and the
    colon are among the latest element of punctuation that learners
    typically learn. Given the choice between
    colons and parenthesis and other elements like indentation, the
    latter are introduced first.

5.  **Learning new forms is interleaved between concepts as much as possible:**

    We know that *spaced repetition* is a
    good way of memorizing, and that it takes time to learn punctuation,
    so we give students as much opportunity as possible to work with
    concepts before syntax changes.

6.  **At every level it is possible to create simple but meaningful
    programs:**

    It is important for all learners to engage in meaningful
    activities. Our experience in teaching
    high-school students (and even university CS students) is that
    learning syntax is not always seen as a useful activity. Students
    experience a large discrepancy between the computer being smart, for
    example by being able to multiply 1,910 and 5,671 within seconds,
    while simultaneously not being able to add a missing colon
    independently. We anticipate that when the initial syntax is simple,
    allowing novices to create a fun and meaningful program, they will
    later have more motivation to learn the details of the syntax.


Levels
------

In its current form, Hedy consists of 16 different levels, divided in 3 learning pathways: Hedy Basic, Hedy Advanced and Hedy Expert. 

* Hedy Basic (Levels 1–8) — explore fun and simple coding concepts.
* Hedy Advanced (Levels 9–12) — tackle trickier ideas like loops, nesting, and functions.
* Hedy Expert (Levels 13–16) — transition smoothly into full Python syntax.

### Hedy Basic

### Level 1: Printing and input

Level 1 is where students write and run their very first lines of code. There is no punctuation to worry about yet: every line starts with a command and the rest of the line is plain text. The lesson is really about one idea, that a computer does exactly what you tell it to do, no more and no less.

New in this level:

            * Showing text on the screen with `{print}`
            * Asking a question with `{ask}` and using the reply with `{answer}`
            * Drawing with the turtle using `{forward}` and `{turn}`
            * Playing a musical note with `{play}`

### Level 2: Variables
In level 1 the students have learned how to use the variable `{answer}`. In this level they'll learn to use multiple variables.
This is the first abstract concept of programming they'll encounter: a name that stands for a value that can change.
Because the students can use multiple variables, they need to learn how to define them as well.
This means that the `{ask}` has changed and needs to be precedented by the variable they want to store the answer in.

New in this level:

            * Storing a value in a variable with `{is}`
            * Saving the reply to a question in a variable of your own choosing: `{is}` `{ask}` What is your name?
            * Pausing the program with `{sleep}`
            * Turning the drawing turtle with a number of degrees: `{turn}` 90

### Level 3: Lists and random
Level 3 adds lists and randomness. This is the first level where running the same program twice can give a different result, which surprises students who assume a program is a fixed recipe. It is a good moment to have them run their code several times before deciding whether it works.

New in this level:

            * Making a list with `{is}` and picking from it with `{at} {random}`
            * Adding an item to a list with `{add} {to_list}`
            * Taking an item out of a list with `{remove} {from}`

### Level 4: Quotation marks
In level 4, students are introduced to the importance of syntax in programming for the first time. Quotation marks are introduced in this level around text in `{print}` and `{ask}`. It may not be the most exciting level, but it is a very important skill to master before moving on to the next levels. Students may find this level challenging, especially when variables appear in the text. We recommend providing explicit instruction and practicing together with the students.

New in this level:

            * Using quotation marks around all types of string text following `{print}` and `{ask}`
            * Leaving variables outside the quotation marks
            * Using double quotation marks when using apostrophes in the string
            * Wiping the screen with `{clear}`
            * Using colors in the drawing turtle with `{color}`

### Level 5: Selection with if and else flat

In Level 5, selection with the if statement is introduced, but the
syntax is 'flat', i.e. placed on one line, resembling a regular syntax
more:\

New in this level:
            * Make a choice with `{if}` and `{else}`

### Level 6: Elif and in
This level builds on the new `{if}` and `{else}` commands from the previous level. With `{if}` and `{else}`, you add two choices to your code. In this level, students learn to add more options with `{elif}`. It is important that students learn to place `{if}`, `{elif}`, and `{else}` on separate lines. In addition, students learn to use `{in}` to check whether an answer is in a list.

New in this level:

            * Adding multiple choices with `{elif}`
            * Checking whether something is in a list with `{in}`

### Level 7: Maths and Decimals
In this level the students learn how to incoprorate maths into their programs. They'll be able to calculate with variables and decimals from now on.

New in this level:
            * Using mathematical symbols: + - * and /
            * Using decimals with a point
            * Using variables in maths
            * Using the = symbol instead of `{is}`

### Level 8: Repetition
In this last level of Hedy Basic your students will learn how to use repitition in their programs! They can only repeat one line multiple times. Repeating multiple lines will be taught in the upcoming levels.

New in this level:
            * Repeating a line with `{repeat} 3 {times}`
            * Repeating a line 'variable' times

### Hedy Advanced

### Level 9: Multiple lines after a `{repeat}`, `{if}`, `{elif}` or `{else}` by using indentation
In this first level of Hedy Advanced students learn to use indentation. This allows them to use multiple lines in an if-statement or repeat multiple lines. The students often enjoy this level very much, because it allows them to make more intricate programs.
            On the other hand, some students will struggle understanding when to use indentation and how to do it.

New in this level:
            * Multiple lines after an `{if}`, `{elif}` or `{else}` by using indentation
            * Multiple lines after a `{repeat}` by using indentation


### Level 10: Nesting, `{and}` and `{or}`
In this level we are expanding on the `{if}` and `{repeat}` again. In the previous level the students have learned how to use multiple lines after `{repeat}`, `{if}`, `{elif}` or `{else}`.Now the students will also learn about *nesting*, putting an `{if}` or `{repeat}` inside an `{if}` or `{repeat}`. They will also learn two new commands: `{and}` and `{or}`. This will bring the students a lot more possibilities to make more versatile programs.

            New in this level:
            * Nesting `{if}` and `{repeat}`
            * Using `{and}` and `{or}` after an `{if}`

### Level 11:  loops with `{for}`           
In this level the students will be introduced to loops with `{for}`.

New in this level:
            * Loops with `{for}`

### Level 12: Basic functions
In this last level of Hedy Advanced students will learn how to use basic functions.

New in this level:
            * Using basic functions with `{define}` and `{call}`

### Hedy Expert

### Level 13: Operators and syntax the Python way
In this first level of Hedy Expert the students will get more and more into the concepts and syntax of real programming languages.
We recommend to only work on the Hedy Expert levels with your students if your goal is to get them to work with other 'real' programming languages (like Python) later on.If this learning goal does not fit your students, we recommend only work on Hedy Basic and Hedy Advanced, where the students will learn the basic principles of programming, but are not bothered by specific syntax rules.

**Please note** that from this level on the Hedy syntax is (nearly) Python syntax. This means that previously learned Hedy syntax might not work here. We will explain all the new Pythonian syntax in the upcoming levels, but as to not overwhelm the students we have spread this out over multiple levels.
This results in the fact that some functionalities, functions and lists for example, will not work in the Hedy way, but will not have been explained yet in the new Pythonian way. Therefore a little patience is required from the students; We are taking a step back from the previous levels to get the syntax right, and then we'll go on to learn all the functionalities the Python way.

In this level students will also learn to work with operators, giving them more opportunities to use maths in their programs.

New in this level:
            * Printing with Python syntax: `{print}('Hello world!')`
            * Printing string text and variables together like this: `{print}('Hello, ', name, '!')`
            * Asking questions with `{input}`
            * Using colons after `{if}` statements
            * Using these operators: < > == != <= >=

### Level 14: Lists the Python way
This level focuses on working with lists. The students will also learn how to use repetition in the Python way.

New in this level:
            * Working with lists
            * Combining lists with `{for}` `{if}` and `{random}`
            * Repetition with `{for} i {in} {range}(1,10)`

### Level 15: Advanced Functions
This level focuses on functions. In Hedy advanced, the students have learned how to use a basic function. In this level they'll not only learn the Python syntax of using a function, but they will also learn how to use arguments in functions and `{return} {value}`.

New in this level:
            * Using a function the Python way
            * Using arguments in a function
            * Using `{return} {value}`

### Level 16: While loop
In this last level of Hedy the students will learn how to use a `{while}` loop and practice more with the new syntax.
After this level, students are ready to continue programming in 'real' Python compilers.

New in this level:
            * The `{while}` loop



Additional features
------
### Comments

All levels allow for the use of comments, and it is up the the teachers to explain their different uses.


Technical Design
----------------

### Grammars

Every level of Hedy is essentially a new language which requires its own grammar. Due to the gradual nature of Hedy,
however, the grammar of each level is only slightly different from the grammar of the previous one. To avoid massive
duplication, grammar code in Hedy is organized in the following manner:

* A `level1.lark` file serving as a base grammar file.
* A `level[1-9+]-Additions.lark` file for every level. Each file describes **only** the grammar changes compared to the
previous level. *Addition* files can add new grammar rules or override existing ones.

To get the grammar of a concrete level, Hedy takes the grammar of level 1 and merges consecutively all the changes
specified in the *Addition* files until the required level is reached. The final merged grammars for all levels
are generated in the `/grammars-Total` folder.

### Type System

Hedy has a rudimentary type system created to provide better error messages to end users. The
type system performs type inferring, type validation and lookup table enrichment before transpilation happens.
Note that if in the future the transpiler still does not require any of the lookup table enrichments done by the type
system, type validation and transpiling can run in parallel.

The type system requires as input a lookup table containing the names of all variable definitions, which it later
enriches with their inferred types. The supported types are `string`, `integer`, `float`, `list`, `boolean`, `input`,
`any` and `none`. The type `any` is used when types cannot be inferred and is ignored in all type validations. The type
`input` is a composite data type used to denote user input (retrieved through the `ask` and `input` commands), which
means `input` can be multiple types depending on the value the user enters. At the moment, the user input could be
interpreted as `string`, `integer` or `float`. The lookup table is also used by the transpiler to differentiate literals
from expressions, e.g. the literal 'text' vs a variable called 'text'. Because of that the lookup table does not contain
only variable definitions, but also all expressions that need to be escaped, e.g. variable access such as `animals[0]`.

The lookup table is created and enriched in two separate steps. The first traversal of the abstract syntax tree puts in
the lookup table the entries required by the transpiler along with a reference to the sub-tree needed to infer their
type. For example, the line `a is 1` will add the following entry `{name: 'a', tree: {data='integer', children:['1']}}`
The second traversal of the abstract syntax tree is performed to infer the types of expressions, store the inferred
types of variables in the lookup table, and perform type validation. If during the second step the type system
encounters a variable with type that has not been inferred yet, it will use the tree stored in the lookup entry to infer
its type. Note that there are valid scenarios in which the lookup entries will be accessed before their type is inferred.
This is the case with for loops:

    for i in 1 to 10
        print i

In the above case, `print i` is visited before the definition of i in the for loop. To mitigate the issue, the lookup
entry tree is used to infer the type of `i`. There is a guard against cyclic definitions, e.g. `b is b + 1`.

### Error messages

We try to craft our error messages along these lines.

* (i) Structure. We aim to follow a consistent structure for all of our error messages. First sentence will inform our users of the issue, while the second sentence will offer a suggestion on how to resolve it. This approach helps users quickly understand where to look when something goes wrong and allows them to become accustomed to reading the error messages more efficiently due to their uniform structure.
* (ii) Consistency. We aim to keep our error messages consistent by using the uniform wording and maintaining a similar sentence structure and length. Errors should follow the same format ensuring that the sentences start and end similarly. This consistency also aids in the readability and the structure of the error messages.
* (iii) Keeping Them Short. We aim to keep our error messages concise and short while providing sufficient information about the issue and its cause. Given that people often do not read the entire error message, critical information will be presented at the beginning.
* (iv) Specific Errors. We aim to create error messages that are specific enough to help users understand programming concepts. This is particularly important for new programmers, who require more detailed guidance compared to those with prior knowledge. To assist new users effectively, we strive to provide distinct error messages for similar issues, as a generic message such as ‘syntax error’ is not sufficiently informative.
* (v) Language.
    - The first thing regarding the language use is to maintain a positive and encouraging tone such as avoiding words like ‘illegal’ and ‘invalid’, we basically want to blame the computer, not the user.
    - The second consideration for our language use is to maintain simplicity, minimizing the use of programming terms. Terms should be from the programmer's perspective, not the compilers, so we avoid words like 'initialization' and use simpler terms such as 'set' or 'declare'.
    - The third consideration for our language use is to employ anthropomorphic messages for specific types of errors, implying that computers can think. For example, we might say, 'We detected that... .' We use this type of language in the first sentence of error messages to explain the problem. This approach is beneficial, particularly for younger users, as children tend to use correlation to learn new topics more effectively.
* (vi) Attention. We aim to catch our user’s attention by using highlighting and using different type of fonts for helpful indications such as a missing command, or a typo in one of the commands. Additionally, we specify the line containing the error, as the system highlights the line where the error occurred, making it easily visible.
* (vii) Documentation and Examples. This process focuses on improving the error messages by incorporating feedback and suggestions from users and documenting them (These guidelines in itself is a documentation). Additionally, examples are provided at the top of the console named as 'Adventures' to guide students to prevent them from making errors.