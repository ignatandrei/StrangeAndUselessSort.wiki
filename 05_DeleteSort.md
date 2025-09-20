# SAUS - DeleteSort

Start implementing the new strange and useless sort - the DeleteSort - the one that deletes the items with problems - known as StalinSort or DeleteSort

The AI started implementing this  code, based on IComparable
```csharp
 /// <summary>
 /// StalinSort: Iterates through the array, removing any element that is out of order.
 /// Returns a sorted array containing only the elements that were in order.
 /// </summary>
 public static T[] StalinSort<T>(T[] input) where T : IComparable<T>
 {
     if (input == null || input.Length == 0)
         return Array.Empty<T>();
     var result = new List<T> { input[0] };
     for (int i = 1; i < input.Length; i++)
     {
         if (input[i].CompareTo(result[^1]) >= 0)
             result.Add(input[i]);
     }
     return result.ToArray();
 }

```

The AI generated the code and the tests . However, there is another option : 

[IComparisonOperators](https://learn.microsoft.com/en-us/dotnet/api/system.numerics.icomparisonoperators-3?view=net-9.0) . Those can work with &lt; &gt; 

So I asked to implement with those - and then refactor the code, because cannot exists 2 methods with the same name and parameters ( and , more , int implements both IComparable and IComparisonOperators )

```csharp
/// <summary>
/// StalinSortWithOperators for types implementing IComparisonOperators. Uses >= operator for comparison.
/// </summary>
public static T[] StalinSortWithOperators<T>(T[] input) where T : System.Numerics.IComparisonOperators<T, T, bool>
{
    if (input == null || input.Length == 0)
        return Array.Empty<T>();
    var result = new List<T> { input[0] };
    for (int i = 1; i < input.Length; i++)
    {
        if (input[i] >= result[^1])
            result.Add(input[i]);
    }
    return result.ToArray();
}
```

For generating tests, I just tell the AI to copy the tests ;-) 

# PR 

There are 2 AI that do my code review: CodeRabbit and Copilot.

In the PR review they discovered that , instead of verifying item the equality  item in an array comparison

```csharp
for (int i = 0; i < expected.Length; i++)
{
    await Assert.That(resultArray[i]).IsEqualTo(expected[i]);
}
```
, I can use 

```csharp
await Assert.That(resultArray!.SequenceEqual(expected)).IsTrue();
```

And many others , that I do not agree with, that you can see at [PR 4](https://github.com/ignatandrei/StrangeAndUselessSort/pull/4)

