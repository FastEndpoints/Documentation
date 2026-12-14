---
title: Validation
description: Request DTO validation with the help of FluentValidation rules makes validation in FastEndpoints a snap.
group: rest-apis
---

# {$frontmatter.title}

## Request DTO Validation

Request validation is done using [FluentValidation](https://fluentvalidation.net/) rules. Please refer to the FluentValidation website if you haven't used it before. Just make sure to import it first (or add a `global using FluentValidation;` in **Program.cs**) before writing any validators.

:::admonition type="info"
You don't need to install the FluentValidation package as it's automatically brought in by FastEndpoints.
:::

Simply write your validators by inheriting the **Validator<TRequest>** base class like below.

You don't need to register your validators with the DI container.
That is automatically taken care of by FastEndpoints.

```cs |title=Request.cs
public class CreateUserRequest
{
    public string FullName { get; set; }
    public int Age { get; set; }
}
```

```cs |title=MyValidator.cs
public class MyValidator : Validator<CreateUserRequest>
{
    public MyValidator()
    {
        RuleFor(x => x.FullName)
            .NotEmpty()
            .WithMessage("your name is required!")
            .MinimumLength(5)
            .WithMessage("your name is too short!");

        RuleFor(x => x.Age)
            .NotEmpty()
            .WithMessage("we need your age!")
            .GreaterThan(18)
            .WithMessage("you are not legal yet!");
    }
}
```

If a request is received that doesn't meet the above model validation criteria, a 400 bad request response will be sent to the client automatically with the following json body describing the error details:

```json |title=json
{
  "StatusCode": 400,
  "Message": "One or more errors occurred!",
  "Errors": {
    "FullName": [
      "your name is required!",
      "your name is too short!"
    ],
    "Age": [
      "we need your age!",
      "you are not legal yet!"
    ]
  }
}
```

The format of the error response is customizable as described in the [configuration settings](configuration-settings#customizing-error-responses) page.

### Validating Partial Updates

Suppose users can clear their nickname but can't have a blank display name. Add the following rule to the validator for [UpdateUserRequest](model-binding#partial-updates-patch).

```cs
RuleForPatch(x => x.DisplayName).NotEmpty();
```

Sending `{ "nickname": null }` skips the rule. Sending `{ "displayName": "" }` or `{ "displayName": null }` fails validation. Both errors point to **DisplayName**.

## Disable Automatic Failure Response

In cases where you need more control of the validations, you can turn off the default behavior by calling the **DontThrowIfValidationFails()** method in the endpoint configuration like so:

```cs |title=CreateUserEndpoint.cs
public class CreateUserEndpoint : Endpoint<CreateUserRequest>
{
    public override void Configure()
    {
        Post("/api/user/create");
        DontThrowIfValidationFails();
    }
}
```

Doing so will not send an automatic error response to the client and your handler will be executed. You can check the validation status by looking at the **ValidationFailures** property of the handler like so:

```cs
public override async Task HandleAsync(CreateUserRequest req, CancellationToken ct)
{
    if (ValidationFailed)
    {
        foreach (ValidationFailure failure in ValidationFailures)
        {
            var propertyName = failure.PropertyName;
            var errorMessage = failure.ErrorMessage;
        }
    }
    await Send.OkAsync();
}
```

## Application Logic Validation

In cases where there are app/business logic validation failures during the processing of a request in the handler, you can send an error response to the client like so:

```cs |title=CreateUserEndpoint.cs
public class CreateUserEndpoint : Endpoint<CreateUserRequest, CreateUserResponse>
{
    public override void Configure() => Post("/api/user/create");

    public override async Task HandleAsync(CreateUserRequest req, CancellationToken ct)
    {
        bool userExists = await userRepo.UserAlreadyExists(req.EmailAddress);
        if (userExists)
            AddError(r => r.EmailAddress, "this email is already in use!");

        var maxAge = await userRepo.GetMaxAllowedAge();
        if (req.Age >= maxAge)
            AddError(r => r.Age, "you are not eligible for insurance!");

        ThrowIfAnyErrors(); // If there are errors, execution shouldn't go beyond this point

        var userID = await userRepo.CreateNew(req);
        if (userID is null)
            ThrowError("creating a user did not go so well!"); // Error response sent here

        await Send.OkAsync(new()
        {
            UserID = userID,
            FullName = req.FullName
        });
    }
}
```

**AddError()** - This method adds a validation failure to the **ValidationFailures** property of the handler.

**ThrowIfAnyErrors()** - This method will cause the handler execution to be halted when called and an error response will be sent to the client **IF** there are any validation failures in the **ValidationFailures** list. If there's none, execution will proceed to the next line.

**ThrowError()** - This method will abort execution immediately and send an error response to the client.

### Throwing/Adding Errors From Anywhere

You can have the same error adding/throwing functionality from anywhere in your application by obtaining an instance of the **ValidationContext** as shown below. Manipulating the endpoint error state like this could be helpful when you need to add/throw errors from deep within your domain layers instead of passing down the **ValidationFailures** list of the endpoint.

```cs
//typed validation context
var validationCtx = ValidationContext<Request>.Instance;
validationCtx.AddError(r => r.Id, "Bad identity!");
validationCtx.ThrowError(r => r.Id, "Whatever...");

//untyped validation context
var valCtx = ValidationContext.Instance;
valCtx.AddError("SomeOtherProp", "Blah Blah!");
valCtx.ThrowIfAnyErrors();
```

[See here](https://gist.github.com/dj-nitehawk/a3e673479c8f3fb3660cb837f9032031) for an example of this.

## Abstract Validator Classes

If for some reason you'd like to auto register validators inheriting **FluentValidation.AbstractValidator<T>**, you must instruct FastEndpoints at startup like so:

```cs
bld.Services.AddFastEndpoints(o => o.IncludeAbstractValidators = true);
```

Doing so will include any validator implementing the **FluentValidation.IValidator** interface in the registration.

### Duplicate validators

If there are duplicate validators discovered for the exact same request DTO in your solution, an exception will be thrown during app startup. when that happens, you need to instruct FastEndpoints which exact validator you want to use by specifying it in the endpoint configuration like so:

```cs
public override void Configure()
{
    Get("test");
    Validator<MyValidator>();
}
```

:::admonition type=tip

You can specify the validator in the endpoint config like above even if there are no duplicates in your solution and you'd just like to be explicit about which validator is being used by the endpoint.
:::

---

## Dependency Injection

Validators are used as singletons for [performance reasons](/benchmarks). I.e. there will only ever be one instance of a validator type. All requests to an endpoint will use that single instance for validating the incoming request. You should not maintain state in your validators. If you need to resolve scoped dependencies in your validators, you may do so as shown [here](dependency-injection#validator-dependencies).

---

:::admonition type=info

For simple input validation, you can use **DataAnnotations** (for ex: **[Required]**, **[StringLength]**, etc.) on request DTOs instead of creating a FluentValidation validator. However, only one validation strategy is valid per endpoint. If both are present, only the fluent validator runs. Annotation support must be enabled like so:

```cs 
app.UseFastEndpoints(c => c.Validation.EnableDataAnnotationsSupport = true) 
``` 

:::

:::admonition type=info

By default, FastEndpoints applies the [property naming policy](configuration-settings#specify-json-serializer-options) of the application to all property names/keys of validation errors for consistency. If this behavior is not desired, it can be disabled like so:

```cs 
app.UseFastEndpoints(c => c.Validation.UsePropertyNamingPolicy = false)
``` 

:::