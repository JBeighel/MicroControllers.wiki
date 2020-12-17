The General Interface library is an attempt to create an interface that processor drivers can provide to peripheral drivers.  The goal is to ensure that peripheral drivers are decoupled from processor drivers and will be portable to other platforms.  Other common processor features will also built built into similar interface structures.  For example there is a Time interface with primitive delay functions.

These interfaces will be developed in C.  It is assumed that at some point interrupt functions will need to be covered.  These dictate how classes must be defined and it is hoped that the interface will not force any particular style on the application level code.  The interface structures will contain pointers to the functions that will carry out the operation.

To avoid the interface's maximum functionality being the features of the most limiting processor, a set of capabilities flags will be used to test if a feature is available.  These will be built into preprocessor defines to speed up problem detection.

Each interface definition will include the following:
1. Enumeration of bus specific return codes
1. Enumeration of bus specific capabilities
1. Type definitions of all functions the interface uses
1. Type definition of the interface structure 
1. Function to prepare the interface structure for an implementation to fulfill
1. Functions to fulfill each interface function returning an unsupported code

