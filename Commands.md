## Commands
The commands are classes that perform actions in an object, usually it calls methods on a object, for example:

```C#
public class WalkCommand : BooleanCommand<Person>
{
    public override bool Value(RuleElement<Person> element)
    {
        element.Element.Walk();
        return true;
    }
}
```

In this case `BooleanCommand<Person>` means the command will return a boolean value, of course you can execute any code inside it.

There are several commands already implemented like `BooleanCommand<T>` but you can create another ones by yourself inheriting from `Command<T, bool>` e.g:
```C#
public class GetNameCommand : Command<Person, string>
{
    public override string Value(RuleElement<Person> element)
    {
        return element.Element.Name;
    }
}
```

This command executes a method that returns a string.

### Expression Command

A expression command is a command that can be used like a expression for example for comparisons (like <, <=, etc...) you only need inherit from `ExpressionCommand<Person, int>` e.g.:

```C#
public class DistanceCommand : ExpressionCommand<Person, int>
{
    public override int Value(RuleElement<Person> element)
    {
        return element.Element.DistanceTravelled;
    }
}
```

## Functions
It's also possible create functions, the main difference is functions allow input parameters, e.g:
```C#
public class SetNameFunction : BooleanFunction<Person, string>
{
    public override bool Execute(RuleElement<Person> element)
    {
        element.Element.Name = this.Parameters;
        return true;
    }
}
```

In this case the function will return a boolean value because it's a `BooleanFunction<T,U>` class that uses a `Person` class and receives a string like input parameter, the `Parameters` property holds the input data.

Really an input command can be also a command, it's necessary use `IOperate<T, U>` interface:

```C#
public class GetNameFunction : Function<Person, IOperate<Person, Person>, string>
{
    public override string Execute(RuleElement<Person> element)
    {
        Person p = this.Parameters.Value(element);
        return "Get:" + p.Name;
    }
}
```

### Expression functions
The same as expression commands, you can use them for expressions.