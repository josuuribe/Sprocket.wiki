## Entities

Usually you will execute rules on an entity, this entity can be anything if you have several of them you can aggregate them in one, but actually all process is executed on a single object.

To reflect this, the entity must implement `IElement` interface, e.g:

```
public class Person : IElement
{
    public Guid Id { get; set; }
}
```

`Id `property identifies univocally an entity, it can be used if necessary.