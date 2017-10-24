> Building an Android application using the OCast Java SDK
> 
> V 0.1.0, October 2017
> 

# Introduction

This manual shows how to discover Cast dongles from an Android device using OCast Java SDK, specially the mediaroute module. If not already done, please read [the SDK introduction ](https://github.com/Orange-OpenSource/OCast-Java/wiki/Home)

# Scan for devices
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

Once done, you can control your device.
