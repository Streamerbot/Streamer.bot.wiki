For the power users out there, I've included the ability for runtime compilation of your own code to act as an action!

Whenever you add a new Execute C# code action, you will be greeted with the following code snippet:

```csharp
using System;

public class CPHInline
{
    public bool Execute()
    {
        // your main code goes here
        return true;
    }
}
```
For every execute code sub-action, this is the minimum that must be present for it to function.

You can also have an `Init` and a `Dispose` method that will be called when your code is first compiled, and when it is destroyed, so if you need to do any initialization steps, or cleanup steps, you'll be able to, **THESE TWO METHODS ARE OPTIONAL**.

You will want to add the following for init:
```csharp
public void Init()
{
    // place your init code here
}
```
And the following for dispose:
```csharp
public void Dispose()
{
    // place your dispose code here
}
```
You will be able to make calls to internal ChannelPointsHandler methods using a special `CPH` class, and all the methods available for use are [here](https://github.com/nate1280/ChannelPointHandler/wiki/Execute-Code--%7C-Available-Methods)

I have also provided a sample for [roll dice](https://github.com/nate1280/ChannelPointHandler/wiki/Execute-Code-%7C-Example-%7C-Roll-Dice).