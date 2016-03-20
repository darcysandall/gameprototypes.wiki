# C# Code Style Guide

Visual Studio 2015 already provides some code formatting capability for C#. It can be used with the shortcut Ctrl+K, Ctrl+D. However this formatting is very limited and parts of it will still need to be done manually.

## Curly Brace Positioning

Curly braces should be on the same tab indentation.

```c#
namespace Example
{
    class HelloWorld
    {
        public HelloWorld()
        {
            
        }
    }
}
```
## Conditionals

Single line conditionals don’t need curly braces if they are on the same line.

```c#
if (condition) DoSomething();
```

Multiple line conditionals should have curly braces.

```c#
if (condition)
{
	DoSomething();
}
```

## Switch Statements
Cases in switch statements shouldn’t have curly braces around them.

```c#
switch (condition)
{
	case 1:
		DoSomething();
		break;
	case 2:
		DoSomething();
		break;
	case 3:
		DoSomething();
		break;
	default:
		break;
} 
```

## Enumerations

The name of enumerations and all of its values should be upper camel case.

```c#
enum Example
{
	FirstExample,
	SecondExample,
	ThirdExample,
	ForthExample
} 
```

## Naming

All names should be meaningful and not abbreviated.

### Variables

All variables should be in lower camel case except for const variables and public class variables. Class variables should start with an underscore unless they are public, which then they should be upper camel case.

Private and protected class variable:

```c#
private int _myVariable;
```

Public class variable:

```c#
public int MyVariable;
```

Local variable:

```c#
int myVariable;
```

Constant variable:

```c#
private const int MyVariable = 1;
```

## Method Names

Method names should be upper Camel Case:

```c#
public void MyMethod()
{
}
```

### File Names

File names should be upper camel case and match the name of the class. There should only be one class per file.

## Comments

All comments should adhere to the C# comment style. They are automatically generated in Visual Studio 2015 by pressing ///.

### Class Comments

Class comments to give and overview of what the class is/what is does/how to use it (if necessary).

```c#
/// <summary>
/// Timer.
/// 
// Counts down from a given time in seconds.
/// </summary>
```

### Method Comments

Method comments should explain what the method does and should state the parameters and return values if there are any. Comments are not required for pure getters and setters.

```c#
/// <summary>
/// Query if the timer is running
/// </summary>
/// <returns>True if the timer is running, otherwise false.</returns>
```

```c#
/// <summary>
/// Starts the timer.
/// </summary>
/// <param name="time">The amount of time the timer should run for in seconds.</param>
```

### Variable comments

If a class variable requires a comment it should be on the same line as the variable.

```c#
private float _duration;    // This is the duration of the Timer.
```

### Other comments

Any other comments in the code (single or multi-line) should start with double slash.

```c#
// This is a single line comment.
```

```c#
// This is a multi
// line comment.
```

### TODO’s

Any TODO’s in the comments should match this format and case.

```c#
// TODO: Task that needs to be done in the future.
```







