<h1> Welcome to MediaSharp 👍💯 

## Core Functionality

This is library is a wrapper for the mediator pattern
that allows better and faster implementation of patterns
like **CQRS**.
<br>Currently the library is divided in 3 principal components :
1. _`IRequest<TResult>`_ where IRequest is an interface that has to be implemented by any kind of
class/record<br>
2. _`IRequestHandler<IRequest<TResult>, TResult>`_ where the implementing class will need to implement
a method like `Task<TResult> HandleAsync(IRequest<TResult> request, CancellationToken cancellationToken)` that has any type of custom 
logic a developer wants to implement.<br>
3. _`IMediator`_ that has a single callable method called `SendAsync(IRequest<TResult> request, CancellationToken cancellationToken)`
that will internally dispatch the request to the correct `IRequestHandler`.<br>

### Request & Handler Example
```csharp

public class Animal{
    public string Specie { get; set; }
    public int Id { get; set; }
}

public record class GetAnimalsBySpecie(string specie) : IRequest<Animal>;

[CallableHandler]
public partial class GetAnimalBySpecieHandler : IRequestHandler<GetAnimalsBySpecie, Animal>{
    public async Task<Animal> HandleAsync(GetAnimalsBySpecie request, CancellationToken){
        return await //... Whathever the logic is;
    }
}

```

### Usage Example

```csharp

public class SomeService{
    private readonly IMediator _mediator;
    
    public SomeService(IMediator mediator) {
        this._mediator = mediator;
    }

    public async Task<Animal> DoStuff(CancellationToken cancellationToken){
        return await this._mediator.SendAsync(new GetAnimalsBySpecie("Mammals"), cancellationToken); 
    }
}

```

***

## Source Generator

MediaSharp uses an implemented by hand SourceGenerator that based on the handlers marked with the `[CallabaleHandlerAttribute]`
will generate some code that will make the library work.<br>
The thing the developer must do is to declare the `IRequestHandler` implementing class as _**partial**_ so the Source Generator is<br> 
free to extend the class with another partial.

