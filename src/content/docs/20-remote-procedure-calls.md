---
title: Remote Procedure Calls
description: Developing event based applications in FastEndpoints is highly performant and convenient to use.
group: messaging
---

# Remote Procedure Calls With gRPC

## Remote Command Bus

It's possible to have [command classes](command-bus#_1-define-a-command) live in one server and their respective [handler classes](command-bus#_2-define-a-command-handler) located in a completely different remote server. When commands are executed, they go over the wire to the relevant remote server that hosts the handler. Once the handler execution completes, the result is brought back to the requesting server transparently as if it was an in-process call. Do however keep in mind that you'll be paying a slight performance penalty incurred by network latency and DTO serialization.

This feature is based on the [gRPC for .NET](https://github.com/grpc/grpc-dotnet) package. By default, the communication channel is insecure (unencrypted) for ease of development and transient network errors cause the operations to be automatically retried. See the default channel options [here](https://github.com/FastEndpoints/FastEndpoints/blob/main/Src/Messaging/Messaging.Remote.Core/Client/RemoteConnectionCore.cs#L34-L55). Make sure to [set up TLS](https://github.com/FastEndpoints/RPC-With-Auth-Demo/blob/main/Source/Server/Program.cs#L13-L23) for the server (that hosts the handlers) as described [here](https://learn.microsoft.com/en-us/aspnet/core/grpc/aspnetcore?view=aspnetcore-8.0&tabs=visual-studio#tls) when deploying to production if the servers are not located in the same internal network/vnet. Ideally for speedy communication, consider placing all the servers in the same local network instead of making them communicate over the internet.

### Project Setup

Instead of the traditional gRPC **.proto** files, our contract is simply defined by a **Command** & **Result** DTO combo. Typically you'd have a multi-project solution with at least 3 projects.

1. **Contracts** - Where the command and result DTOs reside.
2. **Server** - Where the command handlers are hosted.
3. **Client** - Where the command execution is initiated.

### The Shared Contracts Project

This project contains only the command/result DTOs such as these:

```cs
public class CreateOrderCommand : ICommand<CreateOrderResult>
{
    public int OrderId { get; set; }
    public string CustomerName { get; set; }
}

public class CreateOrderResult
{
    public string Message { get; set; }
}
```

This project only needs to reference FastEndpoints core messaging library:

```xml

<ItemGroup>
    <PackageReference Include="FastEndpoints.Messaging.Core" Version="7.*"/>
</ItemGroup>
```

### The Handler Server Project

This project hosts the command handlers served via Kestrel as gRPC endpoints and it needs to reference the **Contracts** project as well as the FastEndpoints remote messaging library (**net10.0+).

```xml

<ItemGroup>
    <ProjectReference Include="..\Contracts\Contracts.csproj"/>
    <PackageReference Include="FastEndpoints.Messaging.Remote" Version="7.*"/>
</ItemGroup>
```

Implement the handler like this:

```cs
public sealed class CreateOrderHandler : ICommandHandler<CreateOrderCommand, CreateOrderResult>
{
    public Task<CreateOrderResult> ExecuteAsync(CreateOrderCommand cmd, CancellationToken _)
    {
        return Task.FromResult(new CreateOrderResult()
        {
            Message = $"Order {cmd.OrderId} created for {cmd.CustomerName}"
        });
    }
}
```

Add the handler server middleware to the ASP.Net pipeline and map/register the individual handlers as shown below:

```cs
var bld = WebApplication.CreateBuilder();

// Accept only HTTP/2 to allow insecure connections for development.
bld.WebHost.ConfigureKestrel(o => o.ListenLocalhost(6000, o => o.Protocols = HttpProtocols.Http2));

bld.AddHandlerServer();

var app = bld.Build();

app.MapHandlers(h =>
{
    h.Register<CreateOrderCommand, CreateOrderHandler, CreateOrderResult>();
});

app.Run();
```

### Client / Command Initiator Project

This application (**net10.0 or net11.0**) would also need to reference both the **Contracts** project as well as FastEndpoints remote messaging library like so:

```xml

<ItemGroup>
    <ProjectReference Include="..\Contracts\Contracts.csproj"/>
    <PackageReference Include="FastEndpoints.Messaging.Remote" Version="7.*"/>
</ItemGroup>
```

Map the remote handler server by specifying it's address and register the commands for that remote connection as shown below:

```cs
var bld = WebApplication.CreateBuilder();
var app = bld.Build();
app.MapRemote("http://localhost:6000", c =>
{
    c.Register<CreateOrderCommand, CreateOrderResult>();
});
```

:::admonition type=info
A particular type of command can only be associated with a single remote connection (handler server).
I.e. if you register the same command inside of multiple **MapRemote(...)** calls, only the last call will be effective.
:::

You are then able to execute the command as you typically do using the appropriately named **RemoteExecuteAsync()** extension method like so:

```cs
var result = await new CreateOrderCommand
{
    OrderId = 1001,
    CustomerName = "Holly Simms"
}
.RemoteExecuteAsync();
```

### Voila!

That's all there's to it. No need for .proto file creation, service classes or decorating properties of DTOs with attributes. This RPC functionality is mainly geared towards easily moving parts of your FastEndpoints monoliths out to remote servers as microservices (initially without a message broker) or for any other synchronous messaging needs.

With a bit of extra configuration it would be possible to enable a handler server to accept incoming gRPC requests/commands from many hundreds of clients (.Net only - end users who would be the initiators of the commands). You'd be configuring [authentication & authorization](https://github.com/FastEndpoints/RPC-With-Auth-Demo) as described [here,](https://learn.microsoft.com/en-us/aspnet/core/grpc/authn-and-authz?view=aspnetcore-8.0) but it's recommended to just use FE REST Endpoints instead for this purpose.

Blazor Wasm applications in the browser can initiate command executions, but requires a slightly different configuration. See [this project](https://github.com/FastEndpoints/Blazor-Wasm-Remote-Messaging-Demo/) for an example.

### Client Streaming & Server Streaming

As with typical gRPC, it's possible to send a stream of items/DTOs to the handler server and get back a result once the stream ends with **Client Streaming**.

With **Server Streaming**, the client sends a single command to the handler server and gets back a continuous stream of results.

A server stream call starts when you begin enumerating the results, and each enumeration starts a new call. Stopping the enumeration early (e.g. with **break** or an exception) or cancelling the token cancels the call on the server. A client stream call is cancelled on the server if your item stream throws, and the token you pass to **RemoteExecuteAsync()** is also passed to the item stream. In both cases, cancellation surfaces as an **RpcException** with a **Cancelled** status code.

Samples of both and the full source code of the above example can be found on [GitHub](https://github.com/FastEndpoints/Remote-Procedure-Call-Demo).

### Duplex (Bi-Directional) Streaming

With **Duplex Streaming**, the client sends a stream of items to the handler server and receives a stream of results at the same time. Both streams stay open together, so the handler can reply to each item while more items are still arriving. Mark the item type with **IDuplexStreamCommand<TResult>** and implement the handler with **IDuplexStreamCommandHandler<TCommand, TResult>**:

```cs |title=Contracts.cs
public class Ping : IDuplexStreamCommand<Pong>
{
    public int Number { get; set; }
}

public class Pong
{
    public int Number { get; set; }
}
```

```cs |title=PingHandler.cs
using System.Runtime.CompilerServices;

public sealed class PingHandler : IDuplexStreamCommandHandler<Ping, Pong>
{
    public async IAsyncEnumerable<Pong> ExecuteAsync(IAsyncEnumerable<Ping> stream,
                                                     [EnumeratorCancellation] CancellationToken ct)
    {
        await foreach (var ping in stream.WithCancellation(ct))
            yield return new() { Number = ping.Number };
    }
}
```

Register the handler on the server and the command on the client:

```cs
// handler server
app.MapHandlers(h => h.RegisterDuplexStream<Ping, PingHandler, Pong>());

// client
app.MapRemote("http://localhost:6000", c => c.RegisterDuplexStream<Ping, Pong>());
```

Then execute it from the client with the **RemoteExecuteDuplexAsync()** extension method. Both type arguments need to be specified:

```cs
IAsyncEnumerable<Ping> pings = GetPings();

await foreach (var pong in pings.RemoteExecuteDuplexAsync<Ping, Pong>(ct))
    Console.WriteLine(pong.Number);
```

The call starts when you begin enumerating the results. It ends when the handler's result stream ends, even if the client still has items to send. Stopping the enumeration early (e.g. with **break**) or cancelling the token cancels the call on the server. Cancellation surfaces as an **RpcException** with a **Cancelled** status code, the same as the other RPC types. If the client's item stream throws, the call is aborted and that exception is rethrown to the caller. The item stream isn't awaited once the call ends, so an item stream that ignores the cancellation token keeps running in the background until it finishes on its own.

If the client needs to send items based on the results it receives (e.g. a request/reply conversation), feed the input from a **Channel<T>** and write to it from inside the **await foreach** loop.

:::admonition type=info
Duplex streaming (like client streaming) requires HTTP/2 and isn't supported over gRPC-Web. It can't be used from Blazor Wasm applications in the browser, or from connections made with **MapRemoteCore()** unless you supply an HTTP/2 capable **HttpHandler** via the channel options.
:::

### Setting Client/Channel Options

[GrpcChannelOptions](https://learn.microsoft.com/en-us/aspnet/core/grpc/configuration?view=aspnetcore-8.0#configure-client-options) can be specified at startup like so:

```cs
app.MapRemote("http://localhost:6000", c =>
{
    c.ChannelOptions.MaxRetryAttempts = 5;
    c.ChannelOptions.HttpHandler = new() { ... };
    c.ChannelOptions.ServiceConfig = new() { ... };
});
```

### Client Call Options

[CallOptions](https://github.com/grpc/grpc-dotnet/blob/5fffc489f779a897b52679dfec1df02124268e83/src/Grpc.Core.Api/CallOptions.cs#L42-L47) can be handed to the **RemoteExecuteAsync()** method like so:

```cs
var result = await new MyCommand
{
    ...
}
.RemoteExecuteAsync(new CallOptions(...));
```

### Binary Serializer

[MessagePack](https://github.com/neuecc/MessagePack-CSharp#messagepack-for-c-net-net-core-unity-xamarin) binary serialization is used by default (instead of Protobuf) with it's contractless resolver (eliminates the need for annotating properties) together with Lz4BlockArray compression to (de)serialize commands/results. The wire format is pluggable however, which is what makes [gRPC reflection](#grpc-reflection) possible.

### Testing Remote Commands

The **FastEndpoints.Messaging.Remote.Testing** package exposes the same command receiver pattern for remote command tests. Register the receiver with **RegisterTestCommandReceivers()** and resolve it with **GetTestCommandReceiver<TCommand>()** to assert that a command reached the handler server. See [capturing commands & events](integration-unit-testing#capturing-commands-events) in the testing docs for the general usage pattern.

### gRPC Reflection

Standard [gRPC server reflection](https://grpc.io/docs/guides/reflection/) can be enabled so that tooling such as **grpcurl** and **Postman** is able to discover and describe your command handlers without a hand-authored **.proto** file. Any protoc/buf toolchain can then generate clients for non-dotnet consumers, which is otherwise the main friction point of the MessagePack wire format.

Reflection publishes a Protobuf schema, so it requires the handler server to be speaking Protobuf instead of the default MessagePack. Install the **FastEndpoints.Messaging.Remote.Reflection** package and opt in:

```csharp |title=Server/Program.cs
bld.AddHandlerServer(marshaller: new ProtobufMarshallerFactory());
bld.Services.AddHandlerReflection();

var app = bld.Build();
app.MapHandlers(h => h.Register<GetFullName, GetFullNameHandler, FullNameResult>());
app.MapHandlerReflection();
app.Run();
```

The client has to speak the same wire format. Set it before registering any command, as each registration captures the format at that moment:

```csharp |title=Client/Program.cs
app.MapRemote("http://localhost:6000", c =>
{
    c.MarshallerFactory = new ProtobufMarshallerFactory();
    c.Register<GetFullName, FullNameResult>();
});
```

Your commands and results need no Protobuf annotations. Their public properties are mapped alphabetically and numbered from 1, mirroring the contractless shape of the MessagePack format. The descriptors that reflection publishes are generated from the very same model that serializes the wire, so the schema can't drift from the bytes.

```sh
grpcurl -plaintext localhost:6000 list
grpcurl -plaintext -d '{"FirstName":"johnny"}' localhost:6000 MyApp.GetFullName/Execute
```

#### Field Number Stability

The attribute-free numbering is positional. Adding, removing or renaming a property renumbers everything after it, which silently breaks clients generated from an older schema. If a contract has to survive changes, annotate it and pin the numbers yourself. An explicit contract is honored as authored:

```csharp
[ProtoContract]
public class GetFullName : ICommand<FullNameResult>
{
    [ProtoMember(1)]
    public string FirstName { get; set; }

    [ProtoMember(2)]
    public string LastName { get; set; }
}
```

#### Things To Note

- **Security:** as with the stock **MapGrpcReflectionService()**, the reflection endpoints are anonymous. Your handlers keep their own auth, so nobody can execute anything they couldn't before, but the published schema is readable by anyone who can reach the port. Chain **.RequireAuthorization()** on what **MapHandlerReflection()** returns to restrict it.
- **Unsupported property types (descriptors):** `DateTime`, `DateOnly`, `TimeOnly`, `TimeSpan`, `decimal`, `Guid` and `Uri` properties are not described yet. Such a command is simply left out of the reflection listing with a warning logged; the handler itself still executes normally via protobuf-net.
- **Unsupported property types (wire):** `DateTimeOffset`, `Half`, `Int128`, `UInt128`, `Version`, `object`, `JsonElement`, `JsonDocument`, `StringBuilder`, `TimeZoneInfo`, `IPAddress`, `Exception` (and subclasses), `Stream`/`MemoryStream`, and similar BCL specials have no safe attribute-free mapping. Marshaller creation fails at handler bind / client `Register` instead of silently dropping or hollowing values. Prefer a supported type (e.g. `DateTime` UTC, `string`/`byte[]` for open JSON) or an explicit `[ProtoContract]` surrogate.

---

## Remote Pub/Sub Event Queues

Please refer to the **Command Bus** section above for an introduction to the gRPC implementation in FastEndpoints. This section only describes the event queuing system that employs the same underlying gRPC machinery.

### Event Bus Vs. Event Queue

Even though the two patterns may look similar due to the use of the same interfaces (**IEvent** & **IEventHandler<TEvent>**), they behave quite differently.

#### Event Bus (In Process):

When events are published, the corresponding handlers(subscribers) are executed in-line/synchronously within the same process and there's no application/network boundary to cross. Each event that's published waits until the handler completes processing the event (unless otherwise instructed). If there's an exception thrown by the handler, the event publisher/initiator can catch and handle it.

#### Event Queue (Remote):

Due to the disconnected nature of the event publisher & subscribers, it is not possible to do the handler executions synchronously/in-line in a performant manner.

Instead, both the publisher and subscribers have their own internal/in-memory queues (by default). When an event gets published, it gets added to the internal queue for later distribution to the subscribers. The events are seamlessly streamed to the subscribers and the handlers located on the subscribers only get executed if/when the events are finally received by them (usually in a matter of milliseconds).

If there are transient network communication issues, the operations are automatically retried in order to deliver the events to all subscribers without losing/missing any events.

It is not possible for the publisher to know which subscribers successfully executed the handlers or if they were even executed at all. Basically this is a **"best effort"** fire-n-forget asynchronous event broadcasting system. You will have to establish out-of-band communication with the subscribers if you want to check the status/progress of the handler executions. An appropriate RPC command option described above can be used for this purpose.

:::admonition type=warning
Since both publishers & subscribers hold pending events in memory (**by default**), it is possible to lose events if the processes are killed/restarted while there are pending operations or if the internal queues get overflowed due to slow processing of handlers/subscribers.

<p class="p-4">
    <b>Bottom Line:</b> If you need a reliable event broadcasting system, either use a dedicated message broker or implement a custom storage provider for event persistence as described <a href="#reliable-event-queues-with-persistence">here</a>. If using the default in-memory storage provider, use it only as the means of transport/distribution of events to the remote nodes and create some sort of job queue system around it so that losing events is acceptable.
</p>
:::

### Setup & Usage

Similarly to the RPC Command Bus described above, you'd typically be using a multi-project solution with at least 3 projects.

#### Shared Contracts Project

Create the event DTO/model class by marking it with the **IEvent** interface:

```cs
public sealed class SomethingHappened : IEvent
{
    public int Id { get; set; }
    public string Description { get; set; }
}
```

#### Event Publisher Project (gRPC Server)

Setup the gRPC server and register an event hub for **SomethingHappened** event.

```cs
var bld = WebApplication.CreateBuilder();
bld.WebHost.ConfigureKestrel(o => o.ListenLocalhost(6000, o => o.Protocols = HttpProtocols.Http2));
bld.AddHandlerServer();

var app = bld.Build();
app.MapHandlers(h =>
{
    h.RegisterEventHub<SomethingHappened>();
});
app.Run()
```

#### Event Subscriber Project (gRPC Client)

Create the event handler by implementing **IEventHandler<TEvent>** interface.

```cs
internal class WhenSomethingHappens : IEventHandler<SomethingHappened>
{
    private readonly ILogger<WhenSomethingHappens> _logger;

    public WhenSomethingHappens(ILogger<WhenSomethingHappens> logger)
    {
        _logger = logger;
    }

    public Task HandleAsync(SomethingHappened evnt, CancellationToken ct)
    {
        _logger.LogInformation("{number} - {description}", evnt.Id, evnt.Description);
        return Task.CompletedTask;
    }
}
```

Map the remote connection to the server/publisher and subscribe to the broadcast.

```cs
var bld = WebApplication.CreateBuilder();
var app = bld.Build();

app.MapRemote("http://localhost:6000", c =>
{
    c.Subscribe<SomethingHappened, WhenSomethingHappens>();
});
app.Run()
```

#### Known Subscriber IDs

If you need the hub to start queuing events for a subscriber before it ever connects, supply an explicit **subscriber ID** on the client and register that same ID on the hub:

```cs
app.MapRemote("http://localhost:6000", c =>
{
    c.SubscribeWithExplicitId<SomethingHappened, WhenSomethingHappens>("worker-a");
});
```

If several subscriptions on the same remote connection should use the same explicit ID, set it once on the connection instead:

```cs
app.MapRemote("http://localhost:6000", c =>
{
    c.SubscriberID = "worker-a";
    c.Subscribe<SomethingHappened, WhenSomethingHappens>();
});
```

Register the same ID with the hub by passing it to **RegisterEventHub(...)**:

```cs
app.MapHandlers(h =>
{
    h.RegisterEventHub<SomethingHappened>(["worker-a"]);
});
```

If you subscribe to a hub without providing an explicit ID, a stable ID is generated automatically. However, the hub only recognizes these subscribers once they connect. To ensure the hub stores events for a subscriber while it is offline, you must manually define a subscriber ID on both the client and the hub. While this requires manual upkeep, it is the only way to guarantee delivery of all events unless subscribers are active before the hub starts.

#### Broadcast/Publish Events On the Server

Once everything is wired up as above, now all that's left to do is publish events like below from the server:

```cs
new SomethingHappened
{
    Id = 1,
    Description = "I am a test event!"
}
.Broadcast();
```

The full source code for the above examples are available on [this GitHub repo](https://github.com/FastEndpoints/Remote-Procedure-Call-Demo).

Blazor Wasm applications in the browser can be made an event subscriber, but requires a slightly different configuration. See [this project](https://github.com/FastEndpoints/Blazor-Wasm-Remote-Messaging-Demo/) for an example.

### Reliable Event Queues With Persistence

As explained above, the default in-memory event queue storage provider may cause some events to be lost in **exceptional** circumstances, which is a typical weakness of event queues without persistence.

At the expense of overhead incurred for disk/database access, it's quite simple to add persistence by implementing your own event storage providers for both the subscribers and publishers.

#### Publisher Persistence

First, define an event storage record entity by implementing the interface [IEventStorageRecord](https://github.com/FastEndpoints/FastEndpoints/blob/main/Src/Messaging/Messaging.Remote.Core/Common/Storage/IEventStorageRecord.cs) such as [this example](https://github.com/FastEndpoints/Event-Queues-Demo/blob/main/Source/Server/EventRecord.cs).

Then, create an implementation of [IEventHubStorageProvider](https://github.com/FastEndpoints/FastEndpoints/blob/main/Src/Messaging/Messaging.Remote/Server/Events/Storage/IEventHubStorageProvider.cs) such as [this example](https://github.com/FastEndpoints/Event-Queues-Demo/blob/main/Source/Server/HubStorageProvider.cs) for MongoDB.

Next, specify your implementations at startup setting them as generic parameters to the **MapHandlers** call:

```cs
app.MapHandlers<EventRecord, HubStorageProvider>(h =>
{
    h.RegisterEventHub<SomethingHappened>();
});
```

If the hub should start storing events for subscribers before they first connect, configure a known list of explicit subscriber IDs on the server:

```cs
app.MapHandlers<EventRecord, HubStorageProvider>(h =>
{
    h.RegisterEventHub<SomethingHappened>(["worker-a", "worker-b"]);
});
```

Those IDs must match the **subscriberID** values used by the clients. Known subscribers start receiving queued events from app startup onward even if they have not connected yet, subject to the normal event record expiration window. This configuration is not supported for [round-robin hubs](#round-robin-mode) because round-robin delivery only targets currently connected subscribers.

#### Subscriber Persistence

Similarly to a publisher, you'd be implementing a storage entity model by implementing [IEventStorageRecord](https://github.com/FastEndpoints/FastEndpoints/blob/main/Src/Messaging/Messaging.Remote.Core/Common/Storage/IEventStorageRecord.cs) such as [this example](https://github.com/FastEndpoints/Event-Queues-Demo/blob/main/Source/Client/EventRecord.cs).

As well as a storage provider by implementing [IEventSubscriberStorageProvider](https://github.com/FastEndpoints/FastEndpoints/blob/main/Src/Messaging/Messaging.Remote.Core/Client/Events/Storage/IEventSubscriberStorageProvider.cs) such as [this example](https://github.com/FastEndpoints/Event-Queues-Demo/blob/main/Source/Client/SubscriberStorageProvider.cs) for MongoDB.

Your implementations for the subscriber event storage can be specified like so at startup:

```cs
bld.Services.AddEventSubscriberStorageProvider<EventRecord, SubscriberStorageProvider>();
```

Now, pending events will not be held in memory and in case of interruptions, things will be picked up from where they left off.

If using EF Core as the ORM, [see here](https://gist.github.com/dj-nitehawk/02420788fb0a72c4be4752be8bd4c40b) how to configure it to support storing event storage entities.

#### Delivery Acknowledgements

Enable delivery acknowledgements when you want the hub to wait until an event is safely stored by the subscriber before marking it complete. The subscriber then runs **HandleAsync** independently, so an acknowledgement confirms storage, while handler execution happens separately.

To enable this with your persistence provider:

1. Implement **IEventHubDeliveryAck&lt;TStorageRecord&gt;** on the hub storage provider and **IEventSubscriberDeliveryAck&lt;TStorageRecord&gt;** on the subscriber storage provider. These interfaces extend the storage provider interfaces used above, so your **MapHandlers** and **AddEventSubscriberStorageProvider** registrations stay the same.
2. Have your subscriber's storage record implement **IEventDeliveryAckStorageRecord** and persist its nullable **RetainUntil** property.
3. Add a unique index for **TrackingID** in subscriber storage. In **StoreEventAsync**, throw **DuplicateEventDeliveryException(record.TrackingID)** when that index detects a duplicate, leaving the existing record unchanged. Let other storage errors propagate so the library can retry them.
4. Keep hub records available until they are marked complete. Reading a record must leave it in storage so it can be delivered again if the acknowledgement is lost.

Enable acknowledgements on both sides together. The hub and subscriber must use matching delivery modes to connect successfully.

**Keeping duplicate deliveries safe:**

If a connection is interrupted, the hub may send an event again. The library acknowledges both new and duplicate deliveries, and the unique **TrackingID** prevents an extra subscriber record from being created.

Keep subscriber records, including completed ones, until **RetainUntil** has passed. Apply the supplied **PurgeStaleRecordsAsync** predicate in full, and make any separate database TTL or cleanup jobs respect the same deadline. **ExpireOn** still controls how long an event is eligible for handler execution.

The library sets **RetainUntil** from the hub's event expiry plus a five-minute clock-skew allowance. If your deployment needs more time for clock differences and in-flight deliveries, override this property on the subscriber storage provider:

```cs
public TimeSpan DeliveryAckClockSkewAllowance => TimeSpan.FromMinutes(10);
```

Choose an allowance that covers those delays. If you extend a hub event's expiry after delivery, extend the retention of its subscriber record too. Keeping completed records through this window uses additional storage.

:::admonition type="note"
When upgrading an existing acknowledgement-enabled deployment, migrate subscriber storage first, then upgrade hubs before subscribers. Backfill **RetainUntil** on existing acknowledgement records to cover the old hub replay window plus your clock-skew allowance before enabling cleanup.
:::

See [this repo](https://github.com/FastEndpoints/Acked-Event-Queues-Demo) for a full example of event acknowledgement.

### Event Queue Error Notifications

You have the choice of taking some action when errors occur in both the publisher & subscriber event queues/ storage providers. This is totally optional and the default behavior is to simply log the issues and retry the operations. Subscribing to these error notifications may be beneficial in case you'd like to do something like the following:

- Notify a human when event handler execution fails repeatedly causing the in-memory queues to overflow.
- Move an event to a dead-letter-queue if it's failed for a given number of attempts.
- Reschedule a failed event to be retried at a future date/time.
- Discard an event that failed repeatedly for a given number of tries.

You'd be hooking in to the error notifications by implementing the abstract classes **SubscriberExceptionReceiver** and/or **EventHubExceptionReceiver** and overriding the virtual methods you're interested in.

#### Subscriber Exception Receiver Methods:

- **OnStoreEventRecordError(...)**: triggered when the storage provider has trouble persisting an event record.
- **OnGetNextEventRecordError(...)**: triggered when the storage provider has trouble retrieving the next event record.
- **OnHandlerExecutionError(...)**: triggered when the event handler has trouble executing the **HandleAsync(...)** method.
- **OnMarkEventAsCompleteError(...)**: triggered when the storage provider has trouble marking an event record as complete.

Your error receiver implementation would look something like the following. Dependency injection via constructor is also supported.

```cs
internal sealed class MySubErrorReceiver : SubscriberExceptionReceiver
{
    public override async Task OnMarkEventAsCompleteError<TEvent>(IEventStorageRecord record,
                                                                  int attemptCount,
                                                                  Exception exception,
                                                                  CancellationToken ct)
    {
        //do whatever you like here
    }
}
```

You then need to register it in DI at startup like so:

```cs
bld.Services.AddSubscriberExceptionReceiver<MySubErrorReceiver>();
```

#### Publisher/Hub Exception Receiver Methods:

- **OnDeserializeEventError(..)**: triggered after three failed deserialization attempts, allowing recovery of the original record before the event is completed and skipped.
- **OnGetNextEventRecordError(..)**: triggered when the storage provider has trouble retrieving the next event record.
- **OnMarkEventAsCompleteError(..)**: triggered when the storage provider has trouble marking an event record as complete.
- **OnStoreEventRecordError(..)**: triggered when the storage provider has trouble persisting an event record.
- **OnInMemoryQueueOverflow(..)**: triggered when the default in-memory storage provider's internal queue for a given event type has been stagnant and in an overflow state, causing the current event to not be accepted into the queue and discarded.

A typical hub/publisher error receiver would look something like this:

```cs
internal sealed class MyHubErrorReceiver : EventHubExceptionReceiver
{
    public override Task OnGetNextEventRecordError<TEvent>(string subscriberID,
                                                           int attemptCount,
                                                           Exception exception,
                                                           CancellationToken ct)
    {
        //do whatever you like here
    }
}
```

Which you need to be registering in DI like so:

```cs
bld.Services.AddEventHubExceptionReceiver<MyHubErrorReceiver>();
```

---

### Event Broker Mode

By default, when you register an event hub via **RegisterEventHub<TEvent>()**, the hub doesn't accept any events from remote clients/publishers. Only the server itself can broadcast events to it's subscribers.

If there's a requirement to allow remote/external event publishers to send events to the hub, you can easily configure the event hub to act as a relay (event broker) and distribute the events received from external publishers to the connected subscribers. To enable the event broker mode, simply do the following on the gRPC server:

#### Hub Setup

```cs
app.MapHandlers(h =>
{
    h.RegisterEventHub<SomethingHappened>(HubMode.EventBroker);
});
```

In event broker mode, both the server itself and external publishers can issue events.

#### Remote Publisher Setup

An external publisher app needs to be configured like so during startup:

```cs
app.MapRemote("http://localhost:6000", c =>
{
    c.RegisterEvent<SomethingHappened>();
});
```

Provide the address of the the gRPC server that hosts the event hub/broker and register the type of the event model.
After which, the publisher app can send events to the broker as usual like so:

```cs
await new SomethingHappened
{
    Id = 101,
    Description = "Hello World!"
}
.RemotePublishAsync();
```

Do note the **RemotePublishAsync()** extension method is a **Synchronous/In-Line** messaging operation. Internally it's a Unary gRPC call. If it succeeds without throwing an exception, that means the broker server successfully accepted the event and is queued for broadcasting to the subscribers that are connected to it. As with all gRPC operations, any transient errors will cause the operation to be automatically retried. I.e. sending an event to a broker is not a Fire-N-Forget operation, and your code needs to handle any exceptions that may be thrown due to un-recoverable network issues/unavailability of the broker.

See [this GitHub repo](https://github.com/FastEndpoints/Event-Broker-Demo) for a complete example of an Event Broker in use together with an external publisher and subscriber.

---

### Round-Robin Mode

Typically, an event hub will send an event to all known subscribers. Each subscriber receives a copy of the exact same events. Event hubs can be configured to deliver each event to just one of the connected subscribers in a round-robin fashion. Say for example, there's 3 events being published and 2 subscribers A and B connected to the hub. In round-robin mode, they will be delivered like so:

- Event 1 -> Subscriber A
- Event 2 -> Subscriber B
- Event 3 -> Subscriber A

And so on. No two subscribers will ever receive the same event. This comes in handy when you want to distribute the workload to a pool of remote nodes, while ensuring that only one subscriber will be processing a particular event.

#### Hub Setup (gRPC Server)

```cs
app.MapHandlers(h =>
{
    h.RegisterEventHub<SomeEvent>(HubMode.RoundRobin);
});
```

You just need to change the hub-mode when configuring the app. The subscriber (gRPC client) setup and event publishing would be [the same](#event-subscriber-project-grpc-client).

### Combining Event Broker & Round-Robin Modes

If you'd like a hub to act as a broker as well while in round-robin mode, configure the hub like this:

```cs
.RegisterEventHub<SomeEvent>(HubMode.EventBroker | HubMode.RoundRobin);
```

---

### Testing Remote Events

The **FastEndpoints.Messaging.Remote.Testing** package exposes the same event receiver pattern for remote event tests. Register the receiver with **RegisterTestEventReceivers()** and resolve it with **GetTestEventReceiver<TEvent>()** to assert that an event reached the hub. See [capturing commands & events](integration-unit-testing#capturing-commands-events) in the testing docs for the general usage pattern.

---

### Local Inter-Process Communication

If the handler server and the client/subscriber applications are running on the same machine, you can use local inter-process communication (IPC) instead of TCP by making Kestrel listen on a Unix domain socket. This avoids opening a TCP port and keeps the transport local to the machine, while still using the same gRPC based remote messaging functionality described above.

This is enabled on the handler server with **ListenInterProcess(...)** by providing a unique service name:

```cs
var bld = WebApplication.CreateBuilder();

bld.WebHost.ConfigureKestrel(o => o.ListenInterProcess("orders-service"));
bld.AddHandlerServer();

var app = bld.Build();
app.MapHandlers(h =>
{
    h.Register<CreateOrderCommand, CreateOrderHandler, CreateOrderResult>();
});
app.Run();
```

The service name is used to create a local socket file in the operating system's temp directory. The above configuration creates a socket named **orders-service.sock** and configures Kestrel to accept **HTTP/2** traffic over it.

On the client side, use the same service name with **MapRemote(...)** instead of an HTTP URL:

```cs
var bld = WebApplication.CreateBuilder();
var app = bld.Build();

app.MapRemote("orders-service", c =>
{
    c.Register<CreateOrderCommand, CreateOrderResult>();
});
```

The same approach can be used for remote event queues as well:

```cs
app.MapRemote("orders-service", c =>
{
    c.Subscribe<SomethingHappened, WhenSomethingHappens>();
});
```

This can be a convenient way to develop a system in a decoupled and event driven manner from the beginning. Each application can be built as an independent service with its own contracts, handlers and subscriptions, while everything is initially deployed to a single server using fast local IPC transport. As requirements grow and parts of the system need to scale independently, individual services can be lifted out to their own servers without changing the command/event contracts or handler/subscriber code. Only the startup transport configuration needs to change.

For example, the IPC setup:

```cs
bld.WebHost.ConfigureKestrel(o => o.ListenInterProcess("orders-service"));

app.MapRemote("orders-service", c =>
{
    c.Register<CreateOrderCommand, CreateOrderResult>();
});
```

Can later be switched to TCP/HTTP like this:

```cs
//server
bld.WebHost.ConfigureKestrel(o => o.ListenAnyIP(6000, o => o.Protocols = HttpProtocols.Http2));

//client
app.MapRemote("http://order-service.ip.address:6000", c =>
{
    c.Register<CreateOrderCommand, CreateOrderResult>();
});
```

This makes it possible to start with a single-machine deployment while still following EDA principles and keeping service boundaries explicit from the outset.
