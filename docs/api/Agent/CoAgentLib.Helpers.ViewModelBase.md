---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Agent](index.md 'index') / [CoAgentLib\.Helpers](index.md#CoAgentLib.Helpers 'CoAgentLib\.Helpers')

# ViewModelBase Class

Base class for view models with property change notification and disposal\.

```csharp
public abstract class ViewModelBase : System.ComponentModel.INotifyPropertyChanged, System.IDisposable
```

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → ViewModelBase

Derived<br>
↳ [Agent](CoAgentLib.Agent.md 'CoAgentLib\.Agent')

Implements [System\.ComponentModel\.INotifyPropertyChanged](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanged 'System\.ComponentModel\.INotifyPropertyChanged'), [System\.IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable 'System\.IDisposable')

## Properties

<a name='CoAgentLib.Helpers.ViewModelBase.DisplayName'></a>

### ViewModelBase\.DisplayName Property

Gets or sets the user\-friendly name of this object\.

```csharp
public virtual string? DisplayName { get; set; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

<a name='CoAgentLib.Helpers.ViewModelBase.ThrowOnInvalidPropertyName'></a>

### ViewModelBase\.ThrowOnInvalidPropertyName Property

Returns whether an exception is thrown, or if Debug\.Fail\(\) is used
when an invalid property name is passed to the VerifyPropertyName method\.
The default value is false, but subclasses used by unit tests might
override this property's getter to return true\.

```csharp
protected virtual bool ThrowOnInvalidPropertyName { protected get; }
```

**Property Value**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')

## Methods

<a name='CoAgentLib.Helpers.ViewModelBase.Dispose()'></a>

### ViewModelBase\.Dispose\(\) Method

Invoked when this object is being removed from the application
and will be subject to garbage collection\.

```csharp
public void Dispose();
```

Implements [Dispose\(\)](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable.dispose 'System\.IDisposable\.Dispose')

<a name='CoAgentLib.Helpers.ViewModelBase.OnDispose()'></a>

### ViewModelBase\.OnDispose\(\) Method

Child classes can override this method to perform
clean\-up logic, such as removing event handlers\.

```csharp
protected virtual void OnDispose();
```

<a name='CoAgentLib.Helpers.ViewModelBase.OnPropertyChanged(string)'></a>

### ViewModelBase\.OnPropertyChanged\(string\) Method

Raises this object's PropertyChanged event\.

```csharp
protected virtual void OnPropertyChanged(string propertyName);
```

**Parameters**

<a name='CoAgentLib.Helpers.ViewModelBase.OnPropertyChanged(string).propertyName'></a>

`propertyName` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The property that has a new value\.

<a name='CoAgentLib.Helpers.ViewModelBase.VerifyPropertyName(string)'></a>

### ViewModelBase\.VerifyPropertyName\(string\) Method

Warns the developer if this object does not have
a public property with the specified name\. This
method does not exist in a Release build\.

```csharp
public void VerifyPropertyName(string propertyName);
```

**Parameters**

<a name='CoAgentLib.Helpers.ViewModelBase.VerifyPropertyName(string).propertyName'></a>

`propertyName` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

## Events

<a name='CoAgentLib.Helpers.ViewModelBase.PropertyChanged'></a>

### ViewModelBase\.PropertyChanged Event

Raised when a property on this object has a new value\.

```csharp
public event PropertyChangedEventHandler? PropertyChanged;
```

Implements [PropertyChanged](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.inotifypropertychanged.propertychanged 'System\.ComponentModel\.INotifyPropertyChanged\.PropertyChanged')

**Event Type**

[System\.ComponentModel\.PropertyChangedEventHandler](https://learn.microsoft.com/en-us/dotnet/api/system.componentmodel.propertychangedeventhandler 'System\.ComponentModel\.PropertyChangedEventHandler')
