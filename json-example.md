This is block of JSON and the byte-code that generates it

# JSON - from http://json.org/example.html

```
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
```

# Ema - long form

```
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
```

# Ema - short form

```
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
