# Introduction
This document defines the coding guidelines for the source files of the Lord of the Rings Middle Earth Mod. During a Pull Request the Reviewer will be checking for the listed guidelines. If they are not met, the Pull Request is going to be denied.

| **Table of Contents**                                             |
|:------------------------------------------------------------------|
| [Introduction](#introduction)                                     |
| [Source File Basics](#source-file-basics)                         |
| [Code Conventions](#code-conventions)                             |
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
 * Copyright (c) 2024-2024
 * Authors/Developers are listed in the CONTRIBUTING.md
 *
 * lord-of-the-rings-middle-earth is free software: you can redistribute it and/or modify
 * it under the terms of the GNU General Public License as published by
 * the Free Software Foundation, either version 3 of the License, or
 * (at your option) any later version.
 *
 * lord-of-the-rings-middle-earth is distributed in the hope that it will be useful,
 * but WITHOUT ANY WARRANTY; without even the implied warranty of
 * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
 * GNU General Public License for more details.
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
`en_us.json` is the base language file and language files provided by crowdin always have the same order.
If you don´t want to work with crowdin, but rather translate the file manually, always keep the same order.

As we want to use en_us as fallback language, never leave a translation empty.

# Code Conventions

> [!Note]
> The Code Conventions will be adjusted as needed. If we notice something that should be a convention, we make it one.
> The date behind each convention marks the date it has been added.

- avoid empty bodies, add the reason as a comment within the body <sub>27.05.25</sub>
- avoid multicatches, add the reason as a comment within the body of the multicatch <sub>27.05.25</sub>
- Use Minecraft and Fabric tags before implementing custom tags <sub>27.05.25</sub>

# Style Guide
| **Content**                                                                               |
|-------------------------------------------------------------------------------------------|
| [Code Styles](#code-styles)                                                               |
| &nbsp;&nbsp;&nbsp;&nbsp;[Code Style for IntelliJ](#using-the-code-style-xml-for-intellij) |
| &nbsp;&nbsp;&nbsp;&nbsp;[Code Style for Eclipse](#using-the-code-style-xml-for-eclipse)   |
| [Tabs and Indents](#tabs-and-indents)                                                     |
| [Spaces](#spaces)                                                                         |
| [Wrapping and Braces](#wrapping-and-braces)                                               |
| [Blank Lines](#blank-lines)                                                               |
| [JavaDoc](#javadoc)                                                                       |
| [Imports](#imports)                                                                       |
| [Arrangement](#arrangement)                                                               |
| [JSON Files](#json-files)                                                                 |
| [Markdown Files](#markdown-files)                                                         |
| [YAML Files](#yaml-files)                                                                 |
| [XML Files](#xml-files)                                                                   |
| [Properties Files](#properties-files)                                                         |
| [Editor Config Files](#editor-config-files)                                               |
| [Other Files](#other-files)                                                               |
## Code Styles
The following formatting guidelines are defined within a Code Style, you can get the Code Style [here](https://drive.google.com/drive/folders/1FFI7ZD5DACWr8cusinWP7l2shXoYIYsO?usp=sharing) as XML for IntelliJ or Eclipse, as well as editor-config file.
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
Tabs are used to indent, with a Tab-size of 4 spaces. Top level class members are indented, empty lines are not indented at all.
Code Comments and JavaDoc are indented just as the code.

When using switch-case, the case branches are always indented and each case is on it´s own line.

## Spaces
For better readability of the code, spaces should be placed properly.
When using a binary operator, always surround it with spaces `a + b = c`, while unary operators don´t have spaces `a++`. The ternary operator is handled the same way as the binary operators `a > b ? a : b`. The Lambda-arrow is considered a binary operator, same with the colon in foreach `for(int a : X)` and type bounds. When referring to a method by the double colon, don´t surround it with spaces `this::method`.

When opening braces `{`, have a space before them, unless it´s for an array initialization. When closing braces and they are followed by a keyword (`else`, `while`, `catch`, `finally` and similar), separate the closing brace from the keyword with a space. 

Within braces, as well as parentheses no spaces are used after the opening, nor before the closing brace/parenthesis, same with `<>`.
Before the opening parentheses no spaces are used as well.
Before `,` or `;` we never use spaces, but always after. The exception is the end of line `;`, as we don´t have any trailing spaces.

When using type-casts or type arguments, we follow the closing `>` with a space.

## Wrapping and Braces
To prevent the need of scrolling the code horizontally, a limit of line length is set at 120 characters. Try wrapping the lines at 80-100 characters if possible, 120 is a hard wrap. For this the Code Style has visual guides enabled.
Atop of that, there always is only one expression per line and variables are not declared together.
```java
//Don´t do this
int i, j, k;

//Do this
int i;
int j;
int k;
```
Don´t add any unnecessary line breaks in the code.
```java
//Do this
int i = 0;

//Don´t do this
int
    i = 0;
```
Simple blocks, methods, lambdas and classes don´t go into one line. The exception for this is an empty block, which should be avoided.
In general, braces are always opened at the end of the line, never in a new line.

`if`, `for`, `while` and `do...while` statements always have braces, even if the content of the block would fit in a single line.
Instead of using `else{ if(...) {...}}` use `else if() {...}`.
The keywords `else`, `else if`, `while`, `catch`and `finally`should be placed on the same line as the `}` with a space between.
```java
if (thisIsTrue) {
    for (int i = 0; i <= 10; i++) {
        //One Line Code
    }
} else if (somethingElseIsTrue) {
    do {
        //something to do
    } while(aConditionIsMet)
} else { 
    try {
        //try something
    } catch (AnyException e) {
        //Handle the Exception
    } finally {
        if (this.isOpen) {
            this.close();
        }
    }
}
```

The class header is not to be wrapped unless it contains keywords like, `extends`, `implements` or `permits` and exceeds 100 characters. In such a case always wrap the keywords.
Annotations to classes and methods as well as variables and enums, should each be on a seperate line.
```java
@AnnotationOne
@AnnotationTwo
public class ExampleLongClass extends ExampleSuperClass 
    implements ExampleInterface {
    
    @NotNull
    @VarAnnotationOne
    String variable = "Test";
    int number = 0;

    @NotNull
    @Override
    public String toString() {
        //Code goes here
    }
}
```

When grouping assignments of variables, do not align them within the group.
```java
//How it should be
int i = 0;
int longerI = 0;

//How it shouldn´t be
int i       = 0;
int longerI = 0;
```
Atop of that, assignment statements are not wrapped at all. If it exceeds the 120 characters you should reconsider the statement.

Enum Constants are always on separate lines.
```java
public enum ExampleEnum {
    CONSTANTONE,
    CONSTANTTWO;
}
```

### How to wrap long lines
A `throws` list is wrapped if it is to long, the keyword `throws`should be at the start of the first wrapped line.
When using try with resources, the `resources` keyword and list is wrapped if the list if to long. Please align the wrapped lines with the first one.

The parameters of a declaration, as well as the arguments of a call, should be wrapped if they are to long. If you use chained method calls, and they are to long for one line, wrap them into new lines, but the first call is never wrapped. In the before mentioned cases, always align the wrapped lines with the first one properly.
Text Blocks are also wrapped if they are to long, but not aligned.
The Annotations to parameters should always be in the same line as the parameter they point to.

Binary and ternary statements are wrapped if they are to long, when wrapping those the operator starts the new line. Assert statements are also wrapped if to long, with the `:` operator starting the new line.
Should a `switch` statement be to long to fit within one line, wrap the statement accordingly. `if`, `while` and `for` statements are wrapped alike. The wrapped statements should be aligned with the first line.

Record components and destruction patterns, are wrapped if to long. If wrapped the next line is not aligned with the first one.


When you have a multicatch, which should always be avoided, that is to long for one line, wrap it and align the next line with the first.

## Blank Lines
To make the code a bit more organised and better to read, blank lines will be used to separate blocks properly.
When using blank lines to separate the code, always use one blank line, never more.
We separate following parts with blank lines:
- header
- package
- imports
- class declaration

After the class header/declaration always leave one blank line before doing the declarations.
The declarations of the variables should be properly grouped.

When writing methods, always leave a blank line before and after each method. The only exception is on the very last method of the class, between the closing brace of the class declaration and the closing brace of the last method is no blank line.

```java
/*
 * Copyright notice
 * ...
 */

package me.anedhel.lotrmiddleearth;

import net.fabricmc.api.ModInitializer; //General Fabric Imports

import org.slf4j.Logger; //General Java Imports
import org.slf4j.LoggerFactory;

public class LordOfTheRingsMiddleEarthMod implements ModInitializer {

	public static final String MOD_ID = "lotr";
        public static final String COPYRIGHT =
			"LotR ME Mod Copyright notice";

	public static final Logger LOGGER = LoggerFactory.getLogger(MOD_ID);	

	@Override
	public void onInitialize() {
		LOGGER.info("The Lord of the Rings Mod starts to initialise.");
		LOGGER.info(COPYRIGHT); //Logging the Copyright notice as defined in the GNU General Public License

		LOGGER.info("The Lord of the Rings Mod is loaded.");
	}
}
```

## JavaDoc
JavaDoc should be wrapped just like code. Try to wrap at 80-100 characters, never have a line longer than 120 characters.
When wrapping a tag description, indent the next line, so it´s clear that it is for one tag. When wrapping the normal description, don´t indent or align the text.
JavaDoc should always have the leading `*` on each line. All exceptions, parameters and the return value are to be tagged, and should always have a description. When updating the method and a tag becomes invalid, remove it. We use `@throws` rather than `@exception`.
Empty lines within the description part are marked with `<p>`, while between the description and the tags we keep one empty line without the paragraph marker. The start- and end-marker of the JavaDoc is always on a seperate line, even when the comment is just one line.

```java
/**
 * This is a method description that is
 * long enough to exceed right margin.
 * <p>
 * Another paragraph of the description
 * placed after blank line.
 * <p/>
 * Last line of the description.
 *
 * @param i short description
 * @param longParameterName long named
 * 		parameter description
 * @return return description.
 * @throws XXXException description.
 */
```

## Imports
Always import single classes, only if you import at least 5 classes from the same directory, shorten it with `*`.
```java
import me.anedhel.lotr.LordOfTheRingsMiddleEarthMod;
import me.anedhel.lotr.block.ModBlocks;
import me.anedhel.lotr.block.ModOreType;
import me.anedhel.lotr.block.ModStoneType;
import me.anedhel.lotr.block.ModWoodType;
```
Would another class be imported from the module `me.anedhel.lotr.block`, it could be changed to `me.anedhel.lotr.block.*`.

## Arrangement
Always keep, getter and setter methods together.
Override-methods should be kept together as well and also be ordered by name.

## Json Files
### Tabs and Indents
We use tabs to indent, with a tabsize of 4.
Empty lines have no indents.

### Spaces
No spaces within braces or brackets. After `,` and `;` should be a space, but never before.

### Blank Lines
A json File should have no blank lines in the code.

### Wrapping
We use the usual hard wrap at 120 characters for json-Files as well. Try wrappibng at 80-100 characters if possible.
Arrays and Objects are always wrapped, but don´t align them.

## Markdown Files
### Tabs and Indents
Use Tabs for Indentation, with a tabsize of 4 characters. Empty Lines should never be indented.

### Blank Lines
In order to structure the markdown files, always have blank lines around the header and block elements. 
Separate Paragraphes with blank lines as well.

### Spaces
Spaces should always be present between words. The header, blockquote and list markers are followed by a space.

### Wrapping
As with most file types, we enforce a hard wrap at 120 characters. Best try to wrap the line at 80-100 characters.
Long Texts and text inside block quotes should also be wrapped.

## YAML Files
### Tabs and Indents
In yaml-files the indent size is 2 instead of 4 and spaces are used instead of tabs.
Sequence values should always be indented.

### Spaces
Within braces and brackets should be no spaces used. There are also no spaces before `:`.

### Wrapping
Try wrapping at 80-100 characters, at 120 characters we enforce a hard wrap.
Values in maps should not be aligned and sequence values should always be on a new line.

## XML Files
### Tabs and Indents
In xml-files we use tabs to indent, with a tabsize of 4
Within an xml-document should be no empty lines at all.

### Wrapping and Spaces
We enforce a hard wrap at 120 characters, try wrapping at 80-100 characters.
If attributes are to long, wrap them and align the wrapped lines with the first one.
Text should also be wrapped accordingly.

Around `=` should always be spaces.

## Properties Files
In properties files, don´t align properties in columns. Group properties by using blank lines to separate them.
Insert spaces around the key-value delimiter `=`.

## Editor Config Files
### Spaces
In Editor Config Files, use spaces around the seperator and `&` and after `,`, but not before.

### Wrapping
Try wrapping at the usual 80-100 characters, at 120 characters there is a hard wrap.
Don´t align group declarations.

## Other Files
In any other file, stick to using tabs to indent, with a tabsize of 4.

# Naming

## Classnames
A class name should use Camel-cases and consist of nouns that clearly describe, what the class is. `ModStoneBlocks` makes clear, that within that class the Stone Blocks of the Mod are registered. If a class, like the `ModStoneBlocks` is used to register several objects, the name should be a plural. If the class is the implementation of one specific thing, for example the `ModPillarBlock`, the name should not be plural.

If the content of the class is something mod-specific, the name should contain a leading "Mod..." in the name. 
Examples for this would be the `ModStoneTypes` and the `StoneTypes` classes, where one is exclusive mod-specific blocks and the other class is for extending the vanilla blocks to the mod standards.
> [!Note]
> The class `StoneTypes` will be implemented in the future, extending the vanilla stone blocks, like deepslate, andesite, etc.

### Enums
Enums should always have a plural Name, as they always are an enumeration and thus not the implementation of one single thing.

### Interfaces
As there is discrepancy in the java community whether or not interface-names should lead with the notorious `I` and there is no preference on our side, we decided to follow the Naming used by Fabric, which does not use a leading `I` for interfaces.

## Variables

In general, names of variables declared as `final` are to be written in capital letters only, otherwise variable names should not contain any capital letters.
The names should be chosen in a way, that there is no extra description necessary as to what the variable is used for.

# Comments and Documentation

## Comments
Comments explaining, what the code is doing, are to be avoided. The code should be written so the functionality doesn´t need to be explained.

When you purposefully disregard a Code Convention, always put the reason as comment at the location of the violation.

When your code contains warnings, there should also be an explanation as to why the warning is not fixed, also in a comment at the location of the warning. 

## Documentation
Each Class and Method is required to have JavaDoc Comments. Within those comments, a short discription what the function/class is used for should be given. Do not explain the code. The only exceptions to this rule are:
1. Getter and Setter, as long as they don´t edit the value before returning, setting it.
2. Constructors