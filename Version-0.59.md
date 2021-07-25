Jump to [New Features](#new-features)

* Add new HTTP Get method to reset FirstWords cache
* Add new methods to Execute C# to reset Credits and FirstWords
* Remove broadcaster account from top channel point users in GetCredits

***
# New Features

## HTTP Server
I've added a new GET method, ClearFirstWordsCache, this will reset your first words cache

## Execute C# Code
I've gone ahead and added 2 new methods to the C# code that will let you reset the credits and the first words cache.

```csharp
void ResetCredits();
void ResetFirstWords();
```