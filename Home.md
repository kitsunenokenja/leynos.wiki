# Leynos Manual #

## Installation ##

Setting up the Leynos library in an environment requires three straightforward steps described here.

### Deploying the source code ###

Retrieve the source code via checking out the Git repository, or downloading an archive of the source code, and copy the files to a directory that is recommended to be visible by PHP's include path directive. It is not necessary to allocate the library in a directory that is in the include path, but doing so will require additional logic in the next step. On most Unix-variant operating systems the ideal deployment path is `/usr/share/php`. A PHAR will later be available and will simply require dropping into the include path as the fastest installation method, though the `phar` extension is required in the installation of PHP to utilise it.

### Preparing the bootstrap script ###

The bootstrap script is the small procedural code file that will run each time to launch the framework in order to handle a request which in turn launches your application code accordingly. A sample bootstrap is included with this library as a foundation for the application. The bootstrap must satisfy three objectives:

1. Determine which application configuration to use for the kernel
1. Define any autoloader registrations required for PHP to locate the library source files at runtime
1. Launch the framework using the designated configuration

The configuration is any valid instance of `Config` to be passed into the constructor for a `Kernel` object as the final line of the script. *(See the next section of this manual for details on creating configurations.)* The default bootstrap calls upon the `SampleConfiguration` instance which is for demonstration purposes, and to expedite an application developer's settings for a new configuration.

The default autoloader registration in the sample bootstrap script addresses locating files in the include path and in the current directory of the bootstrap script. If the library was not deployed to either of those locations, update the autoloader accordingly, or consider reallocating the library instead.

Lastly, ensure the final line that instantiates a `Kernel` object receives the appropriate `Config` instance to complete the bootstrap script.

### Configuring the web server ###

The bootstrap script will be the target script for execution whenever a request comes in that should call upon the application. To do this, the web server must recognise requests of the defined routing pattern and call the bootstrap.

#### Apache2 configuration ####

For Apache2 the `mod_rewrite` module must be activated. The following example shows the directives for an application using the **default** routing pattern with the bootstrap script in the root directory of the virtual host's document root:

```
RewriteEngine On
RewriteRule ^/\w+/\w+(?:/\w+)?(?:\?.*)?$ /bootstrap.php
```

**Both the regular expression match and path to bootstrap may vary by configuration.** Assign the pattern to match the one in the application configuration which is described in the next section.

#### nginx configuration ####

The syntax for nginx using the Apache2 example should be as follows:

```
rewrite ^/\w+/\w+(?:/\w+)?(?:\?.*)?$ /bootstrap.php last;
```

Refer to the web server vendor's documentation for further details.

At this point Leynos should be successfully installed and ready for execution with the web server settings updated. However an application configuration is necessary to instruct Leynos what to do for handling inbound requests. Testing now will probably result in an unhandled exception when Leynos attempts to use the default sample configuration.

## Configuration ##

Without a proper configuration, the installation of Leynos is ultimately incomplete. It is strongly recommended to also refer to the library's `Config` class and default `SampleConfiguration` class for verbose details. Only additional explantory notes will be listed in this wiki as the configuration details are documented in the library's code already. **Some configuration options are not verbosely explained here. Please review the source code accordingly to become familiar with all available options.**

If creating a configuration for the first time, it's suggested to start with a copy of the `SampleConfiguration` class. Note that it is necessary to use an extension of the abstract `Config` class. Define all settings in the constructor function and define the abstract methods `isAuthenticated` and `setUserStoreNamespace` to complete the configuration.

### Routing map ###

As explained in the `SampleConfiguration`, the routing map is an array that defines which routing groups exist as well as their aliases. Due to this aliasing via the array keys, there is no requirement to make the mapped group name match the actual routing group class name. Furthermore, it would be possible to assign multiple different keys to the same routing group class to effectively have multiple valid routing groups to the same set of routes, if desired. All values of this array must be names of `Group` class extensions.

Grouping routes is not only a convenience to collect similar routes together but also to have group-specific options universally apply to all the routes inhabiting that group.

### Autoloaders ###

The configuration permits any number of additional closures to serve as additional autoloader registration routines that Leynos will attempt when resolving class imports in your application at runtime. There is no functional advantage to using this definition over the bootstrap's declaration for autoloaders, although within the configuration, it would be possible to have different registrations across multiple environments.

Overall the purpose of allowing variable closures to be added here is to facilitate autoloading support for additional libraries for the application that are not detected via the default autoloading logic defined in the bootstrap. A prime example is adding the pseudo-namespacing/file system translation for older PHP libraries that did not use proper namespaces

### Defining the abstract functions ###

Two key methods are left abstract intentionally to preserve the maximum flexibility within Leynos. The application has no restriction against its design, and in particular in this case, checking for authenticated users and resolving memory store key namespaces.

The `isAuthenticated` method takes a `Session` memory store reference as an argument. Use the contents of `Session` accordingly to determine whether the user is authenticated and return the boolean result of this observation. The sample provides a simple primitive value check though it may be more common for applications to store an object in session to be used here.

The `setUserStoreNamespace` method also takes a `Session` memory store reference as an argument. The objective of this routine is to return the key prefix that will serve as a user-specific namespace for the currently authenticated user. This logic will indeed behave very similiarly to the cache namespace option in the general configuration. This function allows Leynos to interact with the application's memory store and safely store and retrieve keys accessible only to a single user, specific to that user. In the provided sample, the ID of the user is returned as the prefix as it is a unique value, and ideal for this purpose.

### Multiple environments ###

Commonly, applications have variations across environments, such as development, testing, production, and so forth. Using the language's natural inheritance model, setting up configuration variations accordingly is simple. Define a common base which contains all shared setting assignments across all environments as the original extension of the abstract `Config` class, and define extensions of this new class accordingly for each environment that requires its own, overridding values as needed. The prime example for establishing such an override structure is to define different connection settings for databases for the different environments.

With multiple extensions of `Config` created in this way, a basic conditional sequence can be added to the bootstrap script to decide which one to load. By doing so it is not necessary to make code changes to have Leynos boot with different configurations across any environments for the application. *(A popular technique for identifying which environment Leynos is running in is to use the web server configuration to supply an environment variable for PHP itself which can be checked by inspecting a new custom key provided in the $_ENV super-global. See web server vendor documentation and PHP documentation for further details.)*