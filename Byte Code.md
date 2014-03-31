This section describes the instructions available to the execution environment. Each instruction shows stack diagrams representing the expected state of the stack before and after the instruction executes. The items to the left of the instruction show the stack before the instruction executes. The instruction itself is shown in bold. The state of the stack after the instruction executes is to the right of the instruction.

A stack diagram shows the expected type of the items on the stack. The current set of types are: boolean, string, double, object, array, function, and block. If an item may be of any type, the keyword ‘any’ will be used.

Occasionally, it is unknown what the resulting stack will look like after executing an instruction. Currently, this only occurs when executing functions. Values on the “after” stack diagram will be enclosed in square brackets, ‘[‘ and ‘], to indicate that these values may or may not exist after the instruction executes. To find out the exact state after a function call, you will need to refer to the function’s description.

If a “before” stack diagram contains an en-dash, that indicates that no items will be removed from the stack when the instruction executes. If an “after” stack diagram contains an en-dash, that indicates no entries will be added to the stack when the instruction executes.

If an instruction can include configuration data, that is shown in parenthesis following but touching the instruction name. A comma-delimited list of one or more types appears in the parenthesis.

# break

This is a no-op. It simply logs "break!". Future versions of Expresssion Machine may stop processing when this is encountered.


# createArray

_mark_ _elem1_ _elem2_ _..._ _elemN_ **createArray** _array_


# createArray(count)

_elem1_ _elem2_ _..._ _elemN_ **createArray(**_size_**)** _array_


# getElement

_array_ _uint_ **getElement** _any_


# getElement(index)

_array_ **getElement(**_index_**)** _any_


# createObject

_mark_ _key1_ _value1_ _key2_ _value2_ _..._ _keyN_ _valueN_ **createObject** _object_


# createObject(count)

_key1_ _value1_ _key2_ _value2_ _..._ _keyN_ _valueN_ **createObject(**_size_**)** _object_


# getProperty

_object_ _string_ **getProperty** _any_


# getProperty(name)

_object_ **getProperty(**_name_**)** _any_


# apply

_array_ _object_ _function_ **apply** _result_


# apply(name)

_array_ _function_ **apply(**_name_**)** _result_


# invoke

_mark_ _arg1_ _arg2_ _..._ _argN_ _object_ _function_ **invoke** _result_


# invoke(count)

_arg1_ _arg2_ _..._ _argN_ _object_ _function_ **invoke(**_argCount_**)** _result_


# invoke(name)

_mark_ _arg1_ _arg2_ _..._ _argN_ **invoke(**_name_**)** _result_


# invoke(name, count)

_arg1_ _arg2_ _..._ _argN_ **invoke(**_name_, _count_**)** _result_


# execute

_block_ **exec** _result_


# pop

_any_ **pop** _—_


# push(value-type)

_—_ **push(**_any_**)** _any_


# global

_—_ **global** _object_


# swap

_any1_ _any2_ **swap** _any2_ _any1_


# dup

_any_ **dup** _any_ _any_


# getSymbol

_string_ **getSymbol** _any_


# getSymbol(name)

_—_ **getSymbol(**_name_**)** _any_


# setSymbol

_string_ _any_ **setSymbol** _—_


# setSymbol(name)

_any_ **setSymbol(**_name_**)** _—_


# add

_double1_ _double2_ **add** _double_


# sub

_double1_ _double2_ **sub** _double_


# mul

_double1_ _double2_ **mul** _double_


# div

_double1_ _double2_ **div** _double_


# neg

_double_ **neg** _double_


# and

_boolean1_ _boolean2_ **and** _boolean_

# or

_boolean1_ _boolean2_ **or** _boolean_


# not

_boolean_ **not** _boolean_


# lt

_double1_ _double2_ **lt** _boolean_


# le

_double1_ _double2_ **le** _boolean_


# eq

_double1_ _double2_ **eq** _boolean_


# ne

_double1_ _double2_ **ne** _boolean_


# ge

_double1_ _double2_ **ge** _boolean_


# gt

_double1_ _double2_ **gt** _boolean_


# if

_boolean_ _block_ **if** _result_


# ifelse

_boolean_ _true-block_ _false-block_ **ifelse** _result_
