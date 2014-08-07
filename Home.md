## Welcome to the HSAIL-Runtime wiki!

The HSAIL runtime API is a thin, user-mode API that provides the interfaces necessary for the host to launch compute kernels to available HSA components. Key sections of the runtime API include:

* Error Handling
* Runtime initialization and shutdown
* System and Agent information
* Signals and synchronization
* Architected dispatch
* Memory Management

The current HSA Runtime Programmer's Reference Manual is available from the [HSA Foundation](http://www.hsafoundation.com/standards/) web site.

Currently the HSAIL runtime is being distributed as a set of header files and a shared object library (libhsa-runtime.so or libhsa-runtime64.so) and is available [here](https://github.com/HSAFoundation/HSAIL-Runtime).