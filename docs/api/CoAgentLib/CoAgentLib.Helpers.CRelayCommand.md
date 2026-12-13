---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Helpers](index.md#CoAgentLib.Helpers 'CoAgentLib\.Helpers')

# CRelayCommand Class

Acquire command whose sole purpose is to
relay its functionality to other
objects by invoking delegates\. The
default return value for the CanExecute
method is 'true'\.

```csharp
public class CRelayCommand : System.Windows.Input.ICommand
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → CRelayCommand

Implements [System\.Windows\.Input\.ICommand](https://learn.microsoft.com/en-us/dotnet/api/system.windows.input.icommand 'System\.Windows\.Input\.ICommand')

## Constructors

<a name='CoAgentLib.Helpers.CRelayCommand.CRelayCommand(System.Action_object_)'></a>

### CRelayCommand\(Action&lt;object\>\) Constructor

Creates a new command that can always execute\.

```csharp
public CRelayCommand(System.Action<object?> execute);
```

**Parameters**

<a name='CoAgentLib.Helpers.CRelayCommand.CRelayCommand(System.Action_object_).execute'></a>

`execute` [System\.Action&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.action-1 'System\.Action\`1')[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.action-1 'System\.Action\`1')

The execution logic\.

<a name='CoAgentLib.Helpers.CRelayCommand.CRelayCommand(System.Action_object_,System.Predicate_object_)'></a>

### CRelayCommand\(Action&lt;object\>, Predicate&lt;object\>\) Constructor

Creates a new command\.

```csharp
public CRelayCommand(System.Action<object?> execute, System.Predicate<object?>? canExecute);
```

**Parameters**

<a name='CoAgentLib.Helpers.CRelayCommand.CRelayCommand(System.Action_object_,System.Predicate_object_).execute'></a>

`execute` [System\.Action&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.action-1 'System\.Action\`1')[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.action-1 'System\.Action\`1')

The execution logic\.

<a name='CoAgentLib.Helpers.CRelayCommand.CRelayCommand(System.Action_object_,System.Predicate_object_).canExecute'></a>

`canExecute` [System\.Predicate&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.predicate-1 'System\.Predicate\`1')[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.predicate-1 'System\.Predicate\`1')

The execution status logic\.

## Methods

<a name='CoAgentLib.Helpers.CRelayCommand.CanExecute(object)'></a>

### CRelayCommand\.CanExecute\(object\) Method

Checks whether the command can execute\.

```csharp
public bool CanExecute(object? parameter);
```

**Parameters**

<a name='CoAgentLib.Helpers.CRelayCommand.CanExecute(object).parameter'></a>

`parameter` [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')

The command parameter\.

Implements [CanExecute\(object\)](https://learn.microsoft.com/en-us/dotnet/api/system.windows.input.icommand.canexecute#system-windows-input-icommand-canexecute(system-object) 'System\.Windows\.Input\.ICommand\.CanExecute\(System\.Object\)')

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.Helpers.CRelayCommand.Execute(object)'></a>

### CRelayCommand\.Execute\(object\) Method

Runs the command\.

```csharp
public void Execute(object? parameter);
```

**Parameters**

<a name='CoAgentLib.Helpers.CRelayCommand.Execute(object).parameter'></a>

`parameter` [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')

The command parameter\.

Implements [Execute\(object\)](https://learn.microsoft.com/en-us/dotnet/api/system.windows.input.icommand.execute#system-windows-input-icommand-execute(system-object) 'System\.Windows\.Input\.ICommand\.Execute\(System\.Object\)')

<a name='CoAgentLib.Helpers.CRelayCommand.NotifyCanExecuteChanged()'></a>

### CRelayCommand\.NotifyCanExecuteChanged\(\) Method

Asks command sources to re\-evaluate whether the command can execute\.

```csharp
public void NotifyCanExecuteChanged();
```

## Events

<a name='CoAgentLib.Helpers.CRelayCommand.CanExecuteChanged'></a>

### CRelayCommand\.CanExecuteChanged Event

Raised when the result of CanExecute may have changed\.

```csharp
public event EventHandler? CanExecuteChanged;
```

Implements [CanExecuteChanged](https://learn.microsoft.com/en-us/dotnet/api/system.windows.input.icommand.canexecutechanged 'System\.Windows\.Input\.ICommand\.CanExecuteChanged')

**Event Type**

[System\.EventHandler](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler 'System\.EventHandler')
