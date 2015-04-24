Types Of Casing
---
1. PascalCasing
1. camelCasing

Casing For C-Sharp
---
Class Name - PascalCasing
``` c# 
public class UserLog 
```
Method Name - PascalCasing
``` c# 
public void Add(LogEvent logEvent)
``` 
Method Parameters - camelCasing
``` c# 
public void Add(LogEvent logEvent)
``` 
Local variable - camelCasing
``` c#
public void Add(LogEvent logEvent)
    {
        int itemCount = logEvent.Items.Count;
        // ...
    }
```
Enum Type - PascalCasing
``` c# 
public enum Color
```
Enum Values - PascalCasing
``` c#
public enum Color
{
    Red,
    Green,
    Blue,
    Yellow,
    Magenta,
    Cyan
}
```
Event - PascalCasing
``` c# 
public event ValueChanged
```
Exception - PascalCasing
``` c# 
public class KeyValuePairException
```
Interface - PascalCasing prefixed by I
``` c# 
public interface IDisposable
``` 
Namespace - PascalCasing seperated by dot(.)
``` c# 
System.Data
```
Property - PascalCasing
``` c# 
Public string Name {get;set;}
```
Routes or anything that generates a URL - dash separated small letters
``` c# 
project-list
```
Constant - PascalCasing
``` c# 
public static const string ShippingType = "DropShip";
```
 
Javascript Casing
---
* Function Name - camelCasing
* Function Parameter - camelCasing
* Variable Name - camelCasing
* Object Property - camelCasing
``` JS
function getUser(search){ 
var userName = "Amit";
var user = { firstName = "Amit" };
}
``` 

