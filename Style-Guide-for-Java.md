* Adapted Guide based on the padronization of code used by the app [Qual Curso?](https://github.com/tecprog16-2/QualCurso) for Java. It's utilization was adapted for utilization in the project [found here](https://github.com/luizguilherme5/tecprog-desenho). This guide can be used openly, even if is this version, an adaptation of the project cited above. 

* The reading and consult of this guide can be somewhat confusing for users that are not acquainted with [Java](http://example.org). It is recommended that you study them before utilizing this guide.

* It's also recommended the utilization of the Eclipse IDE during the process of development, because it is more intuitive and well documented.

* If you have any doubts in relation of a code pattern, utilize the search function from your browser(CTRL+F on Google Chrome) before start coding! 

* Alterations can be made without previous warning.

* For patterns related to [JSP/JSF](http://example.org), [React/JSX](https://github.com/luizguilherme5/tecprog-desenho/wiki/Guia-de-Estilo-para-React-e-JSX) or [HTML5/CSS](http://example.org) consult the other guides in this wiki! 

## Index

  1. [Basic Rules](#basic-rules)
  1. [Comments](#coment%C3%A1rios)
  1. [Keys, Spacing and Line Break](#chaves-espa%C3%A7amento-e-quebra-de-linha)
  1. [Nomenclature](#nomenclatura)
  1. [Java Notes](#anota%C3%A7%C3%B5es-java)
  1. [Instructions](#instru%C3%A7%C3%B5es)
  1. [Indentation](#indenta%C3%A7%C3%A3o)

## Basic Rules
  - Terminology Utilized
    - In this document 'class' is used even for 'ordinary' classes, Enum, Inferfaces or notes;
    - The term 'member', is utilized as reference for nested classes, fields, methods e constructors;
    - The term 'comment' refers to implementation comments, for documentation comments, we will utilize the term 'Javadoc'. 
  
  - Programming  Practices
    - @Override will be utilized all the times it's appropriate. This includes a method of classes overwriting the method of a superclass; a class method implementing a method of a interface and a interface method  specifying the method of a superinterface.
    - Exceptions found will not be ignored: Except as it is shown below, it's rarely correct to do nothing in response to a found exception. When it's appropriate to do nothing in response to an exception, the reason must be justified and explained in code.
    
    ```java
    try {
      int i = Integer.parseInt(response);
      return handleNumericResponse(i);
    } catch (NumberFormatException ok) {
      // It's not numeric, go on, it's fine!
    }
    return handleTextResponse(response);
    ```
    
  - Static Members: When a reference to a member of a class exists, the same must be classified, and it's classified with the name of the class, not with a reference or expression of a type of class.
    
    ```java
    Foo aFoo = ...;
    /*ideal*/
    Foo.aStaticMethod();
    /*bad*/
    aFoo.aStaticMethod();
    /*fortheloveofgodDONT*/
    somethingThatYieldsAFoo().aStaticMethod();
    ```
    
  - Finalizers: Do not use. It is extremly rare to overlap an Object. Finalize. 
    
## Comments
    
   - The utilization of comments in Java is a complex subject to deal with. IT IS RECOMMENDED, read again, IT IS RECOMMENDED, the utilization of a implementation comment in each line break and the same must be preceded of a blank space. However, as we know the difficulty of such implementation it's utilization is not obligatory. Just utilize the patterns below, remember to use a comma at the end of a comment.
  
   ```java
   /*
    * This is            // this             /* Or it can be
    * cool.           // also is.          * like this. */
    */
   ```
    
## Keys, Spacing and Line Break
   - Key are utilized in all the cases where itself is optional.
        - Keys are utilized with 'if', 'else', 'for', 'do' and 'while', even when the body is empty or it contains only one element.

        - Keys follow the style of 'Kernighan and Ritchie' for non-empty blocks and constructors 'type bloco':
            * No line break before the opening key
            * Line break after the opening key
            * Line break before the closing key
            * Line break after the closing key, `only` when the key ends in a declaration or the body of a method, constructor or `named class`. For example, there is no line break after a key if itself is followed by an 'else' or a comma. 
            
## Nomenclature
### Packages and classes
   - By convention, every class must start with and capital letter and cannot contain characters out of the ASCII table. Therefore, you cannot declare a class with an special character(@, #, $, &, *, _, etc...) or number. Besides following the following pattern nomenclature:
        * If the name of a classe is composed of more than one word, the first letter of each work must be capital.
        * The name of the class must be exactly the same of the java font archive(.java)
        * The name of the class must make complete reference to this object (atributes and methods e métodos contained inside of the class).
  
        ```java
        /*ideal*/
        public class Database extends SQLiteAssetHelper {
          private static final String DATABASE_NAME = "database.sqlite3.db";
          private static final int DATABASE_VERSION = 1;
          protected SQLiteDatabase database;
        
          public Database() {
            super(QualCurso.getInstance(), QualCurso.getInstance().getDatabaseName(), null, DATABASE_VERSION);
          }
        
          protected void openConnection() {
            database = this.getReadableDatabase();
          }
        
          protected void closeConnection() {
            database.close();
          }
        }
        ```
        
### Methods
   - By convection, all the  methods must start with a lower case letter and cannot contain characters out of the ASCII table, and must follow the following nomenclature pattern:

        * The name of the method must be written as a verb.
        * The name must follow the "Camel Case" pattern.
        * The names cannot be abbreviated (Write code in a way it's easy to understand).
    
### Attributes and Variables
   - The name of attributes and variables must follow the same naming pattern of the methods.
  
## Java Notes
   - The Java language possess at least 60 different notes. Then in your code, every time you're using a note, position it above the method. If by some reason it cannot be done, make that clear utilizing a comment of why it was done this way. Except when  it's making declarations about new notes. Exemple:
        ```java
        /* Utilizing the notation Edible */
          @Edible(true)
          Item item = new Carrot();
        
          /* Declares that the notation Edible is false by default */
          public @interface Edible {
            boolean value() default false;
          }
        ```

## Instructions
### Simple
   - Each line must contain just one declaration.
       ```java
       argv++;         /*ideal*/
       argc--;         /*ideal*/
       argv++; argc--; /*bad*/
       ```
### Composed       
  - Composed instructions are instructions that contain a list of instructions inside keys {instructions}". Look the following sections for examples.
    
  - The Closed declarations must contain one more indentation level than the composed instruction. The opening key must be at the end of the line where the composed instruction starts. The closing key must start in a line and must be indented at the start of a composed instruction. The keys are utilized around of all the instructions, even the simple instructions, when they are a part of the control structure, as a if-else or for instructions. This make it easier to add more instructions without, accidentally, introducing error when you forget to add the keys. 

### Return
   - A instruction with a return value must not utilize parenthesis,unless they, somehow, have the most obvious return value. Example:
    
  ```java
   return;
   
   return myDisk.size();
   
   /* About ternary operators see the following section. */
   return (size ? size : defaultSize);
   ```
   
### If, If-Else, If Else-If Else
   - The instructions class if-else must possess the following form:
   
   ```java
   if (condition) {
       statements;
   } else {
       statements;
   }
   
   if (condition) {
       statements;
   } else if (condition) {
       statements;
   } else {
       statements;
   }
  ```
 - Note: the declaration if always utilize keys, {}. Avoid the following form:
 ```java
  /* You must not do this. It's easier to comprehend if you utilize the keys */
   if (condition)
       statement;
 ```

- Also do not utilize ternary operators. Prefer utilizing a simple operator, therefore  * if - else *.
  ```java
  /*bad*/
  return (size ? size : defaultSize);
  
  /*ideal*/
  if (size) {
    return size;
  } else {
    return defaultSize;
  }
  ```
  
### For

   - A "for" declaration must follow this form:

   ```java
   for (initialization; condition ; update) {
        instructions;
   }
   ```
    
   - An empty instruction (one that every work is made in the initialization, condition, and update of the clauses) must possess the following form:
   
  ```java
  for (initialization; condition; update);
  ```
   
   - When utilizing a comma in the initialization clause or in the update of a instruction,avoid the complexity of the use of more than three variables. If necessary, use separated instructions before the loop (for the initialization clause) or at the end of the loop (for the update clause).
  
   - Use a space when booting or making comparisons and etc. 
  
   - Utilize a space when you are going to initialize or make comparisons.  Example:
   
  ```java
  for (int i = 0; i < 10; i += 2) {
    /*instructions*/
  }
  ```
  
### While
   - A "while" instruction must possess the following form:
    ```java
    while (condition) {
        instructions;
    }  
    ```

   - An empty while must possess the following form:
    ```java
    while (condition);
    ```


### Do-While

   - A "do-while" must possess the following form:
    ```java
    do {
        instructions;
    } while (condition);        
    ```

### Switch

   - A "switch" declaration must possess the following form: 
   
    ```
    switch (condition) {
        case ABC:
            statements;
            /* Enters the case */
        
        case DEF:
            statements;
            break;
        
        case XYZ:
            statements;
            break;
        
        default:
            statements;
            break;
    }
    ```

 - Each time a case fails (do not include a break type instruction),add a comment where the break would follow normally. This is evident in the previous code example with the Falls through in the comments.

 - Each instruction of the switch type must include a "default" case. The pause in the pattern case is redundant, however this prevents the Fall through error if another case is add after.
   
## Indentation
### Tabulation
 - The tabulation utilized in this project will be composed of 2 spaces. 
 - Avoid lines with more than 80 characters, provided they are not treated well handled by a lot of terminals and tools.
 - When the expression does not fit in a single line, break her accordingly to this general principles;
   * Break after a comma.
   * Break after an operator. 
   * Prefer lines of higher level than the ones with lower level.
   * Align the new line with the start of the expression in the same level as the previous line.

### Use of Methods
  - If the rules above lead to the confusion of code or if somehow the code encounters the direct margin, just utilize this two resources. Here are some examples of break of calling of methods:

   ```java
   someMethod(longExpression1, longExpression2, longExpression3,
              longExpression4, longExpression5
   );    
   ```

   - Composed methods must be easy to read in this form: Example:

   ```java
   String someVariable = someMethod1(
          longExpression1,
          someMethod2(longExpression2, longExpression3)
   );
   ```

### Arithmetic expressions 
   - It's followed and example of break in a arithmetic expression. Example:

   ```java
   float longName1 = longName2 * (longName3 + longName4 - longName5) + 4 * longname6;
   ```

### Declaration of methods 
   - When a long fall-back of methods happens, change the lines utilizing two levels of indentation. Example:

  ```java
  /* Indent two levels to avoid the deep fall-backs. */
  private static String synchronized horkingLongMethodName(int anArg,
    Object anotherArg, String yetAnotherArg,
    Object andStillAnother) {
        /* The code goes on */
    }
  ```

### Instructions if with long comparisons 

The line break for "if" instructions must follow the fall-back rules of two levels. And a line break after the end of a if declaration. Example 1:

```java
    if ((condition1 && condition2)
        || (condition3 && condition4)
        ||!(condition5 && condition6)) {
      doSomethingAboutIt();
    }
```

**[⬆ Back to the top](#table-of-contents)**