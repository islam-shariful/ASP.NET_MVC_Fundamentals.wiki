***

### Issue[1]
**Enable-Migrations: The term 'Enable-Migrations' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the spelling of the name, or if a path was included, verify that the path is correct and try again.**
### Solution
* `Install-Package EntityFramework -IncludePrerelease`
* For more, Click [here](https://stackoverflow.com/questions/10411529/package-manager-console-enable-migrations-commandnotfoundexception-only-in-a-spe)

### Issue[2]
**Enable-Migrations: The term 'Enable-Migrations' is not recognized as the name of a cmdlet, function, script file, or operable program. Check the spelling of the name, or if a path was included, verify that the path is correct and try again.**
### Solution
* `Enable-Migrations -ProjectName <YourProjectName> -ContextTypeName <YourContextName>`
* For more, Click [here](https://stackoverflow.com/questions/16497938/ef-5-enable-migrations-no-context-type-was-found-in-the-assembly)

