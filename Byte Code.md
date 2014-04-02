This section describes the instructions available in the execution environment—the stack machine. Each instruction shows stack diagram indicating how it effects the stack. The instruction includes a brief discussion of how it manipulates the values from the stack and how it generates new values on the stack.

A stack diagram shows the expected state of the stack before and after an instruction executes. The items to the left of the instruction show the stack before the instruction executes. The instruction itself is shown in bold in the middle. The state of the stack after the instruction executes is to the right of the instruction. In some cases, the stack before or after will be empty. That is represented with an em-dash, '—'.

Each item on the stack must be one of the following types: array, block, boolean, double, function, mark, null, object, string, and undefined. If an item may be of any type, the keyword ‘any’ will be used. Note that with some instructions, particularly function invocations, it is unknown what the resulting types are or how many values will be generated. For those cases, the keyword 'result' will be used. 'result' indicates zero or more 'any' values. To learn more about a function's affect on the stack, you will need to review the function's description.

If an instruction can include configuration data, that is shown in parenthesis following the instruction name. A comma-delimited list of one or more types appears in the parenthesis.

In some cases, it is more meaningful to use a description of a value instead of its actual type. The text describing the instructions will clarify those value types.

# break

This is a no-op. It simply logs "break!". Future versions of Expresssion Machine may stop processing when this is encountered.


# createArray

_mark_ _elem1_ _elem2_ _..._ _elemN_ **createArray** _array_

Create an new array from the elements on the stack. Each element can be of any type. Items are removed from the stack until a 'mark' is encountered. The mark is removed from the stack but is not included in the resulting array. The resulting array items appear in the order the items were on the stack, from deepest to shallowest in the stack.


# createArray(count)

_elem1_ _elem2_ _..._ _elemN_ **createArray(**_size_**)** _array_

Create an new array from the elements on the stack. Each element can be of any type. The instruction indicates how many items are removed from the stack. The resulting array items appear in the order the items were on the stack, from deepest to shallowest in the stack.


# getElement

_array_ _index_ **getElement** _any_

Return an element from the array at the specified index. The index must be a positive value. Out of range values return 'undefined'


# getElement(index)

_array_ **getElement(**_index_**)** _any_

Return an element from the array at the specified index. The index must be a positive value. Out of range values return 'udefined'


# createObject

_mark_ _key1_ _value1_ _key2_ _value2_ _..._ _keyN_ _valueN_ **createObject** _object_

Create a new object from the elements on the stack. Each key is a string value. Values my be of any type. Key value pairs are removed from the stack until a 'mark' is encountered. The mark is removed from the stack but is not included in the resulting object. Note that properites on objects are ordered, so the items will appear in the order they were on the stack, from deepest to shallowest.


# createObject(count)

_key1_ _value1_ _key2_ _value2_ _..._ _keyN_ _valueN_ **createObject(**_size_**)** _object_

Create a new object from the elements on the stack. Each key is a string value. Values my be of any type. The instruction indicates how many key-value pairs are removed from the stack. Note that properites on objects are ordered, so the items will appear in the order they were on the stack, from deepest to shallowest.


# getProperty

_object_ _string_ **getProperty** _any_

Return the named property of an object. The property is a string. If the object does not contain the property, then 'undefined' will be returned.


# getProperty(name)

_object_ **getProperty(**_name_**)** _any_

Return the named property of an object. The property is a string. If the object does not contain the property, then 'undefined' will be returned.


# apply

_array_ _object_ _function_ **apply** _result_

Execute a function using the array as the argument array and the object as the invocation object.


# apply(name)

_array_ **apply(**_name_**)** _result_

Lookup a function by name in the current scope. Execute the function using the array as the argument array and the global object as the invocation object.


# invoke

_mark_ _arg1_ _arg2_ _..._ _argN_ _object_ _function_ **invoke** _result_

Invoke a function. The function argument array is collected from the stack using the same approach as 'createArray'. The object is used as the invocation object.


