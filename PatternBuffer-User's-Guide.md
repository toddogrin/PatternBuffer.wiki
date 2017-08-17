# Introduction

The goal of this User's Guide is to help you to understand and use PatternBuffer schema language. After reading through this document, you should have a solid understanding of the syntax and capabilities of the PatternBuffer schema language.

# Schema Language

PatternBuffers rely on a schema language to define types, type fields, enums, and relationships between these elements. These schema files end in the ".pb" file extension.

The PatternBuffer schema language is described here, in this user's guide, but it is also provided as a [GOLD grammar file](https://tbd/PatternBuffer.grm) as part of the code base. If you are writing a PatternBuffer compiler and you prefer another code generation technology, it should be trivial to convert the GOLD grammar file to the format of your choosing.

## General Name Format

The names of types, enums, and fields must conform with the PatternBuffer general name format, which in regex form looks like this:

```
[a-zA-Z]{1}[a-zA-Z0-9_]*
```
Or in other words, PatternBuffer names:

* Must be at least one character in length
* Must start with a letter (upper or lower case)
* May contain letters (upper and lower case), digits, and underscores

## Comments

You may add comments to the schema definition using standard C++/Java-style comments.

```
/*
    This is a block comment
*/
/* This is also a block comment. */
enum MonsterType {
    scary,
    yucky, // This is a comment on part of the line
    sneaky,
    extraplanar
} // This is too

```
Comments are not parsed as part of the schema and are simply ignored.

## Schema Name

Every schema file must contain a "name" directive, which defines the name of the PatternBuffer. This name should be used by compilers to generate the final class name of the PatternBuffer.

For example:
```
name Foobar;
```
If this is at the top of your schema, this name declaration would, in C#, produce a FoobarPatternBuffer class capable of serializing and deserializing all types defined in the schema.

### Enums

PatternBuffer enums work like enums in any other language. Unlike types, enums do not require an ID in their definition.

```
enum MonsterType {
    scary,
    yucky,
    sneaky,
    extraplanar
}
```
Enums can have no more than 256 values.

## Types

PatternBuffer types are basically classes. PatternBuffer types are identified by a unique name and ID.

### Type Names

Type names must comply with the name format described earlier. 

Note that compilers may use type names to generate more than one class, but it depends on the the compiler. In C#, for example, the type name (say, "Thing") is used to generate:

* IThing -- The Thing interface
* Thing -- The Thing domain object, implementing IThing
* ThingSerializer -- The class that knows how to transform a Thing to bytes and back again

Again, this depends on how each compiler was written and the quirks of the language you're generating PatternBuffer code for.

### Type IDs

All PatternBuffer types are identified by a unique type ID. If a compiler encounters a duplicate type ID, it is obligated to report it as an error and cancel code generation.

Type IDs are used during serialization to identify the type of object that is being written or read. When serialized, type IDs consume 1 or 2 bytes.

Type IDs can be any number between 0 and 32767. If you have more than that many things, then well done you! 3-star achievement! You have defeated PatternBuffers.

Here is an example of a simple type representing a point in 2D space. It has type ID 1.

```
type(1) Point {
    float x;
    float y;
}

```

### Autonumbered Type IDs

In systems with dozens or hundreds of types, giving unique type IDs to all your types can become cumbersome. Instead of numbering types and resolving type ID collisions manually, you can use the "#" notation to have a type ID assigned automatically. For example, the following declaration will direct the compiler to automatically assign a unique type ID to the "Point" type:

```
type(#) Point {  // Notice the "#"
    float x;
    float y;
}

```

This should assigned the smallest possible available type ID to type Point. Note that this may corrupt Points that may have been serialized earlier under a different type ID, so be careful.

### Type Inheritance

Abstract PatternBuffer types let you develop inheritance hierarchies and makes sharing collections of properties easy.  To define an abstract type, do not specify a type ID.

```
type() Animal { // No type ID; this is an abstract type
    float weight;
}
```

To derive a type, use the ":" character to define which type to derive from. You can even derive an abstract type from another abstract type.

```
type() Mammal : Animal { // A Mammal is an Animal
    string furColor;
}
type(1) Cat : Mammal { // A Cat is a Mammal
    int meowIntensity;
}
```

