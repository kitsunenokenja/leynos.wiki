# Leynos Manual #

## Installation ##

Setting up the Leynos library in an environment requires three straightforward steps described here.

### Deploying the source code ###

Retrieve the source code via checking out the Git repository, or downloading an archive of the source code, and copy the files to a directory that is recommended to be visible by PHP's include path directive. It is not necessary to allocate the library in a directory that is in the include path, but doing so will require additional logic in the next step. On most Unix-variant operating systems the ideal deployment path is `/usr/share/php`. A [PHAR](https://secure.php.net/manual/en/book.phar.php) will later be available and will simply require dropping into the include path as the fastest installation method, though the `phar` extension is required in the installation of PHP to utilise it.

### Preparing the bootstrap script ###

The bootstrap script is the small procedural code file that will run each time to launch the framework in order to handle a request which in turn launches your application code accordingly. A sample bootstrap is included with this library as a foundation for the application. The bootstrap must satisfy three objectives:

1. Determine which application configuration to use for the kernel
1. Define any autoloader registrations required for PHP to locate the library source files at runtime
1. Launch the framework using the designated configuration

The configuration is any valid instance of [`Config`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/config/Config.php) to be passed into the constructor for a [`Kernel`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/kernel/Kernel.php) object as the final line of the script. *(See the next section of this manual for details on creating configurations.)* The default bootstrap calls upon the [`SampleConfiguration`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/config/SampleConfiguration.php) instance which is for demonstration purposes, and to expedite an application developer's settings for a new configuration.

The default autoloader registration in the sample bootstrap script addresses locating files in the include path and in the current directory of the bootstrap script. If the library was not deployed to either of those locations, update the autoloader accordingly, or consider reallocating the library instead.

Lastly, ensure the final line that instantiates a [`Kernel`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/kernel/Kernel.php) object receives the appropriate [`Config`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/config/Config.php) instance to complete the bootstrap script.

### Configuring the web server ###

The bootstrap script will be the target script for execution whenever a request comes in that should call upon the application. To do this, the web server must recognise requests of the defined routing pattern and call the bootstrap.

#### Apache2 configuration ####

