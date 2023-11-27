
```c#
//[Access modifier] [Type definition] [Type name].
public class Person
{
//[Access modifier] [value type] [type name].
private string _navn;

//[Access modifier] [type name] [input parameters].
public Person(string navn="Mathias")
{
_navn = navn;
//Method call.
Person1();
}

//[Access modifier] [return type] [method name]
public void Person1()
{
Console.WriteLine(_navn);
}

}

```

Another example:

```C#

//[Access modifier] [type definition] [type name]
public class Person 
{
//[Access modifier] [value type] [type name]
public int Alder { get; set; }

//[Access modifier] [type name] [input parameter]
public Person (int alder = 20)
{
Alder = alder;
//Method call.
Person1();
}

//[Access modifier] [return type] [type name]
public void Person1()
{
Console.WriteLine(Alder);
}

}

```
