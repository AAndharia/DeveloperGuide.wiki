##### Types Of Casing
1. PascalCasing
1. camelCasing

##### Casing For ASP.NET, ASP.NET MVC, ASP.NET MVC Web API, ClassLibrary or any other .NET Code
1. Class Name - PascalCasing
 * `public class UserLog`
1. Method Name - PascalCasing
 * `public void Add(LogEvent logEvent)`
1. Method Parameters - camelCasing
 * `public void Add(LogEvent logEvent)`
1. Local variable - camelCasing
``` c#
public void Add(LogEvent logEvent)
    {
        int itemCount = logEvent.Items.Count;
        // ...
    }
```
