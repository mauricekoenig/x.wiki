Das Basisinterface für alle Variationen von Karten, die in der Library existieren. Exposed folgende Member:

```
using System;

namespace tcg
{
    public interface ICard
    {
        Guid InstanceId { get; }
        int Id { get;  }
        string Name { get; set; }
        int Cost { get; set; }
        CardType Type { get; set; }
        IEffect Effect { get; set; }
    }
}
```

Jede Karte verfügt über eine individuelle **InstanceId** - die Engine nutzt diese Id, um Karten auf Equality zu prüfen. Die reguläre **Id* ist der Identifier aus der Datenbank. Dadurch besteht die Möglichkeit Karten schnell über eine Id zu suchen, oder ähnliches.