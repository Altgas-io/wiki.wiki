## Global Ontology Language - GOL
Формальное описание языка GOL для генерации виртуальных машин в ALTGAS


### Язык GOL описывает использование FUPE вычислителей узлами дерева ALTGAS Tree 
[[ALTGAS-OLAP](https://github.com/Altgas-io/wiki/wiki/ALTGAS-OLAP)]

### Правила и определения GOL:
***
       
algas_definition - 

**statements**

***
statements 

**statements statement | statement**

***

statement

**IF (expr) statement**

**| IF (expr) statement ELSE statement**

**| vars = expr;**

**| ID (args);**

**| THROW args;**

**| REPEAT var FROM expr FOR expr**

**statement**

**| {statements}**

***
var

**ID**

**| ID [expr]**

**| ID [expr FOR expr]**

***

vars

**vars, var**

**| var**

***

expr

**nested_expr**

**| nested_expr op nested_expr**

**| monop nested_expr**

***

nested_expr

**var**

**| DECNUM | HEXNUM | BINNUM**

**| ID (args)**

**| (nested_expr)**

**| (nested_expr op nested_expr)**

**| (monop nested_expr)**


***

args

**expr | expr, args**


***
monop

~ | - | **NOT | INT**

***

op

**+ | - | * | & | ^ | OR | XOR | AND | >> | << | >= | <= | == | != | > | <**

***
