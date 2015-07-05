The following is a name-spaced list of all the plugins shipped with the mule gradle plugin. As for version 2.0 these plugins are hosted in the gradle plugins site. Prior versions are hosted in the Mulesoft community maven repository.

2.0 Plugins List
----------------

The following is the namespaced version of the mule plugins.

| Name                             | Description                                          |
|----------------------------------|------------------------------------------------------| 
| `com.mulesoft.mule`              | Base mule plugin for mule apps, cross-ide.           |
| `com.mulesoft.studio`            | Base plugin + Anypoint Studio Support.               |
| `com.mulesoft.mule-domain`       | Base plugin for building mule-domains, cross-ide.    |
| `com.mulesoft.studio-domain`     | Base domain plugin | Anypoint Studio Support.        |
| `com.mulesoft.mule-dependencies` | Plugin for building java apps with mule embedded.    |
| `com.mulesoft.mmc`               | Allows deployment of apps to the Management Console. |
| `com.muelsoft.cloudhub`          | Allows deployment of apps to the CloudHub iPaaS.     |
| `com.mulesoft.mule-agent`        | Allows deployment of apps to ESB using the new Agent.|

### Implied Plugin Application

The plugins in the left column are applied automatically when applying the plugins in the right-column.

| Name                             | Applied By                               |
|----------------------------------|------------------------------------------|
| `com.mulesoft.mule-run`          | `com.mulesoft.mule`                      |
| `com.mulesoft.mule-deploy`       | `com.mulesoft.mule`                      |
| `com.mulesoft.mule-dependencies` | `com.mulesoft.mule`                      |
| `base-java`                      | `com.mulesoft.mule`                      |
| `com.mulesoft.mule`              | `com.mulesoft.studio`                    |
| `eclipse`                        | `com.mulesoft.studio` and `studio-domain`|
| `com.mulesoft.mule-domain`       | `com.mulesoft.studio-domain`             |


Legacy Plugins List
-------------------

The following is the list of plugins available in the 1.x series of the plugin distribution.

| Name                | Description                                          |
|---------------------|------------------------------------------------------| 
| `mule`              | Base mule plugin for mule apps, cross-ide.           |
| `mulestudio`        | Base plugin + Anypoint Studio Support.               |
| `mule-domain`       | Base plugin for building mule-domains, cross-ide.    |
| `mule-dependencies` | Plugin for building java apps with mule embedded.    |
| `mmc`               | Allows deployment of apps to the Management Console. |
| `cloudhub`          | Allows deployment of apps to the CloudHub iPaaS.     |

### Implied Plugin Application

The plugins in the left column are applied automatically when applying the plugins in the right-column.

| Name                | Applied By     |
|---------------------|----------------|
| `mule-run`          | `mule`         |
| `mule-deploy`       | `mule`         |
| `mule-dependencies` | `mule`         |
| `base-java`         | `mule`         |
| `mule`              | `studio`       |
| `eclipse`           | `studio`       |
