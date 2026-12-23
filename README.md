> [!IMPORTANT]
> - Further development should be on Symphony 2.2, an improved version of 2.1 (repository: https://github.com/Fastpast93/Symphony-2.2)

# Symphony-2.1-STDLIB
The standard library for Symphony 2.1 and later versions.

# Standard/Convention
## Calling Convention (subroutines and functions standard)
Registers are callee saved.
| Register      | Argument use  | Return use   | Section name | x86 equivalant |
| ---           | ---           | ---          | ---          | ---            |
| r1,r3,r4      | non ptr       | any          | non ptr      | rax, rbx, rcx  |
| r2            | don't use     | exit code    | exit code    | none           |
| r5,r6,r7      | ptr           | unused/any   | ptr          | rsi,rdi,none   |
| r8-r12        | any           | unused/any   | extras       | r8d-r12d       |

If you are calling a variadic function, set `bp` to current `sp` then push values. Pass the number of arguments in `any` or `extras`.
Push values relative to the base pointer.

If writing a variadic function, load from `bp`-4 and so on until number of arguments is collected.
This can also be used if you need to pass more data than registers can provide.

## Exit codes
| Decimal value | Hex value | Type |
| ---           | ---       | ---  |
| 0             | 0x0       | Success |
| 1             | 0x1       | Warning |
| -1            | 0xFFFFFFFF| OverflowError |
| -2            | 0xFFFFFFFE| ArgumentError |
I'll likely add more in the future.

## Supported data types
### Strings
Null terminated ASCII. Supported control codes are `\n`, `\t`, `\r`. and `\b`.

### Char
Single byte ASCII characters. Control codes not supported.

### Non-null terminated strings
These can be added though are not a big focus. `strlenop` mnemonic is especially made for this, taking a destination register, a string label, and a label right after the string. However, it is broken in all versions of turing complete. Instead, perform `lea reg, [str_end]` then `sub reg, str_start`.

### Static array
Static array with any of the above. Each item must be the same size, or have another array that stores the size of items at the same index.
