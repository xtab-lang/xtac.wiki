This reference describes **xtab**'s syntax expanded with information on how `xtac`'s parser constructs the syntax tree.

### Program
&nbsp;&nbsp;&nbsp;&nbsp;*[ProgramStatements](#ProgramStatements)*

### ProgramStatements
&nbsp;&nbsp;&nbsp;&nbsp;*[ProgramStatement](#ProgramStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[ProgramStatement](#ProgramStatement)* *[ProgramStatements](#ProgramStatements)*

### ProgramStatement
&nbsp;&nbsp;&nbsp;&nbsp;*[FolderStatement](#FolderStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[FileStatement](#FileStatement)*

A valid **xtab** program is a non-empty collection of `.xtab` files and folders with exactly one top-level file named `main.xtab`. Each file or folder creates a namespace and all declarations in a file or folder are accessed through a path containing the name of such a file or folder. The `main.xtab` file is the program's entry point.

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

Unlike other languages with roots in the C programming language, an **xtab** [statement](#Statement) must *never* be terminated with a **;** (semicolon). It is an ~offence~ error to use this ~iniquitous and revolting~ character anywhere (except where it is explicitly required e.g. the [ForStatement](#ForStatement)).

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
&nbsp;&nbsp;&nbsp;&nbsp;{ &nbsp; }\
&nbsp;&nbsp;&nbsp;&nbsp;{ *[StatementList](#StatementList)* }

### IfStatement
&nbsp;&nbsp;&nbsp;&nbsp;if *[Expression](#Expression)*<sub>optional</sub> *[Statement](#Statement)* *[ElseStatementList](#ElseStatementList)*<sub>optional</sub> *[LastElseStatement](#LastElseStatement)*<sub>optional</sub>

### ElseStatementList
&nbsp;&nbsp;&nbsp;&nbsp;else *[IfStatement](#IfStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;else *[IfStatement](#IfStatement)* *[ElseStatementList](#ElseStatementList)*

### LastElseStatement
&nbsp;&nbsp;&nbsp;&nbsp;else *[Statement](#Statement)*<sub>except *[IfStatement](#IfStatement)*</sub>

