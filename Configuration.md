SuperMQL has there own configuration file. It is named as **SuperMQL.Config.xml** . It is located on same path from where SuperMQL.jar is running.

If you can't find configuration file, you can also execute command `config` to find current path of the file. See screenshot:

![List Configuration](https://github.com/fervort/SuperMQL/blob/master/Docs/images/ListConfiguration.png?raw=true) 

This command will show current path of the configuration file as well as all available configuration.

> NOTE: Every time you start the SuperMQL, if configuration file is not present on the current path then it will be created automatically. 

# Possible Configuration: 
## Editor Mode:
At this moment, 2 editors are supported, basic and advance.
basic mode is like a normal command prompt and advance mode has more functionalities like showing text in color, showing suggestions on click of tab, etc 

It has been observed that, on some computers where there is restricted access for execution, can't use advance mode properly that is the reason both the modes are supported. We are planning to deprecate basic mode in future releases.
 
By default advance mode is enabled. In case, it is not working for you, you can enable basic mode using this configuration.

add following line in the configuration file, in case you want to enable basic mode: 

`<EditorMode>basic</EditorMode>`

## Enable debugging :

We have implemented very basic logging (without using any logging framework). If some functions are not working as expected, this mode can be enabled . Please take a not that, at this moment, it shows logs on the console and doesn't write in any file. 

`<EnableDebugging>yes</EnableDebugging>`


# Complete Log file:
Complete log file could look like this :

`<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<SuperMQLConfiguration>
  
	 <IsConfigCreated>yes</IsConfigCreated>
	 <EditorMode>basic</EditorMode>
	 <EnableDebugging>yes</EnableDebugging>

</SuperMQLConfiguration>`