# invoke(count)

_arg1_ _arg2_ _..._ _argN_ _object_ _function_ **invoke(**_argCount_**)** _result_

Invoke a function. The function argument array is collected from the stack using the same approach as 'createArray(count)'. The object is used as the invocation object.


# invoke(name)

_mark_ _arg1_ _arg2_ _..._ _argN_ **invoke(**_name_**)** _result_

Invoke a function. The function is found by name in the current scope. The function argument array is collected from the stack using the same approach as 'createArray'. The global object is used as the invocation object.


# invoke(name, count)

_arg1_ _arg2_ _..._ _argN_ **invoke(**_name_, _count_**)** _result_

Invoke a function. The function is found by name in the current scope. The function argument array is collected from the stack using the same approach as 'createArray(count)'. The global object is used as the invocation object.


# execute

_block_ **exec** _result_

Execute the byte code contained within the block.


# pop

_any_ **pop** _—_

Remove the top value from the stack.


# push(value-type)

_—_ **push(**_any_**)** _any_

Push a value onto the stack.


# global

_—_ **global** _object_

Push the global object onto the stack. This is a shortcut for 'push(global)'.


# swap

_any1_ _any2_ **swap** _any2_ _any1_

Swap the two top-most items on the stack


# dup

_any_ **dup** _any_ _any_

Make a duplicate of the top-most item on the stack and push it onto the stack.


# getSymbol

_string_ **getSymbol** _any_

Lookup up the specified name in the current scope. If the symbol is not found in the current or ancestor scopes, then 'undefined' is returned.


# getSymbol(name)

_—_ **getSymbol(**_name_**)** _any_

Lookup up the specified name in the current scope. If the symbol is not found in the current or ancestor scopes, then 'undefined' is returned.


# setSymbol

_string_ _any_ **setSymbol** _—_

Create a new symbol in the current scope using the specified name and set it's value.


# setSymbol(name)

_any_ **setSymbol(**_name_**)** _—_

Create a new symbol in the current scope using the specified name and set it's value.


# add

_double1_ _double2_ **add** _double_

Pop and add the two top-most items on the stack and push the result.


# sub

_double1_ _double2_ **sub** _double_

Pop and substract the two top-most items on the stack and push the result.


# mul

_double1_ _double2_ **mul** _double_

Pop and multiply the two top-most items on the stack and push the result.


# div

_double1_ _double2_ **div** _double_

Pop and divide the two top-most items on the stack and push the result. If double2 is 0.0, the result is 'NaN'.


# neg

_double_ **neg** _double_

Pop and reverse the sign of the top-most item on the stack and push the result.


# and

_boolean1_ _boolean2_ **and** _boolean_

Pop and logically and the two top-most items on the stack and push the result.

# or

_boolean1_ _boolean2_ **or** _boolean_

Pop and logically or the two top-most items on the stack and push the result.


# not

_boolean_ **not** _boolean_

Pop and logically not the top-most item on the stack and push the result.


# lt

_double1_ _double2_ **lt** _boolean_

Pop and compare the two top-most items on the stack and push the result.


# le

_double1_ _double2_ **le** _boolean_

Pop and compare the two top-most items on the stack and push the result.


# eq

_double1_ _double2_ **eq** _boolean_

Pop and compare the two top-most items on the stack and push the result.


# ne

_double1_ _double2_ **ne** _boolean_

Pop and compare the two top-most items on the stack and push the result.


# ge

_double1_ _double2_ **ge** _boolean_

Pop and compare the two top-most items on the stack and push the result.


# gt

_double1_ _double2_ **gt** _boolean_

Pop and compare the two top-most items on the stack and push the result.


# if

_boolean_ _block_ **if** _result_

If the condition is true, execute the block.


# ifelse

_boolean_ _true-block_ _false-block_ **ifelse** _result_

If the condition is true, execute the true-block. Otherwise, execute the false-block.
