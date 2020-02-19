Seed embeds a  powerful exception mechanism which allows you to provide parameterized messages and the associated fixes to your users.

In order to create a SeedException start by creating a enum implementing `ErrorCode`. This enum will contains all the error codes for a specific concern. For instance, the configuration of the application.

```java
package org.seedstack.seed.core.internal.application;

import org.seedstack.shed.exception.ErrorCode;

enum ApplicationErrorCode implements ErrorCode {
    MISSING_APPLICATION_IDENTIFIER,
    STORAGE_PATH_IS_NOT_A_DIRECTORY,
    ...
}
```

Then create a property file with the enum fully qualified name, under the `META-INF/errors` directory.

```
resources
|_ META-INF
   |_errors
     |_ org.seedstack.seed.core.internal.application.ApplicationErrorCode.properties
     |_ ...
```

This file will the contains the messages and the fixes for all the properties of the enum. They can contain placeholers declared using the `${myProperty}` syntax.

```properties
MISSING_APPLICATION_IDENTIFIER.message = Application identifier has not been explicitly set.
MISSING_APPLICATION_IDENTIFIER.fix = Check that the property ${property} is defined in configuration and that the configuration is detected by SEED.


STORAGE_PATH_IS_NOT_A_DIRECTORY.message = Storage path ${path} doesn't denote a directory.
STORAGE_PATH_IS_NOT_A_DIRECTORY.fix = Check that the path points to a directory and not a file.

...
```

Then use can use it in your code as follows. Placeholders are populated using the `put(property, value)` method.

```java
if (appId == null || appId.isEmpty()) {
    throw SeedException.createNew(ApplicationErrorCode.MISSING_APPLICATION_IDENTIFIER)
        .put("property", CorePlugin.CORE_PLUGIN_PREFIX + ".application-id");
}
```

The exception will produce the following meaningful error message.

```
org.seedstack.seed.core.api.SeedException: MISSING_APPLICATION_IDENTIFIER (ApplicationErrorCode)
------------------------------------------------------------------------------------------------
Application identifier has not been explicitly set.


No cause found
--------------

Advised fix
-----------
Check that the property org.seedstack.seed.core.application-id is defined in configuration and that the configuration is
detected by SEED.


Detailed trace
--------------
org.seedstack.seed.core.api.SeedException: MISSING_APPLICATION_IDENTIFIER (ApplicationErrorCode)
	at sun.reflect.NativeConstructorAccessorImpl.newInstance0(Native Method)
	at sun.reflect.NativeConstructorAccessorImpl.newInstance(NativeConstructorAccessorImpl.java:57)
	at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
	at java.lang.reflect.Constructor.newInstance(Constructor.java:526)
	at org.seedstack.seed.core.api.SeedException.createNew(SeedException.java:366)
	at org.seedstack.seed.core.api.SeedException.createNew(SeedException.java:351)
	at org.seedstack.seed.core.internal.application.ApplicationPlugin.init(ApplicationPlugin.java:129)
	at io.nuun.kernel.core.internal.KernelCore.initPlugins(KernelCore.java:630)
	at io.nuun.kernel.core.internal.KernelCore.init(KernelCore.java:151)
	at org.seedstack.seed.core.ConfigurationIT.setup(ConfigurationIT.java:285)

```