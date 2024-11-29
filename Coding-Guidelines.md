# Introduction
This document defines the coding guidelines for the source files of the Lord of the Rings Middle Earth Mod. During a Pull Request the Reviewer will be checking for the listed guidelines. If they are not met, the Pull Request is going to be denied.

| **Table of Contents**                                             |
|:------------------------------------------------------------------|
| [Introduction](#introduction)                                     |
| [Source File Basics](#source-file-basics)                         |
| [Style Guide](#style-guide)                                       |
| [Naming](#naming)                                                 |
| [Comments and Documentation](#comments-and-documentation)         |


# Source File Basics
| **Content**                                                                                           |
|-------------------------------------------------------------------------------------------------------|
| [File Encoding](#file-encoding)                                                                       |
| [File Structure](#file-structure)                                                                     |
| &nbsp;&nbsp;&nbsp;&nbsp;[Java File Structure](#java-file-structure)                                   |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[License and Copyright](#license-and-copyright)       |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Import Statements](#import-statements)               |
| &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Source File Organisation](#source-file-organisation) |
| &nbsp;&nbsp;&nbsp;&nbsp;[Translation File Structure](#translation-file-structure)                     |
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
| **Content**                                                                               |
|-------------------------------------------------------------------------------------------|
| [Code Styles](#code-styles)                                                               |
| &nbsp;&nbsp;&nbsp;&nbsp;[Code Style for IntelliJ](#using-the-code-style-xml-for-intellij) |
| &nbsp;&nbsp;&nbsp;&nbsp;[Code Style for Eclipse](#using-the-code-style-xml-for-eclipse)   |
| [Tabs and Indents](#tabs-and-indents)                                                     |
| [Spaces](#spaces)                                                                         |
## Code Styles
The following formatting guidelines are defined within a Code Style, you can get the Code Style for [IntelliJ](), as well as for [Eclipse]() as XML.
It is advised to use those XMLs, as it makes following the Style Guide a lot easier. If you do not want to use the XMLs you need to follow the Style Guide **manually**, as pull requests that don´t follow our Style Guide will be rejected.

If you are using our Code Styles to automatically reformat your code, you can skip the rest of the Formatting section, as all of these guidelines are implemented in our Code Style. The following section would than be [Naming](#naming)

### Using the Code Style XML for IntelliJ
#### Importing the Scheme to IntelliJ
If you want to import the Code Style to IntelliJ, go to `File -> Settings`. 
Under `Editor -> Code Style` you will find a selection for a Project Scheme or a Default Scheme, and next to it a Gear-Icon.
Clicking on the Gear-Icon, a menu will pop up, where you have the option `Import Scheme`. 
You want to import the `IntelliJ IDEA code style XML` and than simply navigate to where you saved the downloaded file.

Our Scheme is covering Java, Json and Markdown, as those are the languages used within this project.

#### Activating/Using the Scheme
You can use the Scheme to manually reformat a code fragment, a complete file, module or directory. You can also use the Scheme to automatically reformat on saving a file, or on commiting. 

To manually reformat a code fragment, select what you wish to reformat and press `Ctrl + alt + L` or go to `Code -> Reformat Code` in the main menu.
If you don´t select a code fragement, the whole opened file will be reformatted. 

If you wish to reformat a file without opening it, right click it in the project overview and select `Reformat Code`. Check all boxes that you need and hit `Run. If you want to reformat multiple files at once, you can select them while holding Shift and than do as with a single file.
The reformating of a module or directory works the same way.

To activate the automatic reformatting upon saving, go to the settings -> tools -> Actions on Save. There you can enable the reformat on save option.

To activate the automatic reformatting upon commiting, open the commit window and click the gear-icon. There you can activate `Reformat code`. This option will than reformat all lines you changed, once you commit them.

### Using the Code Style XML for Eclipse
*As I myself use IntelliJ and have little to no experience with Eclipse I can´t provide an explanation how to use them with Eclipse. If you happen to know how to use the Code Style XML with Eclipse, I´d be greatful if you could write up a small tutorial for this wiki.*

## Tabs and Indents
Tabs are used to indent, with a Tab-sice of 4 spaces. Top level class members are indented, empty lines are not indented at all.

## Spaces


## Wrapping and Braces

## Blank Lines

## JavaDoc

## Imports

# Naming

# Comments and Documentation