For Apache2 the [`mod_rewrite`](https://httpd.apache.org/docs/current/mod/mod_rewrite.html) module must be activated. The following example shows the directives for an application using the **default** routing pattern with the bootstrap script in the root directory of the virtual host's document root:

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

Without a proper configuration, the installation of Leynos is ultimately incomplete. It is strongly recommended to also refer to the library's [`Config`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/config/Config.php) class and default [`SampleConfiguration`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/config/SampleConfiguration.php) class for verbose details. Only additional explantory notes will be listed in this wiki as the configuration details are documented in the library's code already. **Some configuration options are not verbosely explained here. Please review the source code accordingly to become familiar with all available options.**

If creating a configuration for the first time, it's suggested to start with a copy of the [`SampleConfiguration`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/config/SampleConfiguration.php) class. Note that it is necessary to use an extension of the abstract [`Config`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/config/Config.php) class. Define all settings in the constructor function and define the abstract methods `isAuthenticated` and `setUserStoreNamespace` to complete the configuration.

### Routing map ###

As explained in the [`SampleConfiguration`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/config/SampleConfiguration.php), the routing map is an array that defines which routing groups exist as well as their aliases. Due to this aliasing via the array keys, there is no requirement to make the mapped group name match the actual routing group class name. Furthermore, it would be possible to assign multiple different keys to the same routing group class to effectively have multiple valid routing groups to the same set of routes, if desired. All values of this array must be names of [`Group`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/route/Group.php) class extensions.

Grouping routes is not only a convenience to collect similar routes together but also to have group-specific options universally apply to all the routes inhabiting that group.

### Autoloaders ###

The configuration permits any number of additional closures to serve as additional autoloader registration routines that Leynos will attempt when resolving class imports in your application at runtime. There is no functional advantage to using this definition over the bootstrap's declaration for autoloaders, although within the configuration, it would be possible to have different registrations across multiple environments.

Overall the purpose of allowing variable closures to be added here is to facilitate autoloading support for additional libraries for the application that are not detected via the default autoloading logic defined in the bootstrap. A prime example is adding the pseudo-namespacing/file system translation for older PHP libraries that did not use proper namespaces

### Database connections ###

The PDO settings array defines any number of connection settings for any database that PHP's PDO layer can interface with. It is recommended to assign the key of `default` to the primary database for the application. As a convenience, Leynos controllers do not require specifying a key to select a database and resorts to the definition of `default` in this array. Consequently this key is not required. All other databases will need to be referred to by the appropriate key as defined in this array within Leynos controllers. Values of this array must be instances of [`PDOSettings`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/config/PDOSettings.php) objects. These objects simply store the [PDO DSN (Data Source Name)](https://secure.php.net/manual/en/pdo.construct.php) string, username, and password values. Connections are always lazy-loaded to avoid tying up the resource pool for execution paths that do not require connections to be opened. Leynos automatically engages PDO initialisation as needed without special steps to be taken within application controllers.

### Cache namespace ###

The cache namespace is a hard-coded string prefix to attach to all memory store keys used by the application. For environments with dedicated memory stores, this prefix is entirely optional. Its purpose is to facilitate the segregation of environments of the same application that are accessing the same memory store to power each of those instances. Therefore it is entirely possible to have multiple environmental instances of the application all on the same web server, using the same memory store provider, and same database server, without any interference from one another.

If in doubt, define a unique value for this option for each configuration.

### Defining the abstract functions ###

Two key methods are left abstract intentionally to preserve the maximum flexibility within Leynos. The application has no restriction against its design, and in particular in this case, checking for authenticated users and resolving memory store key namespaces.

The `isAuthenticated` method takes a [`Session`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/memory_store/Session.php) memory store reference as an argument. Use the contents of [`Session`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/memory_store/Session.php) accordingly to determine whether the user is authenticated and return the boolean result of this observation. The sample provides a simple primitive value check though it may be more common for applications to store an object in session to be used here.

The `setUserStoreNamespace` method also takes a [`Session`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/memory_store/Session.php) memory store reference as an argument. The objective of this routine is to return the key prefix that will serve as a user-specific namespace for the currently authenticated user. This logic will indeed behave very similiarly to the cache namespace option in the general configuration. This function allows Leynos to interact with the application's memory store and safely store and retrieve keys accessible only to a single user, specific to that user. In the provided sample, the ID of the user is returned as the prefix as it is a unique value, and ideal for this purpose.

### Multiple environments ###

Commonly, applications have variations across environments, such as development, testing, production, and so forth. Using the language's natural inheritance model, setting up configuration variations accordingly is simple. Define a common base which contains all shared setting assignments across all environments as the original extension of the abstract [`Config`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/config/Config.php) class, and define extensions of this new class accordingly for each environment that requires its own, overridding values as needed. The prime example for establishing such an override structure is to define different connection settings for databases for the different environments.

With multiple extensions of [`Config`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/config/Config.php) created in this way, a basic conditional sequence can be added to the bootstrap script to decide which one to load. By doing so it is not necessary to make code changes to have Leynos boot with different configurations across any environments for the application. *(A popular technique for identifying which environment Leynos is running in is to use the web server configuration to supply an environment variable for PHP itself which can be checked by inspecting a new custom key provided in the $_ENV super-global. See web server vendor documentation and PHP documentation for further details.)*

### Configuration options ###

The [`Options`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/config/Options.php) class has its own dedicated series of options segregated from the mix of ordinary settings by design. This approach allows routing groups to specify their own overrides for options whereas the other settings of the configuration are permanent. **Note that even if no overrides of the default definition of these options is required, the application configuration must still supply a valid instance.**

#### Session required option ####

This option works in tandem with the login route setting for this class. Although it's possible to protect the *entire* application with this option, it is mainly designed to apply to specific routing groups. When enabled, Leynos will require the user to be authenticated before considering executing the requested route. If the user is not authenticated, the fallback route designated by the login route setting will be executed.

It is not required to ever activate this function to have a one or more routes behave in this way in the application. Leynos leaves this flexibility up to the appliation designer, in case the behaviour as provided by this library is not satisfactory or too restrictive. Using controllers exclusively to create this effect is always an option.

#### Enable template engine option ####

For some application controllers, it will be necessary to have the templating engine available in advance. For example controllers may need to collect the templating engine's output of an XML template for building a SOAP API. In any case, enabling this option will cause Leynos to provide access to the templating engine to controllers within their own scope. This is ordinarily not necessary in most applications and the option is deactivated by default. Therefore it is recommended to only activate this via group overrides.

#### Enable routing cache ####

For performance, this option is enabled by default. Leynos will use the memory store to cache its own routing groups to avoid re-instantiating them upon every execution. For developers it is convenient to disable this option within development environments to test new routing group settings. This eliminates the need to flush the memory store every time routing settings are changed.

## Routing configuration - Groups ##

With installation and general configuration set, the last component is the heart of the application's Leynos-specific settings: the routing configuration. Collections of routing groups define all the valid routes that the application is designed to handle. These groups are listed in the routing map setting in the configuration.

The library provides a [`SampleGroup`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/config/groups/SampleGroup.php) class that heavily documents how to define a routing group. Groups must extend the abstract [`Group`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/route/Group.php) class, and be defined in the routing map to become accessible.

### Option overrides ###

As seen in the sample, the overrides array tracks the values to be consumed for the effective options of the group. Refer to the configuration options section for details on all options that can be overridden here.

### Global controller slices ###

Groups inherit a method called `globalSlices` which dictates a list of controller slices that must run regardless of which route of the defined group is summoned before the actual route's controllers are engaged. This serves as a convenience in case the assortment of like routes have a common "dependency" in terms of controller logic. For example, using this feature would be useful for a custom session authentication enforcement paradigm for the routing group.

By default this method returns nothing. The equivalent effect would be realised by defining the same series of controllers for every single route in the group manually.

## Routing configuration - Routes ##

Groups consist of routes, thus the majority of the group class is its constructor defining all routes for it. As the sample demonstrates, this is achieved by defining new [`Route`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/route/Route.php) instances and adding them to the group via the `addRoute` method. This section will cover the different settings available for [`Route`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/route/Route.php) objects.

Leynos will provide common inputs for each controller automatically, including references to the memory store and request variables, and all defined databases. If the template engine option is enabled, a reference to that will be included as well. Otherwise, that reference will be null. All other inputs to be loaded into the controller are dictated by an input map and store input map.

Furthermore, any output from a previous controller during the execution phase will carry over as input for all subsequent controllers, a flow occasionally known as piping, by default only. The definition of an output map will override this behaviour, controlling what shall be ultimately emitted regardless what the controller itself yielded. Lastly, before the controller series is engaged, any inputs explicitly defined for this route will be applied to the controller inputs, whether they are static values or mappings.

### Declaring a new route ###

All routes must begin with a new [`Route`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/route/Route.php) object. To instantiate a route, a name and slice list must be provided. The name corresponds to the route name portion of the request that will summon the route being defined. The slice list must be an array of zero or more [`Slice`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/controller/Slice.php) class names.

### Request method ###

By default all routes are designated to handle requests associated to their name via the GET action. To define a [`Route`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/route/Route.php) that handles a POST action, use the `setRequestMethod` method. Note that Leynos *will* distinguish a GET route and a POST route as two different routes even if their names are identical.

### Declaring inputs ###

There are two ways to define inputs for a [`Route`](https://github.com/kitsunenokenja/leynos/blob/master/leynos/route/Route.php): through the input map and through the store input map.

Typically routes that should have fixed constant values supplied to them, such as to serve as toggle switches to alter controller behaviour, or to be passed to templates to avoid magic number references, will have entries in the standard input map to have those values supplied.

Values that come from a memory store, or request, are channeled into the controller with a store input map definition; these values may not necessarily exist, and Leynos will safely pass `null` in those cases. Mapped variables in the store input map may be aliased. The greatest benefit of having this designation available is to avoid naming collisions, and to boost the flexibility of a given controller regardless of what names it is expecting for input. A classic example of this beneficial trait is different form submissions using differing names out of necessity, that need to run the same controller for submission processing, may have the inherent naming conflict resolved via aliasing.

### Defining an output map ###

By default output maps aren't assigned to routes. In the absence of a route output map, Leynos will automatically provide all generated outputs cumulatively from all controllers, whether naturally or by output map designation, and make them available for the handler of the view layer. A route output map is declared as an array containing keys matching variable names in the existing collection of outputs, and values bearing the aliases to be used for the view layer. Note that because controllers do not necessarily guarantee which outputs they will emit, an output map safely assignes null to any variables not registered in the original data output set.

The map option is chiefly designed to provide solutions to two problems with the default behaviour of pushing all accumulated outputs to the view.

Firstly, it increases the portability of code between controllers and templates. Templates will ordinarily expect incoming values with specific names, and not all controllers that may provide output to templates across different routes that do not necessarily subscribe to the same naming conventions (likely, intentionally so). The output map can alias everything in the collection of outputs to address this problem.

Secondly, the JSON view, in particular, does not perform processing in a selective way with the outputs. This means any output generated will be sent to the client directly. This presents a data leak issue where sensitive data cannot be withheld (unless perhaps a controller is added to the sequence to explicitly destroy values for certain keys as a workaround). Any values not remapped in the output map are effectively suppressed, and will not be available in the view layer. Rather than intentionally register frivolous controllers, this function is an ideal way to control JSON responses in a desirable manner.

### Route aliasing ###

If needed, a route may bear any number of additional aliases to itself. This allows different route names in the request to refer to the same exact route definition without forcing Leynos to trigger a redirection to the client, although as one would expect, that approach is also permitted by explicit declarations of other routes to behave as such.

Aliasing obeys the request method of the route i.e. aliases for a GET route will all be GET aliases; those for POST routes will only be POST aliases.

### Permission tokens ###

Routes may be protected with permission tokens. Session authentication checks are done to ensure a user is authenticated at all, but those checks cannot determine whether an authenticated user has the privilege to execute a valid route. Using permission tokens, this level of protection may be enforced, effectively establishing a layer of authorisation. If no permission token is defined, any user may summon the route being defined. With a token, the user must have the corresponding value of this token attributed, or Leynos will raise an error upon the request of the route.

This feature allows application developers to design parts of their system to be protected from underprivileged users.

### Exit state maps and responding ###

Slices, especially in chains, may each have an exit state map. Any number of states may be defined along with their response type, render or redirect, and their corresponding action argument. Only the final slice must have an exit state map, or Leynos will safely raise an error to reflect it is unable to continue. Unlike the original version of Leynos which only allowed a single declaration of response overall for the entire execution chain, slices and their exit state maps allow heavily customisable responding logic. It is now possible, for example, to handle failure differently for each and every slice in the chain, or perhaps to respond with an early redirect, aborting the chain sequence midway intentionally.

Render responses will trigger control transfer to the view layer. The action argument is a template path for HTML rendering.

Redirect responses will trigger an appropriate HTTP response to the client to direct it to another destination. This is also ideal for building POST handlers that obey the [PRG paradigm](https://en.wikipedia.org/wiki/Post/Redirect/Get). Note that route output maps are not processed as redirection takes precedence.