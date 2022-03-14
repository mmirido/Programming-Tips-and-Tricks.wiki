# Pointer Pointers

 - A `pointer` must always be of the same `type` as the `variable` it's pointing at.
 - Declaring a `pointer variable` does `not create` the `type of variable` it points at. It creates a `pointer variable`.
 - Though `pointers` are declared with an `asterisk *` they are `not always used` with an `asterisk`.
 - The asterisk is the `unary * operator`. It is `not the * multiplication operator`.
 - `Pointers must be initialized` before they can be used.
 - Initialize a pointer by assigning it to a variable; the variable must be of the `same type` as the pointer.
 - To assign a pointer to a `variable`, use an `ampersand &` with the variable's name.
 - The `address-of unary operator &` is `not the same` as the `bitwise & AND operator`.
```C
m_address = &memory;
```
 - To assign a pointer to an `array`, `do not` use the `ampersand &`:
```C
s_address = string;
```
*The pointer `s_address` would be used on the string array's elements.*
 - To assign a pointer to an `array element`, use the `ampersand &`:
```C
element = &string[2];
```
 - `Without` an `asterisk`, an initialized pointer holds a memory `address`.
 - `With` an `asterisk`, an initialized pointer references the `value` stored at its address.

# Typical Pointer Setup and Use

First, create a pointer of the proper type:
```C
float *f;
```
Second, assign it to a variable's memory location:
```C
f = &boat;
```
Finally, use the pointer:
```C
printf("%.0f", *f);
```
 - `Without` an `asterisk`, the pointer references a memory `location`.
 - `With` an `asterisk`, the pointer references the `value` at that memory location.
 - Always use the same type of pointer as the variables it examines: floats for floats, ints for ints, and so on.
 - **Remember**: *initialize* a pointer before you use it! Set the pointer equal to the address of some variable in memory.

# Pointers, Parenthesis and Math

<table align='center'>
  <tr>
    <th>Pointer Thing</th>
    <th>Memory Address</th>
    <th>Memory Contents</th>
  </tr>
  <tr>
    <td>p</td>
    <td>Y</td>
    <td>N</td>
  </tr>
  <tr>
    <td>*p</td>
    <td>N</td>
    <td>Y</td>
  </tr>
  <tr>
    <td>*p++</td>
    <td>Incremented after value is read</td>
    <td>Unchanged</td>
  </tr>
  <tr>
    <td>*(p++)</td>
    <td>Incremented after value is read</td>
    <td>Unchanged</td>
  </tr>
  <tr>
    <td>(*p)++</td>
    <td>Unchanged</td>
    <td>Incremented after it's used</td>
  </tr>
  <tr>
    <td>*++p</td>
    <td>Incremented before value is read</td>
    <td>Unchanged</td>
  </tr>
  <tr>
    <td>*(++p)</td>
    <td>Incremented before value is read</td>
    <td>Unchanged</td>
  </tr>
  <tr>
    <td>++*p</td>
    <td>Unchanged</td>
    <td>Incremented before it's used</td>
  </tr>
  <tr>
    <td>++(*p)</td>
    <td>Unchanged</td>
    <td>Incremented before it's used</td>
  </tr>
  <tr>
    <td>p*++</td>
    <td>Not a pointer</td>
    <td>Not a pointer</td>
  </tr>
  <tr>
    <td>p++*</td>
    <td>Not a pointer</td>
    <td>Not a pointer</td>
  </tr>
</table>

The ++ operator is used above, though any math operation can be substituted.
*__A tip__: Use parenthesis to isolate part of the pointer problem and the answer will always work out the way you intended.*

# Pointers and array brackets

<table align='center'>
  <tr>
    <th>Array Notation</th>
    <th>Pointer Equivalent</th>
  </tr>
  <tr>
    <td>array[0]</td>
    <td>*a</td>
  </tr>
  <tr>
    <td>array[1]</td>
    <td>*(a+1)</td>
  </tr>
  <tr>
    <td>array[2]</td>
    <td>*(a+2)</td>
  </tr>
  <tr>
    <td>array[3]</td>
    <td>*(a+3)</td>
  </tr>
  <tr>
    <td>array[x]</td>
    <td>*(a+x)</td>
  </tr>
</table>

# Ugly ** notation

<table align='center'>
  <tr>
    <th>Doodad</th>
    <th>What It Is</th>
    <th>Seen by The Compiler</th>
  </tr>
  <tr>
    <td>array+1</td>
    <td>An address</td>
    <td>A pointer</td>
  </tr>
  <tr>
    <td>*(array+1)</td>
    <td>Contents of address, what lives there</td>
    <td>A string</td>
  </tr>
  <tr>
    <td>*(*(array+1))</td>
    <td>Contents of a character array</td>
    <td>A character</td>
  </tr>
  <tr>
    <td>**(array+1)</td>
    <td>Same as above</td>
    <td>Same as above</td>
  </tr>
</table>

# Claim

Credits: [Pointer Cheat Sheet](https://c-for-dummies.com/caio/pointer-cheatsheet.php) from [c-for-dummies](https://c-for-dummies.com)