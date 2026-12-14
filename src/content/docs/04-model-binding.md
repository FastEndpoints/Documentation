---
title: Model Binding
description: Model binding in FastEndpoints is quite intuitive yet powerful enough to cater to almost any scenario.
group: rest-apis
---

# {$frontmatter.title}

## Built-In Request Binding

Endpoint handlers are supplied with fully populated request DTOs where the property values are automatically bound from the incoming request without any effort from the developer. This behavior can be overridden as explained [here](#diy-request-binding).

## Binding Order

The DTOs are populated from the below binding sources in the exact given order:

1. [JSON Body](#from-json-body)
2. [Form Fields](#from-form-fields)
3. [Route Parameters](#from-route-parameters)
4. [Query Parameters](#from-query-parameters)
5. [User Claims](#from-user-claims) (if property has **[FromClaim]** attribute)
6. [HTTP Headers](#from-headers) (if property has **[FromHeader]** attribute)
7. [Permissions](#has-permissions) (if boolean property has **[HasPermission]** attribute)

Consider the following HTTP call and request DTO:

```yaml |title=HTTP Request
  route: /api/user/{UserID}
  url: /api/user/54321
  json: { "UserID": "12345" }
```

```cs |title=GetUserRequest.cs
public class GetUserRequest
{
    public string UserID { get; set; }
}
```

When the handler receives the DTO, the value of **UserID** will be **54321** because route parameters have higher priority than JSON body. Likewise, if you decorate the UserID property with a **[FromClaim]** attribute, the value of UserID will be whatever claim value the user has for the claim type UserID in their claims.

## From JSON Body

Any incoming HTTP request with a **"application/json"** content-type header will be automatically bound to the request DTO if it has matching properties.

### JSON To Complex Types

As long as the incoming request body contains valid JSON such as the following:

```json |title=json
{
  "UserID": 111,
  "Address": {
    "Street": "123 road",
    "City": "New York",
    "Country": "USA"
  }
}
```

Would be auto bound to a complex type with matching property names such as this:

```cs |title=UpdateAddressRequest.cs
public class UpdateAddressRequest
{
    public int UserID { get; set; }
    public Address Address { get; set; }

    public class Address
    {
        public string Street { get; set; }
        public string City { get; set; }
        public string Country { get; set; }
    }
}
```

### Binding JSON Arrays

JSON arrays in the request body can be bound to models by specifying the request DTO type of the endpoint as **List<T>** like so:

```cs |title=MyEndpoint.cs
public class MyEndpoint : Endpoint<List<Address>>
{
  ...
}
```

### Binding To A DTO Property

In cases where you need to bind the incoming JSON body to a property of the request DTO, simply decorate the property to be bound to with a **[FromBody]** attribute like below.

```cs |title=UpdateAddressRequest.cs
public class UpdateAddressRequest
{
    [FromBody]
    public Address Address { get; set; }
}
```

In which case the JSON request body must be as follows (with the address object at the root level):

```json |title=json
{
  "Street": "123 road",
  "City": "new york",
  "Country": "usa"
}
```

### Mismatched Property Names

If a JSON field name differs from the property name in your DTO, use the **[JsonPropertyName]** attribute to map them:

```cs
[JsonPropertyName("address")]
public Address UserAddress { get; set; }
```

Alternatively, apply a [property naming policy](configuration-settings#specify-json-serializer-options) to align naming conventions across the project, avoiding the need for individual annotations.

### Partial Updates (PATCH)

Let's say a user wants to change their display name. Should the following request also clear their nickname?

```json |title=PATCH /users/123
{ "displayName": "Jane Doe" }
```

If **Nickname** is a `string?`, you'll get `null` here, just as you would if the client had sent `"nickname": null` to clear it.

Use `Patch<T>` for each field you'd like the client to update independently.

```cs |title=UpdateUserRequest.cs
public class UpdateUserRequest
{
    public int Id { get; set; }
    public Patch<string> DisplayName { get; set; }
    public Patch<string?> Nickname { get; set; }
}
```

Now let's load the user by the **Id** in the route and apply only the changes the client sent.

```cs |title=UpdateUserEndpoint.cs
public class UpdateUserEndpoint : Endpoint<UpdateUserRequest>
{
    public override void Configure()
    {
        Patch("/users/{Id:int}");
    }

    public override async Task HandleAsync(UpdateUserRequest req, CancellationToken ct)
    {
        // load the user by req.Id

        if (user is null)
        {
            await Send.NotFoundAsync(ct);
            return;
        }

        req.DisplayName.IfSet(name => user.DisplayName = name);
        req.Nickname.IfSet(nick => user.Nickname = nick);

        // save the updated user

        await Send.NoContentAsync(ct);
    }
}
```

**IfSet()** runs the action only when the field is present in the JSON. The request above leaves the nickname alone. To clear it, send the following instead.

```json |title=PATCH /users/123
{ "nickname": null }
```

This time `req.Nickname.IsSet` is `true` and `req.Nickname.Value` is `null`. The display name stays as it is.

Use `Patch<T>` on top-level request properties to bind them from the JSON body only. Values like `false`, `0` and `""` all count as supplied. Leave the properties uninitialized so omitted fields stay unset.

In an integration test, you can assign values directly. **PATCHAsync()** leaves out unset fields and sends the explicit `null` below.

```cs
await client.PATCHAsync<UpdateUserEndpoint, UpdateUserRequest>(
    new() { Id = 123, Nickname = null });
```

See how to [validate only the supplied fields](validation#validating-partial-updates) or [apply the changes in a mapper](domain-entity-mapping#mapping-partial-updates).

### Serializer Options

#### Custom Converters

Most complex types can be bound as long as the **System.Text.Json** serializer can handle it. If it's not supported out of the box, please see the [STJ documentation](https://docs.microsoft.com/en-us/dotnet/standard/serialization/system-text-json-converters-how-to?pivots=dotnet-6-0) on how to implement custom converters for your types. Those converters can be registered in startup as follows:

```cs |title=Program.cs
app.UseFastEndpoints(c =>
{
    c.Serializer.Options.Converters.Add(new CustomConverter());
});
```

#### Serialization Casing

By default, the serializer uses camel casing for serializing/deserializing. You can change the casing as shown in the [configuration settings](configuration-settings#specify-json-serializer-options) section.

### Source Generators

The **System.Text.Json** source generator support can be easily enabled with either auto generated or manually created serializer contexts:

#### Auto Generate STJ Serializer Contexts

**Step #1** : Install the FastEndpoints source generator package in each project that contains endpoints (as DTOs are discovered through endpoint declarations during source generation):

```shell | copy
dotnet add package FastEndpoints.Generator
```

**Step #2** : Enable context auto generation in project file:

```xml

<PropertyGroup>
    <GenerateSerializerContexts>true</GenerateSerializerContexts>
    <SerializerContextOutputPath>Generated/SerializerCtx</SerializerContextOutputPath> <!-- optional -->
</PropertyGroup>
```

**Step #3** : Do an initial build for the generator to run:

```shell | copy
dotnet build
```

**Step #3** : Register the generated context per assembly/project via the generated extension methods:

```csharp
app.UseFastEndpoints(
       c =>
       {
           // customize serializer options first if needed
           c.Serializer.Options.PropertyNamingPolicy = JsonNamingPolicy.SnakeCaseLower;

           // add the generated serializer contexts next
           c.Serializer.Options.AddSerializerContextsFromMyApp();
       });
```

Nothing else is needed. Deserialization of request DTOs and Serialization of response DTOs will now use source generated logic instead of reflection. [See here](native-aot#jsonserializercontext-generation) for more info on the serializer context generator.

#### Manually Create Serializer Contexts

**Step #1** : Create A Serializer Context

```cs |title=UpdateAddressCtx.cs
[JsonSerializable(typeof(RequestModel))]
[JsonSerializable(typeof(ResponseModel))]
public partial class UpdateAddressCtx : JsonSerializerContext { }
```

**Step #2** : Specify The Serializer Context For The Endpoint

```cs |title=UpdateAddress.cs
public class UpdateAddress : Endpoint<RequestModel, ResponseModel>
{
    public override void Configure()
    {
        Post("user/address");
        SerializerContext(UpdateAddressCtx.Default);
    }
}
```

If you'd like to use the same set of [SerializerOptions](configuration-settings#specify-json-serializer-options) for the context, simply use the overload that takes the type of the context instead of supplying an instance like above.

```cs
SerializerContext<UpdateAddressCtx>();
```

## From Form Fields

Form fields from the incoming request can be bound automatically to the request DTO properties. See [here](#supported-dto-property-types) for the types of properties supported and how to add support for your own types.

Make sure to enable form data submissions by doing the following:

```cs
public override void Configure()
{
    ...
    AllowFormData();
}
```

Doing so would allow incoming requests with a **content-type** header value of **"multipart/form-data"** to be processed. For sending url encoded form content, simply do the following:

```cs
AllowFormData(urlEncoded: true);
```

The **AllowFormData()** method is nothing more than a convenient shortcut for the following which adds **Accepts** metadata to the endpoint:

```cs
public override void Configure()
{
    ...
    Description(x => x.Accepts<MyRequest>("application/x-www-form-urlencoded"));
}
```

File/binary content uploads are [explained here](file-handling#handling-file-uploads).

### Accepted Form Data Formats

The incoming form data can be in any of the following formats:

#### Scalar Values

| Form Field | Value |
|------------|-------|
| Username   | Mark  |
| Age        | 28    |

#### Collections

| Form Field      | Value     |
|-----------------|-----------|
| UserIDs         | 1         |
| UserIDs         | 2         |
| VoucherIDs[0]   | 101       |
| VoucherIDs[1]   | 102       |
| DiscountCodes[] | ABC       |
| DiscountCodes[] | DEF       |
| Usernames       | Jack,Jill |

#### JSON Objects

| Form Field | Value                                                |
|------------|------------------------------------------------------|
| User       | { "Name" : "Betty Elms" , "Age" : 23 }               |
| Address    | { "Street" : "23 Mulholland Drive" , "City" : "LA" } |

#### JSON Arrays

| Form Field | Value                                            |
|------------|--------------------------------------------------|
| ActorNames | [ "Tony Curtis" , "Jack Lemon", "Natalie Wood" ] |
| Users      | [ { "Name" : "User1" } , { "Name" : "User2" } ]  |

:::admonition type="info"
Collections, JSON arrays and objects are deserialized using the **System.Text.Json.JsonSerializer**. Values can be bound to any DTO property type that STJ supports deserializing to. If the target DTO property type is not supported out of the box, you can register a [custom converter](#custom-converters).
:::

### Mismatched Property Names

If the incoming field name differs from the DTO property name, use the **[BindFrom]** attribute to specify the field name:

```cs
[BindFrom("customer_id")]
public string CustomerID { get; set; }
```

You can also set a [property naming policy](configuration-settings#unified-property-naming-policy) to align naming conventions across the project, eliminating the need for individual annotations.

### Nested Complex Form Data

Deeply nested complex DTOs can be bound from incoming form-data given that the form-fields are named correctly. Assume we have a request DTO structure such as the following:

```cs
sealed class UpdateBookRequest
{
    [FromForm]
    public Book Book { get; set; } // complex type to bind from form data
}

sealed class Book
{
    public string Title { get; set; }                        // one primitive value
    public List<int> BarCodes { get; set; }                  // multiple primitive values
    public IFormFile Cover { get; set; }                     // one file
    public IFormFileCollection AlternateCovers { get; set; } // multiple files
    public Author Editor { get; set; }                       // one complex value
    public IEnumerable<Author> Authors { get; set; }         // multiple complex values
}

sealed class Author
{
    public string Name { get; set; }
    public IFormFile ProfilePicture { get; set; }
    public ICollection<IFormFile> Agreements { get; set; }
}
```

A single root level DTO property must be annotated with the attribute **[FromForm]** which hints to the binder to look for the source data in the incoming form. The form-data must be constructed like so:

```html
curl --location 'http://localhost:5000/api/book' \
--form 'Title="book title"' \
--form 'BarCodes="12345"' \
--form 'BarCodes="54321"' \
--form 'Cover=@"/cover.jpg"' \
--form 'AlternateCovers=@"/alt-cover-1.jpg"' \
--form 'AlternateCovers=@"/alt-cover-2.jpg"' \
--form 'Editor.Name="main author name"' \
--form 'Editor.ProfilePicture=@"/main-profile.jpg"' \
--form 'Editor.Agreements=@"/editor-agreement-1.pdf"' \
--form 'Editor.Agreements=@"/editor-agreement-2.pdf"' \
--form 'Authors[0].Name="author 1 name"' \
--form 'Authors[0].ProfilePicture=@"/author-1-profile.jpg"' \
--form 'Authors[0].Agreements=@"/author-1-agreement-1.pdf"' \
--form 'Authors[0].Agreements=@"/author-1-agreement-2.pdf"'
```

**Field Naming Convention:**

- For binding to primitive collection properties or IFormFileCollection properties, use multiple form fields with the same name. Examples include:
    - BarCodes, AlternateCovers, Editor.Agreements, or Authors[n].Agreements
- Use indexing to refer to properties of complex types within a collection. For instance:
    - Authors[n].Name
- Use dot notation to reference properties of a single complex type. For example:
    - Editor.Name
- The order of items in a primitive collection can be specified by appending an index to the field name, as shown below. It is however, not recommended due to the slight performance overhead it introduces:
    - BarCodes[0]="12345" / BarCodes[1]="54321"

## From Route Parameters

Route parameters can be bound to properties on the DTO using [route templates](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/routing?view=aspnetcore-6.0#route-templates) like you'd typically do.

```cs |title=MyRequest.cs
public class MyRequest
{
    public string MyString { get; set; }
    public bool MyBool { get; set; }
    public int MyInt { get; set; }
    public long MyLong { get; set; }
    public double MyDouble { get; set; }
    public decimal MyDecimal { get; set; }
}
```

```cs |title=Endpoint.cs

public class MyEndpoint : Endpoint<MyRequest>
{
    public override void Configure()
    {
        Get("/api/{MyString}/{MyBool}/{MyInt}/{MyLong}/{MyDouble}/{MyDecimal}");
    }
}
```

If a **GET** request is made to the url: **/api/hello world/true/123/12345678/123.45/123.4567**

The request DTO would have the following property values:

```yaml
MyString: "hello world"
MyBool: true
MyInt: 123
MyLong: 12345678
MyDouble: 123.45
MyDecimal: 123.4567
```

::: admonition type=tip
Swagger UI fails to match route parameters when your route uses for example **{MyString}** but your app is configured to use **camelCase** [property naming policy](configuration-settings#specify-json-serializer-options). This can be alleviated by either:

- Using the same casing in route templates as your naming policy, or
- Disabling OpenAPI naming policy application behavior like so:

```cs |title=Program.cs
.OpenApiDocument(c => c.UsePropertyNamingPolicy = false)
```

This only applies to Swagger UI as its param case sensitivity cannot be configured. Regular Http requests work either way.
:::

### Mismatched Property Names

If the route parameter name differs from the DTO property name, use the **[BindFrom]** attribute to specify the parameter name:

```cs
[BindFrom("my_string")]
public string MyString { get; set; }
```

Alternatively, you can set a [property naming policy](configuration-settings#unified-property-naming-policy) to standardize naming conventions across the project, avoiding the need for individual annotations.

### Route Values Without a DTO

If your endpoint doesn't have a request DTO, you can easily read route parameters using the **Route<T>()** endpoint method as shown below.

```cs |title=GetArticle.cs
public class GetArticle : EndpointWithoutRequest
{
    public override void Configure() => Get("/article/{ArticleID}");

    public override Task HandleAsync(CancellationToken ct)
    {
        //http://localhost:5000/article/123
        int articleID = Route<int>("ArticleID");
    }
}
```

:::admonition type="info"
**Route<T>()** method is only able to handle types that have a static **TryParse()** method. [See here](#supported-dto-property-types) on how to add parsing support for your own types.
:::

If there's no static **TryParse()** method or if parsing fails, an automatic validation failure response is sent to the client.
This behavior can be turned off with the following overload:

```cs
Route<Guid>("ArticleID", isRequired: false);
```

## From Query Parameters

Query string parameters from the incoming request are bound automatically to the request DTO properties. See [here](#supported-dto-property-types) for the types of
properties supported and how to add support for your own types. Even though attribute annotations are not necessary for binding from query parameters, generating the
correct OpenAPI document does however require an [attribute](openapi-documents#adding-query-params-to-openapi).

### Accepted Query Formats

The incoming query params can be in any of the following formats:

#### Scalar Values

```cs
?UserID=123&Age=45
```

#### Collections

```cs
?UserIDs=123&UserIDs=456
```

```cs
?VoucherIDs[0]=101&VoucherIDs[1]=102
```

```cs
?Usernames=Jack,Jill
```

#### JSON Objects

```cs
?User={"Name":"Betty","Age":23}
```

```cs
?Address={"Street":"23 Mulholland Drive","City":"LA"}
```

#### JSON Arrays

```cs
?ActorNames=["Tony Curtis","Jack Lemon","Natalie Wood"]
```

```cs
?Users=[{"Name":"User1"},{"Name":"User2"}]
```

:::admonition type="info"
Collections, JSON arrays and objects are deserialized using the **System.Text.Json.JsonSerializer**. Values can be bound to any DTO property type that STJ supports deserializing to. If the target DTO property type is not supported out of the box, you can register a [custom converter](#custom-converters).
:::

### Mismatched Property Names

If the query parameter name differs from the DTO property name, use the **[BindFrom]** attribute to specify the parameter name:

```csharp
[BindFrom("customer_id")]
public string CustomerID { get; set; }
```

Alternatively, set a [property naming policy](configuration-settings#unified-property-naming-policy) to standardize naming across the project and skip individual annotations.

### Query Params Without a DTO

If your endpoint doesn't have a request DTO, you can easily read query parameters using the **Query<T>()** endpoint method as shown below.

```cs |title=GetArticle.cs
public class GetArticle : EndpointWithoutRequest
{
    public override void Configure() => Get("/article");

    public override Task HandleAsync(CancellationToken ct)
    {
        //http://localhost:5000/article?id=123
        int articleID = Query<int>("id");
    }
}
```

:::admonition type="info"
**Query<T>()** method is only able to handle types that have a static **TryParse()** method. [See here](#supported-dto-property-types) on how to add parsing support for your own types.
:::

If there's no static **TryParse()** method or if parsing fails, an automatic validation failure response is sent to the client. This behavior can be turned off with the following overload:

```cs
Query<int>("id", isRequired: false);
```

### Complex Query Binding

Deeply nested complex DTOs can be bound from incoming query parameters given that the keys are named correctly. Assume we have a request DTO structure such as the following:

```cs
sealed class SearchBookRequest
{
    [FromQuery]
    public Book Book { get; set; } // complex type to bind from query data
}

sealed class Book
{
    public string Title { get; set; }                // one primitive value
    public List<int> BarCodes { get; set; }          // multiple primitive values
    public Author Editor { get; set; }               // one complex value
    public IEnumerable<Author> Authors { get; set; } // multiple complex values
}

sealed class Author
{
    public Guid Id { get; set; }
    public string Name { get; set; }
}
```

A single root level DTO property must be annotated with the attribute **[FromQuery]** which hints to the binder to look for the source data in the incoming query parameters. The querystring must be constructed like so:

```html
curl --location 'http://localhost:5000/book? \
Title=book_title& \
BarCodes=12345& \
BarCodes=54321& \
Editor.Id=editor_id& \
Editor.Name=editor_name& \
Authors[0].Id=author_1_id& \
Authors[0].Name=author_1_name& \
Authors[1].Id=author_2_id& \
Authors[1].Name=author_2_name'
```

**Field Naming Convention:**

- For binding to primitive collection properties, use multiple form fields with the same name. For example:
    - BarCodes=12345 & BarCodes=54321
- Use indexing to refer to properties of complex types within a collection. For instance:
    - Authors[n].Id
- Use dot notation to reference properties of a single complex type. For example:
    - Editor.Id
- The order of items in a primitive collection can be specified by appending an index to the field name, as shown below. It is however, not recommended due to the slight performance overhead it introduces:
    - BarCodes[0]="12345" / BarCodes[1]="54321"

## From User Claims

User claim values can be bound to request DTO properties simply by decorating it with the **[FromClaim]** attribute like so:

```cs |title=GetUserRequest.cs
public class GetUserRequest
{
    [FromClaim]
    public string UserID { get; set; }
}
```

### Optional Claims

By default if the user does not have a claim type called **UserID**, then a validation error will be sent automatically to the client. You can make the claim optional by using the following overload of the attribute:

```cs
[FromClaim(IsRequired = false)]
```

Doing so will allow the endpoint handler to execute even if the current user doesn't have the specified claim and model binding will take the value from the highest priority source of the other binding sources mentioned above.

:::admonition type="warning"
Those other binding sources are supplied by the client. When the claim is missing, the client can set the property value via the JSON body, form fields, route or query parameters. Do not rely on optional claim properties for authorization decisions.
:::

### Accepted Claim Value Formats

The claim values can be in any of the following formats:

#### Scalar Values

| Claim Type | Claim Value |
|------------|-------------|
| UserID     | X1919       |
| Verified   | true        |

#### Collections

| Claim Type | Claim Value         |
|------------|---------------------|
| Roles      | Admin               |
| Roles      | Manager             |
| Emails     | admin@company.org   |
| Emails     | manager@company.org |
| OfferIDs   | 123,456             |

#### JSON Objects

| Claim Type | Claim Value                                          |
|------------|------------------------------------------------------|
| User       | { "Name" : "Betty Elms" , "Age" : 23 }               |
| Address    | { "Street" : "23 Mulholland Drive" , "City" : "LA" } |

#### JSON Arrays

| Claim Type | Claim Value                                                   |
|------------|---------------------------------------------------------------|
| Holidays   | [ "Saturday" , "Tuesday" ]                                    |
| Phones     | [ { "Number" : "0283957598" } , { "Number" : "0283957598" } ] |

:::admonition type="info"
Collections, JSON arrays and objects are deserialized using the **System.Text.Json.JsonSerializer**. Values can be bound to any DTO property type that STJ supports deserializing to. If the target DTO property type is not supported out of the box, you can register a [custom converter](#custom-converters).
:::

### Mismatched Property Names

If the **Claim Type** differs from the DTO property name, use this attribute overload:

```csharp
[FromClaim("user-id")]
public string UserID { get; set; }
```

Or, configure a [naming policy](configuration-settings#unified-property-naming-policy) to standardize naming and avoid individual annotations.

## From Headers

HTTP header values can be bound to request DTO properties by decorating it with the **[FromHeader]** attribute.

```cs |title=GetUserRequest.cs
public class GetUserRequest
{
    [FromHeader]
    public string TenantID { get; set; }
}
```

### Optional Headers

By default if the request does not have a header called **TenantID**, then a validation error will be sent automatically to the client. You can make the header optional by using the following overload of the attribute:

```cs
[FromHeader(IsRequired = false)]
```

Doing so will allow the endpoint handler to execute even if the current request doesn't have the specified header and model binding will take the value from the highest priority source of the other binding sources mentioned above.

### Accepted Header Formats

Header values can be in any of the following formats:

#### Scalar Values

| Header         | Value |
|----------------|-------|
| TenantID       | X111  |
| IsMobileClient | true  |

#### Collections

| Header          | Value    |
|-----------------|----------|
| Cache-Control   | no-cache |
| Cache-Control   | no-store |
| Accept-Encoding | gzip     |
| Accept-Encoding | br       |
| Countries       | RU,UK    |

#### JSON Objects

| Header  | Value                                                |
|---------|------------------------------------------------------|
| User    | { "Name" : "Betty Elms" , "Age" : 23 }               |
| Address | { "Street" : "23 Mulholland Drive" , "City" : "LA" } |

#### JSON Arrays

| Header   | Value                                   |
|----------|-----------------------------------------|
| APIKeys  | [ "XYZ" , "DEF" ]                       |
| Machines | [ { "Id" : "564" { , { "Id" : "835" } ] |

:::admonition type="info"
Collections, JSON arrays and objects are deserialized using the **System.Text.Json.JsonSerializer**. Values can be bound to any DTO property type that STJ supports deserializing to. If the target DTO property type is not supported out of the box, you can register a [custom converter](#custom-converters).
:::

### Mismatched Property Names

If the header name differs from the DTO property name, specify the header name using this attribute overload:

```cs
[FromHeader("client-id")]
public string ClientID { get; set; }
```

Or, set a [property naming policy](configuration-settings#unified-property-naming-policy) to standardize naming across the project and avoid individual annotations.

## Has Permissions

The **[HasPermission]** attribute can be used on **boolean** properties to check if the current user principal has a particular permission like so:

```cs |title=UpdateArticleRequest.cs
public class UpdateArticleRequest
{
    [HasPermission("Article_Update")]
    public bool AllowedToUpdate { get; set; }
}
```

The property value will be set to **true** if the current principal has the **Article_Update** permission. An automatic validation error will be sent in case the principal does not have the specified permission. You can disable the automatic validation error by doing the following:

```cs
[HasPermission("Article_Update", IsRequired = false)]
```

Doing so will allow the endpoint handler to execute even if the current user doesn't have the specified permission. In that case the property is not set by the permission check, so it keeps the value from the JSON request body, or the default value if the client didn't send one.

:::admonition type="warning"
Because the client can set an optional permission property when the user doesn't have the permission, do not use it to make authorization decisions. Keep **IsRequired** enabled, or check the user principal in the handler instead (e.g. `User.HasPermission("Article_Update")` from the **FastEndpoints.Security** package).
:::

---

## Supported DTO Property Types

<em>**Only applies to form fields, route/query params, claims & headers. Is irrelevant for JSON binding.**</em>

Simple scalar values can be bound automatically to any of the primitive/CLR non-collection types such as the following that has a static **TryParse()** method:

- bool
- double
- decimal
- DateTime
- Enum
- Guid
- int
- long
- string
- TimeSpan
- Uri
- Version

In order to support binding your custom types from route/query/claims/headers/form fields,
simply add a static **TryParse()** method to your type like in the example below or implement the **IParsable\<TSelf\>** interface.

```cs |title=Point.cs
public class Point
{
    public double X { get; set; }
    public double Y { get; set; }

    public static bool TryParse(string? input, out Point? output) //adhere to this signature
    {
        output = null;

        if (string.IsNullOrEmpty(input))
        {
            return false;
        }

        var parts = input.Split(',');

        if (!double.TryParse(parts[0], CultureInfo.InvariantCulture, out var x) ||
            !double.TryParse(parts[1], CultureInfo.InvariantCulture, out var y))
        {
            return false;
        }

        output = new Point
        {
            X = x,
            Y = y
        };

        return true;
    }
}
```

If the **Point** is a struct type, you'd have to slightly change the method signature to make the out parameter non-nullable like so:

```cs
public static bool TryParse(string? input, out Point output)
```

### Culture

Built-in types such as numbers and dates are parsed with the invariant culture, regardless of the server's culture or the culture selected for the request (for example by **UseRequestLocalization()**). This is the same as JSON bodies. Clients should therefore send numbers and dates in invariant format, such as **1.5** and **2024-03-04**. Locale-formatted values aren't always rejected: **1,5** binds as **15** because the comma is read as a thousands separator, and **04.03.2024** binds as April 3rd.

If a type has a public static **TryParse(string, IFormatProvider, out T)** method (like an implicit **IParsable\<TSelf\>** implementation), it's used and receives **CultureInfo.InvariantCulture**. Otherwise **TryParse(string, out T)** is called, and that method decides how to handle culture. If you need locale-specific parsing for a type, register a [custom value parser](#custom-value-parsers) for it.

### Custom Value Parsers

As an alternative approach to adding a static **TryParse()** method to your types in order to support binding from route/query/claims/headers/form fields, it is possible to register a custom value parser function per type at startup.

```cs
app.UseFastEndpoints(c =>
{
    c.Binding.ValueParserFor<Guid>(MyParsers.GuidParser);
});

public static class MyParsers
{
    public static ParseResult GuidParser(object? input)
    {
        bool success = Guid.TryParse(input?.ToString(), out var result);
        return new (success, result);
    }
}
```

The parser is a function that takes in a nullable object and returns a **ParseResult** struct, which is just a DTO that holds a boolean indicating whether the parsing was successful or not as well as the parsed result object.

This method can be used for any type which, if configured will take precedence over the static **TryParse()** method. This can be considered analogous to registering a custom converter in STJ. Do note these value parsers do not apply to JSON deserialization and only applies to non-STJ operations.

---

## Per Property Binding Sources

The default binding order is designed to minimize attribute clutter on DTO models. In most cases, disabling binding sources is unnecessary. However, for rare scenarios where a binding source must be explicitly blocked, you can do the following:

```cs
[DontBind(Source.QueryParam | Source.RouteParam)] 
public string UserID { get; set; } 
```

The opposite approach can be taken as well, by just specifying a single binding source for a property like so:

```cs
[FormField]
public string UserID { get; set; }

[QueryParam]
public string UserName { get; set; }

[RouteParam]
public string InvoiceID { get; set; }
```

---

## Mixed Binding Sources & The 'required' Keyword

If you try to bind input from multiple sources such as route params as well as JSON body in the same request and use the **_required_** keyword on DTO properties like so:

```cs
sealed class UpdateRequest 
{ 
    public required int Id { get; set; }      //bound from route param
    public required string Name { get; set; } //bound from json body
    public required int Age { get; init; }    //bound from json body
} 
```

A serializer error would be returned due to the fact that STJ would try to deserialize the **Id** property from the JSON body while there's no value provided for it in the JSON. The simple solution to this conundrum is to decorate properties that would not be present in the JSON body with the respective binding related attribute such as _[RouteParam], [QueryParam], [FormField], [FromHeader], [FromClaim],_ etc.

```cs
[RouteParam]
public required int Id { get; set; }
```

This is only necessary in the presence of the **required** keyword on properties that are meant to be bound from anything other than the JSON body.

---

## DIY Request Binding

You can override the request model binding behavior at a few different levels and methods as follows:

1. Register a custom request binder at global level which all endpoints will use unless otherwise specified.
2. Write a custom request binder per request dto type and register it with one or more endpoints.
3. Inherit the default model binder and register it either as the global binder or per endpoint.
4. Specify a binding modifier function to be applied to endpoints of your choice.

### Global Request Binder

In order to configure a global request binder, implement the interface **IRequestBinder<TRequest>** and create an open generic custom binder like below:

```cs copy| title=MyRequestBinder.cs
public class MyRequestBinder<TRequest> : IRequestBinder<TRequest> where TRequest : notnull, new()
{
    public async ValueTask<TRequest> BindAsync(BinderContext ctx, CancellationToken ct)
    {
        if (ctx.HttpContext.Request.HasJsonContentType())
        {
            var req = await JsonSerializer.DeserializeAsync<TRequest>(
              ctx.HttpContext.Request.Body, ctx.SerializerOptions, ct);
            
            if (req is IHasTenantId r)
              r.TenantId = ctx.HttpContext.Request.Headers["x-tenant-id"];

            return req!;
        }
        return new();
    }
}
```

then register it with the IOC container before the **AddFastEndpoints()** call like so:

```cs title=Program.cs
bld.Services.AddSingleton(typeof(IRequestBinder<>), typeof(MyRequestBinder<>));
bld.Services.AddFastEndpoints(); //this must come after
```

Doing the above will replace the default request binder globally and all endpoints will use your binder unless they specify their own binders as explained below.

### Endpoint Level Binders

You can create your own concrete binder like below (or even generic binders) and instruct the endpoint to use that instead of the global level request binder.

```cs |copy|title=MyBinder.cs
public class MyBinder : IRequestBinder<MyRequest>
{
    public async ValueTask<MyRequest> BindAsync(BinderContext ctx, CancellationToken ct)
    {
        // populate and return a request dto object however you please...
        return new MyRequest
        {
            Id = ctx.HttpContext.Request.RouteValues["id"]?.ToString()!,
            CustomerID = ctx.HttpContext.Request.Headers["CustomerID"].ToString()!,
            Product = await JsonSerializer.DeserializeAsync<Product>(
              ctx.HttpContext.Request.Body, 
              new JsonSerializerOptions(), 
              ct)
        };
    }
}
```

In order to use the above binder with your endpoint, simply register it during configuration like so:

```cs |copy|title=MyEndpoint.cs
public class Endpoint : Endpoint<Request, Response>
{
    public override void Configure()
    {
        Post("/my-endpoint");
        RequestBinder(new MyBinder());
    }
}
```

### Inherit The Default Binder

Instead of implementing your own binder from scratch as above, it's possible to inherit the built-in default binder like so:

```cs
public class MyBinder : RequestBinder<Request>
{
    public async override ValueTask<Request> BindAsync(BinderContext ctx, CancellationToken ct)
    {
        await base.BindAsync(ctx, ct);

        // do your binding here
    }
}
```

### Binding Modifier Function

A global binding modifier function can be applied to request DTOs of your choice which will be run after the registered request binder has done it's work:

```cs title=Program.cs
app.UseFastEndpoints(c => c.Binding.Modifier = (req, tReq, ctx, ct) =>
{
    if (req is IHasRole r)
    {
        r.Role = ctx.HttpContext.User.ClaimValue(ClaimTypes.Role) ?? "Guest";
    }
});
```

This function is called for each HTTP request during model binding with the following input parameters:

```yaml
object: the request dto instance
Type: the type of the request dto
BinderContext: request binder context
CancellationToken: cancellation token
```

### Binding Raw Request Content

If you need to access the raw request content as a string, you can achieve that by implementing the interface **IPlainTextRequest** on your DTO like so:

```cs |title=Request.cs
public class Request : IPlainTextRequest
{
    public string Content { get; set; }
}
```

When your DTO implements **IPlainTextRequest** interface, JSON model binding will be skipped. Instead, the **Content** property is populated with the body content of the request. Other properties can also be added to your DTO in case you need to access some other values like route/query/form fields/headers/claim values.