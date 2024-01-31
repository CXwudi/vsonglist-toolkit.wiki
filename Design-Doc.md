
A collection of
 small tools for managing vocaloid musics

Group-name: `mikufan.cx.vtool.<layer>.<module>.[<api/imple>].<name>.[<<other folder structures>>]`

Project structure 5 layers:

| Layer       | Description                                                                                                      | Depends on               | Example                                      |
|-------------|------------------------------------------------------------------------------------------------------------------|--------------------------|----------------------------------------------|
| App         | Nothing special, just a spring-boot app/micronaut app/pure kotlin app/serverless function around a specific core logic. It handles and only handles the wiring and setup for a Core module. All business logic should go to next layer, Core layer| 1. Core<br>2. Component<br>3. Shared-module | A spring-boot app started from Clikt          |
| Core | Starting from here, everything is a library, so dependencies are kept minimal.<br>The name of the module is the same as the wrapper app module but with a -core suffix. Multiple App module can share a single core module but discouraged.<br>Each module starts with a single `MainService` class as the main and starting point. Such class can be one of `Runnable`, `Consumer`, `Function`, `Producer` interface. Optionally the module can implement multiple of these interface where one delegate to another.<br>The MainService of course need to delegate some logic to other components, in which the component can either be embedded inside this module, or saperately implemented in the component module to share common logics.<br>`MainService` should contain all necessary business logic codes (including IO operation) so that the App module can just run it after a proper setup| 1. Component<br>2. Shared | The core logic of exporting a niconico favorite list into a vocadb importable CSV file |
| Component | Anything that are shared between Core or Component layers should go here.<br>All Component modules are separated into api/impl two modules to minimize library dependencies declaration, except if a component module is only used by Core layers.  | 1.Shared | Api Interfaces, IO readers/writers  |
| Shared | Only contains POJOs and enums, possibly some other utility |  | CSV file models |

No need to create everything at the beginning.

Start by App, Core, and Shared first, where Core modules contains all classes from the Component layer, without any api/impl separation

Then later on when more and more apps are created, we can start extracting common codes into the Component layer, with api/impl separation.
