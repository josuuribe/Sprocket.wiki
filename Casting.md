### Values

It's possible to perform simple casts, for example from ```Rule``` to ```Target``` there are implicit casts to avoid create extra code, and it's also possible from operands to values like:

```C#
Person p = new Person() { Age = 10 };
Operand<Person, int> gac = new GetAgeCommand(p);
int age = gac; // This casts operand as int, it's possible because GetAgeCommand is Operand<Target,int>
Assert.Equal(expectedAge, 10); // Returns the Age that is 10
```

### Operand

It's possible cast an ```Operand``` as ```Operator``` using for example the + operator.

```C#
var p = new Person();
var wc = new WalkCommand();
Operator<Person> op = +(wc); // Cast using True operator
var res = op.Process(p);
Assert.True(res); // As it's a True operator it returns True
Assert.Equal(1, p.DistanceTravelled); // Incremented in 1 because command has been executed
```
