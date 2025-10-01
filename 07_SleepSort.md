# SAUS - Sleep sort

Start implementing the new strange and useless sort - the Sleep sort - the one that starts a Task for so many seconds as the number. 

```csharp
    public static async Task<T[]> SleepSortWithISignedNumber<T>(T[] input) where T : System.Numerics.ISignedNumber<T>
    {
        if (input == null || input.Length == 0)
            return Array.Empty<T>();
        var results = new List<T>();
        var tasks = new List<Task>(input.Length+1);
        var locker = new object();
        foreach (var value in input)
        {
            int seconds = Convert.ToInt32(value);
            if (seconds < 0) seconds = 0;
            tasks.Add(Task.Run(async () => {
                await Task.Delay(seconds * 1000);
                lock (locker)
                {
                    results.Add(value);
                }
            }));
        }
        await Task.WhenAll(tasks);
        return results.ToArray();
    }

```

The AI generated the code and the tests . I have added the capacity for List - in order to not have the array re-dimensioned... 


# PR 

There are 2 AI that do my code review: CodeRabbit and Copilot.

Again, they corrected this

```csharp
 await Assert.That(resultArray!.OrderBy(x => x).ToArray()).IsEquivalentTo(expected.OrderBy(x => x).ToArray());
```
And he was right : 

The test assertion sorts both arrays before comparison, which means it will pass even if MonkeySort fails to sort the array correctly. This defeats the purpose of testing the sorting algorithm. 

And many others , that I do not agree with, that you can see at [PR 7](https://github.com/ignatandrei/StrangeAndUselessSort/pull/7)

