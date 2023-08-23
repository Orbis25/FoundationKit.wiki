# Extensions 

Extensions from library

# EnumExtension

Contains the extensions enums;

`methods`

* `GetAttribute`: Read a display attribute and take the name if is null or don't have the attribute take the name of property

Usage example:

```csharp

public enum Status{
    [Display(Name ="open")]
    Open,
    [Display(Name ="cancelled")]
    Cancelled
}


var status = Status.Open.GetAttribute();

Console.WriteLine(status) //output: open

```