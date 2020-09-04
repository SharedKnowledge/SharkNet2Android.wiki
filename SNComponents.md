**Topics**
* [Root components](./SNComponents#root-components)
* [Dependent components](./SNComponents#dependent-components)
* [Write you own component](./SNComponents#write-you-own-component)

SN2 is a showcase, test platform and playground to implement new application components. Here are some SN2 component rules:
* No circular dependencies. Components can use others but vice-versa. There is a component hierarchy. Components with no further dependencies are called root compoments
* Components implement the [ASAPApplicationComponent](http://sharksystem.net/asap/javadocASAPAndroid/index.html?net/sharksystem/asap/android/apps/ASAPActivity.html) interface.
* There is an example that shows how it can be integrated with [SharkNetApp](https://github.com/SharedKnowledge/SharkNet2Android/blob/master/app/src/main/java/net/sharksystem/sharknet/android/SharkNetApp.java).
* Each Component uses its own ASAPEngine and can be distinguished from other by its format.

# Root components
## Secure Key and contact management
Contact and certificate management is implemented in package [net.sharksystem.persons](https://github.com/SharedKnowledge/SharkNet2Android/tree/master/app/src/main/java/net/sharksystem/persons).

The [PersonsStorage](http://sharksystem.net/asap/javadocASAPCertificates/net/sharksystem/persons/PersonsStorage.html) facade gives access to all relevant methods in this component. Have a look at the [ASAP Certificate Component Wiki](https://github.com/SharedKnowledge/ASAPCertificateExchange/wiki) for more details.



# Dependent components
## Makan

## Write you own component
