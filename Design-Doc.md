

A collection of
 small tools for managing vocaloid musics

Group-name: `mikufan.cx.vtool.<layer>.<module>.[<api/imple>].<name>.[<<other folder structures>>]`

Project structure 5 layers:


Layer | Description | Depends on | Example
-- | -- | -- | --
App | nothing special,   just a spring-boot app/micronaut app/pure kotlin app    wrapper around a   specific core logic   It has handle the   wiring and setup for core-logic, e.g. provide the service-impl for specific   core-logic | 1. Core-logic 2. Service-module | A spring-boot app started from Clikt
Core-logic | Starting from here, evetything is a library, so dependencies are kept minimal. The name of the module is the same wrapper app module but with a -core suffix. Each module contains a single MainService class that do the job, The MainService can then   have other dependencies to do particular job. Such dep can be service from   service-api module or embedded saperated coponent.    The warpper app   just setup MainService and call it to have the job done | 1. Service-api: core-logic must not rely on particular service-impl, but only service-api 2. Shared-module | the core logic of exporting a niconico favourite list into a vocadb importatble CSV file
Service-impl | The implementation   of service-api | 1. Service-api 2.Shared-module | Concrete   implementation
Service-api | Where SOLID   principle is forced, only contains interfaces   Possibly some   helper and small wrapper around this API are also fine | 1. Shared-module | NicoApi and Vocadb Api, also caching of Api calls
Shared-module | Only contains POJO   and enums, possible some other utility |   | CSV file models

No need to createeverything at beginning.

Start by App and
shared-module first, where core-logic service-api, and service-impl are merged
in App first, but observing the group-name structure and traded as each folder
is like a saperated gradle module with its own dependencies. That means, codes that
belongs to core-logic and shared-service must not contains App's specific
codes/annotations (e.g. @Component, @ConfigurationProperties)

