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

The configuration is any valid instance of `Config` to be passed into the constructor for a `Kernel` object as the final line of the script. *(See the next section of this manual for details on creating configurations.)*

The default autoloader registration in the sample bootstrap script addresses locating files in the include path and in the current directory of the bootstrap script. If the library was not deployed to either of those locations, update the autoloader accordingly, or consider reallocating the library instead.

Lastly, ensure the final line that instantiates a `Kernel` object receives the appropriate `Config` instance to complete the bootstrap script.