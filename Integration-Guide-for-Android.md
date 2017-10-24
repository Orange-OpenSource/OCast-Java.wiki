> Building an Android application using the OCast Java SDK
> 
> V 0.1.0, October 2017
> 

# Introduction

This manual shows how to build a cast sender application for Android using OCast Java SDK. The API exposed by the OCast SDK is further referenced as **OCast API** in this document.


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

## Scan for devices
In this step, the sender application searches the WiFi network for cast receiver devices such as an OCast device, or our simulator. On Android, this is done through the MediaRouter API. The SDK provides a MediaRouteProvider that will manage the discovery process and publish routes to the Android MediaRouter.
Starting the discovery process basically means to:
- initialize the OCast MediaRouteProvider specifying which SSDP search target should be managed,
- create a MediaRouteSelector to control an OCast device,
- tell the MediaRouter which callbacks should be triggered for this selector.

```
OCastRouteHelper.addMediaRouteProvider(getApplicationContext(), ReferenceDriver.SEARCH_TARGET);
mMediaRouter = MediaRouter.getInstance(getApplicationContext());
mMediaRouteSelector = new MediaRouteSelector.Builder()
                .addControlCategory(OCastMediaRouteProvider.CATEGORY_OCAST)
                .build();
mMediaRouter.addCallback(mMediaRouteSelector, mMediaRouterCallBack, MediaRouter.CALLBACK_FLAG_REQUEST_DISCOVERY);
```

You can rely on MediaRouteActionProvider and its MediaRouteButton and other MediaRoute dedicated dialogs when defining your UI.

## Select device
Once the user has selected a device, you can connect to it. 

```
@Override
public void onRouteSelected(MediaRouter router, MediaRouter.RouteInfo route) {
...
    mDeviceManager = new DeviceManager(device, MainActivity.this::onDeviceStateChanged);
...

```
Start by creating a device manager and give it the selected device. This device manager will be used to get an application controller which provides means to control the web application available on the device. A web application is referenced by a string based name. For instance, the web application available on the simulator is set to **"Orange-DefaultReceiver-DEV"**.

```    

mDeviceManager.getApplicationController("Orange-DefaultReceiver-DEV",
    app -> { 
        mApplicationController = app;
        viewmodel.setConnected(true);
    },
    t -> Log.d(TAG, "failure: " + t));
```    

## Launch application

We now have an **applicationController** for the web application available on the device. The next step is to start this application. Note that there are cases where this web application is already running on the stick. Depending on the current application use case, you may want to simply join this application or to restart it from scratch.

For the first case, use the `join()` method. For the second case, use the `start()` method. 

Note:  If you decide to join a web application which is not already running on the device, the `join()` method will fail.

Here is how to start a web application:

```
private void startWebApp() {
    viewmodel.setWebAppStatus("starting webapp");
    mApplicationController.start(
          () -> Log.d(TAG, "success"),
          t  -> Log.d(TAG, "failure: " + t));
}

