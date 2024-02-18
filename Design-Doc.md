# Design Doc

This project consists of a set of small tools designed for managing a Vocaloid song list.

## Project Structure (Gradle Project Hierarchy)

The project follows a specific naming convention for its structure: `mikufan.cx.vtool.<layer>.<module>.[<api/imple>].<name>.[<<other folder structures>>]`.

The project is divided into four main layers:

- **App Layer**
  - **Description**: This layer consists of a simple Spring Boot app, Micronaut app, pure Kotlin app, or serverless function that is built around a specific business logic. It is responsible for configuring and setting up a Business Logic module.
  - **Dependencies**: Business Logic, Component (impl), Shared, Util
  - **Example**: A Spring Boot app initiated from Clikt

- **Business Logic Layer**
  - **Description**: From this layer onwards, everything is treated as a library, hence dependencies are kept to a minimum. This layer only contains the business logic, which can be thought of as the implementation of a flow chart. Codes that rely on a library are abstracted into another impl module in the Component layer, leaving only the interfaces in the business logic. Therefore, business logic modules must not have any library dependencies, or it can be said that the only dependencies are modules from Shared and Component layers. Be aware that deciding the level of abstraction can be challenging. If some business logic can be shared between different modules in App or Business Logic layer, it should go to the Component module.
  - **Example**: The business logic, agnostic to concrete library or implementation, of exporting from a Niconico favorite list into a VocaDB importable CSV file

- **Component Layer**
  - **Description**: Any shared business logic between Business Logic or Component layers should be placed here. All Component modules are divided into api/impl two modules to minimize library dependencies declaration, with an exception where a component module is only used by the Business Logic layer. For the api modules, the only dependency allowed is modules from the Shared layer.
  - **Example**:
    1. API Interfaces of IO read/write <-> Implementation using Jackson CSV
    2. API Interfaces of mapping a Vocadb song entry of a Niconico PV <-> Implementation using Spring 6 Declarative Http Interface + Spring Cache

- **Shared Layer**
  - **Description**: This layer only contains POJOs and enums
  - **Example**: CSV file models

- **Util Layer**
  - **Description**: This layer contains utilities that are unrelated to any business logic. It can be thought of as a separate library that could be published. Optionally it can also have api/impl separation
  - **Example**: Spring Kotest util, Apache HttpClient util

## Notes

There's no need to create everything from the start. You can begin with a single pair of app/business-logic modules, with a single impl module in the Component layer implementing all interfaces from that business-logic module. Then, as more business-logic modules are created, common interfaces or common business logic can be extracted into the Component layer.
