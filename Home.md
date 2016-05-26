There have been innumerable papers, posts and articles providing guidelines on how to design RESTful web services. Most of these guidelines are intended to make the behavior of web services more predictable for humans and machines alike. For example, the appropriate use of HTTP verbs allows developers to easily distinguish safe operations (such as `GET` and `HEAD`) from unsafe operations (such as `POST` and `DELETE`). Intermediate proxy servers can use this same information and more to make caching decisions. The plethora of HTTP headers provide many additional ways to express metadata and API structure in a standardized form.

While this slowly evolving consensus on "the right way" to design new APIs makes understanding such APIs easier, it does not necessarily help when actually consuming them. While HTTP libraries and tools expose all the underlying components (HTTP verbs/methods, headers, etc.) the burden of actually interpreting and combining all the pieces still lies with the developer. Let us take a look at an example:

Assume the URI `/people/` represents a collection of address book entries. `GET`ing the collection itself returns all entries. `GET`ing an URI like `/people/someid` gives you a single entry. `POST`ing to the collection adds a new element to it and returns the URI of the newly created resource using the Location header.

Pretty standard stuff, right? The problem is that all this knowledge currently only exists in your head. When you actually perform operations on the collection in your code you are usually manually building your `GET`s and your `POST`s while serializing and deserializing message bodies to and from JSON.

```csharp
// TODO: Sample code
```

This is where TypedRest comes in. TypedRest is a library (Java and .NET) for consuming RESTful APIs that behave in a "predictable" way. Rather than applying your knowledge about how a REST collection usually behaves you simply tell the library that this particular endpoint *is* a collection and get a collection-like interface in return.

```csharp
// TODO: Sample code
```

TypedRest uses a classic object-oriented approach to provide you with building blocks for modeling REST endpoints. Behavior of endpoints is described by inheritance while navigation between them is described by composition. In other words, you derive a class from a type such as `CollectionEndpoint` to express that it represents a collection and you add properties that provide other classes to express child-resources.

```csharp
// TODO: Sample code
```

TypedRest is all about nomenclature and patterns: An endpoint describes any resource addressable via an URI. An element endpoint is a singular resource that can be read, modified and deleted. A collection endpoint is a container for multiple element endpoints. A trigger endpoint is a resource that performs some server-side action as a reaction to a POST call. There are also a number of more specialized endpoint types such as pagination-aware collections. Each of these endpoint types has one or more corresponding classes in TypedRest.

The only requirement on the server-side is that at least a part of the underlying pattern is implemented. For example, a collection endpoint class works as long as the server responds with an array of elements when `GET`ing the collection while `GET`ing a child endpoint provides a single element of the same type. If adding new elements via POST is not supported (yet) this will simply result in an exception at runtime when calling `.AddAsync()`. For more graceful degradation TypedRest also exposes information about "allowed" methods as reported by HTTP OPTIONS.

Difference to:
 * SOAP
 * Swagger and co.

Why not auto-generated?
 * Loose coupling, versioning
 * False positives/negatives due to partially implemented patterns
 * Graceful upgrade/downgrade

Opinionated and pragmatic:
 * No custom MIME types
 * HATEOAS is optional
 * Links in header instead of body
 * RPC-like endpoints are allowed

Extensible and modifiable through inheritance:
 * `CollectionEndpoint`
 * `CollectionEndpointBase`
 * `ElementEndpoint`

Features:
 * Thread-safe
 * Fully async on .NET
 * PowerShell Template vs. Maven Archetype