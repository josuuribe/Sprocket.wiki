Conversions:
- Not explicit conversions are used, the idea is keep clean the rule creation.

Overloads:
Unary:


Binary:
And (&) Or (|):
- Both sides and return return must have the same type T, so this operator is placed in class T.

Test:
Naming

Operator_FirstOperand_Second_Operand_BooleanResult

AndAlso_BooleanCommand_BooleanCommand_True

Creation:
Always at least two: (true and false)
Always check the return type (AndAlso, OrElse, ...) to verify the root rule type is correct.