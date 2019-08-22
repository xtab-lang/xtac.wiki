The following table lists all the fixed-size builtin types implemented in **xtab** (one byte has 8 bits):

| Type          | Size (bytes)   | Notes                                                  |
| ------------- | -------------: | ------------------------------------------------------ |
| `Void`        | 0              |                                                        |
| `UInt8`       | 1              |                                                        |
| `Byte`        | 1              | Lowered to UInt8.                                      |
| `Bool`        | 1              | Unsigned. Lowered to UInt8.                            |
| `UInt16`      | 2              |                                                        |
| `WChar`       | 2              | UTF-16. Unsigned. Lowered to UInt16.                   |
| `UInt32`      | 4              |                                                        |
| `UInt64`      | 8              |                                                        |
| `Int8`        | 1              |                                                        |
| `Char`        | 1              | UTF-8. Signed. Lowered to Int8.                        |
| `Int16`       | 2              |                                                        |
| `Int32`       | 4              |                                                        |
| `Int64`       | 8              |                                                        |
| `Float`       | 4              | 32-bit IEEE-754 single precision floating point number.|
| `Double`      | 8              | 64-bit IEEE-754 double precision floating point number.|
| `Floatx4`     | 16             | 128-bit vector of 4 packed `Float`s.                   |
| `Doublex2`    | 16             | 128-bit vector of 2 packed `Double`s.                  |
| `UInt8x16`    | 16             | 128-bit vector of 16 packed `UInt8`s.                  |
| `UInt16x8`    | 16             | 128-bit vector of 8 packed `UInt16`s.                  |
| `UInt32x4`    | 16             | 128-bit vector of 4 packed `UInt32`s.                  |
| `UInt64x2`    | 16             | 128-bit vector of 2 packed `UInt64`s.                  |
| `Int8x16`     | 16             | 128-bit vector of 16 packed `Int8`s.                   |
| `Int16x8`     | 16             | 128-bit vector of 8 packed `Int16`s.                   |
| `Int32x4`     | 16             | 128-bit vector of 4 packed `Int32`s.                   |
| `Int64x2`     | 16             | 128-bit vector of 2 packed `Int64`s.                   |
| `Floatx8`     | 32             | 256-bit vector of 8 packed `Float`s.                   |
| `Doublex4`    | 32             | 256-bit vector of 4 packed `Double`s.                  |
| `UInt8x32`    | 32             | 256-bit vector of 32 packed `UInt8`s.                  |
| `UInt16x16`   | 32             | 256-bit vector of 16 packed `UInt16`s.                 |
| `UInt32x8`    | 32             | 256-bit vector of 8 packed `UInt32`s.                  |
| `UInt64x4`    | 32             | 256-bit vector of 4 packed `UInt64`s.                  |
| `Int8x32`     | 32             | 256-bit vector of 32 packed `Int8`s.                   |
| `Int16x16`    | 32             | 256-bit vector of 16 packed `Int16`s.                  |
| `Int32x8`     | 32             | 256-bit vector of 8 packed `Int32`s.                   |
| `Int64x4`     | 32             | 256-bit vector of 4 packed `Int64`s.                   |

The following table lists all the derived **xtab** types (`T`, `U` and `V` are placeholders for types [either builtin or user-defined]):

| Type          | Size (bytes)   | Notes                                                          |
| ------------- | -------------: | -------------------------------------------------------------- |
| (T<sub>1</sub>, …, U<sub>i</sub>, …, V<sub>n</sub>)     | Variable       | A tuple of `n` items.|
| `[n × T]`     | Variable       | A fixed-size array initialized with `n` instances of `T`s. `T` cannot be `T&`. |
| `T[n]`        | Variable       | A fixed-size array of `n` items of `T`s. `T` cannot be `T&`.                   |
| `T*`          | 8              | A pointer to an instance of `T`.  `T` cannot be `T&`.                          |
| `T&`          | 8              | A reference to an instance of `T`. `T` cannot be `T*`.                         |

The following table lists the operations supported for builtin types implemented in **xtab**:

| Type                 |`=`|`==`|`!=`|`<`|`>` |`<=`|`>=`|`\|`|`^` |`&` |`+` |`-` |`*` |`/` |`%` |`<<`|`>>`|`>>>`|                        
| -------------------- |-- | -- | -- |-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --  |
| `Void`               | ✓ | ✓  | ✓ |   |    |    |    |    |    |    |    |    |    |    |    |    |    |     |
| Integers             | ✓ | ✓  | ✓ | ✓ | ✓  | ✓ | ✓  | ✓  | ✓ | ✓  | ✓  | ✓ | ✓  | ✓  | ✓ | ✓  | ✓  | ✓   |
| Floating point       | ✓ | ✓  | ✓ | ✓ | ✓  | ✓ | ✓  | ✓  | ✓ | ✓  | ✓  | ✓ | ✓  | ✓  | ✘ | ✓  | ✘  | ✓   |
| Packed floating point| ✓ | ✓  | ✓ | ✓ | ✓  | ✓ | ✓  | ✓  | ✓ | ✓  | ✓  | ✓ | ✓  | ✓  | ✘ | ✓  | ✘  | ✓   |
| Packed integers      | ✓ |    |    |   |    |    |    |    |    |    |    |    |    |    |    |      |   |     |
