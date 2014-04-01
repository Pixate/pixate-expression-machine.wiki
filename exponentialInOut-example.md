A slightly more complex function

# EM

```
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
```

# Ema - long form

```
asmfunc exponentialInOut(t) {
  getSymbol('t')
  push(0)
  eq
  getSymbol('t')
  push(1)
  eq
  or
  push(
    { getSymbol('t') },
    {
      getSymbol('t')
      push(0.5)
      lt
      push(
        {
          push(0.5, 2, 20)
          getSymbol('t')
          mul
          push(10)
          sub
          invoke('pow', 2)
          mul
        },
        {
          push(-0.5, 2, -20)
          getSymbol('t')
          mul
          push(10)
          add
          invoke('pow', 2)
          mul
          push(1)
          add
        }
      )
      ifelse
    }
  )
  ifelse
}
```

# Ema - short form

```
asmfunc exponentialInOut(t) {
  ^t 0 eq
  ^t 1 eq
  or
  push(
    { ^t },
    {
      ^t 0.5 lt
      push(
        { push(0.5, 2, 20) ^t mul 10 sub >pow(2) mul },
        { push(-0.5, 2, -20) ^t mul 10 add >pow(2) mul 1 add }
      )
      ifelse
    }
  )
  ifelse
}
```

# Ema - short form 2

```
asmfunc exponentialInOut(t) {
  if (^t 0 eq ^t 1 eq or) {
    ^t
  }
  else {
    if (^t 0.5 lt) {
      push(0.5, 2, 20) ^t mul 10 sub >pow(2) mul
    }
    else {
      push(-0.5, 2, -20) ^t mul 10 add >pow(2) mul 1 add
    }
  }
}
```