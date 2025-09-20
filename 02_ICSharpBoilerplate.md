# SAUS - CSharp Boilerplate

I have already fixed ideas about how to implement a package in C# . I need a NuGet package and a test - LightBDD is my favorite, it allows me to read the tests output as HTML reports.

# PR 

There are 2 AI that do my code review: CodeRabbit and Copilot.

In the PR review they discovered many things. The ones that I agree with are : 

1. Not good defaults in csproj 
```xml
 <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
 <ImplicitUsings>enable</ImplicitUsings>
 <Nullable>enable</Nullable>
 <IsPackable>false</IsPackable>
 ```

2. Not referencing  SUT  in tests 

3. Prefer async tests

And many others , that I do not agree with, that you can see at [PR 1](https://github.com/ignatandrei/StrangeAndUselessSort/pull/1)

