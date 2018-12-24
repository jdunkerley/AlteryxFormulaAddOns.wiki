Version 1.4 of Abacus library sees the addition of a variable concept for expressions within Alteryx. These functions are divided into three classes:

- *Text*: Holding a string value
- *Number*: Holding a numerical value
- *List*: Holding a list of numerical values. **Please note you cannot put a null value into lists currently.**

# Text and Number

The Text and Number functions act in the same way. There are four functions to manipulate these kind of variables (two for each type):

- *VarTextExists* and *VarNumExists*: these check for the existence of a variable and return true or false
- *VarText* and *VarNum*: these get or set the value of variables

