By default, a fair set of modules and dependencies are enabled in the `providedCompile` configuration. This aids unit-testing and compilation of custom code that might be packaged with your mule applications. This section describes the dependencies enabled by default and categorised with the nomenclature used by the dependencies DSL.

The list of modules can be obtained at any time by running the `muleDeps` task.

## Core libs (mule.coreLibs)
 * `core`

## Modules (mule.modules) 
* `spring-config`
* `client`
* `cxf`
* `db` 
* `http`
* `json` 
* `management`
* `scripting`
* `sxc`
* `ws`
* `xml`

## Transports (mule.transports)
* `file`
* `http`
* `jms`
* `vm`

## Core libs EE (mule.eeCoreLibs) 
* `core-ee`
Modules EE (mule.eeModules): 
* `spring-config-ee`
* `data-mapper`
* `boot-ee`
* `batch-ee`

## Transports EE (mule.eeTransports)
None EE transports are enabled by default.