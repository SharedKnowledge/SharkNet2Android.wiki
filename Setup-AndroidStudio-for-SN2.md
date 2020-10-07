# Clone and run
SN2 uses some libraries from parallel repositories. They are part of this repository. Clone this project. It compiles and runs with Android. If not, please contact [me](https://github.com/thsc42). We will fix it quickly.

# Details
If your are interested: SN2 used several libraries from parallel projects. See also build.gradle (Module: app) under your Gradle Scripts.

**ASAPAndroidService** is an Android component. See folder _ASAPAndroidService_ under your project root. There is an .aar file which is product of a compiled [ASAPAndroid](https://github.com/SharedKnowledge/ASAPAndroid) project. Note: ASAPAndroid already contains the ASAP protocol and API in repository [ASAPJava](https://github.com/SharedKnowledge/ASAPJava). 

**ASAPCertificate** is an SN2 component. It is the decentralized PKI implementation. This project is hosted in [its own repository](https://github.com/SharedKnowledge/ASAPCertificateExchange). The tested version is in the _app/libs_ folder in your project root.

**MakanJava** is an SN2 component. It is the decentralized chat implementation. This project is hosted in [its own repository](https://github.com/SharedKnowledge/MakanJava). The tested version is in the _app/libs_ folder in your project root.

Feel free to replace those libs with new versions. Make sure, you changed entries in build.gradle (Module: app) if necessary.


