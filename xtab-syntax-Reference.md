### Program
&nbsp;&nbsp;&nbsp;&nbsp;*[ProgramStatements](#ProgramStatements)*

### ProgramStatements
&nbsp;&nbsp;&nbsp;&nbsp;*[ProgramStatement](#ProgramStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[ProgramStatement](#ProgramStatement)* *[ProgramStatements](#ProgramStatements)*

### ProgramStatement
&nbsp;&nbsp;&nbsp;&nbsp;*[FolderStatement](#FolderStatement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[FileStatement](#FileStatement)*

A valid **xtab** program is a non-empty collection of `.xtab` files and folders with exactly one top-level file named `main.xtab`. Each file or folder creates a namespace and all declarations in a file or folder are accessed through a path containing such a file or folder. The `main.xtab` file is the program's entry point.

### FolderStatement
&nbsp;&nbsp;&nbsp;&nbsp;*[ProgramStatements](#ProgramStatements)*

### FileStatement
&nbsp;&nbsp;&nbsp;&nbsp;*[StatementList](#StatementList)*<sub>optional</sub>

### StatementList
&nbsp;&nbsp;&nbsp;&nbsp;*[Statement](#Statement)*\
&nbsp;&nbsp;&nbsp;&nbsp;*[Statement](#Statement)* *[StatementList](#StatementList)*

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
&nbsp;&nbsp;&nbsp;&nbsp;{ }\
&nbsp;&nbsp;&nbsp;&nbsp;{ *[StatementList](#StatementList)* }

