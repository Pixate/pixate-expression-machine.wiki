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

_uint_ _array_ **getElement** _any_


# getElement(index)

_array_ **getElement(**_index_**)** _any_


# createObject

_mark_ _key1_ _value1_ _key2_ _value2_ _keyN_ _valueN_ **createObject** _object_


# createObject(count)

_key1_ _value1_ _key2_ _value2_ _keyN_ _valueN_ **createObject(**_size_**)** _object_


# getProperty

_string_ _object_ **getProperty** _any_


# getProperty(name)

_object_ **getProperty(**_name_**)** _any_


# apply

_function_ _object_ _array_ **apply** _result_


# apply(name)

_function_ _array_ **apply(**_name_**)** _result_


# invoke

_function_ _object_ _mark_ _arg1_ _arg2_ _argN_ **invoke** _result_


# invoke(count)

_function_ _object_ _arg1_ _arg2_ _argN_ **invoke(**_argCount_**)** _result_


# invoke(name)

_mark_ _arg1_ _arg2_ _argN_ **invoke(**_name_**)** _result_


# invoke(name, count)

_arg1_ _arg2_ _argN_ **invoke(**_name_, _count_**)** _result_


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
