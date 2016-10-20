# Garden International Pre-release

# Preliminary work:

You should download the [Monsters.txt](https://github.com/jamesabela/ASPrerelease/blob/master/Monsters.txt) file

#Task 1

A program is to be written to:
* read the data values from the text file into a 1D array Monster
* output each Monster title from the array

## Task 1.1

Write the **Pseudocode** for the program.

## Task 1.2

Write program code, in your chosen language, for the pseudocode design produced in TASK 1.1.

## Extension Task

Write **program code** to add a main menu to the program which shows:
1. Display the file contents
2. Search the array for a particular Monster
3. End the program

Write program code for menu option 2 as follows:
The program will:
* prompt the user for entry of a Monster title
* input the Monster title
* carry out a linear search of the **Monster array** to output either: Monster Found or Monster Not Found

#Task 2

A second program is to be written to search the **file** for a particular monster. The program will:
* prompt the user for entry of a monster title
* input the monster title
* carry out a linear search of the file to output either: Monster Found or Monster Not Found

##Task 2.1 Monster File Search

The pseudocode for this program is given below.
The pseudocode assumes the exact number of Monsters in the file is not known.

    OPENFILE "MONSTER-FILE" FOR READ  
    IsFound ← FALSE  
    OUTPUT "Enter Monster"  
    INPUT ThisMonster  
    REPEAT  
      READFILE "MONSTER-FILE", FileMonster
        IF FileMonster = ThisMonster
          THEN
            IsFound ← TRUE  
            OUTPUT "MONSTER FOUND"  
        ENDIF  
    UNTIL IsFound = TRUE OR EOF("MONSTER-FILE")  

    IF IsFound = FALSE  
       THEN  
         OUTPUT "MONSTER NOT FOUND"  
    ENDIF  

Write **program code** from this pseudocode design.

##Task 2.2

Alternatively, the program design for TASK 2.1 could have been given as a program flowchart. 

Make a **program flowchart** from the given pseudocode.

#Additional Pseudocode 

## & Operator
The & operator will be used to concatenate two strings. For example: "Birthday" & "Party"
Evaluates to: "Birthday Party"

##Built in functions

Any high-level programming language will have many built-in functions for the programmer to use.
It is appreciated that the three programming languages often implement these functions with very different syntax. Candidates should be familiar with the syntax used in their chosen programming language.
If a built-in function is to be used in pseudocode on the examination paper, the function will be shown and explained. Examples of this follow.

##String handling functions (Pseudocode)

   ONECHAR(ThisString : STRING, Position: INTEGER) RETURNS CHAR
returns the character at index position `Position` (counting from the start of the string with value 1) from the string `ThisString`.

For example: `ONECHAR("Hockey", 4)` returns 'k'

    CHARACTERCOUNT(ThisString : STRING) RETURNS INTEGER
returns the number of characters in string `ThisString`.
For example: `CHARACTERCOUNT("Real Madrid")` returns 11

    SUBSTR(ThisString : STRING, Value1 : INTEGER, Value2 : INTEGER) RETURNS STRING
returns a sub-string from within `ThisString`.
`Value1` is the start index position (counting from the left, starting with 1).
`Value2` is the final index position.

For example: `SUBSTR("art nouveau", 5, 11)` returns "nouveau"

##Conversion between data types (Pseudocode)

    TONUM(ThisDigit : CHAR) RETURNS INTEGER
For example: `TONUM('8')` returns integer 8

   TOSTRING(ThisNumber : INTEGER or REAL) RETURNS STRING

For example: 
`TOSTRING(83)` returns "83"
`TOSTRING(704.25)` returns "704.25"

##Using ASCII character codes (Pseudocode)

    CHR(ThisInteger : INTEGER) RETURNS CHAR
For example: `CHR(65)` returns character 'A'

   ASC(ThisCharacter : CHAR) RETURNS INTEGER
For example: `ASC('A')` returns integer 65

##Random Number Generator (Pseudocode)

    RANDOM(Integer1 : INTEGER, Integer2 : INTEGER) RETURNS INTEGER

  generates a random integer in the range from Integer1 to Integer2 inclusive.
For example: `RANDOM(10, 12)` returns either: 10, 11 or 12

#Task 3

##Task 3.1 

Write a program with the following specification.

1. The user enters strings for: 
* Name
* Origin
* Description

2. The user enters integers in a range of 0 - 30 for the following fields:
* Attack
* Magical Force
* Magical Defence
* Defence
* Intelligence
* Health
* Experience

3. The program will then print a Monster Card

##Extension Task 

1. Create a game that compares the Monster entered with a random monster from Monsters.txt
2. Append the new Monster to the text file
3. Enable people to edit the data in the text file
4. Create a Menu for all of these functions

#Task 4

Use the Addition Pseudocode functions above to evaluate the following expressions:

1. ONECHAR("Tiger", 3)
2. CHARACTERCOUNT("Great Pyramid of Giza")
3. TONUM('3') + TONUM('29')
4. Analyse the following code


    p ← "The" & "Titanic"
    

    q ← SUBSTR(p, 8, 4)

5. IDE ← "Integrated Development Environment"
    

    Using the SUBSTR and/or ONECHAR functions, write expressions to return:
    

    (a) "Integrated"


    (b) "Development"


    (c) "IDE"



6. Use an ASCII code table to find the value for:


    (a) (ASC('F') + 30) / 50


    (b) 2 * (ASC(<Space>) + ASC('D'))

7. Write the text string output by the following sequence of statements.


    A ← "The answer is: "


    B ← TOSTRING(42)


    OUTPUT A & B


# Permissions

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.