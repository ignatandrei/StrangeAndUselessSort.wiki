# SAUS - Add Github Actions

Vibe Coding actions was pretty easy - ask for what I need ( build, test, collecting reports ), correcting sometimes the yaml in order to not become too general ( collecting from  src/csharp/\*\*/Reports/\*.html instead of src/csharp/SAUS.Tests/\*\*/Reports/\*.html ) 

So the PR has just 1 file dotnet.yml

# PR 

There are 2 AI that do my code review: CodeRabbit and Copilot.

There were several improvements to the workflow:

1. Add  workflow_dispatch to re-run whenever I want

2. Cancelling concurrent runs

3. Running on Ubuntu instead of Windows (ok , the suggestion was a matrix)

And many others , that I do not agree with, that you can see at [PR 3](https://github.com/ignatandrei/StrangeAndUselessSort/pull/3)
