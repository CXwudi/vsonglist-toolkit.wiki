
A collection of
 small tools for managing vocaloid musics

Group-name: `mikufan.cx.vtool.<layer>.<module>.[<api/imple>].<name>.[<<other folder structures>>]`

Project structure 5 layers:

| Layer       | Description                                                                                                      | Depends on               | Example                                      |
|-------------|------------------------------------------------------------------------------------------------------------------|--------------------------|----------------------------------------------|
| App         | Nothing special, just a spring-boot app/micronaut app/pure kotlin app wrapper around a specific core logic. It handles the wiring and setup for core-logic, e.g. provide the service-impl for specific core-logic. | 1. Core-logic<br>2. Service-module | A spring-boot app started from Clikt          |
| Core-logic  | Starting from here, everything is a library, so dependencies are kept minimal.<br>The name of the module is the same as the wrapper app module but with a -core suffix. Each module contains a single MainService class that does the job.<br>The MainService can then have other dependencies to do a particular job. Such dependencies can be services from the service-api module or embedded separated components.<br>The wrapper app just sets up MainService and calls it to get the job done. | 1. Service-api: core-logic must not rely on a particular service-impl, but only service-api<br>2. Shared-module | The core logic of exporting a niconico favorite list into a vocadb importable CSV file |
| Service-impl | The implementation of service-api                                                                                 | 1. Service-api<br>2. Shared-module | Concrete implementation                       |
| Service-api  | Where SOLID principle is enforced, only contains interfaces                                                       | 1. Shared-module          | NicoApi and Vocadb Api, also caching of Api calls |
| Shared-module | Only contains POJOs and enums, possibly some other utility                                                       |                            | CSV file models                              |

No need to createeverything at beginning.

Start by App and
shared-module first, where core-logic service-api, and service-impl are merged
in App first, but observing the group-name structure and traded as each folder
is like a saperated gradle module with its own dependencies. That means, codes that
belongs to core-logic and shared-service must not contains App's specific
codes/annotations (e.g. @Component, @ConfigurationProperties)
