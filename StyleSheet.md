* Universidade de Brasília - FGA
* Disciplina: Técnicas de Programação 
* Turma: A - 1/2016
* Professor: Maurício Serrano

### Revision History
Date|Version|Description|Author
-----|------|---------|-------
30/03/2016|1.0|Creation of the doc|Gustavo Nascimento, Leandro Kanis, Guilherme Santos
30/03/2016|1.1|Adding introduction and comments style|João Guilherme, Gustavo Nascimento

### Students: 

Student|Id|
-----|------|
Leandro Alves|10/0110304
Gustavo Araujo|11/0061250
Guilherme Santana|14/0142193
João Guilherme|13/0011126




# StyleSheet - Pesquini

## Sumary
1. [Introduction](#1-introduction)
2. [Inspirations for the patterns](#2-inspirations-for-the-patterns)
3. [Identation and text patterns](#3-identation-and-text-patterns)
4. [Methods](#4-methods)

 > 4.1. [Parentheses Use](#41-parentheses-use)   
 > 4.2. [Methods and Attributes private](#42-methods-and-attributes-private)  
 > 4.3. [Return value](#43-return-value)  

5. [Strings](#5-strings)
6. [Routes](#6-routes)
7. [Hashs](#7-hashs)
8. [Curly Braces (Chaves)](#8-curly-braces-chaves)
9. [Arrays (Colchetes)](#9-arrays-colchetes)
10. [Migrates](#10-migrates)
11. [Structure of Classes](#11-structure-of-classes)
12. [HTML Style](#12-html-style)
13. [Style of SASS/CSS](#13-style-of-sass/css)
14. [Style of the header](#14-style-of-the-header)
15. [Comments style](#15-comments-style)    

 >15.1. [Important comments](#151-important-comments)    
  
16. [Variables](#16-variables)  
17. [Conditional Structure](#17-conditional-structure)   
18. [Block](#18-block)    

## 1. Introduction

In a software project, regardless of its magnitude, it is ideal that it is built in the best possible way. Among the many things that affect this construction, the quality of the code is one of them. It regards various aspects, ranging from the code style (focus of this document), good programming techniques, optimization, among other things.

Thus, this document aims to bring the code style pattern that must be followed in **Pesquini**. When all developers follow the same pattern, reading and visibility of the code will be more uniform, thereby improving the experience of the developer and the reader.


## 2. Inspirations for the patterns
The choices in this document came from several sources, the main ones being :

* The style used by the ruby community, (https://www.railstutorial.org/book), written by Michael Hartl
* Ruby Metaprogramming [https://pragprog.com/book/ppmetr2/metaprogramming-ruby-2]
* The software (Noosfero)[https://github.com/noosfero/noosfero].

## 3. Identation and text patterns

This itens are completely configurable in the most up-to-date IDE's. The patterns utilized here are the same of the Ruby community, highlighted in the book _Eloquent Ruby_.

### Patterns:
 1. Indent Using Spaces: **true**
 2. Tab Width: **2**
 
## 4. Methods
###   4.1. Parentheses use:

+ If the function doesn't receive parameters, there shouldn't be any use of parentheses.
+ In any case that the parameter utilizes a atribute hash, the parentheses should be used  

          email: @user.email  
  
+ Always that a method has been the return of a function (example: **user.find(2).name**), should have parentheses.
+ When the last character of a method is an  _**=**_  there must be use of parentheses   
![Example method_1](http://imageshack.com/a/img924/9249/Ef1XVl.png)  
+ There must always be a break line before and after a method  
+ Any case not mentioned before should not use parentheses  
  
###   4.2. Methods and Attributes private  
+ There should be a break line after a private declaration. 
+ There should be no indentation after a private statement.  
  
         #right  
         private
            
         def
  
          ...
  
         end  
              
         #wrong  
         private def
  
         ...    
         end  
         #Also wrong
         private
          def  
         
             ...
       
          end  

###   4.3. Return value    
+ Whenever a method return any type of value there must use the return statement     

## 5. Strings
+ In a string, every #{} must be used between double quotes. In the other cases it should use single quotes     
  
        "#{@user.name}"  
        'Invalid Combination.'    

## 6. Routes
+ Resources should only be stable routes. The ones that are not, should be filtered using the **only** command
+ The routes syntax must use the _**=>**_ symbol   example: 
![Example right](http://imageshack.com/a/img923/2185/PD1z0i.png)

+ Should be used single quotes for the names.

## 7. Hashs
+ The hash should always be accessed through two point **:**, rather than **=>**.    
  
        get :index, user: @user  

## 8. Curly Braces 
+ There always have to be one space after the beginning of the curly braces and one before finished. Example: 
![Exemple right](http://imageshack.com/a/img921/3299/wRRp0p.png)

## 9. Arrays (brackets)
+ There always have to be one space after a comma.

## 10. Migrates 
+ Should always be generated by **rails generate**, because of the unique id.

## 11. Structure of Classes
+ In the declaration of a class, there must always be a blank line after the declaration and before closing the class.
+ There should always be a blank line before and after the inheritance specification 

![Example right](http://imageshack.com/a/img923/6003/uAOFDb.png)

![Example wrong](http://imageshack.com/a/img923/267/Ji5BEG.png)  

## 12. HTML Style
+ Always there must be a blanck space before and after a statement within the embedded-ruby.     
![Example of html embedded-ruby](http://imageshack.com/a/img922/4500/6Tj3nj.png)
       
+ In the case of the limit of 80 characters per line does not exceed the **_tags_** must be on the same line content.   
![Example of same line content](http://imageshack.com/a/img923/3938/kif7Ws.png)

+ There should be a blank line after a 'div' statement, only if the statement is the first of the file. And one before the end of it.

+ There should be a blank line before and after a if-else.

+ In the case of the limit of 80 characters is surpassed, and the tags need to be on different lines, there should be a blank line after it.

## 13. Style of SASS/CSS
+ There should have one space before the curly braces.  
+ The same style utilized in files .rb should be utilized in files .css and SASS.
![Example of style of sass/css](http://imageshack.com/a/img924/8597/VOXVVs.png)
+ There should be a space after the definitions made
![css1](http://i.imgur.com/73g8tTH.png)

## 14. Style of the header
+ There should always be the name of the file.
+ There should always be the purpose of the file.
+ There should always be the nome of the license. 
+ There should always be the name of the group.
+ There should always be the name of the university.

Example:
![Example of the Header](https://imagizer.imageshack.us/v2/786x170q90/r/924/0kXJNB.png)

## 15. Comments style
+ The comments should always start with a lowercase letter.
+ Always have be a space after the beginning of the comment.
+ Comments should only begin with a capital letter in the file header
![Example of comments style](http://imageshack.com/a/img924/3408/g8NE9l.png)    
+ All the comments will use hash, including the multiple lines comments  

### 15.1 Important comments
+ Important comments should be write between 30 **#** characters    

        #right   
        
        ##############################  
        # important Comment  
        ##############################  
  
        #wrong  
        
        #important Comment    


## 16. Variables
+ The name of the variable should always represent what is stores  
+ Composite variables names should use snake case  
+ Variables must always be initialized after declared 
+ Variables should be used for only **one** purpose  

Example:
![Example of variables](http://imageshack.com/a/img923/7558/UqpPqe.png)  

## 17. Conditional Structure  
+ The program flow must be clear, putting the normal flow on the **if** statement and the alternative in **else**  
+ For every _**if**_ there must be one _**else**_. If the _**else**_ doesn't do anything you must put a comment
_/*# nothing to do*/_     
![Example if else](http://imageshack.com/a/img923/7934/8ou5Fx.png)

## 18. Block  
+ Block should always use _**do** ....  **end**_ instead of keys   

![Block Example](http://imageshack.com/a/img921/3788/MbyyHO.png)

## 19. Errors Handling
+ The errors handling will be dealt with the gem 'Preconditions', this gem provides a simple set of methods for checking arguments being passed into a method. 
+ Using the gem "solid_assert" to use assertive's in ruby, this is the best analogy in ruby to do this, to test the code in development time.

## 20. Explicit groupings
+ The project is using the MVC design pattern, so new files must be organized in it's relevant folder. 

![Block Example](http://imageshack.com/a/img921/8673/EFTiEt.png)

## 21. JavaScript Files

+ There should be a space after the definitions of the name of the class.

![javascript 1](http://i.imgur.com/KXwMB2a.png)

+ After a conditional structure curly brace, there should be a space, in the closing and in the opening of the structure.

+ The curly brace should be opened in the same line.

+ there should be a space after the celaration of the classe and the opening of the curly braces.

![javascript 2](http://imageshack.com/a/img923/2761/BEe4dQ.png)