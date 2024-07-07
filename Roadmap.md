````
Build A Custom Scripting Language in TypeScript - Introduction to Interpreters & Compilers (https://www.youtube.com/playlist?list=PL_2VhOvlMk4UHGqYCLWc6GO8FaPl8fQTh)
│
└── ErrorScript v1 (Deleted)
    │
    ├── Description - ErrorScript v1 was the oldest version of ErrorScript that was based off of the tutorial by tylerlaceby.
    │   an interpreter. However, something did not work well and it was deleted.
    │
    └──ErrorScript v2 (Deprecated)
       │
       ├── Description - ErrorScript v2 was the next version of ErrorScript. It was made with the same ideas as v1 but slightly shifted away from
       │   tylerlaceby's tutorial. It was eventually scrapped in favor of ErrorScript COMPILED.
       │
       ├── Built-in constants
       │   └── ErrorScript v2 added GlobalScope constants, including 'pi', 'tau', 'euler', the booleans, and null.
       │
       ├── Loading Files
       │   └── ErrorScript v2 also added the '.err' file extension. It was originally planned to be '.es' but JavaScript/ECMAScript already has the
       │       '.es' file extension.
       │
       └── ErrorScript COMPILED (Current)
           │
           ├── Description - ErrorScript COMPILED is the current version of ErrorScript. Despite its name though, it is neither compiled nor made in a
           │   compiled language.
           │
           ├── Version 0.8.4
           │
           ├── C#/JavaScript-styled comments
           │   │
           │   One of the things that was planned to be implemented in ErrorScript v1 and v2 was C#-style comments (// comment), but it was only added
           │   in ErrorScript COMPILED.
           │
           ├── Division by zero, NaN, and Infinity types
           │   └── Because Python doesn't support division by zero, two new types were added, NaN and Infinity. Operators using NaN will result in a NaN
           │   and conditions comparing a NaN will always result in false.
           │
           ├── String values
           │   └── Another important thing that ErrorScript COMPILED added is string values. They weren't implemented in v1 and v2 because of the
           │       perceived difficulty of checking for a string delimiter in the lexing process.
           │
           ├── GitHub Repository
           │   │
           │   The GitHub repository was created during ErrorScript COMPILED's early development, before it was even ready for release.
           │   │
           │   └── Documentation
           │       └── The addition of the GitHub repository also introduced the documentation/wiki for anyone who wants to use it.
           │
           ├── In-place Binary Operators
           │   └── In-place binary operators are regular operators that modify the value of a variable, like 'x += 1'. In-place binary operators behave
           │       the same as regular operators with the left operand being the variable and the right being the value, which means 'x += 1' is the same
           │       as 'x = x + 1'.
           │
           ├── Version 1.0 (Future) [Compatibility Breaking]
           │   └── Version 1.0 was originally intended to be v0.9, however a major compatibility-breaking switch to TypeScript warranted the next version
           │       being a major version. Version 0.8.4 will still be kept in the GitHub repository, but versions 1.0 and up will use TypeScript.
           │
           ├── Functions
           │   ├── ErrorScript v2 did support functions, but the differences between Python and TypeScript made the creator (me) go insane and consider
           │   │   switching to TypeScript.
           │   │
           │   ├── Global Native Functions
           │   │   ├── Global native functions are a planned feature in v1.0, the first of them to be implemented will be 'print' and 'println'.
           │   │   │
           │   │   └── Member Functions
           │   │       └── Member functions are a planned feature in v1.0. The first kind to be implemented will be native member functions.
           │   │
           │   └── User-Defined Functions
           │       └── I have no idea what to put here.
           │
           ├── Code-Frontend interaction
           │   └── Another planned feature in v1.0 is code evaluation via string similar to Python's 'eval' and 'exec' methods. Some new native functions
           │       relating to this will be 'get_tokens' and 'get_AST'.
           │
           ├── Conditionals
           │   └── Conditionals are expressions that evaluate to a boolean. An example of a conditional is 'Hello' != 'World'.
           │
           └── Ternary Operator
               └── The addition of the ternary operator will lead us one step closer to having 'if-else's. Unlike Python where the ternary operator is
                   'if' and 'else', ErrorScript will have an approach similar to that of C# using 'condition ? true_value : false_value'.
````