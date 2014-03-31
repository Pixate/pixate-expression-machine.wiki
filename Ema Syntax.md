```
// level 0

statements
    :   statements statement
    |   statement
    ;

// level 1

statement
    :   function-declaration
    |   instruction
    ;

// level 2

function-declaration
    :   'asmfunc' name '(' parameters ')' block
    |   'asmfunc' name '(' ')' block
    ;

instruction
    :   apply-instruction
    |   apply-shortcut
    |   'exec'
    |   invoke-instruction
    |   invoke-shortcut
    |   get-element-instruction
    |   get-property-instruction
    |   get-property-shortcut
    |   get-symbol-instruction
    |   get-symbol-shortcut
    |   set-symbol-instruction
    |   set-symbol-shortcut
    |   push-instruction
    |   push-shortcut
    |   'dup'
    |   'swap'
    |   'add'
    |   'sub'
    |   'mul'
    |   'div'
    |   'and'
    |   'or'
    |   'not'
    |   'lt'
    |   'le'
    |   'eq'
    |   'ne'
    |   'ge'
    |   'gt'
    |   if-instruction
    |   'ifelse'
    |   create-array-instruction
    |   create-object-instruction
    |   block
    ;

// level 3

name
    :   IDENTIFIER
    |   STRING
    ;

parameters
    :   parameters ',' parameter
    |   parameter
    ;

block
    :   '{' instruction '}'
    |   '{' '}'
    ;

apply-instruction
    :   'apply'
    |   'apply' '(' name ')'
    ;

apply-shortcut
    :   '<'
    |   '<' name
    ;

invoke-instruction
    :   'invoke'
    |   'invoke' '(' name ')'
    |   'invoke' '(' INTEGER ')'
    |   'invoke' '(' name ',' INTEGER ')'
    ;

invoke-shortcut
    :   '>'
    |   '>' name
    |   '>' '(' INTEGER ')'
    |   '>' name '(' INTEGER ')'
    ;

get-element-instruction
    :   'getElement'
    |   'getElement' '(' INTEGER ')'
    ;

get-property-instruction
    :   'getProperty'
    |   'getProperty' '(' name ')'
    ;

get-property-shortcut
    :   '.'
    |   '.' name
    ;

get-symbol-instruction
    :   'getSymbol'
    |   'getSymbol' '(' name ')'
    ;

get-symbol-shortcut
    :   '^'
    |   '^' name
    ;

set-symbol-instruction
    :   'setSymbol'
    |   'setSymbol' '(' name ')'
    ;

set-symbol-shortcut
    :   '^='
    |   '^=' name
    ;

push-instruction
    :   'push'
    |   'push' '(' push-shortcut ')'
    ;

push-shortcut
    :   'true'
    |   'false'
    |   STRING
    |   NUMBER
    |   'null'
    |   'undefined'
    |   MARK
    |   '['
    |   '{['
    |   'global'
    ;

// level 4

parameter
    :   IDENTIFIER
    |   IDENTIFIER '=' simple-type
    ;

if-instruction
    :   'if' '(' instructions ')' block
    |   'if' '(' instructions ')' block 'else' block
    |   'if'
    ;

create-array-instruction
    :   'createArray'
    |   ']'
    |   'createArray' '(' INTEGER ')'
    |   ']' '(' INTEGER ')'
    ;

create-object-instruction
    :   'createObject'
    |   ']}'
    |   'createObject' '(' INTEGER ')'
    |   ']}' '(' INTEGER ')'
    ;

// level 5

simple-type
    :   NUMBER
    |   'true'
    |   'false'
    |   STRING
    |   'null'
    |   'undefined'
    ;

instructions
    :   instructions instruction
    |   instruction
    ;

```