### Scalar types

Does not include arrays nor lists

 * integer: int32
 * Floating point numbers:
 * float (32 bits)
 * double (64 bits)
 * boolean: bool
 * Strings: must always contain UTF-8 encoded or 7-bit ASCII text. string
 * Bytes: any sequence of bytes: could be a small image. Bytes

### Tags

Each attribute of the message has: type + attribute_name + tag
The tag indicates the attribute order. The tags numbers 19000 to 19999 cannot be used because they’re reserved by google. 
Smaller tag = 1, Largest tag = 2^29

Tags numbered from 1 to 15 use 1 byte => use it for frequently populated fields
Tags numbered from 1 to 16 use 2 bytes 

### Repeated Fields

We use them for arrays or lists.

### Comments

// one line comment
/*
Multi line comment
*/

### Default Values

In case the variables are not initialized, they will take these default values:

 * Bool: false
 * Number: 0
 * String: empty string
 * Bytes: empty bytes
 * Enum: first value
 * Repeated: empty list

Protocol Buffers does not use 'required fields'.

### Options

Options allows to alter the behavior of the protoc compiler when generating code for specific languages.

### Naming Conventions

   * Message Names => CamelCase
   * Fiels         => underscore_separated_names
   * Enums         => CamelCase
   * Enums fields  => CAPITAL_WITH_UNDERSCODE