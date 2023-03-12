# Expressions
Expressions are enclosed in `${` and `}`. Expressions can contained variables, literals or the `?:` operator.
Expressions are divided into 'blocks' that are than joined together.

## Variables
Variables in expressions are expanded. For example if you have variable `name` defined as `main`, `${name}` will expand to `main`.
Single variable is single block. Variable names can contain almost any character, the first character should be a letter or `_` and
the following characters can be alphanumeric. You should not use any other characters in the names of variables because when new features
are added, the characters may get other meaning.

### Internal variables
- `_<OS>`: variable defined based on the os, possible variables:
    - `_LINUX`
    - `_WINDOWS`
    - `_MACOS`
    - `_FREEBSD`
- `_`: always not defined

### naming conventions:
- normal variables use the snake case: `variable_name`
- variables that should not be edited from the CLI start with underscore: `_variable_name`
- all internal variables will be uppercase snake case: `_VARIABLE_NAME`
    - defining existing internal variables in `makemake.json` will have no effect as they will be overwriten
    - internal variables can be define from the CLI to load specific version of the template (e.g.: `-D_WINDOWS` to load the windows version even on other os)

## Literals
Literals are enclosed in the `'` and `'` characters. They expand into the literal string. For example `${'name'}` will expand to `name`.
In literals you can escape literals with `\`. For example `${'\''}` will expand to `'`. Possible escape sequences are:
- `\n`: newline
- `\r`: carrige return
- `\t`: tabulator
- `\\`: the `\` character
- `\'`: the `'` character

You can escape almost any character and it will escape to that character, but you should use only the above because in the future
more escape sequences may be added.

## The ?: operator
The `?:` operator is evaluated last - all blocks are joined before. It is used as: `${q ? t : f}` where `q`, `t` and `f` are any
combinations of variables or literals. If any of the expressions are empty (e.g.: `${name ? ' ' name : }`) it is as if that expression
was undefined variable - its expansion is empty string. If the length of valuated `q` is not zero the `t` is inserted, otherwise `f` is
inserted. You can use multiple `?:` operators in single expression. They interpreted as follows: `:` belongs to the last `?` without a `:`.
So if makemake would support brackets `${e1 ? e2 ? e3 : e4 : e5 ? e6 : e7}` would be interpreted as `${e1 ? (e2 ? e3 : e4) : (e5 ? e6 : e7)}`.

## The joining by example
- `name` is `main` and `ext` is `.exe` => `${name ext}` evaluates to `main.exe`
- `name` is `main` => `${name '.exe'}` evaluates to `main.exe`

# makemake.json
`makemake.json` is a configuration file for a template. It must be at the root of the template. If `makemake.json` is not present
the template is just copied. Everything in `makemake.json` is optional. Example of a `makemake.json`:
```json
{
    "$schema": "https://raw.githubusercontent.com/BonnyAD9/makemake-rs/master/useful_stuff/json-schema/makemake-schema.json",
    "files": {
        "makemake.json": "Ignore",
        "README.md": "Ignore",
        "RM.md": {
            "action": "Make",
            "name": "${rm ? 'README.md' : }"
        },
        "main.c": {
            "action": "Make",
            "name": "${mname ? mname : 'main'}.c"
        },
        "Makefile": "Make",
        ".vscode/launch.json": "Make"
    },
    "vars": {
        "cc": "cc",
        "dflags": "-g -Wall -std=c17 -fsanitize=address",
        "rflags": "-std=c17 -DNDEBUG -O3"
    }
}
```

## schema
Optional field that allows your editor to validate the file.

## files
Dictionary of files and their properties. The key is filename relative to the template root and the value may be eaither action (enum value)
or object with more information. The action may be one of the follwing values:
- `Copy`: copy the file
- `Ignore`: don't create the file
- `Make`: expand variables in the file

If the value is object it can have any or none of the folowing fields:
- `action`: the same action enum as above
- `name`: how the file will be named (without path), can contain expressions
    - if the name is empty or the expressions expand to empty string, the file is ignored

## vars
Dictionary of variable names and their values. The values (and names) cannot contain expressions.

# Examples
You can see [BonnyAD9/makemake-templates](https://github.com/BonnyAD9/makemake-templates).