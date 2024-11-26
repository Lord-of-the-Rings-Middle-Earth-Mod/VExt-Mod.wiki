# Introduction
This document defines the coding guidelines for the source files of the Lord of the Rings Middle Earth Mod. During a Pull Request the Reviewer will be checking for the listed guidelines. If they are not met, the Pull Request is going to be denied.

| **Table of Contents**                                             |
|:-------------------------------------------------------------------|
| [Introduction](#introduction)                                     |
| [Source File Basics](#source-file-basics)                         |
| &nbsp;&nbsp;&nbsp;&nbsp;[File Encoding](#file-encoding)           |
| &nbsp;&nbsp;&nbsp;&nbsp;[File Structure](#file-structure)         |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Java File Structure](#java-file-structure) |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[License and Copyright](#license-and-copyright) |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Import Statements](#import-statements) |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Source File Organisation](#source-file-organisation) |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Translation File Structure](#translation-file-structure) |
| [Formatting](#formatting)                                         |
| &nbsp;&nbsp;&nbsp;&nbsp;[Braces](#braces)                         |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Optional Braces](#optional-braces) |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Braces Around Blocks](#braces-around-blocks) |
| &nbsp;&nbsp;&nbsp;&nbsp;[Indentation](#indentation)               |
| [Naming](#naming)                                                 |
| [Comments and Documentation](#comments-and-documentation)         |


# Source File Basics
## File Encoding
Source Files need to be encoded with `UTF-8`.

> If you are using IntelliJ IDEA you can ensure the usage of `UTF-8` as follows:
> 1. Go to `File > Settings` (on macOS `File > Preferences`)
> 2. Navigate to `Editor > File Encodings`

# File Structure
## Java File Structure
A Java Source File should always have the following structure
- [License and Copyright notice](#License-and-Copyright)
- Package statement
- [Import statements](#Import-Statements)
- [One class, interface, record, enum, annotation or interface definition](#Source-File-Organisation)

Each of the above sections should be separated by a blank line.

### License and Copyright
Each source file as mentioned above needs to contain the License and Copyright at the very top.
```java
/*
 * Copyright (c) 2024
 * Authors/Developers: Anedhel (Moritz Rohleder)
 *
 * This program is free software: you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation, either version 3 of the License, or
 * (at your option) any later version.
 *
 * This program is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
 * GNU General Public License for more details.
 *
 * You should have received a copy of the GNU General Public License
 * along with this program. If not, see <https://www.gnu.org/licenses/>.
 */
```
Each person, who edits a source file should add themselves to the list of authors, in order to get the credit deserved. Should a person not list themselves among the files authors, they acknowledge, that they may not be given credit for their work. The list of authors should be separated by commas `Anedhel (Moritz Rohleder), Ano_Jedt`.

When editing a file, always check the date range of the Copyright notice. If the date range is not up to date with the current year, please update it.

### Import statements
The import statements should always be structured the following way:
- imports from the mod
- imports from fabric
- imports from minecraft
- imports from java

Between each section should always be a blank line.

Wildcard imports should be avoided, however if you think that one would be justified always provide your reasoning in the commit message for the Code Reviewers.

### Source File Organisation
All source files should be following the same structure:
- class, interface, etc. statement
- static fields
- normal fields
- constructors
- methods called from the constructors, they should always be private
- static methods of the class
- non-static method implementations
- overwritten methods, they should always be marked with @Override
- `equals`, `hash` and `toString` only if needed
- Getters and Setters when needed.

## Translation File Structure
`en_us.json` is the base language file and all others should use the same order.

In general following order should be used:
1. item groups
2. items
   1. spawn eggs
   2. weapons and tools
   3. armor
   4. boats
   5. raw ores and ingots
   6. crops and seeds
3. blocks
   1. crop crates
   2. ores, blocks of raw ores and ingots
   3. wood blocks
   4. stone blocks

Within those sections of translations they should be grouped by vanilla additions and mod things. 
Those groups should than be ordered alphabetical, with variations of the same block being group together.
This means if you add Chalk, you also have Chalk Stairs, Chalk Slabs, etc. and Cobbled Chalk, Chalk Bricks, with their different blocks, grouped together.

# Formatting
## Braces
### Optional Braces
Braces should always be present for `if`, `else`, `for`, `do` and `while` statements, no matter if the body would fit into a single line or is empty.
`switch case`-statements should also always have braces.

Optional braces for statements like a lambda expression remain optional only if the statement fits within the same line.

### Braces around Blocks
We use the K&R style for braces
If a block is not empty following guidelines are in effect for the braces:
- No line break before the opening brace, but a space
- Line break after the opening brace and before the closing brace
- Line break after the closing brace, unless a follow-up statement like `else if`, `else`, `catch` or `finally` is used.

Examples:
```java
//this is how it should be
if (condition()) {
    try {
        something();
    } catch (ProblemException e) {
        handleException();
    } finally {
        closeSomething();
    }
} else if (conditionTwo()) {
    somethingElse();
} else {
    fallback();
}
```

If a block is empty, the opening and closing braces are put on the same line as the statement
Examples:
```java
//this is how it should be
void doNothing () {}

//this is how it shouldn´t be
void doNothingElse () {
}
```

## Indentation
- 4 spaces are the unit of indentation, we use only tabs for those (the mix allowed by the java convention will end up a mess)
- No trailing white-spaces

# Naming

# Comments and Documentation
