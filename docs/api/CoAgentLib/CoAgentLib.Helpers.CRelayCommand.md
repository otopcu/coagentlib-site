---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Helpers](index.md#CoAgentLib.Helpers 'CoAgentLib\.Helpers')

# CRelayCommand Class

Connects a command source such as a button to an action and an optional availability check\.

```csharp
public class CRelayCommand : System.Windows.Input.ICommand
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → CRelayCommand

Implements [System\.Windows\.Input\.ICommand](https://learn.microsoft.com/en-us/dotnet/api/system.windows.input.icommand 'System\.Windows\.Input\.ICommand')

## Constructors

<a name='CoAgentLib.Helpers.CRelayCommand.CRelayCommand(System.Action_object_)'></a>

### CRelayCommand\(Action&lt;object\>\) Constructor

Creates a command that is always enabled\.

```csharp
public CRelayCommand(System.Action<object?> execute);
```

**Parameters**

<a name='CoAgentLib.Helpers.CRelayCommand.CRelayCommand(System.Action_object_).execute'></a>

`execute` [System\.Action&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.action-1 'System\.Action\`1')[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.action-1 'System\.Action\`1')

Receives the parameter supplied by the command source\.

**Exceptions**

[System\.ArgumentNullException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentnullexception 'System\.ArgumentNullException')<br>
The action is null\.

<a name='CoAgentLib.Helpers.CRelayCommand.CRelayCommand(System.Action_object_,System.Predicate_object_)'></a>

### CRelayCommand\(Action&lt;object\>, Predicate&lt;object\>\) Constructor

Creates a command whose availability can depend on the parameter or view model state\.

```csharp
public CRelayCommand(System.Action<object?> execute, System.Predicate<object?>? canExecute);
```

**Parameters**

<a name='CoAgentLib.Helpers.CRelayCommand.CRelayCommand(System.Action_object_,System.Predicate_object_).execute'></a>

`execute` [System\.Action&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.action-1 'System\.Action\`1')[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.action-1 'System\.Action\`1')

Receives the parameter supplied by the command source\.

<a name='CoAgentLib.Helpers.CRelayCommand.CRelayCommand(System.Action_object_,System.Predicate_object_).canExecute'></a>

`canExecute` [System\.Predicate&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.predicate-1 'System\.Predicate\`1')[System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.predicate-1 'System\.Predicate\`1')

Determines availability\. A null predicate enables the command for every parameter\.

**Exceptions**

[System\.ArgumentNullException](https://learn.microsoft.com/en-us/dotnet/api/system.argumentnullexception 'System\.ArgumentNullException')<br>
The action is null\.

## Methods

<a name='CoAgentLib.Helpers.CRelayCommand.CanExecute(object)'></a>

### CRelayCommand\.CanExecute\(object\) Method

Evaluates availability using the current state\.

```csharp
public bool CanExecute(object? parameter);
```

**Parameters**

<a name='CoAgentLib.Helpers.CRelayCommand.CanExecute(object).parameter'></a>

`parameter` [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')

The proposed command argument, which may be null\.

Implements [CanExecute\(object\)](https://learn.microsoft.com/en-us/dotnet/api/system.windows.input.icommand.canexecute#system-windows-input-icommand-canexecute(system-object) 'System\.Windows\.Input\.ICommand\.CanExecute\(System\.Object\)')

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

<a name='CoAgentLib.Helpers.CRelayCommand.Execute(object)'></a>

### CRelayCommand\.Execute\(object\) Method

Invokes the action directly\. Programmatic callers should check CanExecute first\.

```csharp
public void Execute(object? parameter);
```

**Parameters**

<a name='CoAgentLib.Helpers.CRelayCommand.Execute(object).parameter'></a>

`parameter` [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object')

The argument to pass to the action, which may be null\.

Implements [Execute\(object\)](https://learn.microsoft.com/en-us/dotnet/api/system.windows.input.icommand.execute#system-windows-input-icommand-execute(system-object) 'System\.Windows\.Input\.ICommand\.Execute\(System\.Object\)')

<a name='CoAgentLib.Helpers.CRelayCommand.NotifyCanExecuteChanged()'></a>

### CRelayCommand\.NotifyCanExecuteChanged\(\) Method

Notifies subscribers synchronously on the calling thread after a state change\.

```csharp
public void NotifyCanExecuteChanged();
```

## Events

<a name='CoAgentLib.Helpers.CRelayCommand.CanExecuteChanged'></a>

### CRelayCommand\.CanExecuteChanged Event

Signals that command sources should query availability again\.

```csharp
public event EventHandler? CanExecuteChanged;
```

Implements [CanExecuteChanged](https://learn.microsoft.com/en-us/dotnet/api/system.windows.input.icommand.canexecutechanged 'System\.Windows\.Input\.ICommand\.CanExecuteChanged')

**Event Type**

[System\.EventHandler](https://learn.microsoft.com/en-us/dotnet/api/system.eventhandler 'System\.EventHandler')
