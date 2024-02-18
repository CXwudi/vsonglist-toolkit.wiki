A collection of small tools for managing vocaloid song list

## Project Structure (a.k.a Gradle Project Hierarchy)

Group-name: `mikufan.cx.vtool.<layer>.<module>.[<api/imple>].<name>.[<<other folder structures>>]`

The project is structured into 4 layers:

- App
  - Description: This is a simple spring-boot app/micronaut app/pure kotlin app/serverless function that revolves around a specific core logic. It is responsible for the configuration and setup of a Core module. All business logic should be placed in the next layer, the Core layer.
  - Depends on: 
    1. Core
    2. Component (impl)
    3. Shared-module
  - Example: A spring-boot app initiated from Clikt

- Business Logic:
  - Description: From this point onwards, everything is a library, hence dependencies are kept to a minimum. <br> This module only contains the business logic, or think of it as **the implementation of a flow chart** where codes that rely on a library are abstracted away into another impl module in the Component layer, leaving only the interfaces in business logic. Hence business logic modules must not have any library dependencies, or should say that the only dependencies are modules from Shared and Component layers. <br> Be extremely aware that there is a big challenge in deciding the level of abstraction. Abstracting too high of course leaves too much business logic into the impl module in the Component layer. Abstracting too low can cause over-engineering, making a bunch of interfaces just for some small functionalities. <br> If some business logic can be shared between different modules in App or Business Logic layer, it should go to the Component module. <br> A module in this layer should have a class like `MainService` includes all necessary business logic codes (including IO operation) so that the App module, after the proper setup of everything, can just run `MainService` without calling other business logic before or after. This means for a CLI app, a single `MainService.run()` should be enough to do everything. As for a serverless function, simply delegates to `MainService` should be enough.
  - Example: The business logic, ignostic to concrete library or implementation, of exporting from a niconico favorite list into a vocadb importable CSV file

- Component
  - Description: Any shared business logic between Business Logic or Component layers should be placed here. All Component modules are divided into api/impl two modules to minimize library dependencies declaration, with an exception where a component module is only used by Core layers. For the api modules, the only dependency allowed is modules from the Shared layer. Think of it as we are writing kotlin multi-platform library. Then the concrete impl module can declare its own libraries.
  - Example: 
    1. Api Interfaces of IO read/write <-> Implementation using Jackson CSV
    2. Api Interfaces of mapping a vocadb song entry of a niconico PV <-> Implementation using Spring 6 Declarative Http Interface + Spring Cache

- Shared
  - Description: This layer only contains POJOs and enums
  - Example: CSV file models

- Util
  - Description: utilities that are unrelated to any business logic, think of it as it can be a separated library to be published
  - Example: spring kotest util, apache httpclient util

There's no need to create everything from the start.

Begin with App, Business Logic, and Shared first, where the Business Logic modules can contain all classes from the Component layer, but api/impl separation should be preserved

As more apps are created, common codes can be extracted into the Component layer
