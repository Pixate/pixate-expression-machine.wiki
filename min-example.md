A 'min' function that returns the smaller of two numbers

# EM

```
func min(a, b) {
  (a < b) ? a : b;
}
```

# Ema - long form

```
asmfunc min(a,b) {
  getSymbol('a')
  getSymbol('b')
  lt
  push({ getSymbol('a') })
  push({ getSymbol('b') })
  ifelse
}
```

# Ema - short form
```
asmfunc(a,b) {
  ^a ^b lt
  { ^a } { ^b } ifelse
}
```