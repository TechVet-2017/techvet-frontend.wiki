* Guia adaptado baseado na padronização de código usada pelo aplicativo [Qual Curso?](https://github.com/tecprog16-2/QualCurso) para Java. A utilização do mesmo fora adaptada para utilização no projeto [aqui encontrado](https://github.com/luizguilherme5/tecprog-desenho). Este guia poderá utilizado publicamente, mesmo sendo esta versão, uma adaptação ao projeto citado acima. 

* A leitura e consulta desse guia pode ser um pouco confusa para usuários que não têm familiaridade com [Java](http://example.org). Recomenda-se o estudo dos mesmos antes da utilização deste guia.

* Recomenda-se também a utilização da Eclipse IDE durante a o processo de desenvolvimento, por ser algo mais intuitivo e documentado.

* Caso tenha alguma dúvida em relação à um padrão de código, utilize a busca do seu navegador (CTRL+F no Google Chrome) antes de realmente codificar! 

* Alterações poderão ser feitas sem aviso prévio.

* Para padrões relacionados à [JSP/JSF](http://example.org), [React/JSX](https://github.com/luizguilherme5/tecprog-desenho/wiki/Guia-de-Estilo-para-React-e-JSX) ou [HTML5/CSS](http://example.org) consulte os outros guias nessa wiki! 

## Índice

  1. [Regras Básicas](#regras-b%C3%A1sicas)
  1. [Comentários](#coment%C3%A1rios)
  1. [Chaves, Espaçamento e Quebra de Linha](#chaves-espa%C3%A7amento-e-quebra-de-linha)
  1. [Nomenclatura](#nomenclatura)
  1. [Anotações Java](#anota%C3%A7%C3%B5es-java)
  1. [Instruções](#instru%C3%A7%C3%B5es)
  1. [Indentação](#indenta%C3%A7%C3%A3o)

## Regras Básicas
  - Terminologia Utilizada
    - Neste documento o termo 'classe' é utilizado inclusive para classes 'ordinárias', Enum, interfaces ou anotações;
    - O termo 'membro', é utilizado como referência para classes aninhadas, campos, métodos e construtores;
    - O termo 'comentário' referem-se à comentários de implementação, para comentários de documementação, utilizaremos o termo 'Javadoc'. 
  
  - Práticas de Programação
    - @Override sempre será utilizado todas as vezes que for cabível. Isso inclui um método de classes sobrescrevendo um método de uma superclasse; um método de classe implementando um método de uma interface e um método de interface reespecificando um método de uma superinterface.
    - Exceções encontradas não serão ignoradas: Exceto como visto abaixo, é raramente correto não fazer nada em resposta à uma exceção encontrada. Quando é apropriado não fazer nada em resposta à uma exceção, a razão deve ser justificada e explicada no código.
    
    ```java
    try {
      int i = Integer.parseInt(response);
      return handleNumericResponse(i);
    } catch (NumberFormatException ok) {
      // Não é numérico, continue, tá tranquilo!
    }
    return handleTextResponse(response);
    ```
    
  - Membros estáticos: Quando existir uma referência à um membro de uma classe, o mesmo deve ser classificado, e é classificado com o nome da classe, não com a referência ou expressão de um tipo de classe.
    
    ```java
    Foo aFoo = ...;
    /*ideal*/
    Foo.aStaticMethod();
    /*ruim*/
    aFoo.aStaticMethod();
    /*peloamordedeusNÃOUSE*/
    somethingThatYieldsAFoo().aStaticMethod();
    ```
    
  - Finalizadores: Não utilizar. É extremamente raro sobrepor Object. Finalize. 
    
## Comentários
    
   - A utilização de cometários em Java é um assunto complicado de se tratar. RECOMENDA-SE, leia novamente, RECOMENDA-SE, a utilização de um comentário de implementação em cada quebra de linha e o mesmo deve ser precedido de um espaço em branco. Porém, como sabemos a dificuldade de tal implementação, não é uma utilização obrigatória. Apenas utilize os padrões abaixo, lembre lembrando da utilização do ponto final ao final do comentário.
  
   ```java
   /*
    * Isso é           // Isso              /* Ou pode ser
    * legal.           // também é.          * até assim. */
    */
   ```
    
## Chaves, Espaçamento e Quebra de Linha 
   - Chaves são utilizadas em todos os casos onde a mesma é opcional.
        - Chaves são utilizadas com 'if', 'else', 'for', 'do' e 'while', mesmo quando o corpo é vazio ou contém apenas um elemento.

        - Chaves seguem o estilo de 'Kernighan e Ritchie' para blocos não-vazios e construtores 'tipo bloco':
            * Sem quebra de linha antes da chave de abertura
            * Quebra de linha depois da chave de abertura
            * Quebra de linha antes da chave de fechamento
            * Quebra de linha depois da chave de fechamento, `somente` quando chave termina uma declaração ou o corpo de um método, construtor ou `classe nomeada`. Por exemplo, não há quebra de linha depois de uma chave se a mesma é seguida por um `else` ou uma vírgula.
            
## Nomenclatura
### Pacotes e Classes
   - Por convenção, toda classe deve começar com uma letra maiúscula e não pode conter caracteres fora da tabela ASCII. Por conseguinte, você não pode declarar uma classe com algum caractere especial (@, #, $, &, *, _, etc...) ou número. Além de seguir o padrão de nomenclatura seguinte:
        * Se o nome de uma clase for composto de mais de uma palavra, a primeira letra de cada palavra deve ser maiúscula.
        * O nome da classe deve ser exatamente o mesmo nome de seu arquivo fonte(.java)
        * O nome da classe deve fazer referência completa a este objeto (atributos e métodos contidos dentro da classe).
  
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
        
### Métodos
   - Por conveção, todos os métodos devem começar com uma letra minúscula e não podem conter caracteres fora da tabela ASCII, e além disso devem seguir o padrão de nomenclatura seguinte:

        * O nome do método deve ser descrito como verbo.
        * O nome deve seguir o padrão "Camel Case".
        * Os nomes não devem ser abreviados (Escrever o código de uma forma de fácil entendimento).
    
### Atributos e variáveis
   - Os nomes de atributos e váriaveis devem seguir o mesmo padrão de nomenclatura dos métodos.
  
## Anotações Java
   - A linguagem java possui ao menos 60 anotações diferentes. Então em seu código, sempre que você estiver utilizando uma anotação, posicione-o acima do método. Se por alguma rasão isso não puder ser feito, faça isso de claro utilizando um comentário do porque deste uso. Exceto quando estiver fazendo declarações sobre novas anotações. Exemplo:
        ```java
        /* Utiliza a anotação Edible */
          @Edible(true)
          Item item = new Carrot();
        
          /* Declara a anotação Edible é falso por padrão*/
          public @interface Edible {
            boolean value() default false;
          }
        ```

## Instruções
### Simples
   - Cada linha deve conter apenas uma declaração.
       ```java
       argv++;         /*ideal*/
       argc--;         /*ideal*/
       argv++; argc--; /*ruim*/
       ```
### Composta       
  - Instruções compostas são instruções que contêm uma lista de instruções dentro de chaves "{instruções}". Olhe as seções seguintes para exemplos.
    
  - As declarações fechadas dever possuir um nivel de recuo a mais que a instrução composta. A chave de abertura deve estar no fim da linha onde se inicia a instrução composta. A chave de fechadura deve iniciar em uma linha e deve ser indentada ao inicio da instrução composta. As chaves são utilizadas em torno de todas as instruções, até mesmo instruções simples, quando elas são parte de uma estrutura de controle, como um if-else ou para instruções. Isto torna mais fácil adicionar instruções sem, acidentalmente, introduzir erros ao esquecer-se de adicionar as chaves.

### Return
   - Uma instrução com um valor de retorno não deve utilizar parênteses, a menso que eles, de alguma forma, o valor de retorno mais óbio. Exemplo:
    
  ```java
   return;
   
   return myDisk.size();
   
   /* Sobre operadores ternários veja a seção seguinte. */
   return (size ? size : defaultSize);
   ```
   
### If, If-Else, If Else-If Else
   - A classe de instrução if-else deve possuir a seguinte forma:
   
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
 - Nota: a declaração if sempre utiiza chaves, {}. Evite a forma a seguir:
 ```java
  /* Você não deve fazer isso. É mais fácil de compreender se você utilizar as chaves */
   if (condition)
       statement;
 ```

- Também não utilize operadores ternários. Prefira utilizar um operador simples, por isso * if - else *.
  ```java
  /*ruim*/
  return (size ? size : defaultSize);
  
  /*ideal*/
  if (size) {
    return size;
  } else {
    return defaultSize;
  }
  ```
  
### For

   - Uma declaração "for" deve seguir esta forma:

   ```java
   for (inicialização; condição ; atualização) {
        instruções;
   }
   ```
    
   - Uma instrução vazia (uma em que todo o trabalho é feito na iniciação, condição, e atualização das cláusulas) deve possuir a seguinte forma:
   
  ```java
  for (inicialização; condição; atualização);
  ```
   
   - Ao utilizar a vírgula na cláusula de inicialização ou na atualização de uma intrução, evite a complexidade do uso de mais de tes variáveis. Caso seja necessário, use instruções separadas antes do loop (para a cláusula de iniciação) ou ao final do loop (para a cláusula de atualização).
  
   - Use a space when booting or making comparisons and etc. Use um espaço quando inicializar ou fazendo comparações e etc.
  
   - Utilize um espaço quando for inicializar ou fazer comparações e etc. Exemplo:
   
  ```java
  for (int i = 0; i < 10; i += 2) {
    /*instruções*/
  }
  ```
  
### While
   - Uma instrução "while" deve possuir a seguinte forma:
    ```java
    while (condição) {
        instruções;
    }  
    ```

   - Um "while" vazio deve possuir a seguinte forma:
    ```java
    while (condição);
    ```


### Do-While

   - Uma declaração "do-while" deve possuir a seguinte forma:
    ```java
    do {
        intruções;
    } while (condição);        
    ```

### Switch

   - Uma declaração "switch" deve possuir a seguinte forma:
   
    ```
    switch (condition) {
        case ABC:
            statements;
            /* Entra no caso */
        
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

 - Cada vez que um caso fracassar (não inclui uma instrução do tipo break), adicionar um comentário onde a instrução break seguiria normalmente. Isto é evidente no exemplo de código anterior com o Falls through nos comentários

 - Cada instrução do tipo switch deve incluir um caso "default". A pausa no caso padrão é redundante, entretanto isso previne o erro de queda se após um outro caso é adicionado.
   
## Indentação
### Tabulação
 - A tabulação utilizada neste projeto será de 2 espaços.
 - Evite linhas com mais de 80 caracteres, desde que elas não sejam tratadas muito bem por vários terminais e ferramentas.
 - Quando uma expressão não couber em uma única linha, quebre ela de acordo com estes principios gerais;
   * Quebrar após uma vírgula.
   * Quebrar após um operador.
   * Prefira quebras de nível mais alto às de quebras de nível inferior.
   * Alinhe a nova linha com o inicio da expressão no mesmo nível da linha anterior.

### Uso de Métodos
  - Se as regras acima levam a confundir o código ou de alguma forma o código encontra a margem direita, basta utilizar dois recuos. Aqui estão alguns exemplos de quebra de chamadas de métodos:

   ```java
   someMethod(longExpression1, longExpression2, longExpression3,
              longExpression4, longExpression5
   );    
   ```

   - Métodos compostos são mais fáceis de se ler dessa forma: Exemplo:

   ```java
   String someVariable = someMethod1(
          longExpression1,
          someMethod2(longExpression2, longExpression3)
   );
   ```

### Expressões aritméticas
   - Segue-se um exemplo de quebra numa expressão aritmetica. Exemplo:

   ```java
   float longName1 = longName2 * (longName3 + longName4 - longName5) + 4 * longname6;
   ```

### Declaração de métodos
   - Quando acontecer um recuo longo de declarações de método, mude as linhas utilizando dois níveis de recuo. Exemplo:

  ```java
  /* Indente dois leveis para evitar recuos profundos. */
  private static String synchronized horkingLongMethodName(int anArg,
    Object anotherArg, String yetAnotherArg,
    Object andStillAnother) {
        /* O códiog continua */
    }
  ```

### Instruções if com longas comparações

A quebra de linha para instruções "if" devem seguir a regra de recuo de dois niveis. E uma quebra de linha após o fim da declaração if. Exemplo 1:

```java
    if ((condition1 && condition2)
        || (condition3 && condition4)
        ||!(condition5 && condition6)) {
      doSomethingAboutIt();
    }
```

**[⬆ Voltar ao topo](#table-of-contents)**