Only types with type IDs can be instantiated, serialized and deserialized. That said, the example above will should generate a Mammal object as an abstract domain object that can be used like any other abstract class in the language of your choice.

Abstract types can have zero properties, like a "marker interface," if that is useful to you.

```
type() Event {
    // Nothing here! That's OK.    
}
type(1) ExplosionEvent : Event {
    bool walkAway;
}
```
"Event" defines no properties but "ExplosionEvent" will extend it, and should be referrable as an "Event" in compiled code.

## Fields

PatternBuffer types are composed of fields. You've already seen examples of this above, but there are a lot of different field type options. Let's delve into them now.

### Primitive Fields

PatternBuffers support sixteen different primitive field types. The number in the "Bytes" column indicates its size in bytes when serialized.

| Type    | Bytes       | Signed   | Notes                               |
|---------|-------------|----------|-------------------------------------|
| byte    | 1           | Unsigned |                                     |
| bool    | 1           | N/A      |                                     |
| short   | 2           | Signed   |                                     |
| ushort  | 2           | Unsigned |                                     |
| vushort | 1-3         | Unsigned | 0 = 1 byte, Max ushort = 3 bytes    |
| int     | 4           | Signed   |                                     |
| vint    | 2-5         | Signed   | 0 = 2 bytes, Min/Max int = 5 bytes  |
| uint    | 4           | Unsigned |                                     |
| vuint   | 1-5         | Unsigned | 0 = 1 byte, Max uint = 5 bytes      |
| long    | 8           | Signed   |                                     |
| vlong   | 2-9         | Signed   | 0 = 2 bytes, Min/Max long = 9 bytes |
| ulong   | 8           | Unsigned |                                     |
| vulong  | 1-9         | Unsigned | 0 = 1 byte, Max ulong = 9 bytes     |
| float   | 4           | Signed   |                                     |
| double  | 8           | Signed   |                                     |
| string  | 1 + # chars | N/A      |                                     |

Depending on your language, the exact implementation of these values will differ. For example, Java does not have unsigned values and so uses integers for ushort, for example.

For dates, I recommend using long or ulong to hold a UNIX epoch timestamp.

### Primitive Variant Fields

It's worth spending a few more words on variants, which are any of the primitive types above that start with "v". These are called "variant" type because they can serialize to a varying number of bytes, depending on the value being stored. 

Let's take another look at the different varieties of "long":

| Type   | Notes                                                                                                                                                                                                                                     |
|--------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| long   | Always stored as 8 bytes.                                                                                                                                                                                                                 |
| vlong  | Takes at least 2 bytes, up to 9 bytes. The further the value from zero (positive or negative), the more bytes it consumes. i.e. the value 0 takes 2 bytes, but min and max long both take 9 bytes. Intermediate values scale accordingly. |
| ulong  | Always stored as 8 bytes.                                                                                                                                                                                                                 |
| vulong | Takes at least 1 byte, up to 9 bytes. The bigger the number, the more bytes it consumes. Intermediate values scale accordingly.                                                                                                           |

These types offer some trade-offs. Obviously you can use ulong everywhere, but you'll be burning 8 bytes every time you write one. If you need ulong capacity sometimes but most of your values are small, you might choose vulong to save space, but you risk paying an extra byte for very large values.

You might notice there is no vshort. This is because signed variants require an extra byte, and a vshort would consume 2-3 bytes, which is larger than a signed short. So, vshort does not exist because it offers no advantage.

### Enum Fields

Enums can be used like primitives in other types or abstract types.

```
enum MonsterType {
    scary,
    yucky,
    sneaky,
    extraplanar
}
type(1) Monster {
    string name;
    MonsterType type; // An enum field
}
```

### Reference Fields

Reference fields are basically embedded objects, or object references. References are nullable; that is, PatternBuffer will successfully serialize and deserialize null references. 

To declare a reference field, use the name of another type as the type for the field.

```
type(1) Address {
    string streetAddress;
    string city;
    string state;
    uint zipcode;
}
type(2) Person {
    string firstName;
    string lastName;
    Address homeAddress; // An embedded Address
    Address workAddress; // Another embedded Address
}
```

