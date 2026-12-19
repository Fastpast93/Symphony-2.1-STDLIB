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

If you are calling a variadic function, set bp to current sp then push values. Pass the number of arguments in `any` or `extras`.
Push values relative to the base pointer.

If writing a variadic function, load from bp-4 and so on until number of arguments is collected.
This can also be used if you need to pass more data than registers can provide.

## Supported data types
### Strings
Null terminated ASCII. Supported control codes are `\n`, `\t`, `\r`. and `\b`.

### Char
Single byte ASCII characters. Control codes not supported.

### Static array
Static array with any of the above.
