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

### Operator

If there is an operand that returns a boolean value it can be used as operator, like:

```C#
var p = new Person();
var ag1 = new AddAgeFunction(1); // This function adds 1 to Age
var ag2 = new AddAgeFunction(2); // This function adds 2 to Age
Operator<Person> op = ag1 / ag2; // Rule that executes both commands
var res = op.Process(p);
Assert.Equal(3, p.Age); // 2 + 1 => 3 (both commands executed)
Assert.True(res); It returns true, it accumulates all results returned from all commands (in this case, true && true)
```