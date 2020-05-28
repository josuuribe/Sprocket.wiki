### Interfaces

These interfaces can be used to customize some processes:

#### ISerializer<TTarget>
Using this interface a serialization format can be used, it's necessary do the next process:
- Implement ISerializer<TTarget>
- Mark with Attributes [Export] and [ExportMetadata]

This is an example:
```C#
[Export(typeof(ISerializer<>))]
[ExportMetadata("serializationFormat", "new.json")]
internal class JsonOperatorSerializer<TTarget> : ISerializer<TTarget>
    where TTarget : notnull
{
 ...
}
```

[ExportMetadata] attribute needs to be configured setting the value _serializationFormat_ and the desired value that will be use in configuration key "serializationFormat", in this case _new.json_

### IOperand and Operand

IOperand can be used to create operands from scratch, Operand is a base class with some already features implemented, this is the suggested approach.

### IOperator and Operator

IOperator can be used to create operators from scratch, Operator is a base class with some already features implemented, this is the suggested approach.
