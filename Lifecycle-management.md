As well as constructing services, IOC containers are responsible for managing their lifetimes as well, and calling `Dispose()` on any services that implement `IDisposable`.

Most IOC containers manage lifecycles by a hierarchical system of containers, or nested scopes in ASP.NET Core parlance, with a new child container being created for each web request. The ASP.NET Core abstractions define three different lifetimes: `Scoped`, `Singleton` and `Transient`.

While FactoryFactory supports these three lifetimes, it also offers a more flexible approach that allows you to use custom lifecycles. FactoryFactory defines two aspects to lifecycle management: caching and tracking. **Caching** controls how often a service is created, and under what contexts an existing one is re-used. **Tracking** controls when a service is disposed, if it implements `IDisposable`.

In addition to the three standard lifetimes, FactoryFactory also includes an `Untracked` lifecycle. These are as follows:

| Lifecycle   | Creation/caching | Tracking | Notes |
| ----------- | ---------------- | -------- | ----- |
| `Scoped`    | **One per scope:** The same instance is shared by all objects created within the same scope (e.g. the same web request). | The instance is disposed when the scope from which it was requested is disposed. | This is as expected by the .NET Core `Scoped` lifetime. |
| `Singleton` | **One per root-level container:** One instance is created by the root-level container and shared by all subsequent requests to that container and all its descendants. | The instance is disposed when the root-level container is disposed. | This is as expected by the .NET Core `Singleton` lifetime. |
| `Transient` | **One per injection:** An object graph may receive multiple instances. | The instance is disposed when the container from which it was requested is disposed. | Note that version 1.0.0 and 1.0.1 incorrectly implement this as once per request. Although this passes Microsoft's unit tests, it is contrary to their documentation. See #23 for info. |
| `Untracked` | **One per injection:** An object graph may receive multiple instances. | The instance is not disposed. | |