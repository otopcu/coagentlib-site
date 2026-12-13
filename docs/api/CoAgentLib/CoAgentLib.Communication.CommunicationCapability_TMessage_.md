---
Modified: 2026-12-14
---

[API reference](../index.md) / [CoAgentLib.Runtime](index.md 'index') / [CoAgentLib\.Communication](index.md#CoAgentLib.Communication 'CoAgentLib\.Communication')

# CommunicationCapability&lt;TMessage\> Class

A single agent address and a bounded FIFO shared by transport callbacks and the agent loop\.

```csharp
public abstract class CommunicationCapability<TMessage> : System.IDisposable
    where TMessage : class, CoAgentLib.Communication.IAgentMessage
```

**Type parameters**

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.TMessage'></a>

`TMessage`

Inheritance [System\.Object](https://learn.microsoft.com/en-us/dotnet/api/system.object 'System\.Object') → CommunicationCapability&lt;TMessage\>

Implements [System\.IDisposable](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable 'System\.IDisposable')

## Remarks
The host owns the endpoint\. Dispose closes admission and allows queued messages to drain\.

## Constructors

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.CommunicationCapability(string,int)'></a>

### CommunicationCapability\(string, int\) Constructor

Creates an endpoint with a bounded inbox\.

```csharp
protected CommunicationCapability(string address, int capacity);
```

**Parameters**

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.CommunicationCapability(string,int).address'></a>

`address` [System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

The address of the agent\.

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.CommunicationCapability(string,int).capacity'></a>

`capacity` [System\.Int32](https://learn.microsoft.com/en-us/dotnet/api/system.int32 'System\.Int32')

The maximum number of queued messages\.

## Properties

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.Address'></a>

### CommunicationCapability&lt;TMessage\>\.Address Property

The address of the agent\.

```csharp
public string Address { get; }
```

**Property Value**

[System\.String](https://learn.microsoft.com/en-us/dotnet/api/system.string 'System\.String')

## Methods

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.Close(System.Exception)'></a>

### CommunicationCapability&lt;TMessage\>\.Close\(Exception\) Method

End the session and wake pending readers, optionally reporting a transport failure\.

```csharp
protected void Close(System.Exception? error=null);
```

**Parameters**

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.Close(System.Exception).error'></a>

`error` [System\.Exception](https://learn.microsoft.com/en-us/dotnet/api/system.exception 'System\.Exception')

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.Deliver(TMessage)'></a>

### CommunicationCapability&lt;TMessage\>\.Deliver\(TMessage\) Method

Admit a message without waiting or invoking agent code on the callback thread\.

```csharp
protected CoAgentLib.Communication.DeliveryResult Deliver(TMessage message);
```

**Parameters**

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.Deliver(TMessage).message'></a>

`message` [TMessage](CoAgentLib.Communication.CommunicationCapability_TMessage_.md#CoAgentLib.Communication.CommunicationCapability_TMessage_.TMessage 'CoAgentLib\.Communication\.CommunicationCapability&lt;TMessage\>\.TMessage')

**Returns**

[DeliveryResult](CoAgentLib.Communication.DeliveryResult.md 'CoAgentLib\.Communication\.DeliveryResult')

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.Dispose()'></a>

### CommunicationCapability&lt;TMessage\>\.Dispose\(\) Method

Closes the endpoint\. Queued messages can still be received\.

```csharp
public void Dispose();
```

Implements [Dispose\(\)](https://learn.microsoft.com/en-us/dotnet/api/system.idisposable.dispose 'System\.IDisposable\.Dispose')

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.OnClosed()'></a>

### CommunicationCapability&lt;TMessage\>\.OnClosed\(\) Method

Called once when the endpoint closes\. Override it to release transport resources\.

```csharp
protected virtual void OnClosed();
```

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.ReceiveAsync(System.Threading.CancellationToken)'></a>

### CommunicationCapability&lt;TMessage\>\.ReceiveAsync\(CancellationToken\) Method

Waits for the next message\.

```csharp
public System.Threading.Tasks.ValueTask<TMessage> ReceiveAsync(System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```

**Parameters**

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.ReceiveAsync(System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancels the wait\.

**Returns**

[System\.Threading\.Tasks\.ValueTask&lt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1 'System\.Threading\.Tasks\.ValueTask\`1')[TMessage](CoAgentLib.Communication.CommunicationCapability_TMessage_.md#CoAgentLib.Communication.CommunicationCapability_TMessage_.TMessage 'CoAgentLib\.Communication\.CommunicationCapability&lt;TMessage\>\.TMessage')[&gt;](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.valuetask-1 'System\.Threading\.Tasks\.ValueTask\`1')

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.SendAsync(TMessage,System.Threading.CancellationToken)'></a>

### CommunicationCapability&lt;TMessage\>\.SendAsync\(TMessage, CancellationToken\) Method

Submit to the transport\. This is not an acknowledgement from the recipient\.

```csharp
public System.Threading.Tasks.Task SendAsync(TMessage message, System.Threading.CancellationToken cancellationToken=default(System.Threading.CancellationToken));
```

**Parameters**

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.SendAsync(TMessage,System.Threading.CancellationToken).message'></a>

`message` [TMessage](CoAgentLib.Communication.CommunicationCapability_TMessage_.md#CoAgentLib.Communication.CommunicationCapability_TMessage_.TMessage 'CoAgentLib\.Communication\.CommunicationCapability&lt;TMessage\>\.TMessage')

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.SendAsync(TMessage,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

**Returns**

[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.SendCoreAsync(TMessage,System.Threading.CancellationToken)'></a>

### CommunicationCapability&lt;TMessage\>\.SendCoreAsync\(TMessage, CancellationToken\) Method

Sends a validated message over the transport\.

```csharp
protected abstract System.Threading.Tasks.Task SendCoreAsync(TMessage message, System.Threading.CancellationToken cancellationToken);
```

**Parameters**

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.SendCoreAsync(TMessage,System.Threading.CancellationToken).message'></a>

`message` [TMessage](CoAgentLib.Communication.CommunicationCapability_TMessage_.md#CoAgentLib.Communication.CommunicationCapability_TMessage_.TMessage 'CoAgentLib\.Communication\.CommunicationCapability&lt;TMessage\>\.TMessage')

The message to send\.

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.SendCoreAsync(TMessage,System.Threading.CancellationToken).cancellationToken'></a>

`cancellationToken` [System\.Threading\.CancellationToken](https://learn.microsoft.com/en-us/dotnet/api/system.threading.cancellationtoken 'System\.Threading\.CancellationToken')

Cancels the send\.

**Returns**

[System\.Threading\.Tasks\.Task](https://learn.microsoft.com/en-us/dotnet/api/system.threading.tasks.task 'System\.Threading\.Tasks\.Task')

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.TryReceive(TMessage)'></a>

### CommunicationCapability&lt;TMessage\>\.TryReceive\(TMessage\) Method

Takes the next queued message without waiting\.

```csharp
public bool TryReceive(out TMessage? message);
```

**Parameters**

<a name='CoAgentLib.Communication.CommunicationCapability_TMessage_.TryReceive(TMessage).message'></a>

`message` [TMessage](CoAgentLib.Communication.CommunicationCapability_TMessage_.md#CoAgentLib.Communication.CommunicationCapability_TMessage_.TMessage 'CoAgentLib\.Communication\.CommunicationCapability&lt;TMessage\>\.TMessage')

The message, or null if the inbox is empty\.

**Returns**

[System\.Boolean](https://learn.microsoft.com/en-us/dotnet/api/system.boolean 'System\.Boolean')<br>
True if a message was available\.
