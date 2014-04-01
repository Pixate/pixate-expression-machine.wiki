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

// Ema - short form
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

This is block of JSON and the byte-code that generates it.

```
// JSON - from http://json.org/example.html
{
  "menu": {
    "id": "file",
    "value": "File",
    "popup": {
      "menuitem": [
        {"value": "New", "onclick": "CreateNewDoc()"},
        {"value": "Open", "onclick": "OpenDoc()"},
        {"value": "Close", "onclick": "CloseDoc()"}
      ]
    }
  }
}

// Ema - long form
push('menu', 'id', 'file', 'value', 'File', 'popup', 'menuitem', 'value', 'New', 'onclick', 'CreateNewDoc()')
createObject(2)
push('value', 'Open', 'onclick', 'OpenDoc()')
createObject(2)
push('value', 'Close', 'onclick', 'CloseDoc()')
createObject(2)
createArray(3)
createObject(1)
createObject(3)
createObject(1)

// Ema - short form
push('menu', 'id', 'file', 'value', 'File', 'popup', 'menuitem', 'value', 'New', 'onclick', 'CreateNewDoc()')
]}(2)
push('value', 'Open', 'onclick', 'OpenDoc()')
]}(2)
push('value', 'Close', 'onclick', 'CloseDoc()')
]}(2)
](3)
]}(1)
]}(3)
]}(1)
```
