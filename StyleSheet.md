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
1. [Introduction](StyleSheet#1.-Introduction)
2. [Inspirations for the patterns](StyleSheet#2.-Inspirations-for-the-patterns)
3. [Indentação e padrões de texto](https://github.com/Sleandrokanis/pesquini/wiki/StyleSheet.md#3-indentação-e-padrões-de-texto)
4. [Métodos](https://github.com/leandrokanis/pesquini/wiki/StyleSheet.md#4-métodos)
5. [Strings](https://github.com/leandrokanis/pesquini/wiki/StyleSheet.md#5-strings)
6. [Routes](https://github.com/leandrokanis/pesquini/wiki/StyleSheet.md#6-routes)
7. [Hashs](https://github.com/Sleandrokanis/pesquini/wiki/StyleSheet.md#7-hashs)
8. [Curly Braces (Chaves)](https://github.com/leandrokanis/pesquini/wiki/StyleSheet.md#8-curly-braces-chaves)
9. [Arrays (Colchetes)](https://github.com/leandrokanis/pesquini/wiki/StyleSheet.md#9-arrays-colchetes)
10. [Migrates (Migrações)](https://github.com/leandrokanis/pesquini/wiki/StyleSheet.md#10-migrates-migrações)
11. [Estrutura das classes](https://github.com/leandrokanis/pesquini/wiki/StyleSheet.md#11-estrutura-das-classes)
12. [Métodos e atributos privados (Private)](https://github.com/leandrokanis/pesquini/wiki/StyleSheet.md#12-métodos-e-atributos-privados-private)
13. [Estilo do HTML](https://github.com/leandrokanis/pesquini/wiki/StyleSheet.md#13-estilo-do-html)
14. [Estilo do SASS/CSS](https://github.com/leandrokanis/pesquini/wiki/StyleSheet.md#14-estilo-do-sasscss)

## 1. Introduction

In a software project, regardless of its magnitude, it is ideal that it is built in the best possible way. Among the many things that affect this construction, the quality of the code is one of them. It regards various aspects, ranging from the code style (focus of this document), good programming techniques, optimization, among other things.

Thus, this document aims to bring the code style pattern that must be followed in **Pesquini**. When all developers follow the same pattern, reading and visibility of the code will be more uniform, thereby improving the experience of the developer and the reader.


## 2. Inspirations for the patterns
The choices in this document came from several sources, the main ones being :

* The style used by the ruby community, (https://www.railstutorial.org/book), written by Michael Hartl
* Ruby Metaprogramming [https://pragprog.com/book/ppmetr2/metaprogramming-ruby-2]
* The software (Noosfero)[https://github.com/noosfero/noosfero].

## 3. Indentação e padrões de texto
Estes itens são completamente configurados em qualquer editor de texto/IDE decentes. Os padrões utilizados são os mesmos utilizados pela comunidade Ruby,
ressaltados no livro (Eloquent Ruby)[http://www.amazon.com/Eloquent-Ruby-Addison-Wesley-Professional-Series/dp/0321584104].

### Padrões:
 1. Indent Using Spaces: **true**
 2. Tab Width: **2**
 
## 4. Métodos
### Uso do parêntese
+ Caso a função não receba parâmetros, não deverão ser utilizados parênteses
+ Sempre que no parâmetro for utilizado uma Hash de atributos (exemplo: **email: @user.email**), deve ser utilizado parênteses.
+ Sempre que for chamado um método para o retorno da função (exemplo: **user.find(2).name**), deverá ser utilizado parênteses
+ Sempre que a ultima letra do nome do método for o carácter **=**, deverá ser utilizado parênteses. (Exemplo: **def current_user=(user))
+ Qualquer outro caso não citado, não deverá utilizar parênteses.
+ Sempre deve haver uma quebra de linha antes e após o método

## 5. Strings
+ Sempre que na string for utilizado <b>#{ }</b>, deverá ser utilizado aspas dupla. Em qualquer outro caso, deverá ser utilizado aspas simples. Exemplos:
1. **"#{@user.name}"**
2. **'Invalid Combination.'**

## 6. Routes
+ Nos resources, só deverão ser possíveis rotas que estejam prontas e estáveis. As rotas que não são possíveis devem ser filtradas utilizando o comando **only**.
+ A síntaxe de rotas deve utilizar o símbolo **=>**, exemplo: **get '/signin' => 'sessions#new'
+ Deverá ser utilizado aspas simples para os nomes

## 7. Hashs
+ A hash deverá sempre ser acessada através de dois-pontos **:**, ao invés de **=>**. Exemplo:
**get :index, user: @user**

## 8. Curly Braces (Chaves)
+ Sempre deve haver um espaço após o início da chave, e um antes de terminar. Exemplo:
** user: { name: @user.name, email: @user.email } **

## 9. Arrays (Colchetes)
+ Sempre deve haver um espaço após a vírgula

## 10. Migrates (Migrações)
+ Deverão sempre ser geradas via **rails generate**, por conta do id unico.

## 11. Estrutura das classes
+ Sempre deve haver uma quebra de linha após a declaração da classe, e uma antes do final da classe (do ultimo end)
+ Sempre deve haver um espaço antes e depos da herança (exemplo: **CreateUsers < ActiveRecord::Migration**

## 12. Métodos e atributos privados (Private)
+ deve haver uma quebra de linha antes e depois da declaração do **Private**
* Não deve haver nível de indentação nos itens dentro do private.

## 13. Estilo do HTML
+ Sempre deve haver um espaço após o início, e um antes do final, na utilização do embedded-ruby (Exemplo: **<%= a.name %>**)
+ Os mesmos padrões válidos para os arquivos .rb já citados também valerão para os arquivos .html
+ Caso não exceda o limite de 80 carácteres (colunas), as tags deverão ficar na mesma linha que o conteúdo. Exemplo:
**<li><%= link_to 'users', users_path %></li>**

## 14. Estilo do SASS/CSS
+ Deve haver um espaço antes das chaves. Exemplo:
** .users-new { padding: 40px; } **
+ O mesmo estilo utilizado em arquivos .rb deve ser utilizado em arquivos .css e SASS

## 15. Estilo do cabeçalho
+ Deve haver sempre o nome do arquivo
+ Deve haver sempre o propósito deste arquivo
+ Deve haver sempre o nome da licença
+ Deve haver sempre o nome do projeto
+ Deve haver sempre o nome da faculdade.

Exemplo:
![Exemplo de Cabeçalho](https://imagizer.imageshack.us/v2/786x170q90/r/924/0kXJNB.png)

## 16. Comments style
+ The comments should always start with a lowercase letter.
+ Always have be a space after the beginning of the comment.
+ Comments should only begin with a capital letter in the file header