 Universidade de Brasília - FGA
 Disciplina: Técnicas de Programação Turma: A - 1/2016
 Professor: Maurício Serrano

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
3. [Indentação e padrões de texto](#3-indentação-e-padrões-de-texto)
4. [Métodos](#4-métodos)

 > 4.1. [Parentheses Use](#41-parentheses-use)  
 > 4.2. [Structure of comments in methods](#42-structure-of-comments-in-methods)
 > 4.3. [Methods and Attributes private](#43-methods-and-attributes-private)

5. [Strings](#5-strings)
6. [Routes](#6-routes)
7. [Hashs](#7-hashs)
8. [Curly Braces (Chaves)](#8-curly-braces-chaves)
9. [Arrays (Colchetes)](#9-arrays-colchetes)
10. [Migrates](#10-migrates)
11. [Structure of Classes](#11-structure-of-classes)
12. [Methods and Attributes private](#12-methods-and-attributes-private)
13. [HTML Style](#13-html-style)
14. [Style of SASS/CSS](#14-style-of-sass/css)
15. [Style of the header](#15-style-of-the-header)
16. [Comments style](#16-comments-style)
17. [Variables](#17-variables)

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
### 4.1. Parentheses use:

+ If the function doesn't receive parameters, there shouldn't be any use of parentheses.
+ In any case that the parameter utilizes a atribute hash, the parentheses should be used.(exemple: **email: @user.email**).
+ Sempre que for chamado um método para o retorno da função (exemplo: **user.find(2).name**), deverá ser utilizado parênteses
+ Sempre que a ultima letra do nome do método for o carácter **=**, deverá ser utilizado parênteses. (Exemplo: **def current_user=(user))
+ Qualquer outro caso não citado, não deverá utilizar parênteses.
+ Sempre deve haver uma quebra de linha antes e após o método 
   
### 4.2. Structure of comments in methods    

+ Before a declaration of a method there must be a comment explaining the purpose of a method, what valeu he return and what variables he have    

        =begin  
        Name: Name of the method  
        Variables: List with the name of the variables
        Purpose: Explanation of the method  
        =end  

### 4.3. Methods and Attributes private  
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

## 5. Strings
+ Sempre que na string for utilizado <b>#{ }</b>, deverá ser utilizado aspas dupla. Em qualquer outro caso, deverá ser utilizado aspas simples. Exemplos:
1. **"#{@user.name}"**
2. **'Invalid Combination.'**

## 6. Routes
+ Nos resources, só deverão ser possíveis rotas que estejam prontas e estáveis. As rotas que não são possíveis devem ser filtradas utilizando o comando **only**.
+ A síntaxe de rotas deve utilizar o símbolo **=>**, exemplo: **get '/signin' => 'sessions#new'
+ Deverá ser utilizado aspas simples para os nomes

## 7. Hashs
+ The hash should always be accessed through two point **:**, rather than **=>. Exemple: **get :index, user: @user**

## 8. Curly Braces 
+ There always have to be one space after the beginning of the curly braces and one before finished. Exemple: 
** user: { name: @user.name, email: @user.email } **

## 9. Arrays (brackets)
+ There always have to be one space after a comma.

## 10. Migrates 
+ Should always be generated by **rails generate**, because of the unique id.

## 11. Structure of Classes
+ In the declaration of a class, there must always be a blank line after the declaration and before closing the class.
+ There should always be a blank line before and after the inheritance specification 

![Exemple right](http://imageshack.com/a/img923/6003/uAOFDb.png)

![Exemple wrong](http://imageshack.com/a/img923/267/Ji5BEG.png)

## 12. Methods and Attributes private
+ There should be a break line after a private declaration.
* There should be no indentation after a private statement.
  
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

## 13. HTML Style
+ Always there must be a blanck space before and after a statement within the embedded-ruby.     
![Exemple of html embedded-ruby](http://imageshack.com/a/img922/4500/6Tj3nj.png)
     
+ The same valid standards for **.rb** files quoted before will  apply on **.html** files
+ In the case of the limit of 80 characters per line does not exceed the **_tags_** must be on the same line content.   
![Exemple of same line content](http://imageshack.com/a/img923/3938/kif7Ws.png)

## 14. Style of SASS/CSS
+ There should have one space before the curly braces. Exemple: 
** .users-new { padding: 40px; } **
+ The same style utilized in files .rb should be utilized in files .css and SASS.
![Exemple of style of sass/css](http://imageshack.com/a/img924/8597/VOXVVs.png)

## 15. Style of the header
+ There should always be the name of the file.
+ There should always be the purpose of the file.
+ There should always be the nome of the license. 
+ There should always be the name of the file.
+ There should always be the name of the university.

Exemple:
![Exemple of the Header](https://imagizer.imageshack.us/v2/786x170q90/r/924/0kXJNB.png)

## 16. Comments style
+ The comments should always start with a lowercase letter.
+ Always have be a space after the beginning of the comment.
+ Comments should only begin with a capital letter in the file header
![Exemple of comments style]()  

## 17. Variables
+ The name of the variable should always represent what is stores  
+ Composite variables names should use snake case  
+ Variables must always be initialized after declared 
+ Variables should be used for only **one** purpose  

Exemple:
![Exemple of variables](http://imageshack.com/a/img923/7558/UqpPqe.png)