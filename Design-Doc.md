
A collection of
 small tools for managing vocaloid musics

Group-name: `mikufan.cx.vtool.<layer>.<module>.[<api/imple>].<name>.[<<other folder structures>>]`

Project structure 5 layers:

| Layer       | Description                                                                                                      | Depends on               | Example                                      |
|-------------|------------------------------------------------------------------------------------------------------------------|--------------------------|----------------------------------------------|
| App         | Nothing special, just a spring-boot app/micronaut app/pure kotlin app wrapper around a specific core logic. It handles and only handles the wiring and setup for core-logic, e.g. provide the service-impl for specific core-logic. This layer does not contain any core logic as these should go to next layer| 1. Core-logic<br>2. Service-impl<br>3. Shared-module (possibly) | A spring-boot app started from Clikt          |
| Core-logic  | Starting from here, everything is a library, so dependencies are kept minimal.<br>The name of the module is the same as the wrapper app module but with a -core suffix. Each module starts with a single MainService class that implement `Runnable` interface and the `run` function is the main method that does the job.<br>The MainService can then have other dependencies to do a particular job. Such dependencies can either be embedded inside the module, or saperatly implemented from the service-api/service-impl module.<br>The app layer simply calls `MainService.run()` | 1. Service-api: core-logic must not rely on a particular service-impl, but only service-api<br>2. Shared-module | The core logic of exporting a niconico favorite list into a vocadb importable CSV file |
| Service-impl | The implementation of service-api                                                                                 | 1. Service-api<br>2. Shared-module | Concrete implementation                       |
| Service-api  | Where SOLID principle is enforced, only contains interfaces                                                       | 1. Shared-module          | NicoApi and Vocadb Api, also caching of Api calls |
| Shared-module | Only contains POJOs and enums, possibly some other utility                                                       |                            | CSV file models                              |

No need to create everything at beginning.

Start by App, core-logic, and shared-module first, where core-logic contains all classes from service-api/impl, and no need to do api/impl saperation either

Then later on when more and more apps are created, we can start extract out common codes into service-api/impl.

