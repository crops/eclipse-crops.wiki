#### Prepare your UI test authoring environment

1. Download the Application Under Test (AUT):
   1. For testing the development environment of the ```eclipse-crops``` plugin itself ("Papa"):  
      1. [Eclipse IDE for Eclipse Committers](http://www.eclipse.org/downloads/packages/eclipse-ide-eclipse-committers/neon1a)  
   1. For testing the ```eclipse-plugin``` as installed ("Baby"):  
      1. [Eclipse IDE for C/C++ Developers](http://www.eclipse.org/downloads/packages/eclipse-ide-cc-developers/neon1a)  
1. Install a clean copy of the AUT.
1. In your ```eclipse-crops``` plugin development environment ("Papa"):
   1. Install the ```RCPTT IDE``` plugin with ```Help... > Install New Software...``` from the ```Testing``` category of http://download.eclipse.org/release/neon
   1. Restart the ```Eclipse IDE```
   1. Import an existing ```RCPTT Test Project``` with ```File > Import... > General > Existing Projects into Workspace``` or
   1. Create a new ```RCPTT Test Project``` with ```File > New... > Project... > RCPTT Test Project```

```
NOTE:  
      If you are importing an existing project, you will probably NOT want to
      "Copy into existing workspace", as it is highly recommended to keep your
      workspace and your source tree completely separated. If you are creating
      a new project you will want to create it in a new branch where you cloned
      'eclipse-crops', so uncheck "Use default location"
```