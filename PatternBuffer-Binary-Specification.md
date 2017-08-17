# Introduction
This page serves as the specification for the binary form of a serialized PatternBuffer object.

# Notation
The specification below describes the binary format as a sort of grammar. It uses the following notations:

* {X} - A named production that defines some combination of bytes and/or other productions
* {X}{Y}{Z} - An ordered production, e.g. X, then Y, then Z
* {This} | {That} - A notation describing an "or" relationship between two productions
* (asterisk) - A notation with two meanings
    * An indefinite repetition of a production, e.g. ({This} | {That})*
    * A repetition by some number of a production, e.g. ({This} * Count)
* n bytes - A specific number of bytes written to the serialization stream.

# Binary Specification

## *{Invariant} = {Short} | {UShort} | {Int} | {UInt} | {Long} | {ULong}*
Invariant primitives are stored using the full number of bytes for their particular type, regardless of the actual value.

## *{Short} = 2 bytes*
Short values range from -32,768 to 32,767 and always consume 2 bytes.

## *{UShort} = 2 bytes*
UShort values range from 0 to 65,535 and always consume 2 bytes.

## *{Int} = 4 bytes*
Int values range from -2,147,483,648 to 2,147,483,647 and always consume 4 bytes.

## *{UInt} = 4 bytes*
UInt values range from 0 to 4,294,967,295 and always consume 4 bytes.

## *{Long} = 8 bytes*
Long values range from –9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 and always consume 8 bytes.

## *{ULong} = 8 bytes*
ULong values range from 0 to 18,446,744,073,709,551,615 and always consume 8 bytes.

## *{Variant} = {UnsignedVariant} | {SignedVariant}*
A variant is a compact format for storing whole numbers. When variant primitives are serialized, the number of bytes written is a function of the value itself. Variants use to your advantage the fact that smaller numbers can be represented by fewer bytes. 

Most applications use whole values that are generally small. Most applications won't deal in numbers beyond a billion, which means optimizing for storage of whole numbers yields pleasing returns.

Variants come in two types:

* Unsigned variant -- Between 1 and 9 bytes
* Signed variant -- Between 2 and 9 bytes

## *{UnsignedVariant} = {VUShort} | {VUInt} | {VULong}*

Unsigned variants use a "continuing bit" technique to allocate bytes.

### Unsigned Variant Bit Pattern
PatternBuffer unsigned variants use 7 bits of each byte to store numeric value information. They use the eighth bit as a continuation flag indicating whether or not additional value information is contained in the next byte.

An unsigned variant value is always at least one byte, and never uses more than 9 bytes.

Here are some examples:
```
C = continuation bit
V = value bit

Byte 3   Byte 2   Byte 1
CVVVVVVV CVVVVVVV CVVVVVVV    Value
(none)   (none)   00000000    0           no continuation bits set
(none)   (none)   01111110    126         no continuation bits set
(none)   (none)   01111111    127         no continuation bits set, 7 value bits set = (2 ^ 7) - 1
(none)   00000001 10000000    128         1 continuation bit set, no 3rd byte
(none)   00101010 10010010    5,394       1 continuation bit set, no 3rd byte
(none)   01111111 11111111    16,383      1 continuation bit set, no 3rd byte
00000001 10000000 10000000    16,384      2 continuation bits set
00010110 10100011 11001000    365,000     2 continuation bits set
01111111 11111111 11111111    2,097,151   2 continuation bits set, 21 value bits set = (2 ^ 21) - 1
```

### Unsigned Variant Ranges

This system uses the fewest number of bytes per whole number stored. Normally, a value of 17 stored as a long would always take 8 bytes, while a short 17 would always use 2 bytes. With this scheme, a value of 17 is always stored in just 1 byte, regardless of the type of the field defined in the schema.

Here is a list of the size boundaries, or the numbers where the size of an unsigned variant value increases, up to maximum ulong:

* Up to 127 - 1 byte
* Up to 16,383 - 2 bytes
* Up to 2,097,151 - 3 bytes
* Up to 268,435,455 - 4 bytes
* Up to 34,359,738,367 - 5 bytes
* Up to 4,398,046,511,103 - 6 bytes
* Up to 562,949,953,421,311 - 7 bytes
* Up to 72,057,594,037,927,935 - 8 bytes
* Maximum ulong - 9 bytes

### Unsigned Variant Size

You can compute the expected byte size of an unsigned variant value using the formula below. For a given value V, its size in variant bytes will be:

