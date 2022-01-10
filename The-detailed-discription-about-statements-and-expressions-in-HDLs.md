# The detailed discription about statements and expressions in HDLs

All nodes are obtained and reorganized from [hdlConvertorAST](https://github.com/Nic30/hdlConvertorAst).

## Statements in HDLs

The nodes in statement level are collected obtained [hdlConvertorAST](https://github.com/Nic30/hdlConvertorAst). It is worth noting that `HdlStmBlock` is a block of statements in HDL (e.g. begin/end block), which is not considered as the statement type in this study. In particular, `HdlIdDef` is a definition statement of variable (e.g. port, parm), which is one of the types of statements considered in this study. Therefore, we considered the following 15 types of statements in this experiment.

1. `HdlIdDef`: Definition of port, parm, type etc.
2. `HdlStmNop`: Nop statement
3. `HdlStmAssign`: Assignment statement
   ```
   assign src = dst;
   ```
4. `HdlStmIf`: If statement
5. `HdlStmProcess`: Process statement
6. `HdlStmCase`: Case statement
7. `HdlStmFor`: For statement
   ```
   for (init, cond, step)
      body
   ```
8. `HdlStmForIn`: For in statement
   ```
   for var in collection:
      body
   ```
9.  `HdlStmWhile`: While statement
      ```
      while cond:
         body
      ```
10. `HdlStmRepeat`: Repeat statement
11. `HdlStmReturn`: Return statement
12. `HdlStmWait`: Wait statement
13. `HdlStmBreak`: Break statement
14. `HdlStmContinue`: Continue statement
15. `HdlStmThrow`: Throw (raise) statement

## Expressions in HDLs

In [hdlConvertorAst](https://github.com/Nic30/hdlConvertorAst), all operators are considered as `HdlOp`. To get more detailed expression types, we reclassify all the operators of `hdlOp` and get the following 18 expression types.

1. `InfixExpression`: `MINUS_UNARY`, `PLUS_UNARY`, `SUB`, `ADD`, `DIV`, `MUL`, `MOD`, `REM`, `POW`, `ABS`, `AND_LOG`, `OR_LOG`, `AND`, `OR`, `NAND`, `NOR`, `XOR`, `XNOR`, `SLL`, `SRL`, `SLA`, `SRA`, `ROL`, `ROR`, `EQ`, `NE`, `IS`, `IS_NOT`, `LT`, `LE`, `GT`, `GE`, `EQ_MATCH`, `NE_MATCH`, `LT_MATCH`, `LE_MATCH`, `GT_MATCH`, `GE_MATCH`
2. `PrefixExpression`: `INCR_PRE`, `DECR_PRE`, `INCR_POST`, `DECR_POST`, `NEG_LOG`, `NEG`, `OR_UNARY`, `AND_UNARY`, `NAND_UNARY`, `NOR_UNARY`, `XOR_UNARY`, `XNOR_UNARY`
3. `PostfixExpression`: `INCR_POST`, `DECR_POST`
4. `MemberAccessing`: `INDEX`, `CONCAT`, `REPL_CONCAT`, `PART_SELECT_POST`, `PART_SELECT_PRE`, `DOT`, `DOUBLE_COLON`, `APOSTROPHE`, `ARROW`, `REFERENCE`, `DEREFERENCE`
5. `Assigment`: `ASSIGN`, `PLUS_ASSIGN`, `MINUS_ASSIGN`, `MUL_ASSIGN`, `DIV_ASSIGN`, `MOD_ASSIGN`, `AND_ASSIGN`, `OR_ASSIGN`, `XOR_ASSIGN`, `SHIFT_LEFT_ASSIGN`, `SHIFT_RIGHT_ASSIGN`, `ARITH_SHIFT_LEFT_ASSIGN`, `ARITH_SHIFT_RIGHT_ASSIGN`
6. `FunctionCall`: `CALL`, call of HDL function.
7. `Ternary`: `TERNARY`
   ```
   cond ? a:b
   a if cond else b 
   ```
8. `Rising`: `RISING`, rising edge/posedge event operator.
9.  `Falling`: `FALLING`, falling edge/negedge event operator.
10. `DownTo`: `DOWNTO`, downto for the slice specification.
11. `To`: `TO`, to for the slice specification.
12. `Parametrization`: `PARAMETRIZATION`, specification of template arguments.
13. `MAP_ASSOCIATION`: `MAP_ASSOCIATION`, arg=val.
14. `Range`: `RANGE`, range used in VHDL type specifications
15. `Throughout`: `THROUGHOUT`, SV throughout operator.
16. `Define_Resolver`: `DEFINE_RESOLVER`, used in resolver specification in vhdl subtype definition.
17. `Type_Of`: `TYPE_OF`, SV type operator.
18. `Unit_Spec`: `UNIT_SPEC`, vhdl unit specification (e.g. 10 ns).