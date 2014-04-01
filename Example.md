```
// EM
func min(a, b) {
  (a < b) ? a : b;
}

// Ema - long form
asmfunc min(a,b) {
    getSymbol('a')
    getSymbol('b')
    lt
    push({ ^'a' })
    push({ ^'b' })
    ifelse
}

// Ema - short form
asmfunc(a,b) {
    ^a ^b lt
    { ^a } { ^b } ifelse
}
```