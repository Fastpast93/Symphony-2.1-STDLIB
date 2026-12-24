# Symphony-2.1-STDLIB
The standard library for Symphony 2.1 and later versions.

> [!NOTE]
> Libraries are currently a work in progress. These are the current libraries being worked on.
> 
## string
`strlen`
## math
`pow`
`factorial`
## mem
`copy`
`cmp`
`malloc`
## io
`print`
`printChar`

# Standard/Convention
## Calling Convention (subroutines and functions standard)
Registers are callee saved.
| Register      | Argument use  | Return use    | Section name | x86 equivalant |
| ---           | ---           | ---           | ---          | ---            |
| r1,r2,r3,r4   | non ptr       | any           | non ptr      | eax-edx        |
| r5,r6,r7      | ptr           | unused/any    | ptr          | esi,edi,none   |
| r8-r12        | any           | unused/any    | extras       | r8d-r12d       |
| bp-sp         | place on stack| place on stack| Stack ptrs   | ebp,esp        |
| flags         | don't use     | invalid       | flags        | eflags         |

If you are calling a variadic function, set `bp` to current `sp` then push values. Pass the number of arguments in `any` or `extras`.
Push values relative to the base pointer.

If writing a variadic function, save `bp`, load from `bp`-4 and so on until number of arguments is collected. Then, set `bp` to `sp` for remainder of function. Finally, return old `bp` value in `bp`.
This can also be used if you need to pass more data than registers can provide.

## Exit codes
Please note that the decimal values of these exit codes are in 16 bit two's complement. This removes the need to load exit codes from memory, which the old convention used.
| Decimal value | Hex value | Type |
| ---           | ---       | ---  |
| 0             | 0x0       | Success |
| 1             | 0x1       | Warning |
| -1            | 0xFFFF| OverflowError |
| -2            | 0xFFFE| ArgumentError |

More will be added as needed.
Each library will have an exposed variable `ExitCode` that you can read from. 
(Originally, `r2` returned an exit code. But I have realized using that register for arguments and returns is far more intuitive. Whereas reserving just 4 bytes per library to store and error code

## Supported data types
### Strings
Null terminated ASCII. Supported control codes are `\n`, `\t`, `\r`. and `\b`.

### Char
Single byte ASCII characters. Control codes not supported.

### Non-null terminated strings
These can be added though are not a big focus. `strlenop` mnemonic is especially made for this, taking a destination register, a string label, and a label right after the string. However, it is broken in all versions of turing complete. Instead, perform `lea reg, [str_end]` then `sub reg, str_start`.

### Static array
Static array with any of the above. Each item must be the same size, or have another array that stores the size of items at the same index.
