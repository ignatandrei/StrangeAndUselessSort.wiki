# SAUS - Monkey sort

Start implementing the new strange and useless sort - the Monkey sort - the one that shuffles the array 

As for DeleteSort the AI started implementing this  code, based on IComparable
```csharp
public static T[] MonkeySort<T>(T[] input) where T : IComparable<T>
{
    if (input == null || input.Length == 0)
        return Array.Empty<T>();
    var arr = input.ToArray();
    var rng = new Random();
    //int attempts = 0;
    while (!IsSorted(arr))
    {
        // Fisher-Yates shuffle
        for (int i = arr.Length - 1; i > 0; i--)
        {
            int j = rng.Next(i + 1);
            (arr[i], arr[j]) = (arr[j], arr[i]);
        }
        //attempts++;
        // Optional: Prevent infinite loop for huge arrays
        //if (attempts > 1000000) break;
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

It was relevant that I should change this line:


```csharp

await Assert.That(resultArray!.OrderBy(x => x).ToArray()).IsEquivalentTo(expected.OrderBy(x => x).ToArray());


```

And he was right : 

The test assertion sorts both arrays before comparison, which means it will pass even if MonkeySort fails to sort the array correctly. This defeats the purpose of testing the sorting algorithm. 

And many others , that I do not agree with, that you can see at [PR 6](https://github.com/ignatandrei/StrangeAndUselessSort/pull/6)

