+ DSL to Deploy to the Mule Agent

Starting from Mule 3.6, enterprise customers have the ability to deploy through the new Mule Agent [more info](https://developer.mulesoft.com/docs/display/current/The+Mule+Agent).

The plugin has the ability of deploying through the agent's API and deploy to both standalone instances and clusters.

The following is a complete example of its DSL.

```groovy
apply plugin: 'mule-agent'

muleAgent.environments {
    development cluster {
        node1 baseUrl: 'http://10.11.10.11:9999/mule'
        node2 baseUrl: 'http://10.11.10.12:9999/mule'
    }

    production cluster {
        node1 baseUrl: 'http://12.11.10.11:9999/mule'
        server2 baseUrl: 'http://12.11.10.12:9999/mule'
    }

    myserver baseUrl: 'http://14.11.10.11:9999/mule'

    defaultEnvironment = 'myserver'
}
```

The property defined by `defaultEnvironment` can refer *only to top level environments* (as opposed to individual cluster nodes) and can be overridden through a command-line project property: `muleAgentEnvironment`.

This way, the environment in which to deploy can be defined through the command line build like in the following example:

    $ gradle clean deploy -PmuleAgentEnvironment=dev