Reference fields can also be abstract.
```
type() Animal {
    string name;
}
type(1) Cat : Animal {
    int meowIntensity;
}
type(2) Fish : Animal {
    string scaleColor;
}
type(3) Person {
    string firstName;
    string lastName;
    Animal pet;  // An Animal, could be Cat or Fish
}
```

### Lists

Lists are the first of three collection type we'll cover. In general, collection types are defined like you'd define generic or templated classes in other languages.

Like references, Lists are nullable. That is, a List field that is null when serialized will deserialize as null, but List field that is an empty List will deserialize as an empty List.

Lists can hold primitives.

```
type(1) Person {
    string firstName;
    string lastName;
    list<int> favoriteNumbers; // A list of integers
}
```

Lists can hold enums.

```
enum Hobby {
    rocketry,
    sewing,
    weaving,
    geocaching,
    demolitions
}
type(1) Person {
    string firstName;
    string lastName;
    list<Hobby> hobbies; // A list of Hobbies
}
```

Like reference fields, lists can refer to other types or abstract types.
```
type() Animal {
    string name;
}
type(1) Cat : Animal {
    string furColor;
}
type(2) Fish : Animal {
    bool freshWaterOnly;
}
type(3) Person {
    string firstName;
    string lastName;
    list<Animal> pets; // Could contain Cats and/or Fish
    list<Cat> favoriteCats; // Contains Cats and only Cats, definitely not Fish
}
```

### Sets

Sets are almost identical to lists, and can contain enums, references, abstract references, and primitives. The main difference is that the compiled PatternBuffer code will enforce uniqueness. If available, an appropriate set class for the target language should be used.

Like Lists, Sets are nullable. That is, a Set field that is null when serialized will deserialize as null, but a serialized empty Set will deserialize as an empty Set.

To define a set, use "set" instead of "list".

```

type(1) Person {
    string firstName;
    string lastName;
    set<int> favoriteNumbers; // A set of unique integers
}
```

### Maps

Maps are the third and last collection type supported by PatternBuffers, and again they follow the same pattern. That is, the keys and values of a Map can take the form of enums, references, abstract references, or primitives. 

Like Lists, Maps are nullable. That is, a Map field that is null when serialized will deserialize as null, but a serialized empty Map will deserialize as an empty Map.

Here is an example, with comments to call out the interesting usages:
```
enum Alignment {
    good,
    neutral,
    evil
}
type() CharacterClass {
    string name;
    Alignment alignment;
}
type(1) WizardClass : CharacterClass {
    uint potionCount;
}
type(2) RangerClass : CharacterClass {
    uint arrowCount;
}
type(1) MapExample {
    map<int,float> mapIntFloat;  // A Simple primitive-to-primitive map
    map<Alignment,float> // A map with an enum as a key
    map<string,Alignment> // A map with an enum as a value
    map<Alignment,Alignment> // A map with an enum as both a key and a value
    map<int,Class> // A map with an abstract value; values in this map could be either WizardClass or RangerClass
    map<WizardClass,string> // A map with WizardClass keys and string values
}
```

### Limitations of Collections

Collections do not support embedded collections. That is, something like this is not allowed:
```
type(1) Thing {
    list<map<int,string>> bad; // This is not supported.
}
```
You could however do this to achieve almost the same effect:
```
type(1) MapIntString {
    map<int,string> mapIntString;
}
type(2) Thing {
    list<MapIntString> notBad; // This works
}
```

## Hints

Hints are pairs of keys and values that are applied to enums, types, and the overall schema itself. The purpose of these is to hint to compilers how the PatternBuffer code should be generated. Basically, you can pass arguments to your compiler via hints.

Imagine you had two compilers for Java and C#. You might make a schema with hints for both of these compilers, like so:

```
type(1) InterestingThing {
    [java.package="com.myapp.things"]
    [cs.namespace="MyApp.Things"]
    int a;
    int b;
}
```
This defines an "InterestingThing" type with two uninteresting fields, "a" and "b". It also has hints for your two compilers so code is generated in the package/namespace desired.

To be clear, hints aren't magic. The targeted compiler needs to know to look for these hints and apply them. If a compiler doesn't implement any hints, defining hints in a schema will have no effect. When writing a new compiler, be sure to clearly document any hints that it supports, so users can include those hints in their schemas if they'd like to use those features.

