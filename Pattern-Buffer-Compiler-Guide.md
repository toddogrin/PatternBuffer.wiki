# Introduction #
A PatternBuffer compiler is an application that accepts a PatternBuffer schema (.pb) file and produces one or more source code files in a specific language that, when fully built, can read and write the PatternBuffer types defined in the schema.

This page defines some guidelines for creating your own PatternBuffer compiler.

# Command Line Application #

PatternBuffer compilers take the form of command line applications. This makes it easy to integrate with various build processes and pipelines, or with an IDE's build events.

## Compiler Language = Generated Language ##
Every attempt should be made to write PatternBuffer compilers in the language they generate. This is a convenience we, as compiler authors, extend to the users of our compilers. By matching compiler language to generated language, we make it easier for users to customize the compiler output to suit their exact needs without having to grok what may be an entirely new programming language and runtime.

Why not just write it all in one language (say C++) so you can learn it once and change the compiled source for any language? This is a valid approach, but most users are already locked into a language and just want to move quickly. The C++ scenario above would please a prolific compiler author, but not someone who just wants to tweak the generated C# format and get on with their project.

## Executable Naming Convention ##
PatternBuffer compiler command line applications should adhere to the follwing naming convention:
"pbc-X"
Where "pbc" is a literal that stands for "PatternBuffer Compiler" and X stands for the language or scope of the compiler itself. This should be the same scope string used in any hints. 

For example, the default C# compiler is "pbc-cs.exe". If I were named Marty and made a JavaScript PatternBuffer compiler, I might use the "martyjs" scope in my compiler hints, and so I'd name my compiler executable "pbc-martyjs.exe".

The file extension is not required to be ".exe". Choose something suitable for the OS you are using.

## Usage Messaging ##
PatternBuffer compiler command line applications should provide usage information, like all good command line tools.

## Single Binary ##
As much as possible, PatternBuffer compiler command line applications should be a single binary. 

Of course, different runtimes require different dependencies. Runtimes like Java and .NET require JDKs and .NET frameworks to execute. In these cases, it's not expected that you package the entire virtual machine, but do try to bundle dependencies (like JARs and DLLs) into the final deliverable artifact (like JAR or EXE) to minimize how much stuff needs to be added to the command line invocation.

## Multiple Input Files ##
PatternBuffer compiler command line applications can be engineered to accept multiple .pb files as input. 

This is not required, but if you do write your compiler in this way, the name of the schema (of which there is usually only one), should be the first "name" directive encountered in the first .pb file read.

# Hints #

Hints are key/value configuration values defined in a schema and used by a compiler to alter its behavior.

## Standard Hints ##

Be sure to implement the standard hints in the "pb" scope. If your language or OS doesn't support these features for some reason, it's OK to skip them, but make a best effort.

### pb.path ###

The "pb.path" hint is applied to types or enums and defines the subdirectory path where the generated file(s) should go, relative to the main output directory.

For example, assume your output directory is "c:\Temp\Whatever". If this is in your type definition:

```
#!c#
type Thing(1) {
    [pb.path="Foo/Bar"]
    int a;
}
```

...then the generated file(s) associated with the "Thing" type should be output to "c:\Temp\Whatever\Foo\Bar".

### pb.comment ###

The "pb.comment" hint is applied to types or enums and defines a class-level comment that should be applied to the generated type or enum.  For example:

```
#!c#
type Thing(1) {
    [pb.comment="This is a thing!"]
    int whatever;
}
```

This should generate code like so:
```
#!java
/**
 * This is a thing!
 */
public class Thing {
   {...}
}
```

## Custom Hints ##

When creating your own PatternBuffer compiler, use a scope relevant to your compiler. Refrain from using the "pb" scope.

# Exceptions #

Schemas can be complicated and might span many files. Detecting and surfacing errors in the schema and its structure is vital to making your compiler a pleasant tool to work with.

These are the exceptions compilers are expected to throw.

## Schema parse error ##
Throw an exception when the schema fails to parse according to the grammar defined in the source code repo. You can use that grammar to generate parsers for many different languages. See the [GOLD parser builder tool](http://www.goldparser.org/) for more information on how to do that.

## No schema name specified ##
Throw an exception when the schema has no valid "name" directive.

## Duplicate type ID ##
Throw an exception when two or more type definitions use the same type ID.

## Duplicate type/enum name ##
Throw an exception when some combination of types and enums have the same name. In other words, throw when you detect a type or enum name has been used more than once.

## Duplicate type field name ##
Throw an exception when more than one field in a type has the same name.

In addition, throw when a derived type has a field whose name is already used by one of its ancestors.

## Duplicate enum value ##
Throw an exception when an enum defines the same enum value more than once. An enum value may, of course, be used again in another enum, just not more than once in the same enum.

## Enum has no values ##
Throw an exception when an enum defines no values.

## Ancestry forms a cycle ##
Throw an exception when a type's ancestry ends up referring back to itself. 

For example, imagine type A derives from type B, B derives from C, and C derives from A. This is a cycle and is not allowed, so throw an exception.

## Duplicate field name in ancestry ##
As stated earlier, throw an exception when a derived type defines a field whose name is used in an ancestor type.

For example, if type A derives from type B and they both define field "timestamp", then an exception must be thrown.

## Reference to undefined type or enum ##
Throw an exception when a reference field, list, set, or map refers to a type or enum that is not defined. You can't refer to things that aren't defined.

## Output directory not found or unwritable ##
Throw an exception when the given output target does not exist or can't be written to.

## Input file or files not found ##
Throw an exception when the specified input file or files cannot be found.