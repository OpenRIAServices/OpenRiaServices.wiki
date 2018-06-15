# Open Ria Services - Roadmap/Vision

The below areas are areas that are identified as extra interesting for future development.
The different points are not prioritized and none of them are promised to ever be implemented.
In general most development is focused on small investments to unlock easy to reach but inpactful features.
It is most about *evolution and not revolution*.
Apart from the features below, performance improvements are always interesting.

This list contains areas where *community investment* is extra appreciated and contains issues of varying size.
**If you are interested in developing a feature**, please open an issue if none exist in order to start an discussion so help and additional information/hints can be provided.


https://github.com/OpenRIAServices/OpenRiaServices/issues/127 can be used for feedback and other discussions.


## Client

- Add more transport (cross platform) options
  - Cross platform WCF Soap (working prof of concept exist at https://github.com/Daniel-Svensson/OpenRiaPlayground/tree/master/HttpClient)
  - Cross platform HttpClient based transport (working prof of concept exist at
   https://github.com/Daniel-Svensson/OpenRiaPlayground/tree/master/HttpClient)
- Structural chagens
  - Split OpenRiaServices…Client.Web into .Wcf assembly and &quot;web&quot; (&quot;binary endpoint&quot;
  - Consider &quot;transports&quot; (DomainClientFactory) implementations from &quot;Client.Core&quot; nuget
    - Consider separate nuget for wcf rest transport
- Improved EntityRef with FK based lookup in O(1) instead of O(n) ( https://github.com/OpenRIAServices/OpenRiaServices/issues/6)
  - An (untested) implementation exists (https://github.com/Daniel-Svensson/OpenRiaServices-1/tree/feature/entity_ref)
    -  needs to consolidare code shared with normal EntityRef to reduce code duplication
    - Add tests for both kinds
    - Update codegen to use new type
- Expose more internal types
  - ~For relection: MetaType and MetaMember~ (Released in 4.5.3)
  - Entity visitors ?
- Look into client side caching status (OutputCache support)
- Extensibility
  - Consider allowing access to server headers (or just add hints to documentation)
- Update supported target frameworks
  - Add netstandard2.0 target
  - Look into if netstandard 1.3 should remain
  - Reconsider Silverlight support (intends to include it in next update
- Look into Controls package and se what can be useful for other targets
  - Primary WPF / desktop
- Look into Silverlight.MVVM package and se what can be useful for other targets
  - Primary WPF / desktop
- Look into moving ComboBox project into controls project
- Investigations (long term)
  - Look into using EF.core  for change tracking etc instead of current approach which mimics the &quot;ObjectContext&quot; approach popular in EF 4 and EF 5.
  - Look into using odata library or any other standard for query serialization/deserialization

## Server

- Consider shipping SOAP endpoint by default
- Replace synchronous  Invoke, Query, Submit with Task based &quot;async&quot; methods
  - Required to update Hosting (WCF) for true async invoke (for better perf)
- Multitarget net4x and netstandard
- sdd built in support for enitiyframeworkcore
- NEW asp.net &quot;MVC&quot;/owin hosting with netsdandard 2.0 support

Look into using asp.net MVC hosting (DomainController project) for DomainService

-
  - Anything wcf specific should be removed from server project
  - Release the &quot;DomainController project as a new Hosting option
- asp.net Core hosting (long term goal)
  - add asp.net core hosting of services
- Add benchmarks for server operations to Benchmarks repository
- Look into simplifying configuration via code
  - Is [https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/options) a
- Look into default support for dependency injection ( [https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection))
-

## Infrastructure/Other

- Stop with dual release signed/unsigned (only keep signed)
  - Depreciate .signed. nuget packages and keep all assemblies signed
  - This will make mainanance, ci and testing a lot easier
- Reconsider nuget package naming
  - Client packades should use &quot;OpenRiaServices.Client.\*&quot;
  - Server packades should use &quot;OpenRiaServices.Server.\*&quot;
  - Should &quot;transports&quot; have own &quot;namespaces&quot;?
    - Client.Transports.Wcf or Client. Wcf
- Use VS 2017 for building all projects
  - The &quot;hard part&quot; of building Silverlight projects is already solved, what remains is to get CI builds working (VSTS build requires adding script for Silverlight SDK installation as part of build)
- Reorganize folder structure

This should allow flattening the hierarcy as well as make it easier to use shared settings in the form of Directory.props and .targets

Since VS 2017 support multitargeting no separate folders are required for Silverlight/desktop etc. Should we have a &quot;Transports&quot; folder under client with Wcf, Web (binary), BinaryHttpClient

-
  - Framework/Source
    - Client
      - Client (OpenRiasServices.DomainServices.Client)
      - Web/WCf? (OpenRiasServices.DomainServices.Client.Web)
      - Controls
      - MVVM? ..
    - Server
      - Server
      - Hosting
  - Tooling (? Maybe separate repro)
  - Test
    - Client
    - Web
- Documentation
  - Look into possibility of getting documentation from MSDN and updating it
  - Add more documentation for new features
  - Add Getting started project
- Add samples repository
  - Silverlight sample
  - WPF sample
  - Silverlight+WPF with portable library
  - Xamarin mobile sample
- Release updated tooling
  - Add all code generation settings to tooling window
  - Add official VS2017 support
  - Update nuget packages referenced by samples / items
- Setup storage for large files required for testing
