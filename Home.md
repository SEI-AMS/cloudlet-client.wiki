# KD-Cloudlet (KVM-based Discoverable Cloudlets)

Cloudlets are discoverable, generic, stateless servers located in single-hop proximity of mobile devices, that can operate in disconnected mode and are virtual-machine (VM) based to promote flexibility, mobility, scalability, and elasticity. In our implementation of cloudlets, applications are statically partitioned into a very thin client that runs on the mobile device and a computation-intensive Server that runs inside a Service VM. Read more about cloudlets at [http://sei.cmu.edu/mobilecomputing/research/tactical-cloudlets/](http://sei.cmu.edu/mobilecomputing/research/tactical-cloudlets/).

KD-Cloudlet comprises a total of 7 GitHub projects:
- [pycloud](https://github.com/SEI-AMS/pycloud) (Cloudlet Server)
- [cloudlet-client] (https://github.com/SEI-AMS/cloudlet-client) (Cloudlet Client)
- [client-lib-android](https://github.com/SEI-AMS/client-lib-android) (Library for Cloudlet-Ready Apps)
- [client-lib](https://github.com/SEI-AMS/client-lib) (Java REST Client Library)
- [android-logger](https://github.com/SEI-AMS/android-logger) ([SLF4J](http://slf4j.org/) Logger for Android)
- [speech-server](https://github.com/SEI-AMS/speech-server) (Test server: Speech Recognition Server based on [Sphinx](http://cmusphinx.sourceforge.net/))
- [speech-android](https://github.com/SEI-AMS/speech-android) (Test client: Speech Recognition Client)

[Release Information](https://github.com/SEI-AMS/pycloud/wiki/Release-Information)

# Cloudlet Client

cloudlet-client is an Android app that is used to discover cloudlets in the environment and obtain cloudlet-ready apps that can interact with cloudlets at runtime to offload computation and data.

Upon execution, this version of the Cloudlet Client displays the App Store button that performs the following steps when pressed:

1. Asks for search criteria to discover available capabilities in the form of cloudlet-ready apps. Leaving it blank returns all available capabilities.
2. Discovers cloudlets in the environment using a protocol based on [zeroconf](http://www.zeroconf.org) and creates a list with all available cloudlets (IP address and port of the cloudlet server).
3. Sends requests to all cloudlets for the list of available cloudlet-ready apps.
4. Creates a list of unique cloudlet-ready apps and asks the user to select an app for installation. 

Once the user selects the cloudlet-ready app that is wishes to install, the  Cloudlet Client:

1. Sends an app request to the cloudlet and downloads the selected app.
2. Installs the app on the mobile device.
3. Displays the option to exit the Cloudlet Client or execute the installed cloudlet-ready app.

Cloudlet server information available at [pycloud](https://github.com/SEI-AMS/pycloud).

Library for creating cloudlet-ready aps available at [client-lib-android](https://github.com/SEI-AMS/client-lib-android/wiki).