# Design Doc

A collection of small tools for managing vocaloid song list

## About Api/Impl separation

Api/Impl separation is good. It can resolve cyclic dependencies, minimizing dependencies in the App layer, but it comes at the cost of verbose and tedious management.

Therefore, api/impl separation is only applied when needed.

## Project Structure (a.k.a Gradle Project Hierarchy)

Group-name: `mikufan.cx.vtool.<layer>.<module>.[<api/imple>].<name>.[<<other folder structures>>]`

The project is structured into 4 layers:

| Layer | Description | Depends on | Example |
|--|--|--|--|
| App         | This is a simple spring-boot app/micronaut app/pure kotlin app/serverless function that revolves around a specific core logic. It is responsible for the configuration and setup of a Core module. All business logic should be placed in the next layer, the Core layer| 1. Core<br>2. Component (impl)<br>3. Shared-module | A spring-boot app initiated from Clikt          |
| Core | From this point onwards, everything is a library, hence dependencies are kept to a minimum.<br>The module's name is identical to the wrapper app module but with a -core suffix. It's possible for multiple App modules to share a single core module, but it's not recommended.<br>Each module begins with a single `MainService` class as the primary entry point. This class can be one of `Runnable`, `Consumer`, `Function`, `Producer` interface. Optionally, the module can implement multiple of these interfaces where one delegates to another.<br>The `MainService` needs to delegate some logic to other components, which can either be embedded within this module, or separately implemented in the component module to share common logics. If a component module has a api/impl separation, then only the Api module can be depedent on, and let the App module import the proper impl module.<br>`MainService` should include all necessary business logic codes (including IO operation) so that the App module can just run it after a proper setup| 1. Component (api only if possible)<br>2. Shared | The core functionality of exporting a niconico favorite list into a vocadb importable CSV file |
| Component | Any shared elements between Core or Component layers should be placed here, except POJO/utilities that goes to the Shared layer.<br>All Component modules are divided into api/impl two modules to minimize library dependencies declaration, unless a component module is only used by Core layers.[^1] | 1.Shared | Api Interfaces, IO readers/writers  |
| Shared | This layer only contains POJOs and enums, and possibly some other utilities |  | CSV file models |

There's no need to create everything from the start.

Begin with App, Core, and Shared first, where Core modules contain all classes from the Component layer, without any api/impl separation

As more apps are created, common codes can be extracted into the Component layer, with api/impl separation.

## About Api/Impl separation

[^1]: Api/Impl separation is beneficial. It can solve cyclic dependencies, minimizing dependencies in the App layer, but it requires more management. Therefore, api/impl separation is only applied when necessary.
