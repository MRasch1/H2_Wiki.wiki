<details>

```c#
//[Access modifier] [Type definition] [Type name].
public class Person
{
//[Access modifier] [value type] [type name].
private string _navn;

public Person(string navn="Mathias")
{
_navn = navn;
Person1();
//Metode kald.
}

public void Person1()
{
Console.WriteLine(_navn);
}

}

```

Another example

```C#

public class Person 
{

public int Alder { get; set; }

public Person (int alder = 20)
{
Alder = alder;
Person1();
}

public void Person1()
{
Console.WriteLine(Alder);
}

}

```

</details>