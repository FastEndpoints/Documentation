---
title: Domain Entity Mapping
description: Mapping to and from domain entities in FastEndpoints is a really nice alternative to automated mappers.
group: rest-apis
---

# {$frontmatter.title}

For those of us who are not fans of auto-mapping libraries, FastEndpoints offers a simple way to do manual mapping for request DTO to domain entity and back from an entity to a response DTO.

Consider the following request, response and entity classes:

```cs
public class Request
{
    public int Id { get; set; }
    public string FirstName { get; set; }
    public string LastName { get; set; }
    public string BirthDay { get; set; }
}

public class Response
{
    public int Id { get; set; }
    public string UserName { get; set; }
    public string FullName { get; set; }
    public int Age { get; set; }
}

public class Person
{
    public int Id { get; set; }
    public string FullName { get; set; }
    public DateOnly DateOfBirth { get; set; }
}
```

## Mapping Logic In a Separate Class

The recommended approach is to keep the mapping logic in a class of its own by inheriting from **Mapper<TRequest, TResponse, TEntity>** like so:

```cs
public class PersonMapper : Mapper<Request, Response, Person>
{
    public override Person ToEntity(Request r) => new()
    {
        Id = r.Id,
        DateOfBirth = DateOnly.Parse(r.BirthDay),
        FullName = $"{r.FirstName} {r.LastName}"
    };

    public override Response FromEntity(Person e) => new()
    {
        Id = e.Id,
        FullName = e.FullName,
        UserName = $"USR{e.Id:0000000000}",
        Age = (DateOnly.FromDateTime(DateTime.UtcNow).DayNumber - e.DateOfBirth.DayNumber) / 365,
    };
}
```

To use the above mapper you need to inherit your endpoint from **Endpoint<TRequest, TResponse, TMapper>** generic overload like so:

```cs
public class SavePerson : Endpoint<Request, Response, PersonMapper>
{
    public override void Configure()
    {
        Put("/api/person");
    }

    public override Task HandleAsync(Request r, CancellationToken c)
    {
        Person entity = Map.ToEntity(r);
        Response = Map.FromEntity(entity);
        return Send.OkAsync(Response);
    }
}
```

The mapping logic can be accessed from the **Map** property of the endpoint class. that's all there's to it.

:::admonition type="warning"
Mapper classes are used as **singletons** for performance reasons. You should not maintain state in your mappers.
:::

**Different Entity Types**

The mapper base class is only a convenience. Add any methods you need and call them from the endpoint. When the request maps to one type and the response is built from another, add that method on the same mapper:

```cs
public class OrderMapper : Mapper<CreateOrderRequest, OrderResponse, Order>
{
    public override Order ToEntity(CreateOrderRequest r) => new()
    {
        // map the request to the order entity
    };

    public OrderResponse FromInvoice(Invoice e) => new()
    {
        // map a different entity to the response
    };
}
```

```cs
Order order = Map.ToEntity(req);
await Send.OkAsync(Map.FromInvoice(invoice));
```

**SendMapped** and **SendMappedAsync** only call **FromEntity** for the mapper's **TEntity**. With a second entity type, map it yourself and send the response as usual.

**Mapper Base Class Variants**

In cases where your endpoint has either just a request DTO or just a response DTO, you can inherit from one of the following mapper base class variants.

- **RequestMapper<TRequest, TEntity>** for **EndpointWithMapper<TRequest, TMapper>**

- **ResponseMapper<TResponse, TEntity>** for **EndpointWithoutRequest<TResponse, TMapper>**

**Mapped Response Sending Methods**

When using any endpoint base class that has Mapper support, you can take advantage of the **SendMapped** response sending methods by supplying the entity directly. It takes care of calling the response mapping method internally.

```cs
// automatically calls FromEntity method of mapper
await SendMapped(entity, ...);

// automatically calls FromEntityAsync method of mapper
await SendMappedAsync(entity, ...);
```

### Mapping Partial Updates

In **PersonMapper**, **ToEntity()** creates a new person. What if you've already loaded an entity and just want to update it? Both **Mapper** and **RequestMapper** have an **UpdateEntity()** method you can override for this purpose.

Let's move the mapping logic from the [partial updates example](model-binding#partial-updates-patch) into a mapper.

```cs
public class UpdateUserMapper : RequestMapper<UpdateUserRequest, User>
{
    public override User UpdateEntity(UpdateUserRequest r, User user)
    {
        user.DisplayName = r.DisplayName.OrElse(user.DisplayName);
        user.Nickname = r.Nickname.OrElse(user.Nickname);
        return user;
    }
}
```

**OrElse()** keeps the current value only when the client leaves the field out. Unlike `??`, it lets the client clear the nickname by sending `null`.

Have **UpdateUserEndpoint** inherit from `EndpointWithMapper<UpdateUserRequest, UpdateUserMapper>` and replace the two **IfSet()** calls in the handler with a single call to the mapper.

```cs
Map.UpdateEntity(req, user);
```

## Mapping Logic In The Endpoint

If you prefer to place your mapping logic in the endpoint definition itself, you can simply use the **EndpointWithMapping<TRequest,TResponse,TEntity>** generic overload to implement your endpoint and override the **MapToEntity()** and **MapFromEntity()** methods like so:

```cs
public class SavePerson : EndpointWithMapping<Request, Response, Person>
{
    public override void Configure() => Put("/api/person");

    public override Task HandleAsync(Request r, CancellationToken c)
    {
        Person entity = MapToEntity(r);
        Response = MapFromEntity(entity);
        return Send.OkAsync(Response);
    }

    public override Person MapToEntity(Request r) => new()
    {
        Id = r.Id,
        DateOfBirth = DateOnly.Parse(r.BirthDay),
        FullName = $"{r.FirstName} {r.LastName}"
    };

    public override Response MapFromEntity(Person e) => new()
    {
        Id = e.Id,
        FullName = e.FullName,
        UserName = $"USR{e.Id:0000000000}",
        Age = (DateOnly.FromDateTime(DateTime.UtcNow).DayNumber - e.DateOfBirth.DayNumber) / 365,
    };
}
```

## Dependency Injection

Mappers are used as singletons for [performance reasons](/benchmarks). I.e. there will only ever be one instance of a mapper type. You should not maintain state in mappers. If you need to resolve scoped dependencies in your mappers, you may do so as shown [here](dependency-injection#entity-mapper-dependencies).