Here's how other hints look:
```
name HintExample;
[schema.hint="sample schema hint"]  // A schema hint
type(1) HintedType {
    [type.hint="sample type hint"]  // A type hint
    int a;
    int b;
}
enum HintedEnum {
    [enum.hint="sample enum hint"]  // An enum hint
    value1,
    value2
}
```

Note that hints must appear before the body of whatever schema element they are a part of. That is, they must appear before type fields, enum values, and between the schema name and type/enum definitions.

### Hint Names

In general, hint names are dotted pairs of the form "scope.name".  "Scope" refers to the scope of the hint. Since not all hints are meaningful to all compilers, defining a scope keeps compiler hints from colliding with one another.

The one exception is the "pb" scope, which is for general PatternBuffer hints. If I were to write a JavaScript compiler, I might pick hint scope "js". If someone named Marty were to make his own JavaScript compiler, he might use the "martyjs" scope for his hints.

### Hint Values

Hint values are quoted, escaped strings.

### Standard Hints

A few standard hints are already defined for use by compilers. All standard hints are in the "pb" scope.

#### pb.comment
Used on either types or enums, this hint allows you to define a single-line comment that can be included in generated code.

```
type(1) Person {
    [pb.comment="A person is a human being on Earth (so far)."] // The type comment
    string firstName;
    string lastName;
}
```
Compilers should look for the pb.comment hint and include the text as a class or enum comment in the generated code.

#### pb.path
Used on either types or enums, this hint suggests an output path for the generated code to the compiler. For example:

```
type(1) Person {
    [pb.path="Foo/Bar"] // The pb.path hint, indicating target folder name
    string firstName;
    string lastName;
}
```
This suggests to compilers that any code generated for the "Person" type should be written to the Foo/Bar path, relative to the compiler's output directory.

# Structuring Projects

As a side-note, consider structuring your application code in a way that isolates your PatternBuffer schema, the generated code, and your application code from one another.

That is, consider compiling your schema into a project that contains only generated PatternBuffer code, then including that generated code project into your actual application project (or projects).

For example:

* **MyProjectPatternBufferSchema** - Contains just the .pb file (or files), that is fed to the compiler
* **MyProjectPatternBuffer** - Contains the generated PatternBuffer code
* **MyProject** -- The actual application project. Includes MyProjectPatternBuffer as a dependency to use compiled PatternBuffer classes here.

This separates these three distinct binaries into, appropriately, three distinct projects. In addition, the binary containing the generated code can be included into as many projects as you like. For example:

* **MyProjectPatternBufferSchema** - Schema, of course
* **MyProjectPatternBuffer** - Generated PatternBuffer code
* **MyProjectClient** -- Application # 1 (includes MyProjectPatternBuffer)
* **MyProjectServer** -- Application # 2 (also includes MyProjectPatternBuffer)
* **MyProjectWebServices** -- Application # 3 (also includes MyProjectPatternBuffer)
* etc.

In this way you can reuse the generated code without recompiling it for each application. You can even manage releases of that generated code using whatever package management system is appropriate for your work.

# Optional Primitives

PatternBuffers don't support optional primitives, instead relying on "unboxed" primitives rather than more object-oriented primitive classes that can be slower. However, you can still implement optional primitives by getting clever with PatternBuffer reference fields.

For example, imagine a Telemetry class.

```
type(10) Telemetry {
    float positionX;
    float positionY;
    float velocityX;
    float velocityY;
    float angle;
    float angularVelocity;
}
```

This is pretty compact already, clocking in at 26 bytes when serialized. Now imagine you need to send telemtry for 100 asteroids rotating at a constant rate. That would be 2600 bytes every update, even though only the angle of each asteroid is changing. 

Here's an optimization:

```
type(1) NullableFloat {
    float value;
}
type(10) Telemetry {
    NullableFloat positionX;
    NullableFloat positionY;
    NullableFloat velocityX;
    NullableFloat velocityY;
    NullableFloat angle;
    NullableFloat angularVelocity;
}
```

Since reference fields are nullable, you can now send null values for every field that hasn't changed. In our sample use case, if only the angle changes, updating our 100 asteroids consumes only 600 bytes.

The cost here, obviously, is having to perform a null check, and then to access the "value" field to get at any non-null value, both small prices to pay for smaller payloads.