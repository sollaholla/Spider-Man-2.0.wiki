Add your class to the folder named `WebTech` under the `Abilities` folder.

Ensure that your class derives from the abstract class `Tech`:
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace spiderman.net.Abilities.WebTech
{
    class MyStarkTech : Tech
    {
    }
}
```

Now we need to implement the interfaces that come with the `Tech` class:
```csharp
class MyStarkTech : Tech
{
    public override string Name => throw new NotImplementedException();

    public override string Description => throw new NotImplementedException();

    public override void Activate()
    {
        throw new NotImplementedException();
    }

    public override void Deactivate()
    {
        throw new NotImplementedException();
    }

    public override void Process()
    {
        throw new NotImplementedException();
    }
}
```

The following explains what each member is for:
### Properties
- Name: The name of your tech (this will be displayed in the weapon wheel).
- Description: The description of your tech. (Also displayed in the weapon wheel)

### Methods
- Activate(): Called once the tech is selected in the weapon wheel.
- Process(): Called each tick.
- Deactivate(): Called once new tech (in the same category) is selected.


Once your done, add the attribute `WebTechAttribute` to the top of your class so that it can be detected by the StarkTech ability sub-class. The attribute requires one argument (`CategoryName`), which is the name of the category for your tech in the weapon wheel.