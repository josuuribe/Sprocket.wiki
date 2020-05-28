### Target

Usually you will execute rules on an entity, this entity can be anything, if you have several of them you can aggregate them in one, but actually the process is executed on a single object, the only restriction is Target can not be nullable.

```C#
public class Person
{
}
```

### Rule

This is the element returned by RuleEngine, it holds information about the execution process, some values can be changed using special operators (like >> or <<), for example.

```C#
var p = new Person() { Age = 10 };
Operator<Person> haf = new HasAgeFunction(10); // This command checks if Age is 10
var op = (haf) >> 15 && (haf) << 1; // Age is 10 so it will perform a bitwise adding 15 and then it will perform a bitwise removing 1

var res = engine.Init(op, p);

Assert.Equal(ExecutionResult.Positive, res.ExecutionResult); // The result is positive because Age is 10 and it matches
Assert.Equal(14, res.UserStatus); // This operation updates rule setting UserStatus value
```