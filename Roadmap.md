````
Build A Custom Scripting Language in TypeScript (https://www.youtube.com/playlist?list=PL_2VhOvlMk4UHGqYCLWc6GO8FaPl8fQTh)
│
└── ErrorScript v1 (Deleted)
    │
    Description - ErrorScript v1 was the oldest version of ErrorScript that was based off of the tutorial by tylerlaceby.
    an interpreter. However, something did not work well and it was deleted.
    │
    └──ErrorScript v2 (Deprecated)
       │
       Description - ErrorScript v2 was the next version of ErrorScript. It was made with the same ideas as v1 but slightly shifted away from
       tylerlaceby's tutorial. It was eventually scrapped in favor of ErrorScript COMPILED.
       │
       ├── Built-in constants
       │   │
       │   ErrorScript v2 added GlobalScope constants, including 'pi', 'tau', 'euler', the booleans, and null.
       │
       ├── Loading Files
       │   │
       │   ErrorScript v2 also added the '.err' file extension. It was originally planned to be '.es' but JavaScript/ECMAScript already has the '.es'
       │   file extension.
       │
       └── ErrorScript COMPILED
           │
           Description - ErrorScript COMPILED is the current version of ErrorScript. Despite its name though, it is neither compiled nor made in a
           compiled language.
           │
           ├── C#/JavaScript-styled comments
           │   │
           │   One of the things that was planned to be implemented in ErrorScript v1 and v2 was C#-style comments (// comment), but it was only added
           │   in ErrorScript COMPILED.
           │
           ├── Division by zero, NaN, and Infinity types
           │   │
           │   Because Python doesn't support division by zero, two new types were added, NaN and Infinity. Operators using NaN will result in a NaN
           │   and conditions comparing a NaN will always result in false.
           │
           ├── String values
           │   │
           │   Another important thing that ErrorScript COMPILED added is string values. They weren't implemented in v1 and v2 because of the perceived
           │   difficulty of checking for a string delimiter in the lexing process.
           │
           ├── GitHub Repository
           │   │
           │   The GitHub repository was created during ErrorScript COMPILED's early development, before it was even ready for release.
           │
           └── Documentation
               │
               ErrorScript COMPILED also introduced the documentation/wiki for anyone who wants to use it.
````