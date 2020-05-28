### Commands
The commands are classes that perform actions in an object, usually it calls methods on a object, for example:

```C#
public class WalkCommand : Operand<Person, bool>
{
    public override bool Process(Person element)
    {
        element.Walk();
        return true;
    }
}
```

In this case `Operand<Person, bool>` means the command will return a boolean value, of course you can execute any code inside it.

This command executes a method that returns a string.

### Expressions

It's also possible use Linq Expressions instead of create commands, sometimes it's more useful that create classes, for example:

```C#
var p = new Person() { Age = 10 }; // Initializes with 10
Expression<Func<Rule<Person>, bool>> f = (p) => p.Target.Age > 5; // Returns True if Age greater than 5
Operator<Person> op = f; // Cast to operator

var res = op.Process(op, p); // Executes (it will return true because Age > 5)
```
