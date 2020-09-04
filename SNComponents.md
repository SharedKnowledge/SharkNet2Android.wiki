[root](https://./SNComponents#Root-components)

SN2 is a showcase, test platform and playground to implement new application components. Here are some SN2 component rules:
* No circular dependencies. Components can use others but vice-versa. There is a component hierarchy. Components with no further dependencies are called root compoments
* Components implement the [ASAPApplicationComponent](http://sharksystem.net/asap/javadocASAPAndroid/index.html?net/sharksystem/asap/android/apps/ASAPActivity.html) interface.
* There is an example that shows how it can be integrated with [SharkNetApp](https://github.com/SharedKnowledge/SharkNet2Android/blob/master/app/src/main/java/net/sharksystem/sharknet/android/SharkNetApp.java).

# Root components



