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
| `Float`       | 4              | 32 bit IEEE-754 single precision floating point number.|
| `Double`      | 8              | 64 bit IEEE-754 double precision floating point number.|
| `Floatx4`     | 16             | 128 bit vector of 4 packed `Float`s.                   |
| `Doublex2`    | 16             |                                                        |
| `UInt8x16`    | 16             |                                                        |
| `UInt16x8`    | 16             |                                                        |
| `UInt32x4`    | 16             |                                                        |
| `UInt64x2`    | 16             |                                                        |
| `Int8x16`     | 16             |                                                        |
| `Int16x8`     | 16             |                                                        |
| `Int32x4`     | 16             |                                                        |
| `Int64x2`     | 16             |                                                        |
| `Floatx8`     | 32             | 256 bit vector of 8 packed `Float`s.                   |
| `Doublex4`    | 32             |                                                        |
| `UInt8x32`    | 32             |                                                        |
| `UInt16x16`   | 32             |                                                        |
| `UInt32x8`    | 32             |                                                        |
| `UInt64x4`    | 32             |                                                        |
| `Int8x32`     | 32             |                                                        |
| `Int16x16`    | 32             |                                                        |
| `Int32x8`     | 32             |                                                        |
| `Int64x4`     | 32             |                                                        |

The following table lists all the derived **xtab** types (`T`, `U` and `V` are placeholders for types [either builtin or user-defined]):

| Type          | Size (bytes)   | Notes                                                  |
| ------------- | -------------: | ------------------------------------------------------ |
| (T<sub>1</sub>, …, U<sub>i</sub>, …, V<sub>n</sub>)     | Variable       | A tuple of `n` items.|
| `[n × T]`     | Variable       | An array of `n` items of `T`s.                         |
| `T[n]`        | Variable       | A fixed-size array of `n` items of `T`s.               |
| `T*`          | 8              | A pointer to an instance of `T`.                       |
| `T&`          | 8              | A reference to an instance of `T`.                     |

The following table lists the operations supported for builtin types implemented in **xtab**:

| Type          | Operations                                                  | Notes                             |
| ------------- | ----------------------------------------------------------- | --------------------------------- |
| `Void`        | `=`                                                         |                                   |
| Integers      | `=`, `<`, `>`, `<=`, `>=`, `\|`, `^`, `&`, `rotate`, `swap` |                                   |
| `Float`       | `=`, `<`, `>`, `<=`, `>=`, `\|`, `^`, `&`                   |                                   |
| `Double`      | `=`, `<`, `>`, `<=`, `>=`, `\|`, `^`, `&`                   |                                   |
| `Floatx4`     | `=`, `<`, `>`, `<=`, `>=`, `\|`, `^`, `&`                   |                                   |
| `Doublex2`    |                                                        |
| `UInt8x16`    |                                                        |
| `UInt16x8`    |                                                        |
| `UInt32x4`    |                                                        |
| `UInt64x2`    |                                                        |
| `Int8x16`     |                                                        |
| `Int16x8`     |                                                        |
| `Int32x4`     |                                                        |
| `Int64x2`     |                                                        |
| `Floatx8`     | 256 bit vector of 8 packed `Float`s.                   |
| `Doublex4`    |                                                        |
| `UInt8x32`    |                                                        |
| `UInt16x16`   |                                                        |
| `UInt32x8`    |                                                        |
| `UInt64x4`    |                                                        |
| `Int8x32`     |                                                        |
| `Int16x16`    |                                                        |
| `Int32x8`     |                                                        |
| `Int64x4`     |                                                        |