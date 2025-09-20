# SAUS - EmptySort

The most simple sort is the one that returns nothing - known as HitlerSort or EmptySort

This is the code
```csharp
/// <summary>
/// Returns an empty array, regardless of input.
/// </summary>
public static T[] HitlerSort<T>(T[] input)
{
    return Array.Empty<T>();
}
```

The AI generated the code and the tests . However, for strange reasons, running test give one strange error , so I moved from MSTest3 to TUnit tests.


# PR 

There are 2 AI that do my code review: CodeRabbit and Copilot.

In the PR review they discovered many things. The most important was that the async / await pattern was forgotten , the original was

```csharp 
public void HitlerSort_returns_empty_for_nonempty_array()
{
     Runner.RunScenarioAsync(

```

And now it is changed to :

```csharp 
public async Task HitlerSort_returns_empty_for_nonempty_array()
{
    await Runner.RunScenarioAsync(

```

And I have verified that it works , making the test incorrect!

And many others , that I do not agree with, that you can see at [PR 2](https://github.com/ignatandrei/StrangeAndUselessSort/pull/2)

