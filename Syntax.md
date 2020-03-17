This reference describes **xtab**'s syntax expanded with information on how `xtac`'s parser constructs the syntax tree.

### Program
&nbsp;&nbsp;&nbsp;&nbsp;*[ProgramStatements](#ProgramStatements)*

### ProgramStatements
&nbsp;&nbsp;&nbsp;&nbsp;*[ProgramStatement](#ProgramStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[ProgramStatement](#ProgramStatement)* *[ProgramStatements](#ProgramStatements)*

### ProgramStatement
&nbsp;&nbsp;&nbsp;&nbsp;*[FolderStatement](#FolderStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[FileStatement](#FileStatement)*

A valid **xtab** program is a non-empty collection of `.xtab` files and/or folders with exactly one top-level file named `main.xtab`. Each file or folder creates a namespace and all declarations in a file or folder are accessed through a path containing the name of such a file or folder. The `main.xtab` file is the program's entry point.

### FolderStatement
&nbsp;&nbsp;&nbsp;&nbsp;*[ProgramStatements](#ProgramStatements)*

A folder may contain sub-folders and/or files. Empty folders are ignored. If the name of a folder contains characters that would be invalid in an [ASCII name](#ASCIIIdentifier), it is skipped.

By skipping folders with unexpected characters, names such as `.bin`, `.git` etc. become reserved for any other purpose.

### FileStatement
&nbsp;&nbsp;&nbsp;&nbsp;*[StatementList](#StatementList)*<sub>optional</sub>

A file may contain one or more [statements](#Statement). Empty files are ignored. A file is empty if it is a zero-length file or only contains [whitespace](#WhiteSpace). Files with zero-length [names](#ASCIIIdentifier) (without the extension) are also ignored. Only files with the `.xtab` extension are compiled.

Following from these conditions, file names such as `gitignore`, `readme.md` etc. become reserved for any other purpose.

#### Hello world
Create a `main.xtab` file in `/project/source/` with the following contents.

```javascript
println("Hello world")
```

Execute `/project/xtac.exe -run`. The output is:
> Hello world

### StatementList
&nbsp;&nbsp;&nbsp;&nbsp;*[Statement](#Statement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[Statement](#Statement)* *[StatementList](#StatementList)*

Unlike other languages with roots in the C programming language, an **xtab** [statement](#Statement) must *never* be terminated with a **;** (semicolon). It is an ~offence~ error to use this ~iniquitous and revolting~ character anywhere (except where it is explicitly required e.g. in the [ForStatement](#ForStatement)).

### Statement
&nbsp;&nbsp;&nbsp;&nbsp;*[BlockStatement](#BlockStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[IfStatement](#IfStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[LoopStatement](#LoopStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[SwitchStatement](#SwitchStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[ReturnStatement](#ReturnStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[YieldStatement](#YieldStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[BreakStatement](#BreakStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[ContinueStatement](#ContinueStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[AssertStatement](#AssertStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[DefineStatement](#DefineStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[ImportStatement](#ImportStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[DeferStatement](#DeferStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[CompilerDirectives](#CompilerDirectives)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[Expression](#Expression)*

### BlockStatement
&nbsp;&nbsp;&nbsp;&nbsp;`{`&nbsp;&nbsp;&nbsp;*[StatementList](#StatementList)*<sub>optional</sub>&nbsp;&nbsp;&nbsp;`}`

### IfStatement
&nbsp;&nbsp;&nbsp;&nbsp;`if`&nbsp;&nbsp;&nbsp;*[Expression](#Expression)*<sub>optional</sub>&nbsp;&nbsp;&nbsp;*[Statement](#Statement)*&nbsp;&nbsp;&nbsp;*[ElseIfStatementList](#ElseIfStatementList)*<sub>optional</sub>&nbsp;&nbsp;&nbsp;*[ElseStatement](#ElseStatement)*<sub>optional</sub>

### ElseIfStatementList
&nbsp;&nbsp;&nbsp;&nbsp;*[ElseIfStatement](#ElseIfStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[ElseIfStatement](#ElseIfStatement)*&nbsp;&nbsp;&nbsp;*[ElseIfStatementList](#ElseIfStatementList)*

### ElseIfStatement
&nbsp;&nbsp;&nbsp;&nbsp;`else`&nbsp;&nbsp;&nbsp;`if`&nbsp;&nbsp;&nbsp;*[Expression](#Expression)*<sub>optional</sub>&nbsp;&nbsp;&nbsp;*[Statement](#Statement)*

### ElseStatement
&nbsp;&nbsp;&nbsp;&nbsp;`else`&nbsp;&nbsp;&nbsp;*[Statement](#Statement)*<sub>except *[IfStatement](#IfStatement)*</sub>

### LoopStatement
&nbsp;&nbsp;&nbsp;&nbsp;*[ForStatement](#ForStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[ForInStatement](#ForInStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[EachStatement](#EachStatement)*

### ForStatement
&nbsp;&nbsp;&nbsp;&nbsp;`for`&nbsp;&nbsp;&nbsp;*[ExpressionList](#ExpressionList)*<sub>optional</sub>&nbsp;&nbsp;&nbsp;`;`&nbsp;&nbsp;&nbsp;*[Expression](#Expression)*<sub>optional</sub>&nbsp;&nbsp;&nbsp;`;`&nbsp;&nbsp;&nbsp;*[ExpressionList](#ExpressionList)*<sub>optional</sub>&nbsp;&nbsp;&nbsp;`;`&nbsp;&nbsp;&nbsp;*[Statement](#Statement)*\
&nbsp;&nbsp;&nbsp;&nbsp;`for`&nbsp;&nbsp;&nbsp;*[Expression](#Expression)*<sub>optional</sub>&nbsp;&nbsp;&nbsp;*[Statement](#Statement)*

#### Example
```javascript
for var i = 0; i < 100; ++i {
    println(i)
}
// Prints all the whole numbers from 0 to 100.
```

### ExpressionList
&nbsp;&nbsp;&nbsp;&nbsp;*[Expression](#Expression)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[Expression](#Expression)*&nbsp;&nbsp;&nbsp;`,`&nbsp;&nbsp;&nbsp;*[ExpressionList](#ExpressionList)*

### ForInStatement
&nbsp;&nbsp;&nbsp;&nbsp;`for`&nbsp;&nbsp;&nbsp;*[Identifier](#Identifier)*&nbsp;&nbsp;&nbsp;`in`&nbsp;&nbsp;&nbsp;*[Expression](#Expression)*&nbsp;&nbsp;&nbsp;*[Statement](#Statement)*\
&nbsp;&nbsp;&nbsp;&nbsp;`for`&nbsp;&nbsp;&nbsp;*[Identifier](#Identifier)*&nbsp;&nbsp;&nbsp;`,`&nbsp;&nbsp;&nbsp;*[Identifier](#Identifier)*&nbsp;&nbsp;&nbsp;`in`&nbsp;&nbsp;&nbsp;*[Expression](#Expression)*&nbsp;&nbsp;&nbsp;*[Statement](#Statement)*

#### Example
```javascript
const people = List(Person){} // A list of Person structs. Assume Person has a field
                              // called name of type String.
/* Assume there is code to populate {people} here. */
for person in people          // Loop through all instances of Person in {people}.
    println(person.name)      // The type of the {person} variable is Person& and
                              // {person.name} is String&.

for i, person in people {     // {i} is the 0-based index variable incremented with
                              // each iteration.
    if i + 1 < people.length {
        println("#{person.name} #{people[i + 1].name}")
    } else {
        println(people[i].name)
    }
}
/* The statements above are desugared to: */
for var i = 0; i < people.length; ++i {
    const person = people[i] // {people[i]} is replaced with {people.items[i]} to
                             // avoid an index-out-of-bounds check.
    // ...do something with {person}
}
```

### EachStatement
&nbsp;&nbsp;&nbsp;&nbsp;`await`<sub>optional</sub>&nbsp;&nbsp;&nbsp;`each`&nbsp;&nbsp;&nbsp;*[CommaSeparatedListOfIdentifiers](#CommaSeparatedListOfIdentifiers)*&nbsp;&nbsp;&nbsp;`in`&nbsp;&nbsp;&nbsp;*[Expression](#Expression)*&nbsp;&nbsp;&nbsp;*[Statement](#Statement)*

```javascript
// A manual generator struct.
struct NumberGenerator {
    readonly start = 0
    const      end = 100
    fn next(this) {
      return (0, /* done = */ true) if this.start >= this.end
      const pos = this.start
      ++this.start
      return (pos, /* done = */ false)
    }
}
// Loop through generated numbers.
each number in NumberGenerator{ start = -100, end = 0 } {
    println(number)
}
// The loop is desugared to:
const generator = NumberGenerator{ start = -100, end = 0 }
for {
    const (number, done) = generator.next()
    break if done
    println(number)
}
```

### CommaSeparatedListOfIdentifiers
&nbsp;&nbsp;&nbsp;&nbsp;*[Identifier](#Identifier)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[Identifier](#Identifier)*&nbsp;&nbsp;&nbsp;`,`&nbsp;&nbsp;&nbsp;*[CommaSeparatedListOfIdentifiers](#CommaSeparatedListOfIdentifiers)*

### SwitchStatement
&nbsp;&nbsp;&nbsp;&nbsp;`switch`&nbsp;&nbsp;&nbsp;*[Expression](#Expression)*<sub>optional</sub>&nbsp;&nbsp;&nbsp;`{`&nbsp;&nbsp;&nbsp;*[CaseStatements](#CaseStatements)*<sub>optional</sub>&nbsp;&nbsp;&nbsp;`}`

### CaseStatements
&nbsp;&nbsp;&nbsp;&nbsp;*[CaseStatement](#CaseStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[CaseStatement](#CaseStatement)*&nbsp;&nbsp;&nbsp;*[CaseStatements](#CaseStatements)*

### Tokens
&nbsp;&nbsp;&nbsp;&nbsp;*[Unknown](#Unknown)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[EndOfFile](#EndOfFile)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[Space](#Space)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[NewLine](#NewLine)*

### Space
&nbsp;&nbsp;&nbsp;&nbsp;*SP*\
&nbsp;&nbsp;&nbsp;&nbsp;*SP* *[Space](#Space)*

### NewLine
&nbsp;&nbsp;&nbsp;&nbsp;*[Space](#Space)*<sub>optional</sub> *NL* *[NewLine](#NewLine)*<sub>optional</sub>