# simpc - Simple C Compiler

A simple compiler for a tiny imperative language, written in C.

## Language Overview

The language supports:
- Variable declarations with `let`
- Control flow: `if`/`elif`/`else`, `while` loops
- Arithmetic expressions: `+`, `-`, `*`, `/`
- Integer literals and identifiers
- `exit` statements to return values

### Grammar

```
[Prog] -> [stmt*]

[stmt] -> { [exit]
          { [let]
          { [scope]
          { [if]
          { [while]
          { [assign]

[assign] -> [ident] = [expr]

[while] -> while ([expr]) {[scope]}

[if] -> if ([expr]) {[scope]} [[if_pred] | ε]

[if_pred] -> { [elif*]
             { [else]

[elif] -> elif ([expr]) {[scope]}

[else] -> else {[scope]}

[scope] -> [stmt*]

[let] -> let [ident] = [expr]

[exit] -> exit [expr]

[expr] -> { [bin_op]
          { [term]

[bin_op] -> { [expr] + [expr]
            { [expr] - [expr]
            { [expr] * [expr]
            { [expr] / [expr]

[term] -> { [int_lit]
          { [ident]
          { [paren]

[int_lit] -> integer literal

[ident] -> identifier

[paren] -> ( [expr] )
```

## Example Program

```sm
let a = 67;

if (a) {
    exit(a);
} else {
    exit(a + 2);
}
```

## Building

```bash
make build
```

This compiles the compiler to `./build/simpc`.

## Running

```bash
make run
```

Or run the compiler directly:

```bash
./build/simpc < test/test.sm
```

## Testing

Test files are in the `test/` directory:
- `test.sm` - basic if/else test
- `test_failed.sm` - expected failure cases

Run tests manually:

```bash
./build/simpc < test/test.sm
echo $?  # prints exit code
```

## Cleaning

```bash
make clean
```

## Project Structure

```
.
├── Makefile
├── README.md
├── src/
│   ├── main.c          # Entry point
│   ├── tokenizer.*     # Lexical analysis
│   ├── parser.*        # Syntax analysis
│   ├── generation.*    # Code generation
│   ├── arena.h         # Memory arena allocator
│   ├── array.*         # Dynamic array implementation
│   ├── hashmap.h       # Hash map implementation
│   ├── node.h          # AST node definitions
│   ├── run.h           # Runtime/execution
│   └── scope.h         # Symbol table/scope management
├── test/
│   ├── test.sm
│   └── test_failed.sm
└── build/              # Build output (gitignored)
```