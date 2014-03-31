This section describes the instructions available to the execution environment. Each instruction shows stack diagrams representing the expected state of the stack before and after the instruction executes. The items to the left of the instruction show the stack before the instruction executes. The instruction itself is shown in bold. The state of the stack after the instruction executes is to the right of the instruction.

A stack diagram shows the expected type of the items on the stack. The current set of types are: boolean, string, double, object, array, function, and block. If an item may be of any type, the keyword ‘any’ will be used.

Occasionally, it is unknown what the resulting stack will look like after executing an instruction. Currently, this only occurs when executing functions. Values on the “after” stack diagram will be enclosed in square brackets, ‘[‘ and ‘], to indicate that these values may or may not exist after the instruction executes. To find out the exact state after a function call, you will need to refer to the function’s description.

If a “before” stack diagram contains an en-dash, that indicates that no items will be removed from the stack when the instruction executes. If an “after” stack diagram contains an en-dash, that indicates no entries will be added to the stack when the instruction executes.

If an instruction can include configuration data, that is shown in parenthesis following but touching the instruction name. A comma-delimited list of one or more types appears in the parenthesis.

# break

This is a no-op. It simply logs "break!". Future versions of Expresssion Machine may stop processing when this is encountered.

# createArray

*mark* *elem1* *elem2* *...* *elemN* **createArray** *array*

# createArray(count)

*elem1* *elem2* *...* *elemN* *uint* **createArray** *array*

# getElement

*uint* *array* **getElement** *any*

# getElement(index)

*array* **getElement(**_index_**)** *any*

# createObject

# createObject(count)

# getProperty

# getProperty(name)

# apply

# apply(name)

# invoke

# invoke(count)

# invoke(name)

# invoke(name, count)

# execute

# pop

# push(value-type)

# global

# swap

# dup

# getSymbol

# getSymbol(name)

# setSymbol

# setSymbol(name)

# add

# sub

# mul

# div

# neg

# and

# or

# not

# lt

# le

# eq

# ne

# ge

# gt

# if

# ifelse
