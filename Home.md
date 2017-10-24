> Building an application using the OCast Java SDK
> 
> V 0.1.0, October 2017
> 

# Introduction

## OCast Java SDK
The OCast Java SDK provides all API methods to implement cast applications. A full Ocast API description is published at [https://orange-opensource.github.io/OCast-Java/](https://orange-opensource.github.io/OCast-Java/). The SDK is made of 4 modules.
- core: contains the main API
- discovery: provides SSDP discovery facilities
- referencedriver: provides a device driver on which the core module rely
- mediaroute: is an Android specific module providing integration with the MediaRouter framework.

## Samples
The SDK also comes with two sample applications.
- desktop: a minimal plain Java application that runs on a computer.
- mobile: an Android application which highlights MediaRouter integration and media playback capabilities of the SDK. 
They are helpers that demonstrates the main steps to build your own cast application. In order to have the sample application running, you'll either need a stick or our simulator [(see OCast-DongleTV-JS for more details)] (https://github.com/Orange-OpenSource/OCast-DongleTV-JS).

## Contents
This manual covers the details of the typical execution flow for a cast application:

- Driver configuration
- Scan for devices
- Select device
- Launch application
- Handle Media channel

# Driver configuration
The OCast software comes with a default driver configuration. The default driver is referenced as **Reference driver**. It allows the cast application to connect to the default web application running on an OCast compatible stick or on the simulator.

If the cast application needs to connect to another piece of hardware then a new driver needs to be written.
Should you need to write such a driver, please refer to our Driver Implementation Guide (DIG) for more details.

## Driver registration
A driver needs to be registered for the SDK to know how to communicate with a stick or the simulator.
A driver is referenced by a string based name. This name must match the manufacturer's name provided in the DIAL discovery process.

Here is how to register the **Reference Driver**:

```
DeviceManager.registerDriver("Manufacturer name", new ReferenceDriver.ReferenceFactory());
```

Refer to [Android integration guide](https://github.com/Orange-OpenSource/OCast-Java/wiki/Integration-Guide-for-Android) to see how to setup device discovery on Android.