```
if V is zero
  size = 1
else 
  size = minimum(9, round((log2(V) / 7) + 1))
```
This formula may help determine iteration counts or allocations while serializing. Beware rounding errors when performing the log2() operation; it may be better to use a table lookup of explicit boundary values, rather than relying on the run-time to round/truncate as expected. See the C# implementation for a good example of the lookup approach.

## *{VUShort} = 1-3 bytes*
VUShort values range from 0 to 65,535 and consume at least 1 and at most 3 bytes.

## *{VUInt} = 1-5 bytes*
VUInt values range from 0 to 4,294,967,295 and always consume at least 1 and at most 5 bytes.

## *{VULong} = 1-9 bytes*
VULong values range from 0 to 18,446,744,073,709,551,615 and consume at least 1 and at most 9 bytes.

## *{SignedVariant} = {VInt} | {VLong}*

Compared to unsigned variants, signed variants are at a disadvantage because they are stored in twos-complement form to preserve the sign of the value. Unfortunately, twos-complement undermines the bit packing scheme used for unsigned variants because very high bits are usually set, resulting in 9-byte values for slightly negative values.

Rather than truncating the minimum or maximum range of a signed value, signed variants use a bit packing scheme that differs significantly from their unsigned variant brethren.

### Signed Variant Bit Pattern

A signed variant value is always at least *two* bytes, and never uses more than 9 bytes. Packing a signed variant has two steps:

1. Conversion
2. Packing

#### Conversion

Conversion is a transformation of the signed, twos-complement number into a form represents the distance from zero in positive form. The conversion process is as follows:

* If the value is MIN
    * Change the value to MAX
* Otherwise
    * If the value is positive, make it negative.
    * Subtract one from the value.
* Perform a bitwise negation of the value.

This produces a value whose bit-level format leads with zeros for values that tend towards zero. As the values tend upward (towards MAX) or downward (towards MIN), more 1-bits are set in the upper range. So, we can store numbers closer to zero with fewer bytes.

#### Packing

The conversion process erases the sign of the number, so we need to repack it. An extra byte is introduced here to contain the sign and the size of the variant bits computed in the conversion process. The process is:

* Compute the signed variant size. This can be done by examining the converted value's bits.
* Write the extra byte. It is composed of: 
    * 7 bits - the size computed earlier
    * 1 bit - the sign of the original value (0 = positive, 1 = negative)
* Starting with the least significant byte, write each byte of the converted value. When complete, the number of bytes writter should equal the size number written in the step earlier.

Of course, deserializing from this form is simply a matter of reversing the steps.

## *{VInt} = 2-5 bytes*
VInt values range from -2,147,483,648 to 2,147,483,647 and always consume at least 2 and at most 5 bytes.

## *{VLong} = 2-9 bytes*
VLong values range from –9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 and consume at least 2 and at most 9 bytes.

## *{Energized Bytes} = {Type ID}{Nullable Field Bits}{Type Fields}*
The serialized byte stream produced by a PatternBuffer consists of the type ID of the object being serialized, followed by the values of the fields on that object.

## *{Type ID} = {UnsignedVariant}*
The type ID is stored as an unsigned variant value, up to two bytes.

Technically, the limit on type IDs could have been a long value, but 32000+ types seemed like a reasonable limit and eliminates the temptation to use higher number ranges that would take more bytes.

## *{Nullable Field Bits} = ({Nothing} | {Nullable Field Bytes})*
Nullable field bits are flags, one for each nullable field. Nullable fields include: Type references, Lists, Sets, and Maps. The bits, from left to right across all bytes, refer to the "nullness" of each nullable field in the type. If the nullable field has an actual value, the bit is 1; if the nullable field is null, the bit is set to 0.

When deserializing, the PatternBuffer code knows whether or not to deserialize nullable field data based on whether or not the corresponding bit is set to 1.

For example, imagine the following type:

```
type(#) Thing {
    int a;
    OtherThing b;
    string c;
    list<OtherThing> d;
    set<int> e;
}
```

When serialized, a Thing's byte stream would include 1 byte of nullable field bits, of which 3 bits would be relevant. If, for example, fields b, d, and e were set to actual values, the bits would be set like so:

```
11100000
```

For every 8 nullable fields in a type, there will be one byte's worth of nullable bit flags included in the serialized form of that type. Note that fields a and c are ignored; primitives are not nullable, and so have no corresponding nullable bits.

Also note that all nullable fields in a type's ancestry are included in the nullable bits. The first nullable bit corresponds to the first nullable field in the uppermost ancestor that defines one, and follows in order, down the ancestry, top to bottom as the fields are defined in the schema.

## *{Nullable Field Bytes} = n bytes*
This represents a group of nullable field bits. 

## *{Nothing} = 0 bytes*
This represents zero bytes. It's mainly here to help express values that may or may not be present, like the nullable field bits.

## *{Type Fields} = ({Primitive} | {Enum} | {Reference} | {Aggregate})*
The type field values can be a primitive value, an enum value, a reference value, or an aggregate/collection value. 

The number and type of these fields is defined by the type itself and its ancestry. If an object has no ancestor, the field values are serialized in order exactly as defined in the schema.

If a type does have an ancestor, then all ancestors' field values are serialized first, starting with the type highest in the ancestry, down to the type being serialized, in the order those fields are defined in the schema. For example, imagine this schema:

```
type(1) Anakin {
    int a;
    int b;
}
type(2) Leia : Anakin {
    int c;
    int d;
}
type(3) Ben : Leia {
    int e;
    int f;
}
```

In this scenario, the fields of an instance of "Ben" would be serialized in the order: a, b, c, d, e, f. 

Again, serialization starts at the uppermost ancestor and descends, serializing fields in the order they are defined in each ancestor.

## *{Primitive} = {Invariant} | {Variant} | {String} | {Bool} | {Byte} | {Float} | {Double}*
Primitive values can be whole numbers, strings, booleans, bytes, or decimal numbers.

## *{String} = {Count}(1 byte * Count)*
String values consist of a count of the number of characters in the string (stored as an unsigned variant value), and an equivalent number of bytes for the body of the string.

## *{Bool} = 1 byte*
A bool value takes up 1 byte. 0 is false. Anything else is true.

## *{Byte} = 1 byte*
A byte value takes up 1 byte.

## *{Float} = 4 bytes*
A float value takes up 4 bytes.

## *{Double} = 8 bytes*
A double value takes up 8 bytes.

## *{Enum} = 1 byte*
An enum values takes up 1 byte. The byte stored is the 0-based index into the enum's value list. Enums may not have more than 256 values total.

## *{Reference} = {Final Reference} | {Abstract Reference} | {Enum}*
A reference value is one of three things:

* A reference to a type that has no derivatives ("final")
* A reference to an abstract type ("abstract")
* A reference to an enum

## *{Final Reference} = {Type Fields}*
In this case, the final serialized type of the bytes is known because it is firmly set in the schema definition. 

This makes it easy on the serializer, which just writes the referred object's type field values into the byte stream.

## *{Abstract Reference} = {Type ID}{Type Fields}*
An abstract reference field is a bit more complicated. It must first write the type ID of the referred object before writing its type field values. This is because the type of the referred object is not known until serialization time.

## *{Aggregate} = {List} | {Set} | {Map}*
An aggregate field may be:

* A list of items
* A set of items
* A map of items

## *{List} = {Final List} | {Abstract List}*
A list may be either:

* A list of final values (primitives, enums, or references to types that have no derivative)
* A list of abstract values (references to abstract types)

## *{Count} = {UnsignedVariant}*
A count value is just a whole number stored as an unsigned variant value.

## *{Final List} = {Count}({Final Reference} * Count)*
A final list consists of a count of the number of items in the list, followed by that same number of final references.

## *{Abstract List} = {Count}({Abstract Reference} * Count)*
An abstract list consists of a count of the number of items in the list, followed by that same number of abstract references (which in turn include their type IDs, see above).

## *{Set} = {Final Set} | {Abstract Set}*
A set may be either:

* A set of final values (primitives, enums, or references to types that have no derivative)
* A set of abstract values (references to abstract types)

## *{Final Set} = {Count}({Final Reference} * Count)*
A final set consists of a count of the number of items in the set, followed by that same number of final references.

## *{Abstract Set} = {Count}({Abstract Reference} * Count)*
An abstract set consists of a count of the number of items in the set, followed by that same number of abstract references (which in turn include their type IDs, see above).

## *{Map} = {Key List}{Value List}*
A map consists of two lists: one containing the keys and one containing the values. 

These sub lists must contain the same number of elements, and any deviation should result in a serialization error. The matching of key to value is done by index; that is, the value of key index 8 is the value in the value list at index 8, and so on.

## *{Key List} = {List}*
A key list is simply a list of any non-aggregate value.

## *{Value List} = {List}*
A value list is simply a list of any non-aggregate value.
