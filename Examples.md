A 'min' function that returns the smaller of two numbers:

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
  push({ getSymbol('a') })
  push({ getSymbol('b') })
  ifelse
}

// Ema - short form
asmfunc(a,b) {
  ^a ^b lt
  { ^a } { ^b } ifelse
}
```

A slightly more complex function:

```
// EM
func exponentialInOut(t) {
  if (t == 0.0 || t == 1.0) {
    t;
  }
  elsif (t < 0.5) {
    0.5 * pow(2, (20 * t) - 10);
  }
  else {
    -0.5 * pow(2, (-20 * t) + 10) + 1;
  }
}

// Ema - long form
asmfunc exponentialInOut(t) {
  getSymbol('t')
  push(0)
  eq
  getSymbol('t')
  push(1)
  eq
  or
  push({ getSymbol('t') })
  push({
    getSymbol('t')
    push(0.5)
    lt
    push({
      push(0.5)
      push(2)
      push(20)
      getSymbol('t')
      mul
      push(10)
      sub
      invoke('pow', 2)
      mul
    })
    push({
      push(-0.5)
      push(2)
      push(-20)
      getSymbol('t')
      mul
      push(10)
      add
      invoke('pow', 2)
      mul
      push(1)
      add
    })
    ifelse
  })
  ifelse
}

// Ema - short form
asmfunc exponentialInOut(t) {
    ^t 0 eq
    ^t 1 eq
    or
    { ^t }
    {
      ^t 0.5 lt
      { 0.5 2 20 ^t mul 10 sub >pow(2) mul }
      { -0.5 2 -20 ^t mul 10 add >pow(2) mul 1 add }
      ifelse
    }
    ifelse
}
```