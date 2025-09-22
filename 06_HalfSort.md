# SAUS - HalfSort

Start implementing the new strange and useless sort - the HalfSort - the one that takes just random first part of items with problems - known as ThanosSort ( ok, it is not truly random )

As for DeleteSort the AI started implementing this  code, based on IComparable
```csharp
/// <summary>
/// ThanosSort: Eliminates the second half of the array until the array is sorted or empty.
/// Always keeps the first half in each iteration.
/// </summary>
public static T[] ThanosSort<T>(T[] input) where T : IComparable<T>
{
    if (input == null || input.Length == 0)
        return Array.Empty<T>();
    var arr = input.ToArray();
    while (!IsSorted(arr) && arr.Length > 0)
    {
        int half = arr.Length / 2;
        arr = arr.Take(half).ToArray();
    }
    return arr;
}

```

The AI generated the code and the tests . However, there is another option , as for DeleteSort : 

[IComparisonOperators](https://learn.microsoft.com/en-us/dotnet/api/system.numerics.icomparisonoperators-3?view=net-9.0) . Those can work with &lt; &gt; 

So I asked to implement with those by looking at DeleteSort. I found that is better to try with various AI models, rather than correcting errors 


For generating tests, I just tell the AI to copy the tests ;-) 

# PR 

There are 2 AI that do my code review: CodeRabbit and Copilot.

It was relevant that I should change this line

```csharp
while (!IsSorted(arr) && arr.Length > 0)

```

And he was right . Checking for length is not necessary - an array of max 1 element is already sorted 

And many others , that I do not agree with, that you can see at [PR 5](https://github.com/ignatandrei/StrangeAndUselessSort/pull/5)

