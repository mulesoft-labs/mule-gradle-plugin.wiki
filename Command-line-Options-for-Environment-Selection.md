+ Command-line Options for Environment Selection

The following plugins allow environment selection through command-line project properties:

* MMC
* CloudHub
* MuleAgent

The names of the properties for selecting then environments are as follows:

| Environment |       Property         |
|-------------|------------------------|
| MMC         | `mmcEnvironment`       |
| CloudHub    | `cloudhubEnvironment`  |
| MuleAgent   | `muleAgentEnvironment` |

I.E to select an environment in the command line for CloudHub:

    $ gradle clean deploy -PcloudhubEnvironment=prod