### Integer types

32 bit:
 * int32 / sint32 : -2.147.483.648 to 2.147.483.647
 * uint32: 0 to 4.294.967.295  (only positive numbers)

64 bits:
 * int 64 / sint64: -9.223.372.036.854.775.808 to 9.223.372.036.854.775.808
 * uint64: 0 to 18.446.744.073.709.551.615

Negative values
 * uint32, uint64 do not allowed negative values
 * int32, int64 do allow negative values, but they don’t encode it efficiently. (Negative values use 10bytes in space)
 * sint32, sint64 do allow negative values, they are efficiently encoded with ZigZag technique.

Size efficiency
 * uint32, uint64, int32, int64, sint32, sint64 are variable encoding meaning that if they can use less space, they will (for small values)
 * fixed32 always use 4 bytes
 * fixed64 always use 8 